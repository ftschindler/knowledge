---
type: Finding
title: Plasma on Wayland freezes after an i915 GPU hang, whilst a call carries on
description: A desktop that stops drawing and accepts no keys, not even a switch to a TTY, whilst
  the kernel, audio and network run on for minutes, because the compositor did not survive a GPU
  context reset.
tags:
- finding
- linux
- kde
- plasma
- wayland
- kwin
- i915
- debugging
status: stable
stale_after: '2027-06-03'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-12-03T11:05:00+01:00'
---
The screen froze mid-call and took the keyboard with it: no pointer, no Ctrl+Alt+F3, nothing.
The Teams call in Chromium carried on for another quarter of an hour, both ways, until the power
key ended it. The machine was not frozen. Only the desktop was, and the journal says exactly when
it stopped.

Observed on a [Dell Precision 5470](../hardware/dell_precision_5470.md) (Alder Lake-P, Iris Xe,
PCI ID `8086:46a6`, i915 driver), kernel 6.18.63, Plasma and KWin 6.8.2, Mesa 26.2.7, a few days
after switching from X11 to Wayland.

## Symptom

The picture stops, input stops, and switching to a text console does nothing. Audio and
networking keep working, so a call stays up and the other side hears you.

## What the journal shows

Unlike [a hard freeze](20261014_a_hard_freeze_leaves_no_journal_and_the_last_entry_is_not_where_it_hung.md),
this boot's journal runs on to the reboot. Chromium, earlyoom, clamd and the update checker all
logged for the next 14 minutes, and the last line is logind seeing the power key. Everything
before that worth reading is in one second:

```text
10:30:29.491 kernel: i915 0000:00:02.0: [drm] GPU HANG: ecode 12:1:85dffffb, in QSGRenderThread [7240]
10:30:29.491 kernel: i915 0000:00:02.0: [drm] GPU error state saved to /sys/class/drm/card1/error
10:30:29.491 kernel: i915 0000:00:02.0: [drm] QSGRenderThread[7240] context reset due to GPU hang
10:30:29.520 plasmashell[3100]: QRhiGles2: Context is lost.
10:30:29.520 plasmashell[3100]: Graphics device lost, cleaning up scenegraph and releasing RHI
```

**That second is the freeze**, confirmed against when the screen actually stopped. Neither
`plasmashell` nor `kwin_wayland` logged anything afterwards. Firefox had started nine seconds
earlier, which is a candidate trigger and no more than that on one occurrence.

The previous day had warnings from the same direction: three `Failed to allocate a graphics
buffer for a swapchain` from `kwin_wayland`, and one `The main thread was hanging temporarily!`
straight after the lid closed.

## Why there is no TTY

On Wayland the compositor owns the keyboard. Ctrl+Alt+F3 reaches KWin, which asks logind to
switch virtual terminals. With KWin stuck, the request is never made, so a healthy kernel looks
like a dead one. Under X11 the X server did this, which is why the failure only appeared after
the switch.

## What to do when it happens

These are the things that settle what hung, and they have to happen before the reboot:

- **Get in from another device.** Over SSH, `ps -o pid,stat,wchan:30,cmd -C kwin_wayland,plasmashell`
  shows whether either is stuck in the driver (`D`) or in itself.
- **Keep the GPU error state.** `sudo cat /sys/class/drm/card1/error > ~/i915-error.txt`. It is
  cleared by the reboot, which is how this one was lost.
- **Try `pkill -9 plasmashell`, then `kwin_wayland`.** Either may bring the session back, or at
  least drop to the login screen.
- **Otherwise reboot with SysRq, not the power key.** Manjaro ships `kernel.sysrq = 16`, which
  allows sync and nothing else. Setting it to `1` in `/etc/sysctl.d/99-sysrq.conf` enables the
  rest; on a laptop SysRq is the Print Screen key, so Alt+PrtScr and then R, E, I, S, U, B, a
  second apart. R alone takes the keyboard back from the compositor and may already make
  Ctrl+Alt+F3 work. S writes the journal out, which the power key does not.

## What it is not

One driver-recovered GPU hang is not failing hardware;
[the hardware checks](../guides/decide_whether_a_linux_freeze_is_failing_hardware.md) exist for
the case where it might be. KWin is meant to survive a context reset, so this is a bug somewhere
between Plasma, Mesa and i915. Going back to X11 to tell those apart is not available, since
Plasma 6.8 no longer ships an X11 session. Running the GPU on the newer `xe` driver instead is the
remaining way to take i915 out of the picture:
[Move an Alder Lake GPU from i915 to xe](../guides/move_an_alder_lake_gpu_from_i915_to_xe.md).
On this machine that made things worse:
[the xe driver froze the whole machine where i915 froze only Plasma](20261210_the_xe_driver_freezes_the_whole_machine_where_i915_froze_only_plasma.md).
