---
type: Guide
title: Harden SSH after the NSA post-quantum advisory
description: Moving one Linux machine's SSH keys, known hosts, client and server off 256-bit
  elliptic curves after the NSA's December 2026 advisory, in an order that never locks the machine
  out of a server, written to be followed step by step by a person or an agent.
tags:
- guide
- ssh
- openssh
- post-quantum
- security
- linux
- agents
status: stable
stale_after: '2027-03-03'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-04T00:01:42+01:00'
verified:
  by: human:felix_schindler
  at: '2026-12-03T23:20:05Z'
sources:
- id: filippo
  resource: https://words.filippo.io/nsa-advisory/
  title: What to Make of the NSA Advisory - Filippo Valsorda
  last_modified: '2026-12-02'
- id: nsa-press
  resource: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
  title: NSA advises immediate transition to post-quantum cryptography to protect nation
  last_modified: '2026-12-01'
- id: openssh-notes
  resource: https://www.openssh.com/releasenotes.html
  title: OpenSSH release notes
  last_modified: '2026-12-03'
- id: arch-ssh-keys
  resource: https://wiki.archlinux.org/title/SSH_keys
  title: SSH keys - ArchWiki
  last_modified: '2026-12-03'
- id: arch-openssh
  resource: https://wiki.archlinux.org/title/OpenSSH
  title: OpenSSH - ArchWiki
  last_modified: '2026-12-03'
- id: sshd-config
  resource: https://man.archlinux.org/man/sshd_config.5
  title: sshd_config(5)
  last_modified: '2026-12-03'
- id: ssh-config
  resource: https://man.archlinux.org/man/ssh_config.5
  title: ssh_config(5)
  last_modified: '2026-12-03'
- id: ssh-keygen-man
  resource: https://man.archlinux.org/man/ssh-keygen.1
  title: ssh-keygen(1)
  last_modified: '2026-12-03'
- id: github-keygen
  resource: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
  title: Generating a new SSH key and adding it to the ssh-agent - GitHub Docs
  last_modified: '2026-12-03'
- id: github-fingerprints
  resource: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints
  title: GitHub's SSH key fingerprints - GitHub Docs
  last_modified: '2026-12-04'
---

On 1 December 2026 the NSA advised an immediate move to post-quantum cryptography, prompted by
discoveries that AI companies had disclosed to the US government[^nsa-press]. Filippo Valsorda's
reading of the advisory is that 256-bit elliptic curves are likely broken or much weaker than
assumed: P-256, X25519 and Ed25519 included[^filippo]. RSA and P-384 are named as stopgaps, and
ML-KEM and ML-DSA as the destination.

For SSH that touches four things on one machine: the key pairs it logs in with, the keys it
accepts from others in `authorized_keys`, the server keys it remembers in `known_hosts`, and the
algorithms its client and server agree to. **The order of the steps is the point of this guide.**
Each step that removes something comes after the step that puts its replacement in place, so no
server stops accepting this machine part-way through.

Commands are as of OpenSSH 10.6p2 on Arch Linux, measured on 3 December 2026. Other distributions
differ in package names and in how host keys are generated, and the steps carry over otherwise.

## Rules for whoever carries this out

The guide is written so an agent can follow it with a person beside it. These rules hold for every
step, and the steps refer back to them.

**Rule 1: a passphrase never passes through the agent's session.** The person runs every
key generation that sets a passphrase, in their own terminal. The agent prints the exact command,
asks the person to run it, and waits for the answer. An agent's shell has no terminal, so
`ssh-keygen` would hang there waiting for input that cannot arrive, and a passphrase typed into a
chat is stored in the session transcript.

**Rule 2: every new key pair gets a passphrase, with one exception.** If the key being replaced
had no passphrase, ask the person whether the new one should have one. Only if they say no may the
agent generate it itself, non-interactively, with `-N ''`. This check needs no passphrase and
changes nothing:

```bash
ssh-keygen -y -P '' -f ~/.ssh/<key> >/dev/null 2>&1 && echo "no passphrase" || echo "passphrase set"
```

