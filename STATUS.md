# Status

*Updated 26 December 2026.*

**Now:** milestone 1, it boots. Milestone 0 is finished.

| Work | State |
|---|---|
| Safety check on every push ([FSD 003](fsd/003-safety-check.md)) | Working in all three repositories, with [small gaps](https://github.com/muhammadnizami/kusen/issues/10) |
| Comparison test ([FSD 001](fsd/001-comparison-test.md)) | Working, passed by QA. [Kusen matches Windows in 61 of 71 cases](evidence/2026-12-26-windows-behaviour/). The other 10 are [listed](https://github.com/muhammadnizami/kusen/blob/main/tests/conformance/known-differences.json) |
| Base system | Debian 13. A [trial with Ubuntu](decisions/0002-debian.md) gave the same results, so it can be replaced |
| First [skills](https://github.com/muhammadnizami/kusen-skills) | Published |
| Planning documents | Approved by the owner on 26 December 2026 |
| Research on [similar systems](docs/06-weak-points.md) | Published. A separate session checked the sources |
| First audit | [Settled and passed by QA](evidence/2026-12-26-first-audit/). Rare cases are [still open](https://github.com/muhammadnizami/kusen/issues/16) |
| Project board | [Shows every work item](https://github.com/users/muhammadnizami/projects/2/views/2) |
| [First desktop](fsd/002-first-desktop.md) | Approved by the owner on 26 December 2026, being built |
| [Operating the test machine](fsd/004-operating-the-machine.md) | [Working, passed by QA](evidence/2026-12-26-operating-the-machine/) |
| How windows reach the screen | X11 with openbox, after a [trial](evidence/2026-12-26-showing-windows/). Waiting for the owner to confirm |
| Run on Windows 11 | Waiting for the [owner](https://github.com/muhammadnizami/kusen/issues/5) |

**Next:** build the [session](https://github.com/muhammadnizami/kusen/issues/19) and the [desktop program](https://github.com/muhammadnizami/kusen/issues/20).
