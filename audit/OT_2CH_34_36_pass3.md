# Pass 3 Blind Back-Translation Audit & Stamp — 2 Chronicles (`2CH`) 34–36 (Batch B10 / Final Book Batch & Milestone H4)

- **Audited Files:** `translations/ot/2CH/ch_34.json` (33 vv), `ch_35.json` (27 vv), `ch_36.json` (23 vv) — **83 prose verses**, **1,410 WLC tokens**
- **Governance:** `CHARTER.md` v2.0, `brief_2CH.md`, `glossary_historical.json`
- **Audit Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 English-only blind extraction of `analytical`/`literary`/`dynamic`; Stage 2 comparison against `data/ot/2CH/ch_34..36.json` MT/WLC tokens, morphology, *Ketiv/Qere*, and Swete `LXX-B`)
- **Final Stamp (`auditor_model` on ch. 34, 35, 36):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final Verification:** `python pipeline/verify_historical.py 2CH` → **`Chapters: 36 | Verses: 822 | auditor_model: 36/36 | Status: PERFECT (0 errors, 0 warnings)`**

---

## Stage 1 — Blind Back-Translation Summary (English Only, No Source Access)

- **Chapter 34 (Josiah’s Reform & Huldah’s Oracle, 33 vv):**
  - Josiah ascends at 8, reigns 31 years; seeks David’s God in year 8, purges Judah/Jerusalem in year 12 (high places, Asherah poles, carved and cast images; incense altars cut down above Baal altars; idols crushed and scattered on sacrificers’ graves; priests’ bones burned on altars; same across Manasseh, Ephraim, Simeon to Naphtali in their ruins, then returns to Jerusalem).
  - Year 18: temple repair commissioned via Shaphan, Maaseiah, and Joah; silver delivered to Hilkiah; Levites skilled with music oversee laborers. Hilkiah finds the Book of the Law given through Moses; Shaphan reads it before Josiah, who tears his garments and dispatches five envoys to inquire of Yahweh.
  - Huldah’s oracle (`34:22–28`): declares unstoppable wrath for forsaking Yahweh and offering to other gods (`34:25`), then spares Josiah from witnessing the disaster because his heart was tender/responsive and he humbled himself before God / before me, tore his garments, and wept (`34:27–28`). Covenant renewal in temple (`34:29–33`); abominations removed across Israel.
  - *Blind flags carried into Stage 2:* `34:5` `ODV` “pagan priests” gloss; `34:6` verbless fragment linking into `34:7`; `34:9` Levites vs. envoys referent for “returned”; `34:27` doubled “humbled yourself” and 3rd→1st-person shift; `34:33` doubled verb “to serve—[even] to serve” in `OAV`.
- **Chapter 35 (Josiah’s Passover & Megiddo, 27 vv):**
  - Passover kept on the 14th of the 1st month (`35:1`); priests appointed, Levites instructed to place the holy ark in Solomon’s house and organize by ancestral divisions per David’s writing and Solomon’s document (`35:2–6`). Royal and official donations total 37,600 lambs/kids and 3,800 cattle (`35:7–9`). Slaughter, blood-dashing/sprinkling, skinning, burnt offerings, roasting Passover lambs, boiling holy offerings, serving lay people, then priests, singers, and gatekeepers (`35:10–17`). Unmatched since Samuel; 18th year (`35:18–19`).
  - Neco marches to Carchemish; warns Josiah that God ordered him to hurry and not to oppose God (`35:20–21`). Josiah disguises himself, ignores Neco’s words from God’s mouth, is shot at Megiddo, transferred to his second chariot, dies and is buried in Jerusalem (`35:22–24`). Jeremiah chants a lament; male/female singers commemorate Josiah; recorded in the Laments (`35:25`). Closing regnal summary (`35:26–27`).
  - *Blind flags carried into Stage 2:* `35:8–9` `OAV` bare numerals vs. `OLV`/`ODV` supplied “lambs and kids/goats”; `35:11` `ODV` explicit subject “The Levites”; `35:24` `ODV` “war chariot” / “mourned deeply”; `35:21` addressee gender.
- **Chapter 36 (Final Kings, Exile & Cyrus’s Edict, 23 vv):**
  - Jehoahaz (23, 3 mos) deposed by Egypt, fined 100 talents silver + 1 talent gold, taken to Egypt; Eliakim renamed Jehoiakim (`36:1–4`). Jehoiakim (25, 11 yrs, evil); Nebuchadnezzar binds him in bronze chains, takes temple vessels to his palace/temple in Babylon (`36:5–8`). Jehoiachin (8, 3 mos 10 days, evil); exiled in spring with precious vessels; Zedekiah (“brother”/“relative”) installed (`36:9–10`). Zedekiah (21, 11 yrs, evil) refuses Jeremiah, rebels against oath sworn by God, stiffens neck (`36:11–13`). Leading priests and people multiply unfaithfulness, defile temple, mock messengers until wrath rises beyond remedy (`36:14–16`). Chaldean king kills young men in sanctuary, spares none, loots vessels/treasures, burns temple and palaces, destroys wall, exiles survivors to serve until Persia rises—fulfilling Jeremiah’s 70-year Sabbath rest (`36:17–21`).
  - Cyrus’s first year: Yahweh stirs Cyrus to issue oral and written edict commissioning return to build the Jerusalem house, ending on “may Yahweh his God be with him, and let him go up!” (`36:22–23`).
  - *Blind flags carried into Stage 2:* `36:2, 4` `OAV` `Joahaz` vs. `OLV`/`ODV` `Jehoahaz`; `36:5, 9, 12` `OLV` “in the sight of Yahweh” vs. `34:2` “in the eyes of Yahweh”; `36:7` `OLV` “palace” vs. `ODV` “temple”; `36:10` “brother” vs. “relative”; `36:17` `ODV` explicit subject “God”.

