# Pass 3 Audit Report — 2 Chronicles (`2CH`) Chapters 12–16 (`B4`)

- **Scope:** `2CH` ch 12 (`16` vv), 13 (`23` vv), 14 (`14` vv), 15 (`19` vv), 16 (`14` vv) — **`86` prose verses / `1,344` WLC tokens**
- **Target Files Audited & Stamped:** `translations/ot/2CH/ch_12.json` – `ch_16.json`
- **Auditor Stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Gate (`export_bible.audit_ot_chapter`):** **`([], [])` on all 5 chapters (`5/5` PASS)**

---

## 1. Stage 1 — Blind Back-Translation Summary (No Source Hebrew/LXX Read)

All 86 verses across `OAV`, `OLV`, and `ODV` were extracted and read independently prior to inspecting `data/ot/2CH/ch_12..16.json` or `brief_2CH.md`.

1. **Shishak’s Invasion (`ch 12`):** Rehoboam consolidates rule, abandons Yahweh’s law with all Israel; Shishak invades in year 5 with 1,200 chariots, 60,000 horsemen, Libyans, Sukkiim, and Cushites, taking fortified towns up to Jerusalem. Shemaiah declares measure-for-measure abandonment (*“You have abandoned me, so I too/also have abandoned you”*). Leaders of Israel and the king humble themselves (*“Yahweh is righteous”*). Yahweh withholds total destruction, granting a small/partial deliverance while imposing vassalage to contrast divine vs. human service. Shishak plunders temple and palace, including Solomon’s gold shields, replaced with bronze shields carried by the royal guard. Yahweh’s *anger* turns away; Rehoboam rules 17 years from age 41, does evil by not committing his heart to seek Yahweh, fights Jeroboam continually, dies, and is succeeded by Abijah.
   - *Blind flags raised:* `12:5` ODV *too* vs. *also*; `12:7` ODV omitted qualifier (*small/limited*) on *deliverance*; `12:12` ODV narrowed open object of *destroy* exclusively to *he*; `12:15` ODV *throughout their reigns* (chronological mismatch with Jeroboam outliving Rehoboam).
2. **Abijah’s Speech (`13:4–12`):** From Mount Zemaraim, Abijah reminds Jeroboam and Israel of Yahweh’s perpetual covenant of salt with David’s line. He casts Jeroboam’s rebellion as backed by worthless scoundrels overpowering an inexperienced, fainthearted Rehoboam. He dismisses Israel’s numbers and golden calves made as *gods*, condemns their expulsion of Aaronic priests and Levites in favor of priests consecrated with a young bull and seven *rams* for *not gods*, and contrasts Judah’s faithful Aaronic temple liturgy (burnt offerings, fragrant incense, rows of bread on the pure table, gold lampstand tended evening by evening). God stands at Judah’s head with battle trumpets; fighting Yahweh will fail.
   - *Blind flags raised (ch 13):* `13:14` ODV *looked back* vs. *turned around*; `13:17` ODV softened *great slaughter* to *heavy losses*.
3. **Asa’s Reforms & Prayer (`14:1–14`, esp. `14:10`):** Asa removes foreign altars, high places, stone pillars, Asherah poles, and *incense altars* from all cities of Judah, commands obedience to Yahweh’s law, fortifies cities during ten years of peace, and fields 580,000 troops (300,000 Judah, 280,000 Benjamin). Facing Zerah the Cushite’s army of a million men and 300 chariots at Mareshah, Asa prays (`14:10`): *none besides you* can help the powerless against the mighty; we rely on you and march in your name; do not let mortal man / mere mortals prevail against you. Yahweh routes the Cushites; pursued to Gerar, they fall until they *could not recover*. Judah plunders Gerar’s surrounding towns and nomadic livestock camps, taking sheep and goats and camels.
   - *Blind flags raised:* `14:10` ODV *mere mortals* (collective plural rendering of *ʾĕnôš* — judged natural dynamic English, kept).
