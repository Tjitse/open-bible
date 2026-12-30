# Pass 3 Audit Report — 1 Chronicles (`1CH`) Chapters 4–6

**Scope:** `1CH 4–6` (`150` prose verses, `1,555` WLC tokens: `ch_04` = `43` vv / `475` tok, `ch_05` = `41` vv / `451` tok, `ch_06` = `66` vv / `629` tok)  
**Protocol:** Strict Two-Stage Blind Back-Translation Audit & Final Stamp (`CHARTER.md` v2.0)  
**Auditor Stamp:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`  
**Status:** **PASS — Stamped & Verified (`([], [])` on all 3 chapters)**

---

## 1. Stage 1 — Blind Back-Translation Summary

All English `analytical` (`OAV`), `literary` (`OLV`), and `dynamic` (`ODV`) strings from `ch_04..06.json` (`150` verses, `450` strings) were extracted in isolation with **zero** access to Hebrew source data, Swete LXX, `brief_1CH.md`, or `exegetical_note` fields.

### Key Blind Back-Translation Checks & Flags
- **Prayer of Jabez (`4:9–10`):** Clear conditional prose prayer (`is_poetry: false`, `0` `\n`); etymological link between `Jabez` and `pain` preserved cleanly in both `4:9` and `4:10` across all 3 tiers (`cause-me-pain` / `causes me no pain` / `pain does not overtake me`).
- **Bithiah Clause (`4:17–18`):**
  - `4:17` `OLV` leaves `"She conceived and bore"` without a prior named female antecedent (preserving MT clause order); `ODV` resolves forward (`"Mered’s Egyptian wife"`).
  - **`4:18` `ODV` (FLAGGED → FIXED):** `"The children named earlier were the sons of Bithiah…"` risked pointing a blind reader back to Jered, Heber, and Jekuthiel (named immediately before in the same verse) rather than Miriam, Shammai, and Ishbah in v. 17.
- **Genealogical Counts & City Lists:**
  - `4:32` (`5` towns: Etam, Ain, Rimmon, Tochen, Ashan — exact).
  - `5:13` (`7` names — exact).
  - `5:18` (`44,760` — exact across all 3 tiers).
  - `5:21` (`50,000` camels, `250,000` sheep, `2,000` donkeys, `100,000` people — exact).
  - `5:24` (`7` names — exact).
  - `5:27–41` (high-priestly chain Levi → Jehozadak — zero dropped/duplicated names).
  - `6:18–23` (Heman's lineage — `23` names / `22` generations, exact).
  - `6:24–28` (Asaph, `15` names / `14` generations) and `6:29–32` (Ethan, `14` names / `13` generations).
  - **`6:42` & `6:52` `OLV` (FLAGGED → FIXED):** Both placed an appositional colon after `"the cities of refuge:"` before listing non-refuge towns (`Libnah, Jattir, Eshtemoa` in `6:42`; `Gezer` in `6:52`), misrepresenting them as cities of refuge to a blind reader.
  - `6:42–45` (`11` itemized vs `13` subtotal), `6:52–55` (`8` itemized vs `10` subtotal), `6:56–61` (`13` itemized vs `13` subtotal), `6:62–66` (`10` itemized vs `12` subtotal) — all match MT.
- **Other Blind Referent/Style Checks Verified Acceptable (No Edit Needed):**
  - `4:3` elliptical `"father of Etam"`, `4:13` plural `"sons of Othniel: Hathath"`, `4:15` MT `"and Kenaz"` (`ûqənaz`), `4:19` `"father of Keilah"`.
  - `4:41` `"their tents"` (`OAV`) / `"the inhabitants’ tents"` (`OLV`) / `"tents of the inhabitants"` (`ODV`).
  - `5:1` `OLV` `"so that he is not enrolled"` (mirrors MT's debated referent while `OAV` stays impersonal and `ODV` clarifies `Reuben`).
  - `5:2` `ODV` `"the royal leader"` (acceptable dynamic specification of `נָגִיד` pointing to David).
  - `5:10` `OLV` pronoun sequence (`they` → `their hand` → `they` → `their tents`).
  - `5:26` `ODV` epexegetical `"—that is, King Tiglath-pileser"` (supported by 3ms singular verbs).
  - `6:11` `OAV`/`OLV` double `Elkanah` (reflects MT *Qere*).
  - `6:46` `ODV` `"other tribes, including the western half-tribe of Manasseh"` (accurate harmonization with `6:51–55`).

---

## 2. Stage 2 — Source Comparison, Locks & Hygiene Verification

| Gate / Lock | Verified Result | Status |
|---|---|---|
| `H3068` (`0 / 1 / 2`) | `ch_04`: `0`, `ch_05`: `1` (`5:41`), `ch_06`: `2` (`6:16, 17`). `OAV`: `YHWH`; `OLV`/`ODV`: `Yahweh`; `0` all-caps `LORD`. | PASS |
| `H430` (`2 / 6 / 2`) | `ch_04`: `2` (`4:10`), `ch_05`: `6` (`5:20, 22, 25 [3×], 26`), `ch_06`: `2` (`6:33, 34`). | PASS |
| `H136` (`0`) | `0 / 0 / 0` across all 3 chapters. | PASS |
| Poetry / Newlines | `150/150` strictly `is_poetry: false`; `0` `\n` in all 3 tiers (incl. `4:9–10`). | PASS |
| `5/5` Masoretic *Ketiv/Qere* | `4:7` (`יצחר`/`וְצֹחַר`), `4:20` (`ותולון`/`וְתִילוֹן`), `4:41` (`המעינים`/`הַמְּעוּנִים`), `6:11` (`בנו`/`בְּנֵי`), `6:20` (`ציף`/`צוּף`) — all 3 tiers follow *Qere*; **both** `Ketiv` and `Qere` documented in `exegetical_note`. | PASS |
| `4:26` `LXX-B` omission | Documented explicitly in `exegetical_note` (`Σεμεεὶ υἱὸς αὐτοῦ.`). | PASS |
| `5:27–41` & `ch_06` `-15` shift | Verified true Swete `6:1–15` and `6:16–81` alignment directly against `sources/LXX-Swete-1930/`; **`MT 6:58` = `Swete 6:73` confirmed blank (`wid 237125`)** and noted in `6:58`. | PASS |
| `4:9–10` Jabez wordplay | `עֹצֶב`/`עָצַב` rendered *pain* / *cause pain* (avoiding OSHB *idol*/*shape* traps). | PASS |
| `5:1` `חָלַל` | Rendered *defiled* across all 3 tiers. | PASS |
| `5:9` WLC division note | `לְ/ב֣וֹא` documented explicitly in `5:9` `exegetical_note`. | PASS |
| `5:22` `חֲלָלִים` | Rendered *slain* across all 3 tiers. | PASS |
| `5:25` `מָעַל` + plural `gods` | *unfaithfulness* / *unfaithfully* + plural *gods* across all 3 tiers. | PASS |
| `H4054` (`43×` in `5–6`) | `pasturelands` used consistently (`5:16` `1×`, `ch_06` `42×`); `0` `suburbs` in main tiers (`suburbs` appears only in explanatory `5:16, 6:40` notes). | PASS |
| `6:21` Heman genealogy | Verified `23` names / `22` generations (Heman → Israel). | PASS |
| `6:47, 56` `Gershomite(s)` | `Gershomite` (`6:47` `ODV`), `Gershomites` (`6:56` `ODV`); `sons of Gershom` (`OAV`/`OLV`). | PASS |
| Short-verse ratio bounds `[0.85, 4.20]` | `4:29` (`3` tok): `3.00 / 1.67 / 1.67`; `4:30` (`3` tok): `3.00 / 1.67 / 1.67`; `6:10` (`4` tok): `2.00 / 2.00 / 2.00`; `6:38` (`4` tok): `1.50 / 1.75 / 2.00`. **0** verses out of bounds across all `150` vv. | PASS |
| Qumran / DSS citations | **`0`** citations (`4Q118` covers `2CH 28:27–29:3` only). | PASS |
| Public note & text hygiene | `0` ASCII quotes, `0` unbalanced curly quotes (only possessive `’`), `0` stray `*`/`_`, `0` single `[...]` in `OLV`/`ODV`, `0` internal filenames, `0` raw XML/OSHB tags, `0` `"locked"` meta-language, `0` `behold`, `0` `shall`/contractions in `OLV`/`ODV`, `0` doubled words. *(Standard Strong's `H####` IDs and `WLC` attribution match `ch_01..03` convention.)* | PASS |

