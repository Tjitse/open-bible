# OT Batch P11 — ODV (`dynamic`) Editorial Polish Audit: Leviticus 11–18

- **Scope:** `LEV` chapters `11–18` (`json/ot/LEV/ch_11.json` through `ch_18.json`, 284 verses total; 120 verses edited)
- **Field modified:** Top-level `dynamic` (`ODV`) only
- **Glossary consulted:** `reader\data\PENTATEUCH_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("LEV", ch, src, tr)` (`pipeline`)

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all fields except `dynamic` (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and all metadata) across `ch_11.json`–`ch_18.json`:

- **Before SHA-256:** `a95f561880ae42a4cebb698dce19c37b97254877b7f4f7ab653e57dec78ffb1c`
- **After SHA-256:**  `a95f561880ae42a4cebb698dce19c37b97254877b7f4f7ab653e57dec78ffb1c`
- **Match:** **IDENTICAL (`True`)**

---

## 2. Per-Chapter Quantitative Metrics

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | ODV−OLV | `;` | `—` | `>=32w` | Ratio Min–Max | Poetry `\n` | Audit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| LEV 11 | 47 | 1,050 | 977 | 937 | −40 | −113 | 0 | 0 | 0 | 0.94–2.60 | OK | `errs=[], warns=[]` |
| LEV 12 | 8 | 244 | 243 | 224 | −19 | −20 | 0 | 0 | 0 | 1.00–2.50 | OK | `errs=[], warns=[]` |
| LEV 13 | 59 | 1,781 | 1,699 | 1,574 | −125 | −207 | 0 | 0 | 0 | 0.91–2.53 | OK | `errs=[], warns=[]` |
| LEV 14 | 57 | 1,617 | 1,510 | 1,390 | −120 | −227 | 0 | 0 | 0 | 1.00–3.33 | OK | `errs=[], warns=[]` |
| LEV 15 | 33 | 894 | 839 | 794 | −45 | −100 | 0 | 0 | 0 | 1.00–2.64 | OK | `errs=[], warns=[]` |
| LEV 16 | 34 | 1,102 | 1,034 | 976 | −58 | −126 | 0 | 0 | 0 | 1.11–2.73 | OK | `errs=[], warns=[]` |
| LEV 17 | 16 | 506 | 458 | 438 | −20 | −68 | 0 | 0 | 0 | 1.00–2.50 | OK | `errs=[], warns=[]` |
| LEV 18 | 30 | 638 | 647 | 571 | −76 | −67 | 0 | 0 | 0 | 1.00–2.27 | OK | `errs=[], warns=[]` |
| **Total** | **284** | **7,832** | **7,407** | **6,904** | **−503** | **−928** | **0** | **0** | **0** | **0.91–3.33** | **OK** | **`errs=0, warns=0`** |

**Before-polish totals removed:**
- Semicolons (`;`): `48 → 0`
- Em-dashes (`—`): `27 → 0`
- Long sentences (`>= 32w`): `45 → 0`
- Word count vs. `OLV`: tightened every single chapter so `ODV < OLV` throughout (notably flipping **LEV 18** from `+9` over `OLV` to `−67` under `OLV`).

---

## 3. Notable Before / After Samples

- **LEV 11:45** (stiff openers `For ` and `Therefore,` trimmed):
  - *Before:* `For I am Yahweh, who brought you up out of the land of Egypt to be your God. Therefore, you must be holy, because I am holy.`
  - *After:* `I am Yahweh, who brought you up out of Egypt to be your God. So you must be holy, because I am holy.`
- **LEV 12:6** (`46w` sentence split into crisp two-step ritual instruction):
  - *Before:* `When the days of her purification for a son or a daughter are completed, she must bring to the priest at the entrance of the tent of meeting a year-old lamb for a burnt offering and a young pigeon or a turtledove for a purification offering.`
  - *After:* `When her purification days for a son or daughter end, she must go to the priest at the entrance of the tent of meeting. She must bring a year-old lamb for a burnt offering and a young pigeon or turtledove for a purification offering.`
