# Wave 3 Pass 2B — Literary Cadence, Poetic Lineation & Clean-Room Originality Audit: Genesis 26–30 (`GEN 26–30`)

- **Corpus Audited:** `GEN 26–30` (5 chapters, 15 pericopes, **181 verses**: `35 + 46 + 22 + 35 + 43`)
- **Files Audited & Updated:** `json/ot/GEN/ch_26.json` – `ch_30.json`
- **Cross-Checks:** `CHARTER.md` v2.0 (Section 5), `data/ot/glossary_pentateuch.json` (83 locked entries), `data/ot/GEN/ch_26.json` – `ch_30.json` (WLC/OSHB source tokens), and `exports/audit/OT_GEN_26_30_fidelity_audit.md` (Pass 2A baseline preserved 100%)
- **Total Surgical Edits Applied:** **58** across **58 distinct verse-tier slots** (`ch_26`: 18; `ch_27`: 14; `ch_28`: 9; `ch_29`: 9; `ch_30`: 8)
- **Post-Edit Automated Validation (`pipeline/export_bible.py:audit_ot_chapter`):** **`PASS` — 5/5 chapters, `0 errors, 0 warnings`**

---

## 1. Executive Summary & Hard Gates

Pass 2B audited all 181 verses of `GEN 26–30` across all three synchronized tiers (`OAV`, `OLV`, `ODV`) for **poetic lineation & balanced cola** (`27:27–29`, `27:39–40`), **narrative pacing & dramatic cadence** (Gerar well disputes, Isaac’s blessing deception, Bethel stairway dream & vow, Laban’s wedding switch, tribal birth-naming refrains, and flock-breeding cunning), **Hebrew wordplay & concrete imagery**, **clean-room originality** (breaking verbatim commercial runs of ESV, NRSV, NASB, NIV, NLT, CSB, NJPS, and KJV archaisms), **register consistency** (`0` `ODV` contractions, `0` `ODV` `shall`, `0` `OLV` `lest`/`exceedingly`), and **inter-tier distinction** (driving `OLV`/`ODV` ≥10-word overlaps from **25 down to 0**, and ≥7-word overlaps from **84 down to 36**, max overlap `9` words).

| Hard Gate | Requirement | Final Result |
| :--- | :--- | :---: |
| **Divine Name (`H3068`)** | `21/21` WLC → `YHWH` (`OAV`), `Yahweh` (`OLV`/`ODV`) | **PASS (`21/21/21`)** |
| **All-Caps `LORD`** | `0` in main tiers | **PASS (`0`)** |
| **Single `[...]` in `OLV`/`ODV`** | `0` | **PASS (`0`)** |
| **Straight ASCII Quotes (`'`/`"`)** | `0` across all 4 fields | **PASS (`0`)** |
| **Balanced Curly Quotes (`“ ”`)** | 100% balanced per chapter, tier & note | **PASS (`100%`)** |
| **Stray Markdown `*italic*` in notes** | `0` | **PASS (`0`)** |
| **Stray `\n` Outside Poetry** | `0` | **PASS (`0`)** |
| **`is_poetry: true` Flags** | Strictly `27:27–29, 27:39–40` with `\n` | **PASS (`5/5 exact`)** |
| **`shall` in `ODV`** | `0` | **PASS (`0`)** |
| **Contractions in `ODV`** | Harmonized with `GEN 1–25` Pass 2B (`0`) | **PASS (`0`, down from 2)** |
| **Archaic KJV-isms (`OLV lest`, `OLV exceedingly`)** | `0` | **PASS (`0`, down from 5)** |
| **Duplicate Consecutive Words** | `0` | **PASS (`0`)** |
| **Prohibited Commercial Acronyms** | `0` | **PASS (`0`)** |
| **Pass 2A Note Fixes Preserved** | `28:3` (`ὁ δὲ θεός μου`), `30:42` (`τὰ δὲ ἐπίσημα`) | **PASS (`2/2 intact`)** |
| **Glossary Locks Preserved** | `God Almighty`, `stairway`, `pillar`, `peace`, `offspring`, `righteousness`, `oath`, `covenant` | **PASS (`100%`)** |

### Chapter Summary

