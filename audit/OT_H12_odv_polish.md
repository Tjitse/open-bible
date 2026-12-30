# OT Batch H12 ODV Polish Audit — 1 Kings 8–14

**Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/1KI/ch_08.json` through `ch_14.json` (7 chapters, 264 verses).  
**Division Glossary:** `reader\data\HISTORICAL_glossary.json`  
**Source Hebrew:** `data\ot\1KI\ch_08.json`–`ch_14.json`

---

## Section 1: Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were hashed before and after editing. Every chapter matches **100% identically**.

| Chapter | Before Non-`dynamic` SHA-256 | After Non-`dynamic` SHA-256 | Match |
| --- | --- | --- | :---: |
| `ch_08.json` | `62d810a69b895f48b04b6e4601a1718e5f7daf0fb66cc54270b2ee31ffc009c6` | `62d810a69b895f48b04b6e4601a1718e5f7daf0fb66cc54270b2ee31ffc009c6` | PASS |
| `ch_09.json` | `2cc84f626849e4f371730f59a7297fb596ef575d46cfea6d3ca546d8b68261eb` | `2cc84f626849e4f371730f59a7297fb596ef575d46cfea6d3ca546d8b68261eb` | PASS |
| `ch_10.json` | `1f23e94e674bfc5cced08c364fea2ac28b94b1c2ccaf06eb2bb69fb95dc50eba` | `1f23e94e674bfc5cced08c364fea2ac28b94b1c2ccaf06eb2bb69fb95dc50eba` | PASS |
| `ch_11.json` | `f5b33b3920e04a2c960d946e7ce28710cdd24c9c08481db12cc89bfd362f91de` | `f5b33b3920e04a2c960d946e7ce28710cdd24c9c08481db12cc89bfd362f91de` | PASS |
| `ch_12.json` | `394c25d1d53bb7ea6cdeda2444e95e3b189dca7a8678869c51710297d095cc99` | `394c25d1d53bb7ea6cdeda2444e95e3b189dca7a8678869c51710297d095cc99` | PASS |
| `ch_13.json` | `9ad697f4c52c783a172daf3f76bf450e6d78bed8b5c279c709eed23d5dc7a9b0` | `9ad697f4c52c783a172daf3f76bf450e6d78bed8b5c279c709eed23d5dc7a9b0` | PASS |
| `ch_14.json` | `c0c12bb6974f51e9fbc118274e75bb2f4183243f27258568731b0af50a808c4f` | `c0c12bb6974f51e9fbc118274e75bb2f4183243f27258568731b0af50a808c4f` | PASS |
| **Combined** | `e1eb3acca74c13518217a08b596869f3a90037d4e84057820dcb44ae7acd1f2d` | `e1eb3acca74c13518217a08b596869f3a90037d4e84057820dcb44ae7acd1f2d` | **PASS** |

---

## Section 2: Per-Chapter Quantitative Metrics

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta | `;` (B→A) | `—` (B→A) | `≥32w` (B→A) | Ratio Min–Max | Audit E/W |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: |
| `1KI 8` | 66 | 2,011 | 1,945 | 1,680 | -265 | 6 → 0 | 20 → 0 | 24 → 0 | `1.17–2.21` | `0 / 0` |
| `1KI 9` | 28 | 762 | 725 | 624 | -101 | 1 → 0 | 9 → 0 | 5 → 0 | `1.00–1.78` | `0 / 0` |
| `1KI 10` | 29 | 800 | 801 | 667 | -134 | 3 → 0 | 4 → 0 | 4 → 0 | `0.93–2.00` | `0 / 0` |
| `1KI 11` | 43 | 1,203 | 1,188 | 1,021 | -167 | 5 → 0 | 7 → 0 | 7 → 0 | `1.00–2.20` | `0 / 0` |
| `1KI 12` | 33 | 967 | 955 | 781 | -174 | 1 → 0 | 8 → 0 | 4 → 0 | `0.91–1.80` | `0 / 0` |
| `1KI 13` | 34 | 1,059 | 1,056 | 875 | -181 | 1 → 0 | 1 → 0 | 9 → 0 | `1.17–2.00` | `0 / 0` |
| `1KI 14` | 31 | 903 | 895 | 737 | -158 | 0 → 0 | 3 → 0 | 4 → 0 | `1.00–2.15` | `0 / 0` |
| **TOTAL** | **264** | **7,705** | **7,565** | **6,385** | **-1,180 (-15.6%)** | **17 → 0** | **52 → 0** | **57 → 0** | **`0.91–2.21`** | **`0 / 0`** |

- **ODV vs. OLV:** ODV is **1,320 words tighter than OLV** (-17.1%).
- **Ratio floor check:** `9:20` (14 source tokens) was raised from 12 words (`0.86`) to 14 words (`1.00`). Minimum ratio across the entire batch is `0.91` (well above the `0.85` floor); maximum is `2.21` (well below `4.20`).
- **Formatting:** Written with UTF-8, `json.dump(..., ensure_ascii=False, indent=2)` + trailing `\n`.

---

## Section 3: Notable Before / After Samples

- **`1KI 8:27` (Temple dedication prayer — em-dash removed, majestic & uncontracted):**
  - *Before:* Can God truly dwell on the earth? Even the skies and the highest heavens cannot hold you—how much less this temple I have built!
  - *After:* Can God truly dwell on earth? Even the skies and the highest heavens cannot hold you. How much less this temple I have built!

- **`1KI 8:53` (Compound Divine Name Lock `H136 + H3069` preserved, long sentence split):**
  - *Before:* For out of all the nations on earth, you set them apart for yourself as your own inheritance, just as you declared through your servant Moses when you brought our ancestors out of Egypt, Sovereign Yahweh.”
  - *After:* Out of all nations on earth, you set them apart as your inheritance. You declared this through your servant Moses when you brought our ancestors out of Egypt, Sovereign Yahweh.”

- **`1KI 10:5` (Queen of Sheba — bloat trimmed, sentence brought under 32w):**
  - *Before:* the fare served at his table, the seating of his officials, the poised service and fine garments of his attendants, his cupbearers, and the burnt offerings he presented at the temple of Yahweh, she was left completely breathless.
  - *After:* the food at his table, his officials’ seating, his attendants’ service and dress, his cupbearers, and his burnt offerings at the temple of Yahweh, she was breathless.

- **`1KI 11:9` (Filler intensifier `deeply` removed, double `Yahweh` retained, flowing clause into v. 10):**
  - *Before:* Yahweh grew deeply angry with Solomon because his heart had turned away from Yahweh, the God of Israel, who had appeared to him twice
  - *After:* Yahweh grew angry with Solomon because his heart had turned from Yahweh, the God of Israel, who had appeared to him twice

- **`1KI 12:10` (Divided kingdom — nested quotes crisp, long sentence split):**
  - *Before:* The young men who had grown up with him replied, “This is what you must tell these people who said to you, ‘Your father made our yoke heavy, so make it lighter for us.’ Tell them this: ‘My little finger is thicker than my father’s waist!
  - *After:* The young men who grew up with him replied, “Here is what to say to those who told you, ‘Your father made our yoke heavy. Lighten it for us.’ Answer them: ‘My little finger is thicker than my father’s waist!

- **`1KI 13:18` (Natural dialogue contraction in deceptive prophet speech, punchy close, `man of God` intact elsewhere):**
  - *Before:* The old prophet replied, “I too am a prophet just like you, and an angel spoke to me by the word of Yahweh, saying, ‘Bring him back with you to your house so he can eat bread and drink water.’” He was lying to him.
  - *After:* The old prophet replied, “I’m a prophet too, just like you. An angel spoke to me by the word of Yahweh: ‘Bring him back to your house to eat bread and drink water.’” He lied to him.

- **`1KI 14:10` (Filler `completely` removed, `every male` preserved, opener smoothed):**
  - *Before:* Therefore, I am going to bring disaster on the house of Jeroboam. I will cut off every male belonging to Jeroboam, whether slave or free in Israel, and I will sweep away Jeroboam’s dynasty completely, just as dung is swept away until nothing remains.
  - *After:* So I am bringing disaster on Jeroboam’s house. I will cut off every male belonging to Jeroboam, slave or free in Israel, and sweep away his dynasty like dung until nothing remains.

---

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("1KI", ch, src, tr)`:** `errs=[]`, `warns=[]` on all 7 chapters (`ch_08`–`ch_14`).
- **`verify_historical.py 1KI` (whole book, 22 ch / 817 v):** `Status: PERFECT (0 errors, 0 warnings)`
  - `auditor_model`: `22/22`
  - Divine Name tokens: `H3068=255, H3069=2` | `OAV YHWH=257, OLV Yahweh=257, ODV Yahweh=257` (exact 1:1 parity per verse across `1KI 8–14`!)
  - Poetry: `3/3` (`8:12` [1 `\n`], `8:13` [1 `\n`], `12:16` [5 `\n`] — exact `\n` parity with `literary`)
  - Compound `אֲדֹנָי יְהוִה` (`8:53`): `Sovereign Yahweh` preserved
