# Roadmap

*Status: provisionally approved, owner to confirm.*

Milestones are done in order and have no dates. A milestone is finished when every check passes, the Auditor has looked at everything, the evidence is published and the owner has tried it. From milestone 1, the evidence includes start-up time and memory use.

## Milestone 0: foundations

- [ ] The owner has approved the vision, architecture, roadmap, process and ground rules
- [x] A safety check runs on every push in all three repositories
- [x] The same test program runs on Windows and on Kusen in a virtual machine, and the results are compared on every change
- [x] A separate QA session has passed that test system
- [ ] An Auditor session has compared the specifications, the code and the tests, and every finding is settled
- [x] A readable report is published ([25 December 2026](../evidence/2026-12-25-comparison-test/))
- [x] [A board](https://github.com/users/muhammadnizami/projects/2/views/2) shows all open work

## Milestone 1: it boots

- [ ] One command builds the system image
- [ ] The image starts in a virtual machine and reaches the Kusen desktop without typing anything
- [ ] Double-clicking a simple `.exe` opens its window
- [ ] Building with a different branding file shows the other name everywhere

## Milestone 2: it feels like Windows

- [ ] The taskbar shows running programs and a clock, and switches between programs
- [ ] The Start menu finds and starts programs
- [ ] The file manager can browse, copy, move, rename and delete, with a recycle bin
- [ ] Settings covers display, sound, network and accounts
- [ ] Common shortcuts work, such as Alt+Tab, Win and Win+E

## Milestone 3: it runs your programs

- [ ] Every program in the [version 1 list](01-vision.md#version-1) installs and completes its task

## Milestone 4: it installs

- [ ] It runs from a USB drive on a real PC without changing the PC
- [ ] An installer puts it on an empty disk
- [ ] The installer can also put it next to Windows. Windows still starts afterwards and has all its files
- [ ] Networking works, and updates keep the user's files

## Milestone 5: games

- [ ] Every game in the [version 1 list](01-vision.md#version-1) completes its task on a real PC with a graphics card
- [ ] The anti-cheat status of each game is documented

Version 1 is released after milestone 5.