| Chapter | Verses | Edits (Slots) | `H3068` (`WLC`/`OAV`/`OLV`/`ODV`) | `OAV` `“/”` | `OLV` `“/”` | `ODV` `“/”` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`GEN 26`** | 35 | 18 | `7/7/7/7` | 15/15 | 14/14 | 15/15 |
| **`GEN 27`** | 46 | 14 | `3/3/3/3` | 32/32 | 32/32 | 36/36 |
| **`GEN 28`** | 22 | 9 | `4/4/4/4` | 6/6 | 6/6 | 6/6 |
| **`GEN 29`** | 35 | 9 | `4/4/4/4` | 19/19 | 20/20 | 24/24 |
| **`GEN 30`** | 43 | 8 | `3/3/3/3` | 22/22 | 22/22 | 24/24 |
| **TOTAL** | **181** | **58** | **`21/21/21/21`** | **100%** | **100%** | **100%** |

---

## 2. Poetic Lineation & Clean-Room Audit (`GEN 27:27–29`, `GEN 27:39–40`)

Only **`27:27, 28, 29, 39, 40`** carry `is_poetry: true`, all with explicit `\n` cola breaks across all three tiers (`OAV`, `OLV`, `ODV`); the remaining **176 verses** are `is_poetry: false` with `0` embedded newlines.

### `GEN 27:27` (Scent of a Blessed Field — Prose Intro + 2 Cola)
- **`OLV`:**
  > So he drew near and kissed him; and Isaac caught the scent of his garments and blessed him, saying:
  > “See, the fragrance of my son
  > is like the fragrance of a field that Yahweh has blessed.
- **Assessment:** Balanced 2-colon opening; `fragrance` differentiates `OLV` cleanly from `OAV`/`ODV` (`scent`). **No edit needed.**

### `GEN 27:28` (Fertility Tricolon — Edited)
- **`OLV` *(edited)*:**
  > May God give you from the dew of the heavens,
  > from the fatness of the earth,
  > and grain and new wine in abundance.
- **Assessment:** Broke the near-verbatim ESV/KJV opening (`May God give you of the dew of heaven, and of the fatness of the earth`) while honoring partitive `מִן` (`from`), plural `הַשָּׁמַיִם` (`the heavens`, matching `OAV` and `27:39`), and crisp 3-colon balance.

### `GEN 27:29` (Dominion & Abrahamic Echo — 3 Bicola — Edited)
- **`OLV` *(edited)*:**
  > Let peoples serve you,
  > and nations bow down to you.
  > Be lord over your brothers,
  > and let the sons of your mother bow down to you.
  > Cursed be those who curse you,
  > and blessed be those who bless you!”
- **`ODV` *(edited)*:**
  > May peoples serve you,
  > and nations bow down before you.
  > Rule over your brothers as master,
  > and may your mother’s sons bow low to you.
  > May anyone who curses you be cursed,
  > and may anyone who blesses you be blessed!”
- **Assessment:** Broke the **13-word verbatim ESV/NRSV/NASB run** (`Cursed be everyone who curses you, and blessed be everyone who blesses you!`) and matched plural Hebrew participles `אֹרְרֶיךָ` / `מְבָרֲכֶיךָ` (`those who…`), harmonizing with `GEN 12:3 OLV` (`Those who bless you…`). Repeating `bow down to you` across lines 2 and 4 preserves Hebrew `וְיִשְׁתַּחֲווּ לְךָ` (2×). `ODV` revision broke the 9w `OLV`/`ODV` overlap (`over your brothers and may your mother sons bow`).

### `GEN 27:39` (Anti-Blessing of Esau — Prose Intro + 2 Cola — Edited)
- **`OLV` *(edited)*:**
  > Then Isaac his father answered and said to him:
  > “Behold, your dwelling shall stand away from the fatness of the earth,
  > and away from the dew of the heavens on high.
- **Assessment:** Broke the **20-word verbatim ESV run** (`Behold, away from the fatness of the earth shall your dwelling be, and away from the dew of heaven on high.`), mirrored plural `the heavens` from `27:28`, preserved the exact privative `מִן` inversion (`away from`), and eliminated the 7w `OLV`/`ODV` overlap.

### `GEN 27:40` (Sword & Broken Yoke — 2 Bicola)
- **`OLV`:**
  > By your sword you shall live,
  > and your brother you shall serve;
  > yet when you grow restless,
  > you shall tear his yoke from your neck.”
- **Assessment:** Fronted Hebrew object (`and your brother you shall serve`) intact; `yet` and `tear` (`וּפָרַקְתָּ`) already differentiate cleanly from ESV (`but` / `break`). **No edit needed.**

---

## 3. Narrative Tension, Wordplay & Concrete Imagery Audit

