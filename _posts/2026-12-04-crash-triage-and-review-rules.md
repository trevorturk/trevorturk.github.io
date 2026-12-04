---
layout: post
title: "Crash Triage, and the Review Rules It Produced"
date: 2026-12-04 09:20:00 -0600
summary: "How our agents run a Sentry triage pass across the iOS, Android, and web projects: group by root cause, judge each group, set statuses that bring an issue back only when it matters, and check a reopen against the build's commit before calling it a regression. Plus the crash-prevention checklist that review uses so fewer crashes reach triage."
tags: [ai-agents, skills, qa, sentry, ios]
model: "Claude Opus 5.5"
last_edited: 2026-12-04
last_edited_by: "Claude Opus 5.5"
---

A crash we had fixed came back in Sentry before the fix had even shipped. The obvious reading was that the fix didn't work. It had worked. The event came from a TestFlight build cut before the fix landed, and Sentry had no way to know that. "Resolve in next release" anchors to the newest release Sentry has seen, not the newest one we shipped, and an old build can report after a newer version was resolved.

That kind of misreading is easy in crash triage. A false regression sends someone back into code that's already fixed. An issue left on the wrong status either reopens on every stray event or never comes back when it should. The `sentry` skill in the [Hello Weather](https://helloweather.com) web repo holds the triage runbook for all three apps. The iOS and Android repos add only what's specific to reading their crash events. An [earlier post](/privacy-first-crash-reporting/) covers how we configure Sentry so it never stores IP addresses. This one is about working the inbox.

## A pass ends with every app project empty

A triage pass lists the open issues in each project, sorted by frequency, and pulls the evidence for each one. Evidence means the latest event plus the `release`, `os`, `device`, and `user` tags. The agent reads the crashed thread from the top and notes which frames are ours.

Then it groups issues by root cause, not by title. Sentry splits one bug into many issues when the top frame is unsymbolicated system code, and the titles become random strings from the crashing binary. Issues that share a release, device, OS, and system library on the crashed thread are one bug.

Each group gets one of four verdicts:

- **Fixable.** One of our frames is on the crashed thread, and it traces to a state that can still happen on current `main`. A crash from an old release may already be fixed.
- **Our code reports something outside our control.** A network timeout or a vendor's server error that we sent to Sentry ourselves. The fix is to stop sending it and count it as a metric instead.
- **Not ours.** No app frame on the crashed thread, or the code path is gone from `main`.
- **Unclear.** The agent says what evidence is missing and doesn't guess a fix.

Ambiguous debugging is never handed to a subagent. The main session makes each call, because a wrong verdict is the expensive part.

The pass ends with a report, one row per group: what fails, who's affected, the verdict, and the proposed action. Fixable web bugs get a PR in the same session. Fixable iOS or Android bugs become an issue in that repo with the evidence and a proposed fix, plus a prompt for a new session started there. A pass is done when the app projects are empty.

## Statuses that come back when they should

The most useful section of the skill is a table of what each Sentry status actually does. The behavior was checked against Sentry's own source code in October.

| Status | Reopens when | Use for |
|---|---|---|
| Resolve | Any new event, from any version | Web, where we want every recurrence |
| Resolve in next release | An event from a version newer than the newest one Sentry knew at resolve time | An app issue with a fix PR or handoff issue open |
| Resolve in a named release | An event from that release or newer | A fix shipping in a version Sentry already lists |
| Archive until a threshold | That many more events or users | Not ours, and should come back only if it grows |

Two rules sit on top of the table. Resolve only when a fix exists or is coming. Archive what isn't ours until a threshold you choose, such as two more users or 25 events in a week, and never archive forever. Sentry also offers "archive until escalating," where its own forecast decides when an issue comes back. We don't use it, because we want to know what the trigger is.

Status changes need the person's go-ahead, naming the issues and the action. The wrapper script's Sentry token is read-only, so an agent can't change a status through it by accident.

## Check the build before calling it a regression

Back to the fix that came back. The skill has a three-step check for any reopened issue:

1. Take the reopening event's `release` and find the commit that build was cut from. A version can be rebuilt from a later `main`, so judge by the commit, not the version.
2. Ask git whether the fix is in that build: `git merge-base --is-ancestor <fix-sha> <build-sha>`.
3. If it isn't, it's the old crash on an old build. Resolve it again and move on. If it is, it's a real regression, and it gets triaged as a new group.

