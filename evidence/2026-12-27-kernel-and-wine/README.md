# Newer kernel and our own Wine, 27 December 2026

**Pass, after fixes.** Tested: [FSD 005](../../fsd/005-kernel-and-wine.md). Commit: [`a12581e`](https://github.com/muhammadnizami/kusen/commit/a12581e). [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52038234047).

Kusen now builds Wine 11.0 itself and uses Linux 7.3 from Debian's backports. Threads wait for each other much faster, 32-bit programs run, and our first own correction of Wine works: it refuses dates that do not exist, as Windows does.

All of this ran in a virtual machine. The speed numbers measure only waiting between threads. How much a real program or a game gains from it is not tested.

![A window of a 32-bit program](C9-32-bit-program.png)

*A 32-bit program, started with a double-click.*

## How long threads wait for each other

In microseconds. Less is better.

| | Before: Wine 10, Linux 6.12 | Now | Now, with NTSYNC switched off | Windows |
|---|---|---|---|---|
| Two threads take turns | 53.4 | **18.3** | 47.8 | 17.8 to 22.5 |
| Four threads need one lock | 24.8 | **8.9** | 19.7 | 9.1 to 11.5 |
| Waiting for any of eight events | 43.1 | **2.6** | 41.0 | 0.7 to 0.9 |

Almost all of the gain comes from NTSYNC. The columns come from different runs, and Windows from other machines, so only large differences mean something. Between runs, the values for "now" went from 17 to 24, from 8 to 12 and from 1.5 to 2.7.

## Old and new side by side

QA started both systems three times each on [the same machine](https://github.com/muhammadnizami/kusen/actions/runs/52036079381).

| | Before | Now |
|---|---|---|
| From power-on to the desktop | 4.6 to 4.7 seconds | 4.4 seconds |
| Memory in use on the desktop | 339 to 347 MB | 361 to 362 MB |
| First start of a small program | 0.2 seconds | 0.2 seconds |
| Second start | 0.2 seconds | 0.2 to 0.3 seconds |
| Switching off | 0.8 to 0.9 seconds | 1.0 to 1.1 seconds |

Two values got slightly worse: about 20 MB more memory, and 0.2 seconds more to switch off. [A later experiment](https://github.com/muhammadnizami/kusen/actions/runs/52091829614) showed where they come from: the newer kernel uses about 50 MB more, our own Wine saves about as much, and the longer switching off comes with our own Wine. In the ordinary test runs, memory was between 296 and 310 MB, against 322 before, but those runs were on different machines and measure at another moment.

## Compared with Windows

| | Same | Known differences |
|---|---|---|
| 64-bit programs | 66 of 75, one more than before | 9 |
| [32-bit programs](32-bit/) | 67 of 75 | 8 |

No case got worse. Without NTSYNC, every answer is the same.

## What was found on the way

- **The first check for NTSYNC was wrong.** Debian's normal kernel headers contain the file that Wine looks for, but only half of its content. Wine would have been built without NTSYNC and said nothing.
- **Programs no longer noticed when Wine's central part stopped.** They wait inside the kernel now. Dead windows could stay on the screen, and switching off could take much longer. That part of Wine is now a service. When it stops, all programs end, and the desktop is back after about a second.
- **The audit** had 13 findings. The most serious one: settings that a program had just changed could be lost when the screen crashed. Several tests were too easy to pass. All are settled.
- **QA: pass with fixes.** Repeated crashes, crashes while programs start or hang, and switching off at bad moments never left the system unusable. One gap was closed afterwards: the build would not have noticed if database support were missing. The automatic checks cover that change, not a second round of QA. [The tests of QA](https://github.com/muhammadnizami/kusen/tree/qa-own-wine/tests/desktop).

## Known problems

- If Wine's central part itself crashes, settings of the last seconds are lost. A setting that was 35 seconds old survived. Wine 10 did the same.
- `DosDateTimeToFileTime` and one very late date still differ from Windows ([29](https://github.com/muhammadnizami/kusen/issues/29)).
- An administrator's command at a very unlucky moment can start Wine's central part twice ([30](https://github.com/muhammadnizami/kusen/issues/30)).
- The problems of the [first desktop](../2026-12-26-first-desktop/#known-problems) are still there.

## Every step

- [NTSYNC and the 32-bit program](steps.txt)
- [Crashes and switching off](steps-robust.txt)
- [The kernel is Debian's](signature.txt)
- [The build names missing libraries](missing-library.txt)
- Speed: [before](speed-before.txt), [now](speed.txt), [without NTSYNC](speed-without-ntsync.txt), [Windows](speed-windows.txt)

## The comparison with Windows

One test program ran on both systems. It tries small things that Windows programs do, such as opening a file that does not exist, and writes down what happened. Windows is always taken to be right.

Compared on 27 December 2026 at 01:56 UTC. Commit: `a12581e44d44c5edae27cb997138bb0524b743d9`. [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52038234047).

|  | Windows | Kusen |
|---|---|---|
| System | Microsoft Windows Server 2025 Datacenter | Kusen 0.1 test image |
| Test program (SHA-256) | 1e6ce727958ac5849ce5f84a19a883d1a4ef9ab48ceefca262ff5d7b0efdc8e8 | 1e6ce727958ac5849ce5f84a19a883d1a4ef9ab48ceefca262ff5d7b0efdc8e8 |
| Windows version that programs see | 10.0.26100 | 10.0.19045 |
| Kernel |  | Linux 7.3.8+deb13-amd64 |
| Wine |  | wine-11.0 |
| NTSYNC |  | yes |
| Network connection |  | none |

The two Windows versions may differ, because Kusen chooses which version it shows to programs.

The complete output of each system: [Windows](windows.txt) and [Kusen](ours.txt).

## Differences

| Case | What was tried | Windows | Kusen | Result |
|---|---|---|---|---|
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` | `error 6` | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text` | Start a text file renamed to a program | `error 216` | `error 193` | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` | `error 6` | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` | `error 6` | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 216` | `error 193` | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 216` | `error 6` | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.folder` | Start a folder as if it were a program | `error 5` (access denied) | `error 6` | known difference. Wine gives another reason than "not allowed". Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `icon.size_24` | Ask for a picture of 24 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 32 pixels` | `the picture with 16 pixels` | known difference. Wine enlarges the smaller picture instead of shrinking the bigger one. Work item [23](https://github.com/muhammadnizami/kusen/issues/23). |
| `icon.size_128` | Ask for a picture of 128 pixels from an icon that has 16, 32, 48 and 256 | `the picture with 256 pixels` | `the picture with 48 pixels` | known difference. Wine enlarges the smaller picture instead of shrinking the bigger one. Work item [23](https://github.com/muhammadnizami/kusen/issues/23). |

## All cases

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
| `start.empty` | Start an empty file with the name of a program | `error 193` | `error 193` | same |
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` | `error 6` | see Differences |
| `start.text` | Start a text file renamed to a program | `error 216` | `error 193` | see Differences |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` | `error 6` | see Differences |
| `start.cut_off` | Start a program of which only the first part is there | `error 193` | `error 193` | same |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` | `error 6` | see Differences |
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 216` | `error 193` | see Differences |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 216` | `error 6` | see Differences |
| `start.folder` | Start a folder as if it were a program | `error 5` (access denied) | `error 6` | see Differences |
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
