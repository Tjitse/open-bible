# Pass 2A Fidelity & Lexical Audit Report — Deuteronomy 24–26 (`DEU 24–26`, 60 Verses)

- **Role:** Pass 2A Fidelity & Lexical Auditor
- **Scope:** `translations/ot/DEU/ch_24.json` (22 vv), `ch_25.json` (19 vv), `ch_26.json` (19 vv) — **60 verses, 906 WLC tokens**
- **Governance:** `CHARTER.md` v2.0 §5, `data/ot/DEU/brief_12_26.md`, `data/ot/glossary_pentateuch.json` (146 locked entries, unmodified)
- **Status:** **PASSED — 0 errors, 0 warnings** across all three chapters (`export_bible.audit_ot_chapter`)
- **`auditor_model`:** Intentionally left as `""` (reserved for Pass 3)

---

## 1. Quantitative & Hard-Lock Verification Summary

| Chapter | Verses | WLC Tokens | `H3068` (`YHWH`/`Yahweh`) | `H430` (`God`) | `H5945` (`עֶלְיוֹן`) | K/Q Pairs | `is_poetry: true` / `\n` | Swete LXX | `LORD` | `leprosy`/`leper`/`leprous` | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 24`** | 22 | 327 | **7 / 7 / 7** (`4[2], 9, 13, 15, 18, 19`) | 5 | 0 | 0 | 0 / 0 | 22 / 22 (1:1) | 0 | **0** *(note cites `Mycobacterium leprae`)* | **0 errs, 0 warns** |
| **`DEU 25`** | 19 | 260 | **4 / 4 / 4** (`15, 16, 19[2]`) | 5 | 0 | 0 | 0 / 0 | 18 / 19 (`25:16` empty) | 0 | **0** | **0 errs, 0 warns** |
| **`DEU 26`** | 19 | 319 | **20 / 20 / 20** (`1, 2[2], 3[2], 4, 5, 7[2], 8, 10[3], 11, 13, 14, 16, 17, 18, 19`) | 15 | 1 (`26:19#2`, *high above*) | 0 | 0 / 0 | 19 / 19 (1:1) | 0 | **0** | **0 errs, 0 warns** |
| **TOTAL** | **60** | **906** | **31 / 31 / 31** | **25** | **1** | **0** | **0 / 0** | **59 / 60** | **0** | **0** | **0 errs, 0 warns** |

### Additional Automated Hygiene Checks
- **ASCII quotes (`"` / `'`):** `0` across all 3 tiers and all `exegetical_note` fields.
- **Curly quote balance:** 100% balanced per chapter (`26:5–10` and `26:13–15` are intentional multi-verse quotations closing mid-verse at `26:10` and end-of-verse at `26:15`).
- **Single square brackets `[...]` in `OLV`/`ODV`:** `0`.
- **Stray markdown `*` or `_`:** `0` across all tiers and notes.
- **`ODV` `shall` / contractions:** `0` / `0`.
- **Doubled adjacent words:** `0`.
- **Word-count ratios (`0.85–4.2`):** All 60 verses within bounds (including 4-token `25:4` and 6-token `24:2`, `25:10`, `25:12`).
- **WLC paragraph starts verified:**
  - `DEU 24`: `1, 5, 6, 7, 9, 10, 14, 16, 17, 19, 21` (11/11 matched).
  - `DEU 25`: `1, 4, 5, 11, 13, 14, 17` (7/7 matched).
  - `DEU 26`: `1, 12, 16` (3/3 matched).
- **OSHB `HR/Sp2fs` pausal `2ms` mis-tags verified (all translated `2ms`):** `25:15#5, #10, #20`; `26:2#13`; `26:18#10` (5/5).
- **OSHB `HR/Sp1cp` `3ms` `מִמֶּנּוּ` mis-tags verified (all translated `of it` / `any of it`):** `26:14#4, #7, #11` (3/3, confirmed by Swete LXX `ἀπ᾽ αὐτῶν` 3×).

---

## 2. Itemized Surgical Edits Applied (`8` Edits Across `ch_24.json` & `ch_25.json`)

No edits were required in `ch_26.json`; every verse, morphology tag, divine name count, LXX citation, Qumran bound, and theological crux in Deuteronomy 26 passed audit cleanly.

