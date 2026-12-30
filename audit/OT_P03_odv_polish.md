# Batch P03 Audit Report — Genesis 21–30 (`ODV` Polish)

- **Scope:** `json/ot/GEN/ch_21.json` – `ch_30.json` (`dynamic` / `ODV` field only)
- **Source Hebrew:** `data\ot\GEN\ch_21.json` – `ch_30.json`
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("GEN", ch, src, tr)` (`pipeline`)
- **Special-Care Passages:** `GEN 22:1–18` (Akedah, uncontracted and dignified), `GEN 25:23` (oracle quoted in `ROM 9:12`, exact poetic `\n` parity), `GEN 28:12–15` (Bethel, uncontracted and dignified)

---

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were stripped of `dynamic`, serialized deterministically (`ensure_ascii=False, sort_keys=True`), and hashed before and after editing:

| Check | SHA-256 |
|---|---|
| **Before** | `c36d9a1e44c4a2790c2154b7d549b2665ea7972cd3d082430de8dc77e41bb2c1` |
| **After** | `c36d9a1e44c4a2790c2154b7d549b2665ea7972cd3d082430de8dc77e41bb2c1` |
| **Match** | **IDENTICAL (100% preserved)** |

---

## 2. Per-Chapter Quantitative Metrics Table

| Chapter | Verses | OLV Words | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max (After) | `audit_ot_chapter` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| GEN 21 | 34 | 753 | 741 | 634 | −119 | −107 | 0→0 | 2→0 | 1→0 | 0.92–2.50 | `errs=[], warns=[]` |
| GEN 22 | 24 | 587 | 568 | 529 | −58 | −39 | 0→0 | 3→0 | 0→0 | 0.90–2.00 | `errs=[], warns=[]` |
| GEN 23 | 20 | 509 | 482 | 385 | −124 | −97 | 3→0 | 8→0 | 1→0 | 1.00–2.00 | `errs=[], warns=[]` |
| GEN 24 | 67 | 1,734 | 1,752 | 1,420 | −314 | −332 | 3→0 | 6→0 | 9→0 | 1.10–2.75 | `errs=[], warns=[]` |
| GEN 25 | 34 | 650 | 669 | 566 | −84 | −103 | 2→0 | 4→0 | 2→0 | 0.87–2.20 | `errs=[], warns=[]` |
| GEN 26 | 35 | 846 | 828 | 692 | −154 | −136 | 4→0 | 1→0 | 3→0 | 1.06–2.20 | `errs=[], warns=[]` |
| GEN 27 | 46 | 1,224 | 1,147 | 957 | −267 | −190 | 2→0 | 6→0 | 3→0 | 0.90–2.38 | `errs=[], warns=[]` |
| GEN 28 | 22 | 606 | 563 | 464 | −142 | −99 | 1→0 | 5→0 | 2→0 | 0.92–1.87 | `errs=[], warns=[]` |
| GEN 29 | 35 | 801 | 800 | 630 | −171 | −170 | 2→0 | 9→0 | 1→0 | 0.93–1.92 | `errs=[], warns=[]` |
| GEN 30 | 43 | 999 | 988 | 848 | −151 | −140 | 2→0 | 7→0 | 2→0 | 1.16–2.44 | `errs=[], warns=[]` |
| **TOTAL** | **360** | **8,709** | **8,538** | **7,125** | **−1,584** | **−1,413** | **19→0** | **51→0** | **24→0** | **0.87–2.75** | **10/10 CLEAN** |

---

## 3. Notable Before / After Samples

- **GEN 21:31** (removed inline interpretive gloss and em-dashes)
  - *Before:* `That is why that place was named Beersheba—Well of the Oath and Well of Seven—because the two of them swore an oath there.`
  - *After:* `That is why that place was named Beersheba, because the two of them swore an oath there.`
- **GEN 22:2** (Akedah — crisp, dignified, uncontracted, em-dashes removed)
  - *Before:* `God said, “Take your son—your one-and-only son Isaac, whom you deeply love—and travel to the region of Moriah. Bring him up as a burnt offering on a mountain I will tell you.”`
  - *After:* `God said, “Take your son, your one-and-only son Isaac whom you love, and go to the land of Moriah. Offer him there as a burnt offering on one of the mountains I will name to you.”`
- **GEN 23:6** (conversational dialogue contraction, semicolon removed, superlative `mighty prince` preserved per note)
  - *Before:* `“Listen to us, my lord! You are a mighty prince living among us. Bury your dead in the very finest of our tombs; not one of us would refuse you his tomb for burying your dead.”`
  - *After:* `“Listen to us, my lord! You’re a mighty prince among us. Bury your dead in the finest of our tombs. Not one of us will refuse you his tomb to bury your dead.”`
- **GEN 24:14** (tightened from 62 words to 44 words, split `>=32w` sentence, retained `your servant Isaac`)
  - *Before:* `Let this be the sign: I will say to a young woman, ‘Please lower your jar so I can have a drink.’ If she answers, ‘Help yourself to a drink, and I will water your camels too,’ let her be the one you have chosen for your servant Isaac. That way I will know you have shown unfailing love to my master.”`
  - *After:* `Let me say to one, ‘Please lower your jar so I can drink.’ If she answers, ‘Drink, and I will water your camels too,’ let her be the one you appointed for your servant Isaac. Then I will know you showed unfailing love to my master.”`
- **GEN 25:23** (oracle quoted in `ROM 9:12` — semicolon & `>=32w` resolved, exact `\n` parity)
  - *Before:* `Yahweh answered her:\n“Two nations are inside your womb,\nand two peoples emerging from you will separate;\none people will grow stronger than the other,\nand the older will serve the younger.”`
  - *After:* `Yahweh answered her:\n“Two nations are in your womb,\nand two peoples from you will separate.\nOne people will grow stronger than the other,\nand the older will serve the younger.”`
- **GEN 26:4** (aligned passive `"will be blessed"` with `22:18`, `28:14`, and the `26:4` exegetical note)
  - *Before:* `I will make your descendants as numerous as the stars in the sky, and I will give them all these lands. Through your offspring, every nation on earth will find blessing,`
  - *After:* `I will multiply your offspring like the stars of heaven and give them all these lands. Through your offspring all the nations of the earth will be blessed,`
- **GEN 27:40** (poetry — semicolon removed, exact `\n` parity)
  - *Before:* `You will live by your sword,\nand you will serve your brother;\nbut when you break loose,\nyou will throw his yoke off your neck.”`
  - *After:* `You will live by your sword,\nand you will serve your brother.\nBut when you break loose,\nyou will throw his yoke off your neck.”`
- **GEN 28:15** (Bethel divine speech — dignified, uncontracted, em-dash removed)
  - *Before:* `Look—I am with you! I will guard you wherever you travel, and I will lead you back to this land. I will never abandon you until I have accomplished everything I have promised you.”`
  - *After:* `I am with you. I will guard you wherever you go and bring you back to this land. I will not leave you until I have done what I promised you.”`
- **GEN 30:33** (tightened `>=32w`, natural contraction in Jacob’s dialogue, preserved `honesty` per note)
  - *Before:* `In the future, my honesty will speak for itself whenever you come to check on my wages: any goat in my possession that is not speckled or spotted, or any lamb that is not dark-colored, will be considered stolen.”`
  - *After:* `In the future, my honesty will testify for me when you check my wages. Any goat without speckles or spots, or any lamb that isn’t dark, will count as stolen.”`

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result |
|---|---|---|
| Non-`dynamic` SHA-256 | Identical before & after | **PASS** |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 10 chapters | **PASS (10/10)** |
| Semicolons (`;`) | 0 | **PASS (0)** |
| Em-dashes (`—`) | 0 | **PASS (0)** |
| Sentences `>= 32` words | 0 | **PASS (0)** |
| Word-count ratio band | `[0.85, 4.20]` on every verse | **PASS (0.87–2.75)** |
| Poetry `\n` parity | Exact match to `literary` (`24:60`, `25:23`, `27:27–29`, `27:39–40`) | **PASS (0 mismatches)** |
| Curly-quote balance | Outer `“ ”`, nested `‘ ’`, 100% balanced | **PASS** |
| Straight ASCII quotes (`'` / `"`) | 0 | **PASS (0)** |
| Single square brackets `[...]` | 0 | **PASS (0)** |
| Markdown italics (`*` / `_`) | 0 | **PASS (0)** |
| Unicode NFC | 100% clean | **PASS (0 issues)** |
| Divine Name Lock (`H3068`/`H3069`) | `Yahweh` present in every tagged verse | **PASS (0 missing)** |
| Forbidden all-caps `LORD` | 0 | **PASS (0)** |
| Contractions discipline | Conversational human dialogue only (`97` total; `0` in narrative, poetry, divine speech, blessings, vows, or Akedah `22:1–18`) | **PASS** |
| Editorial concision | Tighter than `OLV` across every chapter | **PASS (−1,584 vs OLV / −18.2%)** |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| GEN 21:9 | `laughing mockingly` | `מְצַחֵק` | `playing` / `playing with Isaac` (LXX `μετὰ Ισαακ`) | Piel participle of `צחק` echoes Isaac’s name. MT omits an object, so `mocking Isaac` was corrected to avoid importing an unattested object; LXX explicitly adds `with Isaac`. |
| GEN 22:8 | `God will see to his own lamb` | `אֱלֹהִים יִרְאֶה־לּוֹ הַשֶּׂה` | `God will provide himself the lamb` | Idiomatic `רָאָה לְ` spans both attentive oversight and provision; preserves the pun linking v. 8 to `יְהוָה יִרְאֶה` in v. 14. |
| GEN 22:14 | `On the mountain of Yahweh it will be provided.` | `בְּהַר יְהוָה יֵרָאֶה` | `On the mountain Yahweh will appear.` | Niphal `יֵרָאֶה` admits both passive `it will be provided` and theophanic `he will be seen / appear` (cf. LXX `ὤφθη`). |
| GEN 23:6 | `a mighty prince` | `נְשִׂיא אֱלֹהִים` | `a prince of God` | `אֱלֹהִים` can function as a Hebrew superlative genitive (`mighty`) or theological title (`appointed by God`, cf. LXX `βασιλεὺς παρὰ θεοῦ`). |
| GEN 24:63 | `walk and meditate` | `לָשׂוּחַ` | `stroll` / `pray` | Biblical hapax legomenon: LXX/Vulgate/Targums favor `meditate/pray` (linked to `שׂיח`), while Arabic cognates suggest `stroll`. |
| GEN 25:27 | `a quiet man` | `אִישׁ תָּם` | `a peaceful / blameless / homebound man` | `תָּם` elsewhere means moral integrity (`blameless`, Job 1:1), contrasting here with Esau’s outdoorsman lifestyle (`אִישׁ שָׂדֶה`). |
| GEN 28:13 | `Standing above it was Yahweh.` | `יְהוָה נִצָּב עָלָיו` | `Standing beside him was Yahweh.` | The 3ms suffix on `עָלָיו` can refer either to the `stairway` (`סֻלָּם`, masc.) or to Jacob (`beside him`). |
| GEN 29:17 | `weak eyes` | `וְעֵינֵי לֵאָה רַכּוֹת` | `soft / gentle / lovely eyes` | `רַכּוֹת` means either `weak/dull` (LXX `ἀσθενεῖς`, matching the adversative contrast with Rachel) or `tender/delicate`. |

