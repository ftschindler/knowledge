---
type: Guide
title: Move an Alder Lake GPU from i915 to xe
description: Boot an Alder Lake laptop on the experimental xe driver through a GRUB entry used
  once and then forgotten, then make it the default with a hand-written i915 entry kept as the way
  back.
tags:
- guide
- linux
- i915
- xe
- grub
- hardware
status: stable
stale_after: '2027-06-03'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-03T11:30:00+01:00'
---
Intel's `xe` driver can run Alder Lake graphics, but only when forced, and only as experimental
support. The reason to try it is to take i915 out of a fault such as
[Plasma freezing after an i915 GPU hang](../findings/20261203_plasma_on_wayland_freezes_after_an_i915_gpu_hang_whilst_audio_carries_on.md).
The cost is new bugs of its own, in suspend, docking or video decoding.
On this machine it went further than that:
[the xe driver froze the whole machine where i915 froze only Plasma](../findings/20261210_the_xe_driver_freezes_the_whole_machine_where_i915_froze_only_plasma.md),
and it went back to i915 a week later.

This is written for a [Dell Precision 5470](../hardware/dell_precision_5470.md) on Manjaro: GRUB
with `GRUB_DEFAULT=saved` and `GRUB_SAVEDEFAULT=true`, an encrypted root, kernel 6.18 with
`xe.ko` already present, and the GPU at PCI ID `8086:46a6`. Check yours with
`lspci -nn -s 00:02.0` and substitute it throughout. Carried out on 2026-12-03 with
`intel-media-driver` 26.3.5.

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

Firmware loads from `/usr/lib/firmware/i915/`, the same files i915 uses: DMC from
`adlp_dmc.bin`, GuC from `adlp_guc_70.bin` and HuC from `tgl_huc.bin`. A missing-firmware line
means something other than the driver is wrong.

`vainfo` matters because video calls decode and encode through it; if it errors, calls fall
back to the CPU. **An error here is usually not xe.** `vaInitialize failed with error code -1`
means no VA-API driver for this GPU is installed: Manjaro's `libva-intel-driver` is the old
i965 driver, which stops before Iris Xe, so the GPU had no video acceleration under i915
either. Install Intel's current one, which works with both drivers:

```bash
sudo pacman -S intel-media-driver
vainfo | grep -E 'Driver version|H264Main'   # iHD, with VLD and EncSlice entry points
```

A video call in Chromium logging `[OpenH264]` warnings is the visible sign of the missing
driver: that is the software encoder.

Then use the machine normally for a day: a call, an undock, a suspend and resume.

## 5. Make it the default, keeping i915 by hand

Making the test entry the default would leave every generated entry on i915 and the custom one
on a kernel path frozen at 6.18. The other way round is sturdier: put the parameters into
`/etc/default/grub`, so every generated entry uses xe through kernel updates and series
changes, and make the custom entry the i915 one.

1. Append the two parameters to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, keeping
   a copy of the file first.
2. In `/etc/grub.d/40_custom`, rename the entry `'Manjaro (i915)'` and **remove** the two
   `force_probe` parameters from its `linux` line. It still carries no `savedefault`, so
   choosing it once does not make it the default.
3. Regenerate and check that only the fallback lacks them:

   ```bash
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   sudo grep -E '^\s*(menuentry|submenu)|force_probe' /boot/grub/grub.cfg
   ```

`saved_entry` stays on the normal entry, which now means xe. Note that the older kernel's entry
gets the parameters too, so the fallback is a different driver on the same kernel, not an older
kernel.

## 6. Getting back to i915

In order of effort:

1. **For one boot:** hold Esc at power-on and choose **Manjaro (i915)**. Nothing is saved, so
   the next boot is xe again.
2. **If that entry fails too:** press `e` on **Manjaro Linux**, delete the two `force_probe`
   parameters from the `linux` line and press Ctrl+X. This edit is not saved either.
3. **For good:** remove the two parameters from `/etc/default/grub` and regenerate. The copy
   made in step 5 is the file as it was.
4. **If nothing boots to a desktop:** the parameters are not what is wrong, since the fallback
   lacks them. A text console or a live USB is the next step, with the root unlocked as below
   and `/boot` (a separate partition here) mounted at `/mnt/boot`:

   ```bash
   sudo cryptsetup open /dev/disk/by-uuid/5af18995-b106-4b9e-8e73-c43593bd45ec linux-crypt
   sudo vgchange -ay
   sudo mount /dev/linux-crypt-vg/root /mnt
   ```

   The UUID is the `cryptdevice=` value from `/proc/cmdline`.
