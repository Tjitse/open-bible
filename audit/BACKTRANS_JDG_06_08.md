# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — Judges 6–8 (`JDG 6–8`, The Gideon Cycle)

- **Audit Phase:** Pass 3 (Strict Two-Stage Blind Back-Translation, Source Reconciliation, Surgical Fixes & Final Certification)
- **Scope:** `JDG 6–8` (`3` chapters, `100` prose verses, `1,710` WLC/OSHB tokens)
- **Stage 1 Blind Scratch Log:** `<local-path>` (extracted strictly from `verse`, `literary`, and `dynamic` ONLY — zero Hebrew, zero `OAV`, zero `exegetical_note`, zero briefs, zero prior audit files)
- **Files Audited, Edited & Stamped:**
  - `json/ot/JDG/ch_06.json` (`1` surgical edit + `auditor_model` stamp)
  - `json/ot/JDG/ch_07.json` (`2` surgical edits + `auditor_model` stamp)
  - `json/ot/JDG/ch_08.json` (`4` surgical edits + `auditor_model` stamp)
  - **Total:** **`7` surgical edits** (`6 OLV`, `1 ODV`)
- **`auditor_model` Stamp (ALL 3 Chapters):**
  `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on ALL 3 chapters (`JDG 6`, `JDG 7`, `JDG 8`).

---

## 1. Final Quantitative Verification Matrix

| Metric | `JDG 6` | `JDG 7` | `JDG 8` | Total (`JDG 6–8`) | Status |
|---|---:|---:|---:|---:|---|
| Verses (all `is_poetry: false`, `0` `\n`) | 40 | 25 | 35 | **100** | PASS |
| `H3068` (`יְהוָה`) | 26 | 9 | 4 | **39** | PASS |
| `H3069` (`יְהוִה`, `6:22`) | 1 | 0 | 0 | **1** | PASS |
| Total Tetragrammaton (`OAV` / `OLV` / `ODV`) | `27 / 27 / 27` | `9 / 9 / 9` | `4 / 4 / 4` | **`40 / 40 / 40`** | PASS |
| All-caps `LORD` occurrences | 0 | 0 | 0 | **0** | PASS |
| `is_poetry: true` / `\n` line breaks | `0 / 0` | `0 / 0` | `0 / 0` | **`0 / 0`** | PASS |
| ASCII quotes (`'` / `"`) across all fields | 0 | 0 | 0 | **0** | PASS |
| Stray `*` or `_` in `exegetical_note` | 0 | 0 | 0 | **0** | PASS |
| `shall` / contractions in `ODV` | `0 / 0` | `0 / 0` | `0 / 0` | **`0 / 0`** | PASS |
| Single `[...]` brackets in `OLV` / `ODV` | `0 / 0` | `0 / 0` | `0 / 0` | **`0 / 0`** | PASS |
| `behold` in `OLV` / `ODV` | `0 / 0` | `0 / 0` | `0 / 0` | **`0 / 0`** | PASS |
| `check_curly_balance` (`OAV`, `OLV`, `ODV`) | `[[], [], []]` | `[[], [], []]` | `[[], [], []]` | **`100%` balanced** | PASS |
| `export_bible.audit_ot_chapter` | `0 err, 0 warn` | `0 err, 0 warn` | `0 err, 0 warn` | **`0 err, 0 warn`** | PASS |
| `auditor_model` stamped identically | YES | YES | YES | **3 / 3** | PASS |

---

## 2. Hard-Lock Preservation Audit

- **`6:12` `OLV`:** `mighty warrior of valor` preserved.
- **`6:15` standalone `H136` (`אֲדֹנָי`):** `Lord` in `OAV`, `OLV`, and `ODV` preserved (contrasted with human `H113` `אֲדֹנִי` in `6:13`).
- **`6:22` compound `H136 + H3069` (`אֲדֹנָי יְהוִה`):** `Lord YHWH` (`OAV`) / `Lord Yahweh` (`OLV`) / `Sovereign Yahweh` (`ODV`) preserved (`3×` Tetragrammaton in `6:22`).
- **`6:24` altar name (`H3068 + H7965`):** `Yahweh Is Peace` (`OLV`/`ODV`) / `YHWH [Is] Peace` (`OAV`) preserved (`2×` Tetragrammaton).
- **All `3` *Ketiv/Qere* verses (`6:5, 7:13, 7:21`):** Primary tiers follow *Qere* (`came`, `round loaf`, `fled`) and notes retain explicit `Ketiv` + `Qere` documentation.
- **Battle cries (`7:18` vs `7:20`):** Exact distinction preserved (`‘For Yahweh and for Gideon!’` vs `“A sword for Yahweh and for Gideon!”`).
- **Chapter 8 locks:** `8:22–23` `rule` (`מָשַׁל`); `8:27` `ephod` (`אֵפוֹד`) + `prostituted themselves` (`זָנָה`) + `snare`/`trap` (`מוֹקֵשׁ`); `8:35` `loyal kindness` (`חֶסֶד`).
- **Qumran DSS bounds:** Untouched from Pass 2A (`4Q49` strictly `6:2–6, 11–13`, noting `6:7–10` omission; `1Q6` strictly `6:20–22` and disputed fragment `8:1`).

