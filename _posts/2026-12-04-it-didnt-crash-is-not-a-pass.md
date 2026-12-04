---
layout: post
title: "It Didn't Crash Is Not a Pass"
date: 2026-12-04 09:05:00 -0600
summary: "Three QA skills for agent-written PRs: a release QA run where a row passes only when the right screen showed the right data, a label for work that couldn't be checked where it was built, and a rule for what proof goes on a PR, including what wasn't seen."
tags: [ai-agents, skills, qa, workflow]
model: "Claude Opus 5.5"
last_edited: 2026-12-04
last_edited_by: "Claude Opus 5.5"
---

An agent rewrote the VoiceOver labels for the hour picker in our iOS app and checked the result on the simulator. Its PR lists what it saw: one button per hour, the right spoken text, no image file names read aloud. Then it lists what it didn't see: "Not seen: the selected trait." A simulator can't play speech or show every trait, so that line went into a list of checks owed on a real device.

An agent's summary reads the same whether it looked at something or assumed it. A checklist where every row says "pass" teaches nothing if a pass only means nothing crashed. The three [Hello Weather](https://helloweather.com) repos use three skills to keep QA claims honest. One defines a pass. One marks work that couldn't be checked where it was built. One says what proof a PR carries. All three are at the end, adapted.

## A pass means you saw the right thing

The long QA run started as a section of the Android `emulator-qa` skill, and it's adapted below as `release-qa-run`. It's for proving a release or a large change works, and for fixing what the run turns up. The [November post](/skills-behind-unattended-agent-runs/) on unattended runs touches on it. Here's the part that matters for QA.

The run starts by writing the checklist on the tracking issue, before any testing. It lists every tab and screen the change reaches, and then each state that applies:

- free and paid user
- light and dark, and every theme the screen draws differently
- the largest font size
- each kind of data the screen shows differently, like rain, snow, clear skies, and an active alert
- offline, on first launch and on refresh
- permission denied
- a second language, for text that overflows

Writing the list first matters for two reasons. It decides the scope before the run can quietly shrink it. And because the list lives in one comment that gets edited as the run goes, a run cut off at any point leaves its state behind. The next session picks up from the rows that are still open.

Then each row gets proved. The agent taps through, takes a screenshot, and reads it. The skill's rule is one sentence: "A row passes only when you saw the right screen with the right data, and 'it didn't crash' is not a pass." It also checks the crash log after each screen. Every row ends in one of three states: passed, failed with its issue or PR, or untested with the reason. There's no fourth state for "probably fine."

A bug found during the run becomes its own small PR, run on the screen where it showed, with before and after screenshots. A bug that needs a person's judgment gets an issue, and the run moves on.

## Mark what couldn't be checked

Some sessions can't run the check at all. A cloud session has no Xcode, no simulator, and no emulator. Some hosts are blocked there too. Before this rule, a PR from such a session could look as finished as one checked on a Mac.

The fix is a label. A PR built where its test gate or screen check couldn't run gets `needs-mac-qa`, and its description gets a `## Needs Mac QA` section listing each owed check. A session on the Mac lists the labeled PRs, runs the checks, fixes what fails on the same PR, and removes the label. A PR with the label isn't ready to merge, and the planning tool leaves it off the merge-ready list.

The label also changed what counts as work an agent can take on alone. Needing a device to verify doesn't make an issue too hard for a cloud agent. The agent builds the change, labels the PR, and lists what's owed. Work that needs credentials, an account, or a physical device to build still stays with a person.

The rule behind both: never claim a gate ran when it didn't. A PR written in a cloud session for the weekly temperature chart says "Unbuilt: written in a cloud session without Xcode" in its body, and names the two test commands to run before merging.

## Proof is copied, not described

Every PR in the iOS repo has a QA section and a Proof section. Proof is copied from the terminal or the simulator, and its kind depends on the change:

- a bug: the test failing on `main` and passing on the branch, both outputs
- something a person sees: before and after screenshots attached to the PR
- a speed or cost claim: before and after numbers, with the unit
- a removal: the searches and error signals showing nothing uses it

The screenshot rule is now enforced in CI, because prose alone didn't hold. A [companion post](/when-prose-doesnt-hold-make-it-a-check/) covers that check.

The part agents find hardest is saying what they couldn't prove. A good example is a radar fix on Android. The PR adds tests for the new code, then says: "The test cannot fail on `main` as written, because the function it calls is new." It notes the server-side check was done earlier, on the issue, and that "this session did not repeat that request and did not run the radar on the emulator." Nothing in that PR claims more than happened. A reviewer knows exactly what's left to look at.

Another iOS PR, for widget speech, says the simulator check was "Not done" and explains why. The widgets show "Upgrade required" on a free simulator, and StoreKit resets the paid flag at launch. It then names the exact check to run on a paid simulator before merging.

Steps only a person can do go in the QA section as a checklist. A risky change says how to undo it. The second half of the same skill covers handing a branch to a person for QA in Xcode, which an [earlier post](/never-touch-the-humans-checkout/) describes in detail.

