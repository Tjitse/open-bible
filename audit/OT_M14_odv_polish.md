# OT Batch M14 — `ODV` (`dynamic`) Polish Audit: Daniel 1–12

- **Scope:** `json/ot/DAN/ch_01.json` through `ch_12.json` (`12` chapters, `357` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew/Aramaic:** `data\ot\DAN\ch_01.json`–`ch_12.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False, separators=(",", ":")`) of all non-`dynamic` fields across `ch_01.json`–`ch_12.json`:

| State | SHA-256 |
|---|---|
| **Before** | `01a007f7f71442d7888a312a5996771a8a2148b3f3a0e85331ad79df2635b4f7` |
| **After** | `01a007f7f71442d7888a312a5996771a8a2148b3f3a0e85331ad79df2635b4f7` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 21 | 538 | 525 | 455 | -15.4% | -13.3% | 1 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.09–1.92 | 0 / 0 |
| 2 | 49 | 1,378 | 1,415 | 1,169 | -15.2% | -17.4% | 9 → 0 | 3 → 0 | 7 → 0 | 0 | 0 | 0.92–2.62 | 0 / 0 |
| 3 | 33 | 966 | 956 | 754 | -21.9% | -21.1% | 2 → 0 | 9 → 0 | 7 → 0 | 0 | 0 | 0.95–1.70 | 0 / 0 |
| 4 | 34 | 1,093 | 1,093 | 916 | -16.2% | -16.2% | 6 → 0 | 8 → 0 | 5 → 0 | 0 | 0 | 1.12–2.33 | 0 / 0 |
| 5 | 30 | 866 | 848 | 695 | -19.7% | -18.0% | 6 → 0 | 8 → 0 | 5 → 0 | 0 | 0 | 0.92–2.20 | 0 / 0 |
| 6 | 29 | 814 | 897 | 640 | -21.4% | -28.7% | 3 → 0 | 1 → 0 | 7 → 0 | 0 | 0 | 0.88–1.77 | 0 / 0 |
| 7 | 28 | 852 | 881 | 687 | -19.4% | -22.0% | 6 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 0.88–2.11 | 0 / 0 |
| 8 | 27 | 757 | 789 | 601 | -20.6% | -23.8% | 6 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 1.00–2.40 | 0 / 0 |
| 9 | 27 | 839 | 894 | 725 | -13.6% | -18.9% | 5 → 0 | 8 → 0 | 8 → 0 | 0 | 0 | 0.96–2.71 | 0 / 0 |
| 10 | 21 | 583 | 578 | 464 | -20.4% | -19.7% | 2 → 0 | 1 → 0 | 3 → 0 | 0 | 0 | 0.95–1.88 | 0 / 0 |
| 11 | 45 | 1,363 | 1,454 | 1,022 | -25.0% | -29.7% | 10 → 0 | 5 → 0 | 9 → 0 | 0 | 0 | 1.18–2.25 | 0 / 0 |
| 12 | 13 | 358 | 386 | 291 | -18.7% | -24.6% | 1 → 0 | 3 → 0 | 1 → 0 | 0 | 0 | 1.11–3.00 | 0 / 0 |
| **TOT** | **357** | **10,407** | **10,716** | **8,419** | **-19.1%** | **-21.4%** | **57 → 0** | **57 → 0** | **56 → 0** | **0** | **0** | **0.88–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **DAN 2:44** (eternal stone-kingdom anchor — trailing em-dash removed, exact theological pledge preserved):
  - **Before:** While those kings hold sway, the God of heaven will establish a kingdom that nothing can destroy, and no other people will ever take over its rule. It will shatter all these kingdoms and wipe them out, while standing forever—
  - **After:** In the days of those kings, the God of heaven will establish a kingdom that will never be destroyed. Its rule will never pass to another people. It will crush all these kingdoms and bring them to an end, while standing forever.

- **DAN 3:25** (fiery furnace theophany — filler `completely` and em-dash cut, lowercase `a son of the gods` preserved per note):
  - **Before:** He exclaimed, “Look! I see four men walking around freely in the middle of the fire, completely unharmed—and the fourth one looks like a son of the gods!”
  - **After:** He exclaimed, “Look! I see four men walking unbound inside the fire, unharmed. The fourth looks like a son of the gods!”