---

## 3. Itemized Surgical Edits Applied in Pass 3 (`7` Total)

| # | Ref | Field | Before | After | Blind Flag & Source Justification |
|---:|---|---|---|---|---|
| 1 | `6:28` | `literary` (`OLV`) | `At daybreak, when the townsmen got up early, there lay Baal’s altar demolished, the Asherah pole beside it cut down, and the second bull offered up on the newly built altar.` | `At daybreak, when the townsmen got up early, they found Baal’s altar demolished, the Asherah pole beside it cut down, and the second bull offered up on the newly built altar.` | **English zeugma:** `there lay ... the second bull offered up` read awkwardly; `they found` removes the zeugma while keeping `OLV` free of `behold` and distinct from `ODV` (`they saw that ... had been`). |
| 2 | `7:8` | `literary` (`OLV`) | `So the men took the people’s provisions and their ram’s horns in hand. Gideon dismissed all the other men of Israel, each to his tent, while holding fast to the three hundred. Below him in the valley lay Midian’s camp.` | `So the three hundred took the people’s provisions and their ram’s horns in hand. Gideon dismissed all the other men of Israel, each to his tent, while holding fast to the three hundred. Below him in the valley lay Midian’s camp.` | **Subject ambiguity:** Blind read flagged `So the men` as ambiguous immediately after `all the rest of the people` in `7:7`. Naming `the three hundred` aligns `OLV` with both `ODV` and its own `exegetical_note` (`max OLV/ODV overlap = 6w`). |
| 3 | `7:20` | `literary` (`OLV`) | `Then all three companies sounded their ram’s horns and broke their jars. Left hand gripping torch and right hand holding horn to blow, they thundered out, “A sword for Yahweh and for Gideon!”` | `Then all three companies sounded their ram’s horns and broke their jars. With torch gripped in the left hand and ram’s horn in the right to blow, they thundered out, “A sword for Yahweh and for Gideon!”` | **Lexical consistency:** Every other `H7782` (`שׁוֹפָר`) in `JDG 6–8` (`6:34; 7:8, 16, 18[2×], 19, 20a, 22`) renders `ram’s horn(s)`. Restores `ram’s horn` while preserving rhythmic energy and locked battle cry. |
| 4 | `8:5` | `literary` (`OLV`) | `He said to Succoth’s townsmen, “Please share some loaves of bread with the men marching behind me; they are spent, and I am chasing Zebah and Zalmunna, kings of Midian.”` | `He said to Succoth’s townsmen, “Please give loaves of bread to the men marching behind me; they are spent, and I am chasing Zebah and Zalmunna, kings of Midian.”` | **Lexical fidelity:** MT `תְּנוּ־נָא כִּכְּרוֹת לֶחֶם` uses `נָתַן` (`H5414` = *give*, echoed in `8:6, 15`), not *share*, and omits `some`. Drops `OLV`/`ODV` overlap to `5w` (`loaves of bread to the`). |
| 5 | `8:18` | `literary` (`OLV`) | `Then he questioned Zebah and Zalmunna: “What manner of men were they whom you killed at Tabor?” They answered, “Like you, so were they—every single one carried the bearing of a king’s sons.”` | `Then he questioned Zebah and Zalmunna: “What manner of men were they whom you killed at Tabor?” They answered, “Like you, so were they—each one carried the likeness of a king’s son.”` | **Grammar mismatch:** Blind read caught singular/plural clash (`every single one ... of a king’s sons`). `each one carried the likeness of a king’s son` fixes agreement, preserves `מֶלֶךְ` (`king’s`), renders `תֹּאַר` accurately, and keeps `OLV`/`ODV` overlap at `4w`. |
| 6 | `8:26` | `dynamic` (`ODV`) | `The gold rings he requested weighed seventeen hundred shekels—not counting the crescent ornaments, the pendants, the purple robes worn by the Midianite kings, or the chains around their camels’ necks.` | `The gold earrings he requested weighed seventeen hundred shekels—not counting the crescent ornaments, the pendants, the purple robes worn by the Midianite kings, or the chains around their camels’ necks.` | **Internal `ODV` inconsistency:** Blind read caught `ODV` using `earring/earrings` for `H5141` (`נֶזֶם`) in `8:24–25` then reverting to `rings` in `8:26`. Aligns `ODV` uniformly to `earring/earrings` across `8:24–26` (matching Swete LXX [B] `ἐνώτιον`), while `OAV`/`OLV` remain uniformly `ring/rings`. |
| 7 | `8:35` | `literary` (`OLV`) | `nor did they show loyal kindness to Jerubbaal’s house—that is, Gideon—according to all the good he had done for Israel.` | `nor did they act with loyal kindness toward the household of Jerubbaal—that is, Gideon—according to all the good he had done for Israel.` | **Misplaced apposition:** Blind read caught `house—that is, Gideon—` attaching the apposition to `house` instead of `Jerubbaal`. Placing `Jerubbaal—that is, Gideon—` directly mirrors MT `בֵּית יְרֻבַּעַל גִּדְעוֹן`; `act with` literally reflects `עָשָׂה` (`H6213`) and keeps `OLV` cleanly differentiated from `ODV` (`show ... to the family`). |

