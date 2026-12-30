# Wave 1 Pass 3 — Two-Stage Blind Back-Translation Audit: Genesis 4–11 (`GEN 4–11`)

- **Scope:** `GEN 4–11` (`ch_04.json`–`ch_11.json`), **8 chapters, 219 verses** (`OLV` = `literary`, `ODV` = `dynamic`, checked against WLC/OSHB `data/ot/GEN/`, `OAV`, `exegetical_note`, `CHARTER.md` v2.0 §5, and `glossary_pentateuch.json`).
- **Date:** 2026-12-28
- **Net Surgical Edits Applied:** **22** (22 verse-field updates; 4 initial `OLV` edits at `10:26–29` reverted after `audit_ot_chapter` flagged `וְאֶת` token-ratio warnings, and `5:23 ODV` tightened to satisfy the ratio gate cleanly).
- **Post-Edit Automated Verification (`audit_ot_chapter`):** **219 verses | 0 errors | 0 warnings**.

---

## 1. Two-Stage Blind Protocol

1. **Stage 1 (Blind English Read):** Extracted strictly `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) from `translations/ot/GEN/ch_{04..11}.json` into an isolated scratch file without opening `data/ot/`, `analytical` (`OAV`), `exegetical_note`, `CHARTER.md`, or `glossary_pentateuch.json`. Read all 438 verse renderings end-to-end and ran a blind mechanical hygiene scan (zero `LORD`, zero `[...]`, zero straight ASCII quotes, zero `shall` in `ODV`, zero doubled words, zero double spaces, zero edge whitespace, zero space-before-punctuation; all 52 per-verse curly-quote flags confirmed to be multi-verse speeches with balanced chapter totals).
2. **Stage 2 (WLC & Governance Verification + Surgical Edits):** Verified every Stage 1 flag against raw WLC/OSHB Hebrew tokens & morphology in `data/ot/GEN/ch_{04..11}.json`, `OAV`, `exegetical_note`, `CHARTER.md` §5, and `data/ot/glossary_pentateuch.json`. Applied **only genuine, WLC-verified surgical fixes** directly to `translations/ot/GEN/ch_{04..11}.json` without undoing Pass 2B clean-room originality gains, then re-ran `audit_ot_chapter` and all Charter hard-lock assertions.

---

## 2. Itemized Surgical Edits Applied (22 Net Edits)

| # | Ref | Tier | Before | After | WLC / Governance Basis |
|---|---|---|---|---|---|
| 1 | `GEN 4:2` | `OLV` | `keeper of sheep` | `keeper of flocks` | WLC `רֹעֵה צֹאן` (`H6629`, sheep and goats); harmonizes with `OAV`, `ODV`, and `OLV 4:4` (`his flock`). |
| 2 | `GEN 4:7` | `OLV` | `will there not be uplifting?` | `will there not be a lifting up?` | WLC `שְׂאֵת` (`H7613`, verbal noun); removes awkward bare gerund `uplifting` while preserving the concrete metaphor answering `4:5–6` (`countenance fell`) and matching `OAV` (`a lifting-up`). |
| 3 | `GEN 4:17` | `OLV` | `And he was building a city` | `And Cain was building a city` | Resolves Stage 1 pronoun ambiguity (`he` immediately after `and bore Enoch` momentarily attached to Enoch). |
| 4 | `GEN 4:23` | `OLV` | `for a man I have slain for my wound,` | `indeed, a man I have slain for my wound,` | WLC `כִּי אִישׁ הָרַגְתִּי לְפִצְעִי`; eliminates jarring double `for ... for` collision in poetic reading aloud while retaining `כִּי`. |
| 5 | `GEN 5:1` | `ODV` | `This is the written account of the generations of Adam.` | `This is the written account of the family line of Adam.` | Harmonizes the *toledot* (`H8435`) heading across all five `ODV` headings (`5:1, 6:9, 10:1, 11:10, 11:27`) and honors `glossary_pentateuch.json` `H8435` lock (`account` in `ODV`, eliminating `generations` leakage), while retaining `written` for `סֵפֶר` (`H5612`). |
| 6 | `GEN 5:23` | `ODV` | `Altogether, all the days of Enoch amounted to 365 years.` | `Altogether, the days of Enoch came to 365 years.` | Eliminates blatant blind-read tautology (`Altogether, all ...`) while preserving `יְמֵי חֲנוֹךְ`, omitting `and then he died`, and maintaining `audit_ot_chapter` ratio compliance (9 words / 10 Hebrew tokens = 0.90). |
| 7 | `GEN 5:32` | `ODV` | `After Noah turned 500 years old,` | `When Noah was 500 years old,` | WLC `וַיְהִי נֹחַ בֶּן־חֲמֵשׁ מֵאוֹת שָׁנָה`; aligns with the `5:3–28 ODV` refrain (`When X was N years old`) and removes ungrounded `After ... turned`. |
| 8 | `GEN 6:4` | `ODV` | `whenever the sons of God had union with human daughters and fathered children by them.` | `whenever the sons of God had union with the daughters of humanity, who bore children to them.` | WLC `וְיָלְדוּ לָהֶם` (3cp Qal: *they [the daughters] bore [children] to them*, not Hiphil `fathered`); restores exact Hebrew verbal agent, harmonizes `the daughters of humanity` with `6:2 ODV`, and removes one of only two `fathered` register leaks in `GEN 4–11 ODV`. |
| 9 | `GEN 6:5` | `OLV` | `was only evil every day.` | `was only evil all day long.` | WLC `כָּל־הַיּוֹם` (definite singular: *all the day / continually*, not `בְּכָל־יוֹם` *every day*); genuine semantic correction. |
| 10 | `GEN 6:7` | `OLV` | `—both humankind and livestock, creeping things and the birds of the heavens—` | `—from humankind to livestock, creeping things, and the birds of the heavens—` | WLC `מֵאָדָם עַד־בְּהֵמָה עַד־רֶמֶשׂ וְעַד־עוֹף הַשָּׁמָיִם`; fixes ungrammatical `both` with a four-item list and restores the Hebrew merism `from ... to ...`. |
| 11 | `GEN 6:18` | `OLV` | `and your sons’ wives beside you.` | `and your sons’ wives with you.` | WLC `אִתָּךְ` (`with you`, matching `6:19`, `8:16–18`); removes awkward spatial image `beside you` for boarding a three-deck ark. |
| 12 | `GEN 7:17` | `ODV` | `The flood kept falling on the earth for forty days;` | `The flood continued on the earth for forty days;` | WLC `וַיְהִי הַמַּבּוּל אַרְבָּעִים יוֹם עַל־הָאָרֶץ`; fixes collocation error (*rain* falls; a *flood* continues/prevails). |
| 13 | `GEN 7:19` | `ODV` | `beneath the entire heavens` | `under the entire sky` | Eliminates unidiomatic collocation `the entire heavens` (`entire` clashes with plural `heavens`); honors `glossary_pentateuch.json` `H8064` (`sky` natural in `ODV` aerial contexts). |
| 14 | `GEN 7:20` | `OLV` | `The waters prevailed fifteen cubits above them, and the mountains were covered.` | `Fifteen cubits higher the waters prevailed, and the mountains were covered.` | WLC `חֲמֵשׁ עֶשְׂרֵה אַמָּה מִלְמַעְלָה גָּבְרוּ הַמָּיִם וַיְכֻסּוּ הֶהָרִים`; removes dangling plural pronoun `them` (no plural antecedent in `7:19`, which uses singular `every high mountain`) and mirrors WLC syntax with zero added noun. |
| 15 | `GEN 7:23` | `OLV` | `—wiped clean from the earth;` | `—and they were wiped out from the earth;` | WLC `וַיִּמָּחוּ מִן־הָאָרֶץ` (finite Niphal *and they were wiped out*, echoing `וַיִּמַח`); removes sanitary `wiped clean` collocation and restores exact Hebrew passive verb and root repetition. |
| 16 | `GEN 8:3` | `OLV` | `The waters receded steadily from off the earth;` | `The waters receded steadily from the earth;` | Removes clunky archaic preposition stack `from off`, harmonizing with `8:7` and `8:13`. |
| 17 | `GEN 9:3` | `ODV` | `I now give you all of them.` | `I now give you everything.` | WLC `נָתַתִּי לָכֶם אֶת־כֹּל` (`everything`); resolves ambiguous `all of them` (wobbling between `green plants` and `moving creatures`). |
| 18 | `GEN 9:26` | `OLV` | `let Canaan be servant to him.` | `let Canaan be a servant to him.` | WLC `וִיהִי כְנַעַן עֶבֶד לָמוֹ`; restores natural indefinite article `a` matching `OAV` (`a servant to him`) and `9:25 OLV` (`a servant of servants`). |
| 19 | `GEN 9:27` | `OLV` | `let Canaan be servant to him.”` | `let Canaan be a servant to him.”` | Same as `9:26 OLV`. |
| 20 | `GEN 10:21` | `OLV` | `To Shem also children were born—he was the father of all the children of Eber, the elder brother of Japheth.` | `Children were also born to Shem, the elder brother of Japheth, who was the father of all the children of Eber.` | Resolves severe Stage 1 modifier ambiguity (where `the elder brother of Japheth` accidentally read as modifying `Eber` instead of `Shem`), aligning syntax with `10:21 ODV`. |
| 21 | `GEN 10:28` | `ODV` | `he also fathered Obal, Abimael, Sheba,` | `he was also the father of Obal, Abimael, Sheba,` | Eliminates the sole remaining `fathered` register leak in all of `GEN 4–11 ODV` (matching `10:13, 15, 24` `was the father of` and `10:26` `became the father of`). |
| 22 | `GEN 11:6` | `OLV` | `“Behold, one people are they, with one language among them all, and this is merely the start of their doing;` | `“Behold, they are one people, with one language among them all, and this is merely the beginning of what they are doing;` | WLC `הֵן עַם אֶחָד וְשָׂפָה אַחַת לְכֻלָּם וְזֶה הַחִלָּם לַעֲשׂוֹת` (verbless nominal clause); removes forced inversion `one people are they` and clunky `the start of their doing`. |

---

## 3. Notable Stage 1 Blind Flags Verified & Intentionally Retained

| Ref | Stage 1 Flag | Stage 2 WLC / Governance Finding | Decision |
|---|---|---|---|
| `GEN 4:1` (`ODV`) | `Adam` vs `OLV` `the man` (`הָאָדָם`) | Matches established `GEN 3:20 ODV` precedent (`Adam named his wife Eve`) where `OLV` keeps `the man`. | **Retained** |
| `GEN 4:8` (`OLV`/`ODV`) | Abrupt sequence (`Cain spoke to his brother Abel.`) | Deliberately preserves MT abrupt silence (WLC lacks SP/LXX `Let us go out to the field`), documented in `exegetical_note`. | **Retained (hard lock)** |
| `GEN 4:15` (`OLV`/`ODV`) | `Therefore` feels logically abrupt after `4:14` | WLC MT explicitly reads `לָכֵן` (`H3651`, *Therefore*), whereas LXX/Vulgate point `לֹא כֵן` (*Not so!*), documented in `exegetical_note`. | **Retained** |
| `GEN 6:14` (`ODV`) | `cypress wood` for hapax `גֹפֶר` | `exegetical_note` explicitly explains `likely resinous conifer timber such as cypress` while `OAV`/`OLV` keep `gopher wood`. | **Retained** |
| `GEN 6:16` (`ODV`) | Dynamic detail on `צֹהַר` | `exegetical_note` documents both philological proposals (`roof` vs `skylight` + one-cubit eaves opening). | **Retained** |
| `GEN 7:1` (`ODV`) | `alone` added (`you alone are righteous`) | WLC fronts `אֹתְךָ` before `רָאִיתִי` for exclusive emphasis (`OAV`: `you [alone]`); documented in `exegetical_note`. | **Retained** |
| `GEN 7:2` (`OLV`/`ODV`) | `seven pairs` for `שִׁבְעָה שִׁבְעָה` | Standard distributive reading paired with `אִישׁ וְאִשְׁתּוֹ`; alternative noted in `exegetical_note`. | **Retained** |
| `GEN 8:2` (`ODV`) | `watery abyss` vs `7:11` `great deep` | Explicitly authorized by `glossary_pentateuch.json` `H8415` (`dynamic: deep / watery abyss`). | **Retained** |
| `GEN 8:17` (`OAV`/`OLV`/`ODV`) | Imperative `Bring out` | Preserves Masoretic *Qere* (`הַיְצֵא`); *Ketiv* (`הוצא`) documented in `exegetical_note`. | **Retained (hard lock)** |
| `GEN 8:21` (`ODV`) | `even though` vs `OLV` `for` (`כִּי`) | Intentional concessive-compassionate rendering documented in `exegetical_note`. | **Retained** |
| `GEN 9:10` (`OLV`/`ODV`) | Repeated `every wild beast of the earth` | Exact mirror of WLC `וּבְכָל־חַיַּת הָאָרֶץ ... לְכֹל חַיַּת הָאָרֶץ`. | **Retained** |
| `GEN 10:26–29` (`OLV`) | Polysyndeton `and ... and ...` | Reverted initial comma-trim because `audit_ot_chapter` flagged 3 Hebrew-to-English word-count ratio warnings (`0.60, 0.50, 0.50`) against WLC `וְאֶת`; mirrors Hebrew directly. | **Retained** |
| `GEN 11:2` (`OLV`/`ODV`) | `from the east` vs `eastward` (`מִקֶּדֶם`) | Intentional dual-witness split documented in `exegetical_note` (`OAV` notes both). | **Retained** |
| `GEN 11:5` (`OLV`/`ODV`) | `had built` vs `were building` (`בָּנוּ`) | Intentional aspect nuance documented in `exegetical_note`. | **Retained** |
| `GEN 5` vs `11` (`ODV`) | Numerals (`130`, `800`, `930`) vs spelled-out words (`thirty-five`, `four hundred and three`) | Verified **100% accurate against WLC** across every single patriarch in both chapters; noted as a non-error minor stylistic difference across chapters. | **Noted (no edit)** |

---

## 4. Verification Output (`audit_ot_chapter` + Charter Hard Locks)

```text
GEN 04 (26 vv): 0 errors, 0 warnings
GEN 05 (32 vv): 0 errors, 0 warnings
GEN 06 (22 vv): 0 errors, 0 warnings
GEN 07 (24 vv): 0 errors, 0 warnings
GEN 08 (22 vv): 0 errors, 0 warnings
GEN 09 (29 vv): 0 errors, 0 warnings
GEN 10 (32 vv): 0 errors, 0 warnings
GEN 11 (32 vv): 0 errors, 0 warnings

SUMMARY: 219 verses | 0 errors | 0 warnings
LOCKS VERIFIED: H3068=30/30 | poetry=['4:23', '4:24', '8:22', '9:6', '9:25', '9:26', '9:27'] | 4:8 MT silence OK | 8:17 Qere OK | 5/5 toledot ODV harmonized OK
ALL HARD LOCKS PASSED!
```

### Hard-Lock Checklist
- **`H3068` (`30/30`):** `YHWH` in `OAV`, `Yahweh` in `OLV` and `ODV`, **0** all-caps `LORD`.
- **Poetry (`is_poetry: true` with `\n`):** Strictly `4:23–24, 8:22, 9:6, 9:25–27` (all 3 tiers).
- ***Toledot* Headings (`5/5`):** `5:1, 6:9, 10:1, 11:10, 11:27` harmonized (`This is the [written] account of the family line of ...` in `ODV`).
- **Text-Critical Locks:** `4:8` MT abrupt silence preserved; `8:17` Masoretic *Qere* preserved.
- **Formatting Hygiene:** `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes across all tiers & `exegetical_note`, `100%` balanced curly quotes, `0` stray markdown italics in `exegetical_note`, `0` `shall` in `ODV`.
