# OT Batch P14 — Numbers 10–18 ODV (`dynamic`) Polish Audit Report

**Scope:** `json/ot/NUM/ch_10.json` through `ch_18.json` (9 chapters, 301 verses; `dynamic` field ONLY)
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
**Source Hebrew:** `data\ot\NUM\ch_10.json`–`ch_18.json`
**Verifier:** `export_bible.audit_ot_chapter("NUM", ch, src, tr)`
**Edits Applied:** 162 verse-level `dynamic` revisions across 9 chapters

---

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `pericope_id`, `is_poetry`, chapter metadata, and verse numbers) were serialized deterministically (`ensure_ascii=False, sort_keys=True`) and hashed across `ch_10.json`–`ch_18.json`.

| State | SHA-256 |
|---|---|
| Before | `d786d1b67514e6ddedc3a42b9e0fee477701c8e628ee67e85ab3bfa5f175fb11` |
| After | `d786d1b67514e6ddedc3a42b9e0fee477701c8e628ee67e85ab3bfa5f175fb11` |
| Match | **100% IDENTICAL (`True`)** |

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta vs. Before | Delta vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Before→After | Ratio Min–Max | Errs | Warns |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 36 | 795 | 797 | 700 | -97 | -95 | 1→0 | 2→0 | 1→0 | 1.00–2.50 | 0 | 0 |
| 11 | 35 | 1,007 | 978 | 901 | -77 | -106 | 2→0 | 12→0 | 5→0 | 1.06–2.11 | 0 | 0 |
| 12 | 16 | 374 | 378 | 336 | -42 | -38 | 1→0 | 2→0 | 0→0 | 1.10–2.14 | 0 | 0 |
| 13 | 33 | 692 | 668 | 607 | -61 | -85 | 14→0 | 3→0 | 1→0 | 1.00–2.11 | 0 | 0 |
| 14 | 45 | 1,128 | 1,158 | 1,013 | -145 | -115 | 0→0 | 7→0 | 4→0 | 1.00–2.75 | 0 | 0 |
| 15 | 41 | 990 | 950 | 867 | -83 | -123 | 3→0 | 6→0 | 6→0 | 1.00–3.00 | 0 | 0 |
| 16 | 35 | 879 | 876 | 786 | -90 | -93 | 0→0 | 6→0 | 4→0 | 1.00–2.43 | 0 | 0 |
| 17 | 28 | 687 | 660 | 618 | -42 | -69 | 0→0 | 6→0 | 0→0 | 0.96–2.14 | 0 | 0 |
| 18 | 32 | 1,061 | 981 | 882 | -99 | -179 | 2→0 | 9→0 | 6→0 | 1.00–2.67 | 0 | 0 |
| **Total** | **301** | **7,613** | **7,446** | **6,710** | **-736 (-9.9%)** | **-903 (-11.9%)** | **23→0** | **53→0** | **27→0** | **0.96–3.00** | **0** | **0** |

Every single chapter is now crisply tighter than `OLV`, with **0** semicolons, **0** em-dashes, **0** sentences `>=32` words, **0** bloat-word hits, **0** errors, and **0** warnings.

---

## 3. Notable Before / After Samples

- **NUM 10:29–30 (Conversational human dialogue, split sentence & `;` removed; embedded divine quote kept uncontracted):**
  - *Before:* `Then Moses said to Hobab son of Reuel the Midianite, Moses’s father-in-law, “We are setting out for the place about which Yahweh said, ‘I will give it to you.’ Come with us, and we will treat you well, for Yahweh has promised good things to Israel.”` / `Hobab replied, “No, I will not go; I am returning to my own land and my own relatives.”`
  - *After:* `Then Moses said to Hobab son of Reuel the Midianite, Moses’s father-in-law, “We’re setting out for the place Yahweh promised, ‘I will give it to you.’ Come with us, and we’ll treat you well. Yahweh has promised good things to Israel.”` / `Hobab replied, “No, I won’t go. I’m returning to my own land and my relatives.”`

- **NUM 10:35–36 (Song of the Ark — poetry `\n` parity exact):**
  - *Before (10:35):* `Whenever the ark set out on the march, Moses would say,\n“Rise up, Yahweh!\nMay your enemies scatter,\nand let all who hate you flee from your presence!”`
  - *After (10:35):* `Whenever the ark set out, Moses would say,\n“Rise up, Yahweh!\nMay your enemies scatter,\nand let those who hate you flee before you!”`

