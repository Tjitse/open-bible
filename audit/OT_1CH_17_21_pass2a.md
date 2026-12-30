# Pass 2A Audit Report — 1 Chronicles (`1CH`) Chapters 17–21 (Milestone H4)

- **Scope:** `1CH 17–21` (`5` chapters, `101` prose verses, `1,605` WLC/OSHB tokens)
- **Files audited & updated:**
  - `translations/ot/1CH/ch_17.json` (`27` vv, `408` tok)
  - `translations/ot/1CH/ch_18.json` (`17` vv, `243` tok)
  - `translations/ot/1CH/ch_19.json` (`19` vv, `319` tok)
  - `translations/ot/1CH/ch_20.json` (`8` vv, `143` tok)
  - `translations/ot/1CH/ch_21.json` (`30` vv, `492` tok)
- **`auditor_model`:** Left unstamped (`""`) on all 5 files for Pass 3.
- **Automated Gate (`export_bible.audit_ot_chapter`):** `([], [])` on all 5 chapters (before and after surgical edits).

## 1. Quantitative & Structural Locks Verified

| Ch | Verses | Tokens | `is_poetry: true` / `\n` | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136` / `H3069` | K/Q (v/p) | False `Sp2fs` (rendered masc.) | Swete `LXX-B` |
|---:|---:|---:|:---:|---:|---:|:---:|:---:|:---:|---:|
| 17 | 27 | 408 | `0` / `0` | `14` (`14`/`14`/`14`) | `12` | `0` / `0` | `0/0` | `2` (`17:2, 10`) | `27/27` |
| 18 | 17 | 243 | `0` / `0` | `3` (`3`/`3`/`3`) | `0` | `0` / `0` | `1/1` (`18:10`) | `0` | `17/17` |
| 19 | 19 | 319 | `0` / `0` | `1` (`1`/`1`/`1`) | `1` | `0` / `0` | `0/0` | `0` | `19/19` |
| 20 | 8 | 143 | `0` / `0` | `0` (`0`/`0`/`0`) | `0` | `0` / `0` | `1/1` (`20:5`) | `0` | `8/8` |
| 21 | 30 | 492 | `0` / `0` | `23` (`23`/`23`/`23`) | `6` | `0` / `0` | `0/0` | `3` (`21:10, 11, 23`) | `30/30` |
| **Total** | **101** | **1,605** | **`0` / `0`** | **`41` (`41`/`41`/`41`)** | **`19`** | **`0` / `0`** | **`2/2`** | **`5/5`** | **`101/101`** |

- Zero all-caps `LORD` in any tier or note; `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh` on all `41` occurrences of `H3068`.
- `101/101` verses strictly `is_poetry: false` with `0` `\n` line breaks (including David’s Prayer `17:16–27`).
- Zero single brackets `[...]` in `OLV`/`ODV`; zero ASCII quotes; 100% balanced chapter-level curly quotes (`“ ”` and `‘ ’`) across all three tiers (`ch 17`: `5`/`3`; `ch 18`: `0`/`0`; `ch 19`: `4`/`0`; `ch 20`: `0`/`0`; `ch 21`: `11`/`2`).
- Zero Qumran / DSS citations anywhere in `1CH 17–21` (including `4QSamᵃ`).
- Zero stray markdown italics/backticks/underscores in `exegetical_note`; zero internal filenames or raw XML/OSHB tags.

## 2. Key Theological Cruces, *Ketiv/Qere* & Gloss Locks Verified

- **`5/5` false `Sp2fs` tags:** `17:2` (`עִמָּךְ`), `17:10` (`לָךְ`), `21:10` (`לָּךְ`), `21:11` (`לָךְ`), `21:23` (`לָךְ`) — all rendered masculine singular (`you` / `with you` / `to you` / `for yourself`) and explained as pausal 2ms forms.
- **`2/2` Masoretic *Ketiv/Qere* pairs:**
  - `18:10` (`לשאול` / `לִשְׁאָל`): main text follows *Qere*; note cites both.
  - `20:5` (`יעור` / `יָעִיר`): main text follows *Qere*; *Lahmi the brother of Goliath* preserved faithfully with full Hebrew comparison against `2SA 21:19`.
- **Davidic Covenant (`ch 17` vs `2SA 7`):** `17:11` (`מִבָּנֶיךָ`), `17:13` (omits `2SA 7:14b` rod discipline; `H2617` `חֶסֶד` = *steadfast love / unfailing love*), `17:14` (`בְּבֵיתִי וּבְמַלְכוּתִי` = *in **my** house and in **my** kingdom*), `17:16–27` (`יְהוָה אֱלֹהִים`), `17:17` crux (`כְּתוֹר הָאָדָם הַמַּעֲלָה` + Swete `καὶ ἐπεῖδές με ὡς ὅρασις ἀνθρώπου καὶ ὕψωσάς με`), and `17:22` WLC `n="c"` note verified.
- **`19:2` (`2×` `H2617`):** *steadfast-love [kindness]* / *kindness* / *covenant loyalty* (zero *shame*). **`19:13`:** Joab’s rallying call and Swete `LXX-B` abbreviation verified.
- **`20:4`:** WLC `exegesis` word-division note on `אַחֲרֵי כֵן` verified directly in `1Chr.xml`. **`20:6`:** `H4060` `מִדָּה` = *stature* (zero *tribute*).
- **`21:1` (Flagship Crux):** anarthrous `שָׂטָן` (`OAV`: *an adversary [Satan]*; `OLV`/`ODV`: *Satan*), note explicitly documents absence of definite article, contrast with `2SA 24:1` (*anger of Yahweh*), Job 1–2 / Zech 3:1–2 articular `הַשָּׂטָן`, and Swete anarthrous `διάβολος`.
- **`21:4–5`:** Swete `LXX-B` omissions verified verbatim (`21:4` first 10 Hebrew tokens omitted; `21:5` Judah’s `470,000` omitted).
- **`21:21`:** `אַפַּיִם` = *faces [face] to the ground*. **`21:29`:** `H1116` = *high place* (zero *battle-fields*). **`21:30`:** `H1875` = *seek [inquire of]* / *inquire of*.
- **Swete `LXX-B` Greek verification:** Every quoted Greek word and phrase checked against `data/ot/1CH/ch_17..21.json` (Swete 1930 `1Ch`). All matches are verbatim (grave→acute differences reflect standard citation-form accentuation; `17:20` notes the omitted `θεός`).

## 3. Itemized Surgical Edits Applied (`18` Replacements Across `5` Files)

### Source-Verified Factual & Precision Fixes (`6`)
1. **`17:16` (`exegetical_note`):** Corrected `all six occurrences` → **`all seven occurrences`** of `אֲדֹנָי יְהוִה` (`H136 + H3069`) in `2SA 7:18–29` (`vv. 18, 19 [2×], 20, 22, 28, 29`), verified directly against `data/ot/2SA/ch_07.json`, and clarified replacement/omission mapping (`vv. 16, 17, 26, 27`).
2. **`19:3` (`exegetical_note`):** Refined `are inverted in order` → **`transpose the second and third verbs`**, matching `2SA 10:3` (`חֲקוֹר … וּלְרַגְּלָהּ וּלְהָפְכָהּ`) vs `1CH 19:3` (`לַחְקֹר וְלַהֲפֹךְ וּלְרַגֵּל`).
3. **`19:5` (`exegetical_note`):** Corrected **`compare passive וַיַּגִּדוּ`** → **`compare the defective Hiphil spelling וַיַּגִּדוּ`** (`2SA 10:5` is active Hiphil 3mp `HC/Vhw3mp`, not Hophal passive).
4. **`20:1` (`exegetical_note`):** Corrected `contrast the Ketiv ‘messengers’ / Qere ‘kings’ in 2 Sam 11:1` → **`contrast the irregular consonantal spelling הַמַּלְאֿכִים in 2 Sam 11:1, with a silent extra aleph echoing ‘messengers’ though vocalized ‘kings’`** (verified in `2Sam.xml`: no `x-ketiv`/`x-qere` tag is present, only `n="1"`).
5. **`20:6` (`exegetical_note`):** Corrected reversed citation `2 Sam 21:20 Qere מִדִּין` → **`2 Sam 21:20 Ketiv מדין / Qere מָדוֹן`** (verified directly in `2Sam.xml`).
6. **`21:15` (`exegetical_note`):** Tightened `2 Sam 24:16 ‘Araunah’ / Ketiv ‘Awarnah’` → **`2 Sam 24:16 Ketiv האורנה / Qere הָאֲרַוְנָה [‘Araunah’]`** (verified directly in `2Sam.xml`).

### Typography & Public Note Hygiene Fixes (`12`)
7. **`18:1` (`exegetical_note`):** Inserted missing space after semicolon: `;וַיַּכְנִיעֵם` → `; וַיַּכְנִיעֵם`.
8. **`18:17` (`exegetical_note`):** Clarified `Supplies preposition עַל` → **`Reads preposition עַל`** (since `עַל` is explicit in MT `1CH 18:17`, absent in `2SA 8:18`).
9. **Removed internal `"locked"` meta-language (`7` replacements / `8` occurrences):** `17:7` (`2×` in one replacement), `17:21`, `17:24`, `18:2`, `18:14`, `19:8`, `21:9`.
10. **Removed internal `"primary tiers"` / `"All three tiers"` meta-language (`3` replacements):** `18:10`, `20:5` (`2×`).

## 4. Final Status
All **101** verses across **`1CH 17–21`** pass `export_bible.audit_ot_chapter` (`([], [])`), satisfy every `CHARTER.md` v2.0 lock, preserve original clean-room English across `OAV`/`OLV`/`ODV`, and leave `auditor_model: ""` ready for Pass 3.

*Note for Pass 0 brief maintainer (not edited here):* `data/ot/1CH/brief_1CH.md` §5.E also refers to “six `2SA 7:18–29` occurrences of `אֲדֹנָי יְהוִה`”; the exact WLC/OSHB count is **7** (`7:18, 19 [2×], 20, 22, 28, 29`).
