# Audit of milestone 1

**Compared:** `kusen` at `a12581e`, `kusen-docs` at `5dbeeb1`, `kusen-skills` at `31797cc`. All five chapters (FSD 001 to 005), the five points of milestone 1 in the roadmap, and the documents the chapters refer to.

**Method:** reading only. No program, test or build was run. Search patterns and small rules were tried on made-up examples in a separate script. This report names no fixes and does not say which side is right.

**Result:** 51 findings: 16 of kind A, 8 of kind B, 4 of kind C, 15 of kind D, 8 of kind E.

How to read the tables:

- Paths without a repository belong to `kusen`. `docs:` means `kusen-docs`.
- `tests.yml` is `.github/workflows/tests.yml`. `use.txt`, `again.txt`, `name.txt`, `robust.txt`, `wine.txt`, `editor.txt`, `failing.txt` and `never.txt` are in `tests/desktop/`. `test_*.py` are in `tools/`.
- **F3** means finding 3 below. **Picture** means that the test only saves a picture, and a person has to judge it.

## 1. Every requirement and check

### FSD 001, comparison test

| Item | Code | Test | Findings |
|---|---|---|---|
| R1 same file on both systems | `tests.yml:61`, `image/overlay/usr/local/lib/test-run/run:55`, `tools/compare.py:114` | `test_compare.py:130` | |
| R2 the probe never judges | `tests/conformance/src/main.rs:41-48` | `tests.yml:66`, `test_compare.py:249` | |
| R3 one result per case | `tools/compare.py:78-98` | `test_compare.py:23-62` | |
| R4 when to pass | `tools/compare.py:45-70`, `101-123` | `test_compare.py:130-220` | F29 |
| R5 known differences | `tools/compare.py:94-97` | `test_compare.py:41-57`, `255` | |
| R6 explanations, at least 10 characters | `tools/compare.py:27`, `82` | `test_compare.py:59-62`, `241` | |
| R7 the report | `tools/compare.py:150-180`, `214-223` | `test_compare.py:101-128`, `171` | F19, F47 |
| R8 complete output kept | `tools/compare.py:198-202`, `218`, `tests.yml:248-260` | `test_compare.py:106` | F36 |
| R9 on every push, also if other tests fail, no network | `tests.yml:3`, `126`, `tools/run_vm.py:53`, `image/overlay/usr/local/lib/test-run/run:51`, `tools/compare.py:116` | `test_compare.py:145`, `252`, `test_run_vm.py:85` | F2 |
| R10 hang, crash, machine stays on | `tools/run_vm.py:82-123` | `test_run_vm.py:35-83`, `tests.yml:192-203` | |
| Limits: 120 + 10, 240, 60 seconds | `tools/run_vm.py:22-23`, `131`, `image/overlay/usr/local/lib/test-run/run:48` | None for the numbers | F37 |
| Limits: 10 and 20 minutes | `tests.yml:38`, `128` | None | F42 |
| C1 | as R1 | `test_compare.py:130` | |
| C2 | as R3 | `test_compare.py:33`, `101` | |
| C3 | as R4 | `test_compare.py:36`, `186` | |
| C4 | as R5 | `test_compare.py:44-54`, `158` | |
| C5 | as R6 | `test_compare.py:59`, `158` | |
| C6 | as R7, R8 | `test_compare.py:101-110`, `171` | F47 |
| C7 | as R10 | `test_run_vm.py:35-53`, `tests.yml:192-203` | |
| C8 | as R4, R9, R10 | `test_compare.py:139-147`, `test_run_vm.py:82` | |
| C9 | as R2 | `tests.yml:66`, `test_compare.py:249` | |
| "75 cases in 13 groups" | `tests/conformance/src/cases.rs`, `tests/conformance/src/desktop.rs` | `test_compare.py:241` | F38 |

### FSD 002, first desktop

