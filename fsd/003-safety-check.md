# FSD 003: safety check

*Status: done, owner to confirm. Milestone: 0. Work items: [10](https://github.com/muhammadnizami/kusen/issues/10), [14](https://github.com/muhammadnizami/kusen/issues/14).*

## Purpose

The repositories are public, and what is pushed once stays public. This check stops secrets, personal details and forbidden files before they leave the computer. The [ground rules](../docs/05-ground-rules.md) say what is forbidden.

## Behaviour

| Number | It must |
|---|---|
| R1 | Run before every push, once the hook is switched on in the clone, and again on GitHub, in all three repositories. On GitHub it runs even if other tests fail |
| R2 | Check everything a push publishes: every version of every file in the history to its end, file names, commit messages, the names and addresses in commits, tags, and the names of branches and tags |
| R3 | Stop the forms of passwords, keys, tokens, email addresses and user folders listed below, also inside pictures and other files that are not text |
| R4 | Stop the file types listed below, also under another name, and files over 2 MB (2,097,152 bytes) |
| R5 | Read text the way Windows tools write it (UTF-16, and UTF-8 with a mark at its start), and terminal logs with colours, also when a colour changes inside a secret |
| R6 | Say where a finding is: the commit, the file and the line, or the name of the tag or branch. Never show what was found. If the name itself is the finding, say how to find it instead |
| R7 | Let a person accept a harmless finding, with a reason that everyone can read. Without a reason it still stops. The reason counts once it is part of what is pushed, or staged when a person starts the check by hand. An acceptance stays valid when lines move or commits are added. A finding about a whole file, such as its size, comes back when the file changes |
| R8 | Ignore work that is not being pushed. When a person starts the check by hand, it looks at the staged files, the current branch and the tags on its last commit instead |

### What it stops

| Kind | Forms |
|---|---|
| Keys and tokens | Private keys, also PuTTY's. Keys and tokens of GitHub, GitLab, npm, Anthropic, OpenAI, AWS, Slack, Google and Stripe in their usual forms, session tokens, and `Authorization` headers of the kinds Bearer, Basic, Token, ApiKey, Digest, Negotiate, NTLM, Hawk and AWS |
| Passwords | A name such as `password`, `passwd`, `pwd`, `passphrase`, `secret`, `secret_key`, `token`, `api_key` or `access_key` with a value: in quotes, also with a type as in Rust or TypeScript, in front of a command, in bold, in backticks or in a table in Markdown, alone on a line, in a comment, in XML (between tags or as `value`), in a connection string or as a program option. Also passwords in web addresses |
| Email addresses | All except those that begin with `noreply`, `no-reply` or `donotreply`, those at GitHub's no-reply domain and at example.com, .org and .net, and `git@github.com` and `git@gitlab.com`. Names of systemd units and pictures that look like addresses are ignored |
| User folders | `C:\Users\name` in every usual spelling, `/Users/name`, `/home/name` and `C:\Documents and Settings\name`. General names such as `user`, `public` and `runner` are ignored |
| Files | Windows and Linux programs, installers, old Office files, debug files, fonts, cursors, archives, packages and disk images. Also every file that is not text and contains the words "Microsoft Corporation" |

## Checks

Each one is an automatic test. All except C9 use real commits in a throwaway repository.

| Number | Covers | Steps | Expected result |
|---|---|---|---|
| C1 | R1 | Push a made-up token with the hook switched on | The push is refused and the remote is unchanged |
| C2 | R2 | Commit a token and remove it in the next commit. Do the same in the first commit and in a merge. Put one behind the first 2 MB of a file | All are found |
| C3 | R2 | Put an address in a commit message, an author name, an author address, a tag, a tag name and a branch name | All are found, also the way GitHub starts the check |
| C4 | R3, R5 | Write every form in the table above, also as UTF-16, with colours and inside a picture | All are found |
| C5 | R4 | Give each kind of file in the table a harmless name, `.ani` and `.cur` included | All are found |
| C6 | R6 | Read the output of C3 and C4, also with a token as a file name | It contains none of the secrets, and says which commit, file, tag or branch it is |
| C7 | R7 | Accept a finding without a reason, then with one that is not committed, then commit it | It stops twice, then passes, also after the line moved. The same works for a branch name |
| C8 | R8 | Keep a token on a branch that is not pushed | The push of another branch passes |
| C9 | R1 | Read the workflow files of all three repositories | The check depends on no other test and is told the branch name |

## Limits

- No tool recognises every secret. GitHub's own secret scanning is switched on as a second net, and people still look at what they push.
- These pass on purpose, because stopping them would also stop much harmless text:
  - passwords in quotes that contain spaces, `<`, `>`, `{` or `}`, are shorter than 8 characters, or begin with `$`, `%`, `your_` or `your-`, as placeholders do
  - passwords without quotes that contain no digit, are shorter than 8 characters, begin with `0x`, or contain quotes, brackets or one of `$ % # , ;`
  - very short passwords in the other forms: under 6 characters in XML and program options, under 4 in connection strings and web addresses
  - passwords in web addresses that begin with `$`, `<`, `{` or `%`, as placeholders do
  - `/home/name` and `/Users/name` in the middle of a longer path with `/`
- Some harmless text looks like a password, for example `token = list_v2.first`. It has to be accepted or written differently.
- Archives and disk images are stopped, but not opened.
- GitHub runs nothing for a push whose commit message contains `[skip ci]`. The hook still does.
- The code of a finding is calculated from its line. Someone could use it to test a guess at a short password.
- A finding that was already pushed is public. Replace the password or key at once. Removing it from the history is not enough.
