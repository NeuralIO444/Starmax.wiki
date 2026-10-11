# Starmax

One-button rescue pipeline for **OS 9-era HFS CDs** on a modern Mac. macOS dropped HFS (not HFS+) in Catalina, so Finder shows these discs as "Uninitialized" — that's expected, not damage. Starmax images the disc, pulls every file out, sorts the loot, and archives it.

## The pipeline, in three steps

1. **Rip** — image the disc to a bit-perfect `.iso` (`scripts/rip-old-mac-cd.sh`)
2. **Extract** — pull every file out of the HFS volume (same script, via `impluse-hfs`)
3. **Sort & archive** — one keepers folder, junk quarantined, keepers zipped, loot inventoried (`scripts/rescue-cd.sh`)

## Quick start

```bash
# 1. Insert the CD, click "Ignore" if macOS asks (never Initialize).
# 2. Rip + extract:
scripts/rip-old-mac-cd.sh "My CD Name"
# 3. Sort into keepers — dry run first, then for real:
scripts/rescue-cd.sh
scripts/rescue-cd.sh --go
```

## Wiki pages

- [[How to Rip a CD]] — hardware, one-time setup, the rip walkthrough, verifying your image
- [[How to Sort and Archive]] — `rescue-cd.sh`, dry runs, tuning it for your disc
- [[Opening Rescued Files]] — Quark, StuffIt, font suitcases, PICT
- [[Troubleshooting]] — every failure mode hit so far, and the fix

## Proven on

- **Starmax.CD.22** (1999) — QuarkXPress-era design disc, ~2,600 files recovered to a keepers archive
- **Starmax 4** (1998) — backup CD, full rip + extract + sort
- Side recoveries: a 1998 Netscape bookmarks file (347 links) and the CreamSoda freeware font collection (20 fonts → modern TTF)

## Status

Works on Apple Silicon (Mac Studio) with a USB optical drive. The rip script is lightly tested — **always verify your ISO** (timestamp + size) before ejecting the disc; see [[How to Rip a CD]]. Roadmap: one-button Mac app, `ddrescue` for scratched discs, automatic volume-name detection, PICT → PNG conversion.

## License

MIT. Repo: https://github.com/NeuralIO444/Starmax
