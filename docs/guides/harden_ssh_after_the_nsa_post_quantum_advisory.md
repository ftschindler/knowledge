---
type: Guide
title: Harden SSH after the NSA post-quantum advisory
description: Moving SSH logins and an SSH server off 256-bit elliptic curves after the NSA's December
  2026 advisory, with ML-DSA keys where the server accepts them, RSA where it does not, one key pair
  per service, an sshd drop-in that refuses the rest, and client-side enforcement of post-quantum
  key exchange.
tags:
- guide
- ssh
- openssh
- post-quantum
- security
- linux
status: stable
stale_after: '2027-03-03'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-03T23:30:00+01:00'
  note: Updated with client-side enforcement guidance and implementation notes from live hardening session.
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
- id: github-keygen
  resource: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
  title: Generating a new SSH key and adding it to the ssh-agent - GitHub Docs
  last_modified: '2026-12-03'
---

On 1 December 2026 the NSA advised an immediate move to post-quantum cryptography, prompted by
discoveries that AI companies had disclosed to the US government[^nsa-press]. Filippo Valsorda's
reading of the advisory is that 256-bit elliptic curves are likely broken or much weaker than
assumed: P-256, X25519 and Ed25519 included[^filippo]. RSA and P-384 are named as stopgaps, and
ML-KEM and ML-DSA as the destination.

For SSH that splits into two problems of different urgency. Key exchange decides whether recorded
traffic can be decrypted later. Signatures decide whether somebody can log in as you, or pose as
your server. This guide covers both, on the client and on the server.

Commands are as of OpenSSH 10.6p2 on Arch Linux, measured on 3 December 2026. Other distributions
differ in package names and in where host keys are generated, and the steps carry over otherwise.

## 1. Pick the algorithms

**Key exchange: `mlkem768x25519-sha256`.** OpenSSH 10.6 offers it first by default, and it is the
hybrid the NSA now explicitly permits[^filippo]. Nothing needs choosing here beyond running a
current OpenSSH on both ends.

**Login and host keys: ML-DSA where the other side accepts it, RSA where it does not.** The order
of preference:

1. **`mldsa44-ed25519`**, the composite post-quantum signature. OpenSSH 10.4 added it as an
   experiment and 10.6 enabled it by default[^openssh-notes]. Dropbear and libssh do not support
   it[^arch-ssh-keys].
2. **RSA, 4096 bits.** It works against every server, and the advisory names RSA 3072 as the
   acceptable floor[^filippo]. `ssh-keygen` defaults to 3072[^arch-ssh-keys]; 4096 costs a slower
   login and buys margin whilst attacks improve.
3. **Not Ed25519, ECDSA P-256 or any FIDO `-sk` key on those curves.** They are what the advisory
   excludes[^filippo].

The composite key still contains Ed25519, and that is the point of it. Breaking the login needs
both halves broken, so a weakened Ed25519 leaves ML-DSA-44 standing.

## 2. Take stock

```bash
ssh -V
for f in ~/.ssh/*.pub; do ssh-keygen -lf "$f"; done
awk '{print $1, $3}' ~/.ssh/authorized_keys 2>/dev/null
ssh-add -l
```

`ssh -V` has to report 10.6 or later for any of the ML-DSA steps. The `ssh-keygen -lf` lines end
in the key type, so every `(ED25519)` and `(ECDSA)` is a key to replace. `authorized_keys` is the
other direction: keys this machine accepts from elsewhere.

Back up `~/.ssh` before changing anything. A rotation done in the wrong order can leave no key
that any server accepts, and the backup is what undoes that:

```bash
cp -a ~/.ssh ~/.ssh.bak-$(date +%F)
```

## 3. One key pair per service

A separate key per service means a rotation touches one service. It also means a key can be the
type that service accepts, when a single shared key would have to be the type the weakest of
them accepts. That second reason is new: during this migration, services diverge.

Each service gets a `Host` block naming its key, with `IdentitiesOnly yes`:

