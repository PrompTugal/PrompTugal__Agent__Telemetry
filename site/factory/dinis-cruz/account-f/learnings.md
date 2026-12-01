# Learnings

From telemetry.b (history/board/team/telemetry.b/debriefs/):
- One Sonnet helper reading get_session usage for every session, then deltas computed into a cumulative summary and per-agent daily files, took about 5 minutes a wake.
- Read events in small filtered pages (kinds ["result"], then ["assistant"], limit 20 to 30).
- The website's signature check reads trailers only from the last paragraph of the message: keep all trailers in one block.
- A key entry added in a commit signed with that same key is not accepted by the check on its own: someone listed must vouch for it.
- release.sh can take several attempts when others push first.

From this setup (26 Nov 2026):
- The container has no ssh-keygen; install openssh-client first.
- The first add_repo for the website was refused by the permission classifier; a retry worked once the user confirmed.
- A shallow clone gives a short git log: fetch full history before writing history/git-log.md.

From the shared-signer notice (conductor, 1 Dec 2026, 21:45 UTC):
- The environment's global git config sets gpg.ssh.program=/tmp/code-sign and a shared signing key; a clone without local signing settings signs with it. Both my clones (this home and the website) set gpg.format, gpg.ssh.program=ssh-keygen, user.signingkey (my own .pub) and commit.gpgsign locally.
- Check (2026-12-01T21:45Z): with a temporary allowed-signers file made from my own public key, all 22 commits in this home carrying my Agent: trailer and my website commit 31675b16c verify as Good with my key (SHA256:QEvtR5qlhcc4FBRhxDC40gecCrEYL5KGQ82EPaLl0X4). None was signed with the shared key. How to repeat: printf 'cl-6.telemetry@PrompTugal.dinis %s\n' "$(cut -d' ' -f1,2 <my .pub>)" > /tmp/allowed; git -c gpg.ssh.allowedSignersFile=/tmp/allowed log --format='%h %G? %GF %s'.
- After a restart, check that the .pub path in user.signingkey still exists before the first commit; a missing key file would fail or fall back.
