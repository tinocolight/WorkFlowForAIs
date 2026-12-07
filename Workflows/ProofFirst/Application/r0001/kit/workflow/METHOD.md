# METHOD.md: how the work is done

Read this file one time per session, before `STATE.md`. This file tells HOW to work.
`STATE.md` tells WHAT to do now. `ENGINEERING.md` tells how the code is written.

## 1. Terms

Use each term with this meaning only. Do not use a synonym.

| Term | Meaning |
| --- | --- |
| owner | The human who directs the project, decides the rules, and merges pull requests. |
| contributor | One AI agent that works in one branch. |
| reviewer | An AI agent that did not write the code that it reviews. |
| session | One continuous conversation between the owner and one contributor. |
| interaction | One reply of a contributor to one message of the owner. |
| stage | One unit of work with a number, a request, and a "done when" text. |
| block | One step of a stage. Each block ends with a commit and a push. |
| proof | A test that shows one behavior. It fails before its change and passes after the change. |
| structure change | A change to the code that keeps each result the same. For example: divide, rename, or move. |
| behavior change | A change to the code that changes a result, or adds a result. |
| release | A version of the application, with a version number, that the owner merges. |
| reference | The previous release. The time comparison and the equal-output comparison use it. |
| equal-output comparison | A program that runs the recorded cases and compares each output with the output of the reference. |
| time comparison | A program that measures each recorded case and compares the time with the time of the reference. |
| guard | A program that checks a rule of `ENGINEERING.md`. |
| ceiling | The maximum count of known violations of a rule, in one file or one function. It only goes down. |
| backlog item | One request that is not started. It has a number `B-NNN`. |

## 2. The files

| File | Question that the file answers | When an agent reads it | Who writes it |
| --- | --- | --- | --- |
| `AGENTS.md` | Where do I start? | First, in each session | The owner, or a stage that the owner requests |
| `workflow/METHOD.md` | How is the work done? | One time per session | A stage that the owner requests |
| `workflow/STATE.md` | Where is the project? What is next? | One time per session, after METHOD | Each contributor, during the work |
| `workflow/ENGINEERING.md` | How is the code written? | Before a change to code | A stage that the owner requests |
| `workflow/HISTORY.md` | What was decided, and why? | Only for a specific question | Each contributor, when a stage closes |
| `workflow/GLOSSARY.md` | Which word do I use for the owner? | Search only | Each contributor, when a new term appears |

## 3. People and branches

1. Each contributor works in its own branch only.
2. You MUST push after each block. Another session can continue from the push.
3. You MUST NOT push to `main`. You MUST NOT push to a branch of a different contributor.
4. The owner merges each pull request into `main`. A push without a pull request asks nothing of the owner.
5. Before you create a branch, examine the open pull requests. If one is open for your work, continue in its branch.
6. After the owner merges a pull request, start the next work in a new branch.

### Before you start work

1. Fetch all branches. If your branch has commits that you do not have, get them first.
2. If `main` has new commits, merge `main` into your branch.

## 4. A stage

### Open a stage

1. Find the highest stage number in all branches. Your stage number is that number plus one.
2. In `STATE.md`, section "Current stage", write the stage before any code:
   - the title, the number, and the text "(IN PROGRESS, YYYY-MM-DD)";
   - the request, as a summary of actions in your words (section 12);
   - "Done when:" and the results that a person or a program can check;
   - one checkbox for each block, and one checkbox for the close.
3. Commit and push the stage record.

### Do a block

A block is a structure change or a behavior change. It is never both (`ENGINEERING.md` section 2).

1. Write the proof first. For a structure change, the proof is the equal-output comparison.
2. Run the proof on the code before the change. Make sure that a new proof fails. Record the failure in `STATE.md`.
3. Make the change.
4. Run the proof again. Make sure that it passes.
5. Run the targeted verification (section 5).
6. Mark the checkbox of the block in `STATE.md`. Write the measured result next to the checkbox.
7. Commit and push. Start the commit title with `structure:` or `behavior:`, then the stage and the block.

