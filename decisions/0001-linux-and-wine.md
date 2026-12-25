# 1. Build on Linux and Wine

**Status:** accepted, 25 December 2026

**Context.** Kusen should run current Windows programs, an office suite and games. We compared four bases.

| Base | Reaches | Main problem |
|---|---|---|
| Linux + Wine | Many current programs and games | No Windows drivers |
| Our own kernel under existing Windows-compatible DLLs | 32-bit programs from the XP era | Mostly kernel debugging, virtual machines only for a long time |
| A fork of ReactOS | Programs from the Server 2003 era | Still alpha after 30 years |
| Everything from scratch | Small console programs | Too large for this project |

**Decision.** Linux + Wine. We write the desktop, settings, installer and missing functions.

**Consequences.** We get hardware support and a large part of the Windows API from the start. Programs that need a Windows driver will not work. Our changes to Wine cannot go back to the Wine project, because it does not accept AI-written code.

**Look at this again if** the owner decides that building a kernel is a goal in itself.