| Item | Code | Test | Findings |
|---|---|---|---|
| R1 from power-on to the desktop | `image/build.sh:55-56`, `image/overlay/etc/systemd/system/desktop.service` | `use.txt:5` | |
| R2 background, name and version | `desktop/src/main.rs:253-277`, `image/build.sh:44-52` | Picture, `use.txt:8` | F15, F45 |
| R3 one icon per item, own picture, name | `desktop/src/main.rs:104-160`, `253-273`, `desktop/src/program_file.rs`, `desktop/src/logic.rs:15-52`, `69` | `desktop/src/logic.rs:126-180`, `desktop/src/program_file.rs:141-271`, `use.txt:14`, `robust.txt:101-104` | F10, F11, F16, F26 |
| R4 start with a double-click | `desktop/src/main.rs:343-350`, `desktop/src/start.rs` | `use.txt:24-25` | F8, F24 |
| R5 keyboard | `desktop/src/main.rs:351-363`, `desktop/src/logic.rs:55-66` | `desktop/src/logic.rs:158`, `use.txt:65-71`, `robust.txt:8-17` | |
| R6 message with name and reason | `desktop/src/start.rs:13-66`, `desktop/src/logic.rs:77-106` | `desktop/src/logic.rs:183-206`, `use.txt:77-91` | F8, F9, F15, F37 |
| R7 move, resize, minimise, close | `image/overlay/usr/local/share/desktop/openbox.xml`, `desktop/src/main.rs:189-230`, `279-293`, `378-404` | `use.txt:29-63`, `robust.txt:66-98` | F7, F25, F27 |
| R8 within two seconds | `desktop/src/main.rs:34`, `336-339` | `use.txt:11-20`, `robust.txt:52-58` | F15 |
| R9 1280 x 800 to 1920 x 1080 | `desktop/src/logic.rs:27-37`, `desktop/src/main.rs:85`, `364-368` | `desktop/src/logic.rs:144`, `again.txt:4`, `tests.yml:221` | F15 |
| R10 power button | `image/packages.txt:2`, `8-9`, `TimeoutStopSec` in the four services | `use.txt:139-140`, `again.txt:10-11` | |
| R11 name from the branding file | `image/build.sh:22`, `44-53`, `desktop/src/main.rs:422`, `tools/compare.py:14` | `test_branding.py:9`, `name.txt`, `tests.yml:231-235` | F15, F41 |
| R12 start time and memory in the report | `tools/operate_vm.py:247-251`, `tests.yml:222` | `use.txt:6`, `9` | F17 |
| R13 crash and hang | `image/overlay/etc/systemd/system/desktop.service:10`, `21`, `desktop/src/main.rs:234-243`, `desktop/src/start.rs:86-93` | `use.txt:93-111`, `robust.txt:54-88` | F14 |
| R14 back within five seconds | `image/overlay/etc/systemd/system/desktop.service:16-21` | `use.txt:129-136`, `robust.txt:21-36` | |
| R15 title bar on the screen | `desktop/src/logic.rs:110-119`, `desktop/src/main.rs:200-208` | `desktop/src/logic.rs:209-220`, `use.txt:121-127` | F5, F6, F7 |
| R16 no administrator rights | `image/build.sh:54`, `User=user` in three services, `image/overlay/etc/X0.hosts` | `use.txt:113-117` | |
| R17 first and second start | `tools/operate_vm.py:247-251` | `use.txt:23-26`, `69-72` | F12 |
| C1 | as R1, R2 | `use.txt:4-8`. Picture | F15 |
| C2 | as R3, R8 | `use.txt:11-17`. Picture | F15, F16 |
| C3 | as R4, R7 | `use.txt:22-63` | |
| C4 | as R5 | `robust.txt:8-11`. In `use.txt:66` the mouse is used first | |
| C5 | as R6 | `use.txt:77-83`. The text of the message: picture | F15 |
| C6 | as R9 | `use.txt`, `again.txt:4`. Picture | F13, F15 |
| C7 | as R10 | `again.txt:5-6`, `tests.yml:220` | |
| C8 | as R11 | `name.txt`. Mostly picture | F15 |
| C9 | as R12, R17 | None looks at the report | F17 |
| C10 | as R13 | `use.txt:93-111` | F14 |
| C11 | as R14 | `use.txt:129-136` | |
| C12 | as R15 | `use.txt:121-127` | F6 |
| C13 | as R16 | `use.txt:113-117` | |
| B1 same answers as Windows | `tools/run_vm.py:63-65` | `tests.yml:179-183` | |
| B2 the folder is never changed | No writing code in `desktop/src/` | `use.txt:19`, `137` | F13 |
| B3 still starts and switches off | as R10 | `use.txt:139`, `again.txt` | |
| "How Windows behaves" | `desktop/src/main.rs:409-411`, `desktop/src/start.rs:10`, `43-65`, `desktop/src/program_file.rs:103-116` | `tests/conformance/src/desktop.rs` | F9, F11, F44 |

### FSD 003, safety check

| Item | Code | Test | Findings |
|---|---|---|---|
| R1 before every push and on GitHub | `.githooks/pre-push`, `tests.yml:10-21`, `.github/workflows/guard.yml`, `docs:.github/workflows/guard.yml`, `kusen-skills/.github/workflows/guard.yml` | `test_guard.py:443`, `475` | F35 |
| R2 everything that a push publishes | `tools/guard.py:187-198`, `237-307` | `test_guard.py:234-325` | |
| R3 secrets, addresses, user folders | `tools/guard.py:66-140` | `test_guard.py:93-151` | F28 |
| R4 file types, over 2 MB | `tools/guard.py:31-57`, `146-160` | `test_guard.py:153-171` | F30 |
| R5 UTF-16, mark, colours | `tools/guard.py:64`, `120-131`, `150-166` | `test_guard.py:112-136` | F34 |
| R6 says where, never what | `tools/guard.py:114-117`, `172-184`, `304` | `test_guard.py:138`, `327-392` | |
| R7 accepted findings | `tools/guard.py:216-229`, `342` | `test_guard.py:415-441` | |
| R8 only what is pushed, or staged and current | `tools/guard.py:319-341` | `test_guard.py:454-469` | F48 |
| Table "What it stops" and "Limits" | `tools/guard.py:32-57`, `79-110` | `test_guard.py:21-67`, `75-91` | F28, F30, F48 |
| C1 | as R1 | `test_guard.py:443` | |
| C2 | as R2 | `test_guard.py:234`, `246`, `287` | |
| C3 | as R2 | `test_guard.py:261`, `299`, `312` | |
| C4 | as R3, R5 | `test_guard.py:106`, `112`, `327` | F34 |
| C5 | as R4 | `test_guard.py:153`, `327` | |
| C6 | as R6 | `test_guard.py:327`, `349` | |
| C7 | as R7 | `test_guard.py:415`, `437` | |
| C8 | as R8 | `test_guard.py:459` | |
| C9 | as R1 | `test_guard.py:475` | F35 |

### FSD 004, operating the machine

