---
type: Decision
title: Managing laptop power with power-profiles-daemon instead of TLP
description: Why Plasma's three-way power-profile switch is backed by power-profiles-daemon on the
  Dell Precision 5470, and why TLP, installed but never switched on, was removed rather than
  configured.
tags:
- decision
- linux
- kde
- plasma
- dell
- power-management
status: stable
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-10T13:15:00+01:00'
---
On the [Dell Precision 5470](../hardware/dell_precision_5470.md), power is managed by
[power-profiles-daemon](https://gitlab.freedesktop.org/upower/power-profiles-daemon) and
Plasma's power-profile switch, and nothing else. TLP was removed on 2026-12-10.

## What was wanted

**A choice of performance, balanced or power saving, made by hand from Plasma, and kept
until changed.** Felix had been switching profiles from the battery applet without trouble,
and wanted nothing more from power management than that. In particular, nothing should change
the profile on its own when the charger goes in.

## What the machine actually had

TLP 1.11 and its `tlp-pd` companion were installed, but `tlp.service` had never been enabled.
The journal records it never once starting, from June 2026 onwards. Two things followed:

- **Plasma's switch was talking to TLP all along.** Plasma changes profiles over the D-Bus
  interface power-profiles-daemon defines. That daemon was not installed, and `tlp-pd`
  answers on the same interface, started on demand. So the switch that worked was TLP in a
  half-configured state.
- **TLP filled the journal.** Its udev rule runs `tlp auto` on every `change` event from the
  battery or charger, which on this machine arrives about once a minute. Each run logged two
  errors complaining the services were not enabled, 374 lines in one boot.

Enabling `tlp.service` stopped the errors and produced a different problem straight away. On AC
power, TLP 1.11 applies its performance profile by default, which sets the firmware's
`platform_profile` to `performance`. With the CPU near idle, both fans went to about 3,800 to
4,200 RPM, against maxima of 4,800 and 4,500.

## What that led to

**power-profiles-daemon, because it does exactly the part that was in use.** It sets the
firmware's `platform_profile` and the CPU's energy preference through `intel_pstate`, and
offers the same three profiles Plasma shows. It has no udev rule and does not react to the
charger. On `balanced` with the CPU idle, the fans settle at about 1,400 RPM.

**TLP was removed rather than configured.** `TLP_PROFILE_AC=BAL` in `/etc/tlp.conf` would
have kept the fans down. What TLP adds beyond that is a set of policies that need writing and
tending: battery charge thresholds, PCIe, SATA, Wi-Fi and USB power saving, and different
settings on AC and on battery. The configuration on this machine set exactly one of them,
`USB_AUTOSUSPEND=0`, which turned a TLP feature off. A tool kept for a feature that is
switched off is a tool with only costs.

## What is given up, and would be reconsidered

**Battery charge thresholds are the reason to come back.** TLP can stop charging at a set level
to spare a battery that lives on the dock. power-profiles-daemon does not do this. If it is
wanted, TLP with `TLP_PROFILE_AC=BAL` and both services enabled is the configuration to start
from, and power-profiles-daemon has to go, since only one of them can own the D-Bus name.

## The switch, for the next machine

```sh
sudo pacman -Rns tlp tlp-pd
sudo systemctl stop tlp-pd.service
sudo pacman -S power-profiles-daemon
sudo systemctl enable --now power-profiles-daemon
```

**Stopping `tlp-pd` is the step that fails silently if skipped.** Removing the package leaves the
running process in place, still holding the D-Bus name. power-profiles-daemon then exits with
"already running, or it cannot own its D-Bus name", and systemd gives up after five restarts.
If that has already happened, `systemctl reset-failed power-profiles-daemon` clears it before
the next start. `powerprofilesctl` then lists the three profiles, with `intel_pstate` and
`platform_profile` as the drivers behind them.
