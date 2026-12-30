# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 17–20

**Scope:** `translations/ot/JER/ch_17.json` through `ch_20.json` (`83` verses; `1,296` WLC tokens in `Jer.xml`; `41` poetry / `42` prose)
**Governance:** `CHARTER.md` v2.0, `data/ot/JER/brief_JER.md`, `data/ot/glossary_major_prophets.json`
**`auditor_model` status:** Preserved as `""` on all 4 chapters (Pass 3 only).
**Edits Applied:** **3 surgical corrections** (`ch_17.json`: 2; `ch_19.json`: 1; `ch_18.json`: 0; `ch_20.json`: 0).

---

## 1. Quantitative & Structural Verification Summary

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | 4 ch / 83 vv (27 + 23 + 15 + 18) | 4 ch / 83 vv | PASS |
| Poetry / Prose split (`brief_JER.md` §3) | 41 poetry / 42 prose | 17: 18/9, 18: 11/12, 19: 0/15, 20: 12/6 → **41/42** | PASS |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | 41 / 41 / 41 (14 + 7 + 9 + 11) | 41 / 41 / 41 (`LORD` = 0, `H3069` = 0, `H3050` = 0, `H136` = 0) | PASS |
| `H430` (`אֱלֹהִים`) | 4 (all in ch. 19) | 4 | PASS |
| `H6635` (`צָבָא` parity vs. `JER 1–16`) | `of hosts` (OAV/OLV), `of armies` (ODV) | `1–16`: 14/14/14; `17–20`: 4/4/4 (`19:3, 11, 15; 20:12`), plus `19:13` `צְבָא הַשָּׁמַיִם` | PASS |
| Masoretic *Ketiv/Qere* (`Jer.xml`) | 14 vv / 14 pairs (7 + 5 + 2 + 0) | All 14 K/Q pairs verified against `Jer.xml` & documented in `exegetical_note` (`17:8, 10, 11, 13, 19, 23, 24; 18:3, 10, 16, 22, 23; 19:2, 15`) | PASS |
| Typography / Quotes / Register | 0 ASCII quotes, balanced curly quotes, 0 `[...]` in OLV/ODV, 0 `behold`/`shall`/contractions in OLV/ODV, 0 markdown italics in notes, exact `\n` parity | 0 violations across all 83 vv | PASS |
| `word_ratio` bounds `[0.85, 4.20]` | All 83 vv × 3 tiers | 0 out-of-range | PASS |
| `Strong’s` codes & `a/b/c` suffixes in notes | Match `Jer.xml` | 100% match across all 83 vv | PASS |
| `BDB` Roman-numeral homonyms (`BrownDriverBriggs.xml` + `LexicalIndex.xml`) | All cited homonyms (`I`/`II`/`III`) | All 24 lemma checks verified exact (`חָרַשׁ`, `מִדְבָּר`, `עָקֹב`, `עָזַב`, `מִקְוֶה`, `חַי`, `רָעָה`, `מַשָּׂא`, `חֹמֶר`, `עַיִן`, `מָחָה`, `בָּקַק`, `נָסַךְ`, `חָצֵר`, `צָלַל`, `כָּפַר`, `גּוּר`, `פָּתָה`, `בָּעַר`, `שָׂכַל`, `הָלַל`, `רָעַע`, `צֹהַר`, `נָכַר`, `זוּר`) | PASS |
| OT WLC corpus frequency / hapax / first-occurrence claims | Verify vs. `sources/morphhb/wlc/*.xml` | `H2788` `חֲרֵרִים` = 1× (`Jer.17.6`); `H1226` `בַּצֹּרֶת` = 2× (`Jer.14.1, 17.8`); `H1716` `דָגַר` = 2× (`Isa.34.15, Jer.17.11`); `H70` `אָבְנָיִם` = 2× (`Exod.1.16, Jer.18.3`); `H1228` `בַּקְבֻּק` = 3× (`1Kgs.14.3, Jer.19.1, 19.10`); first `H894` (`בָּבֶל`) & `H4428+H894` (`מֶלֶךְ־בָּבֶל`) in `JER` = `Jer.20.4`; `H4036` = 2× (`Jer.20.3`); `H6176` `עַרְעָר` = 2× (`Jer.17.6, 48.6`) | PASS |
| Swete LXX (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`) | Direct CSV verification | **`Jer.17:1–4` confirmed empty/absent**; all Greek readings/omissions/expansions cited across `17:5–20:18` verified exact | PASS |
| NT Citations (`sources/SR/SR.tsv`) | Exact Greek text match | `Rev 2:23` (`66002023`), `Rom 2:6` (`45002006`), `John 7:38` (`43007038`), `Rom 9:21` (`45009021`) all verified exact | PASS |
| Masoretic `petuchah` / `setumah` / `paseq` / WLC notes | Match `Jer.xml` | 3 errors found & fixed (below); all remaining markers (`17:4–20:18`, incl. `18:3` note `a`, `18:16` note `k`, `19:11` note `c`, `20:4` note `c`, `17:25` 2× *paseq*, `20:17` rafe) verified exact | FIXED (3/3) |

---

## 2. Surgical Edits Applied

| # | Ref | Field | Original (Erroneous) | Replacement (Source-Verified) | Source Basis |
|---:|---|---|---|---|---|
| 1 | **`JER 17:1`** | `exegetical_note` | `In MT (preceded by a Masoretic petuchah closing ch. 16),` | `In MT (preceded by a Masoretic setumah closing ch. 16),` | `Jer.xml` `Jer.16.21` ends with `<seg type="x-samekh">ס</seg>` (*setumah*), not `x-pe` (*petuchah*). |
| 2 | **`JER 17:5`** | `exegetical_note` | `(with a Masoretic paseq after the messenger formula)` | `(with a Masoretic paseq between כֹּה and אָמַר in the messenger formula)` | `Jer.xml` `Jer.17.5` places `x-paseq` **inside** the messenger formula: `כֹּה ׀ אָמַר יְהוָה`. |
| 3 | **`JER 19:5`** | `exegetical_note` | `paralleling 7:31 and 32:35 verbatim in its horrified triple repudiation of child sacrifice` | `expanding the double repudiation of 7:31 and 32:35 (both of which omit וְלֹא דִבַּרְתִּי, with 32:35 reading צִוִּיתִים) into a horrified triple denial of child sacrifice` | `Jer.xml`: `7:31` (`אֲשֶׁר לֹא צִוִּיתִי וְלֹא עָלְתָה עַל לִבִּי`) and `32:35` (`אֲשֶׁר לֹא צִוִּיתִים וְלֹא עָלְתָה עַל לִבִּי`) are **double** denials lacking `וְלֹא דִבַּרְתִּי`; `19:5` expands them into a **triple** denial. |

---

## 3. Notable Verified Cruces & Morphological Spot-Checks

- **`JER 17:4` `לָ֔ךְ`:** Automated OSHB tags `HR/Sp2fs`, while the note accurately explains its Masoretic function as pausal `2ms` alongside masculine `מִנַּחֲלָתְךָ` and `יָדָעְתָּ`.
- **`JER 17:8` `יָמִישׁ`:** Confirmed `HVqi3ms` (Qal) in `Jer.xml`; `Ketiv` `ירא` vs. `Qere` `יִרְאֶה` (`οὐ φοβηθήσεται` in Swete).
- **`JER 17:9` `עָקֹב` / `אָנֻשׁ`:** `עָקֹב I` (`H6121a`) vs. `עָקֹב II` (`H6121b` `steep/hilly`) confirmed in BDB; Swete `βαθεῖα … καὶ ἄνθρωπός ἐστιν` confirmed.
- **`JER 18:16` `Ketiv` `שרוקת` / `Qere` `שְׁרִיקוֹת`:** `Ketiv` `H8292` (`HNcfsc`, whistling in scorn / hissing) vs. `Qere` `H8322` (`HNcfpc`, plural construct before `עוֹלָם`) confirmed in `Jer.xml` & `HebrewStrong.xml`.
- **`JER 18:23` `אַל־תֶּמְחִי`:** Confirmed `HVhj2ms` (`Hiphil jussive 2ms`) in `Jer.xml` (cf. BDB `m.bl.aa` Hiphil `blot out, from the memory`, `Neh 13:14`).
- **`JER 19:2` `Ketiv` `החרסות` / `Qere` `הַחַרְסִית`:** Verified in `Jer.xml`; Swete `τὸ πολυάνδριον υἱῶν τῶν τέκνων αὐτῶν` and `πύλης τῆς θαρσείς` verified.
- **`JER 20:3` `מָגוֹר מִסָּבִיב`:** `H4036 = H4032 + H5439`; Swete `Μέτοικον` from `גּוּר I` (`sojourn`) vs. `גּוּר III` (`dread`) verified in BDB.
- **`JER 20:7` `פִּתִּיתַנִי … וָאֶפָּת`:** Confirmed `Piel` (`HVpp2ms/Sp1cs`) + `Niphal` (`HC/VNw1cs`) of `פָּתָה` `H6601b` (BDB `q.dz.ae`) vs. `H6601a` (`q.dz.aa` `be spacious`), Swete `Ἠπάτησάς με, Κύριε, καὶ ἠπατήθην`.
- **`JER 20:17` `וְרַחְמָ֖הֿ`:** Confirmed *rafe* (`U+05BF`) present in `Jer.xml`.
- **Cross-references spot-checked (all exact):** `Ezra 2:37–38`, `1 Chr 24:14`, `Neh 13:14`, `Deut 28:53, 55, 57`, `Deut 29:22`, `Exod 22:15`, `Isa 64:7`, `Jer 1:10`, `9:3`, `11:20`, `14:8`, `15:13–14, 18, 20`, `21:1`, `32:44`, `33:13`, `38:1`, `39:16`, `48:6`, `Ps 22:8`, `31:14`, `38:18`, `41:10`, `46:2`, `57:7`, `61:4`, `63:11`, `69:29`, `140:6`.

---

## 4. Post-Edit Verification Output

- **`pipeline/verify_major_prophets.py JER` (filtered to `ch 17–20`):**
  ```
  [ERR] JER 17: missing auditor_model
  [ERR] JER 18: missing auditor_model
  [ERR] JER 19: missing auditor_model
  [ERR] JER 20: missing auditor_model
  ```
  *(0 content/formatting errors, 0 warnings; only the 4 expected `missing auditor_model` notices.)*
- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` for `ch 17..20`:**
  ```
  ch 17: ([], []) auditor_model= ''
  ch 18: ([], []) auditor_model= ''
  ch 19: ([], []) auditor_model= ''
  ch 20: ([], []) auditor_model= ''
  ```