| Item | Code | Test | Findings |
|---|---|---|---|
| R1 screen size, mouse, keyboard, no network | `tools/operate_vm.py:328-333`, `342`, `tools/run_vm.py:51-59` | `test_operate_vm.py:175` | |
| R2 steps in order | `tools/operate_vm.py:45-64`, `301-312` | `test_operate_vm.py:73` | |
| R3 click, drag, keys, type | `tools/operate_vm.py:189-207`, `218-232` | `test_operate_vm.py:73-92`, `editor.txt` | |
| R4 PNG | `tools/operate_vm.py:209-214` | `test_operate_vm.py:85`, `129` | |
| R5 commands | `tools/operate_vm.py:164-187`, `image/overlay/usr/local/lib/test-run/run:23-38` | `test_operate_vm.py:78`, `104-107` | F32 |
| R6 always a time limit | `tools/operate_vm.py:24-25`, `257-281` | `test_operate_vm.py:122-139` | F32 |
| R7 power button | `tools/operate_vm.py:252-286` | `test_operate_vm.py:136`, `editor.txt:27-28` | |
| R8 stops at the first problem, picture | `tools/operate_vm.py:317-323` | `test_operate_vm.py:117`, `tests.yml:241-247` | F33 |
| R9 record, nothing old | `tools/operate_vm.py:292-311`, `348-350` | `test_operate_vm.py:87-89`, `184` | F31 |
| R10 image unchanged, `--disk` | `tools/run_vm.py:56`, `tools/operate_vm.py:343` | `tests.yml:238-240`, `221`, `test_operate_vm.py:180` | |
| Table of steps | `tools/operate_vm.py:27-38` | `test_operate_vm.py:73-102`, `157` | F32 |
| C1 | as R1 to R5 | `editor.txt`, `tests.yml:239` | |
| C2 | as R6, R8 | `failing.txt`, `never.txt`, `tests.yml:241-247` | F33 |
| C3 | as R2 | `test_operate_vm.py:157`, `182` | |
| C4 | as R7 | `editor.txt:27`, `test_operate_vm.py:136` | |
| C5 | as R9 | `test_operate_vm.py:87` | |
| C6 | as R10 | `tests.yml:238-240` | |
| B1 | as FSD 001 | `tests.yml:179-183` | |

### FSD 005, kernel and Wine

| Item | Code | Test | Findings |
|---|---|---|---|
| R1 one release with a checksum | `wine/release`, `wine/build.sh:25-26` | `tests.yml:110-111` | F49 |
| R2 numbered patches with a description | `wine/build.sh:30-34`, `wine/patches/0001-refuse-29-february-in-other-years.patch` | `tests.yml:112-115`, only for the fit | F39 |
| R3 no part left out silently | `wine/build.sh:22-23`, `37-43` | `tests.yml:107-108`, `116-117` | F4, F21 |
| R4 missing library | `image/check-libraries`, `image/build.sh:38` | `tests.yml:162-173` | F20 |
| R5 newest signed kernel | `image/overlay/etc/apt/preferences.d/kernel`, `image/packages.txt:5` | `tests.yml:147-161` | |
| R6 NTSYNC for every program | `image/overlay/etc/modules-load.d/ntsync.conf` | `wine.txt:12`, `tests.yml:190` | |
| R7 works without NTSYNC | Wine itself | `tests.yml:178`, `190-191` | |
| R8 32-bit programs | `wine/build.sh:40` | `tests.yml:177`, `188-189`, `wine.txt:3-9` | F19 |
| R9 dates that do not exist | `wine/patches/0001-refuse-29-february-in-other-years.patch:16-17` | `tests/conformance/src/cases.rs:172-173` | |
| R10 measured in every report | `tests/conformance/src/bin/speed.rs`, `tests.yml:204-215` | `tests.yml:209-210` | F17, F19 |
| R11 one command, Wine used again | `image/build.sh:19`, `wine/build.sh:13-15` | Only the second half, `tests.yml:234` | F18, F46 |
| R12 shared part of Wine stops | `image/overlay/etc/systemd/system/wine.service`, `image/overlay/usr/local/lib/desktop/end-programs` | `robust.txt:120-130` | |
| R13 off within 20 seconds | `TimeoutStopSec=5` in the four services | `robust.txt:132-134`, `use.txt:139-140` | |
| R14 settings survive | `image/overlay/etc/systemd/system/screen.service:12`, `image/overlay/etc/systemd/system/wine.service:12` | `robust.txt:107-118`, only for the screen | F1 |
| C1 | as R1 | `tests.yml:110-111` | F49 |
| C2 | as R2 | `tests.yml:112-113` | |
| C3 | as R3 | `tests.yml:107-108` | |
| C4 | as R4 | `tests.yml:162-173` | F20 |
| C5 | as R5 | `tests.yml:147-161` | |
| C6 | as R6 | `wine.txt:8-12` | |
| C7 | as R7 | `tests.yml:178`, `190-191` | |
| C8 | as R8 | `tests.yml:177`, `188-189` | |
| C9 | as R8 | `wine.txt:8-11` | |
| C10 | as R9 | `tests/conformance/src/cases.rs:172-173`, `tests.yml:179-183` | |
| C11 | as R10 | `tests.yml:211-215` | F17 |
| C12 | as R11 | Indirect: `tests.yml:234` builds again where the packages for Wine are missing | F18 |
| C13 | as R12 | `robust.txt:120-130` | |
| C14 | as R13 | `robust.txt:132-134` | |
| C15 | as R14 | `robust.txt:107-118` | F1 |
| B1 every matching case still matches | as FSD 001 | `tests.yml:179-183` | F50 |
| B2 the desktop works as before | as FSD 002 | `use.txt`, `again.txt`, `name.txt`, `robust.txt` | |
| B3 not slower, and every worse value explained | None | `docs:evidence/2026-12-27-kernel-and-wine/README.md:25-37` | F3 |

### Milestone 1 in the roadmap

| Point (`docs:docs/03-roadmap.md`) | Code | Test | Findings |
|---|---|---|---|
| Line 21, one command builds the image | `image/build.sh` | `tests.yml:146`, with Wine already built | F18 |
| Line 22, reaches the desktop without typing | as FSD 002 R1 | `use.txt:5` | |
| Line 23, a double-click opens a window | as FSD 002 R4 | `use.txt:24-25` | |
| Line 24, crash or hang does not take the desktop down | as FSD 002 R13 | `use.txt:93-111` | F14 |
| Line 25, another branding file shows the other name everywhere | as FSD 002 R11 | `name.txt` | F15 |

