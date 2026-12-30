# Pass 2A Fidelity Audit — Isaiah (`ISA`) 45–49 (`B10`)

> **Scope:** `ISA 45–49` (Cyrus Oracle, Babylon’s Fall & Second Servant Song) — `5` chapters, `101` verses (`25 + 13 + 15 + 22 + 26`).  
> **Sources Verified:** `sources/morphhb/wlc/Isa.xml` (and full WLC OT corpus for frequency/hapax counts), `sources/HebrewLexicon/BrownDriverBriggs.xml`, `sources/HebrewLexicon/HebrewStrong.xml`, `sources/HebrewLexicon/LexicalIndex.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv`, `sources/SR/SR.tsv`, `data/ot/ISA/brief_ISA.md`, and `data/ot/glossary_major_prophets.json`.  
> **Governance:** `CHARTER.md` v2.0. **`auditor_model` intentionally left `""` across all 5 files** (stamped in Pass 3).

---

## 1. Summary Verdict & Applied Surgical Edits (`7` edits across `4` chapters)

The Pass 1 translation of `ISA 45–49` exhibits exceptionally strong Hebrew morphological fidelity, poetic lineation, clean-room originality, and Greek quotation accuracy. Adversarial Pass 2A auditing uncovered **7 genuine, source-verified surgical fixes** (`4` BDB homonym/Roman-numeral corrections, `1` creation-participle arithmetic error, `1` `1QIsaᵃ` paleographic precision fix, and `1` singular/plural MT fidelity alignment in `OLV`):

| # | File / Ref | Field | Before | After | Source Basis |
|---:|---|---|---|---|---|
| 1 | `ch_45.json` (`45:2`) | `exegetical_note` | `attested in 1QIsaᵃ as והדורים and rendered ὄρη ‘mountains’ in Swete LXX καὶ ὄρη ὁμαλιῶ` | `written והדורים in 1QIsaᵃ—paleographically close to והררים ‘mountains’ via ד/ר interchange; compare Swete LXX καὶ ὄρη ὁμαλιῶ ‘and I will level mountains’` | Clarifies that `והדורים` matches MT graphically while `ד`/`ר` similarity connects it to `והררים` (*mountains*) / Swete `ὄρη` (keeps `1QIsaᵃ` strictly bounded to `45:2`). |
| 2 | `ch_45.json` (`45:7`) | `exegetical_note` | `framed by four creation participles—יוֹצֵר (… H3335), בּוֹרֵא (… H1254 ×2), and עֹשֶׂה (… H6213 ×2)—plus H3068.` | `framed by five creation participles from three verbs—יוֹצֵר (… H3335), בּוֹרֵא (… H1254 ×2), and עֹשֶׂה (… H6213 ×2)—plus H3068.` | Arithmetic fix: `1 + 2 + 2 = 5` participle tokens in `Isa.xml`, not `4`. |
| 3 | `ch_45.json` (`45:16`) | `exegetical_note` | `צִיר III H6736 ‘image / form’` | `צִיר I H6736 ‘image / form’` | `BrownDriverBriggs.xml` (`r.bm.ac`, `mod="I"`): `צִיר I` = *image* (`II` = *envoy*, `III` = *pivot/hinge*, `IV` = *pang*). |
| 4 | `ch_46.json` (`46:5`) | `exegetical_note` | `מָשַׁל III H4911, ‘compare / liken’` | `מָשַׁל I H4911, ‘compare / liken’` | `BrownDriverBriggs.xml` (`m.dv.aa`, `mod="I"`): `מָשַׁל I` = *represent, be like* (`II` = *use a proverb*, `III` = *rule, have dominion*). |
| 5 | `ch_48.json` (`48:5`) | `exegetical_note` | `נֶסֶךְ II H5262, here clearly ‘molten image’ alongside פֶּסֶל rather than ‘drink offering’` | `נֶסֶךְ H5262, sense 2 in BDB ‘molten image’ alongside פֶּסֶל rather than ‘drink offering’` | `BrownDriverBriggs.xml` (`n.du.ab`): single noun entry `נֶסֶךְ` with no Roman numeral (sense 1 = *drink-offering*, sense 2 = *molten images*). |
| 6 | `ch_49.json` (`49:7`) | `literary` | `abhorred by the nations,` | `abhorred by the nation,` | `Isa.xml` `גּוֹי` (`1471 a:HNcmsa`) is grammatically singular; `OAV` has `a nation`, `ODV` retains collective plural `the nations` (matching Swete `ὑπὸ τῶν ἐθνῶν`) documented in `exegetical_note`. |
| 7 | `ch_49.json` (`49:19`) | `exegetical_note` | `תֵּצְרִי, יָצַר II H3334 ‘be narrow / constricted’` | `תֵּצְרִי, יָצַר H3334, filed under צָרַר I in BDB ‘be narrow / cramped / constricted’` | `BrownDriverBriggs.xml` (`r.dz.aa`): `H3334` is filed under `צָרַר I` (by-form `יָצַר`); `יָצַר` (`j.cv.aa`, *form/fashion*) has no `I`/`II` split in BDB. |