| Locus | Hebrew Feature / Narrative Craft | Final Rendering Verification | Status |
| :--- | :--- | :--- | :---: |
| **`26:3–5`** | Abrahamic oath echo & 4-term Torah list (`26:5`) | `OLV` keeps `GEN 19–25` locked `Sojourn`; `26:4 ODV` harmonized with **`22:18 ODV`** (`every nation on earth will find blessing`) | **PASS** |
| **`26:8`** | `יִצְחָק מְצַחֵק` (*laughing/caressing* pun, `צָחַק` `H6711`) | `OAV` `laughing [sporting / caressing]`; `OLV` `After many days had passed` (`כִּי אָרְכוּ־לוֹ שָׁם הַיָּמִים`) + **`caressing`**; `ODV` `affectionately caressing` | **PASS** |
| **`26:13`** | Triple `גָּדַל` crescendo (`וַיֵּלֶךְ הָלוֹךְ וְגָדֵל`) | `OLV` **`became great, growing greater and greater until he became immensely wealthy`** (replaces `exceedingly`) | **PASS** |
| **`26:20–22, 33`** | *Esek* / *Sitnah* / *Rehoboth* / *Shibah*–*Beersheba* | Escalating dispute rhythm sharp; `26:20 ODV` echoes `contested`; `26:22 ODV` preserves `be fruitful` (`פָּרָה`) | **PASS** |
| **`27:19–25`** | Blind-touch suspense (`voice of Jacob … hands of Esau`) | `27:21, 23 ODV` sharpened (`feel you`, `felt as hairy as`); iconic `27:22` symmetry preserved | **PASS** |
| **`27:33–34`** | Paired triple-intensity shudder & bitter cry | `27:33 OLV` **`yes, and blessed he shall be!`** (breaks ESV `indeed`); `27:34 OLV` **`intensely loud and bitter cry`** (removes `exceedingly`) | **PASS** |
| **`27:36`** | Twin Jacob puns (`יַעֲקֹב`/`וַיַּעְקְבֵנִי` + `בְּכֹרָתִי`/`בִּרְכָתִי`) | `OAV` `supplanted [heel-grabbed / cheated]`; `OLV` `cheated`; `ODV` `tripped me up and cheated me`; `birthright`/`blessing` preserved across all 3 tiers | **PASS** |
| **`28:12`** | `סֻלָּם` (`H5551`, OT hapax) | Locked **`stairway`** across all 3 tiers (`OAV`: `stairway [ladder]`) | **PASS** |
| **`28:18, 22`** | `מַצֵּבָה` (`H4676`) memorial stone | Locked **`pillar`** (`OAV`/`OLV`) / **`memorial pillar`** (`ODV`); `28:11 ODV` `rested his head against it` honors `head-place` | **PASS** |
| **`29:15–30`** | `עבד` leitwort (`7×`) & wedding switch suspense | `29:23 ODV` **`slipped his daughter Leah in`** heightens Laban’s stealth; `29:25 ODV` **`Did I not`** removes contraction | **PASS** |
| **`29:32–35`** | Leah’s 4 naming crescendos (Reuben–Judah) | Balanced `conceived and bore a son` refrain; MT 3ms `קָרָא` preserved at `29:34`; `Levi` (`attached`/`closely bound`) and `Judah` (`praise Yahweh`) clear | **PASS** |
| **`30:6–24`** | Dan–Joseph + Dinah etymologies & mandrake bargain | `30:15 ODV` **`payment`** echoes `שָׂכָר` hiring motif right into `30:16–18` (`paid my wages`); `30:24 ODV` preserves `add` pun (`יֹסֵף`) | **PASS** |
| **`30:25–43`** | Breeding cunning & `פָּרַץ` inclusio (`28:14 → 30:30 → 30:43`) | `30:43 OLV` **`burst forth into immense prosperity`** echoes `וַיִּפְרֹץ` (`28:14, 30:30`) and removes `exceedingly` | **PASS** |

---

## 4. Clean-Room Originality & Inter-Tier Distinction

### Major Commercial Echoes & Archaisms Eliminated
- **Verbatim ESV/NRSV/NASB/KJV runs broken in `OLV`:**
  - `27:39` (20w ESV poetic run broken)
  - `27:29` (13w ESV/NRSV/NASB poetic run broken)
  - `26:8` (16w ESV run broken)
  - `26:12` (14w ESV run broken)
  - `27:28` (15w ESV/KJV poetic echo broken)
  - `26:7` (ESV `thinking, “Lest…` broken), `27:33` (ESV `and indeed, he shall be blessed` broken)
