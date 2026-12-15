---
type: Principle
title: A secret's security is its weakest live copy, not its strongest store
description: Encrypting a secret into a new store does not remove the copies that already exist elsewhere.
  Its real exposure is wherever it is currently plaintext, and only deleting those copies or rotating the
  secret changes it.
tags:
- principle
- software
- security
- secrets
status: draft
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-15T11:00:00Z'
---
**Claim.** A secret is only as protected as the weakest place it currently lives in plaintext.
Moving it into a stronger store - an encrypted file, a keyring, a credential manager - improves
where it will be used from, and does nothing for where it has already been. The exposure is the
set of live copies, and the plainer copy decides it.

**When to apply.** Any time a secret is migrated between stores: a password out of a config
file into an encrypted blob, a token out of a dotfile into a vault, a key out of an environment
variable into a secret store. Also whenever one is read from an "old" location to seed a new
one, which is the exact moment the old copy is most likely to be forgotten.

**Why.** Encrypting is a property of a copy, not of the secret. A password can be sealed in an
encrypted credential at rest and, at the same moment, sit in cleartext in a user's home
directory from years earlier. The seal is real and the other copy is real, and an attacker
reads whichever is cheaper. A migration that stops once the new store works feels finished
because it is tidy, but it has changed where the secret is used, not where it is exposed.

Two moves, and they are not the same:

- **Migration** deletes the old copies. It is necessary and it is cheap, and it should be part
  of the same change that creates the new store, not a follow-up nobody schedules.
- **Rotation** replaces the value. It is the only thing that repairs a copy which may already
  have been read, because a deleted file does not un-read it. Treat any secret that lived in
  cleartext for a while as potentially disclosed, and rotate it rather than trusting the
  deletion to have been in time.

**Snippet.** Read the old value and seal it without letting it touch argv or a temporary file,
then remove the source in the same breath:

```sh
# stdin, so the value never enters the process list or shell history
read_secret_from_old_file | tool_that_encrypts - new-encrypted-store
shred -u old_plaintext_file    # migration: the copy is gone
```

The clean pipe is the easy half. The half that gets forgotten is the `shred` line, and if the
old copy was ever readable by anyone else, the rotation you owe on top of it.

**Related.** [Do not make a tool a prerequisite for work it is not needed for](do_not_make_a_tool_a_prerequisite_for_work_it_is_not_needed_for.md)
for the same instinct applied to dependencies: what is already silently present is what costs
you.