```text
Host github.com
    User git
    IdentityFile ~/.ssh/github
    IdentitiesOnly yes

Host build-box
    HostName build-box.example.org
    IdentityFile ~/.ssh/build_box
    IdentitiesOnly yes
```

**`IdentitiesOnly yes` is what makes the block mean anything.** Without it, ssh also offers every
key the agent holds[^ssh-config], and the server logs you in with whichever it recognises first.
That is how a login silently lands on the wrong account. The pattern is ArchWiki's for managing
several identities[^arch-ssh-keys].

A second account on the same host, such as a work account on GitHub, gets its own alias:

```text
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_work
    IdentitiesOnly yes
```

Repositories for that account then use `git@github-work:org/repo.git` as their remote.

### Ask each server what it accepts

A server lists the login key types it accepts during the handshake, before any key is sent. It
costs nothing to read:

```bash
ssh -v -o BatchMode=yes -i /dev/null -o IdentitiesOnly=yes -T git@github.com 2>&1 |
  grep -E 'kex: algorithm|server-sig-algs'
```

The `kex:` line names the key exchange the connection used. `server-sig-algs` lists the login
key types. If `ssh-mldsa44-ed25519` is in it, use ML-DSA for that service; if not, RSA.

On 3 December 2026 GitHub negotiated `mlkem768x25519-sha256` but did not list
`ssh-mldsa44-ed25519`. Its web form then rejects an ML-DSA public key with "Key is invalid. You
must supply a key in OpenSSH public key format", which reads like a paste error and is not one.
GitHub's own documentation names `rsa -b 4096` as its non-Ed25519 option[^github-keygen].

## 4. Rotate one key

Generate the new key beside the old one, prove it works on its own, then swap the filenames. The
config never changes, and every step can be undone until the old key is removed from the server.

```bash
# ML-DSA, where the server accepts it
ssh-keygen -t mldsa44-ed25519 -f ~/.ssh/github.new -C "$(whoami)@$(hostname)-$(date +%F)"
# or RSA, where it does not
ssh-keygen -t rsa -b 4096 -f ~/.ssh/github.new -C "$(whoami)@$(hostname)-$(date +%F)"
```

Give it a passphrase. Then install the public half at the service, keeping the old key there for
now. For a GitHub account that is the SSH keys page in its settings; for a server, `ssh-copy-id`.

**Test the new key with the config switched off.** `-F /dev/null` stops the `Host` block adding
the old key, so a success can only come from the new one:

```bash
ssh -F /dev/null -i ~/.ssh/github.new -o IdentitiesOnly=yes -T git@github.com
```

GitHub greets the account by name. **Check that it is the right account**, which matters when
there are two: a key pasted into the wrong browser session belongs to the wrong account, and
GitHub refuses the same key on a second account. Every account's public keys are listed at
`https://github.com/<user>.keys`, so this needs no passphrase:

```bash
grep -qF "$(awk '{print $2}' ~/.ssh/github.new.pub)" <(curl -s https://github.com/<user>.keys) && echo listed
```

Then swap the files and drop the old key from the agent:

```bash
cd ~/.ssh
mv -n github github.old && mv -n github.pub github.old.pub
mv -n github.new github && mv -n github.new.pub github.pub
ssh-add -d github.old.pub
ssh -T git@github.com
```

Last, remove the old key at the service, check it is gone from `<user>.keys`, and delete
`github.old*`. The backup from step 2 still holds a copy.

> A test from a script or an agent, run with `-o BatchMode=yes`, reports `Permission denied` for a
> key with a passphrase even when the server accepted it. `ssh -v` tells the two apart: "Server
> accepts key" followed by a denial means the key is right and only the passphrase was missing.

## 5. Harden the machine's own sshd

This part refuses Ed25519 and ECDSA logins, so it comes after every client that logs in here has
a new key in `authorized_keys`. Done the other way round, it locks those clients out.

### Read the current settings

