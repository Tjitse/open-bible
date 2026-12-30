# Pass 3 Two-Stage Blind Back-Translation & Final Sign-Off Report — 1 Samuel 17–19 (`1SA 17–19`)

- **Scope:** `1SA 17–19` (`3` chapters, **`112`** verses, **`1,741`** WLC/OSHB Hebrew tokens — David & Goliath, Jonathan’s Covenant, Saul’s Attacks)
- **Stage 1 Blind Scratch File:** `<local-path>` *(completed strictly from `verse`, `is_poetry`, `OLV`, and `ODV` prior to inspecting Hebrew WLC, `OAV`, `exegetical_note`, `brief_1SA.md`, `glossary_historical.json`, or Pass 2A/2B reports)*
- **Certified Files:** `translations/ot/1SA/ch_17.json`, `ch_18.json`, `ch_19.json`
- **Translator Model:** `"Gemini Neon (XHigh)"`
- **Final `auditor_model` Stamp (all 3 files):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Final Automated Gate (`export_bible.audit_ot_chapter`):** **`0 errors, 0 warnings`** on ALL 3 chapters (`ch_17`: `([], [])`, `ch_18`: `([], [])`, `ch_19`: `([], [])`)

---

## 1. Quantitative & Hard-Lock Certification Matrix

| Chapter | Verses | WLC Tokens | `H3068` (`src / OAV / OLV / ODV`) | `LORD` | Poetry Lock | K/Q (`v / p`) | Shorter-OG Unbracketed | Word Ratios (`min – max`) | Curly Balance | Gate |
|---:|---:|---:|---:|---:|---|---:|---:|---|---|---|
| `17` | 58 | 914 | `6 / 6 / 6 / 6` | `0` | `0` (`0` `\n`) | `2 / 2` (`7, 23`) | `26` | `1.00` (`17:13 ODV`) – `3.36` (`17:35 ODV`) | PASS (3/3 tiers) | **`0 / 0`** |
| `18` | 30 | 432 | `4 / 4 / 4 / 4` | `0` | **`1` (`18:7`, exact `3/3/3` lines)** | `4 / 4` (`1, 6, 7, 9`) | `11` | `1.00` (`18:29 OLV`) – `2.71` (`18:3 ODV`) | PASS (3/3 tiers) | **`0 / 0`** |
| `19` | 24 | 395 | `3 / 3 / 3 / 3` | `0` | `0` (`19:24` strictly prose, `0` `\n`) | `4 / 5` (`18, 19, 22, 23 [2×]`) | `0` | `1.18` (`19:1 ODV`) – `2.70` (`19:6 OAV`) | PASS (3/3 tiers) | **`0 / 0`** |
| **Total** | **112** | **1,741** | **`13 / 13 / 13 / 13`** | **`0`** | **`1` (`18:7`, `3/3/3` lines)** | **`10 / 11`** | **`37`** | **`1.00 – 3.36`** | **100% Balanced** | **PASS (`0 / 0`)** |

### Charter v2.0 & Pass 2A/2B Lock Checklist

