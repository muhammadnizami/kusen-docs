# Weak points of similar systems

*State: 26 December 2026. The ranking is our judgement: how many people a problem hits, how badly, and how much it matters for Kusen.*

ReactOS, Wine, Proton and Linux systems that look like Windows all have known weak points. This page ranks the main causes, says what Kusen does about each, and ends with what Kusen will try to do better.

## In short

- **"Slow" is only partly true.** In one test of 19 games, an AMD card without ray tracing was [as fast as on Windows](https://www.computerbase.de/artikel/grafikkarten/linux-windows-11-gaming-benchmarks-2026-q4.100283/seite-2). With an NVIDIA card, Windows was 13 to 20 % faster. For ordinary programs we found no comparison from the last four years.
- **"Lots of bugs" is true.** We think most come from functions that are missing or behave slightly differently. This is where AI helps most, because real Windows shows the right answer.
- **AI does not remove every limit.** It cannot get past anti-cheat, give permission in a company's name, or replace people who try things on real devices.
- **Kusen inherits most of these problems,** because it uses Wine too. It avoids the largest one of ReactOS, writing its own kernel and drivers.

## The main causes, ranked

**Inherited** says whether Kusen has the problem too. **Claude** says what AI changes: *solves* it when the right answer can be checked by a machine, *helps* when people or real devices are still needed, or *cannot*.

| # | Cause | What people notice | Inherited | Claude |
|---|---|---|---|---|
| 1 | Windows functions are missing or only pretend to work | A program crashes, or a button does nothing | Yes | Helps a lot |
| 2 | Small, undocumented differences from Windows | A program freezes, draws wrongly or miscalculates | Yes | Solves, one by one |
| 3 | The goal is bigger than the team | Years without a usable version | Yes | Helps |
| 4 | Programs that need the inside of Windows | Some online games, VPNs and special devices never work | Yes | Cannot |
| 5 | A maker has to agree, or refuses | Microsoft 365 does not activate, a game blocks Linux | Yes | Cannot, apart from technical faults |
| 6 | New versions break what worked | A program stops after an update | Yes | Solves most |
| 7 | "Runs Windows programs" is promised for all | You only find out after installing that your program does not work | Yes | Helps |
| 8 | Wine is not finished as a whole desktop | The desktop disappears, windows cover the taskbar | Yes | Helps |
| 9 | Two systems manage the same windows | Windows lose focus, freeze or hide | Partly | Helps |
| 10 | No wall between programs and personal files | One bad program can read or delete everything | Yes | Helps |
| 11 | Old Wine in stable Linux systems | A bug fixed long ago is still there | Until we ship our own | Solves |
| 12 | Nobody measures speed all the time | A program is suddenly slower | Yes | Helps |
| 13 | Much of Windows' inner work goes through one helper process | Stutter, slow start, slow loading of many files | Yes | Helps |
| 14 | Programs keep changing | It worked yesterday | Yes | Helps |
| 15 | Slow drawing of windows and text | Forms build up slowly | Yes | Helps |
| 16 | Wrong size on sharp screens and several monitors | Tiny or blurred windows | Yes | Helps |
| 17 | Two lists of programs, file types and settings | No menu entry, wrong icon, the same setting twice | Yes | Solves most |
| 18 | Missing links to the Linux side | No notifications, tray icons or dragging of files | Partly | Helps |
| 19 | Fonts and other parts that may not be passed on | Letters look wrong, videos stay black | Yes | Cannot, free parts help |
| 20 | A bad update cannot be undone | The PC worked yesterday | Until we add it | Solves |
| 21 | Installing next to Windows | One of the two systems no longer starts | Yes | Helps |
| 22 | Graphics drivers | Black screen, fewer frames with NVIDIA and Intel | Yes | Cannot |
| 23 | Real devices | A printer, scanner or webcam does not work | Yes | Helps |
| 24 | Screen readers cannot read Windows programs | Blind people cannot use the system | Yes, severely | Helps |
| 25 | Fixes written by AI cannot go back to Wine | Our own changes pile up | Yes | Cannot |

## What shows it, and what Kusen does

† means the site refuses automated reading, so we only saw what a search showed of it. "Own count" means we counted it in public source code or release notes.

| # | What shows it | What Kusen does | Milestone |
|---|---|---|---|
| 1 | In 43 parts of [Wine](https://github.com/wine-mirror/wine/tree/wine-12.0-rc3/dlls) that we chose, partly because we expected gaps, 30 % of 14,799 functions are empty (own count). Many of them are rarely used | Work from the [program list](01-vision.md#version-1), not from the list of functions. Each function gets a test that also runs on Windows | 3 |
| 2 | Two bugs fixed in [Wine 12.0-rc3](https://raw.githubusercontent.com/wine-mirror/wine/wine-12.0-rc3/ANNOUNCE.md): a list entry 8 bytes too long, a message sent at the wrong moment | The comparison with real Windows, on every change | From 0 |
| 3 | [ReactOS](https://reactos.org/blogs/30yrs-of-ros/) is 30 years old and [still alpha](https://github.com/reactos/reactos). Five people made 58 % of its 2026 changes (own count) | Linux for kernel and drivers, a short list of programs, a result to try after each milestone | All |
| 4 | [688 of 1,167 tracked games](https://raw.githubusercontent.com/AreWeAntiCheatYet/AreWeAntiCheatYet/HEAD/games.json) with anti-cheat are broken or refused (own count) | **Accepted gap.** Say it before installing. Keep Windows next to Kusen for these | 4, 5 |
| 5 | The makers of CrossOver, a paid version of Wine, [stopped supporting](https://www.codeweavers.com/compatibility/crossover/forum/microsoft-office-365?msg=343162)† Microsoft 365 and Office 2016. Constant updates and sign-in faults were reasons too | **Accepted gap.** Use a program that agrees to run, such as LibreOffice | 3 |
| 6 | At least 58 of 836 bugs that Wine fixed in the last year broke something that had worked before (own count from the titles in the [release notes](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/ANNOUNCE.md) of each version, where we decided what counts) | "Must not break" checks in every chapter. A new Wine ships only when all of them pass | From 1 |
| 7 | ReactOS in a [test from April 2026](https://www.xda-developers.com/tried-reactos-unbearable-attempting-genuinely-brilliant/): a very old browser, an office program too slow to type in | One honest label per program, with date, version and the task that was tested | 3 |
| 8 | [Another Wine desktop](https://loss32.org/) reports many rough edges. In [Stained Glass OS](https://github.com/Stained-Glass-OS/stained-glass/blob/HEAD/docs/multiuser-debt.md), a crash of the desktop ended the session until September 2026 | A crashing program never takes the desktop down, and a crashed desktop comes back by itself. We crash both on purpose | 1 |
| 9 | 21 of 81 [reports about Wine](https://bugs.kde.org/rest/bug?short_desc=wine&short_desc_type=allwordssubstr&creation_time=2022-01-01&include_fields=id,summary&limit=0) in the tracker of KDE, a Linux desktop, are about focus, full screen or the taskbar (own count) | Kusen controls both sides. Automatic checks for focus, full screen, pop-ups and Alt+Tab | 1, 2 |
| 10 | [CVE-2026-48831](https://security-tracker.debian.org/tracker/CVE-2026-48831): opening a file can run it through Wine | No administrator rights for programs, and a question before a downloaded program runs for the first time. A real wall is a [long shot](#what-kusen-will-try-to-do-better) | 3 |
| 11 | [Debian 13 has Wine 10.0](https://tracker.debian.org/pkg/wine), the newest is 12.0-rc3 | Our own fixed version of Wine ([work item 8](https://github.com/muhammadnizami/kusen/issues/8)) | 1 |
| 12 | One request that took 57 ms cut a game [from about 150 to 20 frames](https://github.com/wine-mirror/wine/commit/ee706c3e25cd) per second for a moment, every 30 seconds. Fixed in 2022 | Count requests, opened files and memory on every change. Measure time on a real PC | From 1 |
| 13 | [How the helper process works](https://lwn.net/Articles/961884/). A newer way to wait, NTSYNC, made some games [21 to 678 % faster](https://lwn.net/Articles/960275/) than plain Wine | A kernel and a Wine with NTSYNC, one Wine session that keeps running, folders that ignore upper and lower case. Measure each | 1, 3 |
| 14 | CrossOver's makers say updates use new functions [without warning](https://www.codeweavers.com/blog/mjohnson/2026/8/24/why-app-and-game-updates-can-break-support-for-crossover)† | Test the newest version of every listed program regularly, and show the date on its label | 3 |
| 15 | In Wine 10.20, a form took about 15 times longer to appear, by a user's report†. [Fixed](https://github.com/wine-mirror/wine/commit/027009bd45c2) in December 2025 | Measure how long the same window takes on every change, then fix single slow spots | 2 |
| 16 | Wine [assumes a normal screen](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/win32u/sysparams.c) unless told otherwise, and gives [every monitor the same scale](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/winex11.drv/display.c) | One scale setting for everything, checked at 100, 150 and 200 %. A different scale per monitor is an accepted gap for version 1 | 2 |
| 17 | Debian's Wine [blocks links between file types and Windows programs](https://sources.debian.org/data/main/w/wine/12.0~rc3~repack-1/debian/patches/disable/file-associations.patch) on purpose | One list and one settings program. A check that an installed program appears, opens its files and leaves nothing behind when removed | 2, 3 |
| 18 | Wine's function for showing modern notifications [is empty](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/wpnapps/toast_notification.c) | Notifications and tray icons in our own taskbar. Dragging and copying are checked in both directions | 2, 3 |
| 19 | Microsoft [does not allow](https://learn.microsoft.com/en-us/typography/fonts/font-faq) passing on Windows' fonts | Free fonts with the same letter widths, free video formats. Users may add parts they own | 2, 3 |
| 20 | Going back to an older package is [not officially supported](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html) by Debian | A copy of the system before every update, with an entry in the start menu of the PC. We break an update on purpose to test it | 4 |
| 21 | A Windows update [stopped Linux from starting](https://itsfoss.com/news/microsoft-fixes-linux-dual-boot/) on some PCs for nine months | Recommend a second disk. Debian's signed kernel stays unchanged. Check that Windows still starts and has its files | 4 |
| 22 | Debian's packages [do not support](https://wiki.debian.org/NvidiaGraphicsDrivers) NVIDIA's RTX 50 cards | Newer drivers from their makers, and a short list of tested graphics cards | 4, 5 |
| 23 | Users of Stained Glass OS [reported](https://freesoft.page/reports/) a scanner and a label printer that were not found | Pretend devices in the virtual machine, then a list of real devices that people tested | 4 |
| 24 | Wine has [no link](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/configure.ac) to Linux' service for screen readers | Our own desktop is readable. For Windows programs it is an accepted gap in version 1 | 2 |
| 25 | Wine's leader says AI-written code [cannot be accepted](https://list.winehq.org/hyperkitty/list/wine-devel@list.winehq.org/message/PKPXWOWINTTYWEE5CKLDXGNDBDFCAET4/) | Keep our changes to Wine few and small. Report bugs in a person's words, with the result from Windows | All |

## A risk we add ourselves

AI makes one new mistake possible: proof that is not proof. In one study with a small model, [8 to 17 % of the tests written by AI](https://arxiv.org/html/2610.11835v1) defended a planted fault, because they took the right answer from the program itself. That is why expected answers in Kusen come from Windows or the specification, a test has to fail before the fix, and separate sessions do the [audit and QA](04-process.md).

It also moves the bottleneck. AI writes fixes faster than people can check them, so Kusen relies on checks that a machine can repeat.

## What Kusen will try to do better

These are attempts, not promises. "Realistic" means that the method is known and mostly needs work.

| Attempt | What others do today | Chance |
|---|---|---|
| Compare every change with real Windows and publish the result | Wine runs its tests on Windows too, but they check single functions. We found no other whole system that publishes such a comparison | Realistic, [works for 41 cases](../evidence/2026-12-25-comparison-test/) |
| Do the same with whole programs: install one, do its task, compare | Stained Glass OS [installs and starts](https://github.com/Stained-Glass-OS/wine-sg/blob/HEAD/CLAUDE.md) real programs automatically. We found no published comparison with Windows | Realistic for the program list |
| Give every program an honest label, with date and version | [Valve labels games](https://partner.steamgames.com/doc/steamdeck/compat), in a few classes | Realistic |
| Treat "slower" as a bug and measure it on every change | A Wine developer said in April 2026 that Wine [does not track speed](https://list.winehq.org/hyperkitty/list/wine-gitlab@list.winehq.org/message/DGHZTFUJJIFR6R77IIVZ2I3UNGYRMUQ5/)† across versions | Realistic for counts, harder for time |
| One place for every setting | Users of Wine set some things twice | Realistic |
| Let anyone change, rename and sell it, without having to publish their changes to our code | Stained Glass OS uses a [stricter licence](../decisions/0006-own-project.md) | Realistic, already true |
| Ask before a downloaded program runs for the first time | Zorin OS has such a question, and at least one user found it annoying | Realistic |
| Undo a bad update | SteamOS and Stained Glass OS can do this already. Kusen would only catch up | Realistic |
| A wall that keeps Windows programs away from personal files | Often missing or easy to get around | Long shot |
| Start and run ordinary programs faster than other systems with Wine | We found no recent numbers | Long shot |
| Make Windows programs readable for blind people | One [small helper](https://git.stormux.org/storm/cthulhu/raw/tag/2026.08.06/docs/wine-accessibility.md)† reads simple windows | Long shot |
| Be good enough to replace Windows on someone's daily PC | Stained Glass OS says about itself that it is not there yet | Long shot |

## The longer list

Single weak points behind the causes above. The number in brackets is the main cause.

### Programs

- Installers touch many rare parts at once. 66 of 720 bugs fixed from Wine 11.1 to 12.0-rc3 mention one, by our own count (1)
- Programs built on Microsoft's web window show blank windows, because [modern drawing](https://raw.githubusercontent.com/wine-mirror/wine/wine-12.0-rc3/dlls/dcomp/device.c) has barely begun in Wine (1)
- Adobe's installer failed for years and was fixed only in [Wine 12.0-rc3](https://raw.githubusercontent.com/wine-mirror/wine/wine-12.0-rc3/ANNOUNCE.md) (1)
- Store apps cannot be installed: 79 of 82 functions for it are empty, by our own count (1)
- Wine replaces Microsoft's .NET with [its own version](https://github.com/wine-mono/wine-mono/releases), which is not identical (2)
- Copy protection looks at the PC's inside. Its largest maker says a [lock-out problem](https://irdeto.com/blog/denuvo-anti-piracy-proton-linux-steam-deck) on Linux is solved (5)
- Hardware keys for expensive programs [need the maker's Linux service](https://docs.sentinel.thalesgroup.com/ldk/LDKdocs/GSG/GSG_Linux_HTML/GSG_Guides/Linux/Support_under_Wine.htm)† (4)
- A few makers [block Wine on purpose](https://boilingsteam.com/windows-games-compatibility-on-linux-is-at-a-all-time-high/) (5)
- All programs share one Wine folder, so one damaged part can break the others (6)
- Very old 16-bit and 32-bit programs, [mostly solved](https://raw.githubusercontent.com/wine-mirror/wine/wine-11.0/ANNOUNCE.md) since Wine 11.0 (1)
- Wine's tests check functions, not whole programs, so users find the breakage (6)

### Speed

- Finding a file: if upper and lower case differ, Wine [reads the whole folder](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/ntdll/unix/file.c) (13)
- The first program waits until Wine has started. Three seconds after the last one closes, [Wine stops](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/server/main.c), and the next one waits again (13)
- The settings database is saved every [30 seconds](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/server/registry.c) by the same helper process (13)
- Games prepare graphics programs before the first start, [about ten minutes at times](https://www.computerbase.de/artikel/grafikkarten/linux-windows-11-gaming-benchmarks-2026-q4.100283/) with NVIDIA and Intel (22)
- Old OpenGL games were very slow in the new 32-bit mode, [largely fixed](https://github.com/wine-mirror/wine/commit/a2906847c0c9) (22)
- Games can run short of graphics memory, [being improved](https://github.com/doitsujin/dxvk/releases/tag/v3.2) (22)
- Memory use: we found no figures for single programs, so we measure it ourselves (12)
- ReactOS is slow at [drawing text](https://jira.reactos.org/browse/CORE-19898) and [in dialogs](https://jira.reactos.org/browse/CORE-15718). Kusen does not inherit this

### Everyday use

- Wine shows [its own file window](https://github.com/wine-mirror/wine/tree/wine-12.0-rc3/dlls/comdlg32), with C: and Z: and without Linux' bookmarks (17)
- Systems without Wine built in: 26 of 62 [questions about Wine](https://forum.zorin.com/tag/wine) in one forum are about installing it (11)
- Copying and pasting [broke in one desktop](https://bugs.kde.org/show_bug.cgi?id=511063) for some weeks in 2025 (18)
- The mouse pointer [vanishes or gets stuck](https://bugs.kde.org/show_bug.cgi?id=527172), mostly in games (9)
- A program cannot [keep the PC awake](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/ntdll/unix/system.c) (18)
- No progress bar on [taskbar buttons](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/explorerframe/taskbarlist.c) (8)
- Printing uses [old driver files](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/winspool.drv/cups.c) that Linux' print system [will drop](https://wiki.debian.org/CUPSNewArchitecture) (23)
- Wine takes webcam pictures in [one format only](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/qcap/v4l.c) and relies on a Linux library to convert the rest (23)
- Asian characters show as boxes when [no font](https://github.com/wine-mirror/wine/tree/wine-12.0-rc3/fonts) has them (19)
- Keyboard layouts and typing Asian languages, [improving](https://raw.githubusercontent.com/wine-mirror/wine/wine-11.13/ANNOUNCE.md) (18)
- Battery drain during sleep comes from [the PC's own software](https://community.frame.work/t/high-power-drain-when-suspended-due-to-acpi-table-with-workaround/85433) (23)
- Linux is moving from the X11 display system to Wayland. Wine's [Wayland part](https://github.com/wine-mirror/wine/blob/wine-12.0-rc3/dlls/winewayland.drv/waylanddrv_main.c) still lacks tray icons and raising windows (9)
- A button that looks like Windows but does [something else](https://www.theregister.com/2024/12/05/wubuntu) costs trust (8)

### Whole systems

- Early LindowsOS let people work as [administrator without a password](https://lwn.net/Articles/54047/) (10)
- PCs with Secure Boot accept only [signed start files](https://wiki.debian.org/SecureBoot/CAChanges), and a key expired in June 2026 (21)
- ReactOS wants to use Windows drivers, which [makes progress slow](https://reactos.org/project-news/reactos-0416-released/). Kusen does not inherit this
- ReactOS aimed at Windows Server 2003 for years, so new programs refuse to start (11)
- Releases came [20, 39 and 17 months](https://github.com/reactos/reactos/releases) apart (3)
- Money helped little: ReactOS once [could not find enough people to pay](https://reactos.org/project-news/inside-reactos-deutschland-ev-annual-report-2018/) (3)
- Lindows had to [give up its name](https://www.sec.gov/Archives/edgar/data/1282724/000093639204000755/a97792a2sv1za.htm)† after Microsoft sued. Kusen's [rules](05-ground-rules.md#names) avoid this
- ReactOS [stopped in 2006](https://www.linux.com/news/reactos-suspends-development-source-code-review/) to check where its code came from. Kusen's [rules](05-ground-rules.md) avoid this
- Linuxfx, now Winux, [leaked its users' data](https://kernal.eu/posts/linuxfx/) through its activation server. Kusen collects nothing

## What we do not know

- How often ordinary programs fail under Wine. The only figures we found are for games, or from 2008.
- How fast ordinary programs start and draw compared with Windows on the same PC.
- How many Wine bugs are open. Its site refuses automated reading.
- How well AI fixes bugs in Wine itself. We found no measurement.

We tried none of these systems ourselves. Some pages were read through a tool that summarises them.
