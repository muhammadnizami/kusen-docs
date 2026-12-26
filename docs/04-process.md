# Process

*Status: approved by the owner on 26 December 2026.*

Kusen uses ordered milestones without dates, and a Kanban board inside each one. Waterfall does not fit, because much of Windows' behaviour is undocumented and only shows up in tests. Sprints do not fit either: they coordinate a team around a calendar, and there is no team here.

## Roles

| Role | Who | Job |
|---|---|---|
| Owner | A person | Sets direction, approves each FSD chapter, tries each milestone |
| Builder | One Claude session | As analyst, writes the specification. As developer, writes the tests, code and documentation |
| Auditor | A separate Claude session | Reads the specification, the code and the tests in full and reports where they disagree. Changes nothing |
| QA | Another separate Claude session | Works out the expected answers from the specification before it sees the code or its tests. Then tests the result and tries to break it |
| Extra builders | More Claude sessions | Build separate parts at the same time, never in the same files |

The builder is analyst and developer in one, so there is no hand-over between the two. The split that matters is that nobody approves their own work. The Auditor and QA each start fresh, and neither sees the builder's reasoning or the other's report. The builder may start all these sessions without asking.

Expected answers never come from the code being tested. They come from real Windows or, where Windows has no counterpart, from the specification.

## The board

[The board](https://github.com/users/muhammadnizami/projects/2/views/2) shows every work item in one of these columns:

| Column | Meaning |
|---|---|
| Spec | The FSD section is being written |
| Ready | The owner approved it, and work can start |
| Building | Tests and code are being written |
| Audit | A separate session is comparing specification, code and tests |
| QA | Another separate session is testing it |
| Done | Everything below is true |

At most two items are between Ready and Done at the same time. A closed item moves to Done by itself. This command moves one to another column:

```
gh project item-edit 2 --owner muhammadnizami --url <link to the work item> --field Status --value QA
```

## When an item is done

1. Its FSD section says what it does and how to check it.
2. Its tests were written from the FSD section and run automatically.
3. The tests give the same result on Windows and on Kusen, or the difference is listed as known.
4. The Auditor compared specification, code and tests, and every finding is settled.
5. QA passed it.
6. The documentation is up to date and the evidence is published.

A fixed bug always comes with a test that would have caught it. The test is written first, and it has to fail before the fix is made. A test that has never failed may not test the bug at all.

## The audit

The Auditor follows every requirement to its code and tests, and every piece of code and every test back to a requirement. It covers every requirement, every branch and every error case, but not every possible path. Each finding names a file and a line, and the report says what was not checked.

Each item gets an audit of what changed. Once per milestone, the Auditor looks at everything.

| Finding | Who acts |
|---|---|
| A requirement has no code or no test | The developer adds it |
| No requirement asks for a piece of code | The analyst adds a requirement, or the code goes |
| A test expects something else than the specification | The developer corrects the test. If the specification is unclear, the analyst goes first |
| Code and tests agree, but the specification says something else | The analyst decides which is right, never the developer alone |
| A technical difference that users do not notice | The developer decides |

Because one session is analyst and developer, every change to what an approved chapter promises goes to the owner.

An audit cannot find a mistake that specification, code and tests share. Real Windows and the owner's approval cover that.

## Reviewing and merging

Code goes through a pull request, in this order: build, audit, fix, QA, merge. The builder merges it once the automatic tests pass, every finding of the audit is settled and QA has passed it. Merging has no role of its own, because nothing is left to decide by then. Documents and skills go in directly, after the automatic safety check.

## Approvals while the owner is away

The builder may decide and carry on, marks the choice "owner to confirm" and keeps a list. The builder never does this for anything that touches the owner's computers or accounts. Those steps wait.

## Evidence

- **Every item** gets a short report: what was tested, the steps, what Windows did, what Kusen did, and pass or fail.
- **Text output is published as text,** in a file next to the report. A picture of text shows nothing more, and nobody can search or copy it.
- **Screenshots show the user interface:** a window, the desktop or a message, in the state that a check is about.
- **Every milestone** gets a summary page and, from milestone 1, a short recording.
- **Failures stay in the report,** with a link to the work item that will fix them.
- **Windows results are published as text.** Microsoft only allows whole, unedited screenshots of Windows, and a screenshot of someone's PC can show personal things.
- Reports go in [`evidence/`](../evidence/). Large files are attached to GitHub releases.

## After each milestone

The builder writes down what went wrong, updates the skills so it does not happen again, and reports how much of the budget the milestone used. The owner then decides on the next one.