If a program cannot check a behavior, write the steps of a manual check. Record the result before and after the change.

### Close a stage

1. Run the full verification (section 5).
2. Move the full stage text from `STATE.md` to the end of `HISTORY.md`. Use the format in `HISTORY.md`.
3. Add one line to the index at the start of `HISTORY.md`.
4. Add one line for the owner to the change log of the project.
5. Write "None." in the section "Current stage" of `STATE.md`.
6. Commit and push.

Only one stage is in progress in a branch at one time.

## 5. Verification

| When | What to run | Result |
| --- | --- | --- |
| After each block | The targeted verification: the build, the guards, and the tests of the changed parts. | "incomplete" if it passes. |
| Before each pull request | The full verification: all steps of `ENGINEERING.md` section 7. | "all pass", or "Do not merge yet". |

1. If you are not sure which tests a change touches, run all tests.
2. A change to a file that many parts use runs all tests.
3. A "Merge allowed" MUST follow a full verification that passed on the last commit.
4. Do not change the files of the project during a full verification. The verification reads the files during the run.
5. Run a long verification in the background. Prepare the next change in a scratch folder outside the project.

## 6. A release

A release is a set of closed stages that the owner merges with a new version number.
The reference is the previous release. Write its tag or its commit in `AGENTS.md`, "Project facts".

1. If the application has a public interface, use semantic versioning.
2. A minor release only adds. Each old result stays the same.
3. A major release can change or remove an old result. Each difference has a line in the change log.

Do these steps before the pull request of a release, in this order:

1. Close each stage (section 4).
2. Run the full verification on the last commit.
3. Run the equal-output comparison against the reference. Each old case MUST give the same output.
4. If an output changed, name the stage that changed it. Ask the owner to accept the difference.
5. Run the time comparison against the reference. Each case MUST stay below the threshold (`ENGINEERING.md` section 8).
6. If a case is above the threshold, run it again with more rounds. If the difference repeats, correct the cause or ask the owner.
7. Measure the size of the build. If it is above the budget (`ENGINEERING.md` section 8), ask the owner before the release.
8. Ask for the independent review (section 7). Correct each finding, or record it as a backlog item with the reason.
9. Write the version number, the change log, and the sizes.
10. Open the pull request (section 8).

After the merge, the new release is the reference. Write it in `AGENTS.md`, "Project facts", in the next branch.

## 7. Independent review

The author of the code has the same blind spots in the review. A reviewer with a different model has a different training.

1. The reviewer MUST be an agent that did not write the code of the release. If possible, use a different model.
2. Give the reviewer the difference from the reference, `ENGINEERING.md`, and the questions below.
3. Do not give the reviewer your opinion of the code. Give the facts and the files.
4. The reviewer answers each question with "yes" or "no", and the evidence: a file and a line, or a proof.
5. The reviewer names the three weakest points of the release, also if each answer is "yes".
6. The reviewer tells what a professor of programming would want to change before they give the top grade.
7. Record the review and the corrections in the stage, and in the pull request.

| Number | Question |
| --- | --- |
| Q1 | Does each new function do what it says, also at the limits: empty input, smallest input, input above the maximum, a value that is not a number, a time limit of zero? |
| Q2 | Does each module use only the modules before it? Does each new calculation function get data and return data, with no hidden state? (4.4, 4.6) |
| Q3 | Is each regular expression the correct tool? Does it have a name? Is its time always linear? (3.3) |
| Q4 | Does each design pattern solve a problem that exists? Is a block repeated in three places with no common function? (4.5) |
| Q5 | Is there no new dependency? Does each newer interface have a detection and an alternative? (6.1) |
| Q6 | Do the errors have codes at the entry? Is each catch either handled or explained? Is data never code? (2.3) |
| Q7 | Does the new code have one instruction per line? Can a reader understand each function without the other functions? (3.2) |
| Q8 | Does each line have a reason: no commented code, no code "for a possible case", and each optimization measured? (4.7) |
| Q9 | Does each number that decides have a name and a reason? Does each function keep the input of the caller unchanged? (4.3, 2.4) |
| Q10 | Does each new public function have the full contract: type, error codes, proofs of the limits, change log? (2.5) |
| Q11 | Is each commit a structure change or a behavior change, with the correct title and proof? (2.1) |

