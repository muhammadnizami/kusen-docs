# Ground rules

*Status: approved by the owner on 26 December 2026. This is a working rule set, not legal advice.*

## Where knowledge about Windows may come from

| Allowed | Not allowed |
|---|---|
| Microsoft's public documentation | Leaked Windows source code |
| Our own test programs, run on a licensed copy of Windows | Disassembled or decompiled Microsoft code |
| Published standards | Copying from Wine or ReactOS into MIT-licensed code |
| Microsoft projects released under an open licence, within that licence | Asking an AI to recall Microsoft's source code |

Anyone who has read leaked Windows source code cannot contribute code.

Specifications live in this repository and code in another one. Windows is studied here, and the code is written from the specification.

## What never goes into a repository

- Microsoft files: DLLs, programs, fonts, icons, sounds, wallpapers
- Program binaries of any kind
- Passwords, keys, personal email addresses and other personal details

A [safety check](https://github.com/muhammadnizami/kusen/blob/main/tools/guard.py) blocks most of these on every push.

## Names

- The product name must not contain or resemble "Windows". We say that Kusen "runs Windows programs", which describes what it does.
- Forks may use any name. Changing `branding/branding.json` is enough.

## Licences

| Part | Licence | What a fork must do |
|---|---|---|
| Kusen's own code and documents | MIT | Keep the copyright notice |
| Changes to Wine | LGPL 2.1 or later | Offer the source code of Wine with the changes |
| Linux, Debian packages and other bundled software | Their own, often GPL | Follow each licence, usually by offering the source code |

A fork may be sold, under any name.

## AI-written code

Most of Kusen is written by an AI, Claude, directed by a person. Two things follow from that:

- Wine does not accept AI-written code. Do not send code from Kusen to Wine. Reporting a bug in your own words is fine.
- The legal status of AI-written code is still unsettled. A permissive licence depends on that question less than a strict one.