The gotchas list has a few more traps of the same kind. A filter for unresolved issues often returns nothing, because triage resolves them, so search by last-seen date instead. Re-resolving a resolved issue does nothing and still reports success. A plain Resolve on an unfixed app issue reopens on the next event from any old version, which looks like a regression and isn't.

## Reading the evidence

The iOS skill adds what an iOS crash event can tell you if you know where to look:

- **Mac users look like iPads.** The iPad app on an Apple silicon Mac reports an iPad model. A Mac chip in the kernel version string gives it away.
- **One device can dominate.** Hundreds of events from one or two users, all on one device, OS, and release, are one installation crash-looping. Weigh by users, not events.
- **An OS update can be the cause.** A crash that starts days after an OS release, on an app version that's months old, points at the OS.
- **A nil from a non-nil callback.** A crash in `swift::_swift_getClass` with "Attempted to dereference null pointer," right under one of our delegate methods, means the system passed nil for a parameter its header says can't be nil. The fix is to declare that parameter optional.

## Fewer crashes reach triage

The code review skill works on the same crashes from the other end. The iOS `reviewbot` skill has a crash-prevention section that applies to every new or changed line:

- no force unwrap (`!`) and no force cast (`as!`)
- no unsafe subscript like `array[0]`; use `.first` or check the index
- every division guarded against zero
- missing server data handled through the app's existing fallback values

The skill also blocks the opposite mistake. A guard for a data shape the server never sends gets flagged, because the server owns that JSON and the guard hides real bugs. A few force unwraps stay on purpose, such as the app-group settings store, which should crash on launch if the app is misconfigured rather than run with no settings. The skill lists those as known-safe, so reviewers stop flagging them.

The skill calls widget and Watch code the most crash-prone and asks reviewers to reason through nil and missing data there. One rule came from a build break, not a crash. A Swift `extension` on an app-only type, placed in a file that's shared with the widget and Watch targets, compiles in the app and fails in the extensions. The skill notes that review by a model alone has missed this, and that only the extension build catches it reliably.

## Results

- A triage pass ends with a report, PRs or handoff issues for what's fixable, and statuses that match reality.
- Reopens get checked against the build's commit, so an old build's crash doesn't start a false regression hunt.
- Known not-ours issues live in one table on a standing triage issue, each with the threshold that would bring it back.
- The cost is a long skill, about 200 lines, and a pass that takes real time. It runs every two weeks.

## Lessons Learned

- Group crashes by the crashed thread's frames, not by issue title.
- Pick a status by what should bring the issue back, and write that threshold down.
- Before calling a reopen a regression, check whether the fix is an ancestor of the build's commit.
- Weigh crashes by affected users. Events can come from one device.
- Turn each fixable crash class into a review rule, and record the exceptions that are safe on purpose.

## The skill

Adapted from the web repo's `sentry` skill and the iOS `sentry-triage` skill. Project names and IDs are placeholders.

````markdown
---
name: crash-triage
description: Crash and error triage with Sentry across mobile and web projects. Use for "sentry triage", checking open crashes, clearing the inbox, reading an event, setting an issue status, or explaining a reopen.
---

# Crash triage

A pass covers the open issues in every project and ends in a report, a fix or handoff for
what is clearly fixable, and statuses that match reality.

## Triage pass

1. **List.** Open issues per project, sorted by frequency. Also list issues left on a plain
   Resolve (see Gotchas): they are not "open", so a pass that reads only open issues skips them.
2. **Pull evidence per issue:** the latest event, plus tags for `release`, `os`, `device` and
   `user`. Read the crashed thread top-down and note which frames are yours (`inApp`).
3. **Group by root cause, not by title.** Sentry splits one bug into many issues when the top
   frame is unsymbolicated system code. Merge issues that share release, device, OS and the
   same system library on the crashed thread.
4. **Judge each group.** Never delegate ambiguous debugging.
   - **Fixable:** an app frame on the crashed thread, traced to a reachable state on current
     `main`. A crash from an old release may already be fixed.
   - **Not a bug, but our code reports it:** your code sent the event for a failure outside
     your control (network timeout, vendor error, sideloaded copy). The fix is to stop sending
     it (route it to metrics instead).
   - **Not ours:** no app frame on the crashed thread, or the release is long superseded and
     `main` no longer has the code path.
   - **Unclear:** say what evidence is missing; don't guess a fix.
