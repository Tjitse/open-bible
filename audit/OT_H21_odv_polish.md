# OT Batch H21 — `ODV` (`dynamic`) Polish Audit: 2 Chronicles 25–36

- **Scope:** `json/ot/2CH/ch_25.json` through `ch_36.json` (`12` chapters, `312` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2CH\ch_25.json`–`ch_36.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_25.json`–`ch_36.json`:

| State | SHA-256 |
|---|---|
| **Before** | `ced84bcf50eac036f9afb3d002a3f1f8e1fe10912a2ac1908befbc52fab7288c` |
| **After** | `ced84bcf50eac036f9afb3d002a3f1f8e1fe10912a2ac1908befbc52fab7288c` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 25 | 28 | 897 | 853 | 757 | -15.6% | -11.3% | 1 → 0 | 1 → 0 | 10 → 0 | 0 | 0 | 1.09–2.00 | 0 / 0 |
| 26 | 23 | 709 | 686 | 602 | -15.1% | -12.2% | 1 → 0 | 0 → 0 | 4 → 0 | 0 | 0 | 1.06–2.10 | 0 / 0 |
| 27 | 9 | 232 | 234 | 221 | -4.7% | -5.6% | 0 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.31–2.62 | 0 / 0 |
| 28 | 27 | 844 | 819 | 767 | -9.1% | -6.3% | 0 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 1.31–2.38 | 0 / 0 |
| 29 | 36 | 1,085 | 1,078 | 1,010 | -6.9% | -6.3% | 6 → 0 | 4 → 0 | 7 → 0 | 0 | 0 | 1.31–3.17 | 0 / 0 |
| 30 | 27 | 836 | 821 | 765 | -8.5% | -6.8% | 1 → 0 | 7 → 0 | 8 → 0 | 0 | 0 | 1.29–2.36 | 0 / 0 |
| 31 | 21 | 695 | 672 | 596 | -14.2% | -11.3% | 1 → 0 | 8 → 0 | 9 → 0 | 0 | 0 | 1.33–2.43 | 0 / 0 |
| 32 | 33 | 1,034 | 1,008 | 941 | -9.0% | -6.6% | 0 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 1.11–2.36 | 0 / 0 |
| 33 | 25 | 718 | 731 | 691 | -3.8% | -5.5% | 1 → 0 | 5 → 0 | 7 → 0 | 0 | 0 | 1.36–2.62 | 0 / 0 |
| 34 | 33 | 1,136 | 1,110 | 1,015 | -10.7% | -8.6% | 0 → 0 | 7 → 0 | 8 → 0 | 0 | 0 | 1.09–3.00 | 0 / 0 |
| 35 | 27 | 900 | 858 | 800 | -11.1% | -6.8% | 1 → 0 | 8 → 0 | 5 → 0 | 0 | 0 | 1.38–3.43 | 0 / 0 |
| 36 | 23 | 716 | 714 | 677 | -5.4% | -5.2% | 0 → 0 | 2 → 0 | 5 → 0 | 0 | 0 | 1.38–2.56 | 0 / 0 |
| **TOT** | **312** | **9,802** | **9,584** | **8,842** | **-9.8%** | **-7.7%** | **12 → 0** | **50 → 0** | **70 → 0** | **0** | **0** | **1.06–3.43** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **2CH 25:4** (46w legal citation split, `;` removed, gendered `Each man` aligned with Hebrew `אִישׁ`, Charter §4.2, and `2KI 14:6`):
  - **Before:** “However, he did not execute their children, obeying what is written in the law, in the book of Moses, where Yahweh commanded: “Parents must not be put to death for their children, nor children for their parents; each person will die only for his own sin.””
  - **After:** “However, he did not execute their children. He obeyed what is written in the law, in the book of Moses, where Yahweh commanded, “Parents must not be put to death for their children, nor children for their parents. Each man will die for his own sin.””

- **2CH 25:16** (confrontation split cleanly; natural conversational contraction `you’ll` in king’s threat while prophet’s solemn judgment stays uncontracted):
  - **Before:** “While the prophet was still speaking, the king interrupted him: “Have we appointed you as a royal adviser? Stop talking, or you will be struck down!” So the prophet stopped, adding, “I know that God has decided to destroy you, because you have done this and refused to listen to my advice.””
  - **After:** “While the prophet was still speaking, the king interrupted him. “Have we appointed you a royal adviser? Stop talking, or you’ll be struck down!” The prophet stopped, adding, “I know God has decided to destroy you, because you did this and refused my advice.””

- **2CH 26:21** (skin-disease lock preserved verbatim twice, 37w sentence split cleanly):
  - **Before:** “King Uzziah remained afflicted with a skin disease until the day he died. Because he was afflicted with a skin disease, he lived in an isolated residence, excluded from the temple of Yahweh, while his son Jotham took charge of the royal palace and governed the people of the land.”
  - **After:** “King Uzziah remained afflicted with a skin disease until the day he died. Because he was afflicted with a skin disease, he lived in an isolated house, barred from Yahweh’s temple. His son Jotham ran the palace and governed the people of the land.”

- **2CH 29:12** (genealogical list — chained `;` removed and split into crisp parallel sentences):
  - **Before:** “Then these Levites stepped forward: from the Kohathites, Mahath son of Amasai and Joel son of Azariah; from the Merarites, Kish son of Abdi and Azariah son of Jehallelel; from the Gershonites, Joah son of Zimmah and Eden son of Joah;”
  - **After:** “Then these Levites stepped forward. From the Kohathites came Mahath son of Amasai and Joel son of Azariah. From the Merarites came Kish son of Abdi and Azariah son of Jehallelel. From the Gershonites came Joah son of Zimmah and Eden son of Joah.”

- **2CH 30:18–19** (Hezekiah’s Passover prayer — uncontracted, 3 em-dashes removed, singular `his heart` aligned with Hebrew `לְבָבוֹ`):
  - **Before:** “Most of the people—especially from Ephraim, Manasseh, Issachar, and Zebulun—had not cleansed themselves, yet they ate the Passover outside the written requirements. So Hezekiah prayed for them: “Yahweh is good—may he forgive” / “everyone who sets their heart on seeking God—Yahweh, the God of their ancestors—even if they are not clean according to the rules of the sanctuary.””
  - **After:** “Most of the people, especially from Ephraim, Manasseh, Issachar, and Zebulun, had not cleansed themselves. Yet they ate the Passover outside the written rules. So Hezekiah prayed for them: “May Yahweh, who is good, forgive” / “everyone who sets his heart on seeking God, Yahweh the God of his ancestors, even if he is not clean according to the sanctuary rules.””

- **2CH 32:14** (Sennacherib’s taunt — glossary `devoted to destruction` for `חָרַם` H2763 replaces filler `completely destroyed`, quote balance preserved into v. 15):
  - **Before:** “Which of all the gods of those nations that my predecessors completely destroyed was ever able to rescue his people from my grasp? How then could your God possibly rescue you from my power?”
  - **After:** “Which of all the gods of those nations my predecessors devoted to destruction ever rescued his people from my grasp? How then can your God rescue you from my power?”

- **2CH 34:27** (Huldah’s divine oracle — uncontracted, double `humbled yourself` preserved, em-dash removed, 41w split cleanly):
  - **Before:** “Because your heart was responsive and you humbled yourself before God when you heard his words against this place and its people—and because you humbled yourself before me, tore your robes, and wept in my presence—I have heard you, declares Yahweh.”
  - **After:** “Your heart was responsive, and you humbled yourself before God when you heard his words against this place and its people. You humbled yourself before me, tore your robes, and wept before me. I have heard you, declares Yahweh.”

- **2CH 36:23** (Cyrus’s royal edict — dignified, uncontracted, em-dash removed, 38w split cleanly, open-ended Tanakh climax preserved):
  - **Before:** ““This is the decree of King Cyrus of Persia: Yahweh, the God of heaven, has given me all the kingdoms of the earth, and he has commissioned me to build a temple for him in Jerusalem in Judah. Anyone among you who belongs to his people—may Yahweh his God be with him, and let him go up!””
  - **After:** ““King Cyrus of Persia declares: Yahweh, the God of heaven, has given me all the kingdoms of the earth. He commissioned me to build a temple for him in Jerusalem in Judah. Whoever among you belongs to his people, may Yahweh his God be with him, and let him go up!””

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2CH", ch, src, tr)` (chs 25–36):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py 2CH` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`36` chapters, `822` verses, `auditor_model: 36/36`, `H3068=384, H3069=0 | OAV YHWH=384, OLV Yahweh=384, ODV Yahweh=386`, `Poetry: 5/5`, `Skin-disease: 4/4`, `K/Q noted: 38/38 (38 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`0` deficits across all 312 verses; `2CH 29:16` holds all 3 occurrences and `2CH 33:15` holds both occurrences).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Contractions:** `3` verses (`25:16` `you’ll`, `25:17` `let’s`, `28:13` `Don’t`), ALL strictly inside conversational human dialogue (`“ ... ”`), **0** in unquoted narrative prose, **0** in prayers, liturgies, genealogies/lists, legal codes, royal letters/edicts, or divine/prophetic oracles.
- **Poetry `\n` Parity:** `0` `is_poetry: true` verses in chs 25–36 (`5/5` bookwide verified).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.06–3.43`** (strictly inside bounds).
- **Special locks preserved:** `26:19–21, 23` (`skin disease` / `afflicted with a skin disease`), `25:4` (`Each man`), `25:7, 9` & `30:16` (`man of God`), `34:23` (`the man who sent you to me`), `31:2` (`each man`), `32:14` (`devoted to destruction`), `36:22–23` (Cyrus edict).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2CH 25:8 | Even if you go with them and fight bravely | כִּי אִם־בֹּא אַתָּה עֲשֵׂה חֲזַק לַמִּלְחָמָה | Rather, go alone, act, and be strong for battle | Well-known syntactic crux; ODV follows the concessive/ironic reading matching Swete’s Septuagint. |
| 2CH 26:19–21, 23 | afflicted with a skin disease | צָרַעַת / מְצֹרָע | ritually defiled by a skin condition | Locked per Historical Glossary against anachronistic `leprosy` (Lev 13–14). |
| 2CH 28:19 | promoted lawlessness in Judah | הִפְרִיעַ בִּיהוּדָה | let Judah run wild / cast off restraint | Hiphil of `פָּרַע II` (H6544) echoes Exod 32:25 golden-calf disorder. |
| 2CH 30:5 | in such numbers as prescribed | כִּי לֹא לָרֹב עָשׂוּ כַּכָּתוּב | for a long time / often as prescribed | Adverbial `לָרֹב` can be quantitative (matching LXX `πλῆθος`) or temporal. |
| 2CH 33:16 | Then he rebuilt the altar of Yahweh | וַיִּבֶן (Qere) / ויכן (Ketiv) | Then he repaired / restored the altar | Qere reads `בָּנָה` (`rebuilt`), whereas Ketiv and LXX favor `כּוּן` (`restored/repaired`). |
| 2CH 34:6 | throughout their ruined districts all around | בְּחַרְבֹתֵיהֶם (Qere) / בהר בתיהם (Ketiv) | with their axes / in the hills of their houses | Substantive K/Q crux; Qere aligns with post-Assyrian devastation of northern Israel. |
| 2CH 36:23 | may Yahweh his God be with him, and let him go up! | יְהוָה אֱלֹהָיו עִמּוֹ וְיָעַל | his God will be with him, and let him go up! | MT reads `Yahweh his God`, while Ezra 1:3 and LXX read `his God` without the Tetragrammaton. |

---

## Note-vs.-ODV Flags

None. No `exegetical_note` in 2 Chronicles 25–36 explicitly labels or contradicts `ODV`/`dynamic`, and key note-referenced renderings were actively aligned during polishing (`25:4` `Each man`, `26:19–21, 23` `skin disease` / `afflicted with a skin disease`, `30:19` `sets his heart`, `32:14` `devoted to destruction`, `33:12` `humbled himself greatly`, `34:23` `the man`, `34:25` `quenched`, and `36:23` `and let him go up!`).
