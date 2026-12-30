# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 21–24 (`B6`)

- **Scope:** `2CH 21–24` (`80` prose verses, `1,404` WLC tokens)
- **Target Files:**
  - `translations/ot/2CH/ch_21.json` (`20` vv, `321` tokens)
  - `translations/ot/2CH/ch_22.json` (`12` vv, `243` tokens)
  - `translations/ot/2CH/ch_23.json` (`21` vv, `385` tokens)
  - `translations/ot/2CH/ch_24.json` (`27` vv, `455` tokens)
- **Auditor Stamp Applied:** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Status:** **PASS** (`export_bible.audit_ot_chapter` returned `([], [])` on all 4 chapters; `0` post-edit errors)

---

## Stage 1 — Blind Back-Translation (Zero Source Access)

Only the English `analytical`, `literary`, and `dynamic` fields of `ch_21..24.json` were extracted and read prior to opening any source JSON, brief, or glossary file.

1. **Elijah’s Letter (`21:12–15`):**
   - Back-translates cleanly across `OLV` and `ODV`: a letter from Elijah indicts Jehoram for abandoning the paths of Jehoshaphat and Asa, imitating Israel’s kings and Ahab’s house in spiritual unfaithfulness, and murdering his own superior brothers; announces an imminent devastating blow from Yahweh against his people, sons, wives, and possessions (`21:14`: `OLV` *see now*, `ODV` *mark this*), and foretells severe bowel/intestinal disease until day after day the illness forces them out (`21:15`).
   - Blind flags sent to Stage 2: check `21:2, 4` *Israel* for Judah; `21:15` `ODV` singular *sickness* vs. `OLV` plural *sicknesses*; `21:16` omitted *hand* idiom in *beside the Cushites*; `21:17` *Jehoahaz* vs. `22:1` *Ahaziah*; `21:19` *two years*.
2. **Ahaziah & Athaliah (`ch 22`):**
   - Back-translates cleanly: Jerusalem enthrones youngest son Ahaziah after the Arabian raiding band kills the older sons; age `42`, mother Athaliah (`OLV` *daughter of Omri* / `ODV` *granddaughter of Omri*); influenced by Ahab’s house; fights Hazael at Ramoth-gilead; visits wounded Joram at Jezreel (`22:6`: `OLV` reads *Azariah* and *sick*; `ODV` reads *Ahaziah* and *incapacitated by his wounds*); downfall decreed by God via Jehu; officials and nephews killed; Ahaziah captured hiding in Samaria, executed, buried for Jehoshaphat’s sake; Athaliah kills royal line; Jehoshabeath rescues Joash for 6 years in the house/temple of God.
   - Blind flags sent to Stage 2: verify `22:2` age `42` and apparatus; `22:5` *Jehoram*/*Joram* alternation; `22:6` *Azariah*/*sick*; `22:9` *Jehu* vs. *his men*; `22:11` `ODV` *young son*.
3. **Jehoiada’s Coup (`ch 23`):**
   - Back-translates cleanly: year 7 covenant with 5 commanders of hundreds; Levites and ancestral heads gathered; assembly covenants with king; three Sabbath thirds assigned (thresholds, palace, Foundation Gate); laypeople kept in courts, only priests and ministering Levites enter temple; outgoing and incoming divisions retained; David’s stored weapons issued; protective ring from right/south to left/north; Joash crowned, given testimony, anointed by Jehoiada and his sons; Athaliah cries *Treason!* and is executed outside at the Horse Gate; covenant for Yahweh’s people; Baal’s temple smashed and Mattan killed; Levitical priests and gatekeepers restored; Joash enthroned via Upper Gate; city quiet.
   - Blind flags sent to Stage 2: **`23:11` `ODV` *the copy of the covenant testimony*** (potential over-specification of *hāʿēdût*); `23:10` *right/left* vs. *south/north*; `23:18` *Levitical priests*.
4. **Joash & Zechariah (`ch 24`):**
   - Back-translates cleanly: Joash aged 7, 40-year reign, faithful during Jehoiada’s lifetime; two wives arranged for him; decides to restore house of Yahweh; Levites slow; rebates Jehoiada regarding Moses’ wilderness sanctuary tax; chest placed outside temple gate; joyful collections emptied daily; masons, carpenters, metalworkers restore house to proper design; surplus silver made into utensils (no *for incense* in `OLV`); Jehoiada dies at 130, buried with kings; officials flatter Joash into Asherah/idol worship; prophets sent but ignored; Spirit clothes Zechariah son of Jehoiada, who condemns them and is stoned at king’s command; Joash forgets Jehoiada’s steadfast love/loyal kindness; Zechariah prays for Yahweh’s reckoning; small Aramean force defeats great army; Joash left severely wounded, assassinated in bed over the blood of *the sons* (pl.) of Jehoiada by Zabad and Jehozabad; buried in City of David outside royal tombs; `24:27` singular *oracle* and *commentary* (*midrash*).
   - Blind flags sent to Stage 2: **`24:11` `ODV` referent narrowing** (*the Levites ... saw* vs. Hebrew plural *when they saw*); **`24:19` `ODV` referent *he*** (Yahweh vs. king); `24:22` `ODV` added *you*; `24:25` plural *sons of Jehoiada* and K/Q; `24:26` *Jehozabad* vs. *Jozabad*; `24:27` K/Q and *oracle*.

---

## Stage 2 — Source Comparison, Locks & Hygiene Verification