## 2. Findings, most serious first

### F1 (A): nothing tests that settings survive a normal switch-off

- **Specification:** `docs:fsd/005-kernel-and-wine.md:32` (R14): keep settings that programs have just changed when the screen crashes "or the system switches off normally". Check C15 (line 57) covers only the screen crash.
- **Code:** `image/overlay/etc/systemd/system/wine.service:11-12` ends Wine in a way that should save them, with a limit of 5 seconds (line 16).
- **Test:** `robust.txt:107-118` changes a setting and ends the screen. No step changes a setting, switches off and reads it after the next start. `again.txt` does start a second time, but looks at no setting.
- **A user would notice:** if this breaks, settings are lost at every switch-off, and every test stays green.

### F2 (D): the comparison does not run when some other tests fail

- **Specification:** `docs:fsd/001-comparison-test.md:47` (R9): "Run on every push, even if other tests fail".
- **Code:** `tests.yml:126`: the comparison needs the jobs `windows` and `wine`. `tests.yml:51` runs the unit tests of the probe and of the desktop inside the job `windows`, before the probe runs. One failing desktop test therefore stops the comparison. In the comparison's own job, the kernel check (`tests.yml:147`) and the library check (`tests.yml:162`) also come before the probe.
- **Test:** `test_compare.py:252` names R9, but only makes sure that the job does not depend on `tools`.
- **A user would notice:** nothing directly. A builder gets no comparison and no report for such a push.

### F3 (A): two values got worse, and the evidence does not explain them

- **Specification:** `docs:fsd/005-kernel-and-wine.md:67` (B3): the evidence "explains every one that got worse".
- **Evidence:** `docs:evidence/2026-12-27-kernel-and-wine/README.md:37`: about 20 MB more memory and 0.2 seconds more to switch off. "We have not found the cause of either." The chapter is marked as done (`docs:fsd/005-kernel-and-wine.md:3`).
- **A user would notice:** slightly more memory in use.

### F4 (D): Wine is built without seven more parts than the specification says

- **Specification:** `docs:fsd/005-kernel-and-wine.md:72` lists what is left out: scanners, digital cameras, smart cards, fax and ISDN cards, network capture, Wayland. Line 71 says that Wine's side of sound, 3D and video is in the build.
- **Code:** `wine/build.sh:39` also leaves out `ffmpeg`, `gssapi`, `krb5`, `netapi`, `opencl`, `oss` and `v4l2`. Line 36 refers to "Not included" in FSD 005 for the reasons, but they are not there.
- **Test:** none looks at this list.
- **A user would notice:** webcams do not work in Windows programs (`v4l2`). Programs that calculate on the graphics card with OpenCL, or sign in to a company network with Kerberos, lose that function. A webcam is a planned topic in `docs:docs/06-weak-points.md:42`.

### F5 (D): a window can stay with its close button outside the screen

- **Specification:** `docs:fsd/002-first-desktop.md:27` (R15): every window opens "with its title bar on the screen, so that it can always be moved and closed".
- **Code:** `desktop/src/logic.rs:111-113`: 60 pixels of the title bar are enough. The top may be up to 9 pixels above the screen, or only 21 pixels above its lower edge.
- **Test:** `desktop/src/logic.rs:211` expects that a window from 1220 to 1520 on a screen of 1280 is left alone.
- **A user would notice:** a program that opens at the right edge shows a small piece of its title bar. The buttons to close and minimise cannot be reached until the window is moved.

### F6 (C): check C12 accepts a window whose title bar is above the screen

- **Specification:** `docs:fsd/002-first-desktop.md:64` (C12): "Its title bar is on the screen".
- **Test:** `use.txt:125-126` says "title bar included", but measures only the inside of the window. The title bar is 30 pixels above that (`docs:evidence/2026-12-26-first-desktop/steps.txt:30-34`: moved to 200, reported 230). The rule accepts every height from 0, so a title bar at -30 passes. To the right it accepts 1290 on a screen of 1280.
- **A user would notice:** nothing today. In the recorded run the window was fully visible. A later mistake could pass.

### F7 (D): maximised windows and tool windows are not brought back

- **Specification:** `docs:fsd/002-first-desktop.md:41`: the desktop moves "visible windows with a title bar that are not minimised". The only named gap is a window that hangs (line 69).
- **Code:** `desktop/src/main.rs:202` also skips maximised windows, and every window while the left mouse button is held. `desktop/src/main.rs:176` leaves out all tool windows (`WS_EX_TOOLWINDOW`), also those with a title bar. The same line keeps a minimised tool window out of the strip at the bottom, although R7 (line 19) says that a minimised window stays reachable.
- **Test:** none for these cases.
- **A user would notice:** a small tool window of a program can open outside the screen and stay there, or be lost after minimising.

### F8 (D): 16-bit programs can never start from the desktop, and the reason shown is wrong

- **Specification:** `docs:fsd/005-kernel-and-wine.md:73`: 16-bit programs "may work, but nothing tests them yet".
- **Code:** `desktop/src/logic.rs:86-89` refuses every file without the mark `PE`. 16-bit Windows programs have the mark `NE`. `desktop/src/start.rs:44-46` then stops before Wine is asked. The message is "The file is damaged or not complete."
- **Test:** none with such a file.
- **A user would notice:** an old but intact program is called damaged.

### F9 (D): programs for processors other than ARM are called damaged

- **Specification:** `docs:fsd/002-first-desktop.md:38`: the desktop looks into the file "to tell a program for another processor from a file that is no program".
- **Code:** `desktop/src/logic.rs:90-94` knows three ARM numbers. Any other processor, such as Itanium, gives "The file is damaged or not complete."
- **Test:** `desktop/src/logic.rs:194` checks only the number 0.
- **A user would notice:** a wrong reason for rare programs.

