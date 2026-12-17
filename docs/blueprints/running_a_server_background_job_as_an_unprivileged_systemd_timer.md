---
type: Blueprint
title: Running a server background job as an unprivileged systemd timer
description: The concrete packaging for a small recurring job on a server - a loginless system
  user, an ephemeral runner instead of an installed tool, a systemd-managed secret, and supervisor-owned
  backoff with a staleness-based failure notification.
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
  at: '2026-12-17T00:00:00Z'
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

**A timer that fires, and the service manager that owns the backoff.** The unit is a one-shot
run driven by a timer; it exits when the work is done, and on failure it is retried by the
manager with a growing gap rather than an always-restart loop.

```ini
# jobuser.service
[Unit]
OnFailure=jobuser-notify.service
# 0 disables the start limit. It counts successful starts too, so any burst
# limit trips on healthy cadence (see the trap below).
StartLimitIntervalSec=0
[Service]
Type=oneshot
Restart=on-failure
RestartSec=5s
RestartSteps=20
RestartMaxDelaySec=1h
```

```ini
# jobuser.timer
[Timer]
OnBootSec=2min
OnUnitInactiveSec=5min
```

A successful run leaves the unit inactive until the timer fires it again; only a failed run
restarts, and the gap doubles from `RestartSec` up to `RestartMaxDelaySec`, so a persistent
failure backs off to hourly instead of hammering the upstream every few seconds.

**The trap this blueprint exists partly to record: a start limit is not a failure limit.** A
`StartLimitBurst` counts every start, and a five-minute timer starts the unit twelve times an
hour whether each run succeeded or not. A burst of five therefore trips after twenty-five
minutes of *healthy* operation, the unit enters `failed`, and it refuses every timer tick until
the window rolls over - mail still arrives, but in hour-spaced bursts, which reads as "slow"
rather than "broken" and hides itself. Backoff belongs in `Restart=`, which only sees failures;
a start limit belongs nowhere near a fixed-cadence timer.

**And `OnFailure=` fires per attempt, not per incident.** Under `Restart=on-failure`, every
failed attempt triggers the failure unit, so a naive notifier mails once per retry. The obvious
throttle - a start limit on the notifier itself - is wrong twice over:

```ini
# tempting, and wrong
[Unit]
StartLimitIntervalSec=1h
StartLimitBurst=1
```

It alerts on the first failed attempt, which for a flaky upstream is usually a blip that the
next retry fixes seconds later: the mail says "broken" while nothing ever broke. And because
the hour is counted from the last mail, an unrelated outage that starts twenty minutes later
finds the throttle still closed and stays silent. One false alarm buys an hour of real
blindness, which is the wrong way round.

**Alert on staleness of the last good run, not on attempts.** Have the service record its own
success, and let the notifier read that instead of the failure:

```ini
# jobuser.service - ExecStartPost runs only when ExecStart succeeded
ExecStartPost=/usr/bin/touch /var/lib/jobuser/last-success
```

```bash
# jobuser-notify: decide, then mail. Runs on every failed attempt.
S=/var/lib/jobuser
age_mtime() { echo $(( $(date +%s) - $(stat -c %Y "$1" 2>/dev/null || echo 0) )); }

# No stamp yet means no success ever: fall back to the state dir's own mtime.
last=$S/last-success
[ -e "$last" ] || last=$S
[ "$(age_mtime "$last")" -lt 1800 ] && exit 0     # a blip never gets this far

# Quiet if this outage was already announced and the reminder is not due.
# A notification older than the last success belongs to a previous outage.
note=$S/last-notified
if [ -e "$note" ] && [ "$(stat -c %Y "$note")" -ge "$(stat -c %Y "$last")" ] &&
   [ "$(age_mtime "$note")" -lt 82800 ]; then
  exit 0
fi
mail_the_operator && touch "$note"
```

(The `stat` fallback matters on a fresh host: a brand-new state directory has a recent mtime,
so a wrong credential would otherwise stay silent until the first success it can never
produce.)

Now the trigger is "nothing has succeeded for thirty minutes". A single rejected login never
reaches it, because the retry succeeds five seconds later. One outage yields one mail, a
recovery resets the comparison so the next outage alerts again, and a long outage re-minds
daily. The notifier needs no start limit at all, because the stamps rather than the clock since
the last mail decide.

Note the consequence for the wording: the mail must say the job keeps retrying, because it
does. Text carried over from a start-limit design that claimed it "will not retry until the
window resets" is false under `Restart=on-failure` and reads as a different failure than the
one that happened.

What systemd still cannot express is "stop after one hour of consecutive failures" - it has no
notion of consecutive - so a job that must eventually give up entirely needs a wrapper that
tracks failure state itself. The staleness stamp is the first half of that wrapper; the give-up
counter is the second.

## Principles it instantiates

[Resolve a repo's own dev tools through an ephemeral runner](../principles/resolve_a_repos_own_dev_tools_through_an_ephemeral_runner_not_a_project_virtualenv.md),
which is the tool half. [Grant least-privilege](../principles/grant_least_privilege_ci_permissions_at_both_workflow_and_job_level.md),
which is the user half, and [a secret's security is its weakest live copy](../principles/a_secrets_security_is_its_weakest_live_copy.md),
which is the secret half and the one most easily thought solved.

## Operating manual

- **Rotate the credential** by re-running the encrypt command with the new value on stdin, to
  the same path, then `systemctl restart` nothing - the next timer run reads the new blob.
- **Watch the failure path once, on purpose.** Force a bad credential and confirm the
  notification arrives where you can see it. A notifier that has never fired is a guess. Do
  this past the staleness threshold, not instantly: a fresh bad credential stays quiet for
  thirty minutes by design, and testing before then proves the quiet branch, not the loud one.
- **Watch the quiet branch too.** Confirm one transient failure does *not* mail - a single
  rejected login, or a killed run whose retry succeeds - or the alert you tuned to be rare will
  turn out never to have been reachable.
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

**Retrying forever is a choice, and giving up is not free either.** Growing-gap retry with a
daily alert while it lasts is right for a fetch job: a wrong credential is not self-healing, and
an hour between attempts is harmless for mail. A job that must *stop* and stay stopped after
persistent failure - because it bills something, or because a retry storm is itself the harm -
needs a wrapper that counts failures itself; systemd offers no consecutive-failure trigger.
