# OT Batch H01 — Joshua 1–12 `ODV` (`dynamic`) Editorial Polish Audit

- **Batch:** H01 (`JOS` chapters 1–12, 303 verses)
- **Files edited:** `json/ot/JOS/ch_01.json` through `ch_12.json` (`dynamic` field only; 301/303 verses refined)
- **Division glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\JOS\ch_01.json`–`ch_12.json`
- **Verifier:** `export_bible.audit_ot_chapter("JOS", ch, src, tr)` (`errs=[]`, `warns=[]` on all 12 chapters)

---

## 1. Before / After Non-`dynamic` SHA-256

Hash computed over `json.dumps(stripped, ensure_ascii=False, sort_keys=True)` for all 12 chapter files after removing only the top-level `dynamic` field on each verse object (preserving `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and all metadata):

| State | SHA-256 |
| --- | --- |
| **Before** | `a5c235a35a72a76d0da3534b419f37e38538655f1dbd7255e0087a53d3d5268a` |
| **After** | `a5c235a35a72a76d0da3534b419f37e38538655f1dbd7255e0087a53d3d5268a` |
| **Match** | **IDENTICAL (100% byte-for-byte preservation)** |

All 12 JSON files are saved as UTF-8 (`ensure_ascii=False, indent=2`) with a single trailing LF newline.

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta vs. OLV | Delta vs. Before | `;` | `—` | `>=32w` | Ratio Min–Max | `errs` / `warns` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| 01 | 18 | 563 | 503 | 436 | -127 | -67 | 1 → **0** | 3 → **0** | 1 → **0** | 1.07–1.94 | **0 / 0** |
| 02 | 24 | 731 | 705 | 593 | -138 | -112 | 0 → **0** | 2 → **0** | 4 → **0** | 1.07–2.27 | **0 / 0** |
| 03 | 17 | 539 | 487 | 401 | -138 | -86 | 0 → **0** | 4 → **0** | 6 → **0** | 0.92–2.22 | **0 / 0** |
| 04 | 24 | 668 | 626 | 476 | -192 | -150 | 1 → **0** | 0 → **0** | 5 → **0** | 0.90–1.83 | **0 / 0** |
| 05 | 15 | 483 | 445 | 341 | -142 | -104 | 1 → **0** | 4 → **0** | 1 → **0** | 0.92–1.71 | **0 / 0** |
| 06 | 27 | 808 | 838 | 608 | -200 | -230 | 2 → **0** | 3 → **0** | 7 → **0** | 0.96–1.70 | **0 / 0** |
| 07 | 26 | 857 | 883 | 681 | -176 | -202 | 4 → **0** | 5 → **0** | 5 → **0** | 0.94–2.00 | **0 / 0** |
| 08 | 35 | 1,039 | 1,076 | 758 | -281 | -318 | 1 → **0** | 9 → **0** | 8 → **0** | 0.90–1.80 | **0 / 0** |
| 09 | 27 | 711 | 723 | 541 | -170 | -182 | 3 → **0** | 7 → **0** | 5 → **0** | 0.88–1.69 | **0 / 0** |
| 10 | 43 | 1,191 | 1,221 | 906 | -285 | -315 | 1 → **0** | 11 → **0** | 3 → **0** | 0.89–1.83 | **0 / 0** |
| 11 | 23 | 621 | 645 | 470 | -151 | -175 | 3 → **0** | 4 → **0** | 2 → **0** | 0.92–1.75 | **0 / 0** |
| 12 | 24 | 428 | 468 | 354 | -74 | -114 | 15 → **0** | 5 → **0** | 5 → **0** | 1.06–1.78 | **0 / 0** |
| **Total** | **303** | **8,639** | **8,620** | **6,565** | **-2,074** | **-2,055** | **32 → 0** | **57 → 0** | **52 → 0** | **0.88–2.27** | **0 / 0** |

*Every chapter is now substantially crisper and tighter than `OLV` (overall `-24.0%` vs. `OLV` and `-23.8%` vs. prior `ODV`), while remaining safely above the `0.85` OT ratio floor and preserving full Hebrew clause fidelity.*

---

## 3. Notable Before / After Samples

