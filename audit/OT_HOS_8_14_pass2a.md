# Pass 2A Fidelity Audit Report — Hosea (`HOS`) Chapters 8–14

**Auditor Role:** Pass 2A Fidelity Auditor (final audit track completing Hosea)  
**Scope:** `HOS 8:1–14:10` (`7` chapters, `97` verses, `1,180` WLC/OSHB tokens)  
**`auditor_model`:** Left `""` across all 7 JSON files for Pass 3  
**Base & Secondary Witnesses:** WLC/OSHB MT + BDB + Swete `LXX-B` (`sources/LXX-Swete-1930/` CSV used directly for `ch_12`: `Hos.11:12`, `Hos.12:1–14`)  
**Automated Gate (`export_bible.audit_ot_chapter`):** **`([], [])`** for all 7 chapters (`ch_08`–`ch_14`)

---

## 1. Hard-Lock & Structural Verification

| Check | Requirement | Verified Result | Status |
|---|---|---|---:|
| Verse count | `97` vv (`8:1–14:10`) | `14+17+15+11+15+15+10 = 97` vv | PASS |
| `H3068` (`יהוה`) | `21` in ch 8–14 (`46` total `HOS`) | `2+5+2+2+5+2+3 = 21` (`46` total); `OAV` = `21 YHWH`, `OLV` = `21 Yahweh`, `ODV` = `21` H3068 `Yahweh` (+3 idiomatic antecedent clarifications in `ODV` at `9:9`, `10:2`, `12:15` where Hebrew has implicit 3ms subject) | PASS |
| All-caps `LORD` | `0` in main tiers | `0` across all 3 tiers | PASS |
| `HOS 13:14` (`2× H7585`) | `Sheol` across all 3 tiers; no *hell*/*grave* | `2× Sheol` in `OAV`, `OLV`, `ODV`; `0` *hell*/*grave*; `אֱהִי` (`H165`) properly rendered `"Where?"` | PASS |
| K/Q (`3` vv / `4` pairs) | Follow *Qere* in tiers; note *Ketiv* | `8:12` (`אכתוב`/`אֶכְתָּב`, `רבו`/`רֻבֵּי`), `9:16` (`בלי`/`בַל`), `10:10` (`עינתם`/`עוֹנֹתָם`) — all follow *Qere* with transparent *Ketiv* notes | PASS |
| Poetry & `\n` parity | `97/97` `is_poetry: true`; exact `\n` parity | `97/97` `is_poetry: true`; `0` line-break mismatches across `OAV`/`OLV`/`ODV` | PASS |
| Key theological locks | `11:1`, `11:8–9`, `12:1–15`, `13:14`, `14:3`, `14:10` | `11:1` locks `"out of Egypt I called my son"` in all 3 tiers; `11:8–9` preserves parental reversal & `בְּעִיר` crux; `12:1–15` mapped cleanly to EV `11:12–12:14` & Swete `11:12, 12:1–14`; `14:3` follows MT `פָרִים שְׂפָתֵינוּ` and notes LXX `καρπὸν χειλέων ἡμῶν` (`Heb 13:15`); `14:10` wisdom epilogue poetic | PASS |
| Swete `LXX-B` Greek quotes | 100% verbatim vs CSV (`ch 12`) / JSON (`ch 8–11, 13–14`) | `157/157` verified after fixing 1 missing `δὲ` in `HOS 12:6` (`146` exact single-verse, `2` cross-verse `Hos.8:3`/`11:1`, `3` ellipsis, `6` standard acute-for-grave lexical citations) | PASS |
| Hapax & frequency claims | Programmatic check vs WLC `data/ot/` | All 8 hapax claims (`H7616`, `H1890`, `H6784`, `H5932`, `H8637`, `H7578`, `H8514`, `H5164`), `H4895` (`2×`), `H3649` (`3×`), `H6666`/`H6635`/`H136` (`HOS=1`), `H7725` (`HOS=22`), `H6975+H1863` (`Gen 3:18; Hos 10:8`), `H5002` (`4×` in `HOS`) verified | PASS |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language | `0` ASCII quotes; `0` chapter-level curly quote imbalances (`14:3–4` is a balanced multi-verse quote); `0` forbidden tokens, contractions, brackets in `OLV`/`ODV`, doubled words, stray markdown, or internal meta-language | PASS |

