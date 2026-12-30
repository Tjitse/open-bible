# OT ODV Polish Audit — Batch P12: Leviticus 19–27

- **Batch:** P12 (`LEV 19–27`, 9 chapters, 323 verses)
- **Field Modified:** `dynamic` (`ODV`) only
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Source Hebrew:** `data\ot\LEV\ch_19.json`–`ch_27.json`
- **Verifier:** `export_bible.audit_ot_chapter("LEV", ch, src, tr)`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonical JSON (`ensure_ascii=False, sort_keys=True`) of every non-`dynamic` field across `ch_19.json` through `ch_27.json`:

| State | SHA-256 Digest |
|---|---|
| **Before** | `901147fbfd80edcbadd79be6981db6da1e8117f7da5d1af5d20584e637fbdf9c` |
| **After** | `901147fbfd80edcbadd79be6981db6da1e8117f7da5d1af5d20584e637fbdf9c` |
| **Match** | **100% IDENTICAL** (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and all metadata untouched) |

---

## 2. Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Delta (ODV−OLV) | Delta (After−Before) | `;` | `—` | `>=32w` | Ratio Min–Max |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 19 | 37 | 868 | 857 | 702 | -166 | -155 | 8 → 0 | 0 → 0 | 1 → 0 | 1.00–2.43 |
| 20 | 27 | 784 | 802 | 648 | -136 | -154 | 11 → 0 | 3 → 0 | 5 → 0 | 1.00–2.21 |
| 21 | 24 | 561 | 561 | 468 | -93 | -93 | 4 → 0 | 2 → 0 | 2 → 0 | 1.00–3.20 |
| 22 | 33 | 861 | 833 | 671 | -190 | -162 | 6 → 0 | 4 → 0 | 6 → 0 | 1.00–2.75 |
| 23 | 44 | 1,144 | 1,073 | 895 | -249 | -178 | 11 → 0 | 8 → 0 | 7 → 0 | 1.00–2.36 |
| 24 | 23 | 503 | 502 | 446 | -57 | -56 | 2 → 0 | 1 → 0 | 1 → 0 | 1.00–2.83 |
| 25 | 55 | 1,436 | 1,369 | 1,120 | -316 | -249 | 16 → 0 | 5 → 0 | 8 → 0 | 0.94–3.00 |
| 26 | 46 | 1,168 | 1,234 | 910 | -258 | -324 | 2 → 0 | 2 → 0 | 7 → 0 | 1.00–2.67 |
| 27 | 34 | 859 | 868 | 634 | -225 | -234 | 6 → 0 | 9 → 0 | 5 → 0 | 1.00–2.10 |
| **Total** | **323** | **8,184** | **8,099** | **6,494** | **-1,690** | **-1,605** | **66 → 0** | **34 → 0** | **42 → 0** | **0.94–3.20** |

*Notes:* Every single chapter is now crisper and tighter than `OLV` (before polish, chs. 20, 21, 26, and 27 were equal to or longer than `OLV`). 270 of 323 verses received copyedits; all locked phrases, legal precision, and dignified uncontracted register were preserved.

---

## 3. Notable Before / After Samples

- **LEV 19:2** *(anchor preserved verbatim)*: “Speak to the entire Israelite community and tell them, ‘Be holy, because I, Yahweh your God, am holy.
- **LEV 19:18** *(NT-quoted anchor preserved verbatim)*:
  - *Before:* Do not seek revenge or hold a grudge against anyone among your people; instead, love your neighbor as yourself. I am Yahweh.
  - *After:* Do not seek revenge or hold a grudge against your people. Instead, love your neighbor as yourself. I am Yahweh.
- **LEV 20:13** *(unsoftened, crisp)*:
  - *Before:* If a man lies with a man as one lies with a woman, both of them have committed a detestable thing. They must surely be put to death; they are responsible for their own deaths.
  - *After:* If a man lies with a man as one lies with a woman, both have committed a detestable thing. They must surely be put to death. Their bloodguilt is on them.
- **LEV 22:18** *(split 44w sentence, trimmed redundancy)*:
  - *Before:* “Speak to Aaron, his sons, and all the Israelites, and tell them, ‘When anyone from the house of Israel or any resident alien living in Israel presents an offering to Yahweh as a burnt offering—whether to fulfill a vow or as a freewill offering—
  - *After:* “Speak to Aaron, his sons, and all the Israelites: ‘When any Israelite or resident alien in Israel presents a burnt offering to Yahweh, for a vow or as a freewill offering,
- **LEV 23:39** *(split 46w sentence, removed `;`)*:
  - *Before:* So beginning on the fifteenth day of the seventh month, after you have gathered in the harvest of the land, celebrate Yahweh’s festival for seven days; the first day is a day of complete rest, and the eighth day is also a day of complete rest.
  - *After:* On the fifteenth day of the seventh month, after gathering the land’s produce, celebrate Yahweh’s festival for seven days. The first day is a day of complete rest. The eighth day is also a day of complete rest.
- **LEV 25:10** *(Jubilee charter)*:
  - *Before:* Consecrate the fiftieth year and proclaim freedom throughout the land to all its inhabitants. It will be a Jubilee year for you; each of you will return to your ancestral property and each of you will return to your family clan.
  - *After:* Consecrate the fiftieth year and proclaim freedom throughout the land to all its inhabitants. It is a Jubilee for you. Each of you will return to your ancestral property and clan.
- **LEV 26:44** *(split 43w sentence, removed filler `completely`)*:
  - *Before:* Yet in spite of everything, when they are in the land of their enemies, I will not reject them or turn away from them in disgust and wipe them out completely and break my covenant with them, for I am Yahweh their God.
  - *After:* Even in enemy lands, I will not reject them, abhor them, wipe them out, or break my covenant with them. I am Yahweh their God.
