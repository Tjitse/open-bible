# Pass 2A Audit Report — Proverbs (`PRO`) Chapters 10–13

> **Scope:** Exegetical, Morphological, Lexical & Apparatus Fidelity Audit (Pass 2A) of `translations/ot/PRO/ch_10.json`–`ch_13.json` (`116` verses, `842` WLC/OSHB tokens).
> **Governance:** Strictly verified against `CHARTER.md` (v2.0), `data/ot/PRO/brief_PRO.md`, `data/ot/glossary_wisdom.json`, `sources/morphhb/wlc/Prov.xml` (and full 39-book WLC XML corpus for frequency claims), `sources/HebrewLexicon/BrownDriverBriggs.xml` (`mod=` Roman-numeral IDs), `sources/HebrewLexicon/LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, and `sources/SR/SR.tsv`.
> **`auditor_model`:** Preserved as `""` on ALL 4 chapters (unstamped per Pass 2A protocol).

---

## 1. Quantitative Verification Summary

| Check | Result | Notes |
|---|---|---|
| Chapters / Verses / Tokens | `4` / `116` / `842` | Matches `brief_PRO.md` and `data/ot/PRO/ch_10..13.json` |
| `H3068` (`YHWH` / `Yahweh`) | **`8 / 8`** | Ch 10 (`4`: vv. 3, 22, 27, 29), Ch 11 (`2`: vv. 1, 20), Ch 12 (`2`: vv. 2, 22), Ch 13 (`0`). `OAV: YHWH`, `OLV/ODV: Yahweh`, `0` all-caps `LORD`. |
| `H3069` / `H3050` / `H7585` (*Sheol*) | `0` / `0` / `0` | Absent in `PRO 10–13` |
| Masoretic *Ketiv/Qere* | **`3 / 3` vv (`4 / 4` pairs)** | `11:3` (`ושדם`/`יְשָׁדֵּם`), `12:14` (`ישוב`/`יָשִׁיב`), `13:20` double (`הלוך`/`הוֹלֵךְ`, `וחכם`/`יֶחְכָּם`). All primary tiers follow *Qere*; all notes explain both *Ketiv* & *Qere*. |
| Masoretic Paragraphing (`x-pe`) | Verified | `9:18` `פ` → `10:1`; `10:1` `פ` (mid-verse after `שְׁלֹמֹה`) → `10:2`; `13:25` `פ` (chapter end). |
| Special WLC Readings & `x-paseq` | **1 edit (`10:26`)** | `10:26` `x-paseq` sits after `כַּחֹמֶץ` (not `הֶעָצֵל`) — corrected! `11:21` `רָּע` (rare *dagesh* in *resh*), `11:30` `נְפָשׂוֹת` (sin dot `U+05C2`), and `12:24` `ורְמִיָּה` (unvocalized initial *waw*) all confirmed directly in `Prov.xml`. |
| Swete LXX (`Pro.10–13`) Direct CSV Check | **`0` JSON diffs; 2 note edits** | `Pro.10–13` has `0` intra-chapter shifts; genuine empty slots `11:4` & `13:6` confirmed. Edited `10:2` (restored `οὐκ ὠφελήσουσιν`) and `12:26` (added omitted middle clause `ἁμαρτάνοντας δὲ καταδιώξεται κακά`). |
| DSS Bounds (`4Q103`, *DJD XVI*) | Verified | Cited ONLY for `13:6–9` (`4QProvᵇ`); explicitly noted absent for chs. 10–12. |
| NT Citations (`SR.tsv` `Modern`) | **`3 / 3` exact** | `1 Pet 4:8` (`10:12`), `Jas 5:20` (`10:12`), and `1 Pet 4:18` (`11:31`) match `SR.tsv` verbatim (curly quotes/final punctuation normalized). |
| Full WLC Corpus Frequency / Hapax Claims | **100% exact** | `10:1` (`10:1–22:16` = `375` vv; gematria `שְׁלֹמֹה` = `375`), `10:8` (`H3832` `לָבַט` = `3×`: `Prov 10:8, 10; Hos 4:14`), `11:2` (`H6800` `צָנַע` = `2×`: `Prov 11:2; Mic 6:8`), `12:18` (`H4094` `מַדְקָרָה` = `1×`), `12:27` (`H2760` `חָרַךְ` = `1×`), `12:28` (`אַל־מָוֶת` = `1×`). |
| Formatting & Poetic Line Parity | **`116 / 116` clean** | `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics in notes, `100%` balanced curly quotes, exact `\n` line parity across all 3 tiers. |

---

## 2. Complete Verification of BDB Roman-Numeral Homonym Citations (`11` Claims)

