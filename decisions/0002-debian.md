# 2. Use Debian 13 as the base

**Status:** decided 25 December 2026, confirmed by the owner 26 December 2026

**Context.** The owner wants anyone to be able to change, rename and sell Kusen. Some anti-cheat systems on Linux only accept a kernel signed by a distribution they know, and Debian, Ubuntu and Fedora all qualify for that.

| | Debian 13 | Ubuntu |
|---|---|---|
| Renamed versions | No extra conditions found | [Its policy](https://ubuntu.com/legal/intellectual-property-policy) asks you to remove its trademarks and rebuild the packages from source |
| Newer kernel | 7.3 in backports, signed by Debian | 7.0 in version 26.04 |
| NVIDIA driver with Secure Boot | [Signed with a key made on the user's PC](https://wiki.debian.org/SecureBoot) | Not checked in detail |

**Decision.** Debian 13, with its kernel unchanged.

**Consequences.** Forks stay simple. On PCs with NVIDIA graphics, a game whose anti-cheat rejects locally made keys will not run with this setup.

The [chosen games](../docs/01-vision.md#version-1) do not change this. We know of none that checks how drivers are signed.

**Can it be replaced later?** Yes. On 26 December 2026 we built the test image on Ubuntu 26.04 as a [trial](https://github.com/muhammadnizami/kusen/actions/runs/51851372515):

| | Debian 13 | Ubuntu 26.04 |
|---|---|---|
| Lines to change | | 6 lines in 3 files |
| Same answer as Windows | 40 of 41 cases | The same 40 |
| Size of the test image | 1.3 GB | 2.5 GB |
| From power-on to switched off, with the test in between | 8.6 s | 9.0 s |

On 27 December 2026 we [repeated it](https://github.com/muhammadnizami/kusen/actions/runs/52109936054) with the finished milestone 1. All tests passed on Ubuntu 26.04 with its Linux 7.0, except one that we left out because it checks the signature of Debian's kernel. 66 of 75 cases behave like Windows, the same as on Debian. Only three files needed changes: the list of packages, the build script and the test workflow.

These are single runs, so the small difference in time means nothing. Fedora and Arch use other package tools and would need a new build script. The [architecture](../docs/02-architecture.md#replacing-the-base) says how we keep the base replaceable.

**Look at this again** at the start of milestone 4. Once there are an installer and updates, a switch costs much more.
