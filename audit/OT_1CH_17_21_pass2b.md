# Pass 2B Audit Report — 1 Chronicles (`1CH`) Chapters 17–21

- **Scope:** `1CH 17–21` (`5` chapters, `101` strictly prose verses, `1,605` WLC/OSHB tokens)
- **Target files updated:**
  - `translations/ot/1CH/ch_17.json` (`27` vv, `408` tok)
  - `translations/ot/1CH/ch_18.json` (`17` vv, `243` tok)
  - `translations/ot/1CH/ch_19.json` (`19` vv, `319` tok)
  - `translations/ot/1CH/ch_20.json` (`8` vv, `143` tok)
  - `translations/ot/1CH/ch_21.json` (`30` vv, `492` tok)
- **Stage:** Pass 2B — Literary Polish, Register Separation & Clean-Room Originality Audit
- **Status:** **PASS — `export_bible.audit_ot_chapter` = `([], [])` on all 5 chapters; `auditor_model` left `""` (unstamped for Pass 3)**

## 1. Quantitative, Register & Hygiene Gate Summary

| Ch | Vv | Tok | `is_poetry` / `\n` | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136`/`H3069` | `OLV` `behold` / `shall` | `ODV` `shall` | Contractions / `[...]` (`OLV`/`ODV`) | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|:---:|---:|---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 17 | 27 | 408 | `0` / `0` | `14` (`14`/`14`/`14`) | `12` | `0`/`0` | `0` / `0` | `0` | `0` / `0` | `([], [])` | `""` |
| 18 | 17 | 243 | `0` / `0` | `3` (`3`/`3`/`3`) | `0` | `0`/`0` | `0` / `0` | `0` | `0` / `0` | `([], [])` | `""` |
| 19 | 19 | 319 | `0` / `0` | `1` (`1`/`1`/`1`) | `1` | `0`/`0` | `0` / `0` | `0` | `0` / `0` | `([], [])` | `""` |
| 20 | 8 | 143 | `0` / `0` | `0` (`0`/`0`/`0`) | `0` | `0`/`0` | `0` / `0` | `0` | `0` / `0` | `([], [])` | `""` |
| 21 | 30 | 492 | `0` / `0` | `23` (`23`/`23`/`23`) | `6` | `0`/`0` | `0` / `0` | `0` | `0` / `0` | `([], [])` | `""` |
| **Total** | **101** | **1,605** | **`0` / `0`** | **`41` (`41`/`41`/`41`)** | **`19`** | **`0`/`0`** | **`0` / `0`** | **`0`** | **`0` / `0`** | **`([], [])` × 5** | **`""`** |

- **Additional hygiene checks (`0` violations across all 4 fields):** zero all-caps `LORD`; zero straight ASCII quotes; zero stray markdown (`*`, `_`, `` ` ``); zero doubled words; zero `Qumran`/`DSS`/`4Q`/`11Q` citations; zero internal filenames, raw XML/OSHB tags, or `"locked"` / `"primary tiers"` / `"Overrides"` meta-language; `100%` balanced curly quotes (`“ ”` and `‘ ’`; note plural possessives `envoys’` at `19:4` and `Ammonites’` at `19:15` in `exegetical_note` verified valid English).
- **Tier separation check:** `0` verses have identical `OLV` and `ODV` (previously identical `20:7` and `21:25` separated).

## 2. Pass 2A Locks Verified Intact
- **`5/5` false `Sp2fs` tags** (`17:2, 10; 21:10, 11, 23`) rendered masculine singular (`you` / `with you` / `to you` / `for yourself`).
- **`2/2` Masoretic *Ketiv/Qere* pairs** (`18:10` `לשאול`/`לִשְׁאָל`; `20:5` `יעור`/`יָעִיר`, *Lahmi the brother of Goliath*) follow *Qere* with both cited in `exegetical_note`.
- **`17:13; 19:2` `H2617` `חֶסֶד`:** *steadfast love* across all 3 tiers at `17:13` (removed NIV/NLT echo *unfailing love* in `ODV`); *steadfast-love [kindness]* / *kindness* / *covenant loyalty … loyalty* at `19:2`.
- **`17:14`:** *in **my** house and in **my** kingdom* preserved across **all 3 tiers** (aligned `ODV` from *over* to *in*).
- **`17:16`:** `all seven occurrences` of `אֲדֹנָי יְהוִה` in `2SA 7` intact.
- **`17:17`:** crux (`כְּתוֹר הָאָדָם הַמַּעֲלָה` / *exalted rank*) intact.
- **`20:4`:** WLC word-division note on `אַחֲרֵי כֵן` intact. **`20:6`:** `H4060` `מִדָּה` = *stature* intact.
- **`21:1`:** anarthrous `שָׂטָן` (`OAV`: *an adversary [Satan]*; `OLV`/`ODV`: *Satan*) with full `exegetical_note` intact.
- **`21:4–5`:** Swete `LXX-B` omission notes intact.
- **`21:21`:** *face to the ground* intact. **`21:29`:** *high place* intact. **`21:30`:** *seek [inquire of]* / *inquire of* intact.

