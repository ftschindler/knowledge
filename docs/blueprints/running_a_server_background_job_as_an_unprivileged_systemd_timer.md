---
type: Blueprint
title: Running a server background job as an unprivileged systemd timer
description: The concrete packaging for a small recurring job on a server - a loginless system
  user, an ephemeral runner instead of an installed tool, a systemd-managed secret, and supervisor-owned
  backoff with a failure notification.
tags:
- blueprint
- software
- systemd
- linux
- security
- secrets
- uv
status: draft
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-15T11:00:00Z'
---
The packaging for a small recurring job on a server - fetch a feed, poll an API, copy data,
deliver mail - set out in four parts: the user, the tool, the secret, and the retry. Each part
removes one category of upkeep. A job that owns none of them is one nobody has to revisit.

The constraint it answers: a jobs like this is usually grown rather than designed, starting as a
script under a personal account and acquiring root, a plaintext password and a `Restart=always`
loop over time. Each of those is a small liability that outlives whoever wrote the script. The
shape below is what it looks like when the four are decided up front.

## Manifest - what is assembled

**A dedicated system user with no login and no home in anyone's account.** Not root, not the
person who wrote the job, not a shared service account that something else also uses. It needs
exactly three things: egress to the upstream, read access to its own config, and write access to
its own state directory. Everything else the unit closes off.

```ini
[Service]
User=jobuser
Group=jobuser
StateDirectory=jobuser
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/jobuser
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
```

The rule that keeps this durable: when a future change needs another writable path, add it to
`ReadWritePaths`, do not widen a directory's mode or hand the job a broader account.

**An ephemeral runner, not an installed tool.** The program comes from a runner such as `uvx`,
`pipx run` or `npx`, resolved at run time, so the host carries no tool to install, pin or
upgrade. Point it at the system interpreter so it does not also download a private runtime.

```ini
ExecStart=uvx --python /usr/bin/python3 --from somepkg somecmd -c /etc/jobuser/config
Environment=UV_CACHE_DIR=%C/jobuser/uv
CacheDirectory=jobuser
```

This is [resolve a repo's own dev tools through an ephemeral runner](../principles/resolve_a_repos_own_dev_tools_through_an_ephemeral_runner_not_a_project_virtualenv.md)
applied to a server: the job depends on the runner being present, not on a tool that drifts out
of date. The runner lives somewhere on the default `PATH` - a hand-installed binary under
`/usr/local/bin` reaches a unit without any `Environment=PATH=`, which is why it beats a
private tool directory under a home.

**A secret the supervisor opens, not a plaintext file the job reads.** The value is stored as an
encrypted credential, decrypted by the service manager at start into a private directory the
process can read, and read from there by the program.

```ini
LoadCredentialEncrypted=upstream_pass:/etc/jobuser/upstream.pass.cred
```

```ini
# in the job's config: run a command that reads the injected value
password_command = ("sh", "-c", "cat \"$CREDENTIALS_DIRECTORY/upstream_pass\"")
```

The blob is encrypted to the host key, so it is safe to keep in the config's own history. Never
read the secret and pass it on the command line or through a file in `/tmp`; see
[a secret's security is its weakest live copy](../principles/a_secrets_security_is_its_weakest_live_copy.md),
which is the trap this part is easy to think it has escaped and has not.

**A timer that fires, and a supervisor that owns the backoff.** The unit is a one-shot run
driven by a timer; it exits when the work is done. Retry policy is not in the job body and not
in an always-restart loop, but in the service manager's start limit, so a persistent failure
backs off instead of hammering the upstream every few seconds.

```ini
# jobuser.service
[Unit]
OnFailure=jobuser-notify.service
StartLimitIntervalSec=1h
StartLimitBurst=5
[Service]
Type=oneshot
```

```ini
# jobuser.timer
[Timer]
OnBootSec=2min
OnUnitInactiveSec=5min
```

Five failed runs in an hour and the manager stops starting the unit until the window rolls over,
then `OnFailure=` sends one message and the retry stops. A wrong credential fails the backoff,
not the loop. There are two philosophies available and they are mutually exclusive: this
stop-after-a-burst shape, or `Restart=on-failure` with `RestartSteps=`/`RestartMaxDelaySec=`
for retry-forever with growing gaps. Pick one; do not have an always-restart service *and* a
timer.

## Principles it instantiates

[Resolve a repo's own dev tools through an ephemeral runner](../principles/resolve_a_repos_own_dev_tools_through_an_ephemeral_runner_not_a_project_virtualenv.md),
which is the tool half. [Grant least-privilege](../principles/grant_least_privilege_ci_permissions_at_both_workflow_and_job_level.md),
which is the user half, and [a secret's security is its weakest live copy](../principles/a_secrets_security_is_its_weakest_live_copy.md),
which is the secret half and the one most easily thought solved.

## Operating manual

- **Rotate the credential** by re-running the encrypt command with the new value on stdin, to
  the same path, then `systemctl restart` nothing - the next timer run reads the new blob.
- **Watch the failure path once, on purpose.** Force a bad credential and confirm the
  notification arrives where you can see it. A notifier that has never fired is a guess.
- **Keep the state directory.** The runner's cache and the job's own state live under the same
  `StateDirectory`/`CacheDirectory`, so a clean host rebuild loses nothing that matters and a
  cold cache is the only thing to re-warm.
- **Never test a credential by letting the job loop.** Upstreams rate-limit repeated failed
  logins; test once, by hand, and let the backoff protect the account rather than the loop
  discovering the lockout.

## What it costs

**The runner resolves from its cache, so "latest" means "latest when it last resolved."** An
unpinned ephemeral tool can change behaviour between runs, and a cold cache with no network
cannot resolve it at all. Both are visible only through the failure notification, which is why
that path has to work before the job is trusted.

**The secret is forward-protected only.** Encrypting it protects the use from now on; it does
not reach back to the plaintext copy the migration came from, and only rotation repairs that.
The blueprint assumes the rotation is either done or consciously owed.

**Hiding the failure behind a notification is a choice.** Stop-after-burst with one message is
right for a fetch job whose failure does not self-heal; it is wrong for a job that must keep
trying through a transient outage, where retry-forever with growing gaps is the better shape.
