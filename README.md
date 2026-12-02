# Malaysia Prayer Times Data

Fallback prayer schedules for the Waktu Solat app's Malaysian zones, and the
Selangor district zones JAKIM e-Solat does not serve. Each file is in the same
format as the JAKIM e-Solat `period=year` response.

## Selangor — district zones (from 1 January 2027)

From 2027 Selangor uses nine district-based zones instead of SGR01–SGR03.
Source: official *Takwim Waktu Solat Negeri Selangor 2027 / 1448–1449H*,
Jabatan Mufti Negeri Selangor (https://www.muftiselangor.gov.my/takwim-solat/).
Hijri dates follow JAKIM's national calendar.

`SGRD` codes are this project's own. JAKIM has not published codes for the new
districts yet, so these are kept apart from JAKIM's `SGRnn` codes to avoid clashes.

| Code | District |
|---|---|
| `SGRD01` | Hulu Selangor |
| `SGRD02` | Gombak |
| `SGRD03` | Petaling |
| `SGRD04` | Hulu Langat |
| `SGRD05` | Sepang |
| `SGRD06` | Sabak Bernam |
| `SGRD07` | Kuala Selangor |
| `SGRD08` | Klang |
| `SGRD09` | Kuala Langat |

## JAKIM zones — fallback only

**JAKIM e-Solat is the real source.** The app asks e-Solat first and only uses
these files when e-Solat is down or has nothing for the zone. (Selangor's
districts are the exception: from 2027 this repo is their only source.)

**Rule: every file here is JAKIM's own data whenever e-Solat has it.** Our own
estimate is used only for a zone e-Solat has nothing for, and is replaced as
soon as JAKIM publishes. The one exception is an obvious slip in JAKIM's file
(an hour or twelve off, e.g. 18:28 typed as 06:28): that time keeps our
correction, and the zone stays in `pending.json` until JAKIM fixes it.

- **JAKIM copies (56):** JHR01–04, KDH01–07, KTN01–02, MLK01, NGS01–03,
  PHG01–07, PLS01, PNG01, PRK01–07, SBH01–09, SWK01–09, TRG01–04, WLY01.
  JAKIM's response for 1 Jan – 31 Dec 2027, stored unchanged (fetched 24 Nov
  2026; Sabah 2 Dec 2026).
  - SBH06's December Maghrib is as JAKIM published it, although it is about
    9 minutes earlier than November's trend (30 Nov 18:05, 1 Dec 17:57), the
    same as JAKIM's December 2026. It is not a slip of the kind above, so it is
    JAKIM's call.
- **WLY02 (Labuan), corrected copy.** JAKIM's response with one slip fixed;
  nothing else differs.
  - Asar 14:50 on 10 Jan 2027 is 15:50 here: JAKIM has 15:50 on 10 January in
    2023, 2024, 2025 and 2026, and 15:50 on 9 and 11 January 2027.
  - (JAKIM's Maghrib 06:28 on 20–25 May 2027, corrected here to 18:28, was
    fixed by JAKIM by 2 Dec 2026.)
- SGR01–SGR03: replaced by the Selangor district zones above.

### When JAKIM has no data: estimates

`tools/estimate_provisional.py` built the Sabah 2027 files used from 24 Nov to
2 Dec 2026, before JAKIM published. Estimates say `"provisional": true` and
`"status": "PROVISIONAL"`.
- **Each time** is JAKIM's previous-year time for the same date; where that and
  the year before differ by more than 2 minutes, the one that fits its
  neighbouring days is used.
- **Imsak** is Subuh less 10 minutes.
- **Hijri dates** come from JAKIM's national calendar for the year.
- **Accuracy:** against JAKIM's real Sabah 2027, 90–94% of times were exact
  and all were within 1 minute, except SBH06's December Maghrib (see above).

## Daily check until JAKIM is right

`pending.json` lists every zone whose file here is not JAKIM's own (an
estimate or a corrected copy). Check it **every day** until it is empty:

```sh
python3 backup_esolat.py --year 2027 --pending
```

- **Nothing changes until JAKIM is right.** "no data" means e-Solat still has
  nothing. "INVALID" means JAKIM's file still has an error (a day whose times
  go backwards, or a time more than 3 minutes off the days on both sides).
  Neither changes anything here.
- **When JAKIM's answer passes,** it replaces our file byte for byte and the
  zone leaves `pending.json`. Commit, push, and purge jsDelivr:
  `https://purge.jsdelivr.net/gh/waktu-solat/malaysia@main/{ZONE}/2027.json`.
- **The app picks it up without an update.** Phones that stored an estimate
  try e-Solat again once a day.
- **It also watches for Selangor's districts.** It reports any zone e-Solat
  adds to or drops from its list (today: 60 zones, Selangor still SGR01–SGR03),
  and any `SGRD01`–`SGRD09` e-Solat starts to serve, with how far JAKIM's times
  are from ours. It never saves over a district file: those are Jabatan Mufti
  Negeri Selangor's times, so replacing one is a decision, not a sync.
- **The last line says whether anything needs you:** `ACTION NEEDED: …` lines,
  or `nothing to do`.

## Structure
```text
.
├── SGRD01 … SGRD09/        Selangor districts (Jabatan Mufti Negeri Selangor)
│   └── 2027.json
├── JHR01 … WLY02/         JAKIM e-Solat fallback copies
│   └── 2027.json
├── pending.json           zones still waiting for a correct JAKIM file
├── backup_esolat.py       fetch, validate and store JAKIM's files
└── tools/estimate_provisional.py
```

## CDN Endpoint
Served via jsDelivr:
`https://cdn.jsdelivr.net/gh/waktu-solat/malaysia@main/{ZONE}/{YEAR}.json`

Keep the repo well under jsDelivr's 50 MB GitHub package limit.
