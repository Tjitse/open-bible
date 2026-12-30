# Pass 2B Audit Report — 2 Chronicles (`2CH`) 34–36 (Final Batch & Milestone H4)

- **Scope:** `translations/ot/2CH/ch_34.json` (`33` vv), `ch_35.json` (`27` vv), `ch_36.json` (`23` vv) — `83` prose verses, `1,410` WLC tokens
- **Governance:** `CHARTER.md` v2.0 | `data/ot/2CH/brief_2CH.md` | `data/ot/glossary_historical.json`
- **Status:** **PASS** (`auditor_model` intentionally left `""` for Pass 3)
- **Automated Gate:** `export_bible.audit_ot_chapter` returned **`([], [])`** on all three chapters (`ch_34`, `ch_35`, `ch_36`)

---

## 1. Summary of Pass 2B Findings & Surgical Edits (`21` verse-tier edits across `18` verses)

### Hard Register Violations Resolved (`behold` / `shall` in `OLV`)
| Ref | Tier | Issue | Fix Applied |
|---|---|---|---|
| `2CH 34:24` | `OLV` | Archaic `Behold` | Replaced with `See, I am bringing disaster…` |
| `2CH 34:26` | `OLV` | Archaic `shall` | Replaced `thus you shall say to him:` with `speak to him in this way:` |
| `2CH 34:28` | `OLV` | Archaic `Behold` + `2× shall` | Replaced with `See, I will gather you… you will be gathered… your eyes will not witness…` |
| `2CH 35:25` | `OLV` | Archaic `behold` | Replaced with `indeed, they are written in the Laments.` |
| `2CH 35:27` | `OLV` | Archaic `behold` | Replaced with `first and last—indeed, they are written…` |
| `2CH 36:8` | `OLV` | Archaic `behold` | Replaced with `and what was found against him—indeed, they are written…` |

*(Verified `0` remaining `behold`, `0` remaining `shall`, `0` contractions, and `0` single `[...]` in both `OLV` and `ODV` across all `83` verses. `lest` in `35:21` `OLV` retained intentionally as dignified diplomatic warning register.)*

### Clean-Room Originality, Register & Cadence Polish
| Ref | Tier(s) | Change Summary |
|---|---|---|
| `2CH 34:4` | `OLV` | Sharpened `broke in pieces… scattered it` → `shattered… ground them fine, and scattered their dust` (`set high above them`; keeps *incense altars*) |
| `2CH 34:10` | `ODV` | Removed tight `oversee the work… overseeing the work` repetition → `in charge of the work… carrying out the work… spent it` (preserves `2× Yahweh`) |
| `2CH 34:11` | `OLV` | Sharpened `make beams for` → `lay beams for` (`וּלְקָרוֹת`) |
| `2CH 34:16` | `OLV` | Broke ESV echo (`All that was committed…`) → `and brought back word to him, “Everything entrusted to your servants they are carrying out.` |
| `2CH 34:21` | `OLV`, `ODV` | Broke verbatim ESV/NIV echoes while keeping `3× Yahweh` and literal `did not keep` (`לֹא־שָׁמְרוּ`) |
| `2CH 34:22` | `OLV` | Replaced modern/ESV `to that effect` → `about this matter` (`כָּזֹאת`) |
| `2CH 34:23` | `ODV` | Broke NIV cliché `This is what… says` → `Yahweh, the God of Israel, says this:` |
| `2CH 34:24` | `ODV` | Broke NIV cliché `This is what Yahweh says:` → `Yahweh says this:` (`every curse… read to the king of Judah`) |
| `2CH 34:25` | `OLV` | Broke verbatim ESV echo → `provoking me to anger… will be poured out upon this place and will not be extinguished.` (keeps plural `other gods`) |
| `2CH 34:26` | `ODV` | Broke NIV cliché → `Yahweh, the God of Israel, says this about the words you have heard:` |
| `2CH 34:27` | `OLV` | Aligned wayyiqtol simple-past cadence (`tore your garments, and wept in my presence—I too have heard, declares Yahweh.`) |
| `2CH 34:32` | `OLV` | Broke ESV echo `pledge themselves to it` → `stand firm by it; and the inhabitants of Jerusalem lived in accordance with…` |
| `2CH 35:6` | `OLV` | Smoothed Hebrew calque `to do according to` → `acting in accordance with the word of Yahweh through Moses.”` |
| `2CH 35:21` | `OLV`, `ODV` | Broke NIV echo (`What quarrel is there…`) in both tiers while preserving masculine `2ms` address, `2× God`, `royal house`, and `destroy` |
| `2CH 36:17` | `OLV` | Broke ESV echo → `So he brought up… who slew their young men… had no compassion upon… all of them he gave into his hand.` |
| `2CH 36:22` | `OLV` | Broke verbatim ESV echo → `to bring to fulfillment… Yahweh roused the spirit of Cyrus king of Persia, so that he issued a proclamation… and also set it in writing:` |
| `2CH 36:23` | `OLV` | Elevated Cyrus edict (`charged me to build… Whoever among you is of all his people—may Yahweh his God be with him, and let him go up!`) |

