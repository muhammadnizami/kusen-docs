# FSD 001: comparison test

*Status: done, owner to confirm. Milestone: 0. Work items: [2](https://github.com/muhammadnizami/kusen/issues/2), [14](https://github.com/muhammadnizami/kusen/issues/14).*

## Purpose

Kusen should behave like Windows, so we need a quick and honest way to see where it does not. This system runs one test program on real Windows and on Kusen, compares what it reports, and writes a report that people can read.

## Words used here

- **Probe:** the test program, `probe.exe`.
- **Case:** one thing the probe tries, such as opening a file that does not exist.
- **Known difference:** a case where Kusen is allowed to differ for now, listed with a reason and the answers of both systems.

## What the probe tries

75 cases in 13 groups. [The list](https://github.com/muhammadnizami/kusen/blob/main/tests/conformance/cases.json) explains each one.

| Group | Cases | About |
|---|---|---|
| path | 6 | Cleaning up unusual paths, and reserved names |
| file | 13 | Opening, creating, renaming, deleting and searching, also when it is not allowed |
| string | 5 | Comparing, sorting and converting text |
| time | 4 | Converting dates, also dates that do not exist |
| number | 4 | Rounding, dividing by zero, and results that are too large |
| memory | 4 | Asking for memory and giving it back |
| module | 2 | Libraries and functions that do not exist |
| environment | 3 | Reading and filling in variables |
| mouse | 2 | Double-clicks |
| start | 12 | Starting files that are missing, damaged or made for another processor, and programs that lack a library |
| icon | 11 | Choosing one picture from several, and programs without one |
| window | 8 | Windows outside the screen, and windows that hang |
| process | 1 | What happens to a program when the one that started it ends |

## Behaviour

| Number | It must |
|---|---|
| R1 | Run the same `probe.exe` file on Windows and on Kusen. Its name may differ there, its content may not |
| R2 | Let the probe only report what happened. It never says pass or fail |
| R3 | Give every case one result: same, different, missing, known difference, known difference that now matches, or known difference that changed. If the case cannot be judged, the result says why: no explanation, no reason, or not run at all |
| R4 | Pass only if every case is the same or a known difference. Missing cases, damaged or empty results, empty answers, lines after the end, results that do not say which program, system and version they come from (for Kusen also the kernel and Wine), results that come from the wrong system, and a probe that stopped early all fail |
| R5 | Keep known differences in a file, each with a reason, a link to its work item and both answers. If one starts to match, either answer changes or the reason is blank, fail until the file is corrected |
| R6 | Explain every case in plain language. A case with a missing or empty explanation fails. An explanation has at least 10 characters |
| R7 | Write a report with a summary, the differences first, all cases, the versions of both systems, the date and the commit. Show the same report on the page of the GitHub run. The report for 32-bit programs says so in its title |
| R8 | Keep everything the probe reported on both systems as text files next to the report, and link them from it. Error messages of the program, up to 20 lines, are in `console.log` in the download. If the run fails, they are also in its log |
| R9 | Run on every push, even if other tests fail. Only what it needs itself can stop it: the test programs, Wine, the image and the machine. Run with no network connection inside the virtual machine. If the machine reports a network device, fail |
| R10 | End with a clear failure if the virtual machine hangs or does not switch off, or if the probe hangs or crashes. Show the error message of the program |

### Time limits

| Step | Limit |
|---|---|
| The program, on Kusen | 120 seconds, then 10 more until it is ended by force |
| Starting the virtual machine | 240 seconds, on top of the program's limit |
| Switching it off | 60 seconds |
| The whole job on GitHub | 10 minutes for Windows, 20 for Kusen. Building Wine first, if it changed, may take 90 |

## Checks

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1, R9 | Push a change and open the run on GitHub | Both systems ran a probe with the same checksum |
| C2 | R3, R4 | Change one value in a copy of the Kusen results and compare again | The comparison fails and names that case |
| C3 | R4 | Compare against an empty file | The comparison fails |
| C4 | R5 | List a matching case as a known difference. Then list a differing case with another answer, and with a blank reason | The comparison fails each time, and the report says why |
| C5 | R6 | Remove one explanation, then empty another | The comparison fails, and the report names the case |
| C6 | R7, R8 | Open the report of a normal run | A reader who has not seen the code can tell what was tested and what differed, and can open the complete output of both systems |
| C7 | R10 | Run with a program that never ends, and with one that crashes | The run fails within its time limit and says why |
| C8 | R4, R9, R10 | Try results from the same system twice, results that do not say where they come from, a machine with a network, and a machine that stays on | Each one fails and says why. So do results from another Linux system, and a damaged detail |
| C9 | R2 | Read what the probe wrote | The words "pass" and "fail" do not appear |

## Not included

- Using programs by hand, and screenshots of them. The probe opens windows but nobody clicks in them. [FSD 004](004-operating-the-machine.md) adds this.
- Windows 11 itself. GitHub's Windows machines run Windows Server 2025. Runs on a Windows 11 PC follow once one is set up for it.

## Open questions

None.