---

## Stage 2 — Source Comparison & Lock Verification

| Check | Requirement | Verified Result |
|---|---|---|
| Verse / token counts | `33 / 27 / 23` vv (`83` total); `613 / 431 / 366` tokens (`1,410`) | **PASS** (`33 / 27 / 23`; `613 / 431 / 366`) |
| `H3068` (`YHWH` / `Yahweh`) | `22 / 9 / 16` (`47` total), `0` `LORD` | **PASS** (`OAV`: `22 / 9 / 16`; `OLV`: `22 / 9 / 16`; `ODV`: `22 / 9 / 16`; `0` `LORD`) |
| `H430` / `H136` | `H430`: `11 / 5 / 10`; `H136`: `0` | **PASS** (`11 / 5 / 10`; `0`) — running note indices verified |
| Poetry / newlines | `83/83` `is_poetry: false`, `0` `\n` (incl. `36:23`) | **PASS** |
| Paragraph starts | Match `is_paragraph_start` in data JSON | **PASS** (`34`: `[1,8,22,23,24,27,29]`; `35`: `[1,7,8,19,25]`; `36`: `[1,5,9,11,20,22,23]`) |
| Masoretic *Ketiv/Qere* (`8/8`) | Follow *Qere* & cite both `Ketiv` and `Qere` | **PASS** (`34:5, 34:6` [full two-word *Ketiv* `בהר בתיהם` cited!], `34:9` [intransitive *returned*], `34:22, 34:25, 35:3, 35:9, 36:17`) |
| Specific locks | `34:4, 7` *incense altars*; `34:10` `OAV` *in*; `34:25` plural *other gods*; `35:21` masculine `2ms` (`וָלָךְ`); `35:25` *the Laments*; `36:9` MT age `8`; `36:14` *leading priests*; `36:23` ends on `וְיָעַל` (*go up!*) | **PASS** (all confirmed verbatim) |
| Swete `LXX-B` expansions | Document `35:19; 36:2, 4, 5, 8, 22, 23` (and `36:20` Medes) | **PASS** (verified against raw Swete Greek strings, incl. `35:19 [1]–[4]`, `36:2 [1]–[3]`, `36:4 [1]`, `36:5 [1]–[4]`, `36:8` `ἐν γανοζαὴ`, `36:22` dropped `Κύρου`, `36:23` `ἔσται`) |
| Qumran / DSS citations | **`0`** (only `4Q118` covers `28:27–29:3`) | **PASS** (`0` hits) |
| Hygiene & Typography | Zero internal filenames, raw XML/OSHB tags, meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`), ASCII quotes, stray `*`/`_`, `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, doubled words; 100% balanced curly quotes | **PASS** (full-chapter quote stacks balanced across all 3 chapters & tiers; 2 ASCII ellipsis typos fixed below) |

*(Evaluation of Stage 1 blind flags: `34:5` “pagan priests”, `34:6` verbless fragment, `34:9` Levites referent, `34:27` doubled `כָּנַע` & person shift, `34:33` doubled verb `וַיַּעֲבֵד ... לַעֲבוֹד`, `35:8–9` bare numerals in `OAV` vs. supplied nouns in `OLV`/`ODV`, `35:11` Levites subject & `35:24` `ODV` wording, `36:2, 4` `Joahaz`/`Jehoahaz`, `36:7` `palace`/`temple` ambiguity noted, `36:10` `brother`/`relative` noted, `36:17` `ODV` subject “God” — all faithful and properly calibrated by tier.)*

---

## Surgical Edits Applied

1. **`ch_34.json` — `34:15` `exegetical_note`:** Replaced two ASCII spaced ellipses (` ... `) with proper typographic ellipses (` … `, `U+2026`).
2. **`ch_34.json` — `34:21` `exegetical_note`:** Replaced one ASCII spaced ellipsis (` ... `) with proper typographic ellipsis (` … `, `U+2026`).
3. **`ch_36.json` — `36:5, 36:9, 36:12` `literary` (`OLV`):** Harmonized `בְּעֵינֵי יְהוָה` from `in the sight of Yahweh` → **`in the eyes of Yahweh`** to match `OLV` consistency across `2CH 28:1; 29:2, 6; 33:2, 6, 22; 34:2` (while `ODV` consistently uses `in the sight of Yahweh`).
4. **`ch_34.json`, `ch_35.json`, `ch_36.json`:** Stamped exact `auditor_model` string.

---

## Whole-Book Verification Result (`2CH` / Milestone H4)

```text
=== 2CH VERIFICATION ===
Chapters: 36 | Verses: 822 | auditor_model: 36/36
Divine Name tokens: H3068=384, H3069=0 | OAV YHWH=384, OLV Yahweh=384, ODV Yahweh=384
Poetry: 5/5 | Sheol: 0/0 | Skin-disease: 4/4 | K/Q noted: 38/38 (38 pairs)
Status: PERFECT (0 errors, 0 warnings)
```
