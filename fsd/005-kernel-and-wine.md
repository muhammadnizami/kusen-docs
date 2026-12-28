# FSD 005: newer kernel and our own Wine

*Status: done, [passed by QA](../evidence/2026-12-27-kernel-and-wine/), owner to confirm. Milestone: 1. Work items: [8](https://github.com/muhammadnizami/kusen/issues/8), [9](https://github.com/muhammadnizami/kusen/issues/9), [31](https://github.com/muhammadnizami/kusen/issues/31).*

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
| R2 | Keep every change to Wine as a numbered patch that says what it changes, for which work item, and which test shows it. A patch that does not fit exactly, or does not say these things, stops the build |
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
| R15 | Bring back the screen with the desktop within 10 seconds when it crashes, and the window manager within 5 |
| R16 | Count in every report how many files are open on the empty desktop, and how many requests the second start of a program sends to the part of Wine that all programs share. A rise shows a slowdown before anybody can measure it in seconds. More than 2,500 files or 4,500 requests fail the run. On 28 December 2026 it was about 1,950 and 3,700 |

## How Windows behaves

- `SystemTimeToFileTime` refuses 29 February 2023 with error 87. [Recorded](../evidence/2026-12-25-comparison-test/) on Windows Server 2025.
- 64-bit Windows runs 32-bit programs and shows them [their own system folder](https://learn.microsoft.com/en-us/windows/win32/winprog64/file-system-redirector).

## Checks

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1 | Change one character of the checksum and build | The build stops before anything is unpacked and names the file |
| C2 | R2 | Add a patch that does not fit, and one that does not name its test, and build | The build stops each time and names the patch |
| C3 | R3 | Build with kernel headers that are too old for NTSYNC, without the compiler for 32-bit programs, without the files for printing, and without those for databases | The build stops each time and says so |
| C4 | R4 | Remove one library from the list of packages and build the image | The build stops and names the library |
| C5 | R5 | Compare the kernel in the image with the one in Debian's package | They are identical, and Debian's signature is on it |
| C6 | R6 | Start a program from the desktop and look which files Wine has open | `/dev/ntsync` is one of them |
| C7 | R7 | Start the machine with NTSYNC switched off and run the probe | The probe ends normally with the same answers |
| C8 | R8 | Run a 32-bit build of the probe on Windows and on Kusen | Every case is the same or a known difference |
| C9 | R8 | Double-click a 32-bit program on the desktop | Its window opens |
| C10 | R9 | Run the probe | `time.leap_day_in_wrong_year` gives error 87, and 29 February 2024 is still accepted |
| C11 | R10 | Open the report of a run | It shows both times |
| C12 | R11 | On a machine that has nothing yet, build the image twice with one command and start it | The second time does not build Wine again. The desktop appears |
| C13 | R12 | Open a program, end `wineserver` by force and wait | The program and its window are gone, the desktop is back in time and starts programs again |
| C14 | R13 | Open a program and press the power button | The machine is off within 20 seconds |
| C15 | R14 | Change a setting, end the screen by force and read the setting again | It has the new value |
| C16 | R14 | Change a setting, press the power button and start again | It has the new value |
| C17 | R15 | End the screen by force, then the window manager with a window open | Both are back in time. The window has its title bar again |
| C18 | R16 | Open the report of a run | It shows both counts |

C9 needs a picture.

## Must not break

| Number | This must stay true | Proven by |
|---|---|---|
| B1 | Every case that matched Windows before still matches | The comparison in FSD 001 (R4, R5) |
| B2 | The desktop works as before | All checks of FSD 002 |
| B3 | Kusen does not become slower or use much more memory. The evidence shows old and new values side by side and explains every one that got worse | C11, FSD 002 measurements |

## Not included

- Sound, 3D graphics and video. The build contains Wine's side of them, but they are tested in later milestones.
- The parts that Wine is built without. Each can be added when somebody needs it:

  | Left out | What does not work |
  |---|---|
  | Webcams (`v4l2`), scanners (`sane`), digital cameras (`gphoto`) | These devices. They belong to milestone 4, with real hardware |
  | Smart cards (`pcsclite`), fax and ISDN cards (`capi`), network capture (`pcap`) | These devices, and programs such as Wireshark |
  | Calculating on the graphics card (`opencl`) | Some video and photo programs are slower or refuse. Milestone 5, with real graphics cards |
  | Company networks (`krb5`, `gssapi`, `netapi`) | Signing in to a Windows domain and managing its users |
  | `ffmpeg` and `oss` | Nothing we know of. GStreamer plays videos, and ALSA and PulseAudio play sound |
  | Wayland | Waits for [decision 7](../decisions/0007-windows-on-x11.md) to change |
- 16-bit programs. The desktop says that they cannot start here. 64-bit Windows does not start them either.
- Keeping settings of the last seconds when Wine's shared part itself crashes. Older ones survive.
- Asking to save open files when the system switches off. Programs are ended without a question for now, as before.
- Giving finished images to others. They contain Wine, so its licence and source code have to go with them. This comes with the first release.
- Updating Kusen's Wine on an installed system. That belongs to the milestone with updates.

## Open questions

| Question | Choice for now |
|---|---|
| Which release? | 11.0, the current stable one. 12.0 is at its third release candidate. We move when 12.0 is final, by changing one file and reading the report |
