# OT Batch H02 ODV Polish Audit — Joshua 13–24

- **Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/JOS/ch_13.json`–`ch_24.json` (12 chapters, 355 verses).
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json` (183 entries; 13 JOS-relevant entries checked).
- **Verifier:** `export_bible.audit_ot_chapter("JOS", ch, src, tr)` from `pipeline`.
- **Editorial Focus:** Tribal allotment boundaries (`JOS 13–21`) crisp, accurate, and uncontracted; legal asylum prose (`JOS 20`) and covenant speeches/oracles (`JOS 22–24`) dignified and uncontracted; `JOS 24:14–15` preserved clear, rhythmic, and dignified; natural curly-apostrophe (`’`) contractions reserved strictly for conversational human dialogue (`15:19`, `17:14–16`).

---

## 1. Before/After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) were serialized deterministically (`sort_keys=True, ensure_ascii=False`) across `ch_13.json`–`ch_24.json` and hashed with SHA-256 before and after editing:

| Snapshot | SHA-256 |
|---|---|
| **Before** | `b8ca317664e43e4220fd6159db97ad486a2a5b3af774cfc7829f5ac87ef54154` |
| **After** | `b8ca317664e43e4220fd6159db97ad486a2a5b3af774cfc7829f5ac87ef54154` |
| **Match** | **IDENTICAL (100% preserved)** |

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Vv | OLV | ODV Bef | ODV Aft | Δ vs. Bef | Δ vs. OLV | `;` (B→A) | `—` (B→A) | `≥32w` (B→A) | Ratio Min–Max | Err / Wrn |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 13 | 33 | 739 | 822 | 668 | −154 | −71 | 2→0 | 12→0 | 2→0 | 0.91–2.29 | 0 / 0 |
| 14 | 15 | 420 | 452 | 363 | −89 | −57 | 1→0 | 4→0 | 3→0 | 1.00–1.73 | 0 / 0 |
| 15 | 63 | 790 | 876 | 750 | −126 | −40 | 32→0 | 17→0 | 2→0 | 1.00–2.33 | 0 / 0 |
| 16 | 10 | 227 | 250 | 195 | −55 | −32 | 1→0 | 2→0 | 1→0 | 1.18–2.20 | 0 / 0 |
| 17 | 18 | 537 | 605 | 448 | −157 | −89 | 1→0 | 6→0 | 3→0 | 0.96–1.92 | 0 / 0 |
| 18 | 28 | 655 | 691 | 540 | −151 | −115 | 1→0 | 2→0 | 5→0 | 0.96–1.93 | 0 / 0 |
| 19 | 51 | 768 | 809 | 651 | −158 | −117 | 2→0 | 12→0 | 1→0 | 0.86–1.88 | 0 / 0 |
| 20 | 9 | 277 | 287 | 218 | −69 | −59 | 0→0 | 0→0 | 4→0 | 1.00–1.77 | 0 / 0 |
| 21 | 45 | 922 | 874 | 672 | −202 | −250 | 3→0 | 12→0 | 3→0 | 0.92–1.62 | 0 / 0 |
| 22 | 34 | 1228 | 1168 | 846 | −322 | −382 | 0→0 | 8→0 | 12→0 | 0.87–2.00 | 0 / 0 |
| 23 | 16 | 490 | 519 | 389 | −130 | −101 | 2→0 | 2→0 | 6→0 | 0.94–1.86 | 0 / 0 |
| 24 | 33 | 898 | 978 | 790 | −188 | −108 | 1→0 | 9→0 | 4→0 | 0.89–2.00 | 0 / 0 |
| **Total** | **355** | **7,951** | **8,331** | **6,530** | **−1,801 (−21.6%)** | **−1,421 (−17.9%)** | **46→0** | **86→0** | **46→0** | **0.86–2.33** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JOS 13:6**
  - *Before:* As for all the people living in the highlands from Lebanon to Misrephoth-mayim—all the Sidonians—I myself will drive them out ahead of the Israelites. Your task is simply to apportion the land by lot to Israel as their inheritance, just as I commanded you.
  - *After:* Every inhabitant of the hill country from Lebanon to Misrephoth-mayim, all the Sidonians, I will drive out before Israel. Just assign it by lot to Israel as their inheritance, as I commanded you.
