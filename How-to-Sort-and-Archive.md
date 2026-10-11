# How to Sort and Archive

Takes an extracted disc folder and turns it into one keepers folder, a zip archive, and an inventory of the loot. Uses `scripts/rescue-cd.sh`. **Nothing is ever deleted** — you trash the junk yourself in Finder after reviewing it.

## The safe way (dry run first)

```bash
# Dry run — prints what WOULD move, moves nothing:
scripts/rescue-cd.sh --src "~/Desktop/My Disc" --name "My-Disc"
# For real, with a full unmodified clone kept alongside:
scripts/rescue-cd.sh --src "~/Desktop/My Disc" --name "My-Disc" --go --clone
```

Without `--go`, the script only ever reports. `--clone` first copies the whole extract untouched into `full-extract/`, then sorts — belt and suspenders.

## Useful flags

- `--convert-pict` — side-by-side PICT/PCT → PNG via `sips`
- `--extract-sit` — unpack `.sit`/`.sitx` with `unar` (if installed)
- `--keep LIST` / `--junk LIST` — extra keep/junk names, comma-separated, without editing the script
- `--manifest` — writes `keepers.manifest.json` (on by default with `--go`)
- `--no-heuristics` — disable the recursive content heuristics
- `--outdir DIR` — output base (default `~/Desktop/CD-Archive`)

## Batch mode

A whole folder of extracts, one command — with a timestamped summary at the end:

```bash
scripts/batch-rescue.sh --only 'Starmax*' --clone --convert-pict ~/Desktop/
```

`--only` takes a glob; all the rescue flags pass through. Skips anything already inside `CD-Archive`. Summary: `~/Desktop/CD-Archive/batch-summary-YYYYMMDD-HHMMSS.txt`.

## Tuning it for your disc

The built-in classification lists are disc-specific:

- keeps — folders worth keeping (fonts, icon sets, project folders)
- junk — Finder caches, prefs, dead OS parts (`Desktop DB`, `Extensions`, …)
- review — unknowns you want to eyeball

**Anything at the top level that isn't listed falls into `_review/`** — the safe default. For a new disc, the practical move is: run the dry run, see what landed in `_review`, then pass the obvious winners via `--keep` and re-run. (The old `keep_names`/`junk_names`/`review_names` variables still work if you edit the script directly.)

## What you get

In `~/Desktop/CD-Archive/<disc-name>/`:

| Folder / file | What it is |
|---|---|
| `full-extract/` | Unmodified copy of the source (only with `--clone`) |
| `keepers/` | Fonts, icons, docs, images — the good stuff, one folder |
| `_junk/` | Finder caches, prefs, dead OS parts — trash this yourself after reviewing |
| `_review/` | Unknowns for you to eyeball |
| `<disc>-keepers.zip` | The archive |
| `loot-report.md` / `loot-report.json` | Every font, Quark doc, image, and possible email listed (Markdown + JSON) |
| `keepers.manifest.json` | Machine-readable manifest (with `--go`) |
| `rescue.log` | Full run log |

The loot report also ends with a **modernize checklist**: font suitcases → TTF, `.QXD` → InDesign, `.PICT` → PNG. See [[Opening Rescued Files]].

## Rules the script follows

- Dry run is the default; `--go` is the only way anything moves.
- Moves, never copies, never deletes. If a destination already has the item, it's skipped, not overwritten.
- Re-running is safe: existing archives and already-moved items are skipped.

Next: [[Opening Rescued Files]] · [[Troubleshooting]]