## 3. Itemized Surgical Edits Applied (`38` Field Updates Across `31` Verses)

### Chapter 17 (`17` vv, `21` field updates)
- **`17:1` `OLV`:** Removed `Behold` and smoothed KJV-era `Now it came to pass … that David`: `“Look, I dwell in a house of cedar, while the ark of the covenant of Yahweh rests beneath tent curtains.”`
- **`17:3` `OLV`/`ODV`:** Removed `it came to pass … that` in `OLV` (`But that very night the word of God came to Nathan, saying,`) and trailing `, saying,` Hebraism in `ODV` (`Yet that very night the word of God came to Nathan:`).
- **`17:4` `OLV`:** Eliminated `shall`: `You are not the one to build me the house to dwell in.`
- **`17:5` `OLV`:** Broke ESV-verbatim *gone from tent to tent and from dwelling to dwelling*: `rather, I have moved from tent to tent and from tabernacle to tabernacle.`
- **`17:7` `OLV`:** Eliminated `shall`: `Now therefore, speak to my servant David and say, ‘Thus says Yahweh of Hosts:…`
- **`17:9` `OLV`:** Eliminated `shall`, restored `יִרְגָּז` nuance (*tremble*), and broke ESV phrasing: `and tremble no more; and the wicked will no longer wear them down as at the first,`
- **`17:11` `OLV`:** Freshened cadence away from ESV: `When your days are full and you go to join your fathers, I will raise up your offspring after you—one of your own sons—and I will establish his kingdom.`
- **`17:12` `OLV`:** Eliminated `shall`: `He will build a house for me,`
- **`17:13` `OLV`/`ODV`:** Eliminated `shall` in `OLV` (`he will be to me a son; … from the one who preceded you.`); harmonized `ODV` `unfailing love` → **`steadfast love`** (breaking NIV/NLT echo and matching `16:34, 41`).
- **`17:14` `OLV`/`ODV`:** Eliminated `shall` in `OLV` (`Instead, I will confirm him … and his throne will be established forever.’”`); aligned `ODV` to exact `בְּבֵיתִי וּבְמַלְכוּתִי` lock (**`in my house and in my kingdom`**).
- **`17:19` `OLV`/`ODV`:** Broke ESV-verbatim *all this greatness, in making known all these great things* in `OLV` (`you have accomplished all this greatness, making all these mighty deeds known.`); tightened `ODV` from *great thing … mighty promises* → `all this greatness and revealed all these great deeds.`
- **`17:20` `OLV`:** Broke ESV cadence: `Yahweh, there is no one like you, and no God besides you, in all that we have heard with our ears.`
- **`17:21` `OLV`:** Broke ESV cadence: `And what nation on earth is like your people Israel—the single nation God went out to redeem as his own people, winning for yourself a name through great and awesome deeds, as you drove out nations before the people you redeemed from Egypt?`
- **`17:23` `OLV`:** Broke ESV cadence: `Now therefore, Yahweh, let the word you have spoken concerning your servant and his house stand firm forever; carry out what you have spoken.`
- **`17:24` `OLV`:** Repaired dangling `saying` and preserved jussive force + MT `Israel’s God`: `And let it be confirmed, and let your name be magnified forever, as people say, ‘Yahweh of Hosts, the God of Israel, is Israel’s God’; and let the house of your servant David stand established before you.`
- **`17:26` `OLV`:** Broke ESV echo and surfaced emphatic `אַתָּה־הוּא`: `Now therefore, Yahweh, you yourself are God, and you have pledged this gracious promise to your servant.`
- **`17:27` `OLV`:** Broke ESV echo and differentiated from `ODV` *chosen*: `So now it has pleased you to bless the house of your servant, that it may endure forever before you; for you, Yahweh, have blessed it, and it remains blessed forever.”`