**Rule 3: a key with a passphrase cannot be tested by the agent until it is in the agent.** With
`-o BatchMode=yes`, such a key fails with `Permission denied (publickey)` even when the server
accepted it. `ssh -v` tells the two apart: `Server accepts key` followed by a denial means the key
is right and only the passphrase was missing. Ask the person to run the test once in their own
terminal. With `AddKeysToAgent yes` in `~/.ssh/config`[^ssh-config] that also loads the key into
the agent, and the agent's later tests then work.

**Rule 4: ask before anything that removes or overwrites.** Moving a key file, deleting an entry
from `authorized_keys` or `known_hosts`, removing a key from a forge account and reloading sshd
each get stated, with the exact command, and confirmed. Use `mv -n`, which refuses to overwrite.

**Rule 5: write down what was done.** Keep the working list from step 1 up to date as each item is
finished. A session that is interrupted, by a reboot for instance, resumes from that list rather
than from memory.

## Which algorithms

**Key exchange: `mlkem768x25519-sha256`.** OpenSSH 10.6 offers it first by default, and it is the
hybrid the NSA now explicitly permits[^filippo]. `sntrup761x25519-sha512` is the older post-quantum
hybrid and is acceptable as a second choice.

**Login and host keys: ML-DSA where the other side accepts it, RSA where it does not.**

1. **`mldsa44-ed25519`**, the composite post-quantum signature. OpenSSH 10.4 added it as an
   experiment and 10.6 enabled it by default[^openssh-notes]. Its name on the wire is
   `ssh-mldsa44-ed25519`. Dropbear and libssh do not support it[^arch-ssh-keys].
2. **RSA, 4096 bits.** Every server accepts it, and the advisory names RSA 3072 as the acceptable
   floor[^filippo]. `ssh-keygen` defaults to 3072[^arch-ssh-keys]; 4096 costs a slower login and
   buys margin whilst attacks improve.
3. **Not Ed25519, not ECDSA, and not their FIDO `-sk` variants.** They are what the advisory
   excludes[^filippo].

The composite key still contains Ed25519, and that is deliberate. Forging a login needs both halves
broken, so a weakened Ed25519 leaves ML-DSA-44 standing.

## 1. Back up and take stock

```bash
cp -a ~/.ssh ~/.ssh.bak-$(date +%F)
mkdir -p ~/ssh-migration
```

The backup is what undoes a rotation done in the wrong order. `~/ssh-migration` holds the working
list from Rule 5.

**Own key pairs.** The last field of each line is the type. Every `(ED25519)`, `(ECDSA)`,
`(ED25519-SK)` and `(ECDSA-SK)` is a key to replace, and so is any `(RSA)` whose first field, the
size, is below 3072.

```bash
for f in ~/.ssh/*.pub; do ssh-keygen -lf "$f"; done
for f in ~/.ssh/*.pub; do k="${f%.pub}"; printf '%s: ' "$k"; ssh-keygen -y -P '' -f "$k" >/dev/null 2>&1 && echo "no passphrase" || echo "passphrase set"; done
```

**Where each key is used.** `~/.ssh/config` says which key goes to which host:

```bash
grep -nE '^\s*(Host|HostName|User|Port|IdentityFile)\b' ~/.ssh/config
```

A key named in no `Host` block is offered to every server, and only the person knows where it is
registered. **Ask them**, and record every place: forge accounts, servers, CI deploy keys, routers.
Write the result into `~/ssh-migration/keys.md`, one line per key and place.

**Keys this machine accepts.** `ssh-keygen -lf` prints one line per `authorized_keys` entry, ending
in the type, with the comment that usually names the client:

```bash
ssh-keygen -lf ~/.ssh/authorized_keys
```

**Server keys this machine remembers.** This counts the entries by type. Lines starting with
`@cert-authority` or `@revoked` shift the fields by one, so they are listed separately:

```bash
grep -v '^@' ~/.ssh/known_hosts | awk '{print $2}' | sort | uniq -c
grep '^@' ~/.ssh/known_hosts
```