### F10 (D): some programs show the usual picture although they have their own

- **Specification:** `docs:fsd/002-first-desktop.md:15` (R3): "with the item's own picture". The only named gap is links (line 69).
- **Code:** `desktop/src/program_file.rs:12` and `61` give up when the resources are bigger than 64 MB. Lines 120 and 131 refuse pictures over 1024 pixels, packed ones and ones with another header. Lines 113-115 try only the best picture and no other one if that is refused. For files that are not programs, `desktop/src/main.rs:120-122` never looks into the file, so a picture file such as `.ico` does not show itself.
- **Test:** `desktop/src/program_file.rs:163` expects the 1024 limit. None tests the 64 MB limit.
- **A user would notice:** big installers, which often keep everything in their resources, have no picture of their own.

### F11 (D): the desktop chooses pictures in another way than the specification says

- **Specification:** `docs:fsd/002-first-desktop.md:40`: Windows mostly takes the next bigger one, "For 64 pixels it took 48, not 256". The desktop "asks for a size that Wine handles the same way".
- **Code:** `desktop/src/program_file.rs:103-116` does not ask Wine. It reads the file itself and always takes the next bigger one.
- **Test:** `desktop/src/program_file.rs:229` expects the picture of 256 for a size of 64. Windows took 48 (`docs:evidence/2026-12-27-kernel-and-wine/windows.txt`, `icon.size_64`).
- **A user would notice:** nothing today, because the desktop always asks for 48 (`desktop/src/main.rs:30`).

### F12 (C): the second start is measured from the Enter key, not from a double-click

- **Specification:** `docs:fsd/002-first-desktop.md:29` (R17): both starts are measured "from the double-click to the window".
- **Test:** `use.txt:23-26` measures the first start from a double-click. `use.txt:69-72` measures the second one from `keys ret`.
- **A user would notice:** the two numbers in the report are not measured in the same way. The double-click itself takes about 0.2 seconds of a value of 0.2 seconds.

### F13 (A): the check that files stay unchanged leaves out C6

- **Specification:** `docs:fsd/002-first-desktop.md:76` (B2): checksums "before and after C2 to C6 and C11".
- **Test:** `use.txt:19` and `137` compare checksums in the first run. The large screen of C6 runs in `again.txt`, which compares none. The list of checksums is in `/run` and is gone by then.
- **A user would notice:** nothing.

### F14 (C): C10 does not check that the third program still reacts

- **Specification:** `docs:fsd/002-first-desktop.md:62` (C10): "The third program and the desktop react as before".
- **Test:** `use.txt:110` only checks that the third window is still visible. A program that is frozen would pass. The desktop is used again in `use.txt:115`.
- **A user would notice:** nothing today.

### F15 (A): several checks end in a picture that no automatic test judges

- **Specification:** `docs:fsd/002-first-desktop.md:67`: "The checks run on every change".
- **Test:** these results are only saved as pictures. A run stays green if they are wrong:
  - C1: the name and version in the corner (`use.txt:8`)
  - C2: that the icon disappears within two seconds (`use.txt:17`). `robust.txt:52-58` would notice it indirectly
  - C5: the file name and the reason in the message (`use.txt:79-81` looks only for a window with the product name)
  - C6: that nothing is cut off (`again.txt:4`)
  - C8: that "Kusen" appears nowhere (`name.txt:6-8` looks only for one window titled "Example")
- The chapter does ask for these pictures (line 79), and a tester looked at them for the evidence. The automatic part is what is missing.
- **A user would notice:** a later mistake, such as a message without a reason, could stay unnoticed until somebody looks.

### F16 (A): the desktop is never tested with a program that has its own icon

- **Specification:** `docs:fsd/002-first-desktop.md:15` (R3) and `54` (C2).
- **Test:** the program that all checks copy (`tests/conformance/src/bin/window.rs`) has no icon, so every published picture shows the usual one. `desktop/src/program_file.rs:224` tests reading the file, not what appears on the screen. Only `robust.txt:22-24` copies parts of an editor and saves a picture that nothing judges.
- **A user would notice:** if own icons stopped appearing, no test would fail.

### F17 (A): a run with one failed step has a report without the measurements

- **Specification:** `docs:fsd/002-first-desktop.md:24` and `29` (R12, R17): "Measure on every run". `docs:fsd/005-kernel-and-wine.md:28` (R10): "in every report". `docs:docs/02-architecture.md:50` says the same.
- **Code:** `tests.yml:204`, `216` and `223` run only when every step before them worked. If one case differs from Windows, the report is written but has no speed, start time or memory. If `use.txt` stops at a step, the times measured before it do not reach the report.
- **Test:** no step checks that the report has the four numbers (C9, line 61). In `tests.yml:222` a missing number would not stop the run, because only the last command of the line counts. `tests.yml:210` does check the speed values.
- **A user would notice:** a reader of a failed run cannot see whether it also got slower.

### F18 (A): "one command" is never tested from the beginning

- **Specification:** `docs:fsd/005-kernel-and-wine.md:29` (R11) and `docs:docs/03-roadmap.md:21`: one command builds the whole image.
- **Test:** `tests.yml:81-121` builds Wine in a job of its own, with its own packages. `tests.yml:146` then calls `image/build.sh` with Wine already finished. No run lets `image/build.sh` build Wine itself (`image/build.sh:19`).
- **A user would notice:** somebody who builds Kusen from a fresh copy takes a path that no test covers.

### F19 (A): the report for 32-bit programs is not on the page of the run