- **JOS 14:10**
  - *Before:* And now look—Yahweh has kept me alive just as he promised for these forty-five years since Yahweh spoke that word to Moses while Israel was still wandering in the wilderness. Today I stand before you at eighty-five years old!
  - *After:* Now look. Yahweh has kept me alive as he promised for these forty-five years since he spoke that word to Moses while Israel wandered in the wilderness. Today I am eighty-five years old.
- **JOS 15:19** *(conversational dialogue, preserving `blessing` for `בְּרָכָה`)*
  - *Before:* She answered, “Give me a parting blessing. Since you have placed me in the arid land of the Negeb, give me springs of water as well.” So Caleb gave her both the upper springs and the lower springs.
  - *After:* She answered, “Give me a blessing. Since you’ve placed me in the dry Negeb, give me water springs too.” So Caleb gave her both the upper and lower springs.
- **JOS 17:16** *(conversational dialogue)*
  - *Before:* The descendants of Joseph answered, “The hill country is not large enough for us, and all the Canaanites living in the lowland plain have iron chariots—including those in Beth-shean and its surrounding villages, and those across the Jezreel Valley.”
  - *After:* Joseph’s descendants answered, “The hill country isn’t enough for us. All the Canaanites on the lowland plain have iron chariots, both around Beth-shean with its villages and across the Jezreel Valley.”
- **JOS 22:5** *(trimmed filler `deeply` and bloat)*
  - *Before:* Above all, stay deeply careful to put into practice the commands and teaching Moses, Yahweh’s servant, gave you. Love Yahweh your God, follow all his ways, keep his commands, hold tightly to him, and serve him with your whole heart and your whole being.”
  - *After:* Above all, be careful to keep the command and teaching Moses, Yahweh’s servant, gave you. Love Yahweh your God, follow his ways, keep his commands, hold fast to him, and serve him with your whole heart and being.”
- **JOS 22:29** *(split `34w` sentence)*
  - *Before:* Far be it from us ever to rebel against Yahweh or turn away from following Yahweh today by building another altar for burnt offerings, grain offerings, or sacrifices besides Yahweh our God’s own altar in front of his tabernacle.”
  - *After:* Far be it from us to rebel against Yahweh or turn from him today. We would never build another altar for burnt offerings, grain offerings, or sacrifices beside Yahweh our God’s own altar before his tabernacle.”
- **JOS 23:14** *(crisp farewell cadence, `;` eliminated)*
  - *Before:* Today I am ready to follow the path every mortal takes. Deep within your hearts and souls, you know that nothing has fallen short from any good promise Yahweh your God made to you. Every last one has been fulfilled for you; not even one has come up empty.
  - *After:* Today I go the way every mortal goes. Know with your whole heart and soul that not one good promise Yahweh your God made to you has failed. Every one came true. Not one fell short.
- **JOS 24:15** *(iconic covenant choice preserved dignified and rhythmic)*
  - *Before:* If serving Yahweh strikes you as unwelcome, then choose right now whom you are going to serve—either the gods your ancestors worshiped from beyond the Euphrates, or the Amorite gods in whose territory you now live. For my part, my family and I will serve Yahweh.”
  - *After:* If serving Yahweh seems undesirable to you, choose this day whom you will serve: the gods your ancestors worshiped beyond the Euphrates, or the Amorite gods in whose land you live. As for me and my house, we will serve Yahweh.”

---

## 4. Verifier & Gate Results

