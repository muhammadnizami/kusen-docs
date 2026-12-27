# FSD 004: operating the test machine

*Status: done, owner to confirm. Milestone: 1. Work item: [18](https://github.com/muhammadnizami/kusen/issues/18).*

## Purpose

The desktop can only be tested by using it. This tool starts Kusen in a virtual machine, moves its mouse, presses its keys and saves pictures of its screen, so that a tester or GitHub can repeat every check in the same way.

## Behaviour

| Number | It must |
|---|---|
| R1 | Start the image with a screen of a chosen size, a mouse and a keyboard, and without a network |
| R2 | Carry out a list of steps from a text file, one per line, in order |
| R3 | Click, double-click, drag, press keys together and type text. The machine must not be able to tell this from a real mouse and keyboard |
| R4 | Save a picture of the screen as PNG |
| R5 | Run a command inside the machine and check its answer. Only the test image allows this |
| R6 | Wait for something with a time limit, never without one |
| R7 | Press the power button and check that the machine switches itself off |
| R8 | Stop at the first step that goes wrong, and say which step it was and why. Save a picture of that moment |
| R9 | Write down every step with its time and answer. Nothing that an earlier run of this tool wrote may stay in the folder |
| R10 | Leave the image as it was. With `--disk FILE`, keep the changes on a copy of it, to test a second start |
| R11 | With `--files FOLDER`, show the files of a folder in the machine as `/run/job/files` |

## Steps

| Step | Meaning |
|---|---|
| `click X Y`, `double-click X Y`, `right-click X Y` | At this point, counted in pixels from the top left corner |
| `drag X Y X2 Y2` | Hold the button at the first point and let go at the second |
| `keys alt+f4` | Press keys together. Names are those of QEMU |
| `type TEXT` | Type on an American keyboard |
| `picture NAME` | Save `NAME.png`. Letters, digits and hyphens |
| `still SECONDS` | Wait until the screen has not changed for a second |
| `wait SECONDS` | Wait |
| `run COMMAND` | Run it in the machine as administrator. It must succeed within 60 seconds |
| `expect TEXT` | The answer of the last command must contain this |
| `until SECONDS COMMAND` | Repeat the command until it succeeds |
| `mark`, `measure NAME` | Write down how many seconds have passed since the last `mark`, or since the machine was switched on. Small letters, spaces and hyphens |
| `power-button` | Press it |
| `off SECONDS` | The machine must have switched itself off by then. A restart does not count |

The machine has 240 seconds to start. Empty lines and lines that start with `#` do nothing. Points outside the screen are refused. Spaces before a text are typed, and a space at its end is refused because nobody can see it.

Two things to know when writing steps: for `a | b`, only the success of `b` counts, and `still` is also content with a black screen.

## Checks

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1 to R5 | In a real machine, open a text editor for Windows, type a sentence, save it with keys and the mouse, and read the file with a command | The file holds exactly this sentence. The picture shows the editor with it |
| C2 | R6, R8 | Use a list in which one step fails, and one with a step that never becomes true | Both stop in time, name the step and the reason, and save a picture |
| C3 | R2 | Use a list with a step that does not exist | It is refused before the machine starts |
| C4 | R7 | Press the power button | The machine switches itself off. If it does not, the run fails |
| C5 | R9 | Read the record of a run. Run again in the same folder | It lists every step with its time. The files of the first run are gone |
| C6 | R10 | Compare the checksum of the image before and after | It is the same |

## Must not break

| Number | This must stay true | Proven by |
|---|---|---|
| B1 | The comparison with Windows works as before | The checks of [FSD 001](001-comparison-test.md) |

## Not included

- Judging pictures. The tester looks at them.
- Sound and 3D graphics cards.