---

## 2. Divine Name & Locked Title Parity (`Isa.xml` vs. JSON)

| Chapter | `H3068` | `H3069` | `H3050` | `H136` (total / standalone) | `H430` | `H7585` | `OAV` (`YHWH`) | `OLV` (`Yahweh`) | `ODV` (`Yahweh`) | All-Caps `LORD` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 45 | 16 | 0 | 0 | 0 / 0 | 6 | 0 | 16 | 16 | 16 | 0 |
| 46 | 0 | 0 | 0 | 0 / 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 47 | 1 | 0 | 0 | 0 / 0 | 0 | 0 | 1 | 1 | 1 | 0 |
| 48 | 7 | 1 (`48:16`) | 0 | 1 / 0 | 3 | 0 | 8 | 8 | 8 | 0 |
| 49 | 13 | 1 (`49:22`) | 0 | 2 / 1 (`49:14`) | 2 | 0 | 14 | 14 | 14 | 0 |
| **Total** | **37** | **2** | **0** | **3 / 1** | **12** | **0** | **39** | **39** | **39** | **0** |

- **Compound `אֲדֹנָי יְהוִה` (`H136+H3069`):** Verified as Isaiah’s **#14** (`48:16`) and **#15** (`49:22`) occurrences (`Lord YHWH` / `the Lord Yahweh` / `Sovereign Yahweh`).
- **Standalone `H136`:** `49:14` (`וַאדֹנָי`) — rendered `Lord` across all three tiers; sole non-compound occurrence in `ISA 45–49`.
- **`יְהוָה צְבָאוֹת` (`H3068+H6635`):** Verified `3/3` — `45:13`, `47:4`, `48:2` (`YHWH of hosts` / `Yahweh of hosts` / `Yahweh of armies`).
- **`קְדוֹשׁ יִשְׂרָאֵל` (`H6918+H3478`):** Verified `4/4` — `45:11`, `47:4`, `48:17`, `49:7` (`Holy-One of Israel` / `Holy One of Israel`).

---

## 3. Masoretic *Ketiv/Qere* Verification (`6/6` Exact)