---

## 4. Stage 1 Blind Flags Reconciled & Retained Without Edit

All remaining Stage 1 blind flags were reconciled directly against `data/ot/JDG/ch_06..08.json`, Swete LXX (B), and the apparatus notes and confirmed **source-accurate / intentionally differentiated**:

- **`6:25`** (`OLV` literal conjunction `and the second bull` vs `ODV` epexegetical single-bull reading `—that is, the second bull`): Intentionally diverges across tiers and is transparently documented in `exegetical_note`.
- **`6:2, 4, 5, 6, 10, 11, 13–15, 17, 19–21, 27, 31, 33–35`:** Verified accurate — notably `6:5` WLC tense shift (`yiqtol` → *Qere* `weqatal` → `wayyiqtol`), `6:6` `וַיִּדַּל` (`ἐπτώχευσεν` in LXX B), `6:13–14` `כַּף` (`grasp`) vs `יָד` (`hand`), `6:13` `H113` vs `6:15` `H136`, `6:17` `נָא` (`please`), `6:20` `מַלְאַךְ הָאֱלֹהִים`, `6:21` `מִשְׁעֶנֶת` (`walking staff`), `6:34` `לָבְשָׁה אֶת־גִּדְעוֹן` (`clothed itself with Gideon`), and `6:35` `לִקְרָאתָם`.
- **`7:3, 4, 5, 6, 7, 10, 18, 19, 22, 25`:** Verified accurate — notably `7:3` MT/LXX (B) `Mount Gilead`, `7:4` `צָרַף` (`refine`), `7:5` intentional MT ellipsis preserved in `OLV` and resolved in `ODV`, `7:18` Hebrew sg. `בַּשּׁוֹפָר` vs pl. `בַּשּׁוֹפָרוֹת`, `7:22` geographic order, and `7:25` 3mp Ephraimite subject.
- **`8:2, 3, 6, 9, 11, 12, 13, 14, 16, 21, 24, 27, 31`:** Verified accurate — notably `8:6` `כַּף ... בְּיָדֶךָ`, `8:16` MT `וַיֹּדַע` (`taught ... a lesson`, vs LXX B `וַיָּדָשׁ`), `8:24` `ODV` clarifier `The defeated foes` for `לָהֶם`, and `8:27` `Out of it` / `the gold` referring to the gold shekels of `8:26`.

---

## 5. Final Sign-Off

**CERTIFIED PASS 3 COMPLETE (`JDG 6–8`, 100 prose verses, `0 errors, 0 warnings`).**
All three chapter files (`ch_06.json`, `ch_07.json`, `ch_08.json`) are stamped with `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` and pass every Charter v2.0 quantitative, structural, textual, and literary gate.