- **Punctuation & Hygiene Gates (Batch H12):**
  - `;` = `0` (down from 17)
  - `—` = `0` (down from 52)
  - Sentences `≥32w` = `0` (down from 57)
  - Stiff openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`) = `0`
  - Archaic `\bshall\b` = `0`
  - All-caps `LORD` = `0`
  - Straight ASCII quotes (`"` / `'`) = `0`
  - Single brackets `[...]` = `0`
  - Markdown italics (`*` / `_`) = `0`
  - Unicode NFC clean = `100%` (0 non-NFC verses)
  - Curly quote balance (outer `“ ”`, nested `‘ ’`): balanced in all 7 chapters (`ch_08`: 4/4, 5/5; `ch_09`: 2/2, 3/3; `ch_10`: 1/1, 0/0; `ch_11`: 7/7, 1/1; `ch_12`: 12/12, 4/4; `ch_13`: 18/18, 4/4; `ch_14`: 3/3, 1/1).
  - Contractions: **0** in narrative prose, `is_poetry: true` verses, prayers, divine speeches/oracles, and covenant formulas. Only **4** verses contain natural curly-apostrophe contractions inside human dialogue (`13:7` `I’ll`; `13:8` `wouldn’t`; `13:16` `can’t`, `won’t`; `13:18` `I’m`).
  - **`man of God` parity (Charter §4.2):** Exact match with `OLV` in every verse of `1KI 12–13`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| `1KI 8:12` | thick, dark cloud | בָּעֲרָפֶל (`H6205`) | dense darkness / gloom | `עֲרָפֶל` denotes storm-cloud gloom (Exod 20:21; Deut 4:11); `thick, dark cloud` keeps atmospheric clarity matching `OLV`’s `dense darkness`. |