- **Archaic KJV-isms eliminated (`OLV`):** `Lest` (`26:7, 9`), `exceedingly` (`26:13, 27:34, 30:43`). Intentional `GEN 1–25` locked formal diction preserved in `OLV`: `Behold` (`9×`), `Sojourn` (`26:3`), `kinsman` (`29:12, 15`), and `maidservant` (`29:24, 29; 30:3, 4, 7, 9, 10, 12, 18` matching `GEN 16` lock; `0×` in `ODV`).
- **`ODV` contractions eliminated:** Both instances — **`29:25`** (`Didn’t` → `Did I not`) and **`30:15`** (`Isn’t` → `Is it not`) — achieving **`0` contractions** and **`0` `shall`** across all 181 `ODV` verses.
- **Inter-tier overlap reduction (`OLV` vs. `ODV`):**
  - `≥10-word` overlaps: **`25` → `0`** *(eliminated `28:13` [21w], `26:8` [18w], `27:3` [16w], `26:24` [15w], `27:33` [14w], `28:11` [14w], `26:3` [13w], `27:10` [13w], `28:5` [13w], `26:2` [12w], `26:24` [12w], `26:28` [12w], `26:29` [12w], `28:4` [12w], `29:3` [12w], `28:9` [11w], `26:4` [10w], `26:5` [10w], `26:21` [10w], `26:28` [10w], `29:15` [10w], `29:23` [10w])*
  - `≥7-word` overlaps: **`84` → `36`** (max residual overlap is `9w`, limited to natural formulas/names such as `26:12`, `27:39`, `28:5`)

---

## 5. Complete Itemized Edit Log (58 Surgical Edits)