```bash
sudo sshd -T | grep -iE '^(kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|hostkey|requiredrsasize|passwordauthentication|port) '
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
awk '{print $1, $3}' ~/.ssh/authorized_keys
```

The defaults accept every key type, including `ssh-ed25519` and `ecdsa-sha2-nistp256`, and an RSA
key as small as 1024 bits[^sshd-config]. Arch generates four host key pairs: Ed25519,
ML-DSA-44/Ed25519, ECDSA and RSA[^arch-openssh].

### Write a drop-in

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
```

What each line does:

- **`KexAlgorithms`** keeps only the two post-quantum hybrids. A client without them can no longer
  connect, which is the intent. The server's list sets what is allowed; the client picks the
  order[^sshd-config].
- **`HostKey`** loads only the two host keys worth presenting, and **`HostKeyAlgorithms`** offers
  only their signatures.
- **`PubkeyAcceptedAlgorithms`** refuses Ed25519 and ECDSA logins. OpenSSH checks this list
  before it parses the key a client sends, so a refused type never reaches the parser[^openssh-notes].
- **`RequiredRSASize 3072`** refuses RSA keys below the advisory's floor. The option can only be
  raised from its default of 1024[^sshd-config].
- **`PasswordAuthentication no`** and **`AuthenticationMethods publickey`** are ArchWiki's lines for
  forcing key authentication[^arch-openssh]. The advisory does not cover passwords; they are here
  because a refused key should not fall back to one.

**The filename number matters.** sshd keeps the first value it reads for each keyword[^sshd-config],
and drop-ins are read in lexical order. `50-` comes before Arch's `99-archlinux.conf`.

**Keep the RSA lines only if the RSA host key has at least 3072 bits.** The `ssh-keygen -lf`
loop above prints its size first. If it is smaller, drop both `rsa-sha2-*` entries and its
`HostKey` line rather than presenting a key below the floor.

### Apply it with a way back in

Keep one SSH session to the machine open until the end of this section, or work at its console.
A mistake in this file then costs a revert rather than a trip to the machine.

```bash
sudo sshd -t && sudo systemctl reload sshd
```

`sshd -t` prints nothing for a valid configuration[^arch-openssh]. Then, from a client, open a
new connection with verbose output:

```bash
ssh -v -p <port> <user>@<host> true 2>&1 | grep -E 'kex: algorithm|host key algorithm|Authenticated'
```

The two lines to see are `kex: algorithm: mlkem768x25519-sha256` and `kex: host key algorithm:
ssh-mldsa44-ed25519`. A client that knew the old Ed25519 host key now warns that the host key
changed. That is expected here: remove the old entry with `ssh-keygen -R '[<host>]:<port>'`,
compare the new fingerprint with `ssh-keygen -lf /etc/ssh/ssh_host_mldsa44_ed25519_key.pub` run on
the server, and accept it only if they match.

Last, confirm the refusals. An old Ed25519 key from the backup and a password login should both
fail:

```bash
ssh -F /dev/null -o IdentitiesOnly=yes -i ~/.ssh.bak-<date>/id_ed25519 -p <port> <user>@<host> true
ssh -F /dev/null -o PubkeyAuthentication=no -p <port> <user>@<host> true
```

### Leave the unused host key files where they are

On Arch, `sshdgenkeys.service` regenerates any missing host key at the next boot, whatever
`HostKeyAlgorithms` allows[^arch-openssh]. Deleting `ssh_host_ed25519_key` therefore achieves
nothing for long. The drop-in's `HostKey` lines are what stop sshd presenting it.

`ssh-audit`, packaged in Arch, analyses a server's or a client's configuration
automatically[^arch-openssh], and is worth running once the drop-in is in place.

## What this does not cover

TLS, VPNs and GnuPG keys are subject to the same advisory and are not SSH. For TLS, the check is
whether a connection negotiates `X25519MLKEM768`; `openssl s_client -connect <host>:443 -brief`
prints the negotiated group. A VPN's key exchange is set by its server, so a client can only ask.

SSH certificates signed by a CA need the CA key rotated as well. OpenSSH accepts
`ssh-mldsa44-ed25519` as a CA signature from 10.6p2[^openssh-notes].

The one thing this guide cannot settle is when each service adds ML-DSA. Re-running the
`server-sig-algs` check from step 3 is how an RSA key gets replaced once it does.

## Implementation notes {#implementation-notes}

**On Arch Linux, the drop-in filename must come before `99-archlinux.conf`.** The file
`/etc/ssh/sshd_config.d/50-post-quantum.conf` works; `50-pq.conf` also works. sshd uses the first
value it reads for each keyword, so a later file cannot override an earlier one[^sshd-config].

**The RSA host key must be at least 3072 bits.** Arch's default RSA host key is 3072 bits as of
March 2024. If yours is smaller, regenerate it:

```bash
sudo ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
sudo systemctl restart sshd
```

**`WarnWeakCrypto` is a client option, not a server option.** It belongs in `~/.ssh/config`, not
in `sshd_config.d`. The server's refusal of weak algorithms is enforced by the algorithm lists
themselves.

**Host key order in `known_hosts` affects which one the client chooses.** When a server offers
multiple host keys, the client picks the first match from its `HostKeyAlgorithms` list that it
has seen before. Running `ssh-keyscan` adds all offered keys; removing old Ed25519 entries with
`ssh-keygen -R` and re-adding only the ML-DSA key ensures the client uses it.

**Measured on 3 December 2026 on Arch Linux:**
- OpenSSH 10.6p2 with ML-DSA support
- Default host keys: Ed25519, ML-DSA-44/Ed25519, ECDSA, RSA (3072 bits)
- Default `KexAlgorithms` already prefers `mlkem768x25519-sha256`
- `PasswordAuthentication` defaults to `yes`; the drop-in sets it to `no`

## 6\. Enforce post-quantum on outbound connections {#6-enforce-post-quantum-on-outbound-connections}

After hardening the server, configure the client to refuse connections to servers that do not
support post-quantum key exchange. This protects against harvest-now-decrypt-later attacks on
your outbound traffic.

Add a global default to `~/.ssh/config`:

```text
# Post-quantum preferences
# RSA allowed as NSA stopgap during migration period
Host *
    HostKeyAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
    PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
    WarnWeakCrypto yes
