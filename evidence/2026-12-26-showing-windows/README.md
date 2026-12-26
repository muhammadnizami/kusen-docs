# Trial: how windows reach the screen, 26 December 2026

For [decision 7](../../decisions/0007-windows-on-x11.md). Work item: [6](https://github.com/muhammadnizami/kusen/issues/6). The programs are on the branch [`windows-trial`](https://github.com/muhammadnizami/kusen/tree/windows-trial/tests/desktop/trial). [Main run](https://github.com/muhammadnizami/kusen/actions/runs/51931672015), [run with the hanging window](https://github.com/muhammadnizami/kusen/actions/runs/51932430408).

Two windows were open. One reacted normally, the other one hung.

| | One Wine desktop | labwc (Wayland) | openbox (X11) |
|---|---|---|---|
| Move the window that hangs | No | Yes | Yes |
| Close the window that hangs | Not tried | Not tried | Shows "Not Responding" and offers to end it |
| Minimise a window | Yes, to the bottom of the screen | Not tried, the click missed | Yes, but nothing shows where it went |
| Programs after the manager of the windows crashes | Both ended | Only the one that hung was left, without a window | Both still open |
| 3D pictures per second, first run | 2,659 | 1,766 | 2,624 |
| 3D pictures per second, second run | 5,124 | 3,263 | 5,216 |
| Memory in use with both windows | 346 MB | 335 MB | 319 MB |

Compare the 3D numbers only within one run, because GitHub's machines differ. They have no graphics card, so real games will give other numbers.

## After trying to move both windows

| One Wine desktop | labwc | openbox |
|---|---|---|
| ![The hanging window did not follow the mouse](wine-desktop-moved.png) | ![Both windows moved](labwc-moved.png) | ![Both windows moved](openbox-moved.png) |

The black steps in the window that hangs are normal: it no longer draws itself.

## After the manager of the windows crashed and started again

| One Wine desktop | labwc | openbox |
|---|---|---|
| ![Empty](wine-desktop-after-crash.png) | ![Empty](labwc-after-crash.png) | ![Both windows are back](openbox-after-crash.png) |

## Closing the window that hangs

![openbox asks whether to end the program](openbox-not-responding.png)

The button "End Process" was not pressed in this trial. Check C10 of [FSD 002](../../fsd/002-first-desktop.md) will do that.

Every step: [one Wine desktop](wine-desktop-steps.txt), [labwc](labwc-steps.txt), [openbox](openbox-steps.txt).