### `GEN 26` (18 edits)
- **`26:2` (`ODV`):** `Yahweh appeared to him and said, “Do not go down to Egypt; settle in the land that I tell you.` → `Yahweh appeared to Isaac and said, “Do not go down to Egypt; live in the land I tell you to stay in.` *(breaks 12w overlap)*
- **`26:3` (`ODV`):** `Live as a resident foreigner in this land, and I will be with you and bless you. For I will give all these lands to you and to your offspring, and I will uphold the oath I swore to your father Abraham.` → `Stay as a resident foreigner in this land; I will remain with you and bless you. To you and your offspring I will give all these lands, fulfilling the oath I swore to your father Abraham.` *(breaks 13w overlap)*
- **`26:4` (`ODV`):** `I will multiply your offspring like the stars in the sky and give all these lands to your offspring, and through your offspring all the nations of the earth will be blessed,` → `I will make your descendants as numerous as the stars in the sky, and I will give them all these lands. Through your offspring, every nation on earth will find blessing,` *(breaks 10w + 8w overlaps; harmonizes with `22:17–18 ODV`)*
- **`26:5` (`ODV`):** `because Abraham obeyed my voice and kept my charge, my commands, my statutes, and my instructions.”` → `all because Abraham listened to my voice and faithfully kept my charge, my commands, my statutes, and my instructions.”` *(breaks 10w overlap)*
- **`26:7` (`OLV`):** `…thinking, “Lest the men of the place kill me on account of Rebekah, because she is fair to look upon.”` → `…fearing the men of the place might kill him because of Rebekah, for she was fair to look upon.` *(removes `Lest`; breaks ESV verbatim)*
- **`26:8` (`OLV`):** `When he had been there a long time, Abimelech, king of the Philistines, looked out through a window and saw—and behold, Isaac was caressing his wife Rebekah.` → `After many days had passed there, Abimelech, king of the Philistines, looked out from a window and saw—and behold, Isaac was caressing his wife Rebekah.` *(breaks 18w overlap & ESV verbatim; echoes `כִּי אָרְכוּ־לוֹ שָׁם הַיָּמִים`)*
- **`26:8` (`ODV`):** `After Isaac had been there a long time, Abimelech, king of the Philistines, looked out through a window and saw Isaac affectionately caressing his wife Rebekah.` → `After Isaac had been living there quite a while, King Abimelech of the Philistines happened to look down from a window and saw Isaac affectionately caressing his wife Rebekah.` *(vivid narrative pacing; preserves `caressing`)*
- **`26:9` (`OLV`):** `…Isaac answered him, “Because I thought, ‘Lest I die because of her.’”` → `…Isaac answered him, “Because I feared I would die on her account.”` *(removes `Lest`)*
- **`26:10` (`ODV`):** `…One of the men here could easily have slept with your wife, and you would have brought guilt down on us!”` → `…One of the men here could easily have slept with her, and you would have saddled us with guilt!”` *(breaks 9w overlap)*
- **`26:12` (`OLV`):** `And Isaac sowed in that land and reaped in the same year a hundredfold, for Yahweh blessed him.` → `And Isaac sowed in that land, and in that very year he harvested a hundredfold, for Yahweh blessed him.` *(breaks 14w ESV verbatim)*
- **`26:13` (`OLV`):** `And the man became great, and he grew steadily greater until he became exceedingly wealthy.` → `And the man became great, growing greater and greater until he became immensely wealthy.` *(removes `exceedingly`; preserves triple `גָּדַל` crescendo)*
- **`26:15` (`ODV`):** `Now the Philistines had plugged up all the wells that his father’s servants had dug during Abraham’s lifetime, filling them in with dirt.` → `Now the Philistines had stopped up every well dug by his father’s servants during Abraham’s lifetime, packing them full of dirt.` *(breaks 9w overlap)*
- **`26:20` (`ODV`):** `But the herdsmen of Gerar quarreled with Isaac’s herdsmen, claiming, “This water is ours!” So Isaac named the well Esek, because they argued with him over it.` → `Soon the herders from Gerar got into a dispute with Isaac’s men, insisting, “This water belongs to us!” So Isaac named the well Esek, because they had contested it with him.` *(breaks 9w overlap; echoes `הִתְעַשְּׂקוּ`)*
- **`26:21` (`ODV`):** `So they dug another well, and they quarreled over that one too; therefore Isaac named it Sitnah.` → `Then they dug a different well, and a quarrel broke out over that one as well; so Isaac named it Sitnah.` *(breaks 10w overlap)*
- **`26:22` (`ODV`):** `Moving farther away, he dug another well, and no one quarreled over this one. So he named it Rehoboth, saying, “Now at last Yahweh has made room for us, and we will be fruitful in the land.”` → `Moving farther away, he dug another well, and no one fought over this one. So he named it Rehoboth, declaring, “At last Yahweh has opened up space for us, so we will be fruitful in the land.”` *(breaks 8w overlap; preserves `be fruitful`)*
- **`26:24` (`ODV`):** `That very night Yahweh appeared to him and said, “I am the God of your father Abraham. Do not be afraid, for I am with you; I will bless you and multiply your offspring for the sake of my servant Abraham.”` → `That very night Yahweh appeared to him and spoke: “I am the God of Abraham, your father. Do not be afraid—I am with you. I will bless you and make your offspring numerous for the sake of my servant Abraham.”` *(breaks 15w + 12w overlaps)*
- **`26:28` (`ODV`):** `They answered, “We can clearly see that Yahweh has been with you. So we said, ‘Let us bind ourselves by a sworn oath between us and you, and let us make a covenant with you` → `They answered, “We have seen unmistakably that Yahweh is with you, so we decided, ‘Let us seal a sworn oath between our side and yours, and strike a covenant with you` *(breaks 12w + 10w overlaps; echoes `כָּרַת`)*
- **`26:29` (`ODV`):** `that you will do us no harm, just as we have not harmed you, but have done nothing except good for you and sent you away in peace.’ You are now truly blessed by Yahweh.”` → `promising you will not harm us, just as we never laid a hand on you, showed you only kindness, and sent you off in peace.’ Clearly, you are one whom Yahweh has blessed.”` *(breaks 12w + 8w overlaps; preserves `in peace`)*

