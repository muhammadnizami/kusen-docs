# Architecture

*Status: approved by the owner on 26 December 2026.*

## Layers

```
  Windows programs            7-Zip, Notepad++, LibreOffice, games
  Kusen desktop               taskbar, Start menu, files, settings     we write this
  ---------------------------------------------------------------------------------
  Wine                        the Windows API, plus our changes        mostly reused
  Graphics, sound, input      Mesa, PipeWire, X.Org, openbox           reused
  Debian 13                   drivers, networking, updates             reused
  Linux kernel                signed by Debian, never modified         reused
  ---------------------------------------------------------------------------------
  A PC or a virtual machine
```

| Part | Who makes it | Language | Licence |
|---|---|---|---|
| Desktop, settings, installer | Kusen | Rust | MIT |
| Build and test tools | Kusen | Python, shell | MIT |
| Missing Windows functions | Kusen, as changes to Wine | C | LGPL 2.1 or later |
| Wine | Wine project | C | LGPL 2.1 or later |
| Kernel and base system | Linux and Debian | Various | GPL and others |

The desktop programs are ordinary Windows programs. They can be developed and tested on real Windows, and would mostly carry over if Kusen ever moved to another base.

## From power-on to desktop

1. The PC starts Debian's signed boot loader, which starts Debian's signed kernel. Secure Boot can stay on.
2. Debian starts networking, sound and the Kusen session.
3. The session starts the display and Wine.
4. Wine starts the Kusen desktop, the way Windows starts Explorer.

Each Windows window is a window of its own. The X.Org server shows it, and openbox moves it and draws its title bar, so a program that hangs can still be moved and closed. The screen, openbox, the shared part of Wine and the desktop are four services. If one of them stops, it starts again by itself. A trial of three ways led to [decision 7](../decisions/0007-windows-on-x11.md).

## Filling gaps in Wine

- We pin one Wine release and keep our changes as a numbered series of patches. Each patch names its FSD section and its test.
- When a missing function can live in a DLL of its own, it goes there instead of into a patch, so Wine updates do not disturb it.
- We build Wine 11.0 for 64-bit and 32-bit programs. 32-bit programs need no 32-bit Linux libraries. [FSD 005](../fsd/005-kernel-and-wine.md) describes the build.

## Speed

Wine does not imitate a processor. Programs run on it directly, so their speed mostly depends on Wine's own functions, the graphics driver and what else is running.

- Kusen starts nothing that the desktop does not need.
- Wine 11 and later can use NTSYNC, a part of the Linux kernel that speeds up programs with many threads. It needs Linux 6.14 or later, so Kusen uses the newer kernel from Debian's backports and its own build of Wine. Threads now [wait 3 to 17 times shorter](../evidence/2026-12-27-kernel-and-wine/).
- Start-up time and memory use are in every report from milestone 1, so a slowdown shows at once.

## Testing

The same `.exe` runs on real Windows and on Kusen in a virtual machine, and a script compares what it reports. [FSD 001](../fsd/001-comparison-test.md) describes this.

The desktop is tested by operating it. From milestone 1, QA sends key presses and clicks to the virtual machine by command, saves pictures of its screen and looks at them. On GitHub the steps are prepared in advance. On a PC, QA can react to what it sees.

## Renaming

The name and web address come from `branding/branding.json` in the code repository. Programs never contain the name directly, so a fork changes one file. The file also has places for a logo and a short description. Nothing shows them yet.

## Replacing the base

Debian should stay replaceable:

- What knows about Debian stays in few places of the code repository: `image/` (package names, the build script and the update sources), `wine/packages.txt` with two hints in `wine/build.sh`, and the test workflow, which installs its tools.
- Our own programs need only Linux and Wine, which every distribution has.
- Once per milestone the tests run on another base. [Decision 2](../decisions/0002-debian.md) has the first result.

## Known risks

| Risk | What we do about it |
|---|---|
| Each Wine update can break our patches | Keep patches few and small, and test each one |
| Wine does not accept AI-written code | Carry our changes ourselves |
| With Secure Boot on, NVIDIA's driver on Debian needs a key made on the user's PC, which some anti-cheat systems reject | Look at this again in milestone 5, see [decision 2](../decisions/0002-debian.md) |
| Windows viruses are Windows programs, so some may run | Write an FSD chapter on limiting programs before the first public image |
