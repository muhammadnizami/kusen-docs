# 2. Use Debian 13 as the base

**Status:** owner to confirm, 25 December 2026

**Context.** The owner wants anyone to be able to change, rename and sell Kusen. Some anti-cheat systems on Linux only accept a kernel signed by a distribution they know, and Debian, Ubuntu and Fedora all qualify for that.

| | Debian 13 | Ubuntu |
|---|---|---|
| Renamed versions | No extra conditions found | [Its policy](https://ubuntu.com/legal/intellectual-property-policy) asks you to remove its trademarks and rebuild the packages from source |
| Newer kernel | 7.3 in backports | Not checked |
| NVIDIA driver with Secure Boot | [Signed with a key made on the user's PC](https://wiki.debian.org/SecureBoot) | Not checked in detail |

**Decision.** Debian 13, with its kernel unchanged.

**Consequences.** Forks stay simple. On PCs with NVIDIA graphics, a game whose anti-cheat rejects locally made keys will not run with this setup.

**Look at this again** at the start of milestone 5, when the games are known.
