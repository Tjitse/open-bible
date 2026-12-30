# Pass 3 Audit Report — Esther (`EST`) Chapters 1–3 (`B1`)

- **Scope:** `EST 1–3` (`60` prose verses, `1,112` WLC tokens: `ch 1 = 22 vv`, `ch 2 = 23 vv`, `ch 3 = 15 vv`)
- **Governance:** `CHARTER.md` v2.0 & `data/ot/EST/brief_EST.md` (`B1`)
- **Auditor Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Files Modified:**
  - `translations/ot/EST/ch_01.json`
  - `translations/ot/EST/ch_02.json`
  - `translations/ot/EST/ch_03.json`
  - `exports/audit/OT_EST_1_3_pass3.md`

---

## Stage 1 — Blind Back-Translation Summary (No Source Read)

Extracted ONLY English `analytical` / `literary` / `dynamic` tiers and pericope titles across all `60` verses before reading `data/ot/EST/ch_01..03.json` or `brief_EST.md`:

- **Chapter 1 (`1:1–22`, Royal Banquets & Vashti’s Decree):** Coherent periodic opening (`1:1–4`) framing Ahasuerus’s 127-province reign from Susa the citadel and 180-day imperial display, followed by a 7-day courtyard banquet (`1:5–8`), Vashti’s separate women’s banquet (`1:9`), her refusal of the seven eunuchs’ summons (`1:10–12`), consultation with the seven nearest officials (`1:13–15`), Memucan’s escalation (`1:16–18`), the irrevocable Persian-Median decree (`1:19–20`), and multilingual dispatches ordering every husband to rule his house and speak his people’s language (`1:21–22`). Blind flags raised for Stage 2: `1:6` *dark* precious stone; `1:18` *in the very same way*; `1:19` `shall` in `OAV` and *royal crown* in `ODV`; `1:10` *Bigtha* vs. `2:21` *Bigthan*.
- **Chapter 2 (`2:1–23`, Esther’s Coronation & Plot):** Smooth narrative bridge from Ahasuerus’s cooled anger to the province-wide harem search under Hegai (`2:1–4`), Mordecai’s Benjaminite lineage and exile reference (`2:5–6`), adoption of Hadassah/Esther (`2:7`), conscription, favor, secrecy, and 12-month preparation (`2:8–14`), coronation in Tebeth of year 7 with Esther’s Banquet and tax remission (`2:15–18`), Mordecai at the king’s gate, and exposure/execution of Bigthan and Teresh recorded in the royal annals (`2:19–23`). Blind flags raised for Stage 2: **`2:6` referent divergence** (*who* in `OAV`/`OLV` vs. *whose forefather* in `ODV`); **`2:17` archaic `stead`** (*in Vashti’s stead* in `OLV`); `2:18` *royal extravagance* in `ODV`; `2:23` plural *wooden poles* in `ODV`.
- **Chapter 3 (`3:1–15`, Haman, *Pur*, & Genocidal Edict):** Promotion of Haman the Agagite (`3:1`), Mordecai’s refusal to kneel/pay homage because he is a Jew (`3:2–4`), Haman’s fury and genocidal aim (`3:5–6`), casting of *Pur* in Nisan year 12 landing on Adar (`3:7`), slander and 10,000-talent bribe (`3:8–9`), transfer of the signet ring and royal reply (`3:10–11`), multilingual edict sealed on 13 Nisan for annihilation and plunder on 13 Adar (`3:12–14`), and the stark closing contrast of king and Haman drinking while Susa reels in confusion (`3:15`). Blind flags raised for Stage 2: `3:7` singular *a lot called Pur* in `ODV`; `3:11` addressee gender/number (`לָךְ`); `3:13` *women and children* word order in `ODV`.
- **Blind Divine-Name Scan:** `0` divine names/titles observed in `OAV`/`OLV`/`ODV` or pericope titles.

---

## Stage 2 — Source Verification & Hard-Lock Matrix