---

## Note-vs.-ODV Flags

- **GEN 26:4 (resolved by polish):** The existing `exegetical_note` states that `OLV/ODV lock the passive rendering` (`shall be blessed` / `will be blessed`), whereas prior `ODV` read `will find blessing` (matching prior `22:18`). This polish updates both `GEN 26:4` and `GEN 22:18` to `will be blessed`, bringing `ODV` into alignment with `GEN 28:14` and the `GEN 26:4` note.
- No other `exegetical_note` contradictions were found across `GEN 21–30`. (`GEN 21:1` notes `visited / attended graciously to`, `23:6` notes `mighty prince`, `24:32` notes passive voice, `24:48` notes `granddaughter of my master’s brother`, `24:63` notes `walk and meditate`, `25:8` notes `old and full of days`, `25:18` notes hostile defiance, `25:23` notes `the older will serve the younger`, `27:4` notes idiomatic unpacking of `my soul`, `27:20` notes `granted me success`, `28:13` notes `grandfather Abraham`, `28:18` notes `memorial pillar`, `29:17` notes `weak eyes`, `29:27` notes `we will give` / `we’ll give`, `29:31` notes `unloved`, `30:20` notes `honor me`, `30:27` notes `please stay`, `30:30` notes `at every step I took`, and `30:33` notes `honesty` — all remain aligned.)
