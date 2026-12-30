# Pass 2A Audit Report — Proverbs (`PRO`) 30–31 (`B9`, Final Proverbs Batch)

> **Scope:** `json/ot/PRO/ch_30.json` and `ch_31.json` (`2` chapters, `64` verses, `520` WLC tokens).
> **Governance:** `CHARTER.md` (v2.0), `data\ot\PRO\brief_PRO.md`, `data\ot\glossary_wisdom.json`.
> **Status:** Complete — **`5` surgical JSON edits applied** (`3` in `ch_30.json`, `2` in `ch_31.json`); `auditor_model: ""` preserved on both chapters.

---

## 1. Quantitative & Structural Verification Summary

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `2` ch / `64` vv | `30:1–33` (`33` vv) + `31:1–31` (`31` vv) = `64` vv | PASS |
| Prose vs. Poetry | `2` prose / `62` poetic | Prose: `30:1, 31:1` (`0` `\n`); Poetic: `62` vv (exact `OAV`/`OLV`/`ODV` `\n` parity) | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `2/2/2` (`0` `LORD`) | `30:9`, `31:30` (`OAV` `YHWH`, `OLV`/`ODV` `Yahweh`, `0` all-caps `LORD`) | PASS |
| `H3069` / `H3050` | `0` / `0` | `0` / `0` | PASS |
| `H7585` (`Sheol`) | `1/1` (`30:16`) | `Sheol` across all 3 tiers (`0` `hell`/`grave`) | PASS |
| `H430` / `H433` / `H113` | `1` / `1` / `1` | `30:9` (`H430`), `30:5` (`H433`, `59×` OT non-ketiv), `30:10` (`H113`) | PASS |
| Ketiv/Qere pairs | `5/5` | `30:10` (`אדנו`/`אֲדֹנָיו`), `30:18` (`וארבע`/`וְאַרְבָּעָה`), `31:4` (`או`/`אֵי`), `31:16` (`נטע`/`נָטְעָה`), `31:18` (`בליל`/`בַלַּיְלָה`) — all follow Qere & note Ketiv | PASS |
| `31:10–31` `א–ת` Acrostic | `22/22` | Exact consonant match & `Acrostic letter 1/22`–`22/22` tags verified on all 22 verses | PASS |
| `is_paragraph_start` | `8` (`ch 30`) + `2` (`ch 31`) | `30:1, 7, 10, 15, 18, 21, 24, 29`; `31:1, 10` (matches WLC `x-pe`) | PASS |
| Special WLC marks / notes | Verified vs. `Prov.xml` | `x-paseq` (`30:1, 4×3, 8, 9, 14, 15×2, 17, 19, 20; 31:4, 15`); `note n="C"` (`30:14`); `n="U"` (`31:12`); `n="Q, c, n"` (`31:28`) | PASS |
| False OSHB morph tags | `30:7` `Sp2fs`, `30:33` `HTa`, `31:22` `HAcfsa` | All 3 accurately flagged & correctly rendered | PASS |
| Qumran / DSS bounds | `0` extant (`30–31`) | Zero forbidden `4Q102`/`4Q103` citations; `0` DSS correctly stated | PASS |
| Typography / Charter | `0` defects | `0` ASCII quotes, `100%` balanced curly quotes, `0` `[...]` in `OLV`/`ODV`, `0` stray markdown italics, `0` `behold`/`shall`/contractions in `OLV`/`ODV` | PASS |
| Glossary Locks | `glossary_wisdom.json` | Verified across `H3068, H7585, H5315, H2617, H8451, H3372, H2428, H2451, H998, H1847, H5036, H6664, H1892` (+ `H6443` `red coral` harmonized with `3:15, 8:11, 20:15`) | PASS |

---

## 2. Primary Source Cross-Checks

