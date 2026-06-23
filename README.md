# Market Madness for TI-99/4A

`Market Madness` is a TI-99/4A Extended BASIC stock-trading game published
in Home Computer Magazine, September 1984. It requires the TI Extended BASIC
cartridge; it will not run in the console's built-in TI BASIC.

This repository contains a preservation transcription from the magazine
listing, scans of the source pages, and a lightly patched version tested on
real TI-99/4A hardware.

The goal is historical preservation and family nostalgia: this was one of the
first larger BASIC programs I typed in as a child, and my family played it
together.

## Files

| Path | Purpose |
| --- | --- |
| `market_madness_ti99_4a.bas` | Faithful cleaned transcription from the scan. |
| `market_madness_ti99_4a_patched.bas` | Same program with small bug and compatibility fixes. |
| `TRANSCRIPTION_NOTES.md` | Static checks, known fixes, and low-confidence transcription areas. |
| `scans/` | Original magazine listing pages used for transcription. |
| `tools/check_basic.py` | Static checker for the line-numbered BASIC files. |
| `tools/check_xdt99.sh` | Optional strict tokenization check using `xbas99`. |

## Running

Use a TI-99/4A with the TI Extended BASIC cartridge plugged in, or a
compatible emulator configured with the TI Extended BASIC cartridge. Load
either BASIC listing and run it normally.

For gameplay, use `market_madness_ti99_4a_patched.bas`. Use
`market_madness_ti99_4a.bas` when you want the transcription closest to the
published listing.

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

Run the static checker after editing either BASIC file:

```sh
python3 tools/check_basic.py
```

The checker verifies line ordering, duplicate line numbers, balanced quotes,
internal line-number references, and `FOR`/`NEXT` balance.

For a stronger TI-specific check, install or clone
[`xdt99`](https://github.com/endlos99/xdt99) and run:

```sh
XBAS99=/path/to/xdt99/xbas99.py tools/check_xdt99.sh
```

That check asks `xbas99` to encode both listings in strict mode.

## Copyright

The original program and magazine scans remain the property of their original
rightsholders. This repository is a preservation transcription and does not
grant a new license to the original published material.
