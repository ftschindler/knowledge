---
type: Guide
title: Move an Alder Lake GPU from i915 to xe
description: Boot an Alder Lake laptop on the experimental xe driver through a GRUB entry used
  once and then forgotten, so a failed attempt costs one reboot and the way back needs no menu.
tags:
- guide
- linux
- i915
- xe
- grub
- hardware
status: draft
stale_after: '2027-06-03'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-03T11:05:00+01:00'
---
Intel's `xe` driver can run Alder Lake graphics, but only when forced, and only as experimental
support. The reason to try it is to take i915 out of a fault such as
[Plasma freezing after an i915 GPU hang](../findings/20261203_plasma_on_wayland_freezes_after_an_i915_gpu_hang_whilst_audio_carries_on.md).
The cost is new bugs of its own, in suspend, docking or video decoding.

This is written for a [Dell Precision 5470](../hardware/dell_precision_5470.md) on Manjaro: GRUB
with `GRUB_DEFAULT=saved` and `GRUB_SAVEDEFAULT=true`, an encrypted root, kernel 6.18 with
`xe.ko` already present, and the GPU at PCI ID `8086:46a6`. Check yours with
`lspci -nn -s 00:02.0` and substitute it throughout. Not yet carried out, hence the draft.

## 1. Know the way back before you start

**The existing entry is the backup, and nothing below touches it.** The test entry is booted
once with `grub-reboot`, which does not change the default, and it carries no `savedefault`, so
the boot after it is i915 again whatever happens. If the xe boot freezes or stays black,
Alt+PrtScr+R, E, I, S, U, B reboots into the old setup without anyone touching a menu. That needs
`kernel.sysrq = 1`; Manjaro ships 16.

The menu is hidden (`GRUB_TIMEOUT_STYLE=hidden`). Holding Esc as the machine starts shows it,
and the older 6.12 kernel in it is a second fallback.

## 2. Add the xe entry

Copy the existing Manjaro entry out of the generated config, under a new name:

```bash
sudo awk '/^menuentry .Manjaro Linux. /,/^}/' /boot/grub/grub.cfg
```

Paste it at the end of `/etc/grub.d/40_custom`, below the `exec tail` line, then edit three
things:

- rename it `menuentry 'Manjaro (xe)'`, and drop the `--id` and `$menuentry_id_option` parts;
- **delete the `savedefault` line**, which is what makes the test one-shot;
- append `i915.force_probe=!46a6 xe.force_probe=46a6` to the `linux` line. The first stops i915
  claiming the device; without it i915 wins and nothing changes.

The entry names `/boot/vmlinuz-6.18-x86_64`, which every 6.18 update replaces in place, so it
survives kernel updates within that series and not a move to the next one. Regenerate:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
grep -A3 "Manjaro (xe)" /boot/grub/grub.cfg   # must show the force_probe parameters
```

## 3. Boot it once

```bash
sudo grub-reboot "Manjaro (xe)"
sudo grub-editenv list    # next_entry=Manjaro (xe)
```

Then reboot.

## 4. Confirm it is really xe

```bash
lspci -k -s 00:02.0                     # Kernel driver in use: xe
journalctl -b -k | grep -iE 'xe |guc|huc|dmc' | head -30
vainfo 2>&1 | grep -iE 'driver|H264'
```

Firmware loads from `/usr/lib/firmware/i915/adlp_*`, which is the same set i915 uses, so a
missing-firmware line means something else is wrong. `vainfo` matters because video calls
decode and encode through it; if it errors, calls fall back to the CPU.

Then use the machine normally for a day: a call, an undock, a suspend and resume.

## 5. Make it the default, or don't

If it held up:

```bash
sudo grub-set-default "Manjaro (xe)"
```

From here the way back is no longer automatic. `sudo grub-set-default "Manjaro Linux"`
restores i915; so does picking the normal entry from the menu with Esc, because that entry
still saves itself as the default.

## 6. If it does not come back at all

Only possible after step 5, since before it every boot after a failed one is i915. In order:

1. Hold Esc at power-on, choose **Manjaro Linux**. It boots i915 and becomes the default again.
2. If the menu shows but the entry also fails, press `e` on it, delete the two `force_probe`
   parameters from the `linux` line and press Ctrl+X. This edit is not saved.
3. From a Manjaro live USB, unlock and mount the root, then reset the default:

   ```bash
   sudo cryptsetup open /dev/disk/by-uuid/5af18995-b106-4b9e-8e73-c43593bd45ec linux-crypt
   sudo vgchange -ay
   sudo mount /dev/linux-crypt-vg/root /mnt
   sudo grub-editenv /mnt/boot/grub/grubenv unset saved_entry
   ```

   If `/boot` is a separate partition, mount it at `/mnt/boot` first. The UUID is the
   `cryptdevice=` value from `/proc/cmdline`.
