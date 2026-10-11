# How to Sort and Archive

Takes an extracted disc folder and turns it into one keepers folder, a zip archive, and an inventory of the loot. Uses `scripts/rescue-cd.sh`. **Nothing is ever deleted** — you trash the junk yourself in Finder after reviewing it.

## The safe way (dry run first)

```bash
# Dry run on the default disc — prints what WOULD move, moves nothing:
scripts/rescue-cd.sh
# For real:
scripts/rescue-cd.sh --go
```

`--go` works in any argument position. Without it, the script only ever reports.

## Any disc, not just the default

```bash
scripts/rescue-cd.sh "/path/to/disc/extract" "My-Disc-Name" --go
```

The default source/name are tuned for one specific 1998 backup disc — for any other disc, pass both arguments.

## Tuning it for your disc

The classification lists at the top of the script are disc-specific:

- `keep_names` — folders worth keeping (fonts, icon sets, project folders)
- `junk_names` — Finder caches, prefs, dead OS parts (`Desktop DB`, `Extensions`, …)
- `review_names` — unknowns you want to eyeball

**Anything at the top level that isn't listed falls into `_review/`** — the safe default. For a new disc, the practical move is: run the dry run, see what landed in `_review`, then add the obvious winners to `keep_names` and re-run.

## What you get

In `~/Desktop/CD-Archive/<disc-name>/`:

| Folder / file | What it is |
|---|---|
| `keepers/` | Fonts, icons, docs, images — the good stuff, one folder |
| `_junk/` | Finder caches, prefs, dead OS parts — trash this yourself after reviewing |
| `_review/` | Unknowns for you to eyeball |
| `<disc>-keepers.zip` | The archive |
| `loot-report.txt` | Every font, Quark doc, image, and possible email listed |

`loot-report.txt` also ends with a **modernize checklist**: font suitcases → TTF, `.QXD` → InDesign, `.PICT` → PNG. See [[Opening Rescued Files]].

## Rules the script follows

- Dry run is the default; `--go` is the only way anything moves.
- Moves, never copies, never deletes. If a destination already has the item, it's skipped, not overwritten.
- Re-running is safe: existing archives and already-moved items are skipped.

Next: [[Opening Rescued Files]] · [[Troubleshooting]]
