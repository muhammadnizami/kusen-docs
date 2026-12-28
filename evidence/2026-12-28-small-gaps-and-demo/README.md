# Small gaps and the demo, 28 December 2026

**Pass, after fixes.** Several small faults of the first desktop are gone, and there is a [demo](../../docs/07-try-the-demo.md) that runs in a window on Windows without installing anything. Commit: [`4f52cda`](https://github.com/muhammadnizami/kusen/commit/4f52cda).

The desktop was tested in a virtual machine, with small programs. The demo was tested on GitHub's Windows Server 2025. Nobody has tried it on Windows 10 or 11 yet, or on a real PC.

| | |
|---|---|
| ![The desktop of the demo](demo-desktop.png) The demo after its start. `own` is a program from the folder `programs` | ![An editor and Minesweeper](demo-game.png) Two of its example programs |
| ![The list of windows](alt-tab.png) The list that Alt+Tab shows, enlarged. The desktop is no longer in it | |

## What is better

- **Alt+Tab:** a window that comes back has the keyboard at once, and the desktop is left out ([26](https://github.com/muhammadnizami/kusen/issues/26)).
- **A window that hangs** and is outside a screen that became smaller comes back with a click at the bottom ([24](https://github.com/muhammadnizami/kusen/issues/24)).
- **Links** that ask for a maximised or minimised window are obeyed ([28](https://github.com/muhammadnizami/kusen/issues/28)).
- **A new window** always stays fully inside the screen. It could be one pixel outside, which made [one run on `main`](https://github.com/muhammadnizami/kusen/actions/runs/52123031624) fail.
- **The safety check** finds the web addresses of Slack webhooks. Open files and requests to Wine now have limits in the tests ([33](https://github.com/muhammadnizami/kusen/issues/33)).

## The demo

The [test](https://github.com/muhammadnizami/kusen/actions/runs/52235531624) starts it on Windows with its own start file, in its real window. The desktop appeared after 21 seconds and programs after about 1 second. It has no network, can only read the folder `programs`, and its disk was unchanged after two starts.

## QA

Two rounds, after an audit with 10 findings.

The first round: **not ready**. It found three serious faults, all fixed:

- The desktop lost the keyboard after the only window was minimised, and in two similar cases. The fix for Alt+Tab had caused this.
- In its real window, the demo had a screen of only 640 x 480. The test had not used the real window. Now it does.
- Following the guide word for word ended in "QEMU was not found".

The second round: **ready**. The keyboard cases passed, also after the desktop, openbox, Wine or the screen had crashed.

**After the merge**, the [run on `main`](https://github.com/muhammadnizami/kusen/actions/runs/52231214867) failed: Alt+Tab went to the desktop again. The desktop's window had lost its mark after the start, which happened only sometimes. A service now watches the window. [Counted over 20 starts each](https://github.com/muhammadnizami/kusen/actions/runs/52233391595), the mark was lost once before the fix and never after it. The [new test](https://github.com/muhammadnizami/kusen/actions/runs/52233290211) fails without the fix, and three full runs passed with it. QA's keyboard cases were repeated by the builder, not by a separate tester.

## Known problems

- Once, right after openbox had been ended by force, the first press of Alt+Tab had no effect. The cause is not known ([26](https://github.com/muhammadnizami/kusen/issues/26)).
- Alt+Tab with only one window opens a menu in it. With a window that hangs, the keyboard may go to the wrong window ([26](https://github.com/muhammadnizami/kusen/issues/26)).
- A window that hangs before it was ever shown cannot be reached ([24](https://github.com/muhammadnizami/kusen/issues/24)).
- A link that asks for a maximised window opened a 32-bit test program in normal size. The cause is not known ([28](https://github.com/muhammadnizami/kusen/issues/28)).
- When the screen changes its size while a window is maximised, a part can stay black. When the desktop crashes while someone types, they have to click into their program again ([33](https://github.com/muhammadnizami/kusen/issues/33)).
- On a PC screen of 1366 x 768 or less, the bottom of the demo is hidden. Two starts in the same moment show a message that does not fit ([34](https://github.com/muhammadnizami/kusen/issues/34)).

What the tests did, step by step: [using the desktop](steps.txt) and [trying to break it](steps-robust.txt).

## The comparison

**PASS.** 66 of 75 cases behave the same. Known differences: 9.

One test program ran on both systems. It tries small things that Windows programs do, such as opening a file that does not exist, and writes down what happened. Windows is always taken to be right.

Compared on 28 December 2026 at 06:02 UTC. Commit: `4f52cda5cfac0a0e52e02c27c2ce4b2a02fb086b`. [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52235531615).

|  | Windows | Kusen |
|---|---|---|
| System | Microsoft Windows Server 2025 Datacenter | Kusen 0.1 test image |
| Test program (SHA-256) | e708e941c21a09ac0a0b1395b56df288268380d792206ba57dbef50575aed9d5 | e708e941c21a09ac0a0b1395b56df288268380d792206ba57dbef50575aed9d5 |
| Windows version that programs see | 10.0.26100 | 10.0.19045 |
| Kernel |  | Linux 7.3.8+deb13-amd64 |
| Wine |  | wine-11.0 |
| NTSYNC |  | yes |
| Network connection |  | none |

The two Windows versions may differ, because Kusen chooses which version it shows to programs.

The complete output of each system: [Windows](windows.txt) and [Kusen](ours.txt).

### Differences

| Case | What was tried | Windows | Kusen | Result |
|---|---|---|---|---|
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text` | Start a text file renamed to a program | `error 216` (for another kind of computer) | `error 193` (not a program) | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 216` (for another kind of computer) | `error 193` (not a program) | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.folder` | Start a folder as if it were a program | `error 5` (access denied) | `error 6` (invalid handle) | known difference. Wine gives another reason than "not allowed". Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `icon.size_24` | Ask for a picture of 24 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 32 pixels` | `the picture with 16 pixels` | known difference. Wine enlarges the smaller picture instead of shrinking the bigger one. Work item [23](https://github.com/muhammadnizami/kusen/issues/23). |
| `icon.size_128` | Ask for a picture of 128 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 256 pixels` | `the picture with 48 pixels` | known difference. Wine enlarges the smaller picture instead of shrinking the bigger one. Work item [23](https://github.com/muhammadnizami/kusen/issues/23). |

### All cases

| Case | What was tried | Windows | Kusen | Result |
|---|---|---|---|---|
| `path.dots` | Clean up a path that contains . and .. | `C:\b\c.txt` | `C:\b\c.txt` | same |
| `path.above_root` | Go up more folders than there are | `C:\x` | `C:\x` | same |
| `path.trailing_dots_and_spaces` | Give a file name that ends in dots and spaces | `C:\folder\name` | `C:\folder\name` | same |
| `path.forward_slashes` | Use / instead of \\, and double slashes | `C:\folder\sub\file` | `C:\folder\sub\file` | same |
| `path.device_name` | Use NUL, a name reserved for a device | `\\.\NUL` | `\\.\NUL` | same |
| `path.device_name_in_folder` | Use NUL as a file name inside a folder | `\\.\nul` | `\\.\nul` | same |
| `file.open_missing_file` | Open a file that does not exist | `error 2` (file not found) | `error 2` (file not found) | same |
| `file.open_missing_folder` | Open a file in a folder that does not exist | `error 3` (folder not found) | `error 3` (folder not found) | same |
| `file.create_new` | Create a new file | `ok` | `ok` | same |
| `file.create_new_twice` | Create a new file where one already exists | `error 80` (file exists) | `error 80` (file exists) | same |
| `file.create_over_existing` | Replace a file that has text in it with an empty one (code 183 says a file was there before) | `ok, code 183, 0 bytes left` | `ok, code 183, 0 bytes left` | same |
| `file.open_other_case` | Open a file by its name in capital letters | `ok` | `ok` | same |
| `file.open_while_in_use` | Open a file that another part of the program holds for itself | `error 32` (in use by another program) | `error 32` (in use by another program) | same |
| `file.delete_while_in_use` | Delete a file that is in use | `error 32` (in use by another program) | `error 32` (in use by another program) | same |
| `file.move_onto_existing` | Rename a file to a name that is already taken | `error 183` (already exists) | `error 183` (already exists) | same |
| `file.delete_read_only` | Delete a file marked read-only | `error 5` (access denied) | `error 5` (access denied) | same |
| `file.create_existing_folder` | Create a folder that already exists | `error 183` (already exists) | `error 183` (already exists) | same |
| `file.remove_full_folder` | Remove a folder that still has files in it | `error 145` (folder not empty) | `error 145` (folder not empty) | same |
| `file.search_without_match` | Search for files when none match | `error 2` (file not found) | `error 2` (file not found) | same |
| `string.equal_ignoring_case` | Compare two words that differ only in capitals (2 means equal) | `2` | `2` | same |
| `string.sort_order` | Sort words with hyphens, accents, capitals and digits | `_a 10 9 apple äpple coop co-op CO-OP cooperate Zebra` | `_a 10 9 apple äpple coop co-op CO-OP cooperate Zebra` | same |
| `string.upper_case` | Turn unusual letters into capitals | `STRAßE ı Ǆ É` | `STRAßE ı Ǆ É` | same |
| `string.broken_text_strict` | Convert broken text to UTF-8 and ask for an error | `error 1113` (invalid text) | `error 1113` (invalid text) | same |
| `string.broken_text_lenient` | Convert broken text to UTF-8 and accept a replacement character | `[EF, BF, BD]` | `[EF, BF, BD]` | same |
| `time.start_of_1970` | Turn a value of Windows' time counter into a date | `1970-01-01 00:00:00.000, day 4 of the week` | `1970-01-01 00:00:00.000, day 4 of the week` | same |
| `time.leap_day` | Convert 29 February 2024, given with a wrong weekday, to Windows' time counter | `133536384000000000` | `133536384000000000` | same |
| `time.leap_day_in_wrong_year` | Convert 29 February 2023, which does not exist, to the time counter | `error 87` (invalid value) | `error 87` (invalid value) | same |
| `time.before_1601` | Convert a date before Windows' calendar begins to the time counter | `error 87` (invalid value) | `error 87` (invalid value) | same |
| `number.rounds_half_up` | Calculate 7 x 3 / 2, which is halfway between two whole numbers | `11` | `11` | same |
| `number.rounds_negative_half` | Calculate -7 x 3 / 2 | `-11` | `-11` | same |
| `number.divide_by_zero` | Divide by zero with the function meant for scaling (-1 means it refused) | `-1` | `-1` | same |
| `number.result_too_large` | Calculate a result that does not fit (-1 means it refused) | `-1` | `-1` | same |
| `memory.one_byte_block_size` | Ask for one byte and see how much is set aside | `4096 bytes` | `4096 bytes` | same |
| `memory.block_alignment` | See where a new memory block starts | `0 bytes past a 64 KB boundary` | `0 bytes past a 64 KB boundary` | same |
| `memory.new_block_content` | Read new memory before writing to it | `0` | `0` | same |
| `memory.free_twice` | Give the same memory back twice | `error 487` (invalid address) | `error 487` (invalid address) | same |
| `module.load_missing` | Load a library that does not exist | `error 126` (library not found) | `error 126` (library not found) | same |
| `module.missing_function` | Look up a function that a library does not have | `error 127` (function not found) | `error 127` (function not found) | same |
| `environment.expand` | Fill in one variable that exists and one that does not (the number is the length of the result and one more, for the zero that ends a text) | `window-%PROBE_NOT_SET% (23)` | `window-%PROBE_NOT_SET% (23)` | same |
| `environment.read_missing` | Read a variable that does not exist | `error 203` (variable not found) | `error 203` (variable not found) | same |
| `environment.buffer_too_small` | Read a variable into too little space and see how much it needs | `needs 7` | `needs 7` | same |
| `mouse.double_click_time` | Ask how much time may pass between the two clicks of a double-click | `500 milliseconds` | `500 milliseconds` | same |
| `mouse.double_click_area` | Ask how far the mouse may move between them, in pixels | `4 x 4` | `4 x 4` | same |
| `start.missing` | Start a program that does not exist | `error 2` (file not found) | `error 2` (file not found) | same |
| `start.missing_from_desktop` | Start a program that does not exist, the way a double-click does | `error 2` (file not found) | `error 2` (file not found) | same |
| `start.empty` | Start an empty file with the name of a program | `error 193` (not a program) | `error 193` (not a program) | same |
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | see Differences |
| `start.text` | Start a text file renamed to a program | `error 216` (for another kind of computer) | `error 193` (not a program) | see Differences |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | see Differences |
| `start.cut_off` | Start a program of which only the first part is there | `error 193` (not a program) | `error 193` (not a program) | same |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | see Differences |
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 216` (for another kind of computer) | `error 193` (not a program) | see Differences |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | see Differences |
| `start.folder` | Start a folder as if it were a program | `error 5` (access denied) | `error 6` (invalid handle) | see Differences |
| `start.missing_library` | Start a program that needs a library that is not there | `started, then ended with 0xC0000135` | `started, then ended with 0xC0000135` | same |
| `icon.add_to_program` | Put four icons into a copy of the test program | `ok` | `ok` | same |
| `icon.program_without_icon` | Ask for the picture of a program that has none | `0 found, no picture` | `0 found, no picture` | same |
| `icon.first_of_several` | See which icon stands for a program that has four of them | `the one with a name` | `the one with a name` | same |
| `icon.size_16` | Ask for a picture of 16 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 16 pixels` | `the picture with 16 pixels` | same |
| `icon.size_24` | Ask for a picture of 24 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 32 pixels` | `the picture with 16 pixels` | see Differences |
| `icon.size_32` | Ask for a picture of 32 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 32 pixels` | `the picture with 32 pixels` | same |
| `icon.size_40` | Ask for a picture of 40 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 48 pixels` | `the picture with 48 pixels` | same |
| `icon.size_64` | Ask for a picture of 64 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 48 pixels` | `the picture with 48 pixels` | same |
| `icon.size_128` | Ask for a picture of 128 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 256 pixels` | `the picture with 48 pixels` | see Differences |
| `icon.size_256` | Ask for a picture of 256 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 256 pixels` | `the picture with 256 pixels` | same |
| `icon.colours` | Choose between two pictures of the same size with 24 and 32 bits of colour | `32 bits` | `32 bits` | same |
| `window.open_right_of_screen` | Open a window to the right of the screen | `where it asked, title bar not on the screen` | `where it asked, title bar not on the screen` | same |
| `window.open_below_screen` | Open a window below the screen | `where it asked, title bar not on the screen` | `where it asked, title bar not on the screen` | same |
| `window.open_above_screen` | Open a window above the screen | `where it asked, title bar not on the screen` | `where it asked, title bar not on the screen` | same |
| `window.open_left_of_screen` | Open a window to the left of the screen | `where it asked, title bar not on the screen` | `where it asked, title bar not on the screen` | same |
| `window.open_anywhere` | Open a window and let the system choose the place | `title bar on the screen` | `title bar on the screen` | same |
| `window.restore_outside_screen` | Put a window back at a saved place outside the screen | `moved, title bar on the screen` | `moved, title bar on the screen` | same |
| `window.hanging_for_3_seconds` | Ask whether a window responds when its program has not answered for 3 seconds | `responding` | `responding` | same |
| `window.hanging_for_8_seconds` | The same after 8 seconds | `not responding` | `not responding` | same |
| `process.after_its_starter_ends` | End the program that started another program, as when the desktop crashes | `keeps running` | `keeps running` | same |

### How long threads wait for each other

| Measurement | With NTSYNC | Without |
|---|---|---|
| taking turns | 16.04 microseconds | 45.93 microseconds |
| four threads and one lock | 6.32 microseconds | 20.95 microseconds |
| any of eight events | 2.60 microseconds | 37.78 microseconds |

### Measurements

Open files and requests show how much Windows programs ask of the shared part of Wine. Less is better. The limits are 2500 and 4500.

- from power-on to the desktop = 11.5 seconds
- first start of a program = 0.2 seconds
- second start of the same program = 0.3 seconds
- the desktop is back after its own crash = 0.5 seconds
- memory in use = 299 MB
- open files = 1976
- requests to the shared part of Wine during the second start = 3657
