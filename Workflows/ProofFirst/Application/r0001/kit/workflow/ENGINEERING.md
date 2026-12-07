# ENGINEERING.md: how the code is written

Read this file before you change code. The rules apply to new code, and to each function that a change touches.

## 1. The target and the guards

The target: code that a professor of programming would give the top grade, as the final project of a student.
The code must also last ten years with little maintenance.

1. A rule that only exists as text is forgotten. If a program can check a rule, a guard MUST check the rule.
2. The independent review checks each rule that has no guard (`METHOD.md` section 7).
3. Each guard runs in the verification. Each guard has a mutant: a small wrong change that the guard MUST detect.
4. If existing code breaks a rule, the guard records the count for each file or function as a ceiling.
5. The guard fails if a count goes above its ceiling. If a count goes below its ceiling, lower the ceiling.
6. The numbers of the rules do not change, because the commits and the pull requests cite them.
7. To change a rule, use `METHOD.md` section 11. Only the owner decides.

The values of the limits are in section 8. A rule names the limit. It does not repeat the value.

## 2. Correctness and contract

### 2.1 The proof first, and one kind of change in each commit

1. Each behavior change has a proof that failed before the change (`METHOD.md` section 4).
2. A commit is a structure change or a behavior change. It MUST NOT be both.
3. The proof of a structure change is the equal-output comparison: each output stays the same.
4. A structure change MUST NOT change the recorded outputs of the equal-output comparison.
5. The title of a commit that changes code starts with `structure:` or `behavior:`.

Reason: if one commit has both kinds, a difference in the outputs does not show if it was wanted or accidental.

### 2.2 Time limits and maximums

1. Each long loop checks the time limit of the call, at a regular count of iterations.
2. A loop with no check is a loop with no time limit.
3. Each list that grows with the input has a maximum with a name, for example the maximum count of candidates.

### 2.3 Errors have codes, and data is never code

1. A public function checks its inputs one time, at the entry. Internal functions trust their callers.
2. A public function fails with a public error code. It does not fail with an internal error of the language.
3. Each catch handles the error, or a comment tells why it ignores the error.
4. Do not run text as code. Do not use `eval`, or a constructor that makes a function from text.
5. Text that comes from outside goes into the user interface as text, not as markup.
6. The clock and random numbers MUST NOT change a result. A random generator has a seed.

### 2.4 The input of the caller does not change

1. A function MUST NOT change the data that the caller gives: arrays, buffers, and option objects.
2. To write, copy the data first.

### 2.5 A new public function has the full contract

1. It has a type, in the type file or in the documentation of the interface.
2. Its error codes are in the list of error codes, with their meanings.
3. It has proofs of the limits: empty input, smallest input, input above the maximum, a value that is not a number, a time limit of zero.
4. It has a line in the change log.
5. To remove an error code, or to change its meaning, make a major release.

## 3. Reading

### 3.1 Comments tell why

1. A comment tells why the code does something. The code tells what it does.
2. Each section of a file starts with a map: the parts of the section, in order.
3. Do not write a version number in a comment. Git and the change log record versions.

### 3.2 Lines that a person can read, and names that tell

1. A line of code has a maximum length (section 8). A comment at the end of the line does not count.
2. Write one instruction on each line. A short condition with its return counts as one instruction.
3. Put braces around each block of more than one instruction. Use one indentation size in the project.
4. Do not put a conditional expression inside a different conditional expression.
5. Return early. Do not nest a condition when a return can end the function.
6. Use a name of one letter only for an index, a coordinate, a size, or a short-lived value (section 8).
7. If a value goes to a different function, or is a field of an object, give it a full word.
8. A function uses one language for its names. Do not mix two languages in one function.
9. Do not reformat an existing function line by line. Divide it into steps. Each new step obeys this rule.

### 3.3 Regular expressions only for text, and with a name

1. Use a regular expression only to read text. Do not use it for data that has a structure.
2. If a simple text function is sufficient, use the simple text function. For example: starts with, includes, or split.
3. Put each regular expression in a constant with a name.
4. Above the constant, write one example that matches and one example that does not match.
5. Do not nest a repeat inside a different repeat, for example `(a+)+`. The time can grow exponentially.
6. Build a regular expression from constants only. You MUST NOT build it from the text of the caller.

## 4. Structure

### 4.1 Short functions

A function has a maximum of lines, of complexity, of nesting depth, and of parameters (section 8).
If a function needs more parameters, give one object.

### 4.2 No function becomes worse