If host names show as `|1|...`, the file is hashed. `ssh-keygen -F <host>` still finds a host's
entries, and `ssh-keygen -R <host>` still removes them[^ssh-keygen-man].

## 2. Update OpenSSH and ask each server what it accepts

```bash
sudo pacman -Syu openssh
ssh -V
```

The ML-DSA steps need 10.6 or later[^openssh-notes], on this machine and on every machine whose sshd
it is about to rely on for ML-DSA.

For each server in `keys.md`, read what it accepts before generating its key. A server lists its
login key types during the handshake, before any key is sent. `-i /dev/null` offers no key, so this
logs in nowhere:

```bash
ssh -v -o BatchMode=yes -i /dev/null -o IdentitiesOnly=yes -T <user>@<host> 2>&1 |
  grep -E 'remote software version|kex: algorithm|kex: host key algorithm|server-sig-algs'
```

| Line | Read it as |
| --- | --- |
| `remote software version` | the server's SSH software and version |
| `kex: algorithm` | the key exchange used; `mlkem768x25519-sha256` or `sntrup761x25519-sha512` is post-quantum |
| `kex: host key algorithm` | the host key the server presented |
| `server-sig-algs` | the login key types it accepts. If `ssh-mldsa44-ed25519` is listed, use ML-DSA for this server; if not, RSA 4096 |

Record the decision per server in `keys.md`. A server whose key exchange is not post-quantum needs
an exception in step 10, so note that too.

On 3 December 2026 GitHub negotiated `mlkem768x25519-sha256`, presented an `ssh-ed25519` host key
and did not list `ssh-mldsa44-ed25519`. Its web form then rejects an ML-DSA public key with "Key is
invalid. You must supply a key in OpenSSH public key format", which reads like a paste error and is
not one. GitHub's own documentation names `rsa -b 4096` as its non-Ed25519 option[^github-keygen].

## 3. Generate one key pair per server, beside the old one

A separate key per server means a rotation touches one server, and lets each key be the type its
server accepts. During this migration servers diverge, so a single shared key would have to be the
weakest type any of them takes.

The new key goes beside the old one under a `.new` name. The config and the old key stay as they
are until step 6, so everything up to then can be abandoned without effect.

Apply Rule 2 for each key. With a passphrase, the person runs one of these in their own terminal:

```bash
# the server accepts ML-DSA
ssh-keygen -t mldsa44-ed25519 -f ~/.ssh/<key>.new -C "$(whoami)@$(hostname)-$(date +%F)"
# it does not
ssh-keygen -t rsa -b 4096 -f ~/.ssh/<key>.new -C "$(whoami)@$(hostname)-$(date +%F)"
```

Without a passphrase, and only after the person said so, the agent may add `-N ''` and run it
itself. Check the result; the size and type are in the output:

```bash
ssh-keygen -lf ~/.ssh/<key>.new.pub
```

Each key gets a `Host` block of its own in `~/.ssh/config`, with `IdentitiesOnly yes`. Without that
line, ssh also offers every key the agent holds[^ssh-config], and the server logs in with whichever
it recognises first, which is how a login lands on the wrong account. The pattern is ArchWiki's for
managing several identities[^arch-ssh-keys]:

```text
Host github.com
    User git
    IdentityFile ~/.ssh/github
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_work
    IdentitiesOnly yes
```

A second account on the same host gets an alias, as `github-work` above. Its repositories use
`git@github-work:org/repo.git` as their remote.

## 4. Register each new key whilst the old one still works

The old key is the only way into each server until this step is done, so it is what installs the
new one.

**On a server you log in to,** append the new public key to its `authorized_keys`, logged in with
the old key:

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/<key> -p <port> <user>@<host> \
  'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys' < ~/.ssh/<key>.new.pub