| Ref | Ketiv (`Isa.xml` `catchWord`) | Qere (`Isa.xml` `x-qere`) | Primary Tiers | `exegetical_note` |
|---|---|---|---|---|
| `45:2` | `אושר` | `אֲיַשֵּׁר` (`HVpi1cs`) | Follow Qere | Verbatim K/Q documented |
| `46:11` | `עצתו` | `עֲצָתִי` (`HNcfsc/Sp1cs`) | Follow Qere | Verbatim K/Q documented |
| `47:13` | `הברו` | `הֹבְרֵי` (`HVqrmpc`) | Follow Qere | Verbatim K/Q documented |
| `49:5` | `לא` | `ל֣וֹ` (`HR/Sp3ms`) | Follow Qere | Verbatim K/Q documented |
| `49:6` | `ונצירי` | `וּנְצוּרֵי` (`HC/Vqsmpc`) | Follow Qere | Verbatim K/Q documented |
| `49:13` | `יפצחו` | `וּפִצְחוּ` (`HC/Vqv2mp`) | Follow Qere | Verbatim K/Q documented |

---

## 4. Swete LXX CSV (`01-Swete_word_with_punctuations.csv`) & `SR.tsv` Verification

- **Coverage:** `101/101` Swete Isaiah 45–49 verses loaded and checked against every Greek quotation in `exegetical_note`.
- **OXIA / Stray Punctuation:** `0` bare OXIA characters (`U+1F71..U+1F7D`), `0` stray `.` after `;` or `·`.
- **Verbatim Status of All NT Citations (`SR.tsv`):**
  - `45:9` (`Rom 9:20`), `45:14` (`1 Cor 14:25`), `45:23` (`Rom 14:11`, `Phil 2:10–11`), `47:8` (`Rev 18:7`), `47:9` (`Rev 18:8`), `48:12` (`Rev 1:17, 2:8, 22:13`), `49:1` (`Gal 1:15`), `49:2` (`Heb 4:12`, `Rev 1:16`), `49:6` (`Acts 13:47`, `Luke 2:32`), `49:8` (`2 Cor 6:2`), `49:10` (`Rev 7:16–17`) — **ALL `15/15` verified verbatim** (non-lexical diffs restricted strictly to `SR.tsv` nomina sacra markers `˚` and citation acute vs. in-clause grave `Θεός`/`Θεὸς`, `Χριστός`/`Χριστὸς`).
- **Verbatim Status of Swete LXX Quotes:**
  - All Swete quotations across `45:1–49:24` **verified verbatim**; minor parser flags were strictly non-lexical:
    - `45:1`: `τῷ ⸂⸆⸃ χριστῷ μου Κύρῳ` (Swete critical bracket markers between `τῷ` and `χριστῷ`).
    - `45:9`: `μὴ ἀποκριθήσεται τὸ πλάσμα πρὸς τὸν πλάσαντα αὐτό;` correctly cited as **`v. 10`** (matches Swete `Isa 45:10` verbatim).
    - `45:14` (`ὑψηλοί`/`ὑψηλοὶ`), `46:10` (`βουλή`/`βουλὴ`), `46:11` (`πετεινόν`/`πετεινὸν`), `48:4` (`σκληρός`/`σκληρὸς`), `48:5` (`τὰ`/`Τὰ`, `χωνευτά`/`χωνευτὰ`), `49:6` (`Ἰσραήλ`/`Ἰσραὴλ`), `49:16` (`ἐζωγράφηκα`/`ἐζωγράφηκά σου`): standard citation-form accent/capitalization.
  - `45:23`: Confirmed Codex Alexandrinus reading `ἐξομολογήσεται`.

---

## 5. Frequencies, Hapax Legomena, BDB Homonyms & `1QIsaᵃ` Bounds