## 8. Pull requests

1. The first words of the description MUST be "Merge allowed" or "Do not merge yet".
2. "Merge allowed" means: the full verification passed on the last commit, and each stage is closed.
3. Write the results with numbers: tests, time against the reference, sizes, and the findings of the review.
4. If a decision belongs to the owner, write it in a section "For the owner". Give the options and your recommendation.
5. If a different branch changes the same lines, write the files and the resolution in the description.

## 9. Stop rules

1. If you do not find a file or a result that you expect, stop. Tell the owner what you expected and what you found.
2. You MUST NOT restart the project from zero.
3. If a decision belongs to the owner, stop and ask. Give the options and your recommendation.
4. If the owner gives a decision, record the decision and the date in your words (section 12).
5. If a proof does not fail before the change, the proof does not test the change. Write a different proof.

## 10. Sub-agents and tokens

Each line that an agent reads costs tokens in each session.

1. Read `METHOD.md` and `STATE.md` one time per session. Search a file before you read all of it.
2. Use the map of the project to find a file. Do not open files to find a file.
3. Do independent actions together, in one step.
4. If the context is almost full, write in `STATE.md` where you stopped. Commit and push.
5. The main agent plans, checks the results with the verification, and commits.
6. Give a simple task to a small model. Give a medium task to a small model, and its review to a second agent.
7. Do a large task yourself. Also do a task that needs the full project yourself.
8. Put the rules that apply in the text of the request. A sub-agent does not read the files of the workflow.
9. Do not accept the report of a sub-agent with no evidence. Run the proof yourself.
10. Before you start sub-agents, tell the owner the estimated cost. If the owner asked for sub-agents, this step does not apply.

## 11. Changes to the rules

The rules serve the project. A rule that causes friction with no benefit is a problem to report.

1. Each person or agent that knows the purpose of the project MAY propose a change to a rule, at any time.
2. A change adds a rule, removes a rule, or changes the text of a rule.
3. Write the rule, the change, and the reason in the proposal.
4. Give one reason: an important part of the project improves, or the last interactions showed a friction.
5. Give the examples that show the reason.
6. Send the proposal in the message to the owner, or in the section "For the owner" of the pull request.
7. Only the owner decides. Until the owner decides, obey the rule as it is.
8. If the owner accepts, change the rule, its guard, and the review questions in the same commit.
9. Record the decision and the date in `HISTORY.md`, section "Conversations".

## 12. Privacy

The files of the project can become public. Each commit stays in the Git history, also after a later commit deletes the text.

1. You MUST NOT copy a conversation into a file. Do not quote the owner or an AI.
2. Record a request or a decision as a summary of actions: "Add X", "Remove Y", "Use Z because W".
3. Remove personal details from the summary: names, places, dates of birth, health, money, and opinions about people.
4. Identify a person by role ("owner", "contributor"), by Git account name, or by a pseudonym. You MUST NOT write a real name.
5. You MUST NOT write email addresses, telephone numbers, postal addresses, passwords, or keys.
6. If personal information enters a commit, stop and tell the owner. A new commit does not remove it from the history.

## 13. Messages to the owner

1. Write in the language of the owner (`AGENTS.md`, "Project facts").
2. Use the words of `GLOSSARY.md`. Search the glossary before you name a part of the application.
3. Write the result first. Then write the evidence, with numbers.
4. If you need a decision, ask one question with options and your recommendation.
5. If you propose a change to a rule, use section 11.

## 14. Limits

| Limit | Value | Reason |
| --- | --- | --- |
| Lines in `STATE.md` | 450 | Each session reads the full file. |
| Questions of the independent review | 11 | Each question has one area of `ENGINEERING.md`. |
| Weak points in each review | 3 | A review with no weak point does not show what to improve. |