| `1KI 8:27` | cannot hold you | לֹא יְכַלְכְּלוּךָ (`H3557`) | cannot contain you / cannot sustain you | Pilpel of `כּוּל` carries spatial containment here (cf. 2 Chr 6:18); `hold` is crisp and direct. |
| `1KI 10:1` | hard questions | בְּחִידוֹת (`H2420`) | riddles / diplomatic puzzles | `חִידָה` spans riddles and perplexing courtly questions (Judg 14:12–19); `hard questions` fits modern idiom. |
| `1KI 11:14` | an adversary | שָׂטָן (`H7854`) | an opponent / a challenger | Anarthrous common noun (NOT proper name Satan); lowercase `adversary` echoes Solomon’s peace boast in `5:18`. |
| `1KI 12:15` | turn of events | סִבָּה (`H5438`) | twist of fate / divine orchestration | Hapax from `סָבַב` (‘turn’); highlights dual agency alongside Rehoboam’s folly. |
| `1KI 14:10` | every male | מַשְׁתִּין בְּקִיר (`H8366` + `H7023`) | literally “one urinating against a wall” | Idiomatic rendering harmonized with `1 Sam 25:22, 34` and explicitly noted in the verse’s `exegetical_note`. |

---

## Note-vs.-ODV Flags

None. All five non-boilerplate `exegetical_note` references to `ODV` wording (`8:53` `Sovereign Yahweh`, `11:17` `Hadad`, `11:29` `Ahijah`, `11:41` affirmative rendering, and `14:10` `every male`) match the polished `ODV` text identically.
