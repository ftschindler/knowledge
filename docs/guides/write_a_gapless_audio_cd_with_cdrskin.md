---
type: Guide
title: Write a gapless audio CD with cdrskin
description: Decode the tracks to WAV, check the medium, burn with cdrskin in SAO with a zero
  pregap, then prove it with a TOC read and an optical read, on a drive that cannot simulate.
tags:
- guide
- linux
- optical-drive
- cd
- audio
- gapless
- cdrskin
- usb
status: stable
stale_after: '2027-06-10'
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-10T00:25:00Z'
---
**Versions**: cdrskin 1.5.8, flac 1.5.0 and cdparanoia 10.2, on Manjaro with kernel 6.18.63-3,
December 2026, against [the Pioneer BD-RW BDR-XD05](../hardware/pioneer_bd_rw_bdr_xd05.md).

A gapless audio CD has each track begin exactly where the previous one ends, with no inserted
silence. On the CD that is a pregap of zero sectors. cdrskin writes that directly, in one pass,
and is the tool that does it on this drive. K3b and cdrecord do not, for the reasons in
[A gapless audio CD fails at the first track boundary under cdrecord](../findings/20261210_a_gapless_audio_cd_fails_at_the_first_track_boundary_under_cdrecord.md).

This drive cannot simulate, so a CD-R is one attempt. A CD-RW first costs a few minutes and
saves the write-once disc if anything about the command is wrong.

## 1. Decode the tracks to WAV

cdrskin reads WAV and raw audio, not FLAC. Decode each track to its own file, numbered in the
order they should appear:

```sh
set -euo pipefail
src="$HOME/Music/album"
dst=/tmp/cdaudio; mkdir -p "$dst"
i=0
for f in "$src"/*.flac; do
  i=$((i+1))
  flac -d -s -o "$dst/$(printf '%02d' "$i").wav" -- "$f"
done
```

The order is the glob's order. If the filenames do not sort into track order, name the outputs
explicitly rather than trusting it.

**This step is silent when skipped.** Audio has to be 16-bit stereo at 44.1 kHz to go on a CD
unchanged. Check before burning, because cdrskin will not tell you it is wrong:

```sh
for f in "$src"/*.flac; do metaflac --show-bps --show-sample-rate --show-channels "$f"; done
```

Every line should read `16`, `44100`, `2`. Anything else needs resampling, which is a different
job and loses data if done carelessly.

## 2. Check the medium

```sh
cdrskin dev=/dev/sr0 -minfo
```

Read two lines: `Mounted media type` for what is in the drive, and `disk status` for whether it
is `empty`. A `CD-RW` can be reused after a failed attempt; a `CD-R` cannot, and this is the
last point at which that matters.

## 3. Burn

```sh
cdrskin -v dev=/dev/sr0 speed=8 -sao sao_pregap=0 -audio /tmp/cdaudio/*.wav
```

Three parts of that line are load-bearing:

- `-sao` writes the whole disc in one pass. Gapless joins depend on it.
- `sao_pregap=0` puts a zero-sector pregap in front of each track after the first. Without it
  cdrskin inserts the usual two seconds of silence. On 1.5.8 the man page's `sao_pregap=off`
  spelling is rejected; `=0` is the one accepted.
- The first track keeps a 150-sector lead-in pregap whatever this setting says. That one is
  part of the CD standard and is not audible, so it is correct rather than a gap to remove.

`speed=8` is a request. This drive may choose a lower speed, and that is fine. Expect roughly
four times realtime, so an hour of audio takes about fifteen minutes.

## 4. Verify the disc

Success and a readable disc are different claims. Check both, because a burnt disc that
verifies as written can still be unreadable.

The table of contents, which should list every track once, closed:

```sh
cdrskin dev=/dev/sr0 -toc
```

The track start addresses are the proof of gapless. Each track's `lba` should equal the previous
track's `lba` plus its length, with no extra sectors between them.

The optical read, which is the real test:

```sh
cdparanoia -Q
```

It prints the track table and any read errors. No error means the drive can read back what it
wrote. To re-read the audio itself rather than the table, `cdparanoia -B "1-"` rips every track
and reports the first sector it cannot get cleanly.

**An audio CD has no filesystem.** It will not mount, and a file manager shows it as empty. That
is the format working, not a failure. The TOC and the rip are what to trust.

## What not to try on this drive

- **No `-dummy` and no `--simulate`.** Both fail here before touching a disc.
- **No cdrdao from K3b.** It hangs on the progress socket, with no error and no way to disable it
  in the interface.
- **No cdrecord in forced SAO with zero pregaps.** That is the failure this guide exists to
  avoid, and it costs a CD-R each time.