| Chapter | Vv | Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136` | `H2617` | K/Q | `is_poetry` | `LXX-B` | `audit_ot_chapter` |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---|
| `2CH 21` | 20 | 321 | **7** (`7`/`7`/`7`) | **2** | **0** | 0 | 0 | `false` (`0` `\n`) | 20/20 | `([], [])` |
| `2CH 22` | 12 | 243 | **3** (`3`/`3`/`3`) | **2** | **0** | 0 | 0 | `false` (`0` `\n`) | 12/12 | `([], [])` |
| `2CH 23` | 21 | 385 | **12** (`12`/`12`/`12`) | **2** | **0** | 0 | 0 | `false` (`0` `\n`) | 21/21 | `([], [])` |
| `2CH 24` | 27 | 455 | **19** (`19`/`19`/`19`) | **10** | **0** | 1 (`24:22`) | 2 (`24:25, 27`) | `false` (`0` `\n`) | 27/27 | `([], [])` |
| **Total** | **80** | **1,404** | **41** | **16** | **0** | **1** | **2/2** | **80/80 prose** | **80/80** | **All `([], [])`** |

### Specific Locks Verified
- **Tetragrammaton & Divine Titles:** Exact per-verse match (`H3068 = 7 / 3 / 12 / 19`, `OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`); `H430 = 2 / 2 / 2 / 10`; `H136 = 0`. Note `24:19` `ODV` retains `"he"` (referring to `"Yahweh"` in the same sentence) to preserve exact `H3068` token parity (`1` occurrence).
- **Masoretic *Ketiv/Qere* (`2/2`):**
  - `24:25`: Follows *Qere* `בְּמַחֲלוּיִם` (`severe afflictions [wounds]` / `severely wounded`); note explicitly cites *Ketiv* `במחליים` and *Qere* `בְּמַחֲלוּיִם`, plus MT plural `בְּנֵי יְהוֹיָדָע` vs. Swete `LXX-B` singular `υἱοῦ`.
  - `24:27`: Follows *Qere* `יִרֶב` (`how great/weighty/heavy ... became/grew`); singular **`oracle`** across all 3 tiers + **`midrash`** (`OAV` and note); note explicitly cites *Ketiv* `ורב`, *Qere* `יִרֶב`, `מִדְרַשׁ`, and Swete `οἱ πέντε`.
- **Key Textual & Lexical Checks:**
  - `22:2`: MT age `42` rendered faithfully in all 3 tiers; note cites `2 Kgs 8:26` (`22`) and Swete `LXX-B` (`20`, `ὢν εἴκοσι ἐτῶν`).
  - `22:6`: `OLV` preserves MT `Azariah` and **`sick`** (`חֹלֶה`).
  - `24:4`: Note cleanly documents Codex Leningradensis single-word `אַחֲרֵיכֵן` divided as `אַחֲרֵי כֵן` with zero internal tags or filenames.
  - `24:9`: `wilderness` (`מִדְבָּר I`, `H4057`) across all 3 tiers.
  - `24:14`: `OLV` matches MT (`both for the service and for the burnt offerings, and dishes and vessels of gold and silver`) — **no *for incense***.
  - `24:20–22`: Zechariah son of Jehoiada clothed with Spirit of God; `H2617` (`הַחֶסֶד`) accurately rendered `steadfast-love [kindness]` / `steadfast love` / `loyal kindness` (zero homograph *reproach*).
  - `24:26`: Faithfully renders MT `זָבָד` (`Zabad`) and `וִיהוֹזָבָד` (`Jehozabad`), with `2 Kgs 12:22` (EV `12:21`) **`Jozabad`** (`יוֹזָבָד`) explicitly verified and cited in the note.
- **Qumran / DSS Bound:** **0 Qumran/DSS citations** across all 4 chapters (consistent with `4Q118` covering only `28:27–29:3`).
- **Public Note & Tier Hygiene:** `0` internal filenames, raw XML/OSHB tags, meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`), straight ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, or doubled words. Per-chapter curly double quotes are 100% balanced (`ch 21`: `1/1`, multi-verse span `21:12–15`; `ch 22`: `1/1`; `ch 23`: `5/5`, multi-verse span `23:3–7`; `ch 24`: `4/4`).

---

## Surgical Edits Applied

| Ref | Tier | Before | After | Reason |
|---|---|---|---|---|
| `2CH 23:11` | `ODV` | `…presented him with the copy of the covenant testimony.` | `…presented him with the covenant testimony.` | Removes unsupported over-specification (`the copy of`) not present in MT `וְאֶת־הָעֵדוּת` or Swete `τὰ μαρτύρια`. |
| `2CH 24:11` | `ODV` | `Whenever the Levites brought the chest to the king’s officials and saw that a large amount of silver had accumulated…` | `Whenever the Levites brought the chest to the king’s officials and they saw that a large amount of silver had accumulated…` | Fixes referent narrowing: MT `וְכִרְאוֹתָם` (“when they saw”) refers to the royal officials/inspectors (or both parties), not exclusively the Levites. |
| `2CH 21–24` | Metadata | `auditor_model: ""` | `auditor_model: "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` | Required Pass 3 completion stamp. |

*(No other files outside `translations/ot/2CH/ch_21..24.json` and this report were modified.)*

---

## Post-Edit Verification

- `export_bible.audit_ot_chapter("2CH", 21)` → `([], [])`
- `export_bible.audit_ot_chapter("2CH", 22)` → `([], [])`
- `export_bible.audit_ot_chapter("2CH", 23)` → `([], [])`
- `export_bible.audit_ot_chapter("2CH", 24)` → `([], [])`
- Automated regex/parity/quote/DSS/meta sweep across all 80 verses → **`TOTAL ERRORS: 0`**
