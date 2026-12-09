---
type: Device
title: Pioneer BD-RW BDR-XD05
description: An external USB optical drive that reports as BD-XD07 over USB and BDR-XD05 over
  SCSI, writes CD-R through BD-RE, exposes fewer write modes to cdrskin than to cdrecord, and
  refuses both simulation modes.
tags:
- hardware
- usb
- optical-drive
- cd
- dvd
- blu-ray
- audio
- linux
- pioneer
status: stable
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-10T00:25:00Z'
---
An external optical drive on USB, attached with `usb-storage` and driven through the `sr`
device node. It reads and writes CD, DVD and Blu-ray media, and it is the writer used here for
audio CDs. It presents a different name on USB than over SCSI, which matters as soon as a tool
has to be pointed at it.

| | |
| --- | --- |
| Vendor | Pioneer |
| Name over USB | `BD-XD07`, USB ID `08e4:017a` |
| Name over SCSI | `BD-RW BDR-XD05` |
| Firmware | `3.01` |
| Bus | USB 3, a 5 Gbps link on a 10 Gbps root hub |
| Device node | `/dev/sr0`, `sr` over `usb-storage`, SCSI generic for MMC commands |
| Drive type as probed | `scsi3-mmc drive: 62x/62x writer dvd-ram cd/rw xa/form2 cdda tray` |
| Media | CD-R, CD-RW, CD-ROM, DVD-ROM, DVD-R, DVD-RW, DVD-R DL, DVD+R, DVD+RW, DVD+R DL, BD-ROM, BD-R, BD-RE |
| 1T speed range | 4x to 24x, read off the ATIP of a Mitsubishi CD-R |
| Read through | Manjaro Linux, kernel 6.18.63-3, K3b 26.8.3, cdrecord 3.2a09, cdrdao 1.2.6, cdrskin 1.5.8 |

## The two names

`lsusb` reports `Pioneer Corp. BD-XD07 BD/DVD/CD Writer`, whilst every tool that writes to it
reports `BD-RW BDR-XD05` from the SCSI INQUIRY response, at firmware `3.01`. A rule or a note
that matches on the USB name will not find what the burning tools call the same drive, and
searching for either catches only half of the discussion of this model.

## cdrskin sees fewer write modes than cdrecord

The drive's own capability list is long. As cdrecord prints it:

```text
[SAO, TAO, RAW, SAO/R96P, SAO/R96R, RAW/R16, RAW/R96P, RAW/R96R, Restricted Overwrite,
Layer Jump, Random Recording, Sequential Recording, Sequential Recording + POW]
```

libburn, and so cdrskin, reports only what it will actually drive:

```text
Supported modes: TAO SAO
```

The gap is not cosmetic. K3b's automatic mode falls back to RAW for an audio project whose
tracks carry zero-length pregaps, and that fallback is unavailable when cdrskin is the writing
application. What happened when the fallback was bypassed is in
[A gapless audio CD fails at the first track boundary under cdrecord](../findings/20261210_a_gapless_audio_cd_fails_at_the_first_track_boundary_under_cdrecord.md).

## It cannot simulate

Both rehearsals are refused on this hardware, with no media involved in the answer:

```text
$ cdrskin -dummy dev=/dev/sr0 -sao sao_pregap=0 -audio track.wav
cdrskin: FATAL : No suitable media detected
```

```text
$ cdrdao write --device /dev/sr0 --simulate ...
cdrdao: returned unknown error code 1
```

Every burn is therefore a real burn. A CD-R is a single attempt, and there is no way to find
out whether a command line is accepted without spending a disc.

## It writes CD audio below the requested speed

A request for 8x on a Mitsubishi CD-R averaged about 4x across eleven tracks, which matches the
4x floor in that disc's ATIP. The write itself was clean: the cdrskin fifo never emptied and
the smallest drive buffer reading was 89 percent. The speed is the drive's choice, not a limit
worth fighting.

## What has cost time here

- [A gapless audio CD fails at the first track boundary under cdrecord](../findings/20261210_a_gapless_audio_cd_fails_at_the_first_track_boundary_under_cdrecord.md), where a forced SAO burn died at the first zero-length pregap and took cdrdao down with it
- [Write a gapless audio CD with cdrskin](../guides/write_a_gapless_audio_cd_with_cdrskin.md), the procedure that writes this drive's audio discs

Searching for `BDR-XD05`, `BD-XD07`, `08e4:017a`, `sao_pregap` or `gapless` finds this page again.
