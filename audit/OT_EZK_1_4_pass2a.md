# Pass 2A Audit Report — Ezekiel (`EZK`) Chapters 1–4

> **Scope:** Exegetical, morphological, lexical, BDB homonym, Swete LXX (`Eze`), NT (`SR.tsv`), WLC apparatus, and Charter v2.0 fidelity audit on `translations/ot/EZK/ch_01.json`–`ch_04.json` (`82` verses, `1,213` WLC tokens).
> **Governance:** `auditor_model` intentionally preserved as `""` on all four chapters (reserved for Pass 3). No files modified outside `ch_01.json`–`ch_04.json` and this report.

---

## 1. Quantitative & Structural Verification Summary

| Check | Expected | Verified | Status |
|---|---:|---:|---|
| Chapters / Verses | `4` ch / `82` vv (`28 + 10 + 27 + 17`) | `4` ch / `82` vv | PASS |
| Poetry / Prose Lock | `0` poetic / `82` prose | `0` poetic / `82` prose (`is_poetry: false`) | PASS |
| Divine Name Tokens (`H3068` / `H3069`) | `13/13/13` (`H3068=9`, `H3069=4`) | `OAV YHWH=13`, `OLV Yahweh=13`, `ODV Yahweh=13` (`0` `LORD`) | PASS |
| Compound `אֲדֹנָי יְהוִה` (`2:4; 3:11, 27; 4:14`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `4/4` exact across all 3 tiers (`2:4, 3:11, 3:27` `יְהֹוִה`; `4:14` `יְהוִה` match WLC pointing!) | PASS |
| `בֶּן־אָדָם` (`H1121+H120`) | `12×` vocative (`son of man` / `mortal`) | `12/12` lowercase `son of man` (`OAV`/`OLV`), `mortal` (`ODV`) | PASS |
| Masoretic *Ketiv/Qere* (`1:8, 3:15, 4:6, 4:15`) | `4/4` pairs following Qere | `4/4` verified (`וידו`/`וִידֵי`, `ואשר`/`וָאֵשֵׁב`, `הימיני`/`הַיְמָנִי`, `צפועי`/`צְפִיעֵי`) | PASS |
| Swete `Eze` CSV Greek Quotations | Exact match against `00/01-Swete_*.csv` | `110/110` Greek quotes verified verbatim (`1:14` confirmed blank in Swete `LXX-B`) | PASS |
| NT Cross-References (`SR.tsv`) | Verified against `sources/SR/SR.tsv` | `11/11` verified (`Rev 1:15; 4:3, 6, 7, 8; 5:1; 10:8–10; Matt 11:21; Acts 20:26`) | PASS |
| WLC Hapax & OT/Book Counts | Verified against all 39 WLC XML files | All hapax verified (`H3112`, `H5340`, `H7519`, `H965`, `H5621`, `H1958`, `H1764`, `H5746`, `H6832`); rare counts exact (`H2830=3`, `H7044=2`, `H7706=2` Ezk, `H1999=2`, `H5544=2`, `H8078=2`, `כֹּה אָמַר אֲדֹנָי יְהוִה=122`); `2:5` `בֵּית מְרִי` fixed (see §2) | PASS |
| Vision Mechanics & Numerals | `1:4` `חַשְׁמַל`, `1:15–21` `אוֹפַנִּים`, `1:26–28` throne, `4:4–6` `390` MT / `150+40=190` LXX | All accurately translated and annotated | PASS |
| Charter Typography Gates | `0` straight quotes, `0` `[...]` in OLV/ODV, `0` `behold`/`shall`/contractions, `0` stray `*`, `\n` parity, balanced curly quotes | `0` violations (multi-verse speech quotes balance cleanly per chapter) | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch_01`–`ch_04` | PASS |

---

## 2. Itemized Surgical Edits Applied (`14` edits across `4` files)

### `ch_01.json` (`2` edits)
1. **`EZK 1:4` (`exegetical_note`) — Swete LXX Attribution Ambiguity:** Clarified that `πῦρ ἐξαστράπτον` is Swete LXX **Ezek 1:4**, not Exod 9:24 (verified `Swete Exo.9:24` reads `τὸ πῦρ φλογίζον`).
2. **`EZK 1:4` (`exegetical_note`) — MT/EV Versification:** Added `[EV 18:7–14]` after `Ps 18:8–15` and `[EV 48:2]` after `Ps 48:3`.

### `ch_02.json` (`3` edits)
3. **`EZK 2:2` (`exegetical_note`) — WLC Morph Count on `מִדַּבֵּר` (`H1696`):** Corrected “occurring only four times in the entire Hebrew Bible (Num 7:89; 2 Sam 14:13; Ezek 2:2; 43:6)” → “occurring only three times in WLC/OSHB (`Num 7:89; Ezek 2:2; 43:6`); a fourth instance, `2 Sam 14:13` `וּמִדַּבֵּר`, is parsed as preposition `מִן` + Piel infinitive construct in WLC/OSHB, though BDB classifies it as Hithpael (`d.ai.aa`).”
4. **`EZK 2:5` (`exegetical_note`) — Exact `בֵּית מְרִי` vs `H4805` Frequency:** Corrected “`בֵּית מְרִי` … `16×` in Ezekiel” → `13×` in Ezekiel as `בֵּית [הַ]מֶּרִי` (`7×` anarthrous: `2:5, 6; 3:9, 26, 27; 12:2, 3`; `6×` articular: `2:8; 12:2, 9, 25; 17:12; 24:3`), plus `3×` standalone `מְרִי` (`2:7, 8; 44:6`), totaling `16×` `H4805`.
5. **`EZK 2:9` (`exegetical_note`) — MT/EV Versification:** Added `[EV 40:7]` after `Ps 40:8`.

### `ch_03.json` (`4` edits)
6. **`EZK 3:3` (`exegetical_note`) — MT/EV Versification:** Added `[EV 19:10]` after `Ps 19:11`.
7. **`EZK 3:9` (`exegetical_note`) — BDB Homonym Error (`H8068` `שָׁמִיר`):** Corrected “`H8068 II` … distinct from homograph `שָׁמִיר I` ‘thorns/briers’” → `BDB שָׁמִיר I` (`v.eh.ac`, `mod="I"` covers both *thorn[s]* and *adamant, flint*; `שָׁמִיר II` [`v.eh.ad`] is a place name and `שָׁמִיר III` [`v.eh.ae`] is a Levite personal name).
8. **`EZK 3:17` (`exegetical_note`) — Stem Count Error (`H2094` `זָהַר II`):** BDB numeral `II` (`g.ao.aa`, `mod="II"`) confirmed exact; corrected “Hiphil `זָהַר II` … recurs seven times across vv. 17–21” → recurs seven times: **six times in Hiphil** (`vv. 17, 18 [bis], 19, 20, 21`) and **once in Niphal** (`נִזְהָר`, ‘take warning’, `v. 21`).
9. **`EZK 3:19` (`exegetical_note`) — Missing Masoretic *Setumah*:** Appended `A Masoretic setumah closes v. 19.` (verified `x-samekh` in WLC `Ezek.xml`).

### `ch_04.json` (`5` edits)
10. **`EZK 4:2` (`exegetical_note`) — BDB Homonym Error (`H3733` `כַּר`):** Corrected “`H3733 I`, literally ‘rams’, distinct from homograph ‘pasture’” → `BDB כַּר II` (`k.df.ab`, `mod="II"`, *he-lamb, battering-ram*), distinct from homographs `כָּר I` (`k.ax.ab`, *basket-saddle*) and `כַּר II` (`k.cx.af`, *pasture* under `כּוּר`).
11. **`EZK 4:3` (`exegetical_note`) — MT/EV Versification:** Added `[EV 6:21]` after `Lev 6:14`.
12. **`EZK 4:3` (`exegetical_note`) — BDB Homonym Error (`H6696` `צוּר`):** Corrected `צוּר I H6696` → **`צוּר II H6696`** (`r.bk.aa`, `mod="II"`, *confine, bind, besiege*).
13. **`EZK 4:12` (`exegetical_note`) — Mixed EV/MT Citation:** Standardized EV-only `Deut 23:12–14` → **`Deut 23:13–15 [EV 23:12–14]`** to match MT numbering used across the apparatus.
14. **`EZK 4:14` (`exegetical_note`) — MT/EV Versification:** Added `[EV 22:31]` after `Exod 22:30`.

---

## 3. Notable Verified Edge Cases (No Edit Required)

- **`EZK 1:11`:** `גְּוִיֹתֵיהֶנָה` lacks dagesh in final nun (`0x5e0` without `0x5bc`), with WLC `NOTE(1)` confirming Leningrad Codex fidelity.
- **`EZK 1:10`:** `מֵהַשְּׂמֹאול` plene orthography confirmed in WLC.
- **`EZK 1:14`:** Confirmed 5-word verse with two biblical hapax (`רָצוֹא` `H7519`, `בָּזָק` `H965`); blank in Swete `Eze.1:14`.
- **`EZK 1:28` / `2:1`:** Swete chapter-boundary shift (`MT 1:28b` opens Swete `Eze.2:1`) confirmed verbatim.
- **`EZK 3:3`:** `וָאֹכְלָה` tagged `HC/Vqw1cs/Sh` (wayyiqtol + paragogic *he*) in WLC; `אֵת הַמְּגִלָּה` is tagged `854 HR` in OSHB, while the English translation cleanly renders the double-accusative idiom “with this scroll”.
- **`EZK 3:20`:** `צִדְקֹתָו` (`H6666`) with WLC `NOTE(q)` agreeing with L against BHS; `מִצִּדְקוֹ` (`H6664`) confirmed.
- **`EZK 3:27`:** Atnah on `יְהֹוִ֑ה` and two `x-paseq` strokes (`הַשֹּׁמֵעַ ׀ יִשְׁמָע וְהֶחָדֵל ׀ יֶחְדָּל`) confirmed verbatim in WLC.
- **`EZK 4:6`:** `ה/ימיני` (`d/3227 a`) K / `הַ/יְמָנִי` Q with WLC `NOTE(k)` confirmed; `H3227` / `H3233` match Strong’s.
- **`EZK 4:15`:** `צפועי` K / `צְפִיעֵי` Q (`H6832`) confirmed true hapax (one verse in OT; raw token counter shows 2 only because K and Q are separate elements in `Ezek.xml`).
- **Masoretic *petuchah* / *setumah* / *paseq*:** Every single `x-pe` (`2:2, 5, 7; 3:3, 9, 16 [mid-verse!]; 4:17`), `x-samekh` (`1:28; 2:10; 3:19 [added in Edit #9], 21, 27; 4:3, 12, 14, 15`), and `x-paseq` (`1:1, 27; 3:6, 13, 27 [bis]; 4:9`) now matches WLC `Ezek.xml` 100%.

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)` (`ch 1–4`):**
  - `EZK ch 01 | auditor_model='' | result=([], [])`
  - `EZK ch 02 | auditor_model='' | result=([], [])`
  - `EZK ch 03 | auditor_model='' | result=([], [])`
  - `EZK ch 04 | auditor_model='' | result=([], [])`
- **`pipeline/verify_major_prophets.py EZK` (filtered to `ch 1..4`):**
  - `[ERR] EZK 1: missing auditor_model` *(expected)*
  - `[ERR] EZK 2: missing auditor_model` *(expected)*
  - `[ERR] EZK 3: missing auditor_model` *(expected)*
  - `[ERR] EZK 4: missing auditor_model` *(expected)*
  - **`0` other errors, `0` warnings.**
