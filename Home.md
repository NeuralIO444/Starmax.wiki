# Starmax

One-button rescue pipeline for **OS 9-era HFS CDs** on a modern Mac. macOS dropped HFS (not HFS+) in Catalina, so Finder shows these discs as "Uninitialized" — that's expected, not damage. Starmax images the disc, pulls every file out, sorts the loot, and archives it.

## The pipeline, in three steps

1. **Rip** — image the disc to a bit-perfect `.iso` (`scripts/rip-old-mac-cd.sh`)
2. **Extract** — pull every file out of the HFS volume (same script, via `impluse-hfs`)
3. **Sort & archive** — one keepers folder, junk quarantined, keepers zipped, loot inventoried (`scripts/rescue-cd.sh`)

## Quick start

Easiest path: the [[TUI Wizard|TUI-Wizard]] — one guided session (on the `tui-wizard` branch):

```bash
git checkout tui-wizard
python3 scripts/starmax-wizard.py
```

Or run the scripts by hand:

```bash
# 1. Insert the CD, click "Ignore" if macOS asks (never Initialize).
# 2. Rip + extract (use --device when unsure):
scripts/rip-old-mac-cd.sh "My CD Name"
# 3. Sort into keepers — dry run first, then for real:
scripts/rescue-cd.sh --src "~/Desktop/My CD Name" --name "My-CD" --go --clone
# Batch a whole folder of extracts:
scripts/batch-rescue.sh --only 'Starmax*' --clone --convert-pict ~/Desktop/
```

## Wiki pages

- [[How to Rip a CD]] — hardware, one-time setup, the rip walkthrough, verifying your image
- [[How to Sort and Archive]] — `rescue-cd.sh`, dry runs, tuning it for your disc
- [[Opening Rescued Files]] — Quark, StuffIt, font suitcases, PICT
- [[Troubleshooting]] — every failure mode hit so far, and the fix

## Proven on

- **Starmax.CD.22** (1999) — QuarkXPress-era design disc, ~2,600 files recovered to a keepers archive
- **Starmax 4** (1998) — backup CD, full rip + extract + sort
- **Starmax 1** — both slices imaged, extracted, and sorted (needed the GP60 drive below)
- Side recoveries: a 1998 Netscape bookmarks file (347 links) and the CreamSoda freeware font collection (20 fonts → modern TTF)

## Status

Phase 1 (rip) + Phase 2 (rescue) + Phase 3 (clone mode, batch rescue, PICT conversion, harden audit) are on `main`; Mac app skeleton is on `mac-app-skeleton`. Works on Apple Silicon (Mac Studio). Preferred drive is now the HL-DT-ST DVDRAM **GP60NB60** — more reliable on aged 1990s CDs than the LG WH16NS40. **Always verify your ISO** (timestamp + size) before ejecting the disc; see [[How to Rip a CD]].

## License

MIT. Repo: https://github.com/NeuralIO444/Starmax
