# Pass 2B Literary, Register & Clean-Room Audit — 2 Kings (`2KI`) 17–19

- **Scope:** `2KI` chapters **17–19** (`115` verses: ch. 17 `41`, ch. 18 `37`, ch. 19 `37`)
- **Files edited:** `translations/ot/2KI/ch_17.json`, `translations/ot/2KI/ch_18.json`, `translations/ot/2KI/ch_19.json` (`auditor_model` kept `""` for Pass 3)
- **Status:** **PASS — `0` errors, `0` warnings** across `export_bible.audit_ot_chapter` and all Pass 2B hygiene/lock gates

---

## 1. Automated Verification Summary

| Chapter | `export_bible.audit_ot_chapter` | `H3068` (`src`/`OAV`/`OLV`/`ODV`) | `OLV` `behold` | `ODV` `shall` | Contractions / ASCII / `*`/`_` / Doubled | Single `[...]` (`OLV`/`ODV`) | Nested Curly Quotes | `auditor_model` |
|---:|---|---|---:|---:|---:|---:|---|---|
| **17** | `([], [])` | `28 / 28 / 28 / 28` | `0` *(fixed `17:26`)* | `0` | `0` | `0` | Balanced | `""` |
| **18** | `([], [])` | `16 / 16 / 16 / 16` | `0` *(fixed `18:21`)* | `0` | `0` | `0` | Balanced | `""` |
| **19** | `([], [])` | `19 / 19 / 19 / 19` | `0` *(fixed `19:7, 9, 11, 35`)* | `0` | `0` | `0` | Balanced | `""` |

- **`19:21–28` Poetry Lock:** `is_poetry: true`, exact line counts **`[3, 3, 5, 2, 4, 3, 2, 4]` = `26` lines** across **ALL 3 tiers** (`OAV`, `OLV`, `ODV`). All other `107` verses strictly `is_poetry: false`, `0` `\n`.
- **Hard Locks Preserved:** `H136` `the Lord` (`19:23` across all 3 tiers); `19:23` L5 `its lush forest` (`OLV` & `ODV`); `19:26` `וּשְׁדֵפָה` *blighted* (`OLV`) / *scorched* (`ODV`); `17:16` `a cast metal image` (`OLV`); `17:23` `in exile` (`ODV`); `17:31` `their [own] sons` (all 3 tiers); `18:4` `Nehushtan` (all 3 tiers) + `he [or: one]` (`OAV`); `18:32` `olive trees`; `18:34` `Did they rescue` (`ODV`); `19:18` active `they destroyed them`; `19:9` pausal `2ms` (`אִתָּךְ`); `8/8` K/Q verses (`10` pairs) follow *Qere* and cite both `Ketiv` and `Qere` in `exegetical_note`; `0` DSS variant citations (only explicit absence statements in `17:1`, `18:1`, `19:1`).

---

## 2. Edits Summary by Chapter

### Chapter 17 (`37` `OLV` verses refined)
- **Eliminated `OLV` `behold` (`1×`):** `17:26` (`and behold, they are killing them` → `—and look, they are killing them`).
- **Clean-room freshness & Deuteronomistic cadence:** Broke verbatim ESV/KJV cadences across the Fall of Samaria narrative and theological homily (`17:1–2, 4–29, 33–41`), while keeping `OAV` analytical, `ODV` idiomatic, and glossary links intact (`feared`, `statutes`, `ordinances`, `commandment`, `covenant`, `offspring`, `exiled`, `took possession of`, `shrines of the high places`).
- **Notable literary/Hebrew gains:**
  - `17:13`: `bore solemn witness` (`וַיָּעַד`) courtroom solemnity.
  - `17:16`: `forging for themselves a cast metal image—two calves—` (lock preserved, zero repeated `cast`).
  - `17:22`: `persisted in every sin Jeroboam committed; never did they turn aside from it` (matches MT feminine singular `מִמֶּנָּה`).
  - `17:27`: `Let them go and live there, and let him instruct them` (preserves MT plural/singular shift).
  - `17:35–39`: Rhythmic Decalogue-style covenant charge (`forged a covenant`, `him shall you fear`, `all your days` matching `כָּל־הַיָּמִים`).

