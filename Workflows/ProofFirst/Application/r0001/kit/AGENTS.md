# AGENTS.md

Workflow revision: ProofFirst/Application/r0001

This file is the entry point for each AI agent that works in this project. Read this file first.

## Key words

The words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY have the meanings in RFC 2119 and RFC 8174.
They have these meanings only when they are in capital letters.

## Start of a session

Do these steps at the start of each session, and after each loss of context:

1. Read `workflow/METHOD.md` from the start to the end.
2. Read `workflow/STATE.md` from the start to the end.
3. Before you change code, read `workflow/ENGINEERING.md` from the start to the end.
4. Run the start command (see "Project facts"). If it fails, stop and tell the owner.
5. Do steps 1 to 3 one time per session. If you read the files in this session, do not read them again.

Do not read these files at the start:

- `workflow/HISTORY.md`. Read it only to answer a specific question about a past decision. Start at its index.
- `workflow/GLOSSARY.md`. Search it for a word. Do not read all of it.
- The source files, one by one. Use the map of the project (see "Project facts") to find the file that you need.

## Rules that have no exceptions

Each rule has one explanation, in the file that the arrow shows.
A rule with an ID in square brackets is protected: only the owner changes it (`METHOD.md` section 11).

1. [V1] You MUST NOT push to `main`. The owner merges each pull request. → `METHOD.md` section 3.
2. [V2] You MUST write the proof before the change, and see the proof fail. → `METHOD.md` section 4.
3. [V3] A commit MUST change the structure or the behavior, not both. → `ENGINEERING.md` section 2.
4. [V4] A release MUST NOT be slower than the reference. → `METHOD.md` section 6.
5. [V5] An old result MUST NOT change if the owner did not accept the difference. → `METHOD.md` section 6.
6. [V6] An agent that did not write the code MUST review each release before the merge. → `METHOD.md` section 7.
7. [V7] Only the owner changes a rule. Until the owner decides, obey the rule as it is. → `METHOD.md` section 11.
8. [V8] You MUST NOT copy a conversation or personal information into a file. → `METHOD.md` section 12.
9. If you do not find what you expect, stop and tell the owner. You MUST NOT restart the project from zero. → `METHOD.md` section 9.

## Project facts

Complete this section when you adopt the method. Write "none" if a fact does not apply.

| Fact | Value |
| --- | --- |
| Project name | |
| Language for messages to the owner | |
| Default branch | `main` |
| Map of the project (one line for each file) | |
| Start command: the state of the project and the fast checks | |
| Build command | |
| Targeted verification command (after each block) | |
| Full verification command (before each pull request) | |
| Time comparison command (`ENGINEERING.md` section 5) | |
| Equal-output comparison command (`ENGINEERING.md` section 2) | |
| Reference: the previous release, as a Git tag or a commit | |