- **LEV 13:52** (removed `;` and bloated intensifier `completely`):
  - *Before:* `He must burn the garment, the warp or weft of wool or linen, or any leather article that has the mildew, because it is a destructive mildew; it must be completely burned up in the fire.`
  - *After:* `He must burn the garment, the warp or weft of wool or linen, or any leather article with the mildew. Because it is a destructive mildew, it must be burned in the fire.`
- **LEV 14:28** (split `52w` + em-dash into tight, readable modern prose):
  - *Before:* `He will then apply some of the oil from his palm to the lobe of the right ear of the person being cleansed, to the thumb of his right hand, and to the big toe of his right foot—on the exact same places where the blood of the reparation offering was applied.`
  - *After:* `He will put some oil from his palm on the person’s right earlobe, right thumb, and right big toe. He will apply it right over the reparation offering blood.`
- **LEV 16:2** (Day of Atonement sanctuary warning; preserved `atonement cover` and `inner curtain`, removed `;` and `for `, kept warning precise):
  - *Before:* `Yahweh said to Moses, “Tell your brother Aaron that he must not enter the Holy Place behind the inner curtain whenever he wishes, coming before the atonement cover on the ark, or he will die; for I appear in the cloud above the atonement cover.`
  - *After:* `Yahweh said to Moses, “Tell your brother Aaron not to come whenever he wishes into the Holy Place behind the inner curtain, before the atonement cover on the ark. Otherwise he will die, because I appear in the cloud above the atonement cover.`
- **LEV 16:21** (split + removed em-dashes; preserved Day of Atonement ritual sequence):
  - *Before:* `Aaron is to lay both hands on the head of the live goat and confess over it all the wickedness and rebellion of the Israelites—all their sins—placing them on the goat’s head. He will then send the goat away into the wilderness in the care of an appointed man.`
  - *After:* `Aaron must lay both hands on the live goat’s head and confess Israel’s wickedness, rebellion, and all their sins. He will place them on the goat’s head and send it into the wilderness with an appointed man.`
- **LEV 17:11** (removed stiff `For ` and `;`, split `38w`, preserved life-in-the-blood atonement theology):
  - *Before:* `For the life of a creature is in its blood, and I have given it to you to make atonement for yourselves on the altar; it is the blood, because of the life in it, that makes atonement.`
  - *After:* `The life of a creature is in its blood, and I have given it to you on the altar to make atonement for your lives. It is the blood that makes atonement through the life in it.`
- **LEV 18:22** (removed `;`, preserved `זָכָר` as `male`, kept direct and unsoftened with locked `תּוֹעֵבָה` = `detestable thing`):
  - *Before:* `You must not lie with a man as one lies with a woman; it is a detestable thing.`
  - *After:* `You must not lie with a male as with a woman. It is a detestable thing.`

*Note on `LEV 13:47`:* Initial trim dropped `LEV 13:47` to ratio `0.82` (`9/11`). Adjusted to `When mildew appears in a garment, whether wool or linen,` (`10/11 = 0.91`), restoring clean compliance above the `0.85` floor.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("LEV", ch, src, tr)`:** `errs=[], warns=[]` on all 8 chapters (`LEV 11`–`18`).
- **Non-`dynamic` SHA-256:** MATCH (`True`).
- **Divine Name Lock (Charter §5.1):** `yhwh_miss=0` (every `H3068`/`H3069` verse contains `Yahweh`), `LORD=0`.
- **OT Ratio Band `[0.85, 4.20]`:** `0.91–3.33` (0 violations).
- **Formatting Hygiene:**
  - Straight ASCII quotes (`'` / `"`): `0`
  - Single brackets `[...]`: `0`
  - Markdown italics (`*` / `_`): `0`
  - Unicode NFC failures: `0`
  - Curly quote balance (`export_bible.check_curly_balance`, outer `“ ”` / nested `‘ ’`): `0` issues across all 8 chapters
  - Poetry `\n` parity: `0` mismatches (all 284 verses prose)
  - Contractions in legal/ritual prose & divine speeches: `0`
