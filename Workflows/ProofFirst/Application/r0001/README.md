# ProofFirst / Application / r0001

Based on: none
Author: tinocolight

The first revision. It makes general the method of a library that AI agents built in many releases (see `../README.md`).

## Changes

- The first revision of the workflow.
- The workflow is derived from `LimitedTokens/WebApp/r0003`. The files `STATE.md`, `HISTORY.md`, and `GLOSSARY.md` come from it, with small changes.
- New in `METHOD.md`: the proof first in each block, a release with a reference, the independent review with 11 questions, and the procedure to change a rule.
- New in `ENGINEERING.md`: the rules for code in five groups (correctness, reading, structure, performance, durability), with a table of limits.

## Upgrade from the base

No action. This revision has no base.

## Adopt the revision in a new project

1. Copy the contents of `kit/` into the root of the project repository.
2. In `AGENTS.md`, complete the section "Project facts".
3. In `workflow/ENGINEERING.md`, complete the commands in section 7 and the size budget in section 8.
4. Start a session with an AI agent. Tell the agent to read `AGENTS.md` and to start stage 0.
5. Stage 0 is "Adopt the method". The agent records the project in `workflow/STATE.md` before it changes code.
6. In stage 0, the agent creates the equal-output comparison and the time comparison. The first release is the reference.

## Adopt the revision in an existing project

Do the steps above. In stage 0, the agent makes an inventory of the project. The agent MUST NOT change working code in stage 0.
For each rule that the existing code breaks, the agent records the current count as a ceiling. The ceiling only goes down.

## Contents

```
kit/                     Extract into the root of the project.
  AGENTS.md              The entry point for all AI agents, with the protected rules (project-owned: never replace)
  CLAUDE.md              The entry point for Claude Code. It imports AGENTS.md (project-owned: never replace)
  workflow/
    METHOD.md            How the work is done: stages, proofs, releases, review, rule changes (replace on upgrade)
    ENGINEERING.md       The rules for code, the verification steps, and the limits (replace on upgrade)
    STATE.md             Where the project is, and what comes next (project-owned: never replace)
    HISTORY.md           The closed stages. Agents read it only for a specific question (project-owned: never replace)
    GLOSSARY.md          The words for the owner. Agents search it (project-owned: never replace)
```
