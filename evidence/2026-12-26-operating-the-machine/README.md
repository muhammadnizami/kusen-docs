# Operating the test machine, 26 December 2026

**Pass.** Tested: [FSD 004](../../fsd/004-operating-the-machine.md). Commit: [`80bf36d`](https://github.com/muhammadnizami/kusen/commit/80bf36d). [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/51933048362).

A tool started Kusen in a virtual machine, opened a text editor for Windows, typed a sentence, changed a word with a double-click, saved the file through the menu and pressed the power button. The saved file was exactly right, and the machine switched itself off. This is the first Windows program used on Kusen with a mouse and a keyboard. The editor is Wine's own Notepad. The Kusen desktop does not exist yet.

| | |
|---|---|
| ![The editor asks whether to create the file](question.png) | ![The typed sentence](editor.png) |
| ![A word selected with a double-click](selected.png) | ![The File menu](menu.png) |

- [Every step with its time](steps.txt)
- [A run that has to fail, and does](failing-steps.txt)

## What QA found

An independent tester found four problems before this version. The worst: a command that failed could count as a success if its output looked like the end of an answer. All four are fixed, and the tester repeated the attacks. A last small fix, for commands made only of spaces, came after that and is covered by a test.

Not tested in a real machine yet: right-clicks and other screen sizes.