Every Roman-numeral homonym cited in `PRO 10–13` `exegetical_note` was verified directly against `BrownDriverBriggs.xml` (`mod=` attribute) and `LexicalIndex.xml`:

| Ref | Cited Form | BDB Entry ID / `mod` | Verdict |
|---|---|---|---|
| `10:4` | `רְמִיָּה` / `רָמָה II` | `t.cw.aa` (`II`, *beguile*) → `t.cw.ab` (`רְמִיָּה I`, *deceit*); `t.cx.aa` (`III`, `רמה`) → `t.cx.ab` (`רְמִיָּה II`, *laxness*) | **FIXED** (was attributing *slackness* to `רָמָה II`!) |
| `10:27` | `קָצַר I H7114` | `s.cw.aa` (`mod="I"`, *be short*) | PASS |
| `11:12` | `חָרַשׁ II H2790` | `h.gl.aa` (`mod="II"`, *be silent*) | PASS |
| `11:15` | `רָעַע II H7489` | `t.dq.af` (`H7489a`, *I. be evil; Niph. suffer hurt*) vs `t.dr.aa` (`mod="II"`, `H7489b`, *break*, no Niphal) | **FIXED** (→ `רָעַע I H7489a` with scholarly note) |
| `11:26` | `נָקַב II H5344` | `n.fb.aa` (`mod="II"`, *curse*) | PASS |
| `11:26` | `שָׁבַר II H7666` | `v.ay.ai` (2nd verb entry, denom. *buy/sell grain*) | PASS |
| `12:2` | `פּוּק II H6329` | `q.at.aa` (`mod="II"`, Hiph. *bring out, obtain*) | PASS |
| `12:19` | `רָגַע III H7280` | `t.au.aa` (`mod="I"`, *disturb; Hiph. denom. make a twinkling*) vs `t.aw.aa` (`mod="III"`, *harden, Job 7:5*) | **FIXED** (`III` → `I`!) |
| `12:20` | `חָרַשׁ I H2790` / `II` | `h.gk.aa` (`mod="I"`, *plough, devise*) / `h.gl.aa` (`mod="II"`, *be silent*) | PASS |
| `12:21` | `אָנָה III H579` | `a.ee.aa` (`mod="III"`, *be opportune, meet*; Pu. *be allowed to meet*) | PASS |
| `13:13` | `חָבַל III` / `I` | `h.ag.aa` (`mod="II"`, *act ruinously; Niph. shall be ruined*) / `h.af.aa` (`mod="I"`, *pledge; Niph. be pledged*) | **FIXED** (`III` → `II`! No verbal `חָבַל III` in BDB) |
| `13:20` | `רָעָה II H7462` | `t.dl.aa` (`mod="II"`, *associate with*) | PASS |
| `13:20` | `רָעַע II H7489` | `t.dq.af` (`H7489a`, *Niph. suffer hurt*) vs `t.dr.aa` (`mod="II"`, `H7489b`, *break*) | **FIXED** (→ `רָעַע I H7489a` with scholarly note) |

---

## 3. Itemized Surgical Edits Applied (`15` Edits Across `4` Chapters)

### `translations/ot/PRO/ch_10.json` (`5` edits)
1. **`10:2` (`exegetical_note`):** Completed truncated Swete LXX quote — `θησαυροὶ ἀνόμους` → `οὐκ ὠφελήσουσιν θησαυροὶ ἀνόμους` (matching the English gloss *‘treasures will not benefit the lawless’*).
2. **`10:4` (`exegetical_note`):** Fixed BDB homonym attribution — distinguished `רְמִיָּה I` (*‘deceit,’* from `רָמָה II` *‘beguile’*) and `רְמִיָּה II` (*‘laxness, slackness,’* under root `רמה III`, cf. 12:24, 27).
3. **`10:8` (`dynamic`):** Enforced `glossary_wisdom.json` `H191` (`אֱוִיל` = `fool`) lock — `a reckless talker` → `a reckless-talking fool`.
4. **`10:10` (`dynamic`):** Enforced `glossary_wisdom.json` `H191` (`אֱוִיל` = `fool`) lock & preserved repetition of `8b` — `a reckless talker` → `a reckless-talking fool`.
5. **`10:26` (`exegetical_note`):** Fixed misplaced Masoretic *paseq* claim — moved from `הֶעָצֵל` (word 6) to `כַּחֹמֶץ` (word 1), matching `Prov.xml` (`כַּ/חֹ֤מֶץ ׀ לַ/שִּׁנַּ֗יִם`).

