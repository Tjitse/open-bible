# Pass 2B Literary & Clean-Room Audit Report — Esther (`EST`) Chapters 8–10

- **Scope:** `EST 8:1–10:3` (`52` prose verses, `933` WLC tokens; final Pass 2B batch of the 249 Historical chapters)
- **Files Audited & Edited:** `translations/ot/EST/ch_08.json`, `ch_09.json`, `ch_10.json`
- **`auditor_model`:** Left unstamped (`""`) on all 3 chapters for Pass 3 sign-off.
- **Outcome:** **`10` surgical edits** across `8` verses (`ch_08.json`: 3 replacements in 2 vv; `ch_09.json`: 7 replacements in 6 vv; `ch_10.json`: 0 edits). All hard locks and automated checks PASS cleanly.

---

## 1. Automated Verification Summary (Post-Edit)

| Check | Result | Notes |
|---|---|---|
| `export_bible.audit_ot_chapter("EST", ch, src, tr)` | **`([], [])` on ch 8, 9, 10** | Zero errors, zero warnings |
| Divine-name hard lock `\b(YHWH\|Yahweh\|LORD\|Lord\|God\|lord\|god)\b` | **`0` hits** | Scanned `OAV`, `OLV`, `ODV`, and all 8 pericope titles across all 52 verses |
| `is_poetry` / `\n` prose lock | **`0` violations** | 100% `is_poetry: false`, `0` `\n` across all 52 verses (including `9:7–9` ten sons of Haman) |
| Archaicisms / contractions / single `[...]` in `OLV`/`ODV` | **`0` hits** | All `shall`, `slew`, and `slain` hits eliminated across main tiers |
| Quotes & markdown hygiene | **`0` issues** | Zero ASCII quotes, balanced chapter-level curly quotes, zero stray `*`/`_`, zero doubled words |
| Public-note hygiene (`exegetical_note`) | **`0` hits** | Zero internal filenames, raw tags, meta-language, or `Qumran`/`DSS`/`4Q550` references |
| `auditor_model` | **`""` on ch 8, 9, 10** | Unstamped for Pass 3 |

---

## 2. Hard-Lock & Apparatus Spot-Checks

- **Masoretic *Ketiv/Qere* (`8/8` vv, `9/9` pairs):** Verified against `data/ot/EST/ch_08..10.json`; primary tiers follow *Qere* and every `exegetical_note` explicitly cites both *Ketiv* and *Qere*: `8:1`, `8:7`, `8:13` (double: `היהודיים`/`הַיְּהוּדִים`, `עתודים`/`עֲתִידִים`), `9:15`, `9:18`, `9:19`, `9:27` (`וקבל`/`וְקִבְּלוּ`), `10:1` (`אחשרש`/`אֲחַשְׁוֵרוֹשׁ`).
- **Key lexemes & cruces:**
  - `8:17` `מִתְיַהֲדִים`: `OAV` *were declaring-themselves-Jews* / `OLV` *declared themselves Jews* / `ODV` *professed to be Jews*.
  - `9:1` `וְנַהֲפוֹךְ הוּא`: `OAV` *yet it was overturned* / `OLV` *yet the opposite happened* / `ODV` *yet the tables were completely turned*.
  - `9:12` `3×` genuine `2fs` suffixes (`שְּׁאֵלָתֵךְ`, `לָךְ`, `בַּקָּשָׁתֵךְ`) accurately translated and documented.
  - `10:3` `מִשְׁנֶה לַמֶּלֶךְ`: *second in rank to King Ahasuerus* across all 3 tiers.
  - `עֵץ`/`תָּלָה` Achaemenid impalement nuance, `H1002` (*Susa the citadel*), `H1881` (*decree/law*), `H323` (*satraps*), `H6346` (*governors*), and `H6599` (contextually absent in ch. 8–10; note `1:20`) confirmed clean.
- **Swete LXX Additions & alignment:** `8:12` Add E (verified exact Greek citations in Swete `[10]`, `[14]`, `[16]`, `[21]`), `9:5` blank, `9:30–32` 1-verse shift (`MT 9:31` = Swete `9:30`, `MT 9:32` = Swete `9:31`, `9:32` blank), and `10:3` Add F (verified exact Greek in `[1]`, `[11]`) all accurately documented in `exegetical_note` ONLY.
- **`8:9` length verification:** Confirmed `43` maqaf-separated tokens and `193` consonantal letters (`34` space-delimited words), matching the note.
- **Cross-reference versification:** All differing MT/EV citations properly paired with `[EV ...]` (`Dan 6:9, 13, 16 [EV 6:8, 12, 15]`, `1 Kgs 5:8 [EV 4:28]`, `Zech 2:8 [EV 2:4]`, `Ps 30:12 [EV 30:11]`, `Ps 7:17 [EV 7:16]`, `Neh 3:36 [EV 4:4]`, `Zech 2:15 [EV 2:11]`, `1 Kgs 5:27 [EV 5:13]`).

---

## 3. Itemized Surgical Edits

| Ref | Tier | Before | After | Rationale |
|---|---|---|---|---|
| `EST 8:7` | `OLV` | `laid his hand against the Jews.` | `raised his hand against the Jews.` | Crisp, idiomatic modern English for hostile `שָׁלַח יָדוֹ בְּ` (avoiding awkward *laid … against*) |
| `EST 8:14` | `OLV` | `and the decree was also issued in Susa the citadel.` | `and the decree was issued in Susa the citadel.` | Removes ungrounded `also` absent in MT (`וְהַדָּת נִתְּנָה`, no `גַּם`) |
| `EST 8:14` | `ODV` | `while the decree was proclaimed in Susa the citadel as well.` | `while the decree was proclaimed in Susa the citadel.` | Removes ungrounded `as well` absent in MT |
| `EST 9:10` | `OLV` | `they slew;` | `they killed;` | Removes archaic `slew`; aligns `OLV` lexically with `9:6, 12, 15` (`הָרַג`) |
| `EST 9:11` | `OLV` | `those slain in Susa` | `those killed in Susa` | Removes archaic `slain`; aligns `OLV` lexically with `9:6, 10, 12, 15, 16` (`הָרַג`) |
| `EST 9:12` | `OAV` | `And it shall be granted to you. And what [is] your request further? And it shall be done.` | `And it will be granted to you. And what [is] your request further? And it will be done.` | Removes archaic `shall` (`2×`) |
| `EST 9:12` | `OLV` | `It shall be granted to you. And what further is your request? It shall be fulfilled.` | `It will be granted to you. And what further is your request? It will be fulfilled.` | Removes archaic `shall` (`2×`) |
| `EST 9:16` | `OLV` | `they slew seventy-five thousand` | `they killed seventy-five thousand` | Removes archaic `slew`; aligns `OLV` lexically with `9:6, 10, 11, 12, 15` (`הָרַג`) |
| `EST 9:21` | `OLV` | `enjoining them to keep the fourteenth day of the month of Adar and also the fifteenth day` | `charging them to keep the fourteenth day of the month of Adar and the fifteenth day` | Replaces stiff legalese `enjoining` and drops ungrounded `also` (`וְאֵת`) |
| `EST 9:28` | `OAV` | `shall not pass-away from the midst of the Jews, nor shall their remembrance cease` | `will not pass-away from the midst of the Jews, nor will their remembrance cease` | Removes archaic `shall` (`2×`) |

No edits were required in **`EST 10`** (`10:1–3`).
