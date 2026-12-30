# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 22–25

- **Batch:** `B8` (`1CH 22–25`, `113` prose verses, `1,197` WLC tokens)
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit (Stage 1 English-only extraction from `translations/ot/1CH/ch_22..25.json` prior to inspecting `data/ot/1CH/ch_22..25.json` or `brief_1CH.md`; Stage 2 full MT/WLC, Swete `LXX-B`, and Charter v2.0 verification)
- **Auditor Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final `export_bible.audit_ot_chapter` Status:** `([], [])` on all 4 chapters (`ch 22`, `ch 23`, `ch 24`, `ch 25`)

---

## 1. Per-Chapter Verification Summary

| Ch | Vv | Tokens | `H3068` (MT / OAV / OLV / ODV) | `H430` | `H136` | `is_poetry: true` / `\n` | K/Q (v/p) | Short vv (`≤4` tok) Ratios | LXX | `audit_ot_chapter` |
|---:|---:|---:|:---:|---:|---:|:---:|---:|---|:---:|:---:|
| `22` | `19` | `307` | `18 / 18 / 18 / 18` | `10` | `0` | `0 / 0` | `1/1` (`22:7`) | `0` | `19/19` | `([], [])` |
| `23` | `32` | `333` | `10 / 10 / 10 / 10` | `3` | `0` | `0 / 0` | `1/1` (`23:9`) | `4` (`vv. 7,15,16,18`: `1.75–2.75`) | `32/32` | `([], [])` |
| `24` | `31` | `270` | `2 / 2 / 2 / 2` | `2` | `0` | `0 / 0` | `1/1` (`24:24`) | `5` (`vv. 8–11,29`: `1.75–2.00`) | `31/31` | `([], [])` |
| `25` | `31` | `287` | `3 / 3 / 3 / 3` | `3` | `0` | `0 / 0` | `1/1` (`25:1`) | `0` | `31/31` | `([], [])` |
| **Total** | **`113`** | **`1,197`** | **`33 / 33 / 33 / 33`** | **`18`** | **`0`** | **`0 / 0`** | **`4/4`** | **`9/9` inside `[0.85, 4.20]`** | **`113/113`** | **ALL `([], [])`** |

---

## 2. Stage 1 Blind Back-Translation Summary

