# Pass 2A Fidelity Audit Report — Isaiah (`ISA`) Chapters 6–12

- **Scope:** `ISA 6–12` (`7` chapters, `137` verses, `1,786` WLC/OSHB tokens; `47` prose vv, `90` poetic vv)
- **Status:** **PASS** after **4 surgical edits** (`ch_09.json`, `ch_10.json`, `ch_11.json`, `ch_12.json`). `auditor_model` intentionally left `""` across all 7 chapters for Pass 3.
- **Validators:**
  - `export_bible.audit_ot_chapter("ISA", ch, src, tr)` for `ch = 6..12`: **`([], [])` on all 7 chapters**
  - `verify_major_prophets.py ISA`: **`0` non-auditor errors** in `ISA 6–12` (only expected `missing auditor_model` for `ch 6–12` and unbuilt `ch 13–66`)

---

## 1. Quantitative & Hard-Lock Verification

| Gate | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses / Tokens | `7` ch / `137` vv / `1,786` tok | `7` ch / `137` vv / `1,786` tok | PASS |
| Prose (`0` `\n`) | `47` vv (`6:1–2, 4–8, 11–13; 7:1–6, 10–13, 17–25; 8:1–8, 11–15, 19–23`) | `47` vv (`is_poetry: false`, `0` `\n`) | PASS |
| Poetry (exact `\n` parity) | `90` vv | `90` vv (`OAV == OLV == ODV` line counts exact) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `35` | `35` (`0` all-caps `LORD`) | PASS |
| `H3069` (`אֲדֹנָי יְהוִה`: `7:7, 10:23, 10:24`) | `3` | `3` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| Combined `H3068+H3069` | `38` | `38` exact parity across all 3 tiers | PASS |
| `12:2` `H3050` (`יָהּ`) | `1` (`Yah`) | `1` (`Yah YHWH` / `Yah Yahweh` / `Yah Yahweh`) | PASS |
| `7:11` `H7585` (`שְׁאָלָה`) | `1` (`Sheol` + *qamets* note) | `1` (`Sheol` across all 3 tiers + full *qamets* double-entendre note) | PASS |
| `7:14` `הָעַלְמָה` | `young woman` × 3 tiers | `young woman` in `OAV`, `OLV`, `ODV` + Swete `ἡ παρθένος`, `Matt 1:23`, and `1QIsaᵃ` `וקרא` note | PASS |
| Masoretic *Ketiv/Qere* (`6/6`) | `9:2, 9:6, 10:6, 10:13, 10:32, 12:5` | `6/6` primary follows *Qere*; notes cite both *Ketiv* and *Qere* | PASS |
| Hygiene (quotes, register, meta-language) | `0` violations | `0` ASCII quotes, chapter-level balanced curly quotes (`12` multi-verse speech spans), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language | PASS |
| Swete `LXX-B` CSV verification (`8:23`, `ch 9`) | Verbatim match | `100%` match (`8:23` → Swete `9:1`; `9:1–20` → Swete `9:2–21`, incl. `9:5` `Μεγάλης βουλῆς ἄγγελος`; `11:2` accurately attributes `φόβου θεοῦ` to Swete `11:3`; `11:1` `Ναζωραῖος` cites `Matt 2:23`) | PASS |

---

## 2. Surgical Edits Applied (`4` Fixes)

| Ref | Field | Issue Found | Change Applied | Source Verification |
|---|---|---|---|---|
| **`ISA 9:10`** | `exegetical_note` | Falsely stated `1QIsaᵃ and some Hebrew manuscripts read שרי` | Corrected to: `1QIsaᵃ agrees with MT צרי רצין while some medieval Hebrew manuscripts read שרי ‘princes/commanders of Rezin’` | `1QIsaᵃ` diplomatic transcription (`qumran-digital.org`) reads `צרי רצין`, matching MT `צָרֵי רְצִין` |
| **`ISA 10:12`** | `literary` (`OLV`) | Unliteral paraphrase `the speech of the arrogant heart` (commercial ESV echo) for Hebrew `פְּרִי־גֹדֶל לְבַב` (`H6529`) | Changed to `the fruit of the arrogant heart of the king of Assyria` | WLC `פְּרִי` (`H6529`, *fruit*), aligned with `OAV` and `ODV` |
| **`ISA 11:15`** | `exegetical_note` | Falsely attributed `והחריב` (*dry up*) to `1QIsaᵃ` | Corrected to: `MT and the Great Isaiah Scroll (1QIsaᵃ) read Hiphil וְהֶחֱרִים (חָרַם H2763, ‘devote to utter destruction’), whereas ancient versions such as the Septuagint (ἐρημώσει ‘will lay waste’), Vulgate (desolabit), Targum, and Peshitta reflect והחריב (‘and he will dry up’, from חָרַב, echoed in 50:2; 51:10).` | `1QIsaᵃ` col. 11 lines 4–5 (`qumran-digital.org`) reads `והחרים`, matching MT |
| **`ISA 12:2`** | `exegetical_note` | Falsely stated `1QIsaᵃ and the Septuagint simplify to a single divine name Κύριος` | Corrected to: `1QIsaᵃ preserves both יה יהוה, matching MT, while the Septuagint simplifies to a single divine name Κύριος` | `1QIsaᵃ` reads `כיא עוזי וזמרת יה יהוה היהא לי לישועה`, preserving both divine names |

---

## 3. Programmatic Verification of Hapax, Frequency & `1QIsaᵃ` Claims

All remaining `1QIsaᵃ` citations verified accurate:
- **`6:13`:** `1QIsaᵃ` preserves closing clause and reads `במה` for MT `בָּם` — **verified**.
- **`7:14`:** `1QIsaᵃ` reads `וקרא` (*and he/one will call*) for MT `וְקָרָאת` — **verified**.

All hapax and frequency claims verified against full WLC `data/ot/`:
- **True hapax legomena (`1×` OT):** `7:19` `נַהֲלֹלִים` (`H5097`), `7:25` `מַעְדֵּר` (`H4576`), `9:4` `סְאוֹן`/`סֹאֵן` (`H5430`/`H5431`), `9:17` `וַיִּתְאַבְּכוּ` (`H55`), `9:18` `נֶעְתַּם` (`H6272`), `10:18` `נֹסֵס` (`H5263`), `10:25` `תַּבְלִיתָם` (`H8399`), `10:33` `מְסָעֵף` (`H5586`) & `מַעֲרָצָה` (`H4637`), `11:8` `הָדָה` (`H1911`) & `מְאוּרַת` (`H3975`), `11:15` `בַּעְיָם` (`H5868`, noting OSHB conflates `עוֹנֹתָם` in `HOS 10:10` onto `H5868`).
- **Exact multi-occurrence claims:** `6:3` triple `קָדוֹשׁ` (`H6918×3`, sole OT occurrence); `7:23` `שָׁמִיר וָשַׁיִת` (`H8068+H7898` exact 7 vv: `5:6; 7:23–25; 9:17; 10:17; 27:4`); `9:5` `מִשְׂרָה` (`H4951`, only `9:5–6`); `9:10` Pilpel `סָכַךְ II` (`H5526`, only `ISA 9:10, 19:2`); `10:21` `אֵל גִּבּוֹר` (`H410+H1368`, only `ISA 9:5, 10:21`); `10:23` `כָלָה וְנֶחֱרָצָה` (`H3617+H2782`, exact `ISA 10:23; 28:22; DAN 9:27`); `10:27` `עֹל`/`סֹבֶל` (`H5923+H5448`, exact `ISA 9:3; 10:27; 14:25`).