```

What each line does:

- **`KexAlgorithms`** restricts key exchange to post-quantum hybrids only. A server without
  `mlkem768x25519-sha256` or `sntrup761x25519-sha512` cannot connect. This is the critical
  setting for protecting against recorded traffic.
- **`HostKeyAlgorithms`** prefers ML-DSA but allows RSA 4096 as a stopgap. The NSA names RSA
  3072+ as acceptable for signatures during migration[^filippo]. Remove `rsa-sha2-*` once your
  servers have ML-DSA host keys.
- **`PubkeyAcceptedAlgorithms`** prefers ML-DSA for login keys but allows RSA. Your client
  keys can be ML-DSA or RSA 4096; Ed25519 and ECDSA are refused.
- **`WarnWeakCrypto yes`** warns if a server offers weak algorithms, even if the connection
  succeeds.

**Stricter mode:** To refuse any server without ML-DSA host keys (not recommended during
migration):

```text
Host *
    HostKeyAlgorithms ssh-mldsa44-ed25519
    PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
```

This will fail against services like GitHub that support PQ key exchange but not yet ML-DSA
host keys. Use per-host overrides for such services:

```text
Host github.com
    HostKeyAlgorithms ssh-mldsa44-ed25519,rsa-sha2-512,rsa-sha2-256
```

Verify the configuration with a verbose connection:

```bash
ssh -v example.com exit 2>&1 | grep -E 'kex: algorithm|host key algorithm'
```

The output should show `kex: algorithm: mlkem768x25519-sha256` and ideally
`kex: host key algorithm: ssh-mldsa44-ed25519`.