### `translations/ot/DEU/ch_24.json` (4 Surgical Edits)
1. **`24:1` `literary` (`OLV`) — MT `וְהָיָה` Fidelity & Clean-Room Differentiation**
   - **Before:** `When a man takes a wife and marries her, if then she finds no favor in his sight because he has found some indecency in her, and he writes her a certificate of divorce, puts it in her hand, and sends her out of his house,`
   - **After:** `When a man takes a wife and marries her, and it happens that she finds no favor in his sight because he has found some indecency in her, and he writes her a certificate of divorce, places it in her hand, and sends her out of his house,`
   - **Rationale:** Reflects MT `#6` `וְהָיָה` (*and it happens that*) and breaks a close phrase-cadence echo of ESV (`if then she finds no favor ... puts it in her hand`).
2. **`24:7` `literary` (`OLV`) — MT Conjunction Fidelity (`וּמְכָרוֹ`) & Clean-Room Fix**
   - **Before:** `...and enslaving him or selling him, then that kidnapper shall die.`
   - **After:** `...and enslaving him and selling him, then that kidnapper shall die.`
   - **Rationale:** MT reads `וְהִתְעַמֶּר־בּוֹ וּמְכָרוֹ` with conjunctive `וְ` (*and*, confirmed by LXX `καὶ καταδυναστεύσας αὐτὸν ἀποδῶται`). Aligns `OLV` with `OAV` and `ODV` and removes the ESV `or` echo.
3. **`24:15` `dynamic` (`ODV`) — Negative-Purpose Verb Fidelity (`וְלֹא־יִקְרָא`)**
   - **Before:** `Otherwise he will cry out against you to Yahweh, and you will be guilty of sin.`
   - **After:** `Otherwise he may cry out against you to Yahweh, and you will be guilty of sin.`
   - **Rationale:** More accurately conveys the Hebrew cautionary `וְלֹא־יִקְרָא` (*lest he cry out*), matching `OLV` (`otherwise he may cry out`).
4. **`24:18` `dynamic` (`ODV`) — Pentateuch Glossary Lock (`פָּדָה`, `H6299`)**
   - **Before:** `Remember that you were once a slave in Egypt and that Yahweh your God rescued you from there; that is why I am commanding you to do this.`
   - **After:** `Remember that you were once a slave in Egypt and that Yahweh your God redeemed you from there; that is why I am commanding you to do this.`
   - **Rationale:** `glossary_pentateuch.json` locks `H6299` `פָּדָה` to `ransom / redeem / buy back` in `ODV`; generic `rescued` obscured the covenant redemption/ransom root.

### `translations/ot/DEU/ch_25.json` (4 Surgical Edits)
5. **`25:3` `dynamic` (`ODV`) — Quantifier Fidelity (`מַכָּה רַבָּה`)**
   - **Before:** `...if he were beaten with more blows than that, your fellow Israelite would be publicly humiliated before your eyes.`
   - **After:** `...if he were beaten with many more blows than that, your fellow Israelite would be publicly humiliated before your eyes.`
   - **Rationale:** Restores the omitted Hebrew adjective `רַבָּה` (`many / heavy / severe`) modifying `מַכָּה`.
6. **`25:16` `exegetical_note` — Hebrew Vocalization Correction**
   - **Before:** `עֶוֶל H5766 ‘injustice / dishonesty’`
   - **After:** `עָוֶל H5766 ‘injustice / dishonesty’`
   - **Rationale:** Corrects typoed segol (`עֶוֶל`) to the WLC pausal/base pointing with qamets (`עָוֶל`).
7. **`25:18` `literary` (`OLV`) — MT Word Order, `כָּל` Fidelity & Major Clean-Room Echo Removal**
   - **Before:** `how he attacked you on the way when you were faint and weary, and cut off your tail, those who were lagging behind you; and he did not fear God.`
   - **After:** `how he met you on the way and attacked your rear, all the stragglers behind you, while you were faint and weary; and he did not fear God.`
   - **Rationale:** Eliminates a near-verbatim ESV echo (which reordered `faint and weary` ahead of `וַיְזַנֵּב`, used `cut off your tail, those who were lagging behind you`, and dropped `כָּל`). Restores exact MT clause order (`קָרְךָ` → `וַיְזַנֵּב` → `כָּל־הַנֶּחֱשָׁלִים` → `וְאַתָּה עָיֵף וְיָגֵעַ`) and omitted `all` (`כָּל`).