### `GEN 27` (14 edits)
- **`27:3` (`ODV`):** `So get your hunting gear—your quiver and your bow—go out into the open country, and hunt some wild game for me.` → `So grab your hunting gear—quiver and bow—head out to the fields, and hunt down some wild game for me.` *(breaks 16w overlap)*
- **`27:4` (`ODV`):** `Prepare my favorite savory meal and bring it to me to eat, so that I can give you my heartfelt blessing before I die.”` → `Cook my favorite savory dish and bring it in, so I can eat and give you my heartfelt blessing before I die.”` *(breaks 9w overlap)*
- **`27:5` (`ODV`):** `Now Rebekah had been listening while Isaac spoke to his son Esau. So Esau headed out into the open country to hunt game and bring it home.` → `Now Rebekah had overheard Isaac talking to Esau, so off Esau went to the fields to hunt down some game and bring it back.` *(breaks 9w + 8w overlaps)*
- **`27:10` (`ODV`):** `Then you will take it to your father to eat, so that he may bless you before he dies.”` → `Then carry the meal in so your father can eat and give you his blessing before he dies.”` *(breaks 13w overlap)*
- **`27:21` (`ODV`):** `Then Isaac said to Jacob, “Come closer, my son, and let me touch you to see whether you really are my son Esau or not.”` → `Then Isaac told Jacob, “Come closer, my son, and let me feel you to find out if you are truly my son Esau.”` *(breaks 9w overlap)*
- **`27:23` (`ODV`):** `Isaac failed to recognize him because his hands were hairy like those of his brother Esau, so he went ahead and blessed him.` → `Isaac did not recognize him, since his hands felt as hairy as his brother Esau’s, so he proceeded to bless him.` *(breaks 8w overlap; tactile imagery)*
- **`27:28` (`OLV`):** `May God give you of the dew of heaven,\nand of the fatness of the earth,\nand abundance of grain and new wine.` → `May God give you from the dew of the heavens,\nfrom the fatness of the earth,\nand grain and new wine in abundance.` *(breaks ESV/KJV poetic verbatim; plural `heavens`)*
- **`27:29` (`OLV`):** `…and may your mother’s sons bow down to you.\nCursed be everyone who curses you,\nand blessed be everyone who blesses you!”` → `…and let the sons of your mother bow down to you.\nCursed be those who curse you,\nand blessed be those who bless you!”` *(breaks 13w ESV/NRSV/NASB run; harmonizes `12:3` & pl. participles)*
- **`27:29` (`ODV`):** `Rule as master over your brothers,` → `Rule over your brothers as master,` *(breaks 9w overlap)*
- **`27:33` (`OLV`):** `…and I blessed him—and indeed, he shall be blessed!”` → `…and I blessed him—yes, and blessed he shall be!”` *(breaks ESV `indeed` verbatim; closer to `גַּם־בָּרוּךְ`)*
- **`27:33` (`ODV`):** `Isaac began to tremble uncontrollably and exclaimed, “Then who was it that hunted game and brought it to me? I ate it all before you arrived, and I blessed him—and indeed, blessed he will remain!”` → `Isaac began to tremble uncontrollably and gasped, “Then who was that hunter who brought me his game? I ate it all before you got here, and I blessed him—and blessed he will remain!”` *(breaks 14w overlap)*
- **`27:34` (`OLV`):** `…he burst out with an exceedingly loud and bitter cry,` → `…he burst out with an intensely loud and bitter cry,` *(removes `exceedingly`)*
- **`27:39` (`OLV`):** `“Behold, away from the fatness of the earth shall your dwelling be,\nand away from the dew of heaven on high.` → `“Behold, your dwelling shall stand away from the fatness of the earth,\nand away from the dew of the heavens on high.` *(breaks 20w ESV run & 7w overlap; plural `heavens`)*
- **`27:41` (`ODV`):** `Esau held a bitter grudge against Jacob because of the blessing his father had given him, and he told himself, “The days of mourning for my father are not far off—and then I will kill my brother Jacob.”` → `Esau nursed a deep grudge against Jacob over the blessing his father had pronounced. “My father’s days of mourning are coming soon,” he muttered to himself, “and then I will kill my brother Jacob.”` *(breaks 9w overlap; preserves `kill`)*