```

**On a forge,** the person adds `~/.ssh/<key>.new.pub` in the account's SSH key settings, logged in
as the right account. `wl-copy < ~/.ssh/<key>.new.pub` puts it on the clipboard under Wayland. The
old key stays registered for now.

Mark each server in `keys.md` as registered.

## 5. Test each new key on its own

`-F /dev/null` switches the config off and `-i` names only the new key, so a success can only come
from the new key:

```bash
ssh -F /dev/null -o IdentitiesOnly=yes -i ~/.ssh/<key>.new -p <port> <user>@<host> true && echo OK
ssh -F /dev/null -o IdentitiesOnly=yes -i ~/.ssh/<key>.new -T git@github.com
```

Mind Rule 3 for a key with a passphrase. GitHub greets the account by name, and **the name has to
be checked**: a key pasted into the wrong browser session belongs to the wrong account, and GitHub
refuses the same key on a second account. Every GitHub account's keys are public, so the agent can
check without the passphrase:

```bash
grep -qF "$(awk '{print $2}' ~/.ssh/<key>.new.pub)" <(curl -s https://github.com/<account>.keys) && echo listed || echo "not listed"
```

Do not continue for a server whose test fails. Fix its registration and repeat this step.

## 6. Swap the files, then remove the old keys

Swap under Rule 4. The config keeps naming `~/.ssh/<key>`, which now holds the new key:

```bash
cd ~/.ssh
mv -n <key> <key>.old && mv -n <key>.pub <key>.old.pub
mv -n <key>.new <key> && mv -n <key>.new.pub <key>.pub
ssh-add -d <key>.old.pub
ssh -T git@github.com   # or: ssh <host> true
```

Then remove the old public key from each server. On a forge, the person deletes it in the account
settings, and `https://github.com/<account>.keys` then no longer lists it. On a server, remove its
line whilst logged in with the new key:

```bash
old="$(awk '{print $2}' ~/.ssh/<key>.old.pub)"
ssh <host> "grep -vF '$old' ~/.ssh/authorized_keys > ~/.ssh/ak.tmp && chmod 600 ~/.ssh/ak.tmp && mv ~/.ssh/ak.tmp ~/.ssh/authorized_keys"
ssh <host> "grep -cF '$old' ~/.ssh/authorized_keys"
```

The last command prints `0` once the old key is gone.

When every server in `keys.md` is done, delete the `.old` files. The backup from step 1 still holds
a copy.

## 7. Clean this machine's `authorized_keys`

This step is about clients that log in *to* this machine. It records who they are and then goes
ahead without waiting for them.

sshd logs every successful login with the key type and fingerprint. This writes the last 90 days of
them, then every current `authorized_keys` entry, into one list:

```bash
sudo journalctl -u sshd --since '-90 days' --no-pager | grep 'Accepted publickey' |
  sed -E 's/.*Accepted publickey for ([^ ]+) from ([^ ]+) .*: ([A-Z0-9-]+) (SHA256:[^ ]+).*/\1 \2 \3 \4/' |
  sort | uniq -c | tee ~/ssh-migration/clients.txt
ssh-keygen -lf ~/.ssh/authorized_keys | tee -a ~/ssh-migration/clients.txt
```

`clients.txt` pairs each fingerprint with its comment and, where it logged in, the address it came
from. It is the list of who has to migrate later. Each of those clients generates a new key on its
own side, as in steps 3 to 6, and hands the public half over by a route other than this SSH server,
for instance at the console.

Then remove every entry of a rejected type, under Rule 4. This keeps ML-DSA and RSA lines and
anything that is not a key line, such as comments:

```bash
cp -a ~/.ssh/authorized_keys ~/ssh-migration/authorized_keys.before
grep -vE '(^|[ ,"])(ssh-ed25519|ecdsa-sha2-nistp[0-9]+|sk-ssh-ed25519@openssh.com|sk-ecdsa-sha2-nistp256@openssh.com) ' \
  ~/ssh-migration/authorized_keys.before > ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys
```

The pattern also catches a key that follows options such as `restrict,command="..."`. RSA entries
below 3072 bits are refused by step 8 anyway, and can be removed now by hand; the first field of
`ssh-keygen -lf` is the size.

A client whose key was removed is locked out from here on, by design. If `authorized_keys` is now
empty, nobody can log in over SSH with a key until a client's new key is added.

## 8. Harden this machine's sshd

### Read the current settings

```bash
sudo sshd -T | grep -iE '^(port|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|hostkey|requiredrsasize|passwordauthentication|warnweakcrypto) '
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
```

The defaults accept every key type, including `ssh-ed25519` and `ecdsa-sha2-nistp256`, and RSA keys
down to 1024 bits[^sshd-config]. Arch generates four host key pairs: Ed25519, ML-DSA-44/Ed25519,
ECDSA and RSA[^arch-openssh].

### Write the drop-in

```text
# /etc/ssh/sshd_config.d/50-post-quantum.conf
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
HostKey /etc/ssh/ssh_host_rsa_key
HostKeyAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
PasswordAuthentication no
AuthenticationMethods publickey
WarnWeakCrypto yes
```

- **`KexAlgorithms`** keeps only the two post-quantum hybrids. A client without them can no longer
  connect, which is the intent. The server's list sets what is allowed; the client picks the
  order[^sshd-config].
- **`HostKey`** loads only the two host keys worth presenting, and **`HostKeyAlgorithms`** offers
  only their signatures.
- **`PubkeyAcceptedAlgorithms`** refuses Ed25519 and ECDSA logins. OpenSSH checks this list before
  it parses the key a client sends, so a refused type never reaches the parser[^openssh-notes].
- **`RequiredRSASize 3072`** refuses RSA keys below the advisory's floor. The option can only be
  raised from its default of 1024[^sshd-config].
- **`PasswordAuthentication no`** and **`AuthenticationMethods publickey`** are ArchWiki's lines for
  forcing key authentication[^arch-openssh]. The advisory does not cover passwords; they are here
  because a refused key should not fall back to one.
- **`WarnWeakCrypto yes`** logs connections whose key exchange is not post-quantum. OpenSSH 10.6
  added it to sshd; before that it was a client option only[^openssh-notes].

**Keep the RSA lines only if the RSA host key has at least 3072 bits.** The size is the first field
of the `ssh-keygen -lf` output above. If it is smaller, drop both `rsa-sha2-*` entries and the RSA
`HostKey` line rather than present a key below the floor.

**The filename number matters.** sshd keeps the first value it reads for each
keyword[^sshd-config], and drop-ins are read in lexical order, so `50-` comes before Arch's
`99-archlinux.conf`.

### Apply it with a way back in

Ask the person to keep one SSH session to this machine open, or to be at its console, until the
end of this step. A mistake in the drop-in then costs a revert rather than a trip to the machine.

```bash
sudo sshd -t && sudo systemctl reload sshd
```

`sshd -t` prints nothing for a valid configuration[^arch-openssh]. If a client with a new key
exists, open a new connection from it:

```bash
ssh -v -p <port> <user>@<host> true 2>&1 | grep -E 'kex: algorithm|kex: host key algorithm|Authenticated'
```

Expect `kex: algorithm: mlkem768x25519-sha256` and `kex: host key algorithm: ssh-mldsa44-ed25519`.
Without such a client, check from this machine instead, which proves what the server offers:

```bash
ssh -v -o BatchMode=yes -i /dev/null -o IdentitiesOnly=yes -p <port> localhost 2>&1 |
  grep -E 'kex: algorithm|kex: host key algorithm|server-sig-algs'
```

A client that knew this machine by its Ed25519 key warns that the host key changed. On that client,
remove the old entry, then compare the new fingerprint with the one this machine prints, and accept
only if they match:

```bash
ssh-keygen -R '[<host>]:<port>'                              # on the client; plain <host> for port 22
ssh-keygen -lf /etc/ssh/ssh_host_mldsa44_ed25519_key.pub     # on this machine
```

Leave the unused host key files where they are. On Arch, `sshdgenkeys.service` regenerates any
missing host key at the next boot, whatever `HostKeyAlgorithms` allows[^arch-openssh], so deleting
one achieves nothing for long. The drop-in's `HostKey` lines are what stop sshd presenting it.

## 9. Clean this machine's `known_hosts`

Step 10 makes this machine refuse Ed25519 and ECDSA host keys. A server known only by such a key
would then present a host key type ssh has never seen, and ssh would ask to trust it or refuse,
depending on `StrictHostKeyChecking`. So for each server the replacement entry is checked first,
and the old one comes out second.

For each host in `known_hosts`, written as `<host>` or `[<host>]:<port>`:

1. Fetch the host keys it offers that step 10 accepts, and print their fingerprints without
   writing to `known_hosts`:

   ```bash
   ssh-keyscan -p <port> -t ssh-mldsa44-ed25519,rsa <host> 2>/dev/null | tee ~/ssh-migration/hostkeys | ssh-keygen -lf -
   ```

2. **Verify each fingerprint by a second route.** For your own machines, run
   `ssh-keygen -lf /etc/ssh/ssh_host_*_key.pub` on the server. For GitHub, compare with its
   published fingerprints[^github-fingerprints]. An RSA key below 3072 bits does not count.
   `ssh-keyscan` alone proves nothing, because it asks the very server whose identity is in
   question.
3. Only after a match, replace the entries, under Rule 4:

   ```bash
   ssh-keygen -R <host>            # or '[<host>]:<port>'
   cat ~/ssh-migration/hostkeys >> ~/.ssh/known_hosts
   ```

On 4 December 2026 GitHub published Ed25519, ECDSA and RSA host keys and no ML-DSA one, so its entry
becomes the RSA key alone. A host with neither an ML-DSA host key nor an RSA one of at least 3072
bits gets an exception in step 10.

Check that no rejected type is left:

```bash
grep -v '^@' ~/.ssh/known_hosts | awk '{print $2}' | sort | uniq -c
```

## 10. Restrict this machine's ssh client

This step comes last because it refuses everything not yet migrated. Add the block below **at the
end** of `~/.ssh/config`. ssh uses the first value it finds for each option, so specific `Host`
blocks have to come before `Host *`[^ssh-config]. Placed at the top, `Host *` would override every
exception.

```text
# Exceptions go above this line, each recorded in ~/ssh-migration/keys.md with its reason:
# Host legacy-box
#     KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256

Host *
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
    HostKeyAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
    PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
    RequiredRSASize 3072
    WarnWeakCrypto yes
```

- **`KexAlgorithms`** refuses servers without a post-quantum key exchange. This protects recorded
  traffic, the advisory's most urgent concern.
- **`HostKeyAlgorithms`** accepts ML-DSA and RSA host keys, in that order of preference. RSA stays
  until every server you use presents ML-DSA.
- **`PubkeyAcceptedAlgorithms`** limits which of this machine's own keys ssh offers.
- **`RequiredRSASize`** refuses RSA keys below 3072 bits[^ssh-config].
- **`WarnWeakCrypto yes`** prints a warning when a connection's cryptography is weak[^ssh-config].

An exception weakens exactly the options its block names, for that host only. It is a recorded
risk rather than a fix, and comes out when the server is upgraded.

Check every host in `keys.md` once more, with the config in force:

```bash
ssh -v <host> true 2>&1 | grep -E 'kex: algorithm|kex: host key algorithm|Authenticated'
ssh -v -T git@github.com 2>&1 | grep -E 'kex: algorithm|kex: host key algorithm|Hi '
```

Mind Rule 3 again: a failure here with `BatchMode` may be a missing passphrase, not a refusal.

## What this does not cover

TLS, VPNs and GnuPG keys are subject to the same advisory and are not SSH. For TLS, the check is
whether a connection negotiates `X25519MLKEM768`; `openssl s_client -connect <host>:443 -brief`
prints the negotiated group. A VPN's key exchange is set by its server, so a client can only ask.

SSH certificates signed by a CA need the CA key rotated as well. OpenSSH accepts
`ssh-mldsa44-ed25519` as a CA signature from 10.6p2[^openssh-notes].

`ssh-audit`, packaged in Arch, analyses a server's or a client's configuration
automatically[^arch-openssh], and is worth running after step 10.

The one thing this guide cannot settle is when each server adds ML-DSA. Re-running the
`server-sig-algs` check from step 2 shows when it has, and steps 3 to 6 then replace that server's
RSA key.
