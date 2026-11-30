---
name: project-bootstrap
description: Set up a new project folder with AGENTS.md, DECISIONS.md and CLAUDE.md (working rules plus a decision log). Use when the user says "set up this folder", "bootstrap this project", "new project", or invokes /project-bootstrap.
---

# Project Bootstrap

Create the standard agent files in the current folder. Never overwrite anything.

## Workflow

1. **Check the folder.** List the current directory. Note which of `AGENTS.md`,
   `DECISIONS.md`, `CLAUDE.md` already exist. Existing files are never replaced,
   edited or deleted; tell the user which ones you skipped.
2. **Ask briefly** (one short question each, skip any the user already answered):
   - Project name (default: the folder name)
   - One-line description or goal (may be "not decided yet")
3. **Create only the missing files** using the templates below. Fill in the name,
   today's date and anything the user told you. Put only things the user clearly
   stated under "Agreed"; put suggestions and unknowns under "Open questions".
4. **Report** what was created, what was skipped, and the single next step.
   Do not write any project code.

## Template: AGENTS.md

```markdown
# AGENTS.md — working rules for <name>

These rules apply to every coding agent working in this folder.

## Project
- <one-line description>. See DECISIONS.md for what is agreed and what is open.

## Memory of decisions
- Read DECISIONS.md at the start of every session and again after any context compaction.
- Record decisions in DECISIONS.md as soon as they are made, not at the end.
  - Agreed: only things the owner explicitly agreed to.
  - Rejected: options turned down, with a short reason.
  - Open questions: anything suggested but not yet agreed.
  - Where we stopped: what is done, what is in progress, and the exact next action, so a new session can continue.
  - Next step: the single next thing to do.
- Never move an item to "Agreed" on your own judgment.

## How to work
- Show a plan before any big change and wait for approval.
- Make small changes and test each one before moving on.
- Ask before adding dependencies, deleting files, or touching real data.
- Never store secrets (API keys, tokens, passwords) in the repo.
- Don't disable tests, skip checks, or hide errors. Fix the cause or report it.
- If something is unclear, ask instead of guessing.
```

## Template: DECISIONS.md

```markdown
# DECISIONS.md — <name>

Last updated: <today>

## Agreed
- <only what the user stated>

## Rejected
- (none yet)

## Open questions
- <unknowns and suggestions, e.g. goal, scope, tech>

## Where we stopped
- (nothing in progress yet)

## Next step
- <one concrete next step>
```

## Template: CLAUDE.md

```markdown
@AGENTS.md
```