### `GEN 28` (9 edits)
- **`28:3` (`ODV`):** `May God Almighty bless you, make you fruitful, and increase your numbers so that you become a community of many peoples.` → `May God Almighty bless you—making you fruitful and expanding your numbers into a gathering of many peoples.` *(breaks 9w overlap; preserves `God Almighty`)*
- **`28:4` (`ODV`):** `May he grant the blessing of Abraham to you and to your offspring with you, so that you may take possession of the land where you now live as a foreigner—the very land God gave to Abraham.”` → `May he pass on Abraham’s blessing to both you and your offspring, so you may claim possession of the land where you now live as a foreigner—the very land God gave to Abraham.”` *(breaks 12w + 8w overlaps; preserves `offspring` & `possession`)*
- **`28:5` (`ODV`):** `Then Isaac sent Jacob on his way to Paddan-aram, to Laban son of Bethuel the Aramean—the brother of Rebekah, who was the mother of Jacob and Esau.` → `So Isaac sent Jacob off to Paddan-aram to stay with Laban, the Aramean son of Bethuel and brother of Rebekah—the mother of Jacob and Esau.` *(breaks 13w overlap)*
- **`28:6` (`ODV`):** `Esau learned that Isaac had blessed Jacob and sent him off to Paddan-aram to find a wife there, and that while blessing him he had commanded him, “Do not marry any of the Canaanite women.”` → `Esau discovered that Isaac had given Jacob his blessing and dispatched him to Paddan-aram to find a wife, charging him with these words: “Do not marry any of the Canaanite women.”` *(breaks 8w overlap)*
- **`28:9` (`ODV`):** `So Esau went to Ishmael’s family and married Mahalath—the daughter of Abraham’s son Ishmael and sister of Nebaioth—in addition to the wives he already had.` → `So Esau went to Ishmael’s family and took Mahalath as another wife alongside the ones he already had; she was the sister of Nebaioth and daughter of Ishmael, Abraham’s son.` *(breaks 11w + 8w overlaps)*
- **`28:11` (`ODV`):** `When he reached a certain place, he stopped there for the night because the sun had set. Taking one of the stones lying there, he placed it under his head and lay down to sleep.` → `He arrived at a certain place after sundown and camped there for the night. He picked up one of the stones lying around, rested his head against it, and lay down to sleep right there.` *(breaks 14w overlap; accurate `head-place`)*
- **`28:13` (`ODV`):** `Standing above it was Yahweh himself, and he declared, “I am Yahweh, the God of your grandfather Abraham and the God of Isaac. The land on which you are lying I will give to you and to your offspring.` → `Standing above it was Yahweh himself, and he declared, “I am Yahweh, God of your grandfather Abraham and God of Isaac. I am going to give this very land where you are lying to you and your offspring.` *(breaks 21w overlap; preserves `Yahweh` 2× & `offspring`)*
- **`28:15` (`ODV`):** `Look—I am with you! I will watch over you wherever you go, and I will bring you safely back to this land. I will never abandon you until I have fulfilled everything I have promised you.”` → `Look—I am with you! I will guard you wherever you travel, and I will lead you back to this land. I will never abandon you until I have accomplished everything I have promised you.”` *(breaks 9w overlap)*
- **`28:18` (`ODV`):** `Early the next morning, Jacob got up, took the stone he had placed under his head, stood it upright as a memorial pillar, and poured olive oil over the top of it.` → `Early the next morning, Jacob got up, lifted the stone from beneath his head, set it upright as a memorial pillar, and poured olive oil over its top.` *(breaks 8w overlap)*

### `GEN 29` (9 edits)
- **`29:3` (`ODV`):** `Whenever all the flocks were gathered there, the shepherds would roll the stone away from the well’s opening, water the sheep, and then roll the stone back into place over the well.` → `Only once every flock had assembled would the shepherds shift the stone off the well’s opening, let the sheep drink, and set the stone back over the well.` *(breaks 12w overlap)*
- **`29:13` (`ODV`):** `As soon as Laban heard the news about his sister’s son Jacob, he ran out to meet him, threw his arms around him, kissed him, and brought him home. There Jacob told Laban everything that had happened.` → `The moment Laban heard word of his nephew Jacob—his sister’s son—he raced out to greet him, threw his arms around him, kissed him, and brought him home. There Jacob recounted everything that had happened.` *(breaks 8w overlap)*
- **`29:15` (`ODV`):** `Then Laban said to Jacob, “Just because you are my relative does not mean you should work for me for nothing. Tell me—what wages do you want?”` → `Then Laban spoke to Jacob: “You are my relative, yet that is no reason for you to work for me without pay. Tell me—what wages do you want?”` *(breaks 10w overlap)*
- **`29:21` (`ODV`):** `Then Jacob said to Laban, “Give me my wife! My contracted time is complete, and I want to sleep with her.”` → `So Jacob told Laban, “Hand over my wife! My term of service is up, and I want to sleep with her.”` *(breaks 9w overlap)*
- **`29:23` (`ODV`):** `When evening came, however, Laban took his daughter Leah and brought her to Jacob, and Jacob slept with her.` → `When evening fell, however, Laban slipped his daughter Leah in to Jacob instead, and Jacob slept with her.` *(breaks 10w overlap; sharpens Laban’s stealth)*
- **`29:25` (`ODV`):** `When morning came, there she was—Leah! Jacob confronted Laban: “What have you done to me? Didn’t I work for you to get Rachel? Why have you deceived me like this?”` → `When morning dawned, there she was—Leah! Jacob confronted Laban: “What have you done to me? Did I not work for you to get Rachel? Why have you deceived me like this?”` *(eliminates `Didn’t` contraction)*
- **`29:31` (`ODV`):** `When Yahweh saw that Leah was unloved, he enabled her to have children, while Rachel remained unable to conceive.` → `Seeing that Leah was unloved, Yahweh enabled her to have children, while Rachel remained unable to conceive.` *(breaks 8w overlap)*
- **`29:32` (`ODV`):** `…“Yahweh has noticed my misery—surely now my husband will love me.”` → `…“Yahweh has noticed my misery—surely my husband will love me now.”` *(breaks 7w overlap)*
- **`29:33` (`ODV`):** `…“Yahweh has heard that I am unloved,” she said,` → `…“Because Yahweh heard how unloved I am,” she said,` *(breaks 7w overlap)*

