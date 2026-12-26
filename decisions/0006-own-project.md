# 6. Keep Kusen a project of its own

**Status:** accepted, 26 December 2026

**Context.** [Stained Glass OS](https://github.com/Stained-Glass-OS/stained-glass) has nearly the same idea: Debian, Wine and a Windows-like desktop, mostly written by AI. It started in September 2026 and is ahead of Kusen. By its own description it boots, installs next to Windows and has a Start menu, a taskbar, a file manager and settings, but is not ready for daily use. We have not tried it.

We could build on it, or continue on our own. The licences decide:

| Part of Stained Glass OS | Licence | Can Kusen use it? |
|---|---|---|
| Desktop, session and system image | AGPL 3.0 or later | Not as our own desktop. It could be shipped unchanged next to our code, but anyone who changes it and passes it on must publish the changes |
| [Changes to Wine](https://github.com/Stained-Glass-OS/wine-sg) | LGPL 2.1 or later | Yes, in Kusen's Wine, which has the same licence |
| [Compositor](https://github.com/Stained-Glass-OS/sg-compositor), which puts the windows on the screen | MIT | Yes |

**Decision.** Kusen stays its own project under the MIT licence, so that anyone can change, rename and sell it without publishing their changes to our code.

**Consequences.** We write a desktop that already exists elsewhere under a stricter licence. We do not copy from the AGPL parts, and builders do not read their code, so that nothing slips in by accident. Its public [list of open work](https://github.com/Stained-Glass-OS/stained-glass/blob/HEAD/docs/whats-left.md) shows us problems early. Before we write a change to Wine or a compositor, we check whether theirs already does the job.
