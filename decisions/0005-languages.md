# 5. Rust for our programs, C inside Wine

**Status:** accepted, 25 December 2026

**Context.** Most code is written by an AI and reviewed through tests. A language that catches memory errors before the program runs removes a whole class of bugs that tests can miss.

**Decision.** Rust for the desktop, settings, installer and test programs. C for changes to Wine, because Wine is written in C. Python and shell for build and test scripts.

**Consequences.** Contributors need Rust for most of the work. Code that calls the Windows API directly still needs careful review, because Rust cannot check those calls.