### `translations/ot/PRO/ch_11.json` (`4` edits)
6. **`11:8` (`exegetical_note`):** Standardized Aramaic/English versification — `Dan 6:24` → `Dan 6:25 [Eng. 6:24]`.
7. **`11:9` (`dynamic`):** Enforced `glossary_wisdom.json` `H1847` (`דַּעַת` = `knowledge`) lock — `through discernment` → `through knowledge`.
8. **`11:15` (`exegetical_note`):** Fixed BDB Roman numeral — `רָעַע II H7489` → `רָעַע I H7489a, ‘suffer harm/hurt’ [BDB assigns Niph. here; some compare רָעַע II H7489b ‘be broken/shattered’]`, matching `Prov.xml` (`7489 a`) and `LexicalIndex.xml`.
9. **`11:25` (`exegetical_note`):** Clarified conflated Strong’s reference — `from יָרָה/רָוָה H3384, an orthographic variant of יֻרְוֶה` → `from יָרָה H3384 ‘water/rain,’ or an orthographic variant of יֻרְוֶה from רָוָה H7301`.

### `translations/ot/PRO/ch_12.json` (`3` edits)
10. **`12:9` (`exegetical_note`):** Fixed Hebrew typo missing prefixed `מִן` (leaving an initial *dagesh* in `מְּ`) — `מְּתַכַּבֵּד` → `מִמְּתַכַּבֵּד (with prefixed מִן, ‘than’;`.
11. **`12:19` (`exegetical_note`):** Fixed BDB Roman numeral swap — `רָגַע III H7280` → `רָגַע I H7280, ‘disturb; make a twinkling,’ hence ‘in an instant, for a mere moment,’` (since `רָגַע III` = *‘harden’* in Job 7:5).
12. **`12:26` (`exegetical_note`):** Noted omitted middle clause of Swete `Pro.12:26` — `ἁμαρτάνοντας δὲ καταδιώξεται κακά` (*‘but evil will pursue sinners,’* matching `13:21a`).

### `translations/ot/PRO/ch_13.json` (`3` edits)
13. **`13:13` (`exegetical_note`):** Fixed BDB Roman numeral swap — `חָבַל III` → `חָבַל II` (BDB has no verbal `חָבַל III`).
14. **`13:17` (`dynamic`):** Enforced `glossary_wisdom.json` `H7563` (`רָשָׁע` = `wicked`) lock and removed moral softening — `An unreliable messenger` → `A wicked messenger`.
15. **`13:20` (`exegetical_note`):** Fixed BDB Roman numeral — `רָעַע II H7489` → `רָעַע I H7489a, ‘will suffer harm/hurt’ [BDB assigns Niph. here; some compare רָעַע II H7489b ‘be broken/shattered’]`, matching `11:15`, `Prov.xml` (`7489 a`), and `LexicalIndex.xml`.

---

## 4. Spot-Checked Items Retained (Verified Accurate — Do Not Touch)
- **`11:15` `תֹקְעִים`:** Substantivized Qal participle of `תָּקַע H8628` (OSHB tags `HNcmpa`); note wording accurate.
- **`11:21` `רָּע`:** Rare Tiberian *dagesh* in *resh* genuinely appears in `Prov.xml` (Leningrad Codex).
- **`12:24` `ורְמִיָּה`:** Anomalous unvocalized initial *waw* + `BHQ` agreement note genuinely appears in `Prov.xml`.
- **`12:25` `יַשְׁחֶנָּה`:** `H7812` (`שָׁחָה`) Hiphil *“anxiety depresses it”* explicitly confirmed in BDB `v.cg.aa`.
- **`12:27` `יַחֲרֹךְ`:** `H2760` (`חָרַךְ`) confirmed `1×` hapax; BDB `h.fs.aa` gives *“set in motion, start”* alongside cognate Aramaic/Syriac *“roast, singe.”*
- **`11:18` `OLV` `true reward` (`H571`) & `12:23` `ODV` `all he knows` (`H1847`):** Natural English realizations preserving root meaning faithfully.

---

## 5. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PRO", range(10, 14))`:**
  - `chapters: 4`, `verses: 116`, `poetry: 116`
  - `h3068: 8`, `h3069: 0`, `h3050: 0`, `oav_yhwh: 8`, `olv_yahweh: 8`, `odv_yahweh: 8`
  - `kq_ok: 3`, `kq_total: 3`, `kq_pairs: 4`, `sheol_ok: 0`
  - `warnings: []`, `info: []`
  - `issues: ['PRO 10: missing auditor_model', 'PRO 11: missing auditor_model', 'PRO 12: missing auditor_model', 'PRO 13: missing auditor_model']` *(expected — Pass 2A leaves `auditor_model: ""`)*
- **`export_bible.audit_ot_chapter('PRO', 10..13, src, tr)`:**
  - `ch 10`: `([], [])`
  - `ch 11`: `([], [])`
  - `ch 12`: `([], [])`
  - `ch 13`: `([], [])`