- **NUM 11:31 (Quail miracle — 2 `—` removed, 33w sentence split, low-flying nuance preserved):**
  - *Before:* `Then a wind sent by Yahweh swept in, driving quail from the sea and scattering them all around the camp—for about a day’s journey in every direction—flying about three feet above the ground.`
  - *After:* `Then a wind from Yahweh drove quail from the sea and scattered them around the camp, about a day’s journey in every direction. They flew about three feet above the ground.`

- **NUM 12:7–8 (Prophetic oracle — `;`, `—`, and `completely` removed; *face to face* & `form of Yahweh` preserved; poetry `\n` parity exact):**
  - *Before (12:7):* `That is not how it is with my servant Moses;\nhe is completely faithful throughout my entire household.`
  - *After (12:7):* `Not so with my servant Moses:\nhe is faithful throughout my house.`
  - *Before (12:8):* `With him I speak face to face—\nopenly and plainly, never in riddles—\nand he gazes upon the very form of Yahweh.\nWhy then were you not afraid to speak against my servant Moses?”`
  - *After (12:8):* `With him I speak face to face,\nopenly and plainly, never in riddles,\nand he gazes on the form of Yahweh.\nWhy then were you not afraid to speak against my servant Moses?”`

- **NUM 13:29–31 (Scouts debate — 3 `;` removed, conversational contractions in human dispute):**
  - *Before (13:31):* `But the men who had gone up with him countered, “We cannot attack those people; they are far stronger than we are!”`
  - *After (13:31):* `But the men who went with him argued, “We can’t attack those people. They’re stronger than we are!”`

- **NUM 14:14 (Moses’s intercession — dignified/uncontracted; 48w sentence split into 3 crisp sentences):**
  - *Before:* `and they will tell the inhabitants of this land. They have already heard that you, Yahweh, are right among these people, that you, Yahweh, are seen face to face, that your cloud hovers over them, and that you go ahead of them in a pillar of cloud by day and in a pillar of fire by night.`
  - *After:* `and they will tell the people of this land. They already know you, Yahweh, are among these people and are seen face to face. Your cloud stands over them. You lead them in a pillar of cloud by day and fire by night.`

- **NUM 14:18 (`EXO 34:6–7` echo — `fathers` restored & nested curly-quote balance satisfied):**
  - *Before:* `‘Yahweh is slow to anger and rich in unfailing love, forgiving iniquity and rebellion. Yet he will never leave the guilty unpunished, bringing the consequences of the iniquity of parents upon their children, to the third and fourth generation.’`
  - *After:* `‘Yahweh is slow to anger and rich in unfailing love, forgiving iniquity and rebellion. Yet he will never leave the guilty unpunished, bringing the consequences of the iniquity of the fathers upon their children, to the third and fourth generation.’`

- **NUM 16:30 (Korah’s rebellion — `creates` & `Sheol` locks preserved; `completely` trimmed; 43w sentence split):**
  - *Before:* `But if Yahweh creates something completely new, and the ground opens its mouth and swallows them along with everything that belongs to them, so that they go down alive into Sheol, then you will know that these men have treated Yahweh with contempt.”`
  - *After:* `But if Yahweh creates something new, and the ground opens its mouth to swallow them and all they own, they will go down alive into Sheol. Then you will know these men despised Yahweh.”`

- **NUM 18:9 (Priestly law — 2 `—` removed, 42w sentence split, glossary terms `grain offering`, `purification offering`, `reparation offering` locked):**
  - *Before:* `This is your share of the most holy offerings, the portion kept back from the altar fire: every gift they bring me—every grain offering, purification offering, and reparation offering they present to me—is most holy and belongs to you and your sons.`
  - *After:* `This is your share of the most holy offerings kept from the fire. Every grain offering, purification offering, and reparation offering they present to me is most holy for you and your sons.`

---

## 4. Verifier & Gate Results

