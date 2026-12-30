# OT Batch P19 Audit Report — Deuteronomy 23–34 (`ODV` Polish)

- **Scope:** `DEU 23–34` (`ch_23.json`–`ch_34.json`, 12 chapters, 352 verses) — final Pentateuch batch
- **Field Modified:** `dynamic` (`ODV`) only; all other fields untouched
- **Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Verifier:** `export_bible.audit_ot_chapter("DEU", ch, src, tr)` (`errs=[]`, `warns=[]` on all 12 chapters)

---

## 1. Before / After Non-`dynamic` SHA-256

Digest computed over all 12 chapter JSON files with only each verse's `dynamic` key stripped (`json.dumps(stripped, ensure_ascii=False, sort_keys=True)`).

| State | SHA-256 |
|---|---|
| **Before** | `29d5f49d3e6bdbbaba97fb778a2076dd9c4d4c3f771bf5c3f90b61b8d4a3c469` |
| **After** | `29d5f49d3e6bdbbaba97fb778a2076dd9c4d4c3f771bf5c3f90b61b8d4a3c469` |
| **Match** | **PASS (100% identical)** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Vs | OLV | ODV Before | ODV After | Δ vs. Before | Δ vs. OLV | `;` (B→A) | `—` (B→A) | `>=32w` (B→A) | Ratio Min–Max |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 23 | 26 | 661 | 605 | 529 | -76 | -132 | 3→0 | 0→0 | 2→0 | 1.05–2.23 |
| 24 | 22 | 646 | 609 | 496 | -113 | -150 | 3→0 | 6→0 | 2→0 | 0.92–2.88 |
| 25 | 19 | 510 | 486 | 402 | -84 | -108 | 2→0 | 4→0 | 3→0 | 0.95–2.67 |
| 26 | 19 | 599 | 606 | 497 | -109 | -102 | 0→0 | 7→0 | 7→0 | 1.13–2.16 |
| 27 | 26 | 568 | 572 | 510 | -62 | -58 | 0→0 | 5→0 | 2→0 | 1.00–2.38 |
| 28 | 69 | 1896 | 1882 | 1471 | -411 | -425 | 3→0 | 16→0 | 13→0 | 1.00–3.00 |
| 29 | 28 | 726 | 760 | 592 | -168 | -134 | 2→0 | 9→0 | 6→0 | 0.96–2.09 |
| 30 | 20 | 611 | 627 | 493 | -134 | -118 | 1→0 | 3→0 | 7→0 | 1.00–2.62 |
| 31 | 30 | 941 | 956 | 731 | -225 | -210 | 0→0 | 3→0 | 8→0 | 1.00–1.68 |
| 32 | 52 | 1186 | 1237 | 1081 | -156 | -105 | 18→0 | 12→0 | 5→0 | 1.00–3.25 |
| 33 | 29 | 691 | 777 | 629 | -148 | -62 | 9→0 | 2→0 | 4→0 | 1.33–2.80 |
| 34 | 12 | 293 | 305 | 236 | -69 | -57 | 0→0 | 2→0 | 2→0 | 1.00–1.94 |
| **Total** | **352** | **9,328** | **9,422** | **7,667** | **-1,755** | **-1,661** | **41→0** | **69→0** | **61→0** | **0.92–3.25** |

*Note:* Sentence-length check uses quote-aware sentence splitting (`(?<=[.!?])[\u201d\u2019]?\s+`). Ratios are `len(dynamic.split()) / max(token_count, 1)`, strictly within `[0.85, 4.20]`.

---

## 3. Notable Before / After Samples

- **`DEU 23:15`**
  - **Before:** Yahweh your God himself walks among you in your camp to defend you and hand your enemies over to you. Keep your camp holy, so that he sees nothing indecent among you and does not turn back from you.
  - **After:** Yahweh your God walks inside your camp to defend you and hand over your enemies. Keep your camp holy, so he sees nothing indecent among you and does not turn away.
- **`DEU 24:1`**
  - **Before:** Suppose a man marries a woman, and afterward she no longer pleases him because he discovers something indecent in her, so he writes out a notice of divorce, places it into her hand, and sends her from his house;
  - **After:** Suppose a man marries a woman, and she later displeases him because he finds something indecent in her. He writes a notice of divorce, puts it in her hand, and sends her away.
- **`DEU 26:12`**
  - **Before:** When you have finished setting aside a full tenth of all your produce in the third year—the year of the tithe—you must give it to the Levite, the resident alien, the orphan, and the widow, so that they may eat within your towns and be satisfied.
  - **After:** In the third year, the year of the tithe, finish setting aside a full tenth of your produce. Give it to the Levite, the resident alien, the orphan, and the widow, so they may eat in your towns and be satisfied.
- **`DEU 28:12`**
  - **Before:** Yahweh will open his rich treasury—the heavens—to send rain on your land in its proper season and to bless all the work of your hands. You will lend to many nations, but you will never need to borrow.
  - **After:** Yahweh will open his rich treasury, the heavens, to send seasonal rain and bless all your work. You will lend to many nations, yet never borrow.
- **`DEU 29:28` (Eng. `29:29`)**
  - **Before:** The hidden things belong to Yahweh our God, while the things he has revealed belong to us and to our descendants forever, so that we may obey every word of this law.
  - **After:** The secret things belong to Yahweh our God, but the revealed things belong to us and to our children forever, so we may obey every word of this law.
