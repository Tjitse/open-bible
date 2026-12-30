# Pass 2B Literary, Register & Clean-Room Audit — 1 Kings (`1KI`) Chapters 17–19

- **Scope:** `91` prose verses (`ch 17`: `24`, `ch 18`: `46`, `ch 19`: `21`), all `is_poetry: false`, `0` `\n`, `0` DSS citations.
- **Files modified:** `translations/ot/1KI/ch_17.json`, `translations/ot/1KI/ch_18.json`, `translations/ot/1KI/ch_19.json` (`38` surgical edits total).
- **Governance:** `CHARTER.md` v2.0. `auditor_model` kept `""` for Pass 3 sign-off.
- **Verification:** `export_bible.audit_ot_chapter` → `17 ([], [])`, `18 ([], [])`, `19 ([], [])`.

## Key Register & Clean-Room Fixes

- **Eliminated all `12` `OLV` `behold` hits** (`17:9, 10`; `18:7, 8, 11, 14, 44`; `19:5, 6, 9, 11, 13`) → now **`0` `behold`** in `OLV` and `ODV`.
- **Eliminated stale KJV/ESV/NIV/BSB echoes** across Elijah's Zarephath, Mount Carmel, and Horeb scenes while keeping `OAV` strictly concordant, `OLV` dignified/rhythmic (`0` contractions, `0` single `[...]`), and `ODV` clear contemporary English (`0` `shall`, `0` contractions, `0` single `[...]`).
- **Removed archaic vocative `O ` flourishes** in `OLV` (`17:18, 20, 21`; `18:36, 37`; `19:4`), retaining only Baal's ritual chant `"O Baal, answer us!"` (`18:26`).
- **Restored cross-chapter echoes & precision:**
  - `18:8, 11, 14` (`OLV`): locked verbatim three-fold refrain `‘Here is Elijah.’` (`הִנֵּה אֵלִיָּהוּ`).
  - `18:22`, `19:10`, `19:14` (`OLV`): replaced KJV/ESV `"I, even I only, am left"` with `"I alone am left"`, keeping `19:10` and `19:14` verbatim identical.
  - `19:6` (`OLV`): `"cake baked on hot stones and a jar of water"` → `"loaf baked on glowing stones and a jug of water"` (matching `רְצָפִים` and the widow's `צַפַּחַת` in `17:12–16`).
  - `19:5, 7, 8, 21` (`OLV`): harmonized `Rise` / `rose` (and `served him` in `19:21`).
  - `17:12` (`OLV`): `"handful of flour"` → `"palmful of flour"` (`מְלֹא כַף`).
  - `17:21` (`OLV`): restored `please` (`נָא`) in Elijah's prayer.
  - `18:37` (`OLV`): restored emphatic `"you yourself"` (`וְאַתָּה הֲסִבֹּתָ`).
  - `18:46` (`OLV`): `"girded up his loins"` → `"cinched his waist"` (concrete rendering of hapax `וַיְשַׁנֵּס`).
  - `18:27–28` (`OLV`): harmonized `"Call aloud"` / `"called aloud"` and sharpened `"must be roused!"`.

## Itemized Edits by Chapter

### Chapter 17 (`8` edits)
| Verse | Tier | Change Summary |
|---|---|---|
| `17:1` | `OLV` / `ODV` | `of the settlers` → `from the settlers`; `during these next years` → `during these years` (tighter to `הַשָּׁנִים הָאֵלֶּה`) |
| `17:9` | `OLV` | Removed `behold` & `Arise` ESV echo → `"Rise and go to Zarephath, which belongs to Sidon, and dwell there; see, I have commanded a widow there to sustain you."` |
| `17:10` | `OLV` | Removed `behold` & `arose` ESV echo → `"So he set out and went to Zarephath. As he reached the city gate, there was a widow gathering sticks."` |
| `17:12` | `OLV` | Tightened cadence; `handful` → `palmful` (`מְלֹא כַף`); `And now` → `Here I am` (`וְהִנְנִי`) |
| `17:17` | `OLV` | Freshened ESV echo → `"After this, the son of the woman, mistress of the house, fell sick, and his sickness grew so grave that no breath remained in him."` |
| `17:18` | `OLV` | Removed `O ` & ESV echo → `"What is between me and you, man of God? Have you come to call my guilt to mind and to put my son to death?"` |
| `17:20` | `OLV` | Removed `O ` → `"Yahweh my God, have you brought calamity even upon the widow with whom I am lodging, by killing her son?"` (lock preserved) |
| `17:21` | `OLV` | Removed `O ` & restored `please` (`נָא`) → `"Yahweh my God, please let this child’s life return to him!"` |

### Chapter 18 (`18` edits)
| Verse | Tier | Change Summary |
|---|---|---|
| `18:7` | `OLV` | Removed `behold` → `"As Obadiah went along the way, suddenly Elijah met him."` |
| `18:8` | `OLV` | Removed `behold` → `"‘Here is Elijah.’"` |
| `18:11` | `OLV` | Removed `behold` → `"“Here is Elijah.”"` |
| `18:12` | `OLV` | Freshened ESV `"I know not where"` → `"The moment I leave you, the Spirit of Yahweh will carry you away to some place I do not know..."` |
| `18:13` | `OLV` | `"Has it not been told"` → `"Has no one told"` |
| `18:14` | `OLV` | Removed `behold` → `"“Here is Elijah,”"` |
| `18:19` | `OLV` | `"Now therefore"` → `"So now,"` |
| `18:22` | `OLV` | Replaced KJV/ESV `"I, even I only, am left"` → `"I alone am left as a prophet of Yahweh, while Baal’s prophets number four hundred and fifty men."` |
| `18:23` | `OLV` | `"put no fire to it"` (2×) → `"set no fire to it"` (2×) |
| `18:25` | `OLV` | `"put no fire to it"` → `"set no fire to it"` |
| `18:27` | `OLV` | `"Cry aloud"` → `"Call aloud"`; `"must be awakened"` → `"must be roused"` |
| `18:28` | `OLV` | `"cried aloud"` → `"called aloud"` (matches `18:27`) |
| `18:36` | `OLV` | `"came near"` → `"stepped forward"`; removed `O `; `"this day"` → `"today"` (K/Q `at your word` preserved) |
| `18:37` | `OLV` | Removed `O ` (2×); restored emphatic `"you yourself"` (`34` lexical words note untouched) |
| `18:41` | `OLV` | Replaced ESV `"sound of the rushing of heavy rain"` → `"sound of roaring rain."` |
| `18:42` | `OLV` | Replaced ESV `"bowed himself down"` → `"climbed to the summit of Carmel, crouched low to the earth, and placed his face between his knees."` |
| `18:44` | `OLV` | Removed `behold`; `"Prepare... stop"` → `"Harness... hold you back"` |
| `18:46` | `OLV` | `"girded up his loins"` → `"cinched his waist"` |

### Chapter 19 (`12` edits)
| Verse | Tier | Change Summary |
|---|---|---|
| `19:4` | `OLV` | Removed `O `; smoothed `"sat beneath a single broom tree"` (K/Q preserved) |
| `19:5` | `OLV` | Removed `behold` & `Arise` → `"Suddenly an angel touched him and said to him, “Rise and eat.”"` |
| `19:6` | `OLV` | Removed `behold`; `"cake baked on hot stones and a jar"` → `"loaf baked on glowing stones and a jug"` |
| `19:7` | `OLV` | `"Arise"` → `"Rise"` |
| `19:8` | `OLV` | `"arose"` → `"rose"` |
| `19:9` | `OLV` | Removed `behold` → `"Then the word of Yahweh came to him, and he said to him, “What are you doing here, Elijah?”"` |
| `19:10` | `OLV` | Replaced KJV/ESV `"I, even I only, am left"` → `"I alone am left, and they seek my life to take it."`; `"thrown down"` → `"torn down"` |
| `19:11` | `OLV` | Removed `behold`; `"great and strong wind... rocks"` → `"fierce, mighty wind... crags"` (all `5× Yahweh` preserved) |
| `19:13` | `OLV` | Removed `behold` → `"Then a voice came to him, saying, “What are you doing here, Elijah?”"` |
| `19:14` | `OLV` | Matched `19:10` verbatim identical speech |
| `19:20` | `OLV` | `"Go back again"` → `"Go, return;"` |
| `19:21` | `OLV` | `"arose"` → `"rose"`; `"assisted him"` → `"served him"` (lock `gear` preserved) |

## Verified Hard Locks & Hygiene

| Check | Status |
|---|---|
| `H3068` counts (`ch 17`: `14`, `ch 18`: `23`, `ch 19`: `12`; total `49`) | `PASS` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` `LORD`) |
| Pass 2A locks (`17:14` & `18:1` `ground`; `17:20` `killing her son`; `18:5` `lose some`; `18:37` `34` lexical words note; `19:12` `thin stillness [hush]` / `thin hush` / `soft, hushed murmur`; `19:18` `I will preserve`; `19:21` `gear`) | `PASS` (all untouched & verified) |
| `K/Q` (`5/5`: `17:14, 15; 18:36, 42; 19:4`) | `PASS` (*Qere* followed, `Ketiv` + `Qere` cited) |
| `2fs` (`17:10, 11, 13, 19, 23`) vs pausal `2ms` (`17:18; 18:12; 19:20`) | `PASS` |
| `is_poetry: false`, `0` `\n`, `0` DSS citations | `PASS` |
| `OLV` `behold` / contractions / single `[...]` | `0 / 0 / 0` |
| `ODV` `shall` / contractions / single `[...]` | `0 / 0 / 0` |
| Curly quotes balanced, `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled adjacent words, `0` internal filenames/XML/JSON/OSHB tags | `PASS` |
| `auditor_model` | `""` on all 3 chapters |
| `export_bible.audit_ot_chapter` | `17 ([], [])`, `18 ([], [])`, `19 ([], [])` |