- **DAN 6:15** (Darius's distress — bloat `deeply` and `relentlessly` cut, semicolon split):
  - **Before:** When the king heard this, he was deeply distressed and determined to save Daniel; he worked relentlessly until sunset trying to find a way to rescue him.
  - **After:** Hearing this, the king was distressed and resolved to save Daniel. Until sunset he labored to rescue him.

- **DAN 7:13** (Messianic anchor, `is_poetry: true`, 4 lines / 3 `\n` exact parity):
  - **Before:** `As I gazed through my visions of the night,\none like a son of man advanced with the clouds of heaven.\nHe drew near to the Ancient of Days,\nand he was brought directly into his presence.`
  - **After:** `As I watched in the night visions,\none like a son of man came with the clouds of heaven.\nHe approached the Ancient of Days\nand was brought into his presence.`

- **DAN 7:14** (Messianic anchor, `is_poetry: true`, 5 lines / 4 `\n` exact parity):
  - **Before:** `He received authority, splendor, and royal rule,\nso that every people, nation, and language would serve him.\nHis rule is an eternal dominion\nthat will never come to an end,\nand his kingdom can never be overthrown.`
  - **After:** `He was given dominion, honor, and a kingdom,\nso that every people, nation, and language would serve him.\nHis dominion is an everlasting dominion\nthat will not pass away,\nand his kingdom will never be destroyed.`

- **DAN 9:24** (seventy sevens anchor — 45w sentence split, exact canonical terms restored):
  - **Before:** Seventy sevens have been set aside for your people and your holy city: to halt rebellion, to close out sin, to wipe away guilt through atonement, to establish eternal righteousness, to confirm vision and prophet with a seal, and to anoint a most holy place.
  - **After:** Seventy sevens are decreed for your people and your holy city: to finish transgression, put an end to sin, and atone for iniquity. They will usher in everlasting righteousness, seal vision and prophet, and anoint a most holy place.

- **DAN 9:25** (seventy sevens chronology — 52w sentence split, `anointed one, a ruler` and `square and moat` kept faithful):
  - **Before:** Grasp this clearly and mark it well: from the moment a command goes forth to restore and rebuild Jerusalem until an anointed ruler appears, seven sevens will elapse; for the next sixty-two sevens the city will stand rebuilt, with open plaza and protective moat, though in hard and troubled days.
  - **After:** Know and understand this. From the word to restore and rebuild Jerusalem until an anointed one, a ruler, seven sevens will pass. For sixty-two sevens it will stand rebuilt with square and moat, in troubled times.

- **DAN 9:26** (cut-off anointed one — crisp rhythm, semicolon removed):
  - **Before:** When those sixty-two sevens are over, an anointed one will be cut off and left with nothing. Then the people of an incoming ruler will wreck both city and sanctuary; its finish will sweep in like a flood. Conflict will drag on to the end, bringing the desolations already decreed.
  - **After:** After those sixty-two sevens, an anointed one will be cut off, left with nothing. The people of an incoming ruler will destroy city and sanctuary. Its end will come like a flood, and war and decreed desolations will last to the close.

- **DAN 9:27** (final seven — `grain offering`, `wing of abominations`, `desolator`, `decreed destruction` preserved):
  - **Before:** For one seven he will ratify a binding covenant with the many, though halfway through that seven he will shut down sacrifice and offering. On the wing of abominations will arrive a desolator, until the total judgment already decreed pours down on the desolator.”
  - **After:** For one seven he will confirm a firm covenant with the many. Halfway through that seven, he will stop sacrifice and grain offering. On the wing of abominations will come a desolator, until decreed destruction pours out on the desolator.”

- **DAN 12:1–3** (resurrection climax — `sons of your people`, `everlasting life`, `dome of the sky` preserved, em-dashes removed):
  - **DAN 12:1 Before:** “At that time Michael, the great prince who stands guard over your people, will rise up. There will be a time of anguish greater than any since nations first existed until that time. Yet at that time your people will be rescued—everyone who is found written in the book.
  - **DAN 12:1 After:** “At that time Michael, the great prince guarding the sons of your people, will arise. A time of distress will come, unmatched since nations first existed. Yet your people will be rescued, everyone written in the book.
  - **DAN 12:2 Before:** Many of those who sleep in the dusty earth will wake up—some to everlasting life, and others to shame and everlasting contempt.
  - **DAN 12:2 After:** Many who sleep in the dusty ground will wake up. Some will rise to everlasting life, others to shame and everlasting contempt.
  - **DAN 12:3 Before:** Those who have wisdom will shine as brightly as the dome of the sky, and those who guide many to righteousness will shine like the stars forever and ever.
  - **DAN 12:3 After:** The wise will shine like the dome of the sky, and those leading many to righteousness like the stars forever and ever.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("DAN", ch, src, tr)` (chs 1–12):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py DAN` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`12` chapters, `357` verses, `auditor_model: 12/12`, `H3068=8, H3069=0, H3050=0 | OAV YHWH=8, OLV Yahweh=8, ODV Yahweh=8`, `Poetry: 18`, `K/Q noted: 80/80 (116 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`8/8` in ch. 9; `0` injected into Aramaic chs. 2–7).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `hugely`, `enormously`, `extraordinarily`):** `0`.
- **Stiff Bible-ese openers (`Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`.
- **Contractions:** `11` verses (`1:10`; `2:8, 9, 10`; `3:24`; `5:10, 12, 14, 15, 16`; `6:6`), ALL strictly inside nested `“ ... ”` conversational human prose dialogue (`dq_depth > 0`); **`0`** in narrative prose, **`0`** in all 18 `is_poetry: true` verses, **`0`** in prayers (`DAN 9`), royal decrees (`3:29, 31–33`; `4`; `6:26–28`), apocalyptic visions (`7–8, 10–12`), or angelic interpretations.
- **Poetry `\n` Parity (`2:20–23`, `3:33`, `4:31–32`, `6:27–28`, `7:9–10, 13–14, 23–27`):** **18/18 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.88–3.00`** (strictly inside bounds; `2:8`, `3:3`, `3:7`, `6:14` restored above `0.85` floor without padding).
- **Key Anchors & Glossary Locks Preserved:** `Ancient of Days` (`7:9, 13, 22`), `Most High` (`3:26, 32; 4; 5; 7`), `one like a son of man` / `clouds of heaven` / `everlasting dominion` / `kingdom will never be destroyed` (`7:13–14`), `seventy sevens` / `finish transgression` / `put an end to sin` / `atone for iniquity` / `everlasting righteousness` / `anoint a most holy place` / `anointed one` (`9:24–27`), `angelic watcher` (`4:10, 14, 20`), `daily sacrifice` (`8:11–13; 11:31; 12:11`), `desolating abomination` (`11:31; 12:11`), `dome of the sky` (`12:3`), `a son of the gods` (`3:25`, lowercase), gendered `sons`/`fathers`/`men`/`man` (`1:3, 6; 2:23; 8:17; 9:6–8, 16; 11:24, 37–38; 12:1`), and exact MT versification (`3:31–33`, `4:1–34`, `6:1–29`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew / Aramaic | Plausible Alternative | Note |
|---|---|---|---|---|
| DAN 1:3 | chief eunuch | רַב סָרִיסָיו | chief court official | `סָרִיס` (H5631) spans both literal eunuchs and senior royal officers; `chief eunuch` introduces Ashpenaz on first mention, followed by `chief official` in vv. 7–18. |
| DAN 3:25 | a son of the gods | בַּר־אֱלָהִין | a divine being | Aramaic anarthrous plural voiced by polytheistic Nebuchadnezzar (cf. `his angel` in v. 28); lowercase avoids anachronistic capitalization. |
| DAN 5:2 / 5:22 | predecessor / successor | אֲבוּהִי / בְּרֵהּ | father / son | Standard Semitic royal idiom for dynastic predecessor/successor (cf. `DAN 5:2` note explaining Nebuchadnezzar–Belshazzar relationship). |
| DAN 7:13 | one like a son of man | כְּבַר אֱנָשׁ | one like a human figure | Locked lowercase `son of man` per `MAJOR_PROPHETS_glossary.json` and NT echo (Mark 14:62; Matt 26:64; Rev 1:13). |
| DAN 8:14 | will be set right | וְנִצְדַּק קֹדֶשׁ | will be vindicated / reconsecrated | Niphal of `צָדַק` (H6663), sole Niphal occurrence in OT; `set right` captures cultic restoration plainly. |
| DAN 9:24 | a most holy place | קֹדֶשׁ קָדָשִׁים | a Most Holy One | Anarthrous Pentateuchal phrase normally designating the sanctuary/altar (Exod 29:37; 40:10), though read personally in some messianic traditions. |
| DAN 9:25 | until an anointed one, a ruler, seven sevens will pass | עַד־מָשִׁיחַ נָגִיד שָׁבֻעִים שִׁבְעָה | until an anointed ruler, seven sevens and sixty-two sevens | Follows MT `athnach` disjunctive accent beneath `שִׁבְעָה`; Theodotion groups 7 + 62 sevens together. |
| DAN 11:37 | the desire of women | חֶמְדַּת נָשִׁים | the god beloved by women | Widely linked to a Syrian/Mesopotamian deity such as Tammuz/Adonis (cf. Ezek 8:14), or alternatively affection for women. |

---

## Note-vs.-ODV Flags

None. All 80 Ketiv/Qere notes (116 pairs) and key theological/lexical notes reviewed (`1:3`, `2:4`, `2:44`, `3:25`, `5:2`, `5:22`, `7:13–14`, `8:11`, `8:13`, `9:24–27`, `11:31`, `11:37–38`, `12:1–3`, `12:7`, `12:11`) remain consistent with the polished `ODV` text.