- **Charter/Glossary Special-Care Locks Preserved:**
  - `LEV 16`: `atonement cover` (`כַּפֹּרֶת`, 7×), `Azazel` (`עֲזָאזֵל`, 4×), `make atonement` (`כָּפַר`), `inner curtain` (`פָּרֹכֶת`), `covenant tablets` (`עֵדוּת`), `Sabbath of complete rest` (`שַׁבַּת שַׁבָּתוֹן`).
  - `LEV 17:11`: life in the blood and `make atonement` preserved verbatim in sense.
  - `LEV 18:22`: direct, clear, unsoftened (`You must not lie with a male as with a woman. It is a detestable thing.`).
  - `LEV 13–14`: `infectious skin disease` / `mildew` (never `leprosy`), `scalp or beard infection`, `destructive mildew`, `harmless rash`.
  - Sacrificial vocabulary: `purification offering`, `reparation offering`, `burnt offering`, `grain offering`, `fellowship offering`, `special offering`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| LEV 11:5 | rock hyrax | הַשָּׁפָן | Syrian hyrax / coney | `Procavia capensis`; `rock hyrax` avoids misleading readers toward rabbits (archaic `coney`). Swete LXX swaps `שָׁפָן` and `אַרְנֶבֶת` (v. 6). |
| LEV 13:30 | scalp or beard infection | נֶתֶק | crusty ringworm / favus / scall | `נֶתֶק` (14× OT, exclusive to Lev 13–14) denotes a scaly, hair-destroying eruption; `scalp or beard infection` matches the division glossary without archaic `scall`. |
| LEV 14:12 | special offering | תְּנוּפָה | elevation offering / wave offering | Traditional `wave offering` highlights the horizontal presentation gesture (`נוּף`); Pentateuch glossary allows `special offering` or `elevation offering` in ODV. |
| LEV 16:2 | atonement cover | הַכַּפֹּרֶת | mercy seat / place of propitiation | Charter locks `atonement cover` (mirroring Hebrew `כָּפַר` and LXX `ἱλαστήριον`, echoed in Rom 3:25; Heb 9:5) over Tyndale’s traditional `mercy seat`. |
| LEV 16:8 | Azazel | לַעֲזָאזֵל | the scapegoat / the goat of entire removal | Charter locks transliteration `Azazel` (all 4× in ch. 16); LXX translates `τῷ ἀποπομπαίῳ` (‘for the one sent away’), inspiring Tyndale’s `scapegoat`. |
| LEV 16:31 | deny yourselves | וְעִנִּיתֶם אֶת נַפְשֹׁתֵיכֶם | afflict yourselves / practice self-denial | Literally ‘humble/afflict your souls (selves)’, idiomatic for solemn fasting and humility on the Day of Atonement. |
| LEV 17:11 | makes atonement through the life in it | בַּנֶּפֶשׁ יְכַפֵּר | makes atonement by the life | `בְּ` of price/means/exchange: ‘at the cost of the life’ or ‘by virtue of the life’; `through the life in it` captures the instrumental link clearly. |
| LEV 18:22 | You must not lie with a male as with a woman. It is a detestable thing. | וְאֶת זָכָר לֹא תִשְׁכַּב מִשְׁכְּבֵי אִשָּׁה תּוֹעֵבָה הִוא | With a male you must not lie as with a woman. It is an abomination. | Literally ‘the lyings of a woman’; `detestable thing` follows the ODV glossary lock for `תּוֹעֵבָה` while keeping `male` (`זָכָר`) direct and unsoftened. |

---

## Note-vs.-ODV Flags

None.