---

## 2. Verification Matrix (Pass 2A Locks + Pass 2B Hygiene)

| Check | `ch_34` (`33` vv) | `ch_35` (`27` vv) | `ch_36` (`23` vv) | Result |
|---|---|---|---|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| `H3068` (`OAV` `YHWH` / `OLV` & `ODV` `Yahweh` / `LORD` = `0`) | `22 / 22 / 22` (`0`) | `9 / 9 / 9` (`0`) | `16 / 16 / 16` (`0`) | **PASS** |
| `H430` / `H136` source token counts | `11` / `0` | `5` / `0` | `10` / `0` | **PASS** |
| `is_poetry: false` / `\n` count | `33/33` / `0` | `27/27` / `0` | `23/23` / `0` | **PASS** |
| `OLV` `behold` / `shall` / contractions / `[...]` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS** |
| `ODV` `behold` / `shall` / contractions / `[...]` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | `0 / 0 / 0 / 0` | **PASS** |
| Straight ASCII quotes / stray `*` or `_` / doubled words | `0 / 0 / 0` | `0 / 0 / 0` | `0 / 0 / 0` | **PASS** |
| Chapter-level curly quote balance (double & nested single) | `(5,5)` / `(0,0)` | `(3,3)` / `(0,0)` | `(1,1)` / `(0,0)` | **PASS** |
| Public-note meta-language / Qumran-DSS citations | `0 / 0` | `0 / 0` | `0 / 0` | **PASS** |
| Masoretic K/Q (`8/8` follow *Qere*, both cited) | `5/5` (`34:5,6,9,22,25`) | `2/2` (`35:3,9`) | `1/1` (`36:17`) | **PASS** |
| `auditor_model` unstamped (`""`) | `""` | `""` | `""` | **PASS** |

### Specific Pass 2A Lock Confirmations (`18/18` Verified Programmatically)
- `34:4, 7`: *incense altars* preserved across all three tiers.
- `34:6`: full two-word *Ketiv* `בהר בתיהם` cited alongside *Qere* `בְּחַרְבֹתֵיהֶם`.
- `34:9`: intransitive *returned* preserved across all three tiers.
- `34:10`: `OAV` retains `appointed in [the] house of YHWH` and `working in [the] house of YHWH`.
- `34:25`: plural *other gods* preserved across all three tiers.
- `35:21`: masculine `2ms` address (`וָלָךְ`) preserved and noted.
- `35:25`: *the Laments* preserved across all three tiers.
- `36:9`: MT age *eight* preserved across all three tiers (`2 Kgs 24:8` *eighteen* noted).
- `36:14`: `leading priests` preserved in `OLV`.
- `35:19` (`[1]–[4]`), `36:2` (`[1]–[3]`), `36:4` (`[1]`), `36:5` (`[1]–[4]`), `36:8` (`γανοζαὴ`), and `36:23` (`ἔσται`) Swete LXX notes verified intact.
- `36:22–23`: all three tiers terminate directly on `וְיָעַל` (`go-up!”` / `go up!”`).

---

## 3. Scope Compliance
Only `translations/ot/2CH/ch_34.json`, `ch_35.json`, `ch_36.json`, and this report were modified/written. No `auditor_model` field was stamped. Ready for Pass 3 final sign-off on `2 Chronicles` & Milestone H4.
