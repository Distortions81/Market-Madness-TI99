# Archived disk version

Source: [WHTech 99ER4-4.DSK](https://ftp.whtech.com/magazines/99er/disks/99ER4-4.DSK),
a PC99 track dump catalogued as Vol. 4 No. 4. The disk volume is
`99ER:V4#4`; its `MARKTMAD_X` program has an 8,913-byte payload that identifies
itself as STOCK MARKET, Brian Lee and HCM staff, version 4.4.1, TI Extended
BASIC. The archive is an independent preserved copy, not established as the
publisher's master or the family's cassette. The repository's magazine scan
is labeled September 1984; the WHTech index uses a different month label.

Checksums (SHA-256):

- Original track image: `0e45dc61d8d14e6f2917e9c640dc15b5f1c8ad053c7f835fc5a7762d573e681f`
- Extracted program: `6a959ad333550e4bc41c43f976141e9f399f3ccc4aa1b90155bb89cbaa3474f7`

The first 40 tracks contain the 90 KB single-sided filesystem. Sectors were
ordered using their track/sector headers and catalogued with xdm99; xbas99
decoded the program. The separate `market_madness_ti99_4a_disk.bas` retains
all 142 decoded lines (trailing whitespace removed); it is not a corrected
gameplay version.

## Comparison

Compared with the faithful printed-listing transcription, all 142 line
numbers match, 112 lines match after removing whitespace and case differences
outside strings, and 30 differ. Many differences concern display format.

| Lines | Disk difference |
| --- | --- |
| 100, 120 | Border length |
| 230, 270 | Player prompt includes a displayed 2; week entry uses three characters rather than five |
| 320, 480 | Stock prompt begins at column 1; player list begins on row 11, not row 1 |
| 390, 420, 640, 760, 830, 860, 910, 970 | Display separators, wording, wrapping and blank lines |
| 520, 960, 1300, 1410 | Colon before USING; portfolio values start at column 11 and have a wider worth field |
| 530, 1010, 1290, 1310, 1380, 1430, 1470 | Header, spacing, or punctuation |
| 1130, 1140 | Loan display field alignment |
| 1440, 1480 | Week tab position and IMAGE field widths |
| 1200 | Market price change expression: disk subtracts 3 after multiplying by SGN(RND*10); printed transcription uses SGN(RND*10-5). This is a gameplay difference, not a formatting fix. |

## Gameplay version

The patched listing now uses the small disk-derived display/layout changes,
including the player list start row, portfolio column/field widths, stock
table format, menu spacing, and loan screens. It keeps the preexisting
week-count numeric validation and five-character input, protected stock-trade
and offer logic, corrected interest loop, winner selection, split DISPLAY
AT/USING statements, and existing line 1200 formula. The disk formula is
preserved in the independent listing, not silently substituted into gameplay.

All three files passed strict xbas99 tokenization. This does not establish
emulator or real-hardware behavior for the new layout.