4. **Azariah’s Oracle (`15:2–7`):** Spirit-empowered Azariah son of Oded warns Asa, Judah, and Benjamin of covenant reciprocity: Yahweh is with you while you stay with him; seek him and he will be found; abandon him and he will abandon you. Long periods without the true God, a teaching priest, or law bred turmoil and mutual destruction of nations and cities, yet turning to Yahweh in distress always met his responsiveness. Closing charge: stay strong, do not let hands grow limp / lose heart; your labor will be rewarded.
   - *Blind flags raised (ch 15):* `15:8` abrupt shift from *Azariah son of Oded* (`15:1`) to *Oded the prophet* (famous textual crux — accurately annotated); `15:11` OLV rendered *ṣōʾn* as *sheep* rather than *sheep and goats* (inconsistent with `14:14` OLV and `15:11` OAV/ODV); `15:16` ODV *grandmother* Maacah (accurate biological clarification of *ʾēm*, kept).
5. **Hanani’s Rebuke (`16:7–9`):** Hanani the seer indicts Asa for relying on Aram instead of Yahweh, forfeiting the Aramean army from his grasp. He recalls Asa’s past victory over the Cushites and Libyans through reliance on Yahweh and delivers the axiom: Yahweh’s eyes range throughout the whole earth to show himself strong / lend his strength to those whose hearts are *wholly devoted* (`OLV`) / *wholeheartedly loyal* (`ODV`) to him. Asa has acted foolishly and will face wars from now on.
   - *Blind flags raised (ch 16):* `16:14` singular *tomb* (`OLV`/`ODV`) vs. plural *his tombs* (`OAV`) — accurately annotated as rock-cut multi-chambered tomb complex.

---

## 2. Stage 2 — Quantitative, Textual-Critical & Lock Verification

| Chapter | Verses | WLC Tokens | `H3068` (MT / OAV / OLV / ODV) | `H430` | `H136` | `LORD` | `is_poetry` | `\n` | K/Q (v/p) | Swete LXX Alignment |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---|
| 12 | 16 | 253 | 11 / 11 / 11 / 11 | 0 | 0 | 0 | 0/16 | 0 | 0/0 | 16/16 (1:1) |
| 13 | 23 | 363 | 11 / 11 / 11 / 11 | 10 | 0 | 0 | 0/23 | 0 | 2/2 | 22/23 (`13:23` = Swete `14:1`) |
| 14 | 14 | 217 | 11 / 11 / 11 / 11 | 6 | 0 | 0 | 0/14 | 0 | 0/0 | 14/14 (`-1` shift; `14:n` = Swete `14:n+1`) |
| 15 | 19 | 252 | 10 / 10 / 10 / 10 | 8 | 0 | 0 | 0/19 | 0 | 0/0 | 19/19 (1:1) |
| 16 | 14 | 259 | 5 / 5 / 5 / 5 | 1 | 0 | 0 | 0/14 | 0 | 0/0 | 14/14 (1:1) |
| **Total** | **86** | **1,344** | **48 / 48 / 48 / 48** | **25** | **0** | **0** | **0/86** | **0** | **2/2** | **Verified** |