### Chapter 18 (`37` `OLV` verses refined)
- **Eliminated `OLV` `behold` (`1×`):** `18:21` (`Behold, you are trusting now in Egypt` → `Look now: you are resting your trust on Egypt`).
- **Clean-room freshness & rhetorical bite:** Sharpened Hezekiah’s reform (`18:1–8`), Samaria recapitulation (`18:9–12`), Sennacherib tribute (`18:13–16` — aligned `18:16` more strictly with MT without unglossed `the gold from`), and the Rabshakeh’s psychological warfare (`18:17–37`).
- **Notable gains:**
  - `18:4`: `It was he who cleared away the high places` (captures emphatic fronted `הוּא`); `Nehushtan` preserved.
  - `18:6`: `clung to Yahweh` (sharpens glossary `דָּבַק`).
  - `18:20`: `You claim—mere talk of the lips!—that you possess counsel and might for war.`
  - `18:27`: Dignified *Qere* register (`are destined to eat their own filth and drink the water of their own feet`).

### Chapter 19 (`37` `OLV` verses + `19:23` `ODV` L5 tightened)
- **Eliminated `OLV` `behold` (`4×`):**
  - `19:7`: `Behold, I will put a spirit in him` → `Hear this: I am putting a spirit in him;`
  - `19:9`: `“Behold, he has set out to fight against you,”` → `“Look, he has marched out to do battle against you.”`
  - `19:11`: `Behold, you have heard` → `Surely you have heard`
  - `19:35`: `behold, these were all dead bodies.` → `there they all lay—dead corpses.` (restores MT pleonasm `פְּגָרִים מֵתִים`).
- **Hezekiah’s Prayer (`19:15–19`):** Elevated liturgical cadence free of KJV/ESV echoes (`you—you alone—are God`, `Lean down your ear`, `save us, I pray`).
- **Crown Jewel — Isaiah’s Taunt-Song (`19:21–28`, exact `[3, 3, 5, 2, 4, 3, 2, 4]` = `26` lines):**
  - Rewrote `OLV` throughout for biting poetic parallelism, crisp Hebrew fronting (`Your sitting, your going forth, and your coming in—I know them`), clean-room originality, and exact lexical locks (`the Lord`, Qere `throng of chariots`, `its lush forest` in `19:23` L5 across both `OLV` and `ODV`, `blighted before the standing grain` in `19:26` L3, `complacent pride`, `hook in your nose and my bridle on your lips`).
- **Quote fix caught & resolved during verification:** Restored closing `”` on `19:20` `OLV` (`I have heard.”`).
- **Prose coda (`19:29–37`):** Crisp martial negations in `19:32` (`nor loose an arrow there, nor confront it with a shield, nor heap up a siege ramp`), `broke camp` in `19:36` (`וַיִּסַּע`).

---

## 3. Verification Note
- `python` check invoking `export_bible.audit_ot_chapter('2KI', c, ...)` for `c in (17, 18, 19)` returned `([], [])` on all three chapters.
- Secondary regex/stack verification confirmed: `0` ASCII quotes, balanced nested curly quotes across full chapters and all `115` notes, `0` stray `*`/`_`, `0` doubled adjacent words, `0` internal filenames/XML/JSON/OSHB tags, `0` `LORD`, `0` `OLV` `behold`, `0` `ODV` `shall`, `0` contractions, `0` single `[...]` in `OLV`/`ODV`, exact `19:21–28` lineation `[3, 3, 5, 2, 4, 3, 2, 4]` across all 3 tiers, and `auditor_model == ""`.
