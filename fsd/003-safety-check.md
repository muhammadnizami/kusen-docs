# FSD 003: safety check

*Status: done except for small gaps, owner to confirm. Milestone: 0. Work item: [10](https://github.com/muhammadnizami/kusen/issues/10).*

## Purpose

The repositories are public, and what is pushed once stays public. This check stops secrets, personal details and forbidden files before they leave the computer. The [ground rules](../docs/05-ground-rules.md) say what is forbidden.

## Behaviour

| Number | It must |
|---|---|
| R1 | Run before every push, and again on GitHub, in all three repositories |
| R2 | Check everything a push publishes: every version of every file in the history, file names, commit messages, the names and addresses in commits, tags and branch names |
| R3 | Stop the usual forms of passwords, keys and tokens, email addresses other than no-reply ones, and paths that contain the name of someone's user folder |
| R4 | Stop Windows and Linux programs, Microsoft binaries, fonts, archives, disk images and files over 2 MB, also under another name |
| R5 | Read text the way Windows tools write it (UTF-16), and terminal logs with colours |
| R6 | Say where a finding is, but never show it. The log is public too |
| R7 | Let a person accept a harmless finding, with a reason that everyone can read. Without a reason it still stops |
| R8 | Ignore work that is not being pushed |

## Checks

Each one is an automatic test that uses real commits in a throwaway repository.

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1 | Push a made-up token with the hook switched on | The push is refused and the remote is unchanged |
| C2 | R2 | Commit a token and remove it in the next commit. Do the same in the first commit and in a merge | All are found |
| C3 | R2 | Put an address in a commit message, an author name, a tag and a branch name | All are found |
| C4 | R3, R5 | Write passwords and tokens in many forms, also as UTF-16 | All are found |
| C5 | R4 | Give a program, an archive and a font harmless names | All are found |
| C6 | R6 | Read the output of C4 | It contains none of the secrets |
| C7 | R7 | Accept a finding without a reason, then with one | It stops, then passes, also after the line moved |
| C8 | R8 | Keep a token on a branch that is not pushed | The push of another branch passes |

## Limits

- No tool recognises every secret. GitHub's own secret scanning is switched on as a second net, and people still look at what they push.
- A finding that was already pushed is public. Replace the password or key at once. Removing it from the history is not enough.
