# OT Batch P17 — `ODV` (`dynamic`) Copyedit Audit Report: Deuteronomy 1–11

- **Scope:** `json/ot/DEU/ch_01.json` – `ch_11.json` (348 verses, 0 poetry verses)
- **Field Modified:** Top-level `dynamic` string on verse objects **ONLY** (340 verses edited)
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Source Hebrew:** `data\ot\DEU\ch_01.json` – `ch_11.json`
- **Verifier:** `export_bible.audit_ot_chapter("DEU", ch, src, tr)`

---

## Section 1: Before / After Non-`dynamic` SHA-256

Computed across all 11 chapters (`DEU 1–11`) over every JSON key except verse-level `dynamic` (`json.dumps(..., ensure_ascii=False, sort_keys=True)` encoded UTF-8):

| State | SHA-256 |
|---|---|
| **Before** | `433cb595689b75d43566e61b8c10a11e86fac348f19bbde2aa4c3bc5b6b6e8ab` |
| **After** | `433cb595689b75d43566e61b8c10a11e86fac348f19bbde2aa4c3bc5b6b6e8ab` |
| **Match** | **100% IDENTICAL** |

All `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter metadata remain byte-for-byte unchanged in parsed content. Every JSON file was written with `json.dump(..., ensure_ascii=False, indent=2)` plus trailing newline.

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Chapter | Verses | OLV Words | ODV Before | ODV After | Δ vs. Before | Δ vs. OLV | `;` (B → A) | `—` (B → A) | `>=32w` (B → A) | Ratio Min–Max | Err / Warn |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DEU 1 | 46 | 1128 | 1215 | 962 | -253 | -166 | 0 → 0 | 10 → 0 | 10 → 0 | 1.00–2.17 | 0 / 0 |
| DEU 2 | 37 | 956 | 1010 | 761 | -249 | -195 | 0 → 0 | 8 → 0 | 10 → 0 | 1.00–2.27 | 0 / 0 |
| DEU 3 | 29 | 793 | 817 | 635 | -182 | -158 | 0 → 0 | 18 → 0 | 7 → 0 | 1.08–2.00 | 0 / 0 |
| DEU 4 | 49 | 1272 | 1379 | 1086 | -293 | -186 | 7 → 0 | 15 → 0 | 10 → 0 | 0.95–1.86 | 0 / 0 |
| DEU 5 | 33 | 803 | 805 | 674 | -131 | -129 | 1 → 0 | 6 → 0 | 4 → 0 | 0.91–3.00 | 0 / 0 |
| DEU 6 | 25 | 544 | 605 | 473 | -132 | -71 | 1 → 0 | 7 → 0 | 7 → 0 | 1.11–2.40 | 0 / 0 |
| DEU 7 | 26 | 753 | 804 | 609 | -195 | -144 | 1 → 0 | 7 → 0 | 3 → 0 | 1.14–2.00 | 0 / 0 |
| DEU 8 | 20 | 492 | 524 | 408 | -116 | -84 | 3 → 0 | 4 → 0 | 5 → 0 | 1.00–1.86 | 0 / 0 |
| DEU 9 | 29 | 855 | 914 | 645 | -269 | -210 | 0 → 0 | 11 → 0 | 6 → 0 | 0.93–1.93 | 0 / 0 |
| DEU 10 | 22 | 561 | 569 | 469 | -100 | -92 | 1 → 0 | 7 → 0 | 3 → 0 | 1.07–2.00 | 0 / 0 |
| DEU 11 | 32 | 829 | 880 | 668 | -212 | -161 | 4 → 0 | 9 → 0 | 9 → 0 | 0.90–2.83 | 0 / 0 |
| **Total** | **348** | **8986** | **9522** | **7390** | **-2132** | **-1596** | **18 → 0** | **102 → 0** | **74 → 0** | **0.90–3.00** | **0 / 0** |

Every single chapter is now crisper and tighter than `OLV` (overall `-1,596` words vs. `OLV`, down from `+536` words before polish).

---

## Section 3: Notable Before / After Samples

- **DEU 1:7** (split long sentence, remove em-dash, trim geographical padding)
  - *Before:* Break camp and move on! Head for the hill country of the Amorites and all the neighboring regions: the Arabah Valley, the central hills, the western foothills, the southern Negev, and the Mediterranean coast—the entire land of the Canaanites, and Lebanon, all the way to the great Euphrates River.
  - *After:* Break camp and go to the Amorite hill country and all its neighboring regions. Head into the Arabah, the hills, the foothills, the Negev, and the coast, along with Canaan and Lebanon to the Euphrates River.
- **DEU 1:31** (restore explicit male idiom `אִישׁ`, H376)
  - *Before:* and in the wilderness. There you saw how Yahweh your God carried you, just as a father carries his son, along the entire journey you traveled until you arrived at this place.”
  - *After:* and in the wilderness. There you saw Yahweh your God carry you, as a man carries his son, all the way until you reached this place.”
- **DEU 4:3** (restore explicit male idiom `אִישׁ`, H376 — full verse updated)
  - *Before:* You saw with your own eyes what Yahweh did at Baal-peor: Yahweh your God wiped out from among you every person who followed the god Baal of Peor.
  - *After:* Your own eyes saw what Yahweh did at Baal-peor. Yahweh your God destroyed from among you every man who followed Baal-peor.
- **DEU 4:34** (break 48-word rhetorical sentence cleanly, remove em-dash)
  - *Before:* Or has any god ever dared to enter and claim a nation for himself from within another nation through trials, miraculous signs and wonders, battle, a mighty hand and an outstretched arm, and great, terrifying displays of power—like everything Yahweh your God did for you in Egypt right before your eyes?
  - *After:* Has any god dared to claim one nation from another by trials, signs, wonders, war, a strong hand, an outstretched arm, and terrifying deeds? That is what Yahweh your God did for you in Egypt before your eyes.
- **DEU 5:14** (Ten Commandments: Sabbath — remove em-dashes, break long sentence, keep dignified and uncontracted)
  - *Before:* but the seventh day is a Sabbath to Yahweh your God. On that day you must not do any work—neither you, nor your son or daughter, nor your male or female servant, nor your ox, your donkey, or any of your livestock, nor any resident alien living within your gates—so that your male and female servants may rest just as you do.
  - *After:* but the seventh day is a Sabbath to Yahweh your God. Do no work on it: not you, your son or daughter, your male or female servant, your ox, donkey, or livestock, or any resident foreigner inside your gates. Then your male and female servants may rest as you do.
- **DEU 6:4** (Shema — remove semicolon while preserving exact confessional wording)
  - *Before:* Listen, Israel: Yahweh is our God; Yahweh alone is one.
  - *After:* Listen, Israel: Yahweh is our God. Yahweh alone is one.
- **DEU 7:1** (remove em-dashes, tighten syntax while preserving all seven nations)
  - *Before:* When Yahweh your God brings you into the land you are entering to possess and drives out many nations ahead of you—the Hittites, Girgashites, Amorites, Canaanites, Perizzites, Hivites, and Jebusites, seven nations larger and stronger than you—
  - *After:* When Yahweh your God brings you into the land to possess it, he will clear out seven nations larger and stronger than you: Hittites, Girgashites, Amorites, Canaanites, Perizzites, Hivites, and Jebusites.
- **DEU 8:3** (split long sentence, preserve NT-quoted anchor *man does not live on bread alone*)
  - *Before:* He humbled you by letting you go hungry and then feeding you manna, a food neither you nor your ancestors had ever known, to teach you that people do not live by bread alone, but by every word that comes from the mouth of Yahweh.
  - *After:* He humbled you, let you go hungry, and fed you manna, which neither you nor your ancestors had known. He did this to teach you that man does not live on bread alone, but on every word that comes from the mouth of Yahweh.
- **DEU 8:5** (restore explicit male idiom `אִישׁ`, H376, remove `Therefore`)
  - *Before:* Therefore take it to heart that just as a father disciplines his son, Yahweh your God has been disciplining you.
  - *After:* Take it to heart: just as a man disciplines his son, Yahweh your God disciplines you.
- **DEU 9:26** (preserve locked compound title `Sovereign Yahweh`, tighten bloat)
  - *Before:* I prayed to Yahweh and pleaded, “Sovereign Yahweh, do not destroy your own people and your inheritance, whom you redeemed through your great power and brought out of Egypt with a mighty hand.
  - *After:* I prayed to Yahweh, “Sovereign Yahweh, do not destroy your people and inheritance, whom you redeemed by your greatness and brought from Egypt with a mighty hand.
- **DEU 10:16** (align precisely with `exegetical_note` phrasing *stubborn resistance*)
  - *Before:* Cut away the stubbornness of your hearts, then, and stop being stiff-necked!
  - *After:* Cut away the stubborn resistance of your hearts, then, and stop being stiff-necked.
- **DEU 11:2** (remove em-dashes, preserve oratorical cadence)
  - *Before:* Recognize today—I am not speaking to your children, who never knew or witnessed it—the discipline of Yahweh your God, his greatness, his mighty hand, and his outstretched arm,
  - *After:* Remember today, not addressing your children who never knew or saw it, the discipline of Yahweh your God, his greatness, mighty hand, and outstretched arm.

---

## Section 4: Verifier & Gate Results

| Gate | Target | Result |
|---|---|---|
| `export_bible.audit_ot_chapter("DEU", ch, src, tr)` | `errs=[], warns=[]` on all 11 chapters | **PASS** (0 errors, 0 warnings) |
| Non-`dynamic` SHA-256 preservation | Identical before/after | **PASS** (`433cb595...6e8ab`) |
| Divine Name Lock (`H3068`/`H3069` → `Yahweh`) | 0 missing | **PASS** (0 missing; `Sovereign Yahweh` locked at 3:24 & 9:26) |
| All-caps `LORD` | 0 | **PASS** (0) |
| OT Ratio Band `[0.85, 4.20]` | All verses in band | **PASS** (`0.90–3.00`) |
| Semicolons (`;`) | 0 | **PASS** (0, down from 18) |
| Em-dashes (`—`) | 0 | **PASS** (0, down from 102) |
| Long sentences (`>=32` words) | 0 | **PASS** (0, down from 74) |
| Poetry `\n` parity | Exact match to `literary` | **PASS** (0 mismatches; 0 poetry verses) |
| Double curly quotes (`“ ”`) balanced | Balanced per chapter | **PASS** (100% balanced) |
| Nested single curly quotes (`‘ ’`) balanced | Balanced per chapter | **PASS** (1:28, 1:42, 2:4–6, 5:30, 9:28 all balanced) |
| Straight ASCII quotes (`'` / `"`) | 0 | **PASS** (0) |
| Single brackets (`[` / `]`) | 0 | **PASS** (0) |
| Markdown italics (`*` / `_`) | 0 | **PASS** (0) |
| Unicode NFC clean | 100% | **PASS** (100%) |
| Contractions in sermons/laws/speeches | 0 | **PASS** (0) |
| Trailing newline & UTF-8 `indent=2` | All 11 files | **PASS** (11/11) |
| Special anchors preserved | `5:6–21`, `6:4–5`, `8:3`, `10:16–19`, `3:15`, `10:4` | **PASS** |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| DEU 6:4 | Listen, Israel: Yahweh is our God. Yahweh alone is one. | שְׁמַע יִשְׂרָאֵל יְהוָה אֱלֹהֵינוּ יְהוָה אֶחָד | Hear, Israel: Yahweh our God, Yahweh is one. | Verbless nominal confession allows four classical parses (see exegetical note); `OLV`/LXX/Mark 12:29 read ‘is one’, while `ODV` highlights exclusivity. |
| DEU 8:3 | man does not live on bread alone, but on every word that comes from the mouth of Yahweh. | כִּי לֹא עַל־הַלֶּחֶם לְבַדּוֹ יִחְיֶה הָאָדָם כִּי עַל־כָּל־מוֹצָא פִי־יְהוָה יִחְיֶה הָאָדָם | humankind does not live by bread alone, but by everything that comes from the mouth of Yahweh. | MT lacks `דָּבָר` (‘word’), reading literally ‘every going-forth [utterance]’; `ODV` reflects the LXX/Matt 4:4/Luke 4:4 bridge. |
| DEU 10:16 | Cut away the stubborn resistance of your hearts, then, and stop being stiff-necked. | וּמַלְתֶּם אֵת עָרְלַת לְבַבְכֶם וְעָרְפְּכֶם לֹא תַקְשׁוּ עוֹד | Circumcise the foreskin of your heart, and stiffen your neck no longer. | Concrete anatomical metaphor preserved in `OAV`/`OLV`; `ODV` follows LXX interpretive clarity (`σκληροκαρδίαν`) while retaining ‘stiff-necked’. |
| DEU 5:10 | thousands of generations of those who love me | לַאֲלָפִים לְאֹהֲבַי | thousands of those who love me | Hebrew specifies ‘to thousands’ without `דּוֹר` (‘generation’), unlike `DEU 7:9` (`לְאֶלֶף דּוֹר`). Standard dynamic clarification retained. |
| DEU 1:31 | as a man carries his son | כַּאֲשֶׁר יִשָּׂא־אִישׁ אֶת־בְּנוֹ | as a father carries his son | Restored ‘man’ to preserve explicit `אִישׁ` (H376) per Charter §4.2, though paternal context is clear. |
| DEU 9:28 | Otherwise Egypt will say | פֶּן־יֹאמְרוּ הָאָרֶץ אֲשֶׁר הוֹצֵאתָנוּ מִשָּׁם | Otherwise the land from which you brought us out will say | Natural metonymy naming Egypt directly rather than the periphrastic relative clause. |

---

## Note-vs.-ODV Flags

- **DEU 6:4:** The existing `exegetical_note` quotes `(reflected in ODV ‘Yahweh is our God; Yahweh alone is one’)` with a semicolon. This polish replaced the semicolon with a period (`Listen, Israel: Yahweh is our God. Yahweh alone is one.`) to meet the `0` semicolon standard while keeping every word identical. Consider updating the quoted punctuation in `exegetical_note` in a future note-pass.