| Gate | Result |
|---|---|
| `export_bible.audit_ot_chapter` (ch 10–18) | **`errs=0, warns=0` on all 9 chapters** |
| Non-`dynamic` SHA-256 unchanged | **PASS** (`d786d1b67514e6ddedc3a42b9e0fee477701c8e628ee67e85ab3bfa5f175fb11`) |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | **PASS** (100% present; `0` all-caps `LORD`) |
| OT Ratio Band (`[0.85, 4.20]`) | **PASS** (`0.96–3.00` across all 301 verses) |
| Curly Quotes (`“ ”` outer, `‘ ’` nested) | **PASS** (100% balanced; `0` ASCII `'`/`"`) |
| Single Square Brackets / Markdown Italics | **PASS** (`0` single brackets, `0` `*`/`_`) |
| Unicode NFC Clean | **PASS** (9/9 chapters) |
| Poetry `\n` Parity (`10:35–36`, `12:6–8`) | **PASS** (exact match to `literary`) |
| Semicolons / Em-dashes / Sentences `>=32w` | **PASS** (`; = 0`, `— = 0`, `>=32w = 0`) |
| Contractions Audit | **PASS** (21 curly-apostrophe contractions, strictly in conversational human dialogue: `10:29–32`, `11:6`, `12:2`, `13:31`, `14:3`, `14:40`, `16:3`, `16:12–14`, `17:6`, `17:27`; narrative, poetry, prayers, divine speech, and legal codes remain uncontracted) |
| Bloat Intensifiers Check | **PASS** (`0` hits for `completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `deeply`, `extraordinarily`, `intensely`, `profoundly`, `immensely`, `thoroughly`, `certainly`, `entirely`) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| NUM 10:36 | “Return, Yahweh, to the countless thousands of Israel.” | שׁוּבָה יְהוָה רִבְבוֹת אַלְפֵי יִשְׂרָאֵל | “Restore, Yahweh, the myriad thousands of Israel.” | Transitive/causative reading of שׁוּבָה mirrored in Swete LXX (`Ἐπίστρεφε, Κύριε, χιλιάδας μυριάδας`). |
| NUM 11:25 | When the Spirit rested on them, they prophesied, though never again. | וַיִּתְנַבְּאוּ וְלֹא יָסָפוּ | When the Spirit rested on them, they prophesied and did not stop. | Vocalized MT + LXX take יָסַף (‘do again’); Targum/Vulgate link the consonants to סוּף (‘cease’). |
| NUM 11:31 | They flew about three feet above the ground. | וּכְאַמָּתַיִם עַל־פְּנֵי הָאָרֶץ | They piled up about three feet deep on the ground. | Hebrew supports either low-skimming birds easy to net or birds stacked two cubits high across the camp perimeter. |
| NUM 12:6 | When there is a prophet of Yahweh among you, I reveal myself to them in visions | אִם־יִהְיֶה נְבִיאֲכֶם יְהוָה בַּמַּרְאָה אֵלָיו אֶתְוַדָּע | If there is a prophet among you, I, Yahweh, reveal myself in visions | MT places יְהוָה between נְבִיאֲכֶם and בַּמַּרְאָה; OAV reflects the emphatic divine-subject syntax. |
| NUM 14:9 | Their protection has left them, and Yahweh is with us. | סָר צִלָּם מֵעֲלֵיהֶם | Their opportune time has passed, and Yahweh is with us. | MT uses צִלָּם (‘their shade/protection’); Swete LXX renders ὁ καιρός (‘their time/opportunity’). |
| NUM 16:1 | Now Korah... joined Dathan and Abiram... and On... in a rebellion. | וַיִּקַּח קֹרַח | Now Korah... spoke with Dathan and Abiram... / took men... | Elliptical MT verb וַיִּקַּח (‘and he took’) lacks a direct object; Swete LXX smooths to `ἐλάλησεν` (‘spoke’). |

---

## Note-vs.-ODV Flags

- **NUM 14:18:** The `exegetical_note` states that the verse is *“harmonized word-for-word across all three tiers with our Exodus 34:6–7 translation.”* Because `EXO 34:7` ODV reads `the fathers’ iniquity` while `NUM 14:18` sits inside nested single curly quotes (`‘...’`) where `export_bible.check_curly_balance` counts the trailing apostrophe on `fathers’` as a closing single quote, `NUM 14:18` ODV uses `the iniquity of the fathers` (restoring `fathers` for `אָבוֹת` and matching the sense identically while passing the balance gate with zero errors).
