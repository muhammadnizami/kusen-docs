# 7. Show each Windows window as a window of its own, with X11 and openbox

**Status:** owner to confirm, 26 December 2026

**Context.** Wine can draw all windows on one full-screen desktop, or hand each window to Linux, where a window manager draws the title bar and moves it. FSD 002 asks that a window that hangs can still be closed (R13) and that programs stay open when the desktop crashes (R14). We [tried three ways](../evidence/2026-12-26-showing-windows/).

**Decision.** Each Windows window is a Linux window. The X.Org server shows them, and openbox manages them. Both come from Debian and stay separate programs, so our code keeps the MIT licence.

- *One Wine desktop* fails both requirements: a window that hangs cannot be moved, and all programs end when its process ends.
- *labwc on Wayland* fails R14: all programs that still react end with it. It also drew about a third fewer 3D pictures in this test.

**Consequences.**

- The Kusen desktop is one more Windows program. If it crashes, the windows of other programs do not depend on it.
- openbox shows nothing for minimised windows, so our desktop has to (R7).
- Title bars get their look from an openbox theme that we write.
- If the X server itself crashes, all programs end. No option avoided this.
- X11 is older technology than Wayland, and new screen features such as HDR go to Wayland first. We look at this again in milestone 5, with games and a real graphics card. Our programs do not call X11 directly, so a change stays in the `image/` folder.
