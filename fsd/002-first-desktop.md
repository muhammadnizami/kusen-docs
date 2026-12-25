# FSD 002: the first desktop

*Status: draft, owner to approve before building starts. Milestone: 1. Work item: [7](https://github.com/muhammadnizami/kusen/issues/7).*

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

## How Windows behaves

To be recorded on real Windows before building:

- how long the gap between two clicks may be for a double-click
- what a program gets back when it starts a file that is missing, damaged or made for another processor
- how icons are chosen for programs that contain several sizes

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
| C9 | R12 | Open the report of a normal run | It shows both numbers |

Screenshots in the report: the desktop after starting (C1), with the new icon (C2), with the window open and minimised (C3), the message (C5), both screen sizes (C6) and the other name (C8). Text proves the rest.

## Not included

- Taskbar, Start menu, file manager and settings. They come in milestone 2.
- Opening documents by double-clicking them. This needs file types, which come with the file manager.
- Sound, networking and installing programs.

## Open questions

- **How long may starting take?** For now: measure it first, then set a limit in this chapter.
- **How do windows reach the screen?** For now: decided after the trial in work item [6](https://github.com/muhammadnizami/kusen/issues/6). Nothing in this chapter depends on the answer.