8. **`25:18` `dynamic` (`ODV`) — Lexical Precision (`קָרְךָ`)**
   - **Before:** `how they ambushed you on the road when you were exhausted and weary, cutting down all the stragglers lagging at the rear, with no fear of God.`
   - **After:** `how they came against you on the road when you were exhausted and weary, cutting down all the stragglers lagging at the rear, with no fear of God.`
   - **Rationale:** `ambushed` over-specified `קָרְךָ` (`met/encountered you`; LXX `ἀντέστη`); `came against` preserves hostile force without implying concealment absent from the text.

---

## 3. Key Crux & Apparatus Verification Checklist (`DEU 24–26`)

| Ref | Feature / Crux | Status & Verification Notes |
| :--- | :--- | :--- |
| **`24:1–4`** | Divorce & remarriage protasis–apodosis, `עֶרְוַת דָּבָר`, `סֵפֶר כְּרִיתֻת`, `הֻטַּמָּאָה` (Hothpaal) | **PASS** — Single conditional sentence preserved across vv. 1–4; `24:1` `OLV` tightened; `24:4` Hothpaal & `הִוא` *Qere Perpetuum* verified; `Matt 19:7–8; Mark 10:4–5; Jer 3:1` cited accurately. |
| **`24:5`** | Newlywed 1-yr exemption, Piel `וְשִׂמַּח` | **PASS** — `bring joy to` / `gladden` faithfully rendered across all tiers. |
| **`24:6`** | Handmill / upper millstone (`רֵחַיִם וָרָכֶב`), `חָבַל` I | **PASS** — Overrides `chariot` and `act corruptly`; `נֶפֶשׁ` (*life*) preserved. |
| **`24:7`** | Kidnapping (`וְהִתְעַמֶּר־בּוֹ וּמְכָרוֹ`), `וּבִעַרְתָּ` | **PASS** — `OLV` `or` corrected to `and`; overrides `bind sheaves` & `be brutish`. |
| **`24:8`** | **HARD LOCK `צָרַעַת` (`H6883`) + `יוֹרוּ` (`H3384b`)** | **PASS** — `skin-disease` (`OAV`), `skin disease` (`OLV`), `infectious skin disease` (`ODV`); `0` occurrences of `leprosy`/`leper`/`leprous`; overrides `shoot; pour`. |
| **`24:9`** | Miriam (`NUM 12:10–15`), `2ms`→`2mp` shift | **PASS** — Verified against MT and Swete LXX (`σου ... ὑμῶν`). |
| **`24:10–15`** | Pledge dignity, Codex B `καὶ εἰσελεύσῃ` slip (`24:10`), `צְדָקָה`/`ἐλεημοσύνη` (`24:13`), `נֹשֵׂא אֶת־נַפְשׁוֹ` (`24:15`) | **PASS** — All LXX readings verified directly against `data/ot/DEU/ch_24.json`. |
| **`24:16`** | Individual accountability (`2 Kgs 14:6`) | **PASS** — Plural distributive `יוּמָתוּ` preserved in `OAV`, smoothed idiomatically in `OLV`/`ODV`. |
| **`24:17–22`** | Gleaning triad, LXX `24:17b` minus & `24:20b` plus, `פָּדָה` (`24:18`) | **PASS** — `ODV` `24:18` fixed (`rescued` → `redeemed`); `תִקְצֹר`, `עֹמֶר`, `תְעוֹלֵל` overrides verified; LXX notes verified verbatim. |
| **`25:1–3`** | 40-lash cap, `וְנִקְלָה`, LXX `25:2–3` clause shift (`καὶ ἀριθμῷ`) | **PASS** — `ODV` `25:3` restored `many` (`רַבָּה`); `2 Cor 11:24` & LXX shift verified. |
| **`25:4`** | 4-token ox proverb (`לֹא־תַחְסֹם שׁוֹר בְּדִישׁוֹ`) | **PASS** — Crisp, ratio-safe (`OAV` 11w, `OLV` 13w, `ODV` 12w); `1 Cor 9:9; 1 Tim 5:18` cited accurately. |
| **`25:5–10`** | Levirate marriage, `חָלְצָה נַעֲלוֹ`, *House of the Unsandaled* | **PASS** — `יִמָּחֶה`, `יָקוּם`, `לְהָקִים`, `וְעָנְתָה` overrides verified; LXX `σπέρμα` (`25:5`) & `ἐν Ἰσραήλ` plus (`25:9`) verified. |
| **`25:11–12`** | `בִּמְבֻשָׁיו` (OT hapax), `וְקַצֹּתָה אֶת־כַּפָּהּ` | **PASS** — Dignified register across all tiers (`private-parts` / `private parts` / `genitals`); `יִנָּצוּ` override & LXX `ἐπ᾽ αὐτῇ` plus verified. |
| **`25:13–16`** | Honest weights, `25:15` 3× `Sp2fs` mis-tags, **`25:16` empty LXX** | **PASS** — Verified directly in `data/ot/DEU/ch_25.json`: `25:15b` omitted by homoioteleuton, `25:16` empty (`""`), `25:17–19` 1:1 re-aligned; `עָוֶל` typo fixed in `25:16` note. |
| **`25:17–19`** | Amalek (`וַיְזַנֵּב בְּךָ`, `וְלֹא יָרֵא אֱלֹהִים`, `תִּמְחֶה`) | **PASS** — `25:18` `OLV` & `ODV` tightened (ESV echo removed, `all` restored); `25:19` `2×` H3068 verified. |
| **`26:1–11`** | Firstfruits liturgy, **`26:5` `אֲרַמִּי אֹבֵד אָבִי`** | **PASS** — Primary reading `A wandering Aramean was my father` + all 4 readings documented (including LXX `Συρίαν ἀπέβαλεν ὁ πατήρ μου` & Targum/Haggadah); `26:7–8, 10` LXX divergences verified verbatim. |
| **`26:12–15`** | Third-year tithe, **`26:14` 3× `מִמֶּנּוּ` (`3ms`, mis-tagged `Sp1cp`)**, `בְאֹנִי` (`H205`), `לְמֵת`, `מִמְּעוֹן קָדְשְׁךָ` | **PASS** — All 3× `מִמֶּנּוּ` translated `of it` / `any of it`; `בְאֹנִי` = `in my mourning`; `4QpaleoDeutˢ` (`4Q46`) bound strictly `26:14–15`. |
| **`26:16–19`** | Mutual ratification, hapax Hiphil `הֶאֱמַרְתָּ`/`הֶאֱמִירְךָ`, `עַם סְגֻלָּה`, **`26:19` `עֶלְיוֹן` (`H5945`)** | **PASS** — `treasured possession` locked across all tiers; `עֶלְיוֹן` rendered `high above` (NOT `Most High`) across all tiers; `26:18#10` `Sp2fs` mis-tag verified. |

