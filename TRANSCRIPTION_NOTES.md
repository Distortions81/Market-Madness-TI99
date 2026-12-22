# Market Madness TI-99/4A Transcription Notes

Source: Home Computer Magazine, September 1984, pages 116-117.
Program: `MARKET MADNESS`, TI-99/4A with the TI Extended BASIC cartridge.

## Files

- `market_madness_ti99_4a.bas`: faithful cleaned transcription from the scan.
- `market_madness_ti99_4a_patched.bas`: same listing with small bug and
  compatibility fixes.
- `scans/home-computer-magazine-1984-09-page-116.png`: first source page.
- `scans/home-computer-magazine-1984-09-page-117.png`: second source page.

The archived disk version and comparison are documented separately in
[DISK_VARIANT.md](DISK_VARIANT.md). The printed-listing transcription is unchanged.

## Static Checks Performed

The earlier checks below describe the printed-listing and patched versions.
For the current three-file strict tokenization check, see [README.md](README.md#validation).

Earlier results:

- Faithful transcription: 142 numbered BASIC lines, ordered 100-1510.
- Patched transcription: 155 numbered BASIC lines, ordered 100-1510.
- Quotation marks are balanced.
- Direct `GOTO`, `GOSUB`, `THEN`, `ELSE`, `RESTORE`, and `USING` line
  references point to existing lines.
- `ON ... GOTO` line references point to existing lines.
- `FOR`/`NEXT` count matches: 26 `FOR`, 26 `NEXT`.
- `SUB D(TDV)` delay routine is present.
- Both original repository listings encoded cleanly with `xbas99 -s`; all three current listings also pass.

## Bugs And Logic Issues Found

### 1. Week-count validation is string-based

Original line 270 compares `A$<"2"`. That rejects entries such as `10`
through `19` because they sort before `2` as strings.

Patched version uses numeric validation and handles empty input:

```basic
270 DISPLAY AT(16,1):"HOW MANY WEEKS(2 OR MORE)?";"25" :: ACCEPT AT(17,1)VALIDATE(DIGIT)SIZE(-5):A$
275 IF A$="" THEN 270
276 NW=VAL(A$):: IF NW<2 THEN 270
```

### 2. Some `DISPLAY AT` / `USING` forms need TI Extended BASIC syntax

The scan reads naturally as `DISPLAY AT(...) USING ...`, but TI Extended BASIC
expects `DISPLAY AT(...):USING ...`.

The patched version splits those lines where needed, for example:

```basic
960 FOR Z=1 TO 6
962 DISPLAY AT(Z+2,1):USING 1480:Z,S$(Z),S(Z),P(PN,Z)
964 NEXT Z
966 RETURN
```

### 3. Stock-for-stock trade can divide by zero

Original line 820 allows selecting a bankrupt target stock. If `S(TS)=0`, line
850 divides by zero:

```basic
850 V=S(SN)*NOS :: NNS=INT(V/S(TS)) :: TTB=INT((V/S(TS)-NNS)*S(TS))
```

Patched version rejects bankrupt target stocks:

```basic
820 DISPLAY AT(15,20):S$(SN):"FOR WHICH STOCK?" :: GOSUB 1460 :: IF K=48 THEN 420 ELSE IF K<49 OR K>54 OR K-48=SN THEN 820 ELSE TS=K-48
825 IF S(TS)=0 THEN 820
```

### 4. Negative bank offer edge case

Original lines 930 and 950 can create a negative bank offer when a stock has a
very low value and `OFR` is negative:

```basic
930 OFR=INT(RND*10)-5 :: DISPLAY AT(15,22):"THE BANK OFFERS YOU $";S(SN)+OFR
950 P(PN,SN)=P(PN,SN)-NOS :: PC(PN,1)=PC(PN,1)+NOS*(S(SN)+OFR):: GOTO 420
```

The player can decline it, but accepting it subtracts cash. The patched version
clamps the offer at zero:

```basic
930 OFR=INT(RND*10)-5 :: BO=S(SN)+OFR :: IF BO<0 THEN BO=0
935 DISPLAY AT(15,22):"THE BANK OFFERS YOU $";BO
950 P(PN,SN)=P(PN,SN)-NOS :: PC(PN,1)=PC(PN,1)+NOS*BO :: GOTO 420
```

### 5. Loan-interest calculator appears off by one

Original line 1120 loops from `W TO NW`, but the display says `NW-W` weeks
remain. The game charges interest on week changes before the final end
condition, so the calculator appears to include one extra week.

Patched version:

```basic
1120 TI=0 :: B=BOR :: FOR Z=1 TO NW-W :: I=INT(B*.005) :: B=B+I :: TI=TI+I :: NEXT Z
```

### 6. End-game winner bug

Original line 1340 initializes the best score with `HV=0`:

```basic
1340 WIN=1 :: HV=0 :: FOR Z=1 TO NP :: TT=0 :: FOR ZZ=1 TO 6 :: TT=TT+(P(Z,ZZ)*S(ZZ)):: NEXT ZZ :: TT=TT+PC(Z,1)-PC(Z,2)-5000
```

If every player loses money, no score is greater than zero, so player 1 is
announced as winner even if another player lost less.

Patched version:

```basic
1340 WIN=1 :: HV=-999999999 :: FOR Z=1 TO NP :: TT=0 :: FOR ZZ=1 TO 6 :: TT=TT+(P(Z,ZZ)*S(ZZ)):: NEXT ZZ :: TT=TT+PC(Z,1)-PC(Z,2)-5000
```

## Low-Confidence Transcription Areas

The program logic is clear, but the scan makes some spacing and alignment
details difficult to read exactly:

- Line 520 inline `USING` field widths.
- Line 530 table-header spacing.
- Line 860 display wrapping and spaces.
- Line 1480 `IMAGE` spacing.

These affect screen layout more than gameplay. The transcribed version is
normalized for readability.

The decoded disk also contains the colon before `USING` on lines 520, 960,
1300 and 1410. The patched version retains its split-line forms. Small screen
layout corrections were drawn from the disk; the existing logic fixes remain.
