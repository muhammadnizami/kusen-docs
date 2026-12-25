# Comparison test, 25 December 2026

*Work item [2](https://github.com/muhammadnizami/kusen/issues/2). Specifications: [FSD 001](../../fsd/001-comparison-test.md) and [FSD 003](../../fsd/003-safety-check.md).*

## What this is

The first test report of Kusen, and the first check of the test system itself. A small program tried 41 things that Windows programs do, such as opening a file that does not exist. The same file ran on real Windows and on Kusen in a virtual machine, and the answers were compared.

**Result: pass.** Kusen gave the same answer as Windows in 40 of 41 cases. The other one is a known difference. This shows that the test system works. It does not show yet that everyday programs run.

## QA

A separate QA session tested the work in three rounds, without seeing how it was built. It followed every check in the specifications and then tried to make wrong results pass. In the end it passed the work. The most useful things it found:

| What QA found | What changed |
|---|---|
| The safety check read the files on disk, so a password that was deleted in a later commit could still have reached the public history. Nothing had: the whole history was checked and is clean | It now checks every version of every file, and every message, name and tag |
| It doubted the check for crashed programs, and was right. In [one run](https://github.com/muhammadnizami/kusen/actions/runs/51803124065), Wine reported a crashed program as a normal end | Wine's crash handler is off, and a program must print its last line to count as finished |
| The case for replacing a file never looked whether the old text was gone | The case now starts with text in the file and reports what is left |
| Blank explanations, blank reasons, the same results given twice and a missing screenshot all passed | Each one fails and says why |

Two things QA could not check itself: it could not build the test program, and it tried most failures of the virtual machine with a stand-in. The run on GitHub covers a program that hangs and one that crashes in a real virtual machine.

## Known problems

- Kusen accepts 29 February 2023, a date that does not exist: work item [9](https://github.com/muhammadnizami/kusen/issues/9).
- The safety check has small gaps left: work item [10](https://github.com/muhammadnizami/kusen/issues/10).
- The Windows side is Windows Server 2025. A run on Windows 11 is still to come: work item [5](https://github.com/muhammadnizami/kusen/issues/5).

## The comparison

One test program ran on both systems. It tries small things that Windows programs do, such as opening a file that does not exist, and writes down what happened. Windows is always taken to be right.

Compared on 25 December 2026 at 15:34 UTC. Commit: `794ba55a3bdf7a3e3c28daea430a48df3789817a`. [The run on GitHub](https://github.com/muhammadnizami/kusen/actions/runs/51807543219).

|  | Windows | Kusen |
|---|---|---|
| System | Microsoft Windows Server 2025 Datacenter | Kusen test image |
| Test program (SHA-256) | 059f271d9582d471b79adfd74e454389aff189b979e3a7a5aa6c461750b791c9 | 059f271d9582d471b79adfd74e454389aff189b979e3a7a5aa6c461750b791c9 |
| Windows version that programs see | 10.0.26100 | 10.0.19043 |
| Kernel |  | Linux 6.12.122+deb13-amd64 |
| Wine |  | wine-10.0 (Debian 10.0~repack-6) |
| Network connection |  | none |

The two Windows versions may differ, because Kusen chooses which version it shows to programs.

### Differences

| Case | What was tried | Windows | Kusen | Result |
|---|---|---|---|---|
| `time.leap_day_in_wrong_year` | Convert 29 February 2023, which does not exist, to the time counter | `error 87` (invalid value) | `133221024000000000` | known difference. Wine 10 accepts the date and returns 1 March 2023. Work item [9](https://github.com/muhammadnizami/kusen/issues/9). |

### Screenshot

The Kusen virtual machine at the end of the run. Its text screen cannot draw every letter, so the table below has the exact answers.

![Screen of the Kusen virtual machine](screen.png)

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
| `time.leap_day_in_wrong_year` | Convert 29 February 2023, which does not exist, to the time counter | `error 87` (invalid value) | `133221024000000000` | see Differences |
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
| `environment.expand` | Fill in one variable that exists and one that does not (the number is the length of the result) | `window-%PROBE_NOT_SET% (23)` | `window-%PROBE_NOT_SET% (23)` | same |
| `environment.read_missing` | Read a variable that does not exist | `error 203` (variable not found) | `error 203` (variable not found) | same |
| `environment.buffer_too_small` | Read a variable into too little space and see how much it needs | `needs 7` | `needs 7` | same |
