---
type: Finding
title: mmc0 errors before the LUKS unlock come from the SD reader, not the disk
description: Register dumps from mmc0 at the LUKS prompt are the Genesys GL9750 SD reader
  failing its D3hot to D0 transition, not the encrypted SSD; it started with kernel 6.18 and
  the reader is now blacklisted.
tags:
- finding
- linux
- kernel
- hardware
- sd-card
- gl9750
- thinkpad
- luks
- boot
- regression
status: stable
stale_after: '2027-06-06'
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-06T23:15:00+01:00'
---
A boot that stops at the LUKS prompt with a wall of `mmc0` register dumps looks like the
encrypted disk failing. It is the SD card reader, which sits on a separate PCIe bus from the
SSD and has no part in the unlock. On this machine the reader stopped coming up when the
kernel moved to 6.18, and it is now blacklisted so the log stays quiet.

Observed on a [Lenovo ThinkPad X390 Yoga](../hardware/lenovo_thinkpad_x390_yoga.md), with a
Genesys Logic GL9750 SD host at `02:00.0`, kernel 6.18.63-3, and LUKS plus LVM on a Samsung
860 EVO SATA SSD. The clean comparison is kernel 6.12.112.

## Symptom

The first failure lands at about 1.9 seconds, before `systemd-cryptsetup` runs:

```text
sdhci-pci 0000:02:00.0: Unable to change power state from D3hot to D0, device inaccessible
mmc0: enable PCI MSI failed, error=-22
mmc0: Reset 0x1 never completed.
...
mmc0: 3.3V regulator output did not become stable
mmc0: Controller never released inhibit bit(s).
```

Every register in the accompanying dump reads `0xffffffff`. That is what a PCI function which
is not answering returns, not a state the driver can recover from.

The journal's timestamps read about 50 seconds because journald starts late in the initramfs
and records how many kernel messages it missed. `dmesg` keeps the real time, which is the
1.9 seconds above.

The same dump returns on every resume from S3. A boot left running for a week collected about
24,000 `mmc0` lines, in bursts that line up exactly with `PM: suspend exit`.

## What the device is

`02:00.0` is the SD host, not a disk. `lsblk` shows no `mmcblk`, and no card is inserted. The
SSD is `sda` over SATA, and the encrypted volume is `linux` on `sda2`; a different bus and a
different driver.

At the time of writing the reader's config space read all `ff`, its link speed read `Unknown`
and its power state read `D3cold`. The function was absent from the bus, not merely unhappy.

## Why kernel 6.18 is the suspect

`linux618 6.18.63-3` was installed on 2026-11-29 at 14:47. The first boot on it started at
14:49 and showed the failure. The two preceding boots, on 6.12.112, initialised the reader
with one line and no dump:

```text
mmc0: SDHCI controller on PCI [0000:02:00.0] using ADMA
```

`linux612 6.12.117-1` is still installed. Booting it is the step that settles whether this is
a kernel regression or a reader that failed at the same moment; that check had not been run
when this was written. On this machine the correlation is the install time and nothing else,
and it is strong enough to act on.

## What it is not

No SATA, `dm-crypt`, LVM or filesystem error appears in any of the affected boots. The unlock
and the root volume are healthy. Like
[the ahci error -12 on the VMD machine](20261014_ahci_probe_fails_with_error_12_on_an_intel_vmd_machine.md),
the line names a storage controller and has nothing to do with the disk.

## Disabled for now

The reader is kept out of the boot with `module_blacklist=sdhci_pci` in the kernel command
line, so the initramfs never probes it:

```text
GRUB_CMDLINE_LINUX_DEFAULT="... module_blacklist=sdhci_pci"
```

The edit is in `/etc/default/grub`, with a timestamped backup beside it, and `update-grub` was
run. It takes effect on the next boot and stops both the pre-unlock dump and the per-resume
bursts. It disables the reader under 6.12 as well.

To use the reader again, remove `module_blacklist=sdhci_pci` from
`GRUB_CMDLINE_LINUX_DEFAULT`, run `sudo update-grub`, and reboot. Do that on 6.12 to test the
hardware, or on a later 6.18 once a fix is suspected.

Searching for `mmc0`, `sdhci-pci`, `GL9750`, `D3hot` or `module_blacklist=sdhci_pci` finds
this page again.
