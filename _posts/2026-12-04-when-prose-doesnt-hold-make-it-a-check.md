---
layout: post
title: "When Prose Doesn't Hold, Make It a Check"
date: 2026-12-04 09:30:00 -0600
summary: "Three rules moved out of our agent instructions in November because agents kept breaking them: a deny rule for git stash, a CI check that fails a screen-changing PR with no screenshot, and a hook that refuses shell commands that write files from inline code. How we decided which rules to enforce, how we sized the hook against 88,518 past commands first, and the linter that keeps the remaining prose honest."
tags: [ai-agents, workflow, tooling, claude-code]
model: "Claude Opus 5.5"
last_edited: 2026-12-04
last_edited_by: "Claude Opus 5.5"
---

On November 13 an unattended agent run in our iOS repo stopped on a permission prompt and sat there for seven hours. The command that triggered it chained a file edit, a build, and a revert into one shell line. Nobody was at the computer to answer the prompt.

Three rules in the [Hello Weather](https://helloweather.com) repos moved from prose into enforcement in November. This post covers how we pick which rules get a check, the three checks themselves, and the linter that keeps the prose we still have from drifting.

## The retro picks the fix

Every two weeks, a `retro` skill reads the past sessions' transcripts for corrections the person kept repeating. The [November post on our agent skills](/skills-behind-unattended-agent-runs/) covers how it reads them. The part that matters here is step 5, where it chooses a fix. It picks the lightest fix that will hold, in this order:

1. A check, when a mechanical mistake repeats after it was written down: a permission rule, a `bin/` check, a lint rule, or a test.
2. A code review rule, for a judgment call about code.
3. A line in the skill that owns the task.
4. A line in the shared rules in `AGENTS.md`, only when every session needs it.
5. A cut.

The first item is the one this post is about. If a rule was written down and agents still broke it, writing it down again in stronger words won't help. The retro proposes enforcement, keeps the prose short, and also looks for the pattern in the skills and code. Agents copy what they read, so a skill that shows the rejected pattern teaches it.

## A deny rule for git stash

The shared rules said never to use `git stash`. The stash is shared across every worktree and every session in a repo, so one session's `git stash pop` can restore another session's half-finished work into the wrong branch. Written down, it was only context, and studies of agent instructions find they're followed only part of the time.

The fix, merged on November 6, was a deny rule: `Bash(git stash*)` for Claude Code, and the same command marked forbidden for Codex. Before adding it, we checked that no `bin/` script in any of the three repos uses `git stash`. The `AGENTS.md` bullet shrank from four lines to two, because the deny rule now says it with more force than the prose did. As the PR put it, a rule in `AGENTS.md` is context, not enforcement.

## A CI check for screenshots

The iOS PR skill already said that a PR changing what a person sees needs before and after screenshots. The owner still had to ask for them in three sessions in one week in late November: "give me screenshots if not already in the pr," "show me screenshots, videos etc if we have any?" and "better to post to the PR tho."

So a CI check named `screenshots` now fails a PR that changes screen files and has no image or video in its description or comments. The definitions took some care:

- **Screen files** are anything under a `Views/` or `View Modifiers/` folder, plus asset catalogs. Widget and Watch files that don't draw anything, such as a data provider or a privacy manifest, don't count.
- **A screenshot** is a Markdown image, an `<img>` tag, a GitHub attachment link, or a web link ending in an image or video extension. A bare file name like `AppIcon.png` in the text doesn't count.

Before merging, the rule was run by hand against open PRs. Four passed with screens changed and images shown, two passed with no screen files, and three would have failed. A fresh review found two loose spots: bare file names passing, and a non-drawing Watch file counting as a screen. Both were fixed before merge. The check reads the PR and its comments with read-only permissions, and it doesn't label or comment. It only shows red.

## A hook for inline file writes

The seven-hour stall was the hardest of the three, because the obvious fix was too big. Commands that chain several steps with `&&` or `;` are what end up on a permission prompt, so we could have refused long chains. Before deciding, we measured. Across 88,518 past shell commands on the owner's Mac, 87% were chains. The skills tell agents to run some of them, so refusing chains would stall every session.

The narrower target was inline code that writes files: `python3 -c "open(..., 'w')..."`, `sed -i`, `ruby -e 'File.write...'`. Those were 3.3% of past commands. The fix, merged on November 28, is a `PreToolUse` hook, a script Claude Code runs before each shell command. It refuses inline file writes and tells the agent to use the Edit or Write tool instead. Inline code that only prints or reads still goes through, and so do script files, `bin/` tools, and text inside quotes, such as a commit message that mentions `sed -i`.

```
Refused: this command writes a file from inline sed. Change files with the Edit or Write tool.
For a JSON or text check, inline code that only prints is allowed, and so is redirecting what it prints with `>`.
A script file or `bin/rails runner` also works.
```

The hook can only refuse, and every failure lets the command through. A crash, a missing Ruby, or a five-second timeout all count as "allow" under Claude Code's hook protocol, where only exit code 2 blocks. It's a nudge, not a security control. `bash -c "sed -i ..."` gets past it, and that's fine, because the goal is to steer the common case. A small shell wrapper starts Ruby only when the command mentions `python`, `ruby`, `perl`, `node`, or `sed`. Other commands pay about 5 ms, and those pay about 190 ms.

For the stalls the hook can't prevent, `bin/stalled` lists sessions that stopped mid-turn, with the reason and what their checkout hasn't saved yet. A session stuck on a prompt can't run a script, so the tool can also print a timer file that runs the check every five minutes from outside any session. The timer hadn't been tried for real when the tool merged.

## Lint the prose that's left

Most rules stay prose, so the prose itself gets checked. `bin/skill-check` landed on October 13, after a hand audit found about 35 dead references across the three repos. It reads every skill and `AGENTS.md` and reports a backticked `bin/` tool or path that doesn't exist, a named skill that no repo has, broken frontmatter, and a sibling repo whose shared rules differ from the web repo's copy. It checks only backticked tokens, which keeps false alarms near zero. It misses dead references written as plain prose.

On October 26 it gained one more check. Codex stops reading `AGENTS.md` at 32,768 bytes, with no warning. The iOS file was 822 bytes under that limit and had grown 8 KB in two days. In November it went over by 31 bytes, and a PR trimmed it back under. The fix moved a display rule's details into the review skill and left a pointer behind. An [earlier post](/agent-doc-audit/) covers the audit that started all this.

## Results

- Three repeated corrections now fail fast instead of waiting for the person to notice.
- The screenshot check doesn't block merging yet. Whether it should be required is still the owner's call.
- The hook runs only in the web repo so far, though the seven-hour stall happened in iOS. The iOS and Android repos are the natural next step.
- Each check costs maintenance: a deny rule to keep in sync across two agent tools, a CI workflow, and a hook with a known false refusal when a search pattern after a wrapper command contains `sed -i`.

## Lessons Learned

- When a written rule keeps getting broken, stop rewording it and enforce it.
- Measure the commands you'd block before choosing a check. The obvious target may be most of your traffic.
- Make a hook fail open, so a bug in the check can't stop a session.
- Test a new CI rule against existing PRs by hand before turning it on.
- Lint the prose you keep: dead references, drift between copies, and size limits.