---

## 3. Itemized Surgical Edits Applied

Three genuine blind-back-translation clarity/fidelity edits were applied (zero churn on `ch_05.json`, which received only the final `auditor_model` stamp):

1. **`translations/ot/1CH/ch_04.json` — `4:18` `dynamic` (`ODV`)**  
   - **Reason:** Eliminated momentary referent ambiguity in `"The children named earlier"`, which directly followed Jered, Heber, and Jekuthiel in the same verse.  
   - **Before:** `… The children named earlier were the sons of Bithiah, the daughter of Pharaoh, whom Mered had married.`  
   - **After:** `… As for Miriam, Shammai, and Ishbah, they were the children of Bithiah, the daughter of Pharaoh, whom Mered had married.`  
   - **Ratio:** `1.83` (`42/23` tokens).
2. **`translations/ot/1CH/ch_06.json` — `6:42` `literary` (`OLV`)**  
   - **Reason:** Removed misleading appositional colon after `"the cities of refuge:"` so Libnah, Jattir, and Eshtemoa are not read as cities of refuge (preserving MT plural `עָרֵי הַמִּקְלָט` transparently, matching `OAV`).  
   - **Before:** `To the descendants of Aaron they gave the cities of refuge: Hebron, as well as Libnah with its pasturelands, Jattir, Eshtemoa with its pasturelands,`  
   - **After:** `To the descendants of Aaron they gave from the cities of refuge Hebron, as well as Libnah with its pasturelands, Jattir, Eshtemoa with its pasturelands,`  
   - **Ratio:** `1.39` (`25/18` tokens).
3. **`translations/ot/1CH/ch_06.json` — `6:52` `literary` (`OLV`)**  
   - **Reason:** Same misleading appositional colon fix as `6:42` so Gezer is not read as a city of refuge.  
   - **Before:** `They gave them the cities of refuge: Shechem with its pasturelands in the hill country of Ephraim, Gezer with its pasturelands,`  
   - **After:** `They gave them from the cities of refuge Shechem with its pasturelands in the hill country of Ephraim, and Gezer with its pasturelands,`  
   - **Ratio:** `1.53` (`23/15` tokens).

4. **`auditor_model` stamped identically across `ch_04.json`, `ch_05.json`, and `ch_06.json`:**  
   `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 4. Final Automated Gate Check

- `export_bible.audit_ot_chapter("1CH", 4, src, tr)` → **`([], [])`** (`43` vv, stamp verified)
- `export_bible.audit_ot_chapter("1CH", 5, src, tr)` → **`([], [])`** (`41` vv, stamp verified)
- `export_bible.audit_ot_chapter("1CH", 6, src, tr)` → **`([], [])`** (`66` vv, stamp verified)