---

## 2. Itemized Surgical Edits Applied (`5` fixes across `4` files)

1. **`HOS 8:13` (`ch_08.json`, `exegetical_note`):** Tightened overstatement `"recurs verbatim in 9:9"` → `"recurs almost verbatim in 9:9 (with plene vowels and without prefixed וְ-)"`, since WLC `8:13` reads `יִזְכֹּר עֲוֺנָם וְיִפְקֹד חַטֹּאותָם` while `9:9` reads `יִזְכּוֹר עֲוֺנָם יִפְקוֹד חַטֹּאותָם`.
2. **`HOS 9:7` (`ch_09.json`, `exegetical_note`):** Fixed cross-reference `"Mic 7:4"` attached to `יְמֵי הַשִׁלֻּם` (`H7966`). WLC confirms `H7966` (`בַּשִׁלּוּם`) occurs at **`Mic 7:3`**, while **`Mic 7:4`** contains `פְּקֻדָּתְךָ` (`H6486`). Updated note to cite `Mic 7:4` with `הַפְּקֻדָּה` and `Isa 34:8; Mic 7:3` with `הַשִׁלֻּם`.
3. **`HOS 9:9` (`ch_09.json`, `exegetical_note`):** Tightened `"repeats verbatim the judgment refrain of 8:13"` → `"repeats almost verbatim the judgment refrain of 8:13 (יִזְכּוֹר עֲוֺנָם יִפְקוֹד חַטֹּאותָם, with plene spelling and asyndetic second verb)"`.
4. **`HOS 12:6` (`ch_12.json`, `exegetical_note`):** Restored omitted Greek conjunction **`δὲ`** in Swete `LXX-B Hos. 12:5` quote (`ὁ κύριος...` → `ὁ δὲ κύριος ὁ θεὸς ὁ παντοκράτωρ ἔσται μνημόσυνον αὐτοῦ`, matching `01-Swete_word_with_punctuations.csv` verbatim).
5. **`HOS 14:9` (`ch_14.json`, `exegetical_note`):** Corrected factual cross-reference claiming `רַעֲנָן` (`H7488`) / `"under every green tree"` appears in `Hos 4:13`. WLC confirms `Hos 4:13` reads `תַּחַת אַלּוֹן וְלִבְנֶה וְאֵלָה` (0× `H7488`). Updated to: `"reclaiming the adjective רַעֲנָן from the pagan fertility formula ‘under every green tree’ in Deut 12:2; 1 Kgs 14:23; 2 Kgs 16:4; Jer 2:20; 3:6, echoing the sacred tree shrines of Hos 4:13!"`.

---

## 3. Residual Observations (No Edit Required)

- **`ODV` antecedent clarification:** `HOS 9:9`, `10:2`, and `12:15` contain `Yahweh` in `ODV` where MT uses an implicit 3ms subject or pronoun (`הוּא`) / `אֲדֹנָיו` (`H136`). `OAV` and `OLV` strictly match MT `H3068` (`21/21`). Retaining `Yahweh` in `ODV` aids contemporary clarity without violating `export_bible` or Charter Section 5.1.
- **`HOS 10:10` OSHB tag note:** WLC/OSHB oddly attaches `H5868` (`עֲיָם`) to Qere `עוֹנֹתָם`; the `exegetical_note` properly glosses Qere `עוֹנֹתָם` as plural of `עָוֺן` (`H5771`) backed by Swete `Hos. 10:10` `ἐν ταῖς δυσὶν ἀδικίαις αὐτῶν`.
- **`HOS 12:15` `H136` tagging:** OSHB tags `אֲדֹנָיו` as `H136` (plural-of-majesty form with 3ms suffix), consistent with the brief and note stating it is Hosea's sole `H136`.
- **`ch_08`–`ch_14` `auditor_model`:** Confirmed `""` across all 7 chapters, ready for Pass 3.

---

## 4. Final Verification

- `export_bible.audit_ot_chapter("HOS", ch, src, tr)` for `ch` in `8..14`: **all `([], [])`**.
- `HOS 8–14` Pass 2A status: **PASS — Ready for Pass 3 Final Sign-Off**.