- **JOS 1:9** (*Deuteronomic commission anchor restored to exact `strong and courageous`*):
  - **Before:** “Have I not given you this charge? Be strong and bold! Refuse to panic or lose heart, because Yahweh your God remains beside you everywhere you go.”
  - **After:** “Have I not commanded you? Be strong and courageous! Do not be afraid or dismayed, because Yahweh your God is with you wherever you go.”
- **JOS 2:4–5** (*natural curly-apostrophe contractions in Rahab’s urgent dialogue*):
  - **Before:** “The woman, however, had already concealed both men. She answered, “Yes, those men stopped by my house, yet I had no idea where they originated. / At dusk, just as the city gate was about to close, the men left. I have no idea which way they went. Chase after them quickly, and you will catch up with them!””
  - **After:** “But the woman had already hidden them. She answered, “Yes, those men came here, though I didn’t know where they were from. / At dusk, when the gate was about to close, they left. I don’t know where they went. Hurry after them, and you’ll catch them!””
- **JOS 6:17** (*accurate unsoftened `חֵרֶם` rendering, tighter phrasing*):
  - **Before:** “The city and everything inside it are irrevocably devoted to Yahweh for destruction. Only Rahab the prostitute and everyone with her in her house will be spared, because she hid the messengers we sent.”
  - **After:** “The city and everything in it are devoted to destruction for Yahweh. Only Rahab the prostitute and everyone in her house will live, because she hid our messengers.”
- **JOS 7:7** (*locked `Sovereign Yahweh` for `אֲדֹנָי יְהוִה` [`H136` + `H3069`], crisp lament*):
  - **Before:** “Joshua cried out, “Oh no, Sovereign Yahweh! Why did you ever lead this people across the Jordan, only to hand us over to the Amorites to wipe us out? If only we had been willing to stay on the other side of the Jordan!”
  - **After:** “Joshua cried, “Alas, Sovereign Yahweh! Why did you ever bring this people across the Jordan, only to hand us over to the Amorites to die? If only we had stayed across the Jordan!”
- **JOS 10:12–13** (*exact poetic line parity preserved: 3 lines in v. 12, 4 lines in v. 13; `;` removed; `stood still` aligned with note on `דָּמַם I`*):
  - **Before (10:12):** `On the day Yahweh handed the Amorites over to the Israelites, Joshua spoke to Yahweh and cried out in the sight of Israel:` / `“Sun, halt your course above Gibeon;` / `and Moon, pause above the Valley of Aijalon!”`
  - **After (10:12):** `When Yahweh handed the Amorites over to Israel, Joshua spoke to Yahweh before all Israel:` / `“Sun, stand still over Gibeon,` / `and Moon, over the Valley of Aijalon!”`
  - **Before (10:13 L1):** `So the sun stood motionless, and the moon stopped moving,`
  - **After (10:13 L1):** `So the sun stood still, and the moon stopped,`
