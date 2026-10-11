# TUI Wizard (recommended method)

`scripts/starmax-wizard.py` is the guided way to rescue a disc — one interactive session that drives the rip and the rescue with sensible toggles, instead of running each script by hand. **It lives on the `tui-wizard` branch** (not merged to `main` yet).

## Start it

```bash
git fetch origin
git checkout tui-wizard
pip3 install rich   # optional — without it, you get plain text prompts
python3 scripts/starmax-wizard.py
```

(If that checkout has uncommitted changes, `git stash` first or run the wizard from a separate worktree.)

## What it does

1. Detects your optical drives and lets you pick one
2. Asks for the archive name
3. Walks you through 8 yes/no options (below)
4. Shows a summary of exactly what it's about to run, asks for confirmation
5. Rips with `rip-old-mac-cd.sh --device …`, then rescues with `rescue-cd.sh` and your chosen flags
6. Ends with a colored success/failure panel: keepers file count, modern export status, previews, fonts catalogued

## The options

| Option | What it does | Default |
|---|---|---|
| Rip / image first | Images the disc to `.iso` + extracts to Desktop | on |
| Sanitize filenames | Replaces `:`, `/`, special chars, and overlong names with safe `_` versions | on |
| Modern export | Sorts clean copies into `modern/fonts`, `modern/images`, `modern/qxd`, `modern/other` | on |
| Soft-convert icons | Strips OS 9 custom icons so Finder shows modern defaults | on |
| Quick-view previews | PICT → PNG and `.mov` poster frames in `modern/previews` for easy browsing | on |
| Convert fonts | Copies suitcases/`.dfont` into `modern/fonts`, attempts conversion if tools exist | off |
| Checksum verification | SHA-256 every keepers file (slower, stronger integrity) | off |
| Notify when done | macOS notification on completion | on |

Your choices are remembered in `~/.starmax-wizard.json` and offered as defaults next time.

## Notes

- The wizard passes through to the same scripts documented in [[How to Rip a CD]] and [[How to Sort and Archive]] — it's a front-end, not a separate pipeline. Everything those pages say about verification and failure modes still applies.
- Some wizard flags (`--sanitize`, `--export-modern`, `--strip-icons`, `--quick-view`, `--convert-fonts`, `--verify`, `--notify`) exist on the `tui-wizard` branch's `rescue-cd.sh`, which is ahead of `main`.
- Ctrl-C at any prompt aborts cleanly.
