# Pass 3 Audit Report — Nehemiah (`NEH`) 11–13 (Final Batch)

- **Scope:** `translations/ot/NEH/ch_11.json` (`36` vv, `378` WLC tokens), `ch_12.json` (`47` vv, `471` WLC tokens), `ch_13.json` (`31` vv, `473` WLC tokens) — **`114` prose verses / `1,322` WLC tokens**.
- **Auditor Stamp (`auditor_model` on all 3 chapters):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final `export_bible.audit_ot_chapter` Status:**
  - `NEH 11`: **`([], [])`**
  - `NEH 12`: **`([], [])`**
  - `NEH 13`: **`([], [])`**

---

## Stage 1 — Blind Back-Translation Summary (English Only, Pre-Source)

All `114` verses (`OAV`, `OLV`, `ODV`) were extracted without reading `data/ot/NEH/ch_11..13.json`, `brief_NEH.md`, or `exegetical_note`, and back-translated across the narrative arc:

- **Ch. 11 (Repopulation & Villages):** Leaders settle in Jerusalem; one-in-ten lots select additional residents while volunteers receive public blessing (`11:1–2`). Lists Judahite (Perez, Shilonite/Shelah lines), Benjaminite, priestly (`822` + `242` + `128`), Levitical (`284`), and gatekeeper (`172`) households in Jerusalem; temple servants on the Ophel; royal daily provision for singers; Pethahiah as royal liaison (`11:3–24`); Judahite villages from Beersheba to the Valley of Hinnom (`11:25–30`), Benjaminite towns from Geba to Lod/Ono/Valley of Craftsmen (`11:31–35`), and Levitical divisions assigned to Benjamin (`11:36`).
- **Ch. 12 (Priestly Registers & Wall Dedication):** Lists priests and Levites returning with Zerubbabel and Jeshua (`12:1–9`), six-generation high-priestly line from Jeshua to Jaddua (`12:10–11`), heads of priestly houses under Joiakim with a visibly empty slot at Miniamin (`12:12–21`), archival note through Darius the Persian / Johanan (`12:22–26`). Wall dedication with purification and two counter-marching thanksgiving choirs (`12:27–43`): southbound under Ezra past the Fountain Gate to the Water Gate, northbound with Nehemiah past the Broad Wall and Sheep Gate to the Gate of the Guard. Closes with temple storerooms, David/Solomon/Asaph precedents, and daily Levitical/priestly portions (`12:44–47`).
- **Ch. 13 (Reforms & Final Prayers):** Reading of the Book of Moses excludes Ammonites/Moabites (`13:1–3`). Returning in/after the thirty-second year of Artaxerxes, Nehemiah expels Tobiah’s goods from the temple chamber, purifies the rooms, restores neglected Levitical tithes, and appoints four trustworthy treasurers (`13:4–14`). Stops Sabbath winepress work, grain hauling, and Tyrian trading by shutting gates before dusk and appointing Levitical guards (`13:15–22`). Confronts intermarriage with Ashdodite, Ammonite, and Moabite women, cites Solomon’s cautionary fall, expels a grandson of Eliashib married into Sanballat’s house, and restores priestly duties, wood offering, and firstfruits (`13:23–31`), punctuated by four “Remember me/them, O my God!” prayers.

**Stage 1 Blind Flags Carried Into Stage 2:**
1. `11:5` (`son of the Shilonite` vs. `descendant of Shelah`), `11:12` (`the temple` vs. `הַבַּיִת`), `11:17` (Mattaniah’s liturgical office & K/Q), `11:20` (missing `all` in `OLV` vs. `OAV`/`ODV`), `11:23` (referent of `the king`), `11:30` (`encamped` vs. `settled`).
2. `12:14, 16, 46` (K/Q checks), `12:17` (blank slot after Miniamin), `12:22` (`during` vs. `up to`), `12:24` (`command of David` / Davidic mandate), `12:26` (`grandson of Jozadak`), `12:27` (`harps`), `12:37` (`Fountain Gate`), `12:44` (`treasuries`).
3. `13:14, 22, 29, 31` (prayer refrains), `13:15` (`ODV` wording of `בְּיוֹם מִכְרָם צָיִד`), `13:18` (`יָסַף`), `13:23` (double K/Q), `13:24` (`Ashdodite`/`Judahite` vs. `language of Ashdod`/`Judah`), `13:25` (oath ellipsis), `13:27` (`ODV` `hear of you` vs. `OAV`/`OLV` `listen to you`).

---

## Stage 2 — Source Comparison & Lock Verification