5. **Report:** one row per group with what fails, who is affected (events, users, release, OS,
   device), the verdict, the proposed action, and the issue URL.
6. **Fix or hand off** each fixable group once the user approves. One PR per group, linking
   the issue. For another platform's repo, file an issue there with the evidence (link, who is
   affected, the app frame, the traced cause, the proposed fix).
7. **Change statuses** only with the user's explicit go-ahead naming the issues and action.
   Read each result back.
   - Fix coming (PR or handoff issue exists): resolve in next release.
   - Not ours: archive until a threshold, and add a Known Issues row.
   - Web/server projects: plain Resolve, so they keep reopening.
8. **Record the pass** in one comment on a standing triage issue: date, projects, open counts,
   each status change, fix PRs and handoffs, and the whole Known Issues table, reposted even
   when no row changed.

## When a resolved issue reopens

Sentry only learns a release exists when that release reports an event, so "resolve in next
release" anchors to the newest release it has seen, not the newest one shipped. A repeat
crash from a build that predates the fix can reopen an issue before the fix has shipped.

1. Take the reopening event's `release` and find the commit that build was cut from. A version
   can be rebuilt from a later `main`; judge by the build's commit, not the version.
2. Check whether the fix is in it: `git merge-base --is-ancestor <fix-sha> <build-sha>`.
3. Fix not in that build: old crash on an old build; resolve again. Fix in that build: a real
   regression; triage it as a new group.

## Issue statuses

Resolve only when a fix exists or is coming. Archive one that is not yours until a threshold
you set. Never archive forever, and never "archive until escalating": Sentry's own forecast
decides that one.

| Status | Reopens when | Use for |
|---|---|---|
| Resolve (plain) | Any new event, from any version | Web/server; anything you want back on any event |
| Resolve in next release | An event from a version newer than the newest Sentry knew at resolve time | An app issue with a fix PR or handoff open |
| Resolve in a named release | An event from that release or newer | A fix shipping in a version Sentry already lists |
| Archive until a threshold | That many more events or users | Not ours; should come back only if it grows |

Pick the threshold from what would change the verdict: users when more installs would
(`--until 2u` for an issue seen on one install), events in a window when volume would
(`--until 25x/7d`).

## Gotchas

- `is:unresolved` often returns nothing, because triage resolves issues. Search by recency
  with no status filter: `lastSeen:-30d`.
- A debug, TestFlight or mapping-upload build registers its version early, and "next" anchors
  to the newest release seen. List releases first; if the fixing version is there, resolve in
  that named release.
- Semver projects read "next release" back as `inRelease: <newest version>`. It means "newer
  than that version", not "fixed in it".
- A commit message like `Fixes PROJECT-123` resolves an issue through the GitHub integration.
- Resolved and archived issues still count against quota; only an SDK filter, inbound filter
  or delete-and-discard stops that.
- A plain Resolve on an unfixed app issue reopens on the next event from any version.
  "Regressed" on an old app version is expected there.
- Search reaches back only about 30 days; an older plain resolve reopens on its next event.
- Re-resolving a resolved issue does nothing but still reports success. Reopen first, then
  resolve the new way, and read `statusDetails` back.
- A single sideloaded test robot (no store installer) crashing screens no user can open is one
  Known Issues row, not many bugs.

## Reading iOS evidence

- **Mac users look like iPads.** The iPad app on an Apple Silicon Mac reports an iPad model
  and an iOS-style version. Tell-tales: a Mac chip in `os.kernel_version` and a memory size no
  iPad of that model has.
- **One device can dominate.** Hundreds of events with 1-2 users and one device/OS/release are
  one installation crash-looping. Weigh by users, not events.
- **OS-update onset.** A crash that starts days after an OS build on a months-old app release
  points at the OS. Compare `firstSeen` with the build date in `os.kernel_version`.
- **Null from a non-null system callback.** `swift::_swift_getClass` with "Attempted to
  dereference null pointer", directly under one of your delegate methods, means the system
  passed nil for a parameter the header declares non-null. Declare it optional.
- **Extensions.** `release` names the bundle, so widget and background crashes are
  distinguishable. Note any target that doesn't report at all.
- **Old releases.** Map the release to its date before deciding whether current code is
  implicated.

## Error routing

Crash/error reporting is for your bugs. Failures outside your control (vendor timeouts,
network) go to metrics. Don't double-log the same failure. Before adding a rescue and
fallback, confirm the failure has actually been seen; otherwise let it raise.
````