### `GEN 30` (8 edits)
- **`30:9` (`ODV`):** `When Leah realized she had stopped having children, she took her servant Zilpah and gave her to Jacob as a secondary wife.` → `When Leah realized she had stopped bearing children, she took Zilpah, her servant, and gave her to Jacob as a secondary wife.` *(breaks 8w overlap)*
- **`30:14` (`ODV`):** `…Rachel asked Leah, “Please give me some of your son’s mandrakes.”` → `…“Please share some of your son’s mandrakes with me,” Rachel asked Leah.` *(breaks 9w overlap)*
- **`30:15` (`ODV`):** `Leah shot back, “Isn’t it enough that you have taken my husband? Now you want to take my son’s mandrakes too?” Rachel answered, “Very well, then—he can sleep with you tonight in exchange for your son’s mandrakes.”` → `Leah shot back, “Is it not enough that you have taken my husband? Now you want to take my son’s mandrakes too?” Rachel answered, “Very well, then—he can sleep with you tonight as payment for your son’s mandrakes.”` *(eliminates `Isn’t` contraction; breaks 9w overlap; echoes `שָׂכָר`)*
- **`30:18` (`ODV`):** `Leah said, “God has rewarded me for giving my servant to my husband.” So she named him Issachar.` → `Leah declared, “God has paid my wages for giving my servant to my husband.” That is why she named him Issachar.` *(breaks 8w overlap; echoes `שָׂכָר`)*
- **`30:20` (`ODV`):** `Leah said, “God has presented me with a wonderful gift! Now at last my husband will honor me, since I have given him six sons.” So she named him Zebulun.` → `Leah declared, “God has presented me with a wonderful gift! Now at last my husband will honor me, since I have borne six sons for him.” That is why she named him Zebulun.` *(breaks 8w overlap)*
- **`30:24` (`ODV`):** `She named him Joseph, saying, “May Yahweh add another son for me!”` → `“May Yahweh add another son for me!” she prayed, naming him Joseph.` *(breaks 8w overlap; keeps `Yahweh` + `add` pun)*
- **`30:42` (`ODV`):** `…As a result, the weaker animals went to Laban and the stronger ones to Jacob.` → `…So Laban ended up with the weaker animals, and Jacob got the stronger ones.` *(breaks 8w overlap)*
- **`30:43` (`OLV`):** `Thus the man grew exceedingly prosperous,` → `Thus the man burst forth into immense prosperity,` *(removes `exceedingly`; restores `וַיִּפְרֹץ` echo linking `28:14 → 30:30 → 30:43`)*

---

## 6. Post-Edit Verification (`pipeline/export_bible.py:audit_ot_chapter`)

```text
GEN 26: 35v | errors=0, warnings=0 | H3068 7/7/7 | OAV 15/15, OLV 14/14, ODV 15/15
GEN 27: 46v | errors=0, warnings=0 | H3068 3/3/3 | OAV 32/32, OLV 32/32, ODV 36/36
GEN 28: 22v | errors=0, warnings=0 | H3068 4/4/4 | OAV 6/6,   OLV 6/6,   ODV 6/6
GEN 29: 35v | errors=0, warnings=0 | H3068 4/4/4 | OAV 19/19, OLV 20/20, ODV 24/24
GEN 30: 43v | errors=0, warnings=0 | H3068 3/3/3 | OAV 22/22, OLV 22/22, ODV 24/24

TOTAL: 181v | 0 errors, 0 warnings
H3068: 21/21 WLC, 21/21 OAV (YHWH), 21/21 OLV (Yahweh), 21/21 ODV (Yahweh)
is_poetry: [27:27, 27:28, 27:29, 27:39, 27:40] | All-caps LORD: 0 | Single [...] OLV/ODV: 0
Straight ASCII quotes: 0 | Note asterisks: 0 | Stray newlines: 0
ODV shall: 0 | ODV contractions: 0 | OLV lest: 0 | OLV exceedingly: 0
OLV/ODV >=10w overlaps: 0 (down from 25) | >=7w overlaps: 36 (down from 84)
Pass 2A note fixes (28:3, 30:42): 2/2 INTACT
```
*(Ready for Wave 3 Two-Stage Blind Back-Translation Audit.)*
