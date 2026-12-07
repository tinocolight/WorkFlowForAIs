# ProofFirst workflow

Derived from: LimitedTokens/WebApp/r0003

ProofFirst is a general workflow for an application that AI agents build and change.
It is for any language and any platform.
A human owner directs the work, decides each rule, and merges each pull request.
The workflow keeps the code correct, fast, and easy to change for ten years or more.

## Problem

- An AI agent writes code fast, for the current request. The code can work now and be difficult to change later.
- An agent that reviews its own work has the same blind spots as the author of the work.
- A change can make a different part slower, or change an old result. Often, nobody sees the difference.
- A rule that only exists as text is forgotten. A rule that never changes can become wrong for the project.
- The owner cannot read all the code. The owner needs a clear decision for each merge, in words that the owner knows.

## Solution in summary

- Each change starts with a proof: a test that fails before the change and passes after the change.
- A change of structure and a change of behavior go into different commits.
- Programs check each rule that a program can check. A ceiling records the known violations, and it only goes down.
- Before each release, a program compares the time and the outputs with the previous release.
- A different agent reviews each release with a fixed list of questions. If possible, the reviewer is a different model.
- Each person or agent can propose a change to a rule, with the reason. Only the owner decides.

## Claims

An evaluation of this workflow SHOULD report on these claims in the fields Strength and Problem:

1. Each change of behavior has a proof that failed before the change.
2. No release is slower than the previous release. Old results change only after a decision of the owner.
3. The independent review finds errors that the author did not find.
4. A new agent can find and change a function with no help from the owner.

The stage of the workflow follows the rules of the collector (`CONTRIBUTING.md`, section 9).

## Style

The collector does not judge the style. The table tells users, and the check of new revisions (`CONTRIBUTING.md`, section 5).

| Practice | Declared |
| --- | --- |
| Pushes directly to main | no |
| Uses force push | no |
| Skips or disables tests | no |
| Installs from the network | no |
| Bypasses permission prompts | no |
| Deletes files outside the project | no |
| Sends data to external services | no |

## Targets

| Target | Meaning |
| --- | --- |
| `Application/` | An application or a library of any kind, built and changed by AI agents. |
