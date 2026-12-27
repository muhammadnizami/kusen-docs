# Comparison report: Windows and Kusen, 32-bit programs

**PASS.** 67 of 75 cases behave the same. Known differences: 8.

One test program ran on both systems. It tries small things that Windows programs do, such as opening a file that does not exist, and writes down what happened. Windows is always taken to be right.

Compared on 27 December 2026 at 14:21 UTC. Commit: `6e8ee13ecc5eb1377be4d3b855577371073e1662`. [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52121497584).

|  | Windows | Kusen |
|---|---|---|
| System | Microsoft Windows Server 2025 Datacenter | Kusen 0.1 test image |
| Test program (SHA-256) | b1bbf3924c337b10fb3e4225086c5963ea9d9c7c67e569b88a71c2ba0967ab8d | b1bbf3924c337b10fb3e4225086c5963ea9d9c7c67e569b88a71c2ba0967ab8d |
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
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text` | Start a text file renamed to a program | `error 216` (for another kind of computer) | `error 193` (not a program) | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.folder` | Start a folder as if it were a program | `error 5` (access denied) | `error 6` (invalid handle) | known difference. Wine gives another reason than "not allowed". Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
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
| `start.empty` | Start an empty file with the name of a program | `error 193` (not a program) | `error 193` (not a program) | same |
| `start.empty_from_desktop` | Start an empty file with the name of a program, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | see Differences |
| `start.text` | Start a text file renamed to a program | `error 216` (for another kind of computer) | `error 193` (not a program) | see Differences |
| `start.text_from_desktop` | Start a text file renamed to a program, the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | see Differences |
| `start.cut_off` | Start a program of which only the first part is there | `error 193` (not a program) | `error 193` (not a program) | same |
| `start.cut_off_from_desktop` | Start a program of which only the first part is there, the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | see Differences |
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 193` (not a program) | `error 193` (not a program) | same |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 193` (not a program) | `error 6` (invalid handle) | see Differences |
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
