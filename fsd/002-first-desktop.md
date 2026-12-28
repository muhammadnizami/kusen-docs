# FSD 002: the first desktop

*Status: approved by the owner on 26 December 2026. Built and passed by QA, waiting for the owner to try it. R18, R19, C14, C15 and the notes marked "audit" were added on 27 December 2026 after the [audit](../evidence/2026-12-27-milestone-1-audit/), owner to confirm. Milestone: 1. Work items: [7](https://github.com/muhammadnizami/kusen/issues/7), [31](https://github.com/muhammadnizami/kusen/issues/31).*

## Purpose

After switching on, a person lands on a desktop and starts a Windows program by double-clicking it. This is the smallest thing worth calling Kusen, and milestone 2 builds on it.

## Behaviour

| Number | It must |
|---|---|
| R1 | Go from power-on to the desktop without any typing or clicking |
| R2 | Fill the screen with a plain background, and show the product name and version in the bottom right corner |
| R3 | Show one icon for each item in the user's `Desktop` folder, with the item's own picture and its name below |
| R4 | Start a program when its icon is double-clicked, and open its window above the desktop |
| R5 | Do the same from the keyboard: arrow keys move between icons, Enter starts the selected one |
| R6 | Show a message with the file name and the reason when a program cannot start |
| R7 | Let the user move, resize, minimise and close windows. A minimised window stays reachable at the bottom of the screen |
| R8 | Update the icons within two seconds when an item is added to or removed from the folder |
| R9 | Fit any screen from 1280 x 800 to 1920 x 1080 |
| R10 | Shut down cleanly when the power button is pressed |
| R11 | Take the name from the branding file everywhere it appears |
| R12 | Measure on every run how long it takes from power-on to the desktop, and how much memory is then in use. Put both numbers in the report |
| R13 | Keep the desktop and all other programs running when a program crashes or hangs. A window that hangs can still be closed |
| R14 | Come back within five seconds when the desktop itself crashes. Programs that are open stay open |
| R15 | Open every window with its title bar on the screen, so that it can always be moved and closed |
| R16 | Run programs without administrator rights in Linux, so that they cannot change the system's own files |
| R17 | Measure on every run how long the first and the second start of the same program take, from the double-click to the window. Put both numbers in the report |
| R18 | Maximise a window with its button or a double-click on its title bar, and back. Alt+Tab goes to the window that was used before, also after a click on the desktop, and gives it the keyboard |
| R19 | Start links (`.lnk`) with the options, the folder and the size of window (normal, minimised or maximised) they contain, and show the picture of the program they lead to |

Notes, added after the audit:

- **R2:** the test image shows `Kusen 0.1 test image`.
- **R3:** the endings `.exe` and `.lnk` are left out below an icon, so a program and a link with the same name look alike. `desktop.ini`, a file in which Windows keeps notes about a folder, gets no icon.
- **R6:** the reasons are: the file or the target of a link is gone, a folder, another ending than `.exe`, a file that cannot be read, empty, no program, damaged or cut off, 16-bit, made for another processor, a missing library or function, not allowed, and administrator rights. Everything else shows Windows' error number.
- **R7:** a window that hangs is always listed at the bottom, with "Not responding" in front, because the system cannot tell whether it is minimised. It counts as hanging once something, such as a click, has waited five seconds for its answer.
- **R9:** the desktop also follows when the size of the screen changes while it runs.
- **R13:** a program that crashes disappears without a message for now.
- **R15:** this is about opening. Afterwards a user may push a window over the edge, as on Windows, as long as 60 pixels of its title bar stay visible. If a window is wider than the screen, its left side is shown. Maximised windows are left alone. A click at the bottom brings a window that hangs back onto the screen, if it was shown before it hung.

## How Windows behaves

Recorded on Windows Server 2025 on 26 December 2026 by the [comparison test](001-comparison-test.md).

| Question | Windows | What the desktop does |
|---|---|---|
| How long may the gap between two clicks be? | 500 milliseconds, within an area of 4 x 4 pixels | Asks the system for both values instead of fixing them. The window manager cannot ask, so for title bars the same numbers are in its settings |
| What happens when a file cannot start? | Missing: error 2. A folder: error 5. Empty or cut off: error 193. A renamed text file, or a program for another processor: error 216 | Starts programs with `CreateProcess`, because Wine's `ShellExecuteEx` often gives error 6. Wine's `CreateProcess` still gives 193 where Windows gives 216 ([22](https://github.com/muhammadnizami/kusen/issues/22)), so the desktop looks into the file itself to tell a program for another processor from a file that is no program |
| Which icon stands for a program with several? | One with a name comes before those with only a number | The same |
| Which picture does `PrivateExtractIcons` take when the size does not match? | Mostly the next bigger one. For 64 pixels it took 48, not 256 | Reads the picture from the file itself and takes the next bigger one. It only ever needs 48 pixels, where Windows does the same. Wine differs at 24 and 128 pixels ([23](https://github.com/muhammadnizami/kusen/issues/23)) |
| Where does a window open when a program asks for a place outside the screen? | Exactly there, so nobody can see it. When `SetWindowPlacement` puts a window completely outside the screen, Windows moves it back | **Differs on purpose (R15).** At first the program gets the same answer as on Windows. A moment later the desktop moves the window onto the screen, and from then on the program sees the new place. This is only for visible windows with a title bar that are neither minimised nor maximised, small tool windows included. The comparison test runs without the desktop, so its answers stay the same (B1) |
| What does the starter learn when a program lacks a library? | `CreateProcess` reports success, then the program ends with 0xC0000135 | Watches a program for its first five seconds, and gives the reason if it ends with such a code |
| Which picture does a program without an icon have? | `PrivateExtractIcons` finds none | Shows the system's usual picture for programs |
| When does a window count as not responding? | After 3 seconds not yet, after 8 seconds yes. Microsoft [describes](https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-ishungappwindow) five | Wine gives the same answers. openbox makes its own check, and asks whether to end the program when somebody tries to close such a window |
| What happens to a program when the one that started it ends? | It keeps running | The same. This is needed for R14 but does not prove it, because open windows may depend on more than that. C11 proves it |

Not recorded yet: all of this on Windows 11 instead of Windows Server ([5](https://github.com/muhammadnizami/kusen/issues/5)).

## Checks

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1, R2 | Start the image and wait | The desktop appears with the name and version, and nobody touched the machine |
| C2 | R3, R8 | Copy a program into the `Desktop` folder, then delete it | Its icon appears within two seconds, then disappears |
| C3 | R4, R7 | Double-click the icon, then move, resize, minimise, restore and close the window | Every step works and the desktop is intact afterwards |
| C4 | R5 | Repeat C3's first step with the keyboard only | The window opens |
| C5 | R6 | Double-click a text file renamed to `.exe` | A message names the file and says why it cannot start |
| C6 | R9 | Start at 1280 x 800 and at 1920 x 1080 | Nothing is cut off |
| C7 | R10 | Press the power button in the virtual machine | It switches off by itself, and the next start shows no disk errors |
| C8 | R11 | Build with a branding file that says "Example" | "Kusen" appears nowhere on screen |
| C9 | R12, R17 | Open the report of a normal run | It shows all four numbers |
| C10 | R13 | Open three programs. Let one crash and another one hang, then close the one that hangs | The third program and the desktop react to a click as before |
| C11 | R14 | Open a program, then end the desktop's process | The desktop is back within five seconds, and the program is still open |
| C12 | R15 | Start a program that asks for a position outside the screen, one whose close button would be outside, and a tool window outside | The whole title bar is on the screen each time |
| C13 | R16 | Run a program that tries to change a system file of Linux | It is refused, and the file is unchanged |
| C14 | R18 | Maximise a window with the button, then double-click its title bar. Do it again, but minimise it in between. Start a program that opens maximised, and make it smaller. Switch between two windows with Alt+Tab, also after a click on the desktop and with one of them minimised | The window fills the screen from its top left corner and comes back to its size and place both times. The program fills the screen, too. The other window becomes active and has the keyboard |
| C15 | R19 | Double-click a link with options, one that asks for a maximised window, one whose file is gone, and one that never led to a file | The first program starts with the options, and the second one fills the screen. The other two show a message with the right reason |

The checks run on every change, from [`use.txt`](https://github.com/muhammadnizami/kusen/blob/main/tests/desktop/use.txt), [`again.txt`](https://github.com/muhammadnizami/kusen/blob/main/tests/desktop/again.txt) and [`name.txt`](https://github.com/muhammadnizami/kusen/blob/main/tests/desktop/name.txt). What QA broke is checked again by [`robust.txt`](https://github.com/muhammadnizami/kusen/blob/main/tests/desktop/robust.txt), together with C15. A small program reads the text of messages, and [`check_pictures.py`](https://github.com/muhammadnizami/kusen/blob/main/tests/desktop/check_pictures.py) notices when an icon or the name in the corner is missing. Whether a picture looks right is judged by a person or by QA.

Known gaps: Alt+Tab with only one window open opens a menu in it, and with a window that hangs the keyboard may go to the wrong window (R18, [26](https://github.com/muhammadnizami/kusen/issues/26)), a window that hangs while it opens outside the screen (R15, [24](https://github.com/muhammadnizami/kusen/issues/24)), names in Japanese, Chinese and Korean (R3, [25](https://github.com/muhammadnizami/kusen/issues/25)), the keyboard in the question whether to end a program (R13, [27](https://github.com/muhammadnizami/kusen/issues/27)), links with a picture of their own, picture files that do not show themselves, and programs whose picture is over 1,024 pixels, packed in an old way or behind more than 64 MB of other content (R3, [28](https://github.com/muhammadnizami/kusen/issues/28)).

## Must not break

| Number | This must stay true | Proven by |
|---|---|---|
| B1 | Kusen gives the same answers as Windows in every case that matches today | The [comparison test](001-comparison-test.md) |
| B2 | The desktop never changes, moves or deletes a file in the `Desktop` folder | Checksums of the folder before and after C3 to C6 and C11, also after the second start, apart from what the tester did |
| B3 | The system still starts and switches off after every check | C7, run last |

Screenshots in the report: the desktop after starting (C1) and after its crash (C11), with the new icon (C2), with the window open and minimised (C3), the message (C5), both screen sizes (C6) and the other name (C8). Text proves the rest.

## Not included

- Taskbar, Start menu, file manager and settings. They come in milestone 2.
- Opening documents by double-clicking them. This needs file types, which come with the file manager.
- Sound, networking and installing programs.
- Larger text and icons for sharp screens. They come with the settings in milestone 2.
- A wall between programs and personal files. Programs can read and change everything their user can, as on Windows. The [weak points](../docs/06-weak-points.md) say what we plan.

## Open questions

- **How long may starting take?** For now: measure it first, then set a limit in this chapter.
- **How do windows reach the screen?** For now: each as a window of its own, with X11 and openbox. A [trial](../evidence/2026-12-26-showing-windows/) showed that the other two ways do not meet R13 and R14. See [decision 7](../decisions/0007-windows-on-x11.md).
