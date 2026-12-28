# Status

*Updated 28 December 2026.*

**Now:** milestone 1, it boots. Milestone 0 is finished.

| Work | State |
|---|---|
| Safety check on every push ([FSD 003](fsd/003-safety-check.md)) | Working in all three repositories, with [small gaps](https://github.com/muhammadnizami/kusen/issues/10) |
| Comparison test ([FSD 001](fsd/001-comparison-test.md)) | Working, passed by QA. [Kusen matches Windows in 66 of 75 cases](evidence/2026-12-28-small-gaps-and-demo/), and with 32-bit programs in 67. The others are [listed](https://github.com/muhammadnizami/kusen/blob/main/tests/conformance/known-differences.json) |
| Base system | Debian 13. A [trial with Ubuntu](decisions/0002-debian.md) gave the same results, so it can be replaced |
| First [skills](https://github.com/muhammadnizami/kusen-skills) | Published |
| Planning documents | Approved by the owner on 26 December 2026 |
| Research on [similar systems](docs/06-weak-points.md) | Published. A separate session checked the sources |
| First audit | [Settled and passed by QA](evidence/2026-12-26-first-audit/). Rare cases are [still open](https://github.com/muhammadnizami/kusen/issues/16) |
| Project board | [Shows every work item](https://github.com/users/muhammadnizami/projects/2/views/2) |
| [First desktop](fsd/002-first-desktop.md) | [Works in a virtual machine, passed by QA after fixes](evidence/2026-12-26-first-desktop/). Waiting for the owner to try it |
| [Operating the test machine](fsd/004-operating-the-machine.md) | [Working, passed by QA](evidence/2026-12-26-operating-the-machine/) |
| How windows reach the screen | X11 with openbox, after a [trial](evidence/2026-12-26-showing-windows/). Waiting for the owner to confirm |
| [Newer kernel and our own Wine](fsd/005-kernel-and-wine.md) | [Working, passed by QA after fixes](evidence/2026-12-27-kernel-and-wine/). Waiting for the owner to confirm |
| Audit of milestone 1 | [51 findings, all settled, passed by QA](evidence/2026-12-27-milestone-1-audit/). Small gaps are in [one work item](https://github.com/muhammadnizami/kusen/issues/33) |
| [Demo](docs/07-try-the-demo.md) for the owner's PC ([FSD 006](fsd/006-demo.md)) | [Ready, passed by QA after fixes](evidence/2026-12-28-small-gaps-and-demo/). Waiting for the owner to try it |
| Run on Windows 11 | Waiting for the [owner](https://github.com/muhammadnizami/kusen/issues/5) |

**Next:** the owner tries the demo of milestone 1.