| Check | Requirement | Verified Result |
|---|---|---|
| **Divine-Name Hard Lock (`H3068=0, H430=0, H136=0`)** | Regex `\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` across `analytical`, `literary`, `dynamic`, and pericope titles | **`0` hits** across all `60` vv & `8` pericopes |
| **Poetry / Linebreaks** | `60/60` strictly `is_poetry: false`, `0` `\n` | **`60/60` prose, `0` `\n`** |
| **Masoretic *Ketiv/Qere* (`2/2`)** | Follow *Qere* & cite both `Ketiv`/`Qere` in `exegetical_note` | **`1:16`** (`מומכן`/`מְמוּכָן` → *Memucan*) & **`3:4`** (`באמרם`/`כְּאָמְרָם` → *as they spoke* / *As they spoke*) — **2/2 PASS** |
| **`1:3` `OLV` `H8269`** | *officials* | **PASS** (both occurrences rendered *officials*) |
| **`3:7` `ODV` *Pur*** | Singular *a lot called Pur* | **PASS** (`a lot called Pur was cast`) |
| **`3:11` `לָךְ` (false `Sp2fs`)** | Masculine `2ms` addressing Haman | **PASS** (*to you* / *yours* / *Keep the money... you*) + pausal `2ms` note verified |
| **Locked Terms** | `H1002`, `H1881`, `H323`, `H6346`, `H6599`, `H5631` | **PASS** (*Susa the citadel*, *decree/law*, *satraps*, *governors*, *edict/decree*, *eunuch* verified across every token occurrence) |
| **Swete Additions A & B** | Cross-referenced in `exegetical_note` ONLY; never in MT main tiers | **PASS** — **Add A** (`1:1`, 17 segs, 299 words, MT `1:1` at `[18]`) & **Add B** (`3:13`, 7 segs, 245 words, *14th* Adar vs. MT *13th*) verified directly against `data/ot/EST/ch_01..03.json` |
| **Swete `LXX-B` Variant Notes** | Verify every quoted variant vs. `data/ot/EST/ch_01..03.json` | **PASS** (`1:2, 1:3, 1:5, 1:7, 1:8, 1:10, 1:13, 1:14, 1:16, 1:20, 1:22, 2:1, 2:3, 2:6, 2:7, 2:13, 2:14, 2:15, 2:16, 2:18, 2:19, 2:20, 2:21, 2:22, 3:1, 3:7, 3:11` all verified verbatim) |
| **DSS / Qumran Witness Guard** | `0` canonical DSS witness citations; zero `4Q550` | **PASS** (`1:1` note accurately states *zero surviving biblical manuscripts at Qumran*; `0` `4Q550`, `0` witness citations) |
| **Public Note & Tier Hygiene** | Zero ASCII quotes, stray `*`/`_`, raw XML/OSHB tags, meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`, filenames), `behold`, doubled words, contractions/`shall`/`wroth`/`[...]` in `OLV`/`ODV`; balanced curly quotes | **PASS** (chapter-wide double curly quotes balanced: `ch 1` 2/2, `ch 2` 1/1, `ch 3` 3/3 across all 3 tiers; `0` violations after edit) |
| **Stage 1 Flag Resolution** | `2:6` referent (`OAV`/`OLV` literal syntax, `ODV` clarifies `forefather` Kish, transparently noted); `1:6` *dark precious stone* (`סֹחָרֶת`); `1:10` *Bigtha* (`בִּגְתָא`) vs. `2:21` *Bigthan* (`בִּגְתָן`); `1:19` `OAV` legal `shall` allowed (`OLV`/`ODV` clean); `2:18` `ODV` *extravagance* & `2:23` `ODV` *wooden poles* retained as valid dynamic register | **PASS** |

---

## Surgical Edits Applied (`4` Text/Note Edits + `3` Stamps)

| Ref | Field | Before | After | Reason |
|---|---|---|---|---|
| **`EST 1:13`** | `exegetical_note` | `cf. 1 Chr 12:33` | `cf. 1 Chr 12:33 [EV 12:32]` | Clarify MT vs. EV versification (verified against `data/ot/1CH/ch_12.json`) |
| **`EST 1:19`** | `exegetical_note` | `Dan 6:9, 13, 16` | `Dan 6:9, 13, 16 [EV 6:8, 12, 15]` | Clarify Aramaic MT vs. EV versification (verified against `data/ot/DAN/ch_06.json`) |
| **`EST 2:17`** | `literary` | `in Vashti’s stead.` | `in place of Vashti.` | Remove archaic *stead*; harmonize with `EST 2:4` `OLV` (*in place of Vashti*) |
| **`EST 2:21`** | `exegetical_note` | `cf. 1 Sam 24:7; Esth 3:6` | `cf. 1 Sam 24:7 [EV 24:6]; Esth 3:6` | Clarify MT vs. EV versification (verified against `data/ot/1SA/ch_24.json`) |
| **`EST 1, 2, 3`** | `auditor_model` | `""` | `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Pass 3 stamp |

---

## Post-Edit Automated Verification

- `export_bible.audit_ot_chapter("EST", 1, src, tr)` → **`([], [])`**
- `export_bible.audit_ot_chapter("EST", 2, src, tr)` → **`([], [])`**
- `export_bible.audit_ot_chapter("EST", 3, src, tr)` → **`([], [])`**
- Divine-name regex scan (`analytical`, `literary`, `dynamic`, pericope titles) → **`0` hits**
- Archaic diction scan (`OLV`/`ODV`) → **`0` hits** (`stead` removed at `2:17`)
- Chapter-wide quote balance → **`ch 1`: 2/2, `ch 2`: 1/1, `ch 3`: 3/3** across all 3 tiers (`0` ASCII quotes, `0` markdown markers)
- **Status: PASS 3 COMPLETE & STAMPED (`EST 1–3`).**
