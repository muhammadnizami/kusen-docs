# Try Kusen on your own PC

*For milestone 1. What the demo must do is in [FSD 006](../fsd/006-demo.md).*

The demo runs in a window on Windows. Nothing is installed: no driver, no Windows feature, no restart, no administrator rights. Everything is in one folder, and deleting the folder removes it.

**You need** a 64-bit Windows 10 or 11, 4 GB of free memory, about 5 GB of free disk space and [7-Zip](https://www.7-zip.org/).

## Set it up once

1. **Make a folder**, for example `D:\kusen-demo`. Use plain letters in its name.
2. **Download the demo.** Open the newest successful run of [Demo](https://github.com/muhammadnizami/kusen/actions/workflows/demo.yml?query=branch%3Amain+is%3Asuccess), sign in to GitHub and choose `demo` at the bottom. It is about 800 MB. Unpack it into the folder. GitHub keeps it for 14 days after each change.
3. **Download QEMU**, the program that provides the virtual machine: [qemu-w64-setup-20261218.exe](https://qemu.weilnetz.de/w64/2026/qemu-w64-setup-20261218.exe), about 200 MB. [QEMU's own site](https://www.qemu.org/download/#windows) leads there.
4. **Check the download.** In PowerShell, `Get-FileHash` with the file has to show `43314F79211C787B33CBEE2647FD7DADEB95D805643C34613279663177A1E64A`.
5. **Unpack QEMU, do not run it.** Right-click the file, choose 7-Zip, then "Extract files", and type the folder `qemu` inside your demo folder, for example `D:\kusen-demo\qemu`. The tick for one more folder may stay.

## Try it

Double-click `start.cmd`. The desktop appears after about a minute. Windows may ask whether you trust the file, because it was downloaded.

| Try this | What should happen |
|---|---|
| Double-click `Editor` and write something | A window opens and takes your text |
| Play `Minesweeper` | It works like the old game |
| Move, resize, minimise and maximise the windows. A minimised one is at the bottom | It works like on Windows. Alt+Tab usually goes to your own Windows, not to Kusen |
| Double-click `crash` | Its window opens and disappears. Everything else goes on |
| Double-click `hang`, click in its window and wait 5 seconds | It is listed at the bottom as not responding. You can still close it |
| Double-click `broken` | A message says why it cannot start |
| Close the demo, put a small `.exe` of your own into `programs`, start again | It is on the desktop. Many programs will not work yet, and that is useful to know. Use names with plain letters, at most 100 files (fewer with very long names) and 500 MB |

Close the window to end it. Kusen then forgets everything.

**Is the bottom cut off?** The demo needs a screen higher than about 900 points. On a smaller one, choose "Zoom To Fit" in the menu "View" of its window. We have not tried that entry yet.

## Is it safe?

- Kusen has no network and sees only the folder `programs`, which it can read but not change.
- **Games with anti-cheat, such as Valorant:** the demo installs no driver and turns on no Windows feature. QEMU is an ordinary program, but anti-cheat programs do not like virtual machines, and we have not tested the two together. Close the demo before you start such a game.

## It is slow

The demo calculates a whole PC in software, so it is much slower than Kusen itself. A faster way exists, but it needs the Windows feature "Windows Hypervisor Platform" and a restart, and some players report trouble between such features and anti-cheat programs. For a first look it is not worth it.

## Remove it

Delete the folder.