### Verified Qumran DSS & Early Greek Papyrus Bounds
All manuscript citations in `ch_24..26.json` match DJD bounds recorded in `brief_12_26.md` §7.1 with zero lacuna citations:
- `DEU 24`: `4Q28` (`24:1–8`), `4Q36` (`24:1`), `4Q38a` (`24:1–3`), `4Q33` (`24:2–7`), `1Q5` (`24:10–16`), `4Q34` (`24:16–22`), `P.Ryl. 458` (`LXX 24:1–3`). Lacunose: `24:9`.
- `DEU 25`: `4Q34` (`25:1–5, 14–19`), `4Q33` (`25:3, 5–9`), `4Q38a` (`25:19`), `P.Ryl. 458` (`LXX 25:1–3`). Lacunose: `25:10–13`.
- `DEU 26`: `4Q34` (`26:1–5`), `4Q38a` (`26:1–5`), `4Q46` (`26:14–15`), `4Q33` (`26:18–19`), `4Q30` (`26:19`), `P.Ryl. 458` (`LXX 26:12, 17–19`). Lacunose (Hebrew): `26:6–13, 16–17`.

---

## 4. Verification Gate Output

```text
DEU 24: errs=0, warns=0, lep_strict=[], lord_allcaps=[], poetry_true=0, nl=0, auditor_model=''
DEU 25: errs=0, warns=0, lep_strict=[], lord_allcaps=[], poetry_true=0, nl=0, auditor_model=''
DEU 26: errs=0, warns=0, lep_strict=[], lord_allcaps=[], poetry_true=0, nl=0, auditor_model=''
```

*Note: Zero modifications were made outside `translations/ot/DEU/ch_24..26.json` and this audit report.*