- **`DEU 30:14` (quoted in `ROM 10:8`)**
  - **Before:** No, the message is very close to you; it is already on your lips and in your heart so that you can put it into practice.
  - **After:** No, the word is very near you. It is in your mouth and in your heart, so you can obey it.
- **`DEU 32:5` (Song of Moses — poetry parity preserved)**
  - **Before:** They have acted corruptly toward him; marred by their own defect, they are no longer his children, / a warped and twisted generation.
  - **After:** They have acted corruptly toward him. Marred by defect, they are no longer his children, / a warped and twisted generation.
- **`DEU 33:2` (Blessing of Moses — poetry parity preserved)**
  - **Before:** Moses declared: / “Yahweh came from Sinai / and dawned over them from Seir; / he shone radiantly from Mount Paran, / advancing from among ten thousands of holy ones, / a fiery law sent from his right hand for them.
  - **After:** Moses declared: / “Yahweh came from Sinai / and dawned over them from Seir. / He blazed bright from Mount Paran, / advancing from myriads of holy ones, / a fiery law from his right hand.
- **`DEU 34:4`**
  - **Before:** Then Yahweh said to him, “This is the land I pledged on oath to Abraham, Isaac, and Jacob: ‘I will give it to your offspring.’ I have let you gaze on it with your own eyes, yet you will not cross over to enter it.”
  - **After:** Yahweh said to him, “This is the land I swore to Abraham, Isaac, and Jacob. I promised, ‘I will give it to your offspring.’ I let you see it, yet you will not cross over.”

---

## 4. Verifier & Gate Results

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter` (12/12 chapters) | `errs=0`, `warns=0` |
| Non-`dynamic` SHA-256 unchanged | **PASS** (`29d5f49d...3c469`) |
| `Yahweh` lock (`H3068`/`H3069`) | **0 failures** |
| All-caps `LORD` occurrences | **0** |
| OT ratio band `[0.85, 4.20]` | **PASS** (`0.92–3.25`) |
| Semicolons (`;`) | **0** (down from 41) |
| Em-dashes (`—`) | **0** (down from 69) |
| Sentences `>= 32` words (quote-aware) | **0** (down from 61) |
| Poetry `\n` parity (`32:1–43`, `33:2–29`) | **0 mismatches** |
| Outer `“ ”` / nested `‘ ’` balance | **100% balanced** (`0` nesting/unmatched errors) |
| Straight ASCII quotes (`'`/`"`) | **0** |
| Single brackets (`[...]`) | **0** |
| Markdown italics (`*`/`_`) | **0** |
| Unicode NFC clean | **100% clean** (`0` issues) |
| Filler intensifiers / contractions | **0** / **0** (dignified, uncontracted register throughout legal codes, covenant formulas, speeches, Song & Blessing of Moses) |
| Stiff Bible-ese openers | **0** (only temporal durations: `29:4` “For forty years…”, `34:8` “For thirty days…”) |
| Special-care passages verified | `DEU 28` blessings/curses (preserving `חָלַל III` “enjoy its fruit” at `28:30`); `DEU 29:28` (Eng. `29:29`) “secret things belong to Yahweh our God”; `DEU 30:11–14` (`ROM 10:6–8`, preserving “the word is very near you”); `DEU 32:1–43` (exact `\n` parity, dignified & uncontracted); `DEU 33:1–29` (exact `\n` parity, `man of God` at `33:1`, `lake` at `33:23`) |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| `DEU 23:3` (Eng. `23:2`) | one born of a forbidden union | `מַמְזֵר` | one of mixed or illegitimate parentage | Rare noun (only here and Zech 9:6); `m. Yevamot 4:13` defines it as offspring of an incestuous/adulterous union. |
| `DEU 23:19` (Eng. `23:18`) | male prostitute | `מְחִיר כֶּלֶב` | price of a dog | Idiom paired with `אֶתְנַן זוֹנָה`; widely read as contemptuous for a male shrine prostitute (literal trade in dogs is a minority view). |
| `DEU 26:5` | a wandering Aramean | `אֲרַמִּי אֹבֵד אָבִי` | a perishing Aramean | Participle `אֹבֵד` spans “wandering/straying” and “about to perish” (LXX ἀπέβαλεν/Syrian traditions vary). |
| `DEU 29:28` (Eng. `29:29`) | secret things | `הַנִּסְתָּרֹת` | hidden things | Niphal participle of `סָתַר`; “secret things” aligns with OLV and classic English idiom while matching `הַנִּגְלֹת` (“revealed things”). |
| `DEU 32:8` | Israel’s people | `בְּנֵי יִשְׂרָאֵל` | the sons of God (4QDeutʲ / LXX) | MT reads `בְּנֵי יִשְׂרָאֵל`; ODV faithfully tracks MT while major witnesses preserve `בני אלהים` / ἀγγέλων θεοῦ. |
| `DEU 32:33` | serpents | `תַּנִּינִם` | dragons / sea monsters | Pentateuch glossary (`H8577b`) covers marine monsters and large serpents; “serpents” parallels `פְּתָנִים` (“cobras”). |
| `DEU 33:23` | lake | `יָם` | sea / west | `יָם` denotes both the Sea of Galilee (bordering Naphtali) and the compass direction “west.” |

---

## Note-vs.-ODV Flags

None. (Every `exegetical_note` referencing `ODV` — `23:3`, `23:5`, `23:19`, `24:8`, `28:25`, `32:3`, `33:1`, `33:23`, and `34:11` — was verified against the final `dynamic` text and remains fully consistent.)
