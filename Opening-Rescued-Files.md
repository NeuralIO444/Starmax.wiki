# Opening Rescued Files

What to do with 1998's file formats once they're on your modern Mac.

## QuarkXPress layouts (`.qxd`)

- **QuarkXPress 3.x / 4.x**: InDesign opens them directly — File → Open, then save as `.indd`.
- **Quark 5+**: needs Markzware Q2ID (paid converter).
- Layouts reference fonts that may not exist anymore — expect missing-font warnings and re-link with whatever you've converted (below).

## StuffIt archives (`.sit`)

- **The Unarchiver** (free, Mac App Store) handles most of them.
- Command line: `unar` (`brew install unar`).
- The classic failure is StuffIt 5+ archives — if one won't open, try a different version of The Unarchiver before giving up.

## Classic Mac font suitcases

The 90s freeware-font dance, proven on the 1998 CreamSoda collection (20 fonts → modern TTF):

1. Extract the `POST` resources from the suitcase.
2. Reassemble to PFB.
3. Convert with **FontForge** → TTF.

Suitcase bitmap fonts (`.bmap`) are bitmap-only — fine for reference, not for modern typesetting.

## Images

- Old Photoshop/Illustrator files generally open in modern Adobe apps.
- **PICT** (`.pict`, `.pct`): macOS no longer opens these natively. Conversion to PNG is on the Starmax roadmap; until then, an old Mac emulator or GraphicConverter can do it.

## Text and documents

`.txt`, `.rtf`, `.doc`, `.pdf`, `.html` from the era mostly open fine. Classic MacRoman text files may show odd characters for smart quotes and bullets — open as Western (Mac OS Roman) encoding if your editor offers it.