- **JOS 12:9–10** (*eliminated 15 list semicolons and matched Hebrew asyndetic rhythm*):
  - **Before:** `They were the king of Jericho, one, and the king of Ai near Bethel, one;` / `the king of Jerusalem, one, and the king of Hebron, one;`
  - **After:** `the king of Jericho, one, the king of Ai near Bethel, one,` / `the king of Jerusalem, one, the king of Hebron, one,`

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result |
| --- | --- | --- |
| `export_bible.audit_ot_chapter` | `errs=[]`, `warns=[]` on all 12 chapters | **PASS** (0 errs, 0 warns) |
| Non-`dynamic` SHA-256 | Before == After | **PASS** (`a5c235a35a72a76d0da3534b419f37e38538655f1dbd7255e0087a53d3d5268a`) |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | **PASS** (min `0.88`, max `2.27`) |
| Semicolons (`;`) | Target `0` | **PASS** (`0`) |
| Em-dashes (`—`) | Target `0` | **PASS** (`0`) |
| Sentences `>= 32w` | Target `0` | **PASS** (`0`) |
| Filler bloat & stiff openers | Eliminated | **PASS** (`0` bloat hits, `0` stiff-opener hits) |
| Poetry `\n` parity | Exact match with `literary` | **PASS** (`10:12` = 2/2 `\n`, `10:13` = 3/3 `\n`) |
| OT Curly Quote Balance | Outer `“ ”`, nested `‘ ’`, 100% balanced | **PASS** (`0` balance errors) |
| ASCII quotes (`'`/`"`) | `0` | **PASS** (`0`) |
| Single brackets `[...]` | `0` | **PASS** (`0`) |
| Markdown italics (`*`/`_`) | `0` | **PASS** (`0`) |
| Unicode NFC | 100% clean | **PASS** (`0` violations) |
| Divine Name Lock (`H3068`/`H3069`) | Every verse contains `Yahweh`; `7:7` keeps `Sovereign Yahweh` | **PASS** (`0` errors) |
| All-caps `LORD` | `0` | **PASS** (`0`) |
| `חֵרֶם` / `חָרַם` (`H2763`/`H2764`) | Unsoftened *devoted to destruction* across all 19 verses | **PASS** |
| `חֲזַק וֶאֱמָץ` (`1:6, 7, 9, 18; 10:25`) | Restored *strong and courageous* | **PASS** |
| Explicit male idioms | Preserved (`one man from each tribe` in `3:12; 4:2, 4`, `No man` in `1:5`) | **PASS** |
| Dialogue-only contractions | `’` only in conversational human dialogue | **PASS** (`2:4, 5, 16; 7:3; 8:6; 9:8, 12, 13, 19; 10:6`) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| JOS 1:8 | `meditate on it` / `succeed` | `וְהָגִיתָ` (`הָגָה`, H1897) / `תַּשְׂכִּיל` (`שָׂכַל`, H7919) | `murmur and ponder it` / `act wisely` | `הָגָה` denotes low voiced recitation; `שָׂכַל` unites wise insight with covenant success (cf. glossary H7919). |
| JOS 2:12 | `covenant kindness` | `חָסֶד` / `חֶסֶד` (`חֶסֶד`, H2617) | `steadfast love` / `loyal kindness` | Captures Rahab’s reciprocal pledge within the broader covenant-loyalty range of `חֶסֶד`. |
| JOS 3:4 | `about half a mile` | `אַמָּה` (`אַמָּה`, H520, `2,000 cubits`) | `about two thousand cubits` | Modernizes distance naturally for `ODV` (~900 m / ~3,000 ft); literal measure sits in `OAV`/`OLV`. |
| JOS 5:9 | `Egypt’s disgrace` | `חֶרְפַּת` (`חֶרְפָּה`, H2781) | `Egypt’s reproach` / `taunt of Egypt` | Refers either to Israel’s past slavery in Egypt or Egyptian mockery over wilderness wandering. |
| JOS 6:17 | `devoted to destruction for Yahweh` | `חֵרֶם` (`חֵרֶם`, H2764) | `set apart under the ban to Yahweh` | Glossary-accurate phrasing preserving consecration-for-destruction without softening the total judgment. |
| JOS 10:12 | `Sun, stand still` | `דּוֹם` (`דָּמַם`, H1826) | `Sun, be silent` / `Sun, cease moving` | `דָּמַם I` encompasses both silence and stillness/halting; `stand still` pairs naturally with v. 13. |
| JOS 10:13 | `Book of Jashar` | `הַיָּשָׁר` (`יָשָׁר`, H3477) | `Scroll of the Upright` | Proper title transliteration keeps canonical continuity with 2 Sam 1:18; literal meaning is noted in apparatus. |

---

## Note-vs.-ODV Flags

None. All 9 `exegetical_note` entries referencing `ODV` phrasing (`2:4` plural `them`, `3:16` `starting from the town of Adam`, `5:12` `the day after they ate`, `5:15` plural `sandals`/`feet`, `7:7` `Sovereign Yahweh`, `7:17` passive `was singled out`, `7:21` `under the robe`, `8:32` `that Moses had written`, `8:34` plural `blessings and curses`) remain 100% aligned with the polished `dynamic` text. In `10:13`, changing `stood motionless` to `stood still` further tightens alignment with the note’s lexical gloss (`stood still / kept silent`).