- **Specification:** `docs:fsd/001-comparison-test.md:45` (R7): show the same report on the page of the GitHub run. `docs:fsd/005-kernel-and-wine.md:50` (C8) uses the same comparison for 32-bit programs.
- **Code:** `tests.yml:181-183` passes `--summary` and `--run` for 64-bit programs. `tests.yml:188-189` passes neither. The report is only in the download, without a link to its run. It does not say that it is about 32-bit programs.
- **A user would notice:** a difference that exists only for 32-bit programs is missing on the page.

### F20 (C): the missing library is tried in another way than C4 says

- **Specification:** `docs:fsd/005-kernel-and-wine.md:46` (C4): remove a library from the list of packages and build the image. The build stops.
- **Test:** `tests.yml:162-173` deletes files from a finished image and starts `image/check-libraries` alone. If line 38 of `image/build.sh` were removed, this test would still pass.
- **A user would notice:** nothing today.

### F21 (A): no test shows that the build stops without 32-bit support or most other parts

- **Specification:** `docs:fsd/005-kernel-and-wine.md:21` (R3): stop if Wine would come out without NTSYNC, 32-bit programs "or another part we ask for".
- **Code:** `wine/build.sh:37-41` leaves this to Wine's own `configure`.
- **Test:** `tests.yml:107-108` for NTSYNC and `116-117` for databases. None for 32-bit programs or for the 27 parts in `wine/build.sh:37-38`. A Wine without 32-bit support would be noticed later by `tests.yml:177`.
- **A user would notice:** nothing today.

### F22 (A): requests and opened files are not counted

- **Specification:** `docs:docs/06-weak-points.md:63`: "Count requests, opened files and memory on every change", from milestone 1. `docs:docs/03-roadmap.md:17` makes these checks part of the milestones.
- **Code and test:** only memory is measured (`use.txt:9`). No chapter names the other two under "Not included".
- **A user would notice:** nothing directly. A slowdown of this kind would not show.

### F23 (A): promises in the architecture without a test

- **Another base:** `docs:docs/02-architecture.md:68`: once per milestone the tests run on another base. The only result (`docs:decisions/0002-debian.md:19-28`) covers 41 cases, from before the desktop and our own Wine. No workflow or evidence shows a run for the state of milestone 1.
- **openbox starts again by itself:** `docs:docs/02-architecture.md:36`. The code is in `image/overlay/etc/systemd/system/window-manager.service:13`. The other three services are ended on purpose in `use.txt:130`, `robust.txt:109` and `robust.txt:121`. openbox never is.
- **A user would notice:** if openbox did not come back, windows would have no title bars and could not be moved.

### F24 (B): links are not in any requirement

- **Code:** `desktop/src/link.rs` (the whole file) and `desktop/src/start.rs:27-35`, `50`: links are read and started with their options and working folder. Two messages belong to them (`desktop/src/start.rs:29`, `31`). `desktop/src/main.rs:106-107` takes the picture from the target.
- **Specification:** FSD 002 mentions links only as a known gap about their pictures (`docs:fsd/002-first-desktop.md:69`).
- **Test:** `robust.txt:38-52` names R3 and R6 for it. `tests.yml:69-75` makes the links.
- **A user would notice:** a useful function that the chapter does not promise.

### F25 (B): maximising and Alt+Tab are not in any requirement, and not tested

- **Code:** `image/overlay/usr/local/share/desktop/openbox.xml:8` and `34` (button), `25` (double-click on the title bar), `16-17` (Alt+Tab and Alt+Shift+Tab).
- **Specification:** R7 (`docs:fsd/002-first-desktop.md:19`) names move, resize, minimise and close. Alt+Tab appears only as a known gap (line 69) and in milestone 2 (`docs:docs/03-roadmap.md:33`).
- **Test:** none.
- **A user would notice:** both exist, and could break without a failing test.

### F26 (D): not every item gets an icon, and names lose their ending

- **Specification:** `docs:fsd/002-first-desktop.md:15` (R3): "one icon for each item" with "its name below".
- **Code:** `desktop/src/main.rs:135-136` hides `desktop.ini`. `desktop/src/logic.rs:69-74` leaves out `.exe` and `.lnk`.
- **Test:** `desktop/src/logic.rs:172-180` expects the shorter names. None covers `desktop.ini`. The code says "as on Windows", but no recorded result shows it.
- **A user would notice:** `game.exe` and `game.lnk` in the same folder both appear as "game".

### F27 (B): hanging windows are listed at the bottom although they are not minimised

- **Code:** `desktop/src/main.rs:196-198` lists every hanging window with a title bar, with the text "Not responding: " in front.
- **Specification:** R7 speaks of minimised windows (`docs:fsd/002-first-desktop.md:19`). R13 (line 25) says only that a hanging window can still be closed. The text is in no chapter.
- **Test:** `robust.txt:66-88` minimises such a window and brings it back, but nothing checks that it is listed before that.
- **A user would notice:** a button appears at the bottom for a window that is still open.

### F28 (D): the safety check lets some passwords through that the chapter says it stops

Tried with made-up values against the patterns in `tools/guard.py`. "Limits" is `docs:fsd/003-safety-check.md:50-59`.

| Form | Specification | Code |
|---|---|---|
| XML with `value="abc1234"` (6 or 7 characters) | Only under 6 characters pass in XML (line 54) | `tools/guard.py:106` needs 8 |
| Program option with a space and quotes, `--password 'correct-horse'`, without a digit | Stopped as a program option (line 27). The limit for missing digits is only for values without quotes (line 53) | `tools/guard.py:109` needs a digit |
| Connection string with `passwd`, `secret` or `token` | All names in line 27 count | `tools/guard.py:107-108` knows only `password` and `pwd` |
| Web address with `$`, `<` or `{` in the password | Only under 4 characters pass (line 54) | `tools/guard.py:98` lets them pass |
| `Authorization: Digest` and other kinds | "`Authorization` headers" (line 26) | `tools/guard.py:97` knows `bearer`, `basic`, `token` and `apikey` |

