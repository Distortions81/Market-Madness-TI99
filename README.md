# Market Madness for TI-99/4A

`Market Madness` is a TI-99/4A Extended BASIC stock-trading game published
in Home Computer Magazine, September 1984. It requires the TI Extended BASIC
cartridge; it will not run in the console's built-in TI BASIC.

This repository contains a preservation transcription from the magazine
listing, scans of the source pages, a separately preserved machine-readable
disk variant, and a lightly patched gameplay version. The earlier patched
version was tested on real TI-99/4A hardware; the disk-derived refinements
have been tokenization-checked but not yet hardware-tested.

The goal is historical preservation and family nostalgia: this was one of the
first larger BASIC programs I typed in as a child, and my family played it
together.

## Files

| Path | Purpose |
| --- | --- |
| `market_madness_ti99_4a.bas` | Faithful cleaned transcription from the scan. |
| `market_madness_ti99_4a_patched.bas` | Gameplay version with bug fixes and small disk-derived layout corrections. |
| `market_madness_ti99_4a_disk.bas` | Decoded `MARKTMAD_X` from the archived Vol. 4 No. 4 disk; not patched. |
| `TRANSCRIPTION_NOTES.md` | Static checks, known fixes, and low-confidence transcription areas. |
| `scans/` | Original magazine listing pages used for transcription. |
| `DISK_VARIANT.md` | Archive source, checksums, and comparison with the printed-listing transcription. |

## Running

Use a TI-99/4A with the TI Extended BASIC cartridge plugged in, or a
compatible emulator configured with the TI Extended BASIC cartridge. Load
a BASIC listing and run it normally.

For gameplay, use `market_madness_ti99_4a_patched.bas`. Use
`market_madness_ti99_4a.bas` when you want the transcription closest to the
published listing. Use `market_madness_ti99_4a_disk.bas` to examine the
separately recovered disk version.

## Known Fixes

The patched version:

- Fixes week-count validation so 10-19 week games work.
- Fixes empty-input crash in week-count entry.
- Restores TI Extended BASIC syntax requiring `DISPLAY AT(...):USING`.
- Rejects stock-for-stock trades into bankrupt target stocks.
- Clamps negative bank offers to zero.
- Corrects the future-loan interest calculator to match displayed weeks
  remaining.
- Handles endgame winner selection when every player loses money.

## Validation

Install or clone [xdt99](https://github.com/endlos99/xdt99) and use its strict
TI Extended BASIC tokenizer on all three source files:

```sh
for f in market_madness_ti99_4a*.bas; do
  python3 /path/to/xdt99/xbas99.py -s -c "$f" -o "/tmp/${f%.bas}.bin"
done
```

Tokenization is a static check, not an emulator or physical gameplay test.