| Check | Status | Verification Details |
|---|---|---|
| **Divine Name Lock (`H3068`)** | PASS | Exact **`13/13/13`** (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` all-caps `LORD`). |
| **`17:45` Compound Epithet** | PASS | `יְהוָה צְבָאוֹת` locked as `YHWH of Hosts` (`OAV`) / `Yahweh of Hosts` (`OLV`/`ODV`). |
| **`17:4` Goliath’s Height** | PASS | MT *six cubits and a span* preserved in all 3 tiers (`4QSamᵃ`, Swete LXX `B`, and Josephus cited in `exegetical_note`). |
| **`17:28` `HTa` Override** | PASS | `anger` preserved in all 3 tiers (`H639`, overriding OSHB `HTa` mis-tag). |
| **Poetry Lock (`18:7` only)** | PASS | `18:7`: `is_poetry: true`, exact **`3/3/3`** lines (`OAV = OLV = ODV`). `19:24` and all other `111` verses strictly `is_poetry: false` with `0` `\n`. |
| ***Ketiv/Qere* Lock (`10` vv / `11` pairs)** | PASS | All `10` verses (`17:7, 23; 18:1, 6, 7, 9; 19:18, 19, 22, 23 [2×]`) follow *Qere* in main tiers and explicitly document both `Ketiv` and `Qere` in `exegetical_note`. |
| **Shorter-OG Missing-LXX Verses (`37`)** | PASS | All `37` MT-plus verses (`17:12–31, 41, 50, 55–58`; `18:1–5, 10–11, 17–19, 30`) remain unbracketed in `OLV`/`ODV`. |
| **Hygiene & Register** | PASS | `0` straight ASCII quotes (`'`/`"`); `100%` balanced curly quotes (`export_bible.check_curly_balance`); `0` single `[...]` in `OLV`/`ODV`; `0` stray `*`/`_` in notes; `0` `shall` in `OLV`/`ODV`; `0` contractions in `OLV`/`ODV`. |
| **Exact `auditor_model` Stamp** | PASS | Stamped verbatim across `ch_17.json`, `ch_18.json`, and `ch_19.json`. |

---

## 2. Stage 1 Blind Flags Reconciled — Itemized Surgical Fixes Applied (`10` edits)

Stage 1 blindly reconstructed all `112` verses from `OLV` and `ODV` alone, then Stage 2 reconciled every blind flag against WLC Hebrew, `OAV`, `exegetical_note`, `brief_1SA.md`, and Pass 2A/2B locks. Only genuine, source-verified defects revealed by the blind read were edited:

| # | File | Ref | Field | Blind Flag & Source Verification | Before | After |
|---:|---|---|---|---|---|---|
| 1 | `ch_17.json` | `17:24` | `dynamic` | Blind read caught `backed away` weakening Hebrew `וַיָּנֻסוּ מִפָּנָיו` (*nûs*, H5127, *fled before him*; compare `17:51; 19:8`). | `Whenever the Israelite soldiers caught sight of him, they backed away in sheer terror.` | `Whenever the Israelite soldiers caught sight of him, they fled from him in sheer terror.` |
| 2 | `ch_17.json` | `17:28` | `dynamic` | Blind read caught `reckless` softening/shifting `רֹעַ לְבָבֶךָ` (*rōaʿ*, H7455, *malice/wickedness of your heart*), blunting the irony with `16:7`. Preserves `anger` lock. | `I know how arrogant and reckless your heart is—you only came down here to watch the fighting!` | `I know how arrogant and malicious your heart is—you only came down here to watch the fighting!` |
| 3 | `ch_17.json` | `17:38` | `dynamic` | Blind read flagged unliteral/redundant `royal armor … heavy coat of mail` for `מַדָּיו` (*battle tunic*), clashing with `17:39 ODV` (`the tunic`). | `his own royal armor, placing a bronze helmet on his head and strapping a heavy coat of mail onto him.` | `his own battle tunic, placing a bronze helmet on his head and strapping a coat of mail onto him.` |
| 4 | `ch_17.json` | `17:42` | `literary` | Blind read caught `OLV` inversion for `נַעַר` (`boy` here vs. `youth` in `17:33, 55, 58` and `OAV`). | `because he was only a boy, ruddy and handsome in appearance.` | `because he was only a youth, ruddy and handsome in appearance.` |
| 5 | `ch_17.json` | `17:46` | `literary` | Blind read caught redundant English `every land on earth` for `כָּל־הָאָרֶץ` (*all the earth*). | `Then every land on earth will recognize that Israel has a God,` | `Then the whole earth will recognize that Israel has a God,` |
| 6 | `ch_17.json` | `17:47` | `literary` | Blind read caught false military-`host` echo (`ṣābāʾ`) for `הַקָּהָל` (*qāhāl*, H6951, *assembly*, echoing `OAV`/`ODV` and locked note). | `and all this assembled host will learn that Yahweh does not rescue through sword or spear; for the war belongs to Yahweh, and he will surrender you all into our hand.”` | `and all this assembly will learn that Yahweh does not rescue through sword or spear; for the war belongs to Yahweh, and he will surrender you all into our hand.”` |
| 7 | `ch_17.json` | `17:51` | `dynamic` | Blind read caught jarring repetition of `killed him` right after `17:50` (`killing him`); Polel `וַיְמֹתְתֵהוּ` denotes finishing off / dispatching (cf. `OLV` `finished him off`). | `With it he killed him and severed his head.` | `With it he dispatched him and severed his head.` |
| 8 | `ch_17.json` | `17:54` | `literary` | Blind read caught unliteral `the giant’s` (Hebrew never calls Goliath a *giant*) and overly narrow `armor` for `כֵּלָיו` (*weapons/gear*, including the sword of `21:10`!). | `and he put the giant’s armor in his own tent.` | `and he put Goliath’s weapons in his own tent.` |
| 9 | `ch_18.json` | `18:10` | `literary` | Blind read caught unmarked harmonization `the lyre` from ch. 16 (`מְנַגֵּן בְּיָדוֹ` simply means *playing music with his hand*; matches `19:9 OLV` & `18:10 OAV`). | `while David was playing the lyre with his hand, just as he did day by day.` | `while David was playing music with his hand, just as he did day by day.` |
| 10 | `ch_19.json` | `19:15` | `dynamic` | Blind read caught awkward/ambiguous reflexive placement `to check on David himself` for `לִרְאוֹת אֶת־דָּוִד` (*to see David [with their own eyes]*, contrasting Michal’s report in v. 14). | `to check on David himself, commanding,` | `to see David with their own eyes, commanding,` |

---

## 3. Notable Stage 1 Flags Verified Accurate & Left Untouched

- **`17:4` (`camps` vs. `ranks`):** MT reads plural `מַחֲנוֹת` (`camps`); `OLV` preserves plural *camps* accurately.
- **`17:12` (`bāʾ bāʾănāšîm`):** `OLV` preserves *among his contemporaries*; `ODV` idiomatically renders *well along in years*.
- **`17:19` (`they` in `OLV`):** Faithfully renders MT `וְהֵמָּה` while `ODV` clarifies *David’s brothers*.
- **`17:52` (`dead and wounded`):** Pass 2B verified rendering of `חַלְלֵי` (*mortally wounded / dead*).
- **`17:56` (`Find out for yourself`):** Reflects emphatic MT pronoun `אַתָּה` (`שְׁאַל אַתָּה`).
- **`18:4` (`royal robe`), `18:27` (`double price`), `19:24` (`royal robes`):** Accurate contextual dynamic renderings in `ODV` (`OLV` stays literal *the robe* at `18:4`).
- **`18:5, 14, 15, 30` (`שָׂכַל` doublet):** Accurately reflects the locked semantic range combining *act wisely* and *succeed/prosper*.
- **`18:6` (`musical instruments`):** Honest generalization for uncertain hapax musical sense of `שָׁלִשִׁים`.
- **`18:7` (Poetic victory refrain):** Exact `3/3/3` lines verified intact and fresh.
- **`18:10` (`from God`) vs. `19:9` (`from Yahweh`):** Exact MT theological contrast preserved across all 3 tiers (`[from]` bracketed in `OAV` per Pass 2A).
- **`19:6` (`By the living Yahweh, he will certainly not be put to death`):** Pass 2B verified clean-room rendering eliminating `shall` and the 10-word verbatim echo.
- **`19:13, 16` (`pillow` / `cushion of goat’s hair`):** Matches documented range of `כְּבִיר הָעִזִּים` (occurring `2×` in MT, verified Pass 2A).
- **`19:24` (Proverb):** Strictly prose (`is_poetry: false`, `0` `\n`), harmonized with `1SA 10:11–12` per Pass 2B.

---

## 4. Final Certification

- **All `112` verses across `1SA 17–19` passed Stage 1 blind back-translation, Stage 2 WLC reconciliation, and full automated Charter v2.0 verification.**
- **`10` surgical field edits applied (`8` in `ch_17`, `1` in `ch_18`, `1` in `ch_19`).**
- **`auditor_model` stamped identically across `ch_17.json`–`ch_19.json`.**
- **`export_bible.audit_ot_chapter` returns `0 errors, 0 warnings` on ALL 3 chapters.**

**Pass 3 Status: CERTIFIED & SIGNED OFF.**