- **LEV 27:28** *(removed em-dashes, tightened)*:
  - *Before:* However, nothing that a person irrevocably devotes to Yahweh from anything he owns—whether a person in his household, an animal, or part of his ancestral land—may ever be sold or redeemed. Everything devoted in this way is most holy to Yahweh.
  - *After:* Nothing a person irrevocably devotes to Yahweh from his own property may be sold or redeemed. Person, animal, or ancestral field, everything so devoted is most holy to Yahweh.

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result |
|---|---|---|
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 9 chapters | **PASS** (0 errors, 0 warnings across `LEV 19–27`) |
| Non-`dynamic` SHA-256 | Identical before & after | **PASS** (`901147fbfd80...df9c`) |
| Divine Name Lock (`H3068`/`H3069`) | `Yahweh` in every matching verse; 0 `LORD` | **PASS** (0 missing `Yahweh`, 0 `LORD`) |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | **PASS** (`0.94` – `3.20`) |
| Semicolons (`;`) | 0 | **PASS** (0) |
| Em-dashes (`—`) | 0 | **PASS** (0) |
| Sentences `>= 32` words | 0 | **PASS** (0) |
| Poetry `\n` parity | Exact match to `literary` | **PASS** (0 mismatches; 0 poetic verses in `LEV 19–27`) |
| Curly Quote Balance | Outer `“ ”`, nested `‘ ’`, 100% balanced | **PASS** (ch 19: `1/1,1/4`; ch 20: `2/2,1/11`; ch 21: `2/2,2/6`; ch 22: `3/3,2/6`; ch 23: `5/5,4/14`; ch 24: `2/2,1/5`; ch 25: `2/2,1/4`; ch 26: `0/0,0/0`; ch 27: `1/1,1/9`) |
| Straight ASCII Quotes (`'`/`"`) | 0 | **PASS** (0) |
| Single Brackets (`[...]`) | 0 | **PASS** (0) |
| Markdown Italics (`*`/`_`) | 0 | **PASS** (0) |
| Unicode NFC | 100% NFC clean | **PASS** (0 non-NFC) |
| Contractions (legal/divine prose) | Uncontracted dignified register | **PASS** (0 contractions) |
| File Format | UTF-8, `indent=2`, single trailing LF | **PASS** (all 9 files verified) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| LEV 19:20 | there must be a judicial inquiry | בִּקֹּרֶת (`biqqōret`, H1244) | “there must be compensation / a penalty” (or rabbinic “scourging”) | OT hapax derived from `בָּקַר` (“inquire/examine”); LXX reads `ἐπισκοπή` (“investigation/visitation”). |
| LEV 21:4 | As a leader among his people | בַּעַל בְּעַמָּיו (`baʿal bĕʿammāyw`, H1167) | “As a husband among his people” (matching `OLV`) | Famous crux: “husband” bars corpse-defilement for in-laws, whereas “leader” highlights priestly dignity; LXX reads “suddenly.” |
| LEV 23:11 | the day after the Sabbath | מִמָּחֳרַת הַשַּׁבָּת (`mimmāḥŏrat haššabbāt`) | “the day after the first festival day” (Nisan 16, Pharisaic/LXX) | Preserves literal Hebrew ambiguity between weekly Sabbath (Sadducean/Qumran) and Nisan 15 rest day (Pharisaic/rabbinic; LXX 23:11 `τῆς πρώτης` vs. 23:15 `τῶν σαββάτων`). |
| LEV 24:16 | Whoever blasphemes the name of Yahweh | נֹקֵב שֵׁם־יְהוָה (`nōqēb šēm-YHWH`, H5344) | “Whoever pronounces the name of Yahweh” (LXX `ὀνομάζων`) | Hebrew `נָקַב` means both “pierce/revile” (supported by parallel `וַיְקַלֵּל` in v. 11) and “designate by name” (LXX reading that shaped *HaShem* practice). |
| LEV 25:33 | Any house belonging to the Levites is redeemable | וַאֲשֶׁר יִגְאַל מִן־הַלְוִיִּם (`waʾăšer yigʾal min-halwiyyim`) | “And if it is not redeemed from the Levites” (Vulgate) | All Hebrew/Greek witnesses (MT, SP, LXX, `11Q1`, `11Q2`) lack negation; Vulgate inserted *non* to smooth syntax. |
| LEV 26:21 | remain hostile | קֶרִי (`qerî`, H7147) | “treat me with indifference / walk contrary to me” | Exclusive to Lev 26 (7×); linked to `קָרָה` (“meet/chance”), conveying defiant opposition or treating God’s warnings as mere chance (LXX `πλάγιοι`). |
| LEV 26:34 | make up for its Sabbaths | וְהִרְצָת אֶת־שַׁבְּתֹתֶיהָ (`wĕhirṣāt ʾet-šabbĕtōteyhā`, H7521) | “enjoy / take delight in its Sabbaths” (LXX `εὐδοκήσει`) | Preserves `רָצָה II` (“pay off/satisfy a debt”) echoing 2 Chr 36:21 while resonating with `רָצָה I` (“enjoy/accept”). |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` citations of `ODV` phrasing across `LEV 19–27` (`sacred contributions`, `fellowship offering`, `sacred assembly`, `Sabbath of complete rest`, `day of complete rest`, `Festival`, `no ordinary work`, `pleasing aroma`, `purification offering`, `Festival of Shelters`, and `field irrevocably devoted to him`) match the polished `ODV` text.