- **Swete LXX (`sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`):** Every single Greek quotation across all `64` verses verified verbatim against the macro-transposed Swete text (`MT 30:1–14 = Pro.24:24–37`; `MT 30:15–33 = Pro.24:50–68`; `MT 31:1–9 = Pro.24:69–77`; `MT 31:10–31 = Pro.29:28–49`, including the `MT 31:25 ↔ 31:26` swap at `Pro.29:44` / `Pro.29:43` and the `Pro.29:45b` doublet of `31:26`). `0` mismatches.
- **NT (`sources/SR/SR.tsv`):** Verified all cited NT verses (`John 3:13` at `30:4`, `Rev 22:18–19` at `30:6`, `Matt 15:4 // Mark 7:10` at `30:11`, plus thematic references `Rom 10:6–7` and `Eph 4:8–10` at `30:4`). `0` mismatches.
- **WLC Corpus Counts (`sources/morphhb/wlc/*.xml`, all 39 books, non-ketiv incl. nested `x-qere`):** Audited `130` Strong’s OT/Proverbs frequency claims + `28` exact OT verse lists + `49` Proverbs occurrence checks. Note on `H433` (`30:5`): `59×` non-ketiv across the OT (`41×` in Job; `2 Kgs 17:31` holds an additional `x-ketiv` `אלה` tagged `433`). Note on `H6675` (`30:12`): `5×` incl. `x-qere` at `2 Kgs 18:27; Isa 36:12`. Note on `H335` (`31:4`): `37×` OT, `1×` PRO (`x-qere`).
- **BDB Homonyms (`sources/HebrewLexicon/BrownDriverBriggs.xml`):** Verified every cited BDB Roman-numeral homonym directly against `mod=` attributes (`מַשָּׂא III/I`, `צָרַר I`, `אֵת II`, `דּוֹר I`, `עַיִן I`, `שֵׁן I`, `בּוּז I`, `נַחַל I`, `אַרְבַּע I`, `נָחָשׁ I`, `צוּר I`, `גֶּבֶר I`, `כֵּן I`, `מָחָה I/III`, `עֶבֶד I`, `מָלַךְ II`, `נָבָל I`, `קָטָן I`, `עַם I`, `כּוּן I`, `שָׁפָן I`, `סֶלַע I`, `חָצַץ I/II`, `לַיִשׁ I`, `נָבַל II`, `אַף I`, `בַּר I`, `בֶּטֶן I`, `שָׁתָה I`, `שָׁנָה I/III`, `מַר I`, `עָמָל I`, `פָּתַח I`, `בָּטַח I`, `טוֹב III`, `רַע II`, `נַעֲרָה II`, `נֵר I`, `שָׁלַח I`, `שֵׁשׁ II/III`, `כְּנַעֲנִי II`, `חֶסֶד I/II`, `צָפָה I`, `הָלַל I/II`, `רַב I`, `חֵן I`, `הֶבֶל I`, `חַי II`).
- **Cruces Checked Word-by-Word:** `30:1` (Agur/Jakeh/Massa/Ithiel/Ucal), `30:4` (6-line cosmic stanza), `30:15–16` (`עֲלוּקָה` / `הוֹן` / `Sheol`), `30:28` (`תְּתַפֵּשׂ` 2ms/3fs), `30:31` (`זַרְזִיר מָתְנַיִם` / `אַלְקוּם`), `30:33` (`אַף` nose vs. `אַפַּיִם` anger), `31:1` (`לְמוּאֵל מֶלֶךְ מַשָּׂא`), `31:10` (`אֵשֶׁת־חַיִל`), `31:21` (`שָׁנִים` scarlet vs. double), `31:22` (`שֵׁשׁ III` byssus), `31:27` (`הֲלִיכוֹת` / `עַצְלוּת`).

---

## 3. Exact Surgical Edits Applied

| # | Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `PRO 30:1` | `exegetical_note` | `(noted already in BDB under וְאֻכָל)` | `(with וָאֵכֶל noted already in BDB under וְאֻכָל)` | `BrownDriverBriggs.xml` (`a.dc.ad`) cites `וָאֵכֶל` (`v. כלה`), not `לָאִיתִי אֵל` |
| 2 | `PRO 30:2` | `exegetical_note` | `only 2× in Proverbs alongside 8:27` | `only 2× in Proverbs alongside 24:32` | WLC `Prov.xml`: `8:27` has `אָנִי` (`H589`); `24:32` is the sole other `H595` (`אָנֹכִי`) |
| 3 | `PRO 30:20` | `exegetical_note` | `כֵּן is BDB כֵּן I (H3651c, ‘so, thus’—NOT ‘forasmuch as’ from H3651b!)` | `כֵּן is BDB adv. כֵּן I (H3651c, ‘so, thus’—NOT ‘forasmuch as’ from H3651b!)` | Disambiguates `k.by.aa` (`adv. כֵּן I`, `H3651c`) from `k.aw.ab` (`adj. כֵּן I`, `H3651a`) |
| 4 | `PRO 31:5` | `exegetical_note` | `2× in Proverbs—NOT ‘repeat, do again’ from homograph שָׁנָה III H8138b!` | `2× in Proverbs alongside 24:21—NOT ‘repeat, do again’ from homograph שָׁנָה III H8138b!` | WLC `Prov.xml`: `H8138a` occurs at `24:21, 31:5` (`H8138b` at `17:9, 26:11`) |
| 5 | `PRO 31:7` | `exegetical_note` | `2× in Proverbs alongside 16:26` | `2× in Proverbs alongside 24:2` | WLC `Prov.xml`: `16:26` has `עָמֵל` (`H6001a`) + `עָמְלָה` (`H5998`); `24:2` is the sole other `H5999` (`עָמָל`) |

---

## 4. Post-Edit Automated Verification Output

```text
verify_wisdom.verify_range("PRO", range(30, 32)):
{'book': 'PRO', 'chapters': 2, 'verses': 64,
 'issues': ['PRO 30: missing auditor_model', 'PRO 31: missing auditor_model'],
 'warnings': [], 'info': [],
 'h3068': 2, 'h3069': 0, 'h3050': 0,
 'oav_yhwh': 2, 'olv_yahweh': 2, 'odv_yahweh': 2,
 'poetry': 62, 'sheol_ok': 1, 'kq_ok': 5, 'kq_total': 5, 'kq_pairs': 5,
 'auditor_ok': 0}

export_bible.audit_ot_chapter("PRO", 30, src, tr): [[], []]
export_bible.audit_ot_chapter("PRO", 31, src, tr): [[], []]
```
