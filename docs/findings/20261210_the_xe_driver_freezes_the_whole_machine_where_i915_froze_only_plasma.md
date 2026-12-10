---
type: Finding
title: The xe driver freezes the whole machine where i915 froze only Plasma
description: Forcing the experimental xe driver onto Alder Lake graphics traded a desktop that
  stopped drawing for a full system lockup with kernel text over the screen, after a week of
  render-engine resets in Plasma and KWin.
tags:
- finding
- linux
- kde
- plasma
- wayland
- kwin
- xe
- i915
- debugging
status: stable
stale_after: '2027-06-10'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-10T13:30:00+01:00'
---
A week after [moving the GPU from i915 to xe](../guides/move_an_alder_lake_gpu_from_i915_to_xe.md)
to get past
[Plasma freezing after an i915 GPU hang](20261203_plasma_on_wayland_freezes_after_an_i915_gpu_hang_whilst_audio_carries_on.md),
the machine froze again during a Teams call. This time all of it froze, and xe is the worse of
the two drivers for this machine.

Observed on a [Dell Precision 5470](../hardware/dell_precision_5470.md) (Alder Lake-P, Iris Xe,
PCI ID `8086:46a6`), kernel 6.18.63, Plasma and KWin 6.8.2, Mesa 26.2.7, with
`i915.force_probe=!46a6 xe.force_probe=46a6` on the kernel command line.

## Symptom

Mid-call, in Teams running as a Chromium web app, the whole machine stopped. About half the
screen was covered in text that looked like kernel log output. Nothing responded, and the power
key ended it.

The i915 freeze a week earlier was different in kind. There only Plasma stopped drawing, whilst
the kernel, audio and network ran on for 14 minutes and the journal recorded all of it.

## What the journal shows

**For the freeze itself, nothing.** The boot's journal stops at 09:54:10 on unremarkable lines,
and `/var/lib/systemd/pstore` is empty. That cut does not date the freeze either, for the
reason in
[A hard freeze leaves no journal](20261014_a_hard_freeze_leaves_no_journal_and_the_last_entry_is_not_where_it_hung.md).
The kernel text on screen was the only account of it, and it was not kept.

**The week before it is what points at xe.** The render engine hung eight times from 2026-12-04
to 2026-12-08, each time in a Plasma process, and xe reset it and carried on:

```text
xe 0000:00:02.0: [drm] Tile0: GT0: Engine reset: engine_class=rcs, logical_mask: 0x1, guc_id=10
xe 0000:00:02.0: [drm] Tile0: GT0: Timedout job: seqno=2100275, lrc_seqno=2100275, guc_id=10, flags=0x0 in kwin_wayland [2970]
xe 0000:00:02.0: [drm] Xe device coredump has been created
```

Six of the eight were in `plasmashell` and two in `kwin_wayland`. Plasma survived them all. The
boot after the freeze logged another, in `kwin_wayland`, 45 seconds after boot. Every
application start also carries Mesa's own warning:

```text
MESA: warning: Support for this platform is experimental with Xe KMD, bug reports may be ignored.
```

So the hangs that had frozen Plasma under i915 kept happening under xe. xe recovered from them
more often, but when it failed, it took the kernel with it.

## What was done

**Back to i915.** The two `force_probe` parameters came out of `GRUB_CMDLINE_LINUX_DEFAULT`,
which is the guide's own way back. A desktop that stops drawing can be recovered without a
reboot, using the steps in the i915 finding. A locked kernel cannot.

So the underlying fault is still there: a render job from Plasma that hangs the GPU, on either
driver.

## What to catch next time

- **Photograph the screen.** Whatever the kernel printed over the desktop is the only record
  of a lockup like this one.
- **Look for a devcoredump straight after any engine reset.**
  `/sys/class/drm/card0/device/devcoredump/data` holds the GPU state, and the driver deletes it
  after about an hour.