- **Test:** `test_guard.py:35-48` has no example of these.
- Work items 10 and 16 list small gaps. I could not read them, so some of these may be known.
- **A user would notice:** such a password could be published although the chapter promises to stop it.

### F29 (D): some lines after the end of the results are accepted

- **Specification:** `docs:fsd/001-comparison-test.md:42` (R4): "lines after the end" fail.
- **Code:** `tools/compare.py:68-69` counts only lines with an answer. A line such as `# extra = 1` after `# finished` gives no problem. For Kusen, `tools/run_vm.py:88` catches it earlier. For Windows, nothing does.
- **Test:** `test_compare.py:204` covers only lines with an answer.
- **A user would notice:** nothing.

### F30 (B): two kinds of files are stopped that the chapter does not name

- **Code:** `tools/guard.py:58` and `157-158` stop files that contain "Microsoft Corporation". `tools/guard.py:46` also stops old Office files.
- **Specification:** `docs:fsd/003-safety-check.md:30` names neither. `README.md:32` says that Microsoft files are stopped and that FSD 003 lists them.
- **Test:** `test_guard.py:162` expects the first one, `57` the second.
- **A user would notice:** a harmless picture or old document can be stopped for a reason that the chapter does not mention.

### F31 (D): files of an earlier run can stay in the folder

- **Specification:** `docs:fsd/004-operating-the-machine.md:21` (R9): "Nothing from an earlier run may stay in the folder".
- **Code:** `tools/operate_vm.py:348-350` removes pictures, `steps.txt`, `console.log` and `measures.txt`. `job/` and `job.img` stay if the steps are refused (`351-355`). Any other file always stays.
- **Test:** `test_operate_vm.py:184-189` checks only the names that the code removes.
- **A user would notice:** nothing.

### F32 (B): limits and options of the machine tool that the chapter does not name

- `run` stops after 60 seconds (`tools/operate_vm.py:25`, `240`). `docs:fsd/004-operating-the-machine.md:35` only says that the command must succeed.
- The machine has 240 seconds to start (`tools/operate_vm.py:24`).
- `--files FOLDER` (`tools/operate_vm.py:341`). The chapter names only `--disk`.
- `measure` accepts only small letters, spaces and hyphens, and `picture` no underscore (`tools/operate_vm.py:31`, `33`).
- **A user would notice:** somebody who writes steps from the chapter can get a failure that it does not explain.

### F33 (A): the picture of a step that never becomes true is not checked

- **Specification:** `docs:fsd/004-operating-the-machine.md:51` (C2): both lists stop and "save a picture".
- **Test:** `tests.yml:245` checks the picture for `failing.txt`. For `never.txt` only the text is checked (`tests.yml:246-247`).
- **A user would notice:** nothing.

### F34 (A): colours are tested with one token only

- **Specification:** `docs:fsd/003-safety-check.md:41` (C4): write **every** form of the table with colours, too.
- **Test:** `test_guard.py:112-121` uses colours only with a GitHub token. UTF-16 (`327-343`) and pictures (`106-110`) do use every form.
- **A user would notice:** nothing today.

### F35 (A): the start of the safety check in the other two repositories is not tested

- **Specification:** `docs:fsd/003-safety-check.md:13` (R1) speaks of all three repositories. C9 (line 46) is an automatic test (line 34).
- **Code:** `docs:.github/workflows/guard.yml` and `kusen-skills/.github/workflows/guard.yml`. Both are correct today.
- **Test:** `test_guard.py:475-483` reads only the two files in `kusen`.
- **A user would notice:** nothing today.

### F36 (D): error messages of a successful run are not in its log

- **Specification:** `docs:fsd/001-comparison-test.md:46` (R8): "Error messages are in the log of the run".
- **Code:** `tools/run_vm.py:138-148` prints them only when the run failed. `image/overlay/usr/local/lib/test-run/run:50` keeps only the last 20 lines. After a success they are only in `console.log` in the download.
- **Test:** `test_run_vm.py:48` covers how they are read, not when they are printed.
- **A user would notice:** nothing.

### F37 (A): messages and limits without a test

- **Messages of R6** (`docs:fsd/002-first-desktop.md:18`): nothing tests the texts in `desktop/src/start.rs:36`, `38`, `41`, `43`, `48` and `52-55` (file gone, folder, other ending, unreadable, cut off, and the errors 5, 193, 740 and others). `robust.txt:26` shows the one for a cut-off file as a picture. In `desktop/src/logic.rs:101-103` three of the four codes for a failed start have no test. Only the missing library has one (line 205).
- **Limits** (`docs:fsd/001-comparison-test.md:52-57`): the numbers 120, 10, 240 and 60 agree with the code, but no test would fail if they changed. `test_run_vm.py:24` replaces them.
- **A user would notice:** nothing today.

### F38 (D): the numbers in the table of cases are out of date

- **Specification:** `docs:fsd/001-comparison-test.md:17` says 75 cases. Its table adds up to 71: "start 11" (line 30), "icon 10" (line 31), "window 6" (line 32).
- **Code and test:** `tests/conformance/cases.json` has 75: 12 for start, 11 for icon and 8 for window. The descriptions do not mention missing libraries, a program without a picture, or windows that hang.
- **A user would notice:** a reader who adds up the table gets another number.

### F39 (A): nothing checks what a patch says about itself

- **Specification:** `docs:fsd/005-kernel-and-wine.md:20` (R2): every patch is numbered and says what it changes, for which work item and which test shows it.
- **Code:** the one patch does this (`wine/patches/0001-refuse-29-february-in-other-years.patch:1-8`). `wine/build.sh:30` accepts any `*.patch`.
- **Test:** `tests.yml:112-115` checks only whether it fits.
- **A user would notice:** nothing.

