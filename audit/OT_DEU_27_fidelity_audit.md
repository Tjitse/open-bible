# Pass 2A — Fidelity, Source-Text & Glossary Audit: Deuteronomy 27 (`DEU 27`)

- **Target:** `translations/ot/DEU/ch_27.json` (1 chapter, 26 verses, 326 WLC tokens, 15 WLC paragraph starts, 26/26 Swete LXX 1:1 aligned)
- **Source & Governance:** `data/ot/DEU/ch_27.json` (WLC/OSHB + Swete LXX), `CHARTER.md` v2.0 (§5 OT Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_27_34.md` (§§2.1, 2.4–2.5, 7.1, 8.1)
- **Pass Status:** **PASS** — `8` surgical field edits across `7` verses (`4` tier edits + `4` `exegetical_note` edits); `export_bible.audit_ot_chapter('DEU', 27)` = **`0 errors, 0 warnings`**; `auditor_model` left **`""`** (reserved for Pass 3).

---

## 1. Automated & Governance Gate Summary

| Gate | Expected (`brief_27_34.md` / `CHARTER.md`) | Verified Result | Status |
| :--- | :--- | :--- | :---: |
| `export_bible.audit_ot_chapter('DEU', 27)` | `0` errors, `0` warnings | **`0` errors, `0` warnings** | PASS |
| Verse / token count | `26` vv / `326` tokens | `26` vv / `326` tokens | PASS |
| `H3068` (`יהוה`) exact per-verse count | `10×` (`vv. 2, 3 [2×], 5, 6 [2×], 7, 9, 10, 15`) | `OAV=10 YHWH`, `OLV=10 Yahweh`, `ODV=10 Yahweh`, `0` all-caps `LORD` | PASS |
| `H3069` / `H3050` / `H136` / `H410` | `0×` | `0×` | PASS |
| `H430` (`אֱלֹהִים`) | `9×` (`God`) | `OAV=9`, `OLV=9`, `ODV=9` (`God`) | PASS |
| `Ketiv/Qere` pairs | `0` | `0` | PASS |
| Poetry lock | `0` poetic vv (`is_poetry: false`), `0` `\n` | `0` poetic vv, `0` `\n` | PASS |
| Single brackets `[...]` in `OLV` / `ODV` | `0` | `0` | PASS |
| ASCII quotes (`'`/`"`) & stray `*`/`_` | `0` across all tiers & `exegetical_note` | `0` | PASS |
| Balanced curly quotes (state-machine) | `100%` balanced across chapter | `OAV`/`OLV`/`ODV`: double `3/3`, single `24/24` (word-internal apostrophes excluded); `exegetical_note` balanced | PASS |
| `ODV` `\bshall\b` & contractions | `0` | `0` | PASS |
| Word-ratio bounds (`0.85–4.2`) | All 78 tier-verse ratios inside bounds | min **`1.14`** (`27:11` `OLV`, 8/7), max **`3.25`** (`27:7` `OAV`, 26/8) | PASS |
| `auditor_model` stamp | Left `""` at Pass 2A | `""` | PASS |
| Anti-forgery & lacuna exclusion | Zero forged/lacunose MSS | Zero hits for `F.154`, `APU 4`, `Charlesworth`, `4Q28/31/32/33/36/41/42/43/46/122`, `2Q10–12`, `5Q1`, `Nash` | PASS |

---

## 2. Key Cruces, Glossary & Manuscript-Bound Verification

1. **`27:4` — Mount Ebal vs. Mount Gerizim & Anti-Forgery Lock:**
   - All three tiers translate MT **`on Mount Ebal`** (`בְּהַר עֵיבָל`, confirmed by Swete LXX `B` `ἐν ὄρει Γαιβάλ` and Josh 8:30–32).
   - `exegetical_note` documents **SP `בהרגריזים`**, **Old Latin `Codex Lugdunensis` (`La¹⁰⁰`, 6th c. CE: `in monte Garzin`)**, and **Greek `P.Giss. 19` (5th/6th c. CE, Antinoopolis: `εν αργαριζιμ`)**, plus the Samaritan Decalogue addition after Exod 20:17 / Deut 5:21 and John 4:20.
   - Explicitly states no authentic Qumran manuscript preserves `27:4` (`4Q30` is lacunose across `27:3–23`); **zero** citation of forged `DSS F.154` / `APU 4`.
2. **`27:2–8` — Plastered Stones, Altar & Inclusio:**
   - `H7874` (`שִׂיד`/`שׂוּד`, `וְשַׂדְתָּ`): verified **2× OT** (`27:2, 4`); `H7875` (`שִׂיד` noun): verified **4× OT** (`DEU 27:2, 4; ISA 33:12; AMO 2:1`).
   - `27:5` `תָנִיף` (`H5130a`): rendered **`wield`** in `OAV`/`OLV` (overriding automated OSHB `besprinkle; myrrh`); `ODV` clear (`Do not use any iron tool`).
   - `27:7` `שְׁלָמִים` (`H8002`): verified **sole occurrence in `DEU`**; locked glossary renderings (`peace-offerings` / `peace offerings` / `fellowship offerings`).
   - `27:8` `בַּאֵר הֵיטֵב` (`H874`): verified **3× OT** (`DEU 1:5; 27:8; HAB 2:2`); structural inclusio with `1:5` noted.
   - `Sp2fs` mis-tags: verified **exactly 2×** in `ch_27.json` — `27:2#13` (`לָךְ`) and `27:3#28` (`לָךְ`), both translated accurately as pausal 2ms (`to you [sg.]` / `you`) and flagged in notes.
3. **`27:9–10` — Hapax & Covenant Inauguration:**
   - `27:9` `הַסְכֵּת` (`H5535`): verified **1× OT hapax**; rendered *Keep-silence* / *Keep silence* / *Be silent*.
   - `27:10` defective plural `מִצְוֺתָו` noted accurately alongside Swete LXX `πάσας`.
4. **`27:14–26` — Twelve Levitical Curses (`12× אָרַר` / `12× אָמֵן`):**
   - `27:14–15` `וְעָנוּ` (`H6030`): rendered **`declare [answer]`** / **`declare`** / **`proclaim`** (`v. 14`) and **`answer`** (`v. 15`), overriding automated OSHB `dwell`.
   - `27:15` `וּמַסֵּכָה` (`H4541a`): rendered **`cast-metal-image`** / **`cast metal image`** / **`cast metal image`**, overriding automated OSHB `woven stuff; web`. Swete LXX omission of `כָל` before `ὁ λαός` verified unique to `v. 15` across `vv. 15–26`.
   - `27:22` `אוֹ` (`H176`): overrides `desire`; Swete LXX aunt reading (`ἀδελφῆς πατρὸς ἢ μητρὸς αὐτοῦ`) verified and noted.
   - `27:23` `חֹתַנְתּוֹ` (`H2859`): verified **sole feminine Qal active participle in OT**; Swete LXX `νύμφης αὐτοῦ` and extra 13th curse (`ἀδελφῆς γυναικὸς αὐτοῦ`) verified and documented while primary tiers retain MT’s single curse.
   - `27:26` **`Gal 3:10` & LXX/SP `all`:** Primary tiers faithfully follow MT (no `all` before `the words of this law`). `exegetical_note` accurately documents SP `כל`, Swete LXX `πᾶς ἄνθρωπος ... ἐν πᾶσιν τοῖς λόγοις`, and Paul’s citation in `Gal 3:10`.
5. **Glossary Consistency (`22` active entries in `DEU 27`):**
   - All 22 matched Pentateuch glossary entries (`H3068`, `H430`, `H6213`, `H1129`, `H776`, `H5315`, `H1288`, `H8104`, `H779`, `H4941`, `H5930`, `H1616`, `H8451`, `H4687`, `H2706`, `H8085`, `H1697`, `H4196`, `H3548`, `H3881`, `H8002`, `H8441`) verified consistent across `OAV`, `OLV`, and `ODV`.
   - Automated OSHB gloss traps overridden throughout: `H5971` (`kinsman` → `people`, `16×`), `H6965` (`Leb Qamay` → `set up / uphold`, `3×`), `H5921` (`forasmuch as` → `on / upon`), `H3130`/`H1144`/`H1410`/`H1835` proper-name etymologies, `H5130`, `H4541`, `H6030`, `H176`.
6. **Verified DJD XIV & Papyrus Bounds (`brief_27_34.md` §8.1):**
   - `4QDeutᶜ` (`4Q30`, c. 150–100 BCE): cited **strictly** at `27:1–2` and `27:24–26` (explicitly marked lacunose across `27:3–23`).
   - `4QDeutᵏ²` (`4Q38a`, c. 30–1 BCE): cited **strictly** at `27:1`.
   - `P.Fouad 266b` (Rahlfs 848, Egypt, non-Qumran, c. 50 BCE): cited **strictly** at `27:2–3, 7, 10, 15`. (Confirmed via external check that `27:15` is attested with the square Hebrew Tetragrammaton.)

---

## 3. Itemized Surgical Edits Applied (`8` Field Edits Across `7` Verses)

| Verse | Field | Before | After | Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **`27:3`** | `exegetical_note` | `...(‘upon these stones’), softens purpose conjunction...` | `...(‘upon these stones’), shifts 2ms בְּעָבְרֶךָ and תָּבֹא to 2mp while adding τὸν Ἰορδάνην, softens purpose conjunction...` | Records two verified Swete LXX divergences present in `data/ot/DEU/ch_27.json` `lxx_text`. |
| **`27:4`** | `literary` | `...you shall set up these stones, concerning which I am commanding you today, on Mount Ebal, and you shall...` | `...you shall set up on Mount Ebal these stones that I am commanding you today, and you shall...` | Removes clunky commercial-echo phrasing (`concerning which`) and tightens clean-room literary cadence while keeping MT `on Mount Ebal`. |
| **`27:4`** | `exegetical_note` | `Note also the mid-verse number-shift from 2mp בְּעָבְרְכֶם/תָּקִימוּ back to 2ms וְשַׂדְתָּ...` | `Note also Swete LXX shifts 2mp אֶתְכֶם to 2ms σοι (οὓς ἐγὼ ἐντέλλομαί σοι σήμερον), while MT shifts mid-verse from 2mp בְּעָבְרְכֶם/תָּקִימוּ back to 2ms וְשַׂדְתָּ...` | Documents verified Swete LXX 2mp→2ms pronoun shift alongside MT’s mid-verse *Numeruswechsel*. |
| **`27:6`** | `exegetical_note` | `...(Exod 24:5). DOUBLE DIVINE NAME:` | `...(Exod 24:5). Swete LXX shifts MT’s construct מִזְבַּח יְהוָה אֱלֹהֶיךָ (‘the altar of Yahweh your God’) to dative θυσιαστήριον Κυρίῳ τῷ θεῷ σου (‘an altar to the Lord your God,’ matching v. 5) and adds the definite article τὰ before ὁλοκαυτώματα. DOUBLE DIVINE NAME:` | Records source-verified Swete LXX syntax shift and article addition. |
| **`27:8`** | `literary` | `And on those stones you shall write all the words of this law very plainly.”` | `And on the stones you shall write all the words of this law very plainly.”` | Aligns `OLV` with MT definite article `הָאֲבָנִים` (`the stones`, matching `OAV`). |
| **`27:13`** | `dynamic` | `And these tribes must stand on Mount Ebal to pronounce the curses: Reuben, Gad, Asher, Zebulun, Dan, and Naphtali.` | `And these tribes must stand on Mount Ebal for the curse: Reuben, Gad, Asher, Zebulun, Dan, and Naphtali.` | **Fidelity correction:** MT reads `עַל־הַקְּלָלָה` (*for the curse*); it is the Levites (`v. 14`) who pronounce the curses, not the six tribes on Mount Ebal. |
| **`27:15`** | `dynamic` | `...—something detestable to Yahweh, crafted by human hands—...` | `...—something detestable to Yahweh, made by a craftsman’s hands—...` | Preserves lexical specificity of `חָרָשׁ` (*craftsman/artisan*) rather than flattening to generic *human*. |
| **`27:26`** | `exegetical_note` | `...from 28:58, 61; 29:20; 30:10).` | `...from 28:58, 61; 29:20 [Eng. 29:21]; 30:10).` | Clarifies MT vs. English versification offset consistently with `27:20` (`23:1 [Eng. 22:30]`) and `27:21` (`Exod 22:18 [Eng. 22:19]`). |

---

## 4. Untouched Files & Scope Confirmation
- **Modified:** `translations/ot/DEU/ch_27.json` (only).
- **Created:** `exports/audit/OT_DEU_27_fidelity_audit.md`.
- **Untouched:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..26.json`, `data/ot/DEU/ch_27.json`, `data/ot/glossary_pentateuch.json`.
- **Ready for:** Pass 2B (Poetic Cadence, Clean-Room Originality & Blind Back-Translation Audit) and Pass 3 (`auditor_model` stamp).
