---
type: Finding
title: A gapless audio CD fails at the first track boundary under cdrecord
description: Forcing SAO in K3b against a Pioneer BDR-XD05 kills the write with a SCSI
  communication time-out at the first zero-length pregap; cdrdao hangs under the same project,
  and cdrskin with sao_pregap=0 is what burns the disc.
tags:
- finding
- linux
- optical-drive
- cd
- audio
- gapless
- cdrecord
- cdrdao
- cdrskin
- k3b
- usb
status: stable
stale_after: '2027-06-10'
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-10T00:25:00Z'
---
A burn that dies at the boundary between the first and second track, after the first track has
written cleanly, is the drive stalling on a zero-length pregap under cdrecord's SAO mode. The
album finishes in one pass on the same drive once cdrskin is asked for the same pregaps.

Observed with K3b 26.8.3 on Manjaro, kernel 6.18.63-3, against
[the Pioneer BD-RW BDR-XD05](../hardware/pioneer_bd_rw_bdr_xd05.md) with cdrecord 3.2a09,
cdrdao 1.2.6 and cdrskin 1.5.8.

## Symptom

The first track completes, the next begins, and the write stops there:

```text
Track 01: Total bytes read/written: 61747056/61747056 (26253 sectors).
Starting new track at sector: 26253
Track 02:    0 of   67 MB written.
cdrecord: Input/output error. write_g1: scsi sendcmd: no error
CDB:  2A 00 00 00 66 8D 00 00 1B 00
status: 0x2 (CHECK CONDITION)
Sense Key: 0x4 Hardware Error, Segment 0
Sense Code: 0x08 Qual 0x01 (logical unit communication time-out)
cmd finished after 5.895s timeout 200s
cdrecord: A write error occured.
write track data: error after 0 bytes
```

Fixating then fails as well, on a medium that is already unrecoverable:

```text
Writing  time:   70.571s (00:01:10.571)
Fixating...
Sense Key: 0x3 Medium Error, Segment 0
Sense Code: 0x0C Qual 0x00 (write error)
Trouble flushing the cache
```

The tell is in the track list above the write. Every track after the first carries a zero
pregap:

```text
Track 01: audio   58 MB (05:50.04) no preemp swab copy
Track 02: audio   67 MB (06:41.22) no preemp swab copy pregapsize:   0
Track 03: audio   60 MB (05:57.72) no preemp swab copy pregapsize:   0
```

A five-second logical unit time-out at the exact sector where the first zero pregap falls is
the drive, not the data. The command was:

```text
/usr/bin/cdrecord -v gracetime=2 dev=/dev/sr0 speed=16 -sao driveropts=burnfree \
  textfile=/tmp/k3b.TfGELy -useinfo -audio /tmp/felix_tmp/k3b_audio_0_01.inf ...
```

## What it turned out to be

Zero-length pregaps written in SAO. K3b already knows this class of failure: its own source
notes that many writers produce coasters in DAO when a CD carries pregaps of length zero, and
its automatic mode deliberately drops to RAW in that case. Forcing DAO to get gapless joins
bypasses that safeguard, and on this drive the bypass is fatal.

The same project also refuses to burn through the other two tools, for reasons that would each
look like a different fault:

- **cdrdao hangs, indefinitely, with no I/O.** K3b launches it with `--remote <fd>` and reads
  progress from a socket pair. cdrdao 1.2.6 never completes that handshake here: the process
  sleeps, its second thread blocks on a pipe, and it writes zero bytes to `/dev/sr0`. Nothing
  in the K3b interface disables the progress socket, so there is no setting that avoids it.
- **Simulation is impossible.** Both `cdrdao --simulate` and `cdrskin -dummy` return
  `No suitable media detected` on this drive, so a rehearsal of either command costs a disc.
- **`sao_pregap=off` is rejected.** cdrskin 1.5.8 refuses the spelling the man page implies
  (`sao_pregap must be "off" or a number >= 0`) and accepts `sao_pregap=0`, which means the
  same thing.

## The way past it

cdrskin, with the pregap set explicitly to zero:

```sh
cdrskin -v dev=/dev/sr0 speed=8 -sao sao_pregap=0 -audio /tmp/cdaudio/*.wav
```

That wrote all eleven tracks in one pass, with contiguous start addresses between tracks and a
clean optical read afterwards. The steps and the verification are in
[Write a gapless audio CD with cdrskin](../guides/write_a_gapless_audio_cd_with_cdrskin.md).

## What to check before blaming the drive

The failure above is specific to zero pregaps under cdrecord. A burn that fails with normal
two-second pregaps, on any tool, is a different problem: suspect the USB link or the media, and
test with a data disc before replacing the writer.

Searching for `write_g1`, `logical unit communication time-out`, `pregapsize: 0`, `sao_pregap`
or `cdrdao --remote` finds this page again.
