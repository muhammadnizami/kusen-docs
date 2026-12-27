# FSD 005: newer kernel and our own Wine

*Status: done, [passed by QA](../evidence/2026-12-27-kernel-and-wine/), owner to confirm. Milestone: 1. Work items: [8](https://github.com/muhammadnizami/kusen/issues/8), [9](https://github.com/muhammadnizami/kusen/issues/9).*

## Purpose

Kusen gets its own build of one fixed Wine release, so that we can correct Wine where it differs from Windows. Together with a newer Linux kernel this lets programs with many threads wait for each other faster. 32-bit programs, which includes most older games, start working too.

## Words used here

- **NTSYNC:** a part of the Linux kernel, since version 6.14, that lets threads wait for each other the way Windows does it. Without it, Wine asks a helper process each time, which is slower.
- **Backports:** newer packages that Debian itself builds and signs for its current release.
- **Patch:** a small file that says which lines of Wine we change.

## Behaviour

| Number | It must |
|---|---|
| R1 | Build Wine from the source of one release, named in one file together with its checksum. A source with another checksum stops the build |
| R2 | Keep every change to Wine as a numbered patch that says what it changes, for which work item, and which test shows it. A patch that does not fit exactly stops the build |
| R3 | Stop the build if Wine would come out without NTSYNC, 32-bit programs or another part we ask for, instead of leaving it out silently |
| R4 | Stop the build of the image if a library that Wine uses is not in it |
| R5 | Use the newest kernel from Debian's backports, exactly as Debian signed it |
| R6 | Let every Windows program use NTSYNC, with nothing to set up |
| R7 | Keep running programs if the kernel has no NTSYNC, only slower |
| R8 | Run 32-bit programs, also when they are started from the desktop, with the same answers as Windows |
| R9 | Refuse dates that do not exist, such as 29 February 2023, as Windows does |
| R10 | Measure in every report how long threads wait for each other, with and without NTSYNC |
| R11 | Still build the whole image with one command. A finished Wine is used again until something in its folder changes |
| R12 | If the part of Wine that all programs share stops, end every program that used it and bring the desktop back within 10 seconds. With NTSYNC, programs do not notice this by themselves and would stay as dead windows |
| R13 | Switch off within 20 seconds, also while programs are open |
| R14 | Keep settings that programs have just changed when the screen crashes or the system switches off normally |

## How Windows behaves

- `SystemTimeToFileTime` refuses 29 February 2023 with error 87. [Recorded](../evidence/2026-12-25-comparison-test/) on Windows Server 2025.
- 64-bit Windows runs 32-bit programs and shows them [their own system folder](https://learn.microsoft.com/en-us/windows/win32/winprog64/file-system-redirector).

## Checks

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1 | Change one character of the checksum and build | The build stops before anything is unpacked and names the file |
| C2 | R2 | Add a patch that does not fit and build | The build stops and names the patch |
| C3 | R3 | Build on a system whose kernel headers are too old for NTSYNC | The build stops and says so |
| C4 | R4 | Remove one library from the list of packages and build the image | The build stops and names the library |
| C5 | R5 | Compare the kernel in the image with the one in Debian's package | They are identical, and Debian's signature is on it |
| C6 | R6 | Start a program from the desktop and look which files Wine has open | `/dev/ntsync` is one of them |
| C7 | R7 | Start the machine with NTSYNC switched off and run the probe | The probe ends normally with the same answers |
| C8 | R8 | Run a 32-bit build of the probe on Windows and on Kusen | Every case is the same or a known difference |
| C9 | R8 | Double-click a 32-bit program on the desktop | Its window opens |
| C10 | R9 | Run the probe | `time.leap_day_in_wrong_year` gives error 87, and 29 February 2024 is still accepted |
| C11 | R10 | Open the report of a run | It shows both times |
| C12 | R11 | Build the image twice with one command | The second time does not build Wine again |
| C13 | R12 | Open a program, end `wineserver` by force and wait | The program and its window are gone, the desktop is back in time and starts programs again |
| C14 | R13 | Open a program and press the power button | The machine is off within 20 seconds |
| C15 | R14 | Change a setting, end the screen by force and read the setting again | It has the new value |

C9 needs a picture.

## Must not break

| Number | This must stay true | Proven by |
|---|---|---|
| B1 | Every case that matched Windows before still matches | FSD 001, C1 |
| B2 | The desktop works as before | All checks of FSD 002 |
| B3 | Kusen does not become slower or use much more memory. The evidence shows old and new values side by side and explains every one that got worse | C11, FSD 002 measurements |

## Not included

- Sound, 3D graphics and video. The build contains Wine's side of them, but they are tested in later milestones.
- Scanners, digital cameras, smart cards, fax and ISDN cards, network capture, and Wayland. Wine is built without them. Wayland waits for [decision 7](../decisions/0007-windows-on-x11.md) to change.
- 16-bit programs. They may work, but nothing tests them yet.
- Keeping settings of the last seconds when Wine's shared part itself crashes. Older ones survive.
- Asking to save open files when the system switches off. Programs are ended without a question for now, as before.
- Giving finished images to others. They contain Wine, so its licence and source code have to go with them. This comes with the first release.
- Updating Kusen's Wine on an installed system. That belongs to the milestone with updates.

## Open questions

| Question | Choice for now |
|---|---|
| Which release? | 11.0, the current stable one. 12.0 is at its third release candidate. We move when 12.0 is final, by changing one file and reading the report |