## Results

- Unchecked work stays visible. A labeled PR can't be mistaken for a checked one, and a Mac session can find all of them with one command.
- The cost is longer PR descriptions and a checklist written before testing starts, which feels slow on small changes.
- We haven't measured how many bugs the state matrix catches compared with ad hoc testing.

## Lessons Learned

- Define a pass as the right screen with the right data. "No crash" is a separate, weaker check.
- Write the full state checklist before testing, in one place that survives the session.
- Give every row one of three outcomes: passed, failed with a link, or untested with a reason.
- When a check can't run where the work was built, label it and list what's owed. Don't skip it quietly.
- Ask for proof copied from the tool, and for a list of what wasn't seen.

## The skills

Adapted from the repos. The proof skill is trimmed to its proof half.

````markdown
---
name: release-qa-run
description: A long QA run that proves a release or large change works on a simulator or emulator, and fixes what it finds. Use when asked to QA a release, "prove it works", or "fix all bugs you see".
---

# Release QA run

1. **Stay awake.** Start `caffeinate -i` for the length of the run. A locked screen does not
   stop a windowless emulator, but a sleeping Mac does.
2. **Write the checklist on the tracking issue first.** List every tab and screen the change
   reaches, then each state below that applies. Keep it as one comment and edit it in place.
   - Free and paid user
   - Light and dark, and every theme the screen draws differently
   - Largest font: `adb shell settings put system font_scale 2.0` (1.3 before Android 14);
     the largest accessibility text size on iOS
   - Each data-dependent scenario the screen shows differently (for example empty, typical,
     extreme values, an active alert)
   - Offline: `adb shell svc wifi disable` and `adb shell svc data disable`, on first launch
     and on refresh
   - Permission denied, for each permission the screen uses
   - A second language, for text that overflows
   - For a native screen that replaces a web view, or a port from the other platform: the same
     content in both, compared side by side
3. **Prove each row.** Tap through, finding targets in the view tree. Take a screenshot and
   read it. A row passes only when you saw the right screen with the right data; "it didn't
   crash" is not a pass. Check `adb logcat -d -b crash` after each screen. Mark each row
   passed, failed with its issue or PR, or untested with the reason.
4. **Fix what you find.** Follow the `investigate` skill, "Fix a bug". Each fix is its own
   small PR, run on the screen where the bug showed. Re-check the row and put before and after
   screenshots on the PR. A bug that needs a person's judgment gets an issue, and the run moves
   on.
5. **Stop when** every row has a result, or time runs out. Keep the checklist current as you
   go, so a run cut off at any point leaves its state on the issue.
````

````markdown
---
name: needs-device-qa
description: Mark and clear PRs whose test gate or on-screen check could not run where they were built. Use when a session cannot run the simulator, emulator, Xcode, or a blocked host, or when working through PRs that owe device QA.
---

# Needs device QA

Never claim a gate ran when it did not.

## Marking

When the repo's test gate or the screen check cannot run where you are (a cloud session with
no Xcode, simulator or emulator, or a blocked host):

1. Add the `needs-mac-qa` label to the PR.
2. Add a `## Needs Mac QA` section to the PR body listing each owed check: the gate command,
   and each screen and state to look at, with what a pass looks like.
3. Say in the PR body what did run and its output.

Needing a device to verify does not make an issue unbuildable by an agent: build it, then
mark the PR.

## Clearing

A session on a machine with the devices:

1. Lists open PRs with the label (`gh pr list --label needs-mac-qa`).
2. Runs each owed check, fixes what fails on the same PR, and adds the proof (gate output,
   screenshots) to the PR.
3. Removes the label and the section's open items.

A PR with the label is not ready to merge. If the Mac is locked mid-run, finish what needs
no screen and collect the remaining checks in one QA batch issue for a person to unlock and
run.
````

````markdown
---
name: pr-proof
description: The QA and Proof sections of a PR. Use when writing a PR description or attaching proof.
---

# PR proof

## PR body sections

```markdown
## QA
[What to exercise and what to expect; the gate results you saw]

## Proof
[One primary result, the kind the change calls for]
```

Proof is copied from the terminal or the simulator, never paraphrased:

- A bug: the test failing on `main` and passing on the branch, both outputs.
- Something a person sees: before and after screenshots attached to the PR, never
  committed. A PR that changes screens and shows none is not ready.
- A speed or cost claim: before and after numbers with the unit.
- A removal: the searches and crash/log signals showing nothing uses it.

What you cannot prove, say so and why, and give everything up to that point. Steps only a
person can do go in QA as a checklist. A risky change says how to undo it. Report only
results you saw.

## QA before pushing

Push and open the PR when the work is ready. Pause for a local QA handoff first only when the
user asked to QA first, or the change alters user-visible behavior they would want to see
running; then commit, summarize what to QA, and push after the go-ahead.

````
