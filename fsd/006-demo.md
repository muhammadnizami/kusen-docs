# FSD 006: the demo

*Status: works and passed QA, owner to approve and to try. Milestone: 1. Work item: [34](https://github.com/muhammadnizami/kusen/issues/34).*

## Purpose

The owner tries a milestone on their own Windows PC, without risk to Windows and without technical steps.

## Behaviour

| Number | It must |
|---|---|
| R1 | Start Kusen in a window with a double-click on one file, with a screen of 1280 x 800 |
| R2 | Work without administrator rights, a driver, a change of Windows' features or a restart. QEMU, the program that provides the virtual machine, is the only thing it needs. It is unpacked into the folder of the demo, not installed |
| R3 | Have example programs on the desktop: an editor, a game, a clock, a normal test program, one that hangs, one that crashes and a damaged one |
| R4 | Show the programs that the user put into the folder `programs` on the desktop |
| R5 | Give Kusen no network and no access to any other folder. Reading `programs` is all it can do on the PC |
| R6 | Forget everything when the window closes, so that every start is the same |
| R7 | Write its temporary files next to the start file, not on drive C |
| R8 | Say what is wrong when QEMU is not there, when it was started from inside a ZIP file, when it cannot write to its folder, when it is already running, and when QEMU stops with a problem |
| R9 | Make the folder `programs` if it is not there |

## Notes

- **R2:** calculating the whole machine in software makes it much slower than Kusen is. Speed is measured in the tests, not in the demo. The faster way needs "Windows Hypervisor Platform", a feature of Windows, and a restart. Players report that some anti-cheat programs object to it, and we found no statement of a maker. The demo therefore does not use it.
- **Folder:** its name may have spaces, `&`, brackets and the letters of the language that Windows is set to. With other letters, such as 太, QEMU does not see the user's programs.
- **Tests:** `DEMO_ACCEL`, `DEMO_DISPLAY` and `DEMO_OPTIONS` change how QEMU starts. Only the tests set them.
- **R1:** on a PC screen of 1366 x 768 or less, the bottom of the demo is hidden behind Windows' taskbar.
- **R4:** at most 100 files directly in the folder, fewer with very long names, and 500 MB in all. The names of files need plain letters: a name such as `Müller.exe` arrives damaged, and one in other scripts not at all. Programs that need an installer or a network are not for this demo.

The [guide](../docs/07-try-the-demo.md) leads through it.

## Acceptance criteria

| Number | Covers | Test | Passes when |
|---|---|---|---|
| C1 | R1, R2, R3 | Start it with its own start file on Windows, without hardware help | In its real window, the desktop appears within 7 minutes at 1280 x 800 and shows the examples |
| C2 | R3 | Double-click the editor | Its window opens. So does the game's |
| C3 | R4, R9 | Start it as it was downloaded, without the folder. Then put a program into `programs` and start again | The folder appears. The program is on the desktop with its own picture |
| C4 | R5, R6 | Read the start file, and start a second time | No network, only `programs` is shared, read-only. The disk file has not changed |
| C5 | R7, R8 | Start it without QEMU, without its other files and a second time while it runs, and look for temporary files | It says what is wrong each time. Temporary files are next to the start file |

## Not in this version

- Installing Kusen on a PC.
- Keeping files between two starts.