| Check | Requirement | Verified Result |
|---|---|---|
| Verse / token counts | `114` vv / `1,322` tokens | `11`: `36 / 378`, `12`: `47 / 471`, `13`: `31 / 473` (**PASS**) |
| Divine names | `H3068 = 0`, `H136 = 0`; `H430 = 3 / 6 / 16 (25)` | `H3068 = 0`, `H136 = 0`, `H430 = 3 / 6 / 16 (25)`; `0` `YHWH`/`Yahweh`/`LORD` in all primary tiers (**PASS**) |
| Poetry / linebreaks | `114/114` `is_poetry: false`, `0` `\n` | `114/114` `is_poetry: false`, `0` `\n` (**PASS**) |
| *Ketiv/Qere* (`6` vv / `7` pairs) | Follow *Qere*, cite both `Ketiv` & `Qere` | `11:17` (`ידיתון`/`יְדוּתוּן`), `12:9` (`וענו`/`וְעֻנִּי`), `12:14` (`למלוכי`/`לִמְלִיכוּ`), `12:16` (`לעדיא`/`לְעִדּוֹא`), `12:46` (`ראש`/`רָאשֵׁי`), `13:23` double Yathir (`אשדודיות`/`אַשְׁדֳּדִיּוֹת` & `עמוניות`/`עַמֳּנִיּוֹת`) — **7/7 verbatim verified** (**PASS**) |
| `LXX-B` blanks (`23` vv) | `11`: `9`, `12`: `14`, all noted | `11:16, 20, 21, 28, 29, 32, 33, 34, 35` (`9`); `12:4, 5, 6, 9, 15, 16, 17, 18, 19, 20, 21, 38, 40, 41` (`14`) — **23/23 accurately noted** (**PASS**) |
| Short verses (`<= 4` tokens) | `22/22` (`11`: `7`, `12`: `15`) in `[0.85, 4.20]` | All `22` verses across `OAV`/`OLV`/`ODV` range `1.00–3.67` (**PASS**) |
| Lexical & refrain locks | `11:5`, `12:24`, `12:27`, `12:37`, `12:44`, `13:14,22,29,31`, `13:18`, `13:24` | `11:5` `OAV`/`OLV` *son of the Shilonite* (`ODV` *descendant of Shelah*); `12:24` *command of David* + note *Davidic mandate*; `12:27` *harps* (`נֶבֶל II`); `12:37` *Fountain Gate*; `12:44` `ODV` *treasuries*; `13:14,22,29,31` *Remember me/them, O my God!* refrains; `13:18` `יָסַף` (*adding* / *bringing even more*); `13:24` `OAV` + note *Ashdodite*/*Judahite* (`OLV`/`ODV` *language of Ashdod*/*Judah*) (**PASS**) |
| Qumran / DSS anti-forgery | `0` authentic DSS citations | `0` mentions of Qumran, DSS, Dead Sea, `4Q`/`1Q`, or Schøyen (**PASS**) |
| Hygiene & punctuation | Zero ASCII quotes, `*`/`_`, meta-leaks, `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, doubled English words; balanced curly quotes | **100% clean** (multi-verse speeches at `13:17–18` and `13:25–27` balanced across chapter/speech; `exegetical_note` mentions of `Yahweh` at `13:1` and `13:26` are legitimate cross-reference citations to `Deut 23` and `2 Sam 12` *Jedidiah*) (**PASS**) |

---

## Surgical Edits Applied

1. **`ch_11.json` — `NEH 11:20` (`literary`):**
   - `dwelt throughout the towns of Judah` → `dwelt throughout all the towns of Judah` (restores omitted `כָּל` in `בְּכָל־עָרֵי יְהוּדָה`, matching `OAV` and `ODV`).
2. **`ch_12.json` — `NEH 12:27` (`exegetical_note`):**
   - `בְּמְצִלְתַּיִם נְבָלִים וּבְכִנֹּרוֹת` → `מְצִלְתַּיִם נְבָלִים וּבְכִנֹּרוֹת` (removes stray prefixed `בְּ` absent in MT).
3. **`ch_13.json` — `NEH 13:15` (`dynamic`):**
   - `So I solemnly warned them about selling food on that day.` → `So I solemnly warned them when they sold food on that day.` (aligns strictly with MT `בְּיוֹם מִכְרָם צָיִד`).
4. **All 3 files (`ch_11.json`, `ch_12.json`, `ch_13.json`):** Stamped `auditor_model` to `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`.

*(Verified no other changes required: `12:17` blank slot, `12:22` `during`/`up to`, `12:26` `grandson of Jozadak`, `13:25` oath structure, and `13:27` Qal/Niphal dual parsing of `הֲנִשְׁמַע` are all transparently handled and accurately annotated.)*