### Verified Locks & Apparatus Checks
- **Divine Names:** Exact `H3068` parity (`11/11/11/10/5`) per verse and per chapter: `YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, **`0` all-caps `LORD`** across all fields. (`13:6` lowercase `lord` properly renders human master `אֲדֹנָיו`.)
- **Prose Lock:** `86/86` `is_poetry: false`, `0` `\n` characters.
- **Masoretic *Ketiv/Qere* (`2/2`):**
  - `13:14` (`מחצצרים` / **`מַחְצְרִים`**) — follows *Qere* (*sounding trumpets*), both cited in note.
  - `13:19` (`עפרון` / **`עֶפְרַיִן`**) — follows *Qere* (*Ephrain*), both cited in note.
- **Specific Lexical & Textual Locks:**
  - `12:5` *also* (`וְאַף־אֲנִי`) — verified across all 3 tiers after ODV edit below.
  - `12:12` *anger* (`אַף־יְהוָה`, `H639` false `HTa` mis-tag) — all 3 tiers render *anger*; note explicitly corroborates with Swete `ὀργὴ Κυρίου`.
  - `13:3` *pisqa* — mid-verse `pisqa beʾemtsaʿ pasuq` accurately explained in note.
  - `13:8–9` plural *gods* (`H430`) & *rams* (`H352`) — verified across all 3 tiers; `no-gods` / `not gods` preserved at `13:9`.
  - `13:22` *midrash* (`H4097`) — preserved in `OAV` (`[midrash]`) and explained in note (`treatise/commentary/inquiry`).
  - `13:23` & `ch 14` `-1` Swete versification shift — every note in `ch 14` (`14:1–14`) cites its exact Swete/English equivalent (`14:2–15`), programmatic Greek-string check confirmed **`0` shifted Greek citations**, and `14:14` verbatim quotes Swete `14:15` including **`τοὺς Ἀμαζονεῖς`**.
  - `14:4` *incense altars* (`H2553`) — verified across all 3 tiers; epigraphic note included.
  - `14:10` *none besides you* — `OAV` *none beside you*, `OLV` *none besides you*, `ODV` *no one besides you*.
  - `14:12` *could not recover* (`מִחְיָה`) — verified in `OLV` & `ODV` (`OAV`: *no survival for them*).
  - `16:9` *wholeheartedly loyal* (`שָׁלֵם אֵלָיו`) — verified in `ODV` (`OLV`: *wholly devoted*, `OAV`: *whole toward him*).
- **Chronological Cross-Reference Check:** `15:1` → `15:8` and `16:1` → `15:19` both resolve cleanly and accurately.
- **Qumran / DSS:** **`0`** Qumran/DSS citations anywhere across `ch 12–16` (strictly respecting `4Q118` extant bounds `28:27–29:3`).
- **Public Note & Quote Hygiene:**
  - `0` straight ASCII quotes (`'`, `"`) across all 86 × 4 fields.
  - `100%` balanced curly double quotes (`“`/`”`, paired cleanly across multi-verse speeches `12:7–8`, `13:4–12`, `15:2–7`, `16:7–9`) and curly single quotes (`‘`/`’`, state-machine verified).
  - `0` stray markdown (`*`/`_`), `0` internal filenames, raw XML/OSHB tags, or meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `HTa`, `Sp2fs`, `Pass 0–3`).
  - `0` `behold`, `shall`, contractions, single `[...]`, doubled words, or double spaces in `OLV`/`ODV`.

---

## 3. Itemized Surgical Edits Applied (`7` Text Fixes + `5` Auditor Stamps)

1. **`2CH 12:5` (`dynamic`):** `"so I too have abandoned you"` → `"so I also have abandoned you"` — aligns *also* across all three tiers with emphatic `וְאַף־אֲנִי`.
2. **`2CH 12:7` (`dynamic`):** `"I will grant them a measure of deliverance,"` → `"I will grant them a limited measure of deliverance,"` — restores the qualifying force of `כִּמְעַט` (Swete `ὡς μικρὸν`) omitted in ODV.
3. **`2CH 12:12` (`dynamic`):** `"Because Rehoboam humbled himself, Yahweh’s anger turned away from him, and he was not completely destroyed."` → `"Because Rehoboam humbled himself, Yahweh turned his anger away from him and withheld complete destruction."` — preserves the open/unspecified object of `וְלֹא לְהַשְׁחִית לְכָלָה` rather than narrowing exclusively to Rehoboam (cf. `12:7` *them* and `12:12b` *in Judah*).
4. **`2CH 12:15` (`dynamic`):** `"throughout their reigns."` → `"throughout Rehoboam’s reign."` — corrects chronological imprecision (Jeroboam outlived Rehoboam by ~5 years), matching `כָּל־הַיָּמִים` and Swete `πάσας τὰς ἡμέρας`.
5. **`2CH 13:14` (`dynamic`):** `"When the men of Judah looked back and saw"` → `"When the men of Judah turned around and saw"` — closer to `וַיִּפְנוּ` (turning to confront the encirclement front and rear).
6. **`2CH 13:17` (`dynamic`):** `"inflicted heavy losses on them,"` → `"inflicted a crushing blow on them,"` — restores the force of cognate `וַיַּכּוּ ... מַכָּה רַבָּה` without modern military euphemism.
7. **`2CH 15:11` (`literary`):** `"seven hundred oxen and seven thousand sheep."` → `"seven hundred oxen and seven thousand sheep and goats."` — restores exact lexical rendering of `צֹאן` (`H6629`), consistent with `14:14` `OLV` and `15:11` `OAV`/`ODV`.
8. **Stamp (`ch_12.json` – `ch_16.json`):** Set `auditor_model` to `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`.

---

## 4. Final Verification

```text
2CH 12: ([], [])
2CH 13: ([], [])
2CH 14: ([], [])
2CH 15: ([], [])
2CH 16: ([], [])
ALL CLEAN & STAMPED: True
```