- **`1CH 22` (David’s Temple Preparations & Charges):** David designates the site for Yahweh God’s house and burnt-offering altar (`22:1`), assembles resident aliens/stonecutters and stockpiles iron, bronze, and Phoenician cedar (`22:2–4`), resolves to prepare for young Solomon (`22:5`), and delivers formal charges to Solomon (`22:6–16`) and the leaders of Israel (`22:17–19`). Blind checks flagged: `22:9` `OLV` `Yet` (for `הִנֵּה`), `22:14` `OAV` `[pains]` (for `בְעָנְיִי`), `22:18` rhetorical question parallelism across tiers, and `22:1` `ODV` `"the place for"`.
- **`1CH 23` (Levitical Census, Divisions & Duties):** Solomon enthroned; Levites `30+` numbered at `38,000` (`24,000` overseers + `6,000` officers/judges + `4,000` gatekeepers + `4,000` musicians, `23:1–5`); Gershon/Kohath/Merari lineages (`23:6–23`, noting MT Shimei-under-Ladan anomaly in `23:9` and `Zina`/`Zizah` in `23:10–11`); age revised to `20+` (`23:24–27`) with expanded stationary temple duties (`23:28–32`). Blind checks flagged: `23:4–5` quotation framing across tiers and `23:32` `OLV` tense shift (`are to keep` vs. past tense `23:28–30`).
- **`1CH 24` (Twenty-Four Priestly Divisions & Remaining Levites):** Aaron’s four sons (`24:1–2`); `16` Eleazar + `8` Ithamar ancestral heads cast by impartial lot (`24:3–18`); ordinance traced to Aaron (`24:19`); remaining Kohathite and Merarite clans cast lots alongside priests (`24:20–31`). Blind checks flagged: `24:2` `OLV` `children` vs. `sons`, `24:23` `OAV` omitting `the chief`, and `24:26` `ODV` doubly rendering `בְנוֹ` as both `"his son"` and `"Beno"`.
- **`1CH 25` (Levitical Prophetic Musicians & Twenty-Four Lots):** Asaph (`4`), Jeduthun (`5` named, total `6`), and Heman (`14`) prophesying with lyres, harps, and cymbals (`25:1–6`); `288` trained musicians (`24 × 12`, `25:7–8`); `24` interleaved musical lots (`25:9–31`, noting elliptical lot #1 Joseph in `25:9` and spelling variants `Izri`/`Zeri`, `Jesharelah`/`Asarelah`, `Shimei` #10, `Azarel`/`Uzziel`, `Shubael`/`Shebuel`, `Jeremoth`/`Jerimoth`).

---

## 3. Stage 2 Lock & Hygiene Audit Results

- **Divine Names:** `H3068` = `18 / 10 / 2 / 3` (`33` total), rendered strictly `YHWH` (`OAV`) and `Yahweh` (`OLV`/`ODV`); `0` all-caps `LORD`. `H430` = `10 / 3 / 2 / 3` (`18` total). `H136` = `0`. Every cumulative `H3068` ordinal citation in `exegetical_note` matches the MT count identically.
- **Ketiv/Qere (`4/4`):** All 4 follow *Qere* in `OAV`/`OLV`/`ODV` and explicitly cite both *Ketiv* and *Qere* in `exegetical_note`:
  - `22:7` `בנו` / **`בְּנִי`** (*“My son”*, Swete `Τέκνον`)
  - `23:9` `שלמות` / **`שְׁלוֹמִית`** (*Shelomith*)
  - `24:24` `שמור` / **`שָׁמִיר`** (*Shamir*)
  - `25:1` Yathir Qere `הנביאים` / **`הַנִּבְּאִים`** (*those prophesying / who were to prophesy*)
- **False `Sp2fs` (`3/3`):** `22:9` (`לָךְ`), `22:11` (`עִמָּךְ`), and `22:16` (`עִמָּךְ`) rendered strictly masculine singular (`to you` / `with you`) and explained cleanly in public notes without internal morph tags.
- **Lexical & Theological Locks:**
  - `22:8` bloodshed rationale (`דָּם לָרֹב` / `דָּמִים רַבִּים`) preserved across all 3 tiers.
  - `22:9` `שְׁלֹמֹה` ↔ `שָׁלוֹם` (*Solomon* / *peace*) and `אִישׁ מְנוּחָה` (*man of rest*) preserved and noted.
  - `22:12` `אַךְ` (`H389`) rendered `Only` (`OAV`/`OLV`) / `Above all` (`ODV`).
  - `22:19` `דָּרַשׁ` (`H1875`) rendered `seek` / `seeking`.
  - `23:29` `H4060` (`מִדָּה`) rendered `measure ... size` / `quantity or size` / `volume and measurement` (`0` *tribute*).
  - `25:1, 6` `H5035` (`נֵבֶל II`) rendered `harps` (`0` *skin-bottle/jar/pitcher*).
  - `H4256` (`מַחֲלֹקֶת`) rendered consistently `divisions` (`23:6; 24:1`).
- **Qumran / DSS Bounds:** `0` Qumran/DSS citations across all `113` verses (compliant with `DJD XVI`: `4Q118` preserves only `2CH 28:27–29:3`).
- **Public Note & Tier Hygiene:** `0` straight ASCII quotes; `100%` balanced chapter-level curly double quotes (`ch 22`: `4/4` `OAV`/`OLV`/`ODV`, `1/1` notes; `ch 23`: `2/2`, `3/3`, `2/2`, `0/0`; `ch 24`: `0/0`; `ch 25`: `0/0`); `0` stray markdown `*`/`_`; `0` internal filenames, XML/OSHB tags, `locked`, `primary tiers`, `Overrides`, or `WLC tokens` meta-language; `0` single `[...]` brackets, `behold`, `shall`, or contractions in `OLV`/`ODV`; `0` doubled words; `0` spacing defects.

---

## 4. Surgical Edits Applied (`4` Textual/Consistency Fixes + `4` Stamps)

1. **`1CH 22:14` (`analytical`):**
   - Before: `in my affliction [pains]`
   - After: `in my affliction [hardship]`
   - Reason: `בְעָנְיִי` (`H6040` `עֳנִי`) denotes *affliction / hardship / humble toil*, not physical *pains* (`כְּאֵב` / `עֹצֶב`); aligns `OAV` with `OLV`/`ODV` and BDB/exegetical note.
2. **`1CH 23:32` (`literary`):**
   - Before: `So they are to keep charge of the tent of meeting`
   - After: `So they were to keep charge of the tent of meeting`
   - Reason: Eliminates abrupt present-tense shift following `OLV` past-tense exposition across `23:28–31` (*"Their duty was... They were also to stand..."*), matching `ODV` (*"So they were to carry out"*).
3. **`1CH 24:2` (`literary`):**
   - Before: `and had no children,`
   - After: `and had no sons,`
   - Reason: Restores lexical precision for `וּבָנִים` (`H1121` *sons*), matching `OAV` (`no sons`), `ODV` (`any sons`), `23:22`, and `24:28` in the hereditary priesthood context.
4. **`1CH 24:26` (`dynamic`):**
   - Before: `along with the descendants of his son Jaaziah, namely Beno.`
   - After: `along with the descendants of Jaaziah, beginning with Beno.`
   - Reason: Removes double-rendering conflation of single Hebrew token `בְנוֹ` as both *"his son"* and proper name *"Beno"*, keeping clean-room fidelity with `OAV`, `OLV`, `24:27`, and the `24:26` apparatus note.
5. **Stamp (`ch_22.json`–`ch_25.json`):** Set `auditor_model` on all 4 files to `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`.

### Flagged & Retained (No Change Needed)
- `22:1` `ODV` `"the place for"` — faithful dynamic clarification (temple not yet built).
- `22:9` `OLV` `"Yet a son will be born"` — smooth, non-`behold` contrast following `22:8`.
- `22:18` `OLV`/`ODV` dual rhetorical question — justified by `הֲלֹא` governing both clauses.
- `23:4–5` quotation framing — accurately reflects MT’s abrupt `1cs` shift (`עָשִׂיתִי`), explained in `23:4–5` notes.
- `24:23` `OAV` bracketing `[of Hebron]` while leaving implied `the chief` unbracketed — strictly mirrors MT ellipsis and `24:23` note.
- `25:3` five names with total `"six"` — faithfully preserves MT text while `25:3` and `25:17` notes document Shimei’s loss in MT and retention in Swete `LXX-B`.
- `25:6` `ODV` `"their fathers"` — accurate dynamic rendering of distributive singular `אֲבִיהֶם` across Asaph, Jeduthun, and Heman.

---

## 5. Final Verification Output

```text
1CH 22: audit_ot_chapter=([], []) | stamp_exact=True | vv=19
1CH 23: audit_ot_chapter=([], []) | stamp_exact=True | vv=32
1CH 24: audit_ot_chapter=([], []) | stamp_exact=True | vv=31
1CH 25: audit_ot_chapter=([], []) | stamp_exact=True | vv=31
ALL_OK: True
```
