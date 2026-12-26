# Vision

*Status: approved by the owner on 26 December 2026.*

## What Kusen is

A free, open-source operating system that runs Windows programs. You download an `.exe`, double-click it, and it works, on a desktop that feels familiar if you know Windows.

It is for people who want a free system but depend on Windows programs, and for anyone who wants to build on it. The licence allows changing it, renaming it and selling it.

## Version 1

Version 1 is finished when the Windows version of each program below installs on Kusen and completes its task.

| Program | Task that must work |
|---|---|
| 7-Zip | Create an archive and extract it again |
| Notepad++ | Edit, save and reopen a file |
| VLC | Play a video with sound |
| Firefox | Browse, download a file and play a video |
| Audacity | Import audio, edit it and export it |
| MuseScore | Open a score, play it and export a PDF |
| LibreOffice | Edit and save a document, a spreadsheet and a presentation |
| [WordCraft](https://github.com/storytold/wordcraft) | Open a Word document, edit it and save it again |

Games are part of version 1 too. They are tested last, on a real PC.

| Game | Version we run | Task that must work |
|---|---|---|
| Counter-Strike 2, which replaced CS:GO | Its maker's Linux version | Play a match online |
| Dota 2 | Its maker's Linux version | Play a match online |
| Stronghold Crusader HD | Windows | Play a battle, save it and load it again |
| OpenTTD | Windows | Build a route, save the game and load it again |

Not on the list:

- **Valorant.** Its anti-cheat needs [a driver inside the Windows kernel](https://support-valorant.riotgames.com/hc/en-us/articles/360046160933-What-is-Vanguard). For games like that, Kusen can be installed next to Windows.
- **Microsoft Office.** Its licence covers one PC at a time, and our test machines are new on every run.

## What Kusen will not do

- **Run every Windows program.** We work from a list and grow it.
- **Load Windows drivers.** Hardware and anti-cheat systems that need one will not work.
- **Get around anti-cheat, copy protection or licence checks.**
- **Include Microsoft's files,** such as its DLLs, fonts or icons.

## Principles

1. **Real Windows is the answer key.** When Kusen behaves differently, Kusen is wrong.
2. **Reuse what works, write what is missing.**
3. **Every milestone ends with something you can try.**
4. **Show the evidence,** including what failed.
5. **Keep it easy to fork:** a permissive licence and one file for the name and logo.
6. **Be fast.** Start-up time, memory use and program speed are measured, and getting slower counts as a bug.
