# First audit, 26 December 2026

**Pass, after fixes.** Tested: the [comparison test](../../fsd/001-comparison-test.md) and the [safety check](../../fsd/003-safety-check.md). Work item: [14](https://github.com/muhammadnizami/kusen/issues/14). Commit: [`aedceea`](https://github.com/muhammadnizami/kusen/commit/aedceea).

| Step | Who | Result |
|---|---|---|
| Audit of milestone 0 | Auditor | 31 findings. The worst: a secret in a file name was printed in GitHub's public log |
| Fixes | Builder | A failing test first, then the fix. The gaps in both chapters are closed |
| Audit of the changes | A new Auditor, another AI model | 14 more findings, such as renamed cursor files that passed. Settled |
| QA, first round | A new tester | All 18 checks passed. Two gaps had to be fixed before merging: usual forms of passwords in code and Markdown, and blank or broken details in the comparison |
| QA, second round | The same tester | Pass. The tester removed 29 protections one by one in both rounds, and a test noticed each one |
| [Run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/51909592765) | | 93 tool tests pass. Kusen behaves like Windows in 40 of 41 cases, as before |

## What is not perfect

- The safety check misses some rare forms and stops some harmless text. [Work item 16](https://github.com/muhammadnizami/kusen/issues/16) lists them.
- Four protections have no test yet, and two rare mistakes in the test tools are open. [Work item 10](https://github.com/muhammadnizami/kusen/issues/10) lists them.
- The tester read the results of the virtual machine but did not operate it.
