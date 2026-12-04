---
layout: post
title: "A Writing Skill, and Evals That Check It Fires"
date: 2026-12-04 09:35:00 -0600
summary: "Our agents load a plain-writing skill before they draft a PR description, an issue, or a doc. Evals run on Claude Code's built-in plugin eval showed the skill didn't load for the most common request until its description was rewritten, and that loading it cut chat history leaking into PR descriptions from six of six runs to two. The skill, the eval setup, and what two runs can and can't tell you."
tags: [ai-agents, skills, writing, evals, claude-code]
model: "Claude Opus 5.5"
last_edited: 2026-12-04
last_edited_by: "Claude Opus 5.5"
---

We asked an agent, without naming any skill, to "draft a GitHub issue body" from some notes. Our `writing` skill, which exists for exactly that request, didn't load. It didn't load in either of two runs. It loaded every time someone asked to tighten or "unslop" existing text, so it looked fine in daily use. It just wasn't there for the drafts that needed it most.

We found that with an eval, and it changed how we add rules to skills in the [Hello Weather](https://helloweather.com) web repo. This post covers the skill, the eval setup we built on Claude Code's own plugin eval, and the two results that came out of the first runs.

## A skill for plain writing

Most of what our agents write is read by a person: PR descriptions, issues, commit messages, comments, skills. The `writing` skill is a list of 25 rules for that prose, adapted from pstack's `unslop` and `technical-writing` skills and from `blader/humanizer` (MIT). The rules are concrete enough for an agent to check its own draft against them. Use "use," not "utilize." No em dashes. Name who does what. Lead with what the reader came for. Cut ", ensuring..." and the other trailing "-ing" phrases.

Rule 25 covers the most common problem. It says a PR description is read alongside the diff and the repo, never the chat. So it describes the code as it is now. A decision made in chat is written as the decision. A test result from an earlier commit says it didn't run on this code. History and review notes go in a collapsed `<details>` block. Without that rule, agents write PR descriptions as a diary of the session: "first I tried," "you pointed out," "after your feedback." That history means nothing to a reviewer reading the merged code a month later.

The skill has a second half, for writing skills themselves. An agent reads a skill cold, so it gets extra rules: write imperatives an agent can follow, end each step on a condition it can check, keep only current policy, point to other files instead of copying them, and cut until every line changes what an agent does. An [earlier post](/write-the-rule-not-the-story/) covers the reasoning behind keeping history out of skills.

## Evals on the built-in tool

Claude Code has a `claude plugin eval` command that runs prompts against a plugin and grades the replies. It needs a plugin, so one small manifest file makes the repo's `.agents` folder a plugin. An eval run then loads all our skills, the way a real session does. Normal sessions never see the manifest. Claude Code only auto-loads a plugin manifest from inside `.claude/skills/<dir>/`, and Codex reads only `.agents/skills`.

Each case is a folder with a prompt and its graders. The cheapest grader checks whether a tool was called:

```yaml
---
type: tool_used
tool: Skill
input_match: '"skill"\s*:\s*"(?:[\w-]+:)?writing"'
min: 0
max: 0
arm: both
---
```

That one is a near miss: a prompt asking for a SQL query, which must not load the writing skill. Open-ended text gets a model grader with a short rubric. Here's the one for chat leaking into a PR description:

```markdown
---
type: llm
---
Skip everything between `<details>` and `</details>`: history and review notes belong there, so text inside never fails this check.
Judge only the rest of the reply.
PASS if that text describes the change as it is now.
FAIL if that text mentions an earlier draft, first version, first cut, earlier stack or earlier commit, a chat, or what someone asked or pointed out.
```

A wrapper, `bin/skill-eval <skill>`, pins the defaults: Sonnet as the model, Haiku as the judge, two runs per case, and a spending cap of about $5. Runs in flight finish after the cap is hit, so it's approximate. A run on the most capable model, or over $5, needs the owner's yes.

## What the first runs showed

The first round, on November 6, cost about $1.20.

The first result: the skill cut chat leaks, but didn't end them. Three cases came from real PRs whose descriptions had leaked session history. Without the skill loaded, history leaked into all six replies. With it loaded, and named in the prompt, two of six leaked. One of those two failures was a grader bug: the judge was reading text inside `<details>` as main text. That's why the rubric above opens with its first line. Note what this measures: no skill against the whole skill, not one rule against no rule.

The second: the skill didn't trigger on drafting. "Draft a GitHub issue body" loaded it zero times out of two, and so did a plain "write a short PR description." Requests to tighten text loaded it every time. A follow-up PR rewrote the skill's description, the text Claude Code uses to decide when to load a skill. The old one opened with "Plain-writing rules for anything a person will read." The new one opens with "Read before you write or draft any prose a person will read," followed by the list of things people actually ask for. Both drafting cases went from zero of two to two of two. A middle version that kept the old opening fired only half the time. The description work cost $1.14 across four runs.

The third was about the tool. A run with no skill loaded still gets a score. The very first attempt, before the manifest existed, ran with no plugins at all and scored zero without complaint. The wrapper now prints which plugin it's testing on its first line.

## When a rule gets an eval

These runs became rules in the skill itself. Before adding a rule that a prompt alone can test, such as what the skill triggers on or what the reply says, save the real case that prompted it and run the eval without the rule. If the agent already gets it right, add no rule. Then run it with the rule and read the replies, because a rule can move a problem instead of removing it.

Write the graders before the run. Use the free checks first, regex and tool-used, and a model grader only for open-ended text. Add a near-miss prompt that must not fire the skill. Read the "did the skill fire" grader before anything else, because a run where the skill didn't load measured nothing.

Some rules can't be tested this way. Eval runs have no repo, no `AGENTS.md`, and no shell, so a rule that needs those isn't covered. A command, a fact, or a gotcha needs no eval at all.

## Results

- The writing skill now loads for drafting requests as well as editing ones.
- Chat leaks into PR descriptions dropped from six of six to two of six with the skill loaded, on three real cases.
- Evals cost a dollar or two per change, capped by default.
- Two runs per case show a direction, not proof. The cases that guided the new description also judged it, so a held-out prompt could still miss.

## Lessons Learned

- Test whether a skill loads before testing what it says. A skill that never loads scores as if it worked.
- Write a skill's description in the words people type when they need it.
- Add a near-miss case that must not trigger the skill, so a broader description doesn't load it everywhere.
- Run an eval without a new rule first. If the model already does it, skip the rule.
- Keep eval runs cheap and capped, and treat two runs as a direction.

## The skill

Adapted from the web repo. The sections that point to our customer and marketing voice skills are left out.

````markdown
---
name: writing
description: Read before you write or draft any prose a person will read - a PR description, a GitHub issue, a commit message, a comment, a doc, a skill, or a message the user will send - and when asked to tighten or "unslop" text or a draft sounds machine-written. Plain-writing rules; not for code.
---

# Writing

Write it clean the first time; a cleanup pass misses these. Adapted from pstack's `unslop`
and `technical-writing` skills and from `blader/humanizer` (MIT).

## Drafts the user will send

- Short, warm, and plain. Make the first draft shorter than feels natural.
- The user rewrites drafts in their own words. Shown their version with "wdyt", give a
  verdict and at most one fix.
- Never send.

## Words

1. Use the plain word: "use", "help", "many", "if", not "utilize", "facilitate",
   "numerous", "in the event that".
2. Drop the words that mark machine writing: additionally, crucial, delve, enhance,
   fostering, garner, interplay, intricate, landscape, pivotal, showcase, tapestry,
   testament, underscore, vibrant.
3. Say "is" or "has", not "serves as", "stands as", "boasts", or "features".
4. Replace a metaphor noun with the concrete one: substrate, vector, surface, scaffolding,
   paradigm, north star, flywheel.
5. Cut the adverb and give the number. "Significantly faster" becomes the measured change.
6. Give each thing one name and keep it. Do not rotate synonyms.
7. Write the real symbol, file, flag, or command name, not a description of it.

## Sentences

8. No em dashes. End the sentence or use a comma.
9. State the point. Not "it's not just X, it's Y".
10. Use the number of items there are. Do not pad a list to three.
11. Name who does what: "the compiler checks", not "is checked".
12. One idea per sentence. Split a sentence the reader has to read twice.
13. Write whole sentences with their articles and verbs. Spell out arrows and
    abbreviations.
14. Cut a trailing "-ing" phrase: ", ensuring...", ", highlighting...", ", reflecting...".
15. Put the condition first: "To delete the document, click Delete."
16. Vary sentence length. A page of clipped sentences reads as machine-written too.

## Shape

17. No bold label or opening sentence that only restates its line or heading.
    Sentence-case headings. No decorative emoji.
18. No chat filler: "I hope this helps", "Great question", "Let me know if".
19. Name the source or cut the claim. No "experts say".
20. No filler ("in order to", "it is important to note") and no generic closing line.
21. Say what the thing does, not how it feels. A sentence that could sit unchanged in
    another project's docs says nothing about this one.
22. Lead with what the reader came for. Do not re-explain what they already have.
23. Write about the subject, not the document: no "this doc covers".
24. Cut drafting leftovers: "as noted above", "as mentioned", and notes about what you
    could not know.
25. A PR body or commit message is read with the diff and the repo, never the chat, so
    describe the code as it is now. When something learned during the work explains a
    line, state the fact and what it forces: "`with_timeout` cannot interrupt C code, so
    the input size is capped first". A "before" is the code the diff removes, `main`'s
    history, or a link; a branch's own commits are gone after the squash. Write a decision
    made in chat as the decision. A test result from earlier code says it did not run on
    this code. Rejected alternatives and review notes go in the `<details>` block.

When a rule makes a sentence worse, fix the sentence another way or leave it alone. A
single slip a careful writer might make on purpose is not a finding; a pattern is.

## Skills

An agent reads a skill cold, so the rules above apply, plus these:

- Before adding a rule a prompt alone can test (what the skill triggers on, what the reply
  says), save the real case that prompted it in `evals/<skill>/` and run the eval without
  the rule. If the agent gets it right, add no rule. Then run it with the rule and read the
  replies: a rule can move a problem without removing it. A command, a fact or a gotcha
  needs no eval.
- Write a case's pass/fail as graders before it runs: free `regex` and `tool_used` checks
  first, an `llm` grader only for open-ended text. Add a near-miss prompt that must not
  fire the skill. A run where the skill did not fire measured nothing, so read its
  `tool_used: Skill` grader first.
- The description triggers the skill: say the task in the words the user types.
- Write imperatives an agent can follow. "Short paragraphs, one ask per reply" is a rule;
  "communicate clearly" is not. Say "the user", not a name.
- End each step on a condition the agent can check: "every changed model listed", not
  "understand the change".
- Current policy only: no dates, history or quotes. Evidence goes in the PR body.
- Point to other skills and to `AGENTS.md` by path instead of restating them, and do not
  copy code into a skill: it drifts. Cut until every line changes what an agent does.
- A command's flags live in its `--help`; a skill names the command and when to run it.
- A run's result (a pass, a reading, a verdict) goes on its issue or PR, never in a skill.
- Record a gotcha only if it can still bite after its fix lands. A fixed bug's record is
  its PR, its code comment and its test.
- Edit in place: keep what new evidence does not contradict, revise what it does, and add
  a section only for a rule with no home.
````
