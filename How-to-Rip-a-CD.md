# How to Rip a CD

Turns an OS 9-era HFS CD into a permanent `.iso` archive plus an extracted folder of its files. Uses `scripts/rip-old-mac-cd.sh`.

## What you need

- **A USB CD/DVD drive.** Preferred: HL-DT-ST DVDRAM **GP60NB60** (rev LI02) — more reliable on aged 1990s CDs. Secondary: LG `HL-DT-ST BD-RE WH16NS40` (firmware 1.02). Tested on a Mac Studio (Apple Silicon). Skip Apple's SuperDrive.
- **`impluse-hfs`**, built once:
  ```bash
  git clone https://github.com/boredzo/impluse-hfs.git ~/impluse-hfs
  cd ~/impluse-hfs
  xcodebuild -project impluse-hfs.xcodeproj -scheme impluse-hfs \
    -configuration Release build MACOSX_DEPLOYMENT_TARGET=12.0
  sudo cp <DerivedData>/Build/Products/Release/impluse-hfs /usr/local/bin/
  ```
  (Find the built binary under `~/impluse-hfs/DerivedData/.../Build/Products/Release/`.)

## Walkthrough

1. **Insert the disc.** If macOS asks what to do with it, click **Ignore** — never Initialize.
2. **Run the rip script**, giving the disc a name:
   ```bash
   scripts/rip-old-mac-cd.sh "My CD Name"
   # or, when auto-detect is ambiguous:
   scripts/rip-old-mac-cd.sh "My CD Name" --device /dev/disk4s1s2 --slow
   ```
   The name is optional; without one it's auto-read from the volume (or `OldMacCD-<timestamp>`). **Names must be unique** — the script refuses to overwrite an existing ISO.
3. **What it does:**
   - Finds the `Apple_HFS` slice on the disc (auto-detect is fragile — prefer `--device /dev/diskXsY` when multiple slices or drives appear)
   - Images that slice with **ddrescue** to `~/cd-archive/<name>.iso` — **this is the permanent archive, keep it** (`--slow` adds retries for badly aged discs)
   - Extracts everything to `~/Desktop/<name>/` with `impluse-hfs`
   - If one bad file kills the whole-volume extract, it automatically falls back to folder-by-folder and tells you which items need manual attention
   - Ejects the disc when done
4. **Verify your rip before you file the disc away.** This bit matters — an earlier run once re-imaged nothing and happily extracted the *previous* disc's ISO:
   ```bash
   ls -lh ~/cd-archive/          # fresh timestamp, plausible size (~500–700 MB for a full CD)
   impluse-hfs list ~/cd-archive/"My CD Name.iso" | head   # volume name looks right
   ```
   If the timestamp isn't from just now, **do not trust the extract** — re-run.

## Why not the obvious tools

- **Finder / Disk Utility**: can't read HFS since Catalina. "Uninitialized" is normal.
- **hfsutils** (`brew install hfsutils`): reads file *names* fine on Apple Silicon but reports all fork sizes as 0 — every extracted file comes out **empty**. Don't trust it here.
- **Image the slice, not the whole disc**: the script finds the `Apple_HFS` identifier (e.g. `disk4s1s2`) and images that. Imaging the whole `/dev/disk4` also works, but the nested partition map confuses some tools.

## Known limitations

- **Scratched discs**: imaging uses `ddrescue` with retries now; `--slow` is more conservative still. A disc that won't image cleanly after that is a job for patience, not software.
- **Empty filenames** on the disc can't exist on APFS; one kills a whole-volume extract (the script's folder-by-folder fallback handles it).
- **Duplicate names** differing only in ways APFS normalizes (case, odd MacRoman characters) → `dupFNErr (-48)`. Extract the siblings individually.
- A file genuinely **0 bytes on the disc** (a failed 1999 burn) is just gone. `impluse-hfs list` shows real fork sizes, so you can tell these apart from tool failures.

Next: [[How to Sort and Archive]].