1. An existing function MUST NOT become worse than in the reference. The measures are those of rules 3.2 and 4.1.
2. Measure the reference and the new code with the same program, in the same way.
3. A function that you divide into steps counts as new. Each step obeys rule 4.1.

### 4.3 Constants with a name and a reason

1. A number that decides (a limit, a time, a size) goes into the settings of the project, with its reason.
2. A number of a published formula stays in the line, with a comment that names the formula.
3. Do not add state at the level of a module. If you must add state, write who reads it and who writes it.

### 4.4 Layers

1. Each module has a position in the layer order. The build file lists the order.
2. A module MUST use only the modules that come before it in the order.
3. If a module needs a function from a later module, the later module gives the function as a parameter.

### 4.5 A design pattern only for a problem that exists

1. Add a design pattern only when its problem exists in the code now. Do not add it for a possible future.
2. The problem exists in two cases: the same block is in three places, or a type condition has four branches.
3. The map of the section names the pattern and the problem that it solves.
4. If a function is sufficient, do not write a class.

### 4.6 A pure core, and the effects at the edge

1. A calculation function gets data and returns data. It does not read hidden state.
2. The user interface, the files, the network, and the caches stay in the public functions and their helpers.
3. Only the check of the time limit (2.2) and the time sensors (5.1) read the clock.
4. If a new function must keep state, put the state in a context object. Give the context as a parameter.

Reason: a pure function is easy to understand, to prove, and to change alone, by a person or by an AI.

### 4.7 Each line has a reason

1. Do not keep code in comments. Git keeps the old code.
2. Do not add a branch or an option for a case that nobody has. A new option has a written use case.
3. Do not remove a public option in a minor release.
4. An optimization that makes the code more difficult to read needs a measured gain above the threshold (section 8).
5. Write the measured gain in the comment above the optimization.
6. An optimization MUST NOT change an output, and MUST NOT increase the memory above the budget.

## 5. Performance

### 5.1 A time sensor for each new block of work

1. Each new block of work has a time sensor with the name of its function.
2. A sensor that is off costs one condition.
3. With the sensors on, the times of the sensors add up to the time of the call.
4. If one sensor has a large part of the time, divide it into sensors for its steps.
5. A sensor measures synchronous code only. Close the sensor before each wait, and open it again after the wait.

### 5.2 Nothing slower

1. The time comparison measures each recorded case, and compares it with the reference.
2. A case is slower if the difference is above the threshold (section 8), in time and in percentage.
3. If a case is slower, run it again with more rounds. One slow run can be noise.
4. If the difference repeats, it is a regression. Correct the cause, or ask the owner.

## 6. Durability

### 6.1 The minimum of dependencies, and stable interfaces

1. Use the standard library of the language and of the platform first.
2. A new dependency, or a new tool for the tests, needs a decision of the owner.
3. If you use a newer interface of the platform, detect it, and give an alternative.
4. The application does not use the network, if the network is not part of its purpose.

## 7. Verification steps

The full verification runs these steps, in this order. Complete the commands for the project.

| Step | What it checks | Command |
| --- | --- | --- |
| Build | The application builds. | |
| Generated files | The generated files are current. Nobody edits a generated file by hand. | |
| Guards | Each rule of this file that has a guard, with its ceilings. | |
| Guard mutants | Each guard detects its mutants. | |
| Tests | All proofs pass. | |
| Equal-output comparison | Each old case gives the output of the reference (2.1). | |
| Time comparison | No case is slower than the reference (5.2). | |
| No change | The steps did not change files that Git tracks. | |

The targeted verification runs the build, the guards, and the tests of the changed parts (`METHOD.md` section 5).

## 8. Limits

These are the starting values. A project can change a value with the procedure of `METHOD.md` section 11.

| Limit | Value | Rule | Reason |
| --- | --- | --- | --- |
| Characters in a line of code | 120 | 3.2 | A long line hides several instructions, and the count of lines does not show it. |
| Lines in the life of a one-letter name | 10 | 3.2 | After some lines, the reader forgets what the letter means. |
| Lines in a function | 60 | 4.1 | A reader can see the full function on one screen. |
| Complexity of a function (count of paths) | 25 | 4.1 | Each path needs a proof. |
| Nesting depth in a function | 5 | 4.1 | A deep block is difficult to follow. |
| Parameters of a function | 6 | 4.1 | More parameters are easy to give in the wrong order. |
| Time comparison: threshold in percentage | 10 % | 5.2, 4.7 | A smaller difference is usually noise. |
| Time comparison: threshold in time | 20 ms | 5.2, 4.7 | A difference in a short case is usually noise. |
| Size of the build | | `METHOD.md` section 6 | Write the budget of the project. |
