# Status

*Updated 26 December 2026.*

**Now:** milestone 1, it boots. Milestone 0 is finished.

| Work | State |
|---|---|
| Safety check on every push ([FSD 003](fsd/003-safety-check.md)) | Working in all three repositories, with [small gaps](https://github.com/muhammadnizami/kusen/issues/10) |
| Comparison test ([FSD 001](fsd/001-comparison-test.md)) | Working, passed by QA. [Kusen matches Windows in 40 of 41 cases](evidence/2026-12-25-comparison-test/) |
| Base system | Debian 13. A [trial with Ubuntu](decisions/0002-debian.md) gave the same results, so it can be replaced |
| First [skills](https://github.com/muhammadnizami/kusen-skills) | Published |
| Planning documents | Approved by the owner on 26 December 2026 |
| Research on [similar systems](docs/06-weak-points.md) | Published. A separate session checked the sources |
| First audit | [Settled and passed by QA](evidence/2026-12-26-first-audit/). Rare cases are [still open](https://github.com/muhammadnizami/kusen/issues/16) |
| Project board | [Shows every work item](https://github.com/users/muhammadnizami/projects/2/views/2) |
| [First desktop](fsd/002-first-desktop.md) | Approved by the owner on 26 December 2026, being built |
| Run on Windows 11 | Waiting for the [owner](https://github.com/muhammadnizami/kusen/issues/5) |

**Next:** record how Windows behaves, then [try both ways of showing windows](https://github.com/muhammadnizami/kusen/issues/6) and build the first desktop.
