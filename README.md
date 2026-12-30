# labloop

A lightweight [Claude Code](https://claude.com/claude-code) skill for research and scientific software. Plans and
code are each challenged by a fresh reviewer, and a short research log shows anyone where the work stands.

1. **Research** (optional): read primary sources, only when unsure how the field does it
2. **Plan**: Claude asks you up to 4 key questions, writes the plan, and a reviewer challenges it. Work then continues
   without waiting, unless your goal, scope or chosen method needs to change
3. **Implement**: a worker agent codes, runs the acceptance checks and commits
4. **Review the diff and the drafted conclusion**, and the worker fixes confirmed findings
5. **Close**: finalize the result, including negative ones

Each review runs once, with a second round only when needed.

## Install

```bash
npx skills add tingtmu/labloop -g -a claude-code
```

Use `-p` instead of `-g` to install it in the current project only. To update later: `npx skills update labloop -g`.

Then, in your research repo, run `/labloop <what you want to do>`.

## Files it keeps in your repo

| File | Holds |
|---|---|
| `ROADMAP.md` | Start here: goals, and each plan's status, answer and links |
| `GLOSSARY.md` | Shared vocabulary |
| `plan/NNN-slug.md` | One plan per unit of work, with its reviews and result |
| `log/NNN-slug-log.md` | One short log per plan: question, answer so far, next step, and dated findings, decisions, dead ends and corrections |
| `research/<topic>.md` | Notes from primary sources, with links |

The logs are a readable record, not a compliance-grade audit trail.

## License

MIT
