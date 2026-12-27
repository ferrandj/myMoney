# AGENTS.md

Rules for every coding agent (and human) working on this repository.

## Before every commit: no personal data, no secrets

Mandatory for every commit, in every branch, without being asked. Check **everything** the commit publishes: the staged
diff, new files (images and their metadata, fixtures, screenshots, logs), the commit message, the branch name.

1. Read the whole staged diff (`git diff --cached`), then scan it: `gitleaks git --staged --redact` if available,
   otherwise search for the patterns below.
2. Nothing of this may be committed: API keys, tokens, passwords, private keys, cookies, manifest or webhook URLs that
   embed a token; `.env` files, databases, key files, real user data; real names, e-mail addresses, phone numbers,
   postal addresses; private IP addresses, internal host names, paths that contain a user name.
3. Use fictional values in tests and docs (`example.com`, `user@example.com`, `192.0.2.1`).
4. Something found, or a doubt: do not commit. Remove it, or ask the owner. Report the file and line, never the value.
5. A secret that was already pushed is compromised: tell the owner to revoke it. Deleting it in a new commit is not enough.
