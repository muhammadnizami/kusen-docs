# Audit of milestone 1, 27 December 2026

**Pass, after fixes.** A separate session compared all five specifications with the code and the tests and found 51 differences. All were real. They are settled, and a tester who did not know them has tested the result. Commit: [`6e8ee13`](https://github.com/muhammadnizami/kusen/commit/6e8ee13). [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52121497584).

All of this ran in a virtual machine, with small test programs. It says nothing yet about real PCs, large programs or games.

| | |
|---|---|
| ![A maximised window fills the screen](C14-maximised.png) A maximised window | ![A window near the right edge](C12-edge.png) A program asked for a place partly outside the screen. The whole title bar is visible |
| ![A question whether to end a program](robust-end-process-question.png) A program that hangs is listed at the bottom, and can be ended | |

## What the audit found

The [full report](audit-report.md) lists every finding. Most were tests that were easier than the specification, or things that worked but were written nowhere. What a user would have noticed:

- The close button of a new window could be outside the screen.
- Programs that are too old (16-bit) or made for another processor were called damaged. Kusen now says the real reason.
- Some programs showed the usual picture although they have their own.
- The safety check let some forms of passwords through.

## What the stricter tests found

These are faults that nobody had seen before, because the old tests did not look.

- **Maximised windows** got the full size but stayed where they were, with their buttons outside the screen. Two small corrections of Wine solve this ([32](https://github.com/muhammadnizami/kusen/issues/32)).
- **When the screen changed its size** while Kusen was running, the desktop did not follow. The earlier tests only started Kusen at each size.

## QA

Two rounds. The first: pass with small fixes. Three attack runs ([1](https://github.com/muhammadnizami/kusen/actions/runs/52110208854), [2](https://github.com/muhammadnizami/kusen/actions/runs/52114096115), [3](https://github.com/muhammadnizami/kusen/actions/runs/52115116399)) showed that a maximised window came back in the wrong place when it had been minimised in between, or could not be restored after the window manager crashed. Two protections in our tools could be removed without a test noticing, and one form of password was missed. After the fixes, the same tester repeated the attacks: [ready to merge](https://github.com/muhammadnizami/kusen/actions/runs/52121766292).

On the way, five runs of our own tests failed ([1](https://github.com/muhammadnizami/kusen/actions/runs/52093141045), [2](https://github.com/muhammadnizami/kusen/actions/runs/52097309540), [3](https://github.com/muhammadnizami/kusen/actions/runs/52101435068), [4](https://github.com/muhammadnizami/kusen/actions/runs/52106938050) and [5](https://github.com/muhammadnizami/kusen/actions/runs/52116972269)). Some showed the faults above, others were mistakes in the new tests.

## Also tried

- **One command builds everything** on a machine that has nothing yet, Wine included, and the result starts. [Run](https://github.com/muhammadnizami/kusen/actions/runs/52116972325).
- **Ubuntu instead of Debian:** all tests pass there, too, except that Debian's signature on the kernel cannot be checked. [Decision 2](../../decisions/0002-debian.md) has the details. This was before QA's fixes.
- **Why memory and switching off got slightly worse** with the [newer kernel and our own Wine](../2026-12-27-kernel-and-wine/). We [mixed old and new](https://github.com/muhammadnizami/kusen/actions/runs/52091829614), with three starts each:

| | Old kernel, old Wine | Old kernel, our Wine | New kernel, our Wine |
|---|---|---|---|
| Memory in use | 321 to 340 MB | 271 to 282 MB | 322 to 335 MB |
| Switching off | 0.8 to 0.9 seconds | 1.1 to 1.2 seconds | 0.9 to 1.1 seconds |

The newer kernel needs about 50 MB more, and our own Wine saves about as much. Switching off takes longer with our own Wine, which now writes its settings and ends programs in order.

## Known problems

- Alt+Tab also goes to the empty desktop, and a window that comes back this way does not always get the keyboard ([26](https://github.com/muhammadnizami/kusen/issues/26)).
- A window that hangs can stay almost outside the screen when the screen gets smaller ([24](https://github.com/muhammadnizami/kusen/issues/24)).
- A program that changes its own size many times within a second can end up too large, and once the desktop took longer than 9 seconds to come back after three crashes in a row. These and other small gaps are in one [work item](https://github.com/muhammadnizami/kusen/issues/33).
- Some pictures of programs and files are not shown ([28](https://github.com/muhammadnizami/kusen/issues/28)).
- The older problems of the [first desktop](../2026-12-26-first-desktop/#known-problems) and of [our own Wine](../2026-12-27-kernel-and-wine/#known-problems) are still there.

## Every step

- [The desktop](steps.txt), [after starting again](steps-second-start.txt), and [attempts to break it](steps-robust.txt)
- [The kernel is Debian's](signature.txt), and [the build names a missing library](missing-library.txt)
- [32-bit programs compared with Windows](32-bit/): 67 of 75 cases are the same

## The comparison with Windows

One test program ran on both systems. It tries small things that Windows programs do, such as opening a file that does not exist, and writes down what happened. Windows is always taken to be right.

Compared on 27 December 2026 at 14:21 UTC. Commit: `6e8ee13ecc5eb1377be4d3b855577371073e1662`. [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/52121497584).

|  | Windows | Kusen |
|---|---|---|
| System | Microsoft Windows Server 2025 Datacenter | Kusen 0.1 test image |
| Test program (SHA-256) | 7aaad32d462a79b1d36ac6703bcb930962d728d81571c27f18bac2758745a991 | 7aaad32d462a79b1d36ac6703bcb930962d728d81571c27f18bac2758745a991 |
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
| `start.other_processor` | Start a program made for another kind of processor (ARM) | `error 216` (for another kind of computer) | `error 193` (not a program) | known difference. Wine says that it is not a program, Windows that it is for another kind of computer. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
| `start.other_processor_from_desktop` | Start a program made for another kind of processor (ARM), the way a double-click does | `error 216` (for another kind of computer) | `error 6` (invalid handle) | known difference. Wine loses the real reason. Work item [22](https://github.com/muhammadnizami/kusen/issues/22). |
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

## How long threads wait for each other

| Measurement | With NTSYNC | Without |
|---|---|---|
| taking turns | 23.17 microseconds | 56.53 microseconds |
| four threads and one lock | 11.60 microseconds | 22.76 microseconds |
| any of eight events | 2.64 microseconds | 51.64 microseconds |

## Measurements

Open files and requests show how much Windows programs ask of the shared part of Wine. Less is better. There are no limits for these numbers yet.

- from power-on to the desktop = 7.8 seconds
- first start of a program = 0.3 seconds
- second start of the same program = 0.3 seconds
- the desktop is back after its own crash = 0.5 seconds
- memory in use = 307 MB
- open files = 1957
- requests to the shared part of Wine during the second start = 3650