### Chapter 18 (`3` vv, `3` field updates)
- **`18:1` `OLV`:** Smoothed `After this it came to pass that` → `After this,` and `out of the hand of` → `from the hand of`.
- **`18:4` `OLV`:** Dropped redundant leading `And` and sharpened verb: `David hamstrung all the chariot horses, sparing enough for one hundred chariots.`
- **`18:10` `OLV`:** Removed unmotivated repeated `he sent` for elliptical `וְכָל־כְּלֵי`: `together with all manner of articles of gold, silver, and bronze.`

### Chapter 19 (`5` vv, `6` field updates)
- **`19:2` `ODV`:** Harmonized repeated `חֶסֶד`: `showed kindness to me` → `showed loyalty to me` (echoing `covenant loyalty` in the opening clause).
- **`19:3` `ODV`:** Reordered `inspect, spy out, and overthrow` → **`inspect, overthrow, and spy out`** to match MT `1CH 19:3` (`לַחְקֹר וְלַהֲפֹךְ וּלְרַגֵּל`) and `exegetical_note` (avoiding `2 Sam 10:3` word order).
- **`19:12` `OLV`:** Eliminated `shall`: `then you shall come to my rescue;` → `then come to my rescue;`.
- **`19:13` `OLV`/`ODV` (Joab’s speech):** Sharpened `OLV` (`prove ourselves valiant` — dignified, zero ESV/NIV echo) and tightened `ODV` punctuation (replaced comma splice with period: `for the cities of our God. May Yahweh do whatever seems good to him.”`).
- **`19:17` `OLV`:** Smoothed passive Hebraism `And when it was told to David,` → `When word reached David,`, matching MT’s rapid sequence of verbs.

### Chapter 20 (`1` v, `1` field update)
- **`20:7` `ODV`:** Separated previously near-identical `OLV`/`ODV`: `When he taunted Israel, Jonathan son of Shimea—David’s brother—killed him.`

### Chapter 21 (`5` vv, `7` field updates)
- **`21:12` `OLV`/`ODV`:** Eliminated `shall` in `OLV` (`Now consider what answer I will carry back to the one who sent me.”`); freshened `ODV` away from literary `foes` (`adversaries while the swords of your enemies overtake you` — also avoids single-quote parser false positive on plural possessive `enemies’`).
- **`21:13` `OLV`/`ODV`:** Broke ESV echo in `OLV` and preserved plural `רַחֲמָיו` (`David answered Gad, “I am deeply distressed. Let me fall into the hand of Yahweh, for his compassions are exceedingly great; yet do not let me fall into human hands.”`); sharpened `ODV` contrast (`terrible anguish! … Yahweh’s hands, for his mercy is vast—never let me fall into the hands of mortals.”`).
- **`21:15` `OLV`:** Restored MT `וּכְהַשְׁחִית` (*as he was destroying*, replacing ESV’s softening *about to destroy*) and broke ESV wording: `saying to the destroying angel, “Enough! Stay your hand now.”`
- **`21:25` `OLV`:** Separated previously identical `OLV`/`ODV` while tracking `וַיִּתֵּן`: `So David gave Ornan six hundred shekels of gold by weight for the site.`
- **`21:30` `exegetical_note`:** Replaced quoted `22:1` phrasing `‘Here shall be the house of Yahweh God.’` with MT-faithful `‘This is the house of Yahweh God.’` (removing stray `shall` from the note as well).

## 4. Note for Pass 3
- All `5` chapters (`1CH 17–21`, `101` vv) are ready for final **Pass 3** blind back-translation verification and `auditor_model` stamping.
- *(Cross-chapter reminder, outside scope here: `ch_22.json` `22:1` `OLV` currently reads `Here shall be`, which Pass 2B on `ch 22–25` will naturally smooth to match MT’s verbless clause `זֶה הוּא בֵּית יְהוָה הָאֱלֹהִים`.)*