- **All OT frequency/hapax claims verified programmatically against `sources/morphhb/wlc/*.xml`:**
  - `45:16` `צִיר I` (`H6736`): `2×` OT (`Isa 45:16`, `Ps 49:15 [EV 49:14]`) — exact.
  - `46:1` `קֹרֵס` (`H7164`): `2×` OT (`Isa 46:1–2`) — exact.
  - `46:6` `סָגַד` (`H5456`): `6` tokens in Hebrew (`Isa 44:15, 17, 19; 46:6`; Aramaic `H5457` `12×` in `Dan`) — exact.
  - `46:8` `הִתְאֹשָׁשׁוּ` (`H377`): `1×` OT — verified hapax.
  - `46:9` `H430`: `1×` in `ch 46` — exact.
  - `47:2` `שֹׁבֶל` (`H7640`): `1×` OT — verified hapax.
  - `47:4` `H3068`: `1×` in `ch 47` — exact.
  - `47:8` `עֲדִינָה` (`H5719`): `1×` OT — verified hapax.
  - `47:9` `אַלְמֹן` (`H489`): `1×` OT — verified hapax.
  - `47:11` `הֹוָה` (`H1943`): `3×` OT (`Isa 47:11` 1×, `Ezek 7:26` 2×) — exact.
  - `47:13` `הָבַר` (`H1895`): `1` verse OT (`Isa 47:13` K/Q) — verified hapax.
  - `48:9` `חָטַם` (`H2413`): `1×` OT — verified hapax.
  - `48:19` `מֵעָה` (`H4579`): `1×` OT — verified hapax.
  - `49:19` `הֲרִיסוּת` (`H2035`): `1×` OT — verified hapax.
  - *(Note: `49:20` `שִׁכֻּלִים` `H7923` is also `1×` OT, `Isa 49:20`; `49:12` `סִינִים` `H5515` is `1×` OT.)*
- **Verified Roman-numeral homonyms kept intact:** `49:3` `פָּאַר I` (`H6286`, `q.ac.aa`), `48:15` `צָלַח II` (`H6743`, `r.by.aa`).
- **Four incorrect/imprecise BDB homonym labels corrected:** `45:16` (`צִיר I`), `46:5` (`מָשַׁל I`), `48:5` (`נֶסֶךְ`, sense 2), `49:19` (`יָצַר`, under `צָרַר I`).
- **`1QIsaᵃ` scroll bounds:** Strictly bounded to `45:2` and `49:12` per `brief_ISA.md` (`0` out-of-bounds DSS citations).
- **Theological cruces verified:** `45:1` Cyrus *anointed one* (`מָשִׁיחַ`), `45:7` `בּוֹרֵא רָע` (*creating calamity* paired with `שָׁלוֹם`, dualism polemic), `48:16` (`אֲדֹנָי יְהוִה שְׁלָחַנִי וְרוּחוֹ`), `49:5` (`לא`/`לוֹ` K/Q).
- **EV cross-references spot-checked:** `Ps 49:15 [EV 49:14]`, `Jer 9:23 [EV 9:24]`, `Ps 76:6 [EV 76:5]`, `Ps 68:27 [EV 68:26]`, `Hos 12:4 [EV 12:3]`, `Gen 32:13 [EV 32:12]`, `Isa 9:19 [EV 9:20]`, `Ezek 7:26`, `Deut 28:56` — all confirmed.

---

## 6. Hard Locks, Hygiene & Post-Edit Validation

- **Hard Locks & Hygiene:** `101/101` poetic (`is_poetry: true`, `>= 2` lines, exact `\n` parity across `OAV`/`OLV`/`ODV`); `0` straight ASCII quotes; balanced curly quotes across all 5 chapters; `0` `LORD`/`behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` meta-language in translation tiers; `0` ASCII `->`; word ratios inside `[0.85, 4.20]`.
- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch 45`: `([], [])` (`auditor_model: ""`)
  - `ch 46`: `([], [])` (`auditor_model: ""`)
  - `ch 47`: `([], [])` (`auditor_model: ""`)
  - `ch 48`: `([], [])` (`auditor_model: ""`)
  - `ch 49`: `([], [])` (`auditor_model: ""`)
- **`verify_major_prophets.py ISA` (filtered to `ISA 45–49`):** `0` warnings and `0` non-auditor issues (only the `5` expected `[ERR] ISA 45..49: missing auditor_model` notices).

*Pass 2A Fidelity Audit complete — ready for Pass 2B / Pass 3.*