| Check | Result | Target |
|---|---|---|
| `export_bible.audit_ot_chapter` (`ch_13`–`ch_24`) | `0` errors, `0` warnings across all 12 chapters | `0` / `0` |
| Non-`dynamic` SHA-256 | Match (`True`) | Identical |
| Ratio Band (`words / max(tokens, 1)`) | `0.86–2.33` | `[0.85, 4.20]` |
| Semicolons (`;`) | `0` (was `46`) | `0` |
| Em-dashes (`—`) | `0` (was `86`) | `0` |
| Sentences `≥ 32` words | `0` (was `46`) | `0` |
| Stiff Bible-ese openers | `0` | `0` |
| Straight ASCII quotes (`'` / `"`) | `0` | `0` |
| Single brackets (`[...]`) | `0` | `0` |
| Markdown italics (`*` / `_`) | `0` | `0` |
| Unicode NFC clean | `100%` (`0` bad) | `100%` |
| Curly quote balance (outer `“ ”` / nested `‘ ’`) | `100%` balanced across all 12 chapters | Balanced |
| Poetry `\n` parity | `100%` (0 `is_poetry: true` verses in H02) | Exact |
| `Yahweh` lock (`H3068`/`H3069`) | `100%` (`0` missing) | `100%` |
| All-caps `LORD` | `0` | `0` |
| Contractions (conversational dialogue only) | 4 total (`15:19: you’ve`, `17:14: We’re`, `17:15: you’re`, `17:16: isn’t`) | Dialogue only |
| Male idioms & consistency | `14:6` `man of God`, `14:15` `greatest man`; `15:2, 5; 18:19` harmonized to `Salt Sea` | Preserved |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JOS 13:14 | The food offerings to Yahweh, God of Israel, are their inheritance | `אִשֵּׁי יְהוָה אֱלֹהֵי יִשְׂרָאֵל הוּא נַחֲלָתוֹ` | the offerings made by fire to Yahweh (or LXX: Yahweh himself is their inheritance) | Complies with Pentateuchal locked rendering of `אִשֶּׁה` (`H801`); Swete LXX omits `אִשֵּׁי` and harmonizes with v. 33. |
| JOS 13:26 | from Mahanaim to the border of Lo-debar | `וּמִמַּחֲנַיִם עַד גְּבוּל לִדְבִר` | to the border of Lidebir (or Debir / LXX: borders of Dibon) | `לִדְבִר` is commonly identified with Transjordan `Lo-debar` (2 Sam 9:4; 17:27); OLV retains `Lidebir`. |
| JOS 17:18 | Clear it, and its farthest borders will belong to you | `וּבֵרֵאתוֹ וְהָיָה לְךָ תֹּצְאֹתָיו` | clear its forest, and all the way to its furthest edges it will be yours | `וּבֵרֵאתוֹ` is Piel of `בָּרָא III` (‘cut down, clear forest’), distinct from `בָּרָא I` (‘create’). |
| JOS 22:22 | “The Mighty One, God, Yahweh! | `אֵל אֱלֹהִים יְהוָה` | “God, the Mighty One, Yahweh!” / “Yahweh, God of gods!” | Stacked triple divine title (`ʾĒl ʾĔlōhîm YHWH`, cf. Ps 50:1) serves as a solemn self-maledictory oath opening. |
| JOS 24:12 | I sent the hornet ahead to drive them out before you | `וָאֶשְׁלַח לִפְנֵיכֶם אֶת הַצִּרְעָה` | I sent terror/panic ahead of you (or figurative Egyptian raids) | Traditional lexical gloss of `צִרְעָה` (`H6880`) is `hornet` (Exod 23:28; Deut 7:20); debated metaphor for panic or Egypt. |
| JOS 24:15 | If serving Yahweh seems undesirable to you | `וְאִם רַע בְּעֵינֵיכֶם לַעֲבֹד אֶת יְהוָה` | If it is evil/wrong in your eyes to serve Yahweh | Idiomatic `רַע בְּעֵינֵיכֶם` softens naturally in ODV while preserving `choose this day` and `as for me and my house`. |
| JOS 24:19 | He is a holy God and a jealous God | `כִּי אֱלֹהִים קְדֹשִׁים הוּא אֵל קַנּוֹא הוּא` | He is a holy God (lit. plural-of-majesty *Elohim qedoshim*) | MT pairs plural adjective `קְדֹשִׁים` with plural-of-majesty `אֱלֹהִים` and singular `הוּא`. |
| JOS 24:32 | for a hundred pieces of silver | `בְּמֵאָה קְשִׂיטָה` | for a hundred qesitahs (LXX: a hundred lambs) | `קְשִׂיטָה` (`H7192`) is an ancient weighed silver unit/ingot appearing only here, Gen 33:19, and Job 42:11. |

---

## Note-vs.-ODV Flags

None. All four `exegetical_note` entries that explicitly reference `ODV` were checked and remain fully aligned:
- **JOS 15:4** — `That was their southern border.` matches note on adapting 2mp `לָכֶם` to 3mp `their`.
- **JOS 18:15** — `ran out to the spring of Nephtoah` preserves the smoothed directional flow noted in the comment.
- **JOS 22:34** — `Witness` rendered without brackets as described in the note.
- **JOS 24:32** — `That plot became` preserves the singular smoothing of 3mp `וַיִּהְיוּ` noted in the comment.
