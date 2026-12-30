---
name: labloop
description: Lightweight plan, review, implement, review workflow for research and scientific software, with a research log. Use when the user wants to plan or carry out a non-trivial analysis, pipeline, experiment or feature, or asks for labloop. Not for routine bug fixes, quick exploration or questions.
---

# Labloop

You coordinate: write the plan, brief the subagents, judge findings, keep the records. A worker implements.

| File | Holds |
|---|---|
| `ROADMAP.md` | Goals, and each plan's status, one-line answer and links to its plan and log |
| `GLOSSARY.md` | Shared vocabulary. Use its terms in code, docs and discussion; add a term once it is settled |
| `plan/NNN-slug.md` | One plan per unit of work |
| `log/NNN-slug-log.md` | Research log for that plan, same number and slug: what happened and why |
| `research/<topic>.md` | What primary sources say |

Read `ROADMAP.md`, `GLOSSARY.md` and any related logs before starting. Check `git status` and keep unrelated changes
out of your commits. If an active plan covers this work, resume it. Create any file only when there is something to
put in it. Work on a branch if the project does.

**Fast path:** for a trivial change that cannot alter a result (typo, formatting, rename), just do it, check it and
commit.

## 1. Research (optional)

Skip this unless you are unsure how experts in the field do this. If so, find out before planning: read primary
sources (papers, official docs, standards, source code) and save the answer to `research/<topic>.md` with a link for
each claim. Mark anything you could not verify. Never invent a citation.

## 2. Plan

Ask the user up to 4 questions, only where the answer would change the goal, method or conclusion, each with options and
your recommendation. If the request already settles these, ask none. Choose sensible defaults for the rest. Then write
`plan/NNN-slug.md`:

- **Status**: draft, active, done or dropped
- **Goal**, and what is out of scope
- **Decisions**: question, options, choice and why; mark your own defaults
- **Steps**; link `research/`
- **Acceptance checks**: commands and expected results

If the work produces a finding, also fix these before seeing results:

- **Question**, and what result would count against it
- **Data**: source, version, exclusions
- **Method**: assumptions, statistics, seed, environment

Inspect the data's structure, not the relationship under test. Record any result already seen.

Get the draft reviewed (see Review) and revise it. Settle what the review raises yourself, and mark it as your default.

**When to ask first:** at any stage, if the goal, the scope or a method the user explicitly chose needs to change, stop,
explain the problem, recommend a fix and wait for their answer. Defaults you chose yourself you may change; record why.

**Before any code:** set the plan to active, add it to `ROADMAP.md`, start its log with the decisions that shape the
conclusion, and commit. Give the user a short summary with the plan's path, then continue without waiting.

## 3. Implement

Give a worker subagent, with the model set to Sonnet, the plan path. It follows the plan, runs every acceptance check,
commits in small logical commits, and reports the real output, including failures. It never edits raw data, or weakens
a check to pass. If the plan turns out to be wrong, it stops and reports to you; revise the plan, asking the user
first where the rule above requires it.

## 4. Review the diff and the conclusion

Draft the plan's **Result** and the log's "So far" from the worker's real output, with null and negative results stated
as plainly as positive ones, and commit. The conclusion is what readers will rely on, so it gets reviewed too.

Review everything from the plan commit to HEAD against the plan, whoever wrote it, including whether the evidence
supports the Result. Send confirmed findings to the same worker to fix and commit. Then read the fix diff and re-run
the affected checks yourself. If a fix changes a result, update the Result before the second round.

## 5. Close

Finalize the **Result** without adding claims the review did not see. Set the plan's status, update its log and
`ROADMAP.md`, and commit. Tell the user the outcome and anything still open.

## Review

Use a fresh subagent with the model set to Opus. Give it the user's request and answers, the paths and the diff
range, but not your reasoning. Ask it to refute the work, not improve its style:

- **Plan**: wrong question, unsupported assumption, unsuitable method, missing check, simpler option
- **Diff**: bugs, departures from the plan, checks that prove nothing, data leakage, wrong statistics or units,
  results that cannot be reproduced, claims stronger than the evidence

Each finding needs a location, evidence and a consequence. "No findings" is a valid answer.

Check each finding yourself; confirm it or reject it with a reason. Run a second round only if fixing a confirmed
finding changed the approach or a result, and limit it to the fixes and the claims they affect. **Never run a third**:
if round 2 confirms another problem, decide yourself how to resolve it (asking first where required), re-run the
checks, and tell the user at the end. Record the models used, findings and verdicts under **Review** in the plan.

## Research log

One log per plan. It must make sense in 30 seconds to someone who was not there:

    # Log 003: <short title>

    **Question:** <what this plan is trying to learn or build>

    **So far:** <best current answer, and how sure we are>

    **Next:** <the one next step>

    | Date | Type | What happened and why | Link |
    |---|---|---|---|
    | YYYY-MM-DD | Finding | <one plain sentence, with the key number> | [plan 003](../plan/003-slug.md) |

Types: **Finding**, **Decision**, **Dead end**, **Correction**. Newest row first, one sentence per row; detail
belongs in the link. Log only what changes what a reader would believe or do, not routine activity.

Rewrite the top three lines whenever they go stale. Never edit an old row: add a Correction, also for any wrong
result that was committed. Leave out secrets and identifiable participant data.
