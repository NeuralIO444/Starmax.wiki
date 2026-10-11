# Troubleshooting

Every failure mode hit while rescuing the 1998–1999 stack, and the fix.

## "No HFS CD found"

The rip script prints this when it can't find an `Apple_HFS` slice. Check:

1. The disc is actually inserted and the drive light is on.
2. You clicked **Ignore** (not Initialize, not Eject) when macOS asked.
3. It's actually an HFS disc — a plain ISO-9660 CD mounts in Finder by itself and doesn't need Starmax at all.

## Drive says "No Media Inserted" with a disc in it

**Test a known-good disc first** before declaring the CD dead — and **try the other drive**. One disc in the stack showed no media on the LG drive but imaged fine on the GP60NB60 (both slices). Aged 1990s CDs are picky about hardware; the disc is guilty only after two drives say so.

## The rip "succeeds" but the ISO is stale

An early run imaged nothing and then extracted the *previous* disc's ISO as if it were new. Always verify (see [[How to Rip a CD]]):

```bash
ls -lh ~/cd-archive/          # timestamp should be just now
```

If the timestamp isn't fresh, re-run — don't trust the extract.

## Extracted files are all 0 bytes

You probably used **hfsutils** instead of `impluse-hfs`. On Apple Silicon, hfsutils reads names fine but reports every fork size as 0 — the files come out empty. Use the rip script (it uses `impluse-hfs`).

To tell tool failure apart from a genuinely empty file on the disc: `impluse-hfs list <image.iso>` shows real fork sizes.

## Whole-volume extract dies partway

One file with an **empty filename** on the disc can't exist on APFS, and it kills the batch. The rip script detects this and automatically falls back to folder-by-folder extraction, then lists the items that need manual attention. Just re-run — you don't need to do anything special.

## `dupFNErr (-48)`

Two files whose names differ only in ways APFS normalizes (letter case, odd MacRoman characters) can't coexist in one folder. Extract the siblings individually with `impluse-hfs extract`.

## macOS asks to Initialize the disc

Click **Ignore**. Always. Initializing would destroy the HFS volume you're trying to rescue.

## A file is 0 bytes and `impluse-hfs list` agrees

That's a failed 1999 burn, not a tool problem. It's just gone.
