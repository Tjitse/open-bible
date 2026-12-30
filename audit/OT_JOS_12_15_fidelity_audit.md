# Pass 2A Fidelity & Lexical Audit Report — Joshua 12–15 (`JOS 12–15`)

- **Audit Pass:** Pass 2A (Adversarial Fidelity, Lexical Locking, Morphology, Text-Critical Apparatus & Clean-Room Originality)
- **Scope:** `json/ot/JOS/ch_12.json` – `ch_15.json` (`135` verses, `1,518` WLC/OSHB tokens)
- **Source Authority:** WLC/OSHB (`data/ot/JOS/ch_12..15.json`), Swete LXX (Codex Vaticanus `B`), `brief_JOS.md`, `glossary_historical.json` (`183` locked entries), `CHARTER.md` v2.0
- **`auditor_model` Stamp:** Left blank (`""`) per Pass 2A protocol (reserved for Pass 3)
- **Gate Result (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on ALL 4 chapters (`ch_12`, `ch_13`, `ch_14`, `ch_15`)
- **Total Surgical Edits Applied:** **`16` verified edits** across `4` chapters (`ch_12`: 2, `ch_13`: 3, `ch_14`: 5, `ch_15`: 6)

---

## 1. Quantitative & Charter Compliance Verification

| Chapter | Verses | WLC Tokens | `is_poetry` / `\n` | `H3068` (`OAV`/`OLV`/`ODV`) | `H3069` | `H430` (`God`/`gods`) | K/Q (`vv` / `pairs`) | Missing LXX (`has_lxx_text=false`) | Ratio Range | ASCII / Md-Italic / Single-`[...]` | `ODV` `shall` / Contr. | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`JOS 12`** | 24 | 248 | 0 / 0 | **2 / 2 / 2** (`v. 6` ×2) | 0 | 0 | 0 / 0 | **1** (`12:22`) | `[1.29, 3.08]` | 0 / 0 / 0 | 0 / 0 | `([], [])` |
| **`JOS 13`** | 33 | 439 | 0 / 0 | **4 / 4 / 4** (`vv. 1, 8, 14, 33`) | 0 | 2 (`2G / 0g`) | 0 / 0 | **1** (`13:33`) | `[1.17, 2.86]` | 0 / 0 / 0 | 0 / 0 | `([], [])` |
| **`JOS 14`** | 15 | 278 | 0 / 0 | **12 / 12 / 12** (`vv. 2, 5, 6, 7, 8, 9, 10×2, 12×3, 14`) | 0 | 4 (`4G / 0g`) | 0 / 0 | 0 | `[1.19, 2.33]` | 0 / 0 / 0 | 0 / 0 | `([], [])` |
| **`JOS 15`** | 63 | 553 | 0 / 0 | **1 / 1 / 1** (`v. 13`) | 0 | 0 | **4 / 4** (`vv. 4, 47, 53, 63`) | 0 | `[0.89, 2.83]` | 0 / 0 / 0 | 0 / 0 | `([], [])` |
| **TOTAL** | **135** | **1,518** | **0 / 0** | **`19 / 19 / 19`** *(0 `LORD`)* | **0** | **6 (`6G / 0g`)** | **`4 / 4`** | **2** (`12:22; 13:33`) | **`[0.89, 3.08]`** | **0 / 0 / 0** | **0 / 0** | **`0 err / 0 warn`** |

- **Curly Quote Balance (`export_bible.check_curly_balance`):** **100% balanced** across `analytical`, `literary`, `dynamic`, and `exegetical_note` in all 4 chapters.
- **Ratio Window (`[0.85, 4.20]`):** Strictly compliant on all 135 × 3 = 405 tier segments (`[0.89, 3.08]`).
- **Paragraph Starts:** Match WLC `is_paragraph_start` exactly (`ch_12`: `1, 7, 9`; `ch_13`: `1, 15, 24, 33`; `ch_14`: `1, 6`; `ch_15`: `1, 20, 33, 42, 48, 55, 61`).

---

## 2. Locked Checklists Verified

### 2.1 Divine Name Lock (`CHARTER.md` §5.1)
- **`H3068` (`יהוה`):** Exact **`19 / 19 / 19`** match across `OAV` (`YHWH`), `OLV` (`Yahweh`), and `ODV` (`Yahweh`). Zero instances of all-caps `LORD` in any tier or exegetical note.
- **`H430` (`אֱלֹהִים`):** `6/6` capitalized `God` (`13:14, 33; 14:6, 8, 9, 14`); `0` lowercase `god/gods`.
- **`H3069`, `H136`, `H410`:** Verified `0` occurrences in `JOS 12–15`.

### 2.2 *Ketiv/Qere* Hard Lock (`4 / 4`)
| Ref | *Ketiv* (Written) | *Qere* (Read — Base) | Primary Tiers Follow *Qere*? | Note Mentions Both `Ketiv` & `Qere`? |
| :---: | :--- | :--- | :---: | :---: |
| **`15:4`** | `והיה` (*3ms*) | `וְהָיוּ` (*3cp*) | **YES** (agrees with pl. `תֹּצְאוֹת`) | **YES** *(LXX quote tightened to `ἔσται αὐτοῦ ἡ διέξοδος`)* |
| **`15:47`** | `הגבול` (*the border*) | `הַגָּדוֹל` (*the Great [Sea]*) | **YES** (`the Great Sea`) | **YES** *(spaced em-dash normalized)* |
| **`15:53`** | `וינים` (*Janim*) | `וְיָנוּם` (*Janum*) | **YES** (`Janum`) | **YES** |
| **`15:63`** | `יוכלו` (*yiqtol*) | `יָכְלוּ` (*qatal*) | **YES** (`could not / were unable`) | **YES** |

### 2.3 Missing-LXX, Major Pluses & Verified Qumran Bounds
- **`12:22` (`has_lxx_text: false`):** Confirmed empty in `data/ot/JOS/ch_12.json`; both kings (`Κάδης` and `Ἰεκὸμ τοῦ Χερμέλ`) are absorbed into Swete LXX `12:21`.
- **`12:24` King-Count Verification:** MT accurately lists and totals **`31`**. Direct regex count against `data/ot/JOS/ch_12.json` confirms Swete LXX (`B`) lists **`30`** `βασιλέα` entries across `12:9–24` (`12:14`: 3 [+1], `12:16`: 1 [−1], `12:18`: 1 [−1], `12:19`: 1 [−1], `12:20`: 3 [+1], `12:21`: 4 [absorbs `12:22`], `12:22`: 0), yet concludes with `εἴκοσι ἐννέα` (**`29`**). Updated `12:24` `exegetical_note` accordingly.
- **`13:33` (`has_lxx_text: false`):** Confirmed omitted in Swete LXX (`B`), whose content is merged with `13:32` inside Swete LXX `13:14`.
- **`15:59[1]` (+11 Cities Plus):** Verified directly in `data/ot/JOS/ch_15.json`: `Θἐκὼ` [OCR typo in JSON for `Θεκὼ`] `καὶ Ἐφράθα, αὕτη ἐστὶν Βαιθλέεμ, καὶ Φαγὼρ καὶ Αἰτὰν καὶ Κουλὸν καὶ Τατὰμ καὶ Ἐωβὴς καὶ Καρὲμ καὶ Γαλὲμ καὶ Θεθὴρ καὶ Μανοχώ, πόλεις ἕνδεκα καὶ αἱ κῶμαι αὐτῶν` (properly documented in `15:59` note; NOT inserted into WLC/MT primary tiers).
- **Verified Qumran DSS Bounds (`DJD XIV`):** Confirmed ZERO Qumran fragments cited as extant for `JOS 12–15`. Chapter-opening notes in `12:1`, `13:1`, `14:1`, and `15:1` (plus `15:61`) explicitly state that `4QJoshᵃ` (`4Q47`) and `4QJoshᵇ` (`4Q48`) preserve no verses in `JOS 12–15`. Zero mention/reliance on unprovenanced `XJosh` / MS 2713.

### 2.4 Morphology, Glossary & Key Cruces Verified
- **Glossary (`glossary_historical.json`, `183` locked entries):** Checked all 23 glossary Strong’s numbers occurring in `JOS 12–15` (`H4428` 41×, `H3068` 19×, `H776` 17×, `H5159` 16×, `H4294` 12×, `H7626` 7×, `H430` 6×, `H5650` 4×, `H4427` 3×, `H1697` 3×, `H4910` 2×, `H1486` 2×, `H3881` 2×, `H1471` 1×, `H2803` 1×, `H5633` 1×, `H801` 1×, `H5387` 1×, `H3548` 1×, `H6213` 1×, `H8085` 1×, `H1288` 1×, `H120` 1×). All locked renderings honored — notably:
  - `13:3` `סַרְנֵי פְלִשְׁתִּים` (`H5633`): `lords [rulers] of [the] Philistines` (`OAV`), `lords of the Philistines` (`OLV`), `rulers of the Philistines` (`ODV`).
  - `13:14` `אִשֵּׁי` (`H801`): `food-offerings [gift-offerings]` (`OAV`), `food offerings` (`OLV`/`ODV`), harmonized with `DEU 18:1`.
  - `13:21` `נְשִׂיאֵי` (`H5387`): `chieftains [princes]` (`OAV`), `leaders` (`OLV`), `tribal leaders` (`ODV`) — overriding OSHB homograph `vapour`.
  - `14:6–15` Caleb: `wholly followed Yahweh` retained across `14:8, 9, 14` in `OLV` to match locked Pentateuch precedent (`DEU 1:36`).
- **Genuine `2fs` Check (`15:18#15`):** Verified `לָּךְ` (`HR/Sp2fs`) directly addressing Achsah; translated feminine singular (`[fs.]` in `OAV`). Confirmed `0` mis-tagged `Sp2fs` pausal `2ms` forms exist in `JOS 12–15`.
- **Token-Index Citations Checked:** `14:12 #25` (`אוֹתִי` `H854` prep. *with me*), `15:18 #15` (`לָּךְ` `HR/Sp2fs`), `15:63 #1` (`וְאֶת` `H853` obj.), `15:63 #12` (`אֶת` `H854` prep. *with*) — all 4 exact.
- **Orthographic / Manuscript Variants Verified:** `15:52` WLC `וְרוּמָה` (*Rumah*, supported by Swete LXX `Ῥεμνά`) vs. printed MT/Aleppo/OSHB `וְדוּמָה` (*Dumah*, `H1746`) — accurately rendered `Rumah [Dumah]` in `OAV` and `Rumah` in `OLV`/`ODV`. `15:40` WLC `וְלַחְמָס` (*Lahmas*) vs. medieval *Lahmam* — accurately rendered and annotated.
- **Cross-Chapter Place-Name Check (`JOS 1–15`):** Consistent throughout (`Negeb`, `Shephelah`, `Arabah`, `Salecah`, `Naphath-dor`, `Kiriath-*`, `Beth-*`, `En-*`, `Anakim`, `Jebusites`, `Makkedah`, `Aijalon`, `Chinneroth` [`12:3` pl.] vs. `Chinnereth` [`13:27` sg.]); resolved `13:26` `OLV` `Debir` → `Lidebir` collision.
- **Note on Swete JSON OCR Typos (read-only data, NOT modified):** `13:7` `lxx_text` has `Ἰσρδάνου` (note rightly spells `Ἰορδάνου`); `13:14` has `Κυρίος` (note rightly spells `Κύριος`); `15:59` has `Θἐκὼ` (note rightly spells `Θεκὼ`).

---

## 3. Itemized Surgical Edits Applied (`16` Edits)

### `translations/ot/JOS/ch_12.json` (`2` edits)
| Ref | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **`12:18`** | `exegetical_note` | `(βασιλέα Ὀφὲκ τῆς Ἀρώκ, ‘king of Aphek of Sharon’)` | `(βασιλέα Ὀφὲκ τῆς Ἀρώκ, likely a Greek corruption of ‘king of Aphek of the Sharon’)` | Avoids misleadingly glossing corrupted Greek `Ἀρώκ` directly as ‘Sharon’ |
| **`12:24`** | `exegetical_note` | `MT accurately totals its 31 listed Cisjordan kings ... reflecting its omission or conflation of several entries across vv. 16, 18, and 19 despite doublets in vv. 14 and 20.` | `MT accurately lists and totals 31 Cisjordan kings (vv. 9–24), whereas Swete LXX (Codex Vaticanus) explicitly totals ‘twenty-nine’ (πάντες οὗτοι βασιλεῖς εἴκοσι ἐννέα) even though it actually enumerates 30 βασιλέα entries across vv. 9–24 (adding +1 in v. 14 and +1 in v. 20, while losing −1 each in vv. 16, 18, and 19, and merging v. 22 into v. 21).` | Exact verified Swete LXX `βασιλέα` count (`30` listed vs. `29` stated) |

### `translations/ot/JOS/ch_13.json` (`3` edits)
| Ref | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **`13:14`** | `exegetical_note` | `Swete LXX drops אִשֵּׁי entirely (reading simply Κύριος ὁ θεὸς Ἰσραήλ, οὗτος αὐτῶν κληρονομία ‘the Lord God of Israel, he is their inheritance’) and appends...` | `Swete LXX renders active לֹא נָתַן as passive οὐκ ἐδόθη κληρονομία (‘no inheritance was given’), drops אִשֵּׁי entirely (reading simply Κύριος ὁ θεὸς Ἰσραήλ, οὗτος αὐτῶν κληρονομία ‘the Lord God of Israel, he is their inheritance,’ and explicitly repeating Κύριος as subject of εἶπεν), and appends...` | Full accuracy on Swete LXX `13:14` syntax & repeated subject |
| **`13:26`** | `literary` | `...to the border of Debir;` | `...to the border of Lidebir;` | Eliminates collision with Judah’s southern Debir (`10:38; 12:13; 15:15`) and northern border Debir (`15:7`); aligns `OLV` with MT `לִדְבִר` and `OAV` (`Lidebir`) |
| **`13:32`** | `literary` | `...beyond the Jordan east of Jericho.` | `...beyond the Jordan at Jericho, eastward.` | Matches MT `מֵעֵבֶר לְיַרְדֵּן יְרִיחוֹ מִזְרָחָה` precisely and removes ESV/NRSV echo |

### `translations/ot/JOS/ch_14.json` (`5` edits)
| Ref | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **`14:7`** | `literary` | `...and I brought him word again as it was in my heart.` | `...and I brought him back a report according to what was in my heart.` | Breaks verbatim KJV/ESV echo while preserving `דָּבָר` & `לְבָבִי` |
| **`14:9`** | `literary` | `‘Surely the land on which your foot has trodden shall be an inheritance for you and your children forever, because you have wholly followed Yahweh my God.’` | `‘Certainly the land your foot has trodden will belong to you and your children as an inheritance forever, because you have wholly followed Yahweh my God.’` | Breaks ESV/KJV cadence while retaining Pentateuch-aligned `wholly followed Yahweh` (`DEU 1:36`) |
| **`14:11`** | `literary` | `I am still as strong today as I was on the day Moses sent me; as my strength was then, so is my strength now for war, both for going out and for coming in.` | `Even today I am as strong as on the day Moses sent me; my vigor now matches my vigor then for battle, both to go out and to come in.` | Breaks near-verbatim ESV/RSV echo; preserves `כֹּחַ` and `לָצֵאת וְלָבוֹא` |
| **`14:12`** | `literary` | `Now therefore give me this hill country of which Yahweh spoke on that day; for you heard on that day how the Anakim were there, with great fortified cities. It may be that Yahweh will be with me, and I shall drive them out just as Yahweh spoke.”` | `So now grant me this hill country that Yahweh spoke of on that day; for you yourself heard then that the Anakim were there, with great fortified cities. Perhaps Yahweh will be with me, and I will drive them out, just as Yahweh spoke.”` | Breaks verbatim ESV echo; keeps `אוּלַי` (*perhaps*) and natural literary flow |
| **`14:15`** | `literary` | `Now the name of Hebron formerly was Kiriath-arba; Arba was the greatest man among the Anakim. And the land had rest from war.` | `The former name of Hebron was Kiriath-arba (Arba was the greatest man among the Anakim). Then the land rested from war.` | Breaks verbatim ESV echo; keeps clarity of MT `הוּא` and `שָׁקַט` |

### `translations/ot/JOS/ch_15.json` (`6` edits)
| Ref | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **`15:4`** | `exegetical_note` | `(note Swete LXX uses singular ἔσται ἡ διέξοδος)` | `(note Swete LXX uses singular ἔσται αὐτοῦ ἡ διέξοδος)` | Matches `ch_15.json` `15:4` verbatim (`15:11` is the clause omitting `αὐτοῦ`) |
| **`15:13`** | `exegetical_note` | `matching 14:15 LXX` | `paralleling 14:15 LXX μητρόπολις τῶν Ἐνακείμ` | Distinguishes `15:13` accusative `μητρόπολιν Ἐνάκ` from `14:15` nominative `μητρόπολις τῶν Ἐνακείμ` |
| **`15:18`** | `literary` | `...dismounted from her donkey...` | `...dismounted from the donkey...` | Matches MT definite article `מֵעַל הַחֲמוֹר` (no possessive suffix in Hebrew) |
| **`15:19`** | `literary` | `She said to him, “Give me a blessing. Since you have set me in the land of the Negeb, give me also springs of water.” And he gave her the upper springs and the lower springs.` | `She answered, “Give me a blessing. Because you have given me the land of the Negeb, give me springs of water as well.” And he gave her the upper springs and the lower springs.` | Removes unsupported phantom `to him` (`וַתֹּאמֶר` lacks `לוֹ` in MT) & breaks verbatim ESV echo |
| **`15:47`** | `exegetical_note` | `(15:47 — MAJOR GEOGRAPHIC K/Q)` | `(15:47—MAJOR GEOGRAPHIC K/Q)` | Normalizes em-dash spacing for file-wide typographical consistency |
| **`15:63`** | `literary` | `But the Jebusites, the inhabitants of Jerusalem, the people of Judah could not drive out; so the Jebusites dwell with the people of Judah at Jerusalem to this day.` | `As for the Jebusites who inhabited Jerusalem, the people of Judah could not drive them out; so the Jebusites dwell alongside the people of Judah in Jerusalem to this day.` | Breaks ESV/RSV echo while following *Qere* `יָכְלוּ` and preposition `אֶת־` (*alongside*) |

---

## 4. Final Sign-Off
All `4` chapters (`ch_12.json`–`ch_15.json`) pass **`export_bible.audit_ot_chapter`** with **`0 errors, 0 warnings`**, maintain `auditor_model: ""`, modify **zero** files outside `JOS/ch_12..15.json` and this report, and are ready for Pass 2B / Pass 3 review.