### F40 (D): knowledge about Debian is also outside `image/`

- **Specification:** `docs:docs/02-architecture.md:66`: everything that knows about Debian stays in `image/`: "package names, the build script and the update sources".
- **Code:** `wine/packages.txt` has names of Debian packages. `wine/build.sh:23` and `43` tell people to install Debian packages. `tests.yml:85`, `96-97`, `109`, `130`, `140` and `152-156` use Debian directly.
- **A user would notice:** nothing. Moving to another base touches more places than the document says.

### F41 (B): the branding file has entries that nothing reads

- **Code:** `branding/branding.json:4` (`tagline`) and `6` (`logo`). `image/build.sh:45-53` reads only `name`, `id` and `website`.
- **Specification:** `docs:docs/02-architecture.md:60` and `README.md:17` say that the logo comes from this file. FSD 002 R11 (line 23) speaks only of the name.
- **A user would notice:** somebody who puts a logo there sees no change.

### F42 (B): the limit of 90 minutes for Wine is not in the table

- **Specification:** `docs:fsd/001-comparison-test.md:57`: "The whole job on GitHub": 10 minutes for Windows, 20 for Kusen.
- **Code:** `tests.yml:84` allows 90 minutes for a job that the comparison has to wait for. FSD 005 names no limit either.
- **A user would notice:** the result can come much later than the table suggests.

### F43 (B): parts of the code that no requirement asks for

- `tests/conformance/src/bin/window.rs:43-85`, `144-169`, `192`: the 3D mode `draw`. No step uses it. FSD 002 and FSD 005 do not include 3D.
- `tests/conformance/src/bin/window.rs:114` (`TEST_RECORD`) and `4`, `175` (position as an option). No step uses them.
- `robust.txt:112` lets the desktop come back within 30 seconds (plus 2) after a crash of the screen. No chapter gives a time for this. R14 of FSD 002 has 5 seconds for the desktop, and R12 of FSD 005 has 10 for Wine.
- `desktop/src/main.rs:364-368` reacts when the size of the screen changes while Kusen runs. No chapter asks for it, and nothing tests it. The strip at the bottom keeps its old place until its content changes (`218-225`).
- `image/overlay/etc/systemd/system/desktop.service:10`: a program that crashes disappears without any message. No chapter says so.
- **A user would notice:** only the last two.

### Technical differences

| Number | Kind | Specification | Code or test |
|---|---|---|---|
| F44 | E | `docs:fsd/002-first-desktop.md:37`: asks the system for the time and area of a double-click "instead of fixing them" | True for icons. For title bars, `image/overlay/usr/local/share/desktop/openbox.xml:20-21` fixes 4 pixels for dragging and 500 milliseconds |
| F45 | E | `docs:fsd/002-first-desktop.md:14` (R2): product name and version | `image/build.sh:46` and `desktop/src/main.rs:275` show "Kusen 0.1 test image" |
| F46 | E | `docs:fsd/005-kernel-and-wine.md:29` (R11): Wine is used again until something in its folder changes | `wine/build.sh:13` leaves out `*.md` everywhere in the folder, `tests.yml:92` only directly in it |
| F47 | E | `docs:fsd/001-comparison-test.md:68` (C6): a reader can tell what differed | `tools/compare.py:36-42` explains 15 error numbers, but not 6, 193 and 216. These are in 7 of the 9 known differences |
| F48 | E | `docs:fsd/003-safety-check.md:52`: values in quotes with brackets pass, and placeholders begin with `your_`. Line 20 (R8): by hand, only the staged files and the branch | `tools/guard.py:99` stops values with round and square brackets, and also lets `your-` pass. `tools/guard.py:334-337` also checks tags at the current commit |
| F49 | E | `docs:fsd/005-kernel-and-wine.md:43` (C1): the message names the file | `wine/build.sh:26` does. `tests.yml:111` looks only for "another checksum" |
| F50 | E | `docs:fsd/005-kernel-and-wine.md:65` (B1) names FSD 001 C1 as proof that every case still matches | FSD 001 C1 is about equal checksums of the program. The cases are compared in `tests.yml:179-183` |
| F51 | E | `docs:docs/06-weak-points.md:90`: the comparison "works for 41 cases" | `docs:STATUS.md:10` and `tests/conformance/cases.json` have 75 |

## 3. What agrees

These were compared word by word and match: the time limits of FSD 001, the limit of 2,097,152 bytes, the shortest explanation of 10 characters, the five seconds of watching a new program, the return after 5 and 10 seconds, 20 seconds for switching off, both screen sizes, all nine known differences for 64-bit programs and all eight for 32-bit programs against the recorded answers, and the release 11.0.

## 4. What was not checked

- Nothing was run. Whether the code does what it seems to do is QA's part. This matters most for openbox, systemd, Wine's `configure` and QEMU, whose behaviour I know only from their documentation.
- Wine's own source code, and whether the patch fits it. The effect of the seven parts in F4 is judged by their names.
- The work items on GitHub, the project board, the settings of the repositories and the logs of the runs. Some findings may already be known there.
- The Git history of the three repositories. I read only the current state.
- Links to other websites, and the numbers in `docs:docs/06-weak-points.md` that come from there.
- The text of the licences.
- Most of the published pictures. I looked at three: the empty desktop, the message about a broken file, and the desktop with many icons.
- `evidence/` was read to compare it with the chapters, not checked line by line against the original runs.
- Points of the later milestones, and the summary page and recording that `docs:docs/04-process.md:82` asks for at the end of a milestone.
- Not every possible path was followed, as agreed.
