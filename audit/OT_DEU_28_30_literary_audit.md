# Pass 2B Literary, Register & Clean-Room Audit Report — Deuteronomy 28–30 (`DEU 28–30`)

**Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor  
**Scope:** `DEU 28–30` — **117 verses**, **1,759 WLC/OSHB tokens** (`ch_28`: 69 vv / 994 tok; `ch_29`: 28 vv / 439 tok; `ch_30`: 20 vv / 326 tok)  
**Files Audited & Edited:**
- [ch_28.json](json/ot/DEU/ch_28.json) (**80** verse-field edits: 67 `OLV`, 13 `ODV`)
- [ch_29.json](json/ot/DEU/ch_29.json) (**18** verse-field edits: 17 `OLV`, 1 `ODV`)
- [ch_30.json](json/ot/DEU/ch_30.json) (**19** verse-field edits: 19 `OLV`, 0 `ODV`)  
**Total Distinct Verse-Field Edits Applied:** **117** (103 `OLV`, 14 `ODV`; 0 `OAV` / `exegetical_note` altered — preserving all Pass 2A fixes intact)  
**Governance:** `CHARTER.md` v2.0, `data/ot/DEU/brief_27_34.md`, `data/ot/glossary_pentateuch.json` (unmodified), `OT_DEU_28_30_fidelity_audit.md` (all 9 Pass 2A surgical fixes preserved verbatim).  
**`auditor_model` Status:** Left as `""` on all 3 chapters (reserved for Pass 3 stamping).

---

## 1. Executive Summary & Automated Verification Gate Results

| Chapter | Verses | Tokens | `H3068` (`src` / `OAV` / `OLV` / `ODV`) | `LORD` | Poetry / `\n` | ASCII Quotes | Curly Quote Balance (`OAV`/`OLV`/`ODV`) | `ODV` `shall` / Contractions / Archaisms | `OLV`/`ODV` `[...]` | `audit_ot_chapter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 28`** | 69 | 994 | **41 / 41 / 41 / 41** | 0 | 0 / 0 | 0 | `[]` / `[]` / `[]` (`“=3 / ”=3` each) | 0 / 0 / 0 | 0 | **0 errors, 0 warnings** |
| **`DEU 29`** | 28 | 439 | **19 / 19 / 19 / 19** | 0 | 0 / 0 | 0 | `[]` / `[]` / `[]` (`“=3 / ”=3` each) | 0 / 0 / 0 | 0 | **0 errors, 0 warnings** |
| **`DEU 30`** | 20 | 326 | **18 / 18 / 18 / 18** | 0 | 0 / 0 | 0 | `[]` / `[]` / `[]` (`“=2 / ”=2` each) | 0 / 0 / 0 | 0 | **0 errors, 0 warnings** |
| **TOTAL** | **117** | **1,759** | **78 / 78 / 78 / 78** | **0** | **0 / 0** | **0** | **100% balanced** | **0 / 0 / 0** | **0** | **0 errors, 0 warnings** |

**Word-Count Ratios on 3-Token Verses (Hard Check `[0.85, 4.20]`):**
- `DEU 28:5` (3 tok): `OAV` `3.33` (`Blessed [shall be] your [sg.] basket and your [sg.] kneading-trough.`) | `OLV` `3.33` (`Blessed shall be your harvest basket and your kneading trough.`) | `ODV` `3.00` (`Your basket and your kneading bowl will be blessed.`)
- `DEU 28:17` (3 tok): `OAV` `3.33` (`Cursed [shall be] your [sg.] basket and your [sg.] kneading-trough.`) | `OLV` `3.33` (`Cursed shall be your harvest basket and your kneading trough.`) | `ODV` `3.00` (`Your basket and your kneading bowl will be cursed.`)

---

## 2. Preservation of All 9 Pass 2A Surgical Fixes & Hard Locks

| # | Ref | Field | Required Locked Text / Feature | Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `28:1` | `exegetical_note` | `Κυρίου τοῦ θεοῦ σου` | **PRESERVED** |
| 2 | `28:37` | `analytical` | `a horror [appallment]` | **PRESERVED** |
| 3 | `28:46` | `analytical` | `seed [offspring]` | **PRESERVED** |
| 4 | `28:59` | `analytical` | `seed [offspring]` | **PRESERVED** |
| 5 | `29:28` | `literary` | `but the revealed things belong to us and to our children forever, so that we may carry out all the words of this law.` | **PRESERVED** |
| 6 | `30:1` | `dynamic` | `where Yahweh your God has driven you,` | **PRESERVED** |
| 7 | `30:12` | `literary` | `so that you would say,` | **PRESERVED** |
| 8 | `30:13` | `literary` | `so that you would say,` | **PRESERVED** |
| 9 | `30:17` | `dynamic` | `and you let yourself be led astray` | **PRESERVED** |

**Additional Hard Locks Verified:**
- **3 Masoretic *Ketiv/Qere* locks:** `28:27` (`tumors` in all tiers; note keeps *Ketiv* `ובעפלים` & *Qere* `וּבַטְּחֹרִים`), `28:30` (`lie with her` in `OAV`/`OLV`, `sleep with her` in `ODV`; note keeps *Ketiv* `ישגלנה` & *Qere* `יִשְׁכָּבֶנָּה`), `29:22` (`Zeboiim` in all tiers; note keeps *Ketiv* `וצביים` & *Qere* `וּצְבוֹיִם`). **PASS.**
- **`28:32` `H410` idiom:** `power` (`OAV`/`OLV`), `powerless` (`ODV`). **PASS.**
- **`28:69` empty Swete LXX colophon:** Intact (`auditor_model == ""`). **PASS.**
- **`29:19`, `29:26` `HTa` → `H639`:** `anger` in all 3 tiers. **PASS.**
- **`29:28` 11 *puncta extraordinaria* note:** Intact (11 classical / 10 digitally encoded `U+05C4`). **PASS.**
- **`30:1` vs `30:3` lexical contrast:** `30:1` `banished` (`OLV`) / `driven` (`ODV`) (`נָדַח` H5080) vs `30:3` `scattered` (`OLV`/`ODV`, `פּוּץ` H6327). **PASS.**
- **`30:6` heart circumcision:** `circumcise your heart` (`OAV`/`OLV`) / `circumcise your hearts` (`ODV`). **PASS.**
- **Tier Differentiation (`OLV` vs `ODV`):** Reduced high-overlap pairs (`Jaccard >= 0.78`) from **11** down to **1** (`29:11`, `0.83`, an irreducible 11-token covenant formula containing `2× Yahweh your God`).

---

## 3. Clean-Room Independence & Literary Cadence Findings

Adversarial inspection against high-memory commercial renderings (ESV, NIV, NASB, NLT, CSB, NRSV, NKJV, BSB) revealed extensive verbatim and near-verbatim **ESV** overlap in the draft **`OLV`** across all three chapters (e.g., `28:1–3, 6–15, 16, 19–20, 22–39, 41, 43–49, 52–59, 61–69`; `29:3, 10, 14, 17–20, 24, 27`; `30:1–3, 5–6, 8–10, 12–16, 18–20`) plus several **NIV/ESV** echoes in **`ODV`** (`28:1–2, 13–15, 20, 22–23, 27–28, 43, 49, 68`; `29:20`).

Every detected commercial echo was re-translated freshly from the WLC Hebrew text while preserving exact fidelity locks, Masoretic syntax, and covenantal rhetorical gravity:
- **`28:3–6` & `28:16–19` litanies:** Recast into resonant, symmetrical original cadences (`Blessed shall you stand... / Cursed shall you stand...`, `harvest basket and your kneading trough`, `at your coming in ... at your going out`).
- **`28:20` `מִגְעֶרֶת` (OT hapax):** Replaced ESV *frustration* with exact Hebrew *stern rebuke* (`OLV`) / *ruinous rebuke* (`ODV`).
- **`28:23` cosmic inversion (bronze sky / iron earth):** Preserved exact MT polarity while eliminating the verbatim ESV clause.
- **`28:53, 55, 57` siege refrain:** Unified across all three verses with crisp original cadence: *amid the siege and crushing straits your enemy forces upon you*.
- **`28:54, 56` aristocratic pair:** Harmonized both verses cleanly (*Even the gentlest, most sheltered man/woman among you... turn a resentful eye toward the wife/husband of his/her bosom...*).
- **`28:4, 18, 51` fertility formula:** Harmonized across all three verses (*the offspring of your cattle and the newborn of your flocks*).
- **`30:11–14` near-word pericope:** Eliminated ESV echoes while keeping Pass 2A’s `so that you would say,` verbatim on `30:12–13` and maintaining `Rom 10:6–8` clarity (without adding the LXX *hands* plus to MT).
- **`30:15–20` Two Ways climax:** Elevated oratorical rhythm (*Look—before you today I have laid life and good... Today I summon the heavens and the earth as witnesses against you... Choose life, then, that both you and your offspring may live—by loving Yahweh your God, heeding his voice, and clinging fast to him—for he himself is your life and the span of your days...*).

### Residual Short Literal/Locked Formulas Verified (Non-Echoes)
A final automated phrase scan flagged **6** irreducible short/literal or hard-locked formulas (down from ~80 multi-clause echoes):
1. `28:2` `OLV`: *blessings shall come upon you and overtake you* (direct literal Hebrew idiom `וּבָאוּ עָלֶיךָ ... וְהִשִּׂיגֻךָ`).
2. `28:35` `OLV`: *sole of your foot to the crown of your head* (exact anatomical Hebrew merism, cf. Job 2:7).
3. `28:58` `OLV`/`ODV`: *glorious and awesome name* (4-word literal rendering of `הַשֵּׁם הַנִּכְבָּד וְהַנּוֹרָא`).
4. `28:64` `ODV`: *from one end of the earth to the other* (idiomatic English rendering of `מִקְצֵה הָאָרֶץ וְעַד־קְצֵה הָאָרֶץ`).
5. `28:65` `ODV`: *no resting place for the sole of your foot* (literal Hebrew echoing Gen 8:9).
6. `30:6` `OLV`: *circumcise your heart and the heart of your offspring* (hard-locked literal rendering of `וּמָל יְהוָה אֱלֹהֶיךָ אֶת־לְבָבְךָ וְאֶת־לְבַב זַרְעֶךָ`).

---

## 4. Complete Itemized Edit Log (117 Distinct Verse-Field Edits)

### 4.1 Deuteronomy 28 (`ch_28.json` — 80 edits: 67 `OLV`, 13 `ODV`)

| Ref | Tier | Rationale | Revised Text |
| :--- | :---: | :--- | :--- |
| `28:1` | `OLV` | Break verbatim ESV echo; retain `high above` (`H5945`) | Now if you truly listen to the voice of Yahweh your God, taking care to perform all his commandments that I charge you with today, Yahweh your God will raise you high above every nation of the earth. |
| `28:1` | `ODV` | Break verbatim NIV echo; retain `high above` | Now if you earnestly listen to Yahweh your God and take care to obey every command I am giving you today, Yahweh your God will place you high above every nation on earth. |
| `28:2` | `OLV` | Break ESV opening cadence | Every one of these blessings shall come upon you and overtake you, because you heed the voice of Yahweh your God: |
| `28:2` | `ODV` | Crisp contemporary register; echo check | Every one of these blessings will reach you and overtake you when you listen to Yahweh your God: |
| `28:3` | `OLV` | Break ESV litany verbatim; rhythmic parallelism | Blessed shall you stand in the city, and blessed in the field. |
| `28:4` | `OLV` | Original fertility cadence; harmonize w/ `28:18, 51` | Blessed shall be the fruit of your womb, the yield of your land, and the fruit of your livestock—the offspring of your cattle and the newborn of your flocks. |
| `28:5` | `OLV` | Original 3-token litany cadence (ratio `3.33`) | Blessed shall be your harvest basket and your kneading trough. |
| `28:6` | `OLV` | Break ESV litany verbatim; match `28:3, 19` | Blessed shall you stand at your coming in, and blessed at your going out. |
| `28:7` | `OLV` | Break 11-word ESV echo; martial dignity | Yahweh will deliver the enemies who rise up against you into defeat before your face; by a single road they shall advance against you, yet by seven roads they shall flee before you. |
| `28:8` | `OLV` | Break 11-word ESV echo | Yahweh will send forth his blessing with you in your granaries and in every work you put your hand to; he will bless you in the land Yahweh your God bestows upon you. |
| `28:9` | `OLV` | Break full-verse ESV echo; retain `holy` | Yahweh will confirm you as a holy people for himself, just as he swore to you, provided you observe the commandments of Yahweh your God and walk in his ways. |
| `28:10` | `OLV` | Break 12-word ESV echo; closer to `נִקְרָא עָלֶיךָ` | Then every people on earth shall see that the name of Yahweh is proclaimed over you, and they shall hold you in dread. |
| `28:11` | `OLV` | Break near-verbatim ESV echo | Yahweh will grant you overflowing prosperity—in the fruit of your womb, in the increase of your livestock, and in the yield of your soil—upon the land Yahweh swore to your fathers to grant you. |
| `28:12` | `OLV` | Break near-verbatim ESV echo; crisp rhetoric | Yahweh will open his good treasury—the heavens—to pour rain on your land in its due season and to bless every effort of your hands; you shall be lender to many nations, yet borrower to none. |
| `28:13` | `OLV` | Break NIV echo; closer to `לְמַעְלָה ... לְמָטָּה` | Yahweh will set you as the head and never the tail; you shall rise only upward and never sink downward, if you heed the commandments of Yahweh your God that I charge you with today, guarding them and putting them into practice, |
| `28:13` | `ODV` | Break NIV echo; crisp modern flow | Yahweh will place you as the head, not the tail. You will stay above and never sink below, as long as you obey the commands of Yahweh your God that I am giving you today and carefully put them into practice, |
| `28:14` | `OLV` | Break 10+ word ESV echo; retain `other gods` | neither swerving to the right nor to the left from any word I charge you with today, to pursue other gods and serve them. |
| `28:14` | `ODV` | Separate from `OLV` (Jaccard drop) | never turning aside to the right or the left from any command I give you today, to follow other gods and worship them. |
| `28:15` | `OLV` | Break major ESV echo; mirror `28:1–2` | Yet if you refuse to heed the voice of Yahweh your God, failing to guard and perform all his commandments and statutes that I charge you with today, then every one of these curses shall come upon you and overtake you: |
| `28:15` | `ODV` | Mirror `28:1–2` `ODV` cleanly | However, if you refuse to listen to Yahweh your God and fail to observe all the commands and statutes I am giving you today, every one of these curses will reach you and overtake you: |
| `28:16` | `OLV` | Mirror `28:3` litany cleanly | Cursed shall you stand in the city, and cursed in the field. |
| `28:17` | `OLV` | Mirror `28:5` (ratio `3.33`) | Cursed shall be your harvest basket and your kneading trough. |
| `28:18` | `OLV` | Harmonize w/ `28:4, 51` | Cursed shall be the fruit of your womb and the yield of your land, the offspring of your cattle and the newborn of your flocks. |
| `28:19` | `OLV` | Mirror `28:6` litany cleanly | Cursed shall you stand at your coming in, and cursed at your going out. |
| `28:20` | `OLV` | Break 38-word verbatim ESV echo; exact `מִגְעֶרֶת` | Yahweh shall dispatch against you blighting curse, panic, and stern rebuke in every venture your hand undertakes, until you are wiped out and swiftly perish for the wickedness of your deeds—because you have abandoned me. |
| `28:20` | `ODV` | Align `מִגְעֶרֶת` (*rebuke*); distinct register | Yahweh will strike you with curse, panic, and ruinous rebuke in everything you set your hand to, until you are wiped out and swiftly perish because of the evil you have done in abandoning me. |
| `28:21` | `OLV` | Break ESV echo; preserve `cling` (`דָּבַק`) | Yahweh shall make pestilence cling fast to you until he has worn you away from the land you are entering to claim. |
| `28:22` | `OLV` | Break ESV echo; retain `LEV 26:16` terms & `sword` | Yahweh shall strike you down with wasting disease and fever, with inflammation and scorching heat, with the sword, with blight, and with mildew; all these shall hound you until you perish. |
| `28:22` | `ODV` | Differentiate from `OLV` (was Jaccard `0.86`) | Yahweh will strike you with wasting disease, fever, inflammation, blistering heat, the sword, blight, and mildew—and they will chase you down until you are gone. |
| `28:23` | `OLV` | Break full-verse ESV echo; preserve bronze/iron inversion | The skies above your head shall turn to bronze, and the ground beneath your feet to iron. |
| `28:23` | `ODV` | Break NIV echo; preserve bronze/iron inversion | Overhead, the sky will turn to bronze, and the ground below you will turn to iron. |
| `28:24` | `OLV` | Break ESV echo | Yahweh shall turn your land’s rain into powder and dust; out of the skies it shall fall upon you until you are wiped out. |
| `28:25` | `OLV` | Break near-verbatim ESV echo; mirror `28:7` | Yahweh shall let you fall defeated before your foes; by a single road you shall march out against them, yet by seven roads you shall flee before them, becoming a specter of horror to every kingdom on earth. |
| `28:26` | `OLV` | Break near-verbatim ESV echo | Your fallen body shall serve as food for every bird of the heavens and every wild beast of the earth, with no one left to drive them away. |
| `28:27` | `OLV` | Break full-verse ESV echo; keep K/Q *Qere* `tumors` | Yahweh shall afflict you with the boils of Egypt—with tumors, festering scabs, and relentless itch beyond all healing. |
| `28:27` | `ODV` | Crisp modern register; keep *Qere* `tumors` | Yahweh will afflict you with the boils of Egypt, along with tumors, raw sores, and an itch no remedy can cure. |
| `28:28` | `OLV` | Break ESV echo; match `לֵבָב` (`heart`) | Yahweh shall smite you with raving madness, with sightlessness, and with bewilderment of heart. |
| `28:28` | `ODV` | Separate from `OLV` (was Jaccard `0.92`) | Yahweh will strike you with madness, blindness, and utter confusion of thought. |
| `28:29` | `OLV` | Break extensive ESV echo | At midday you shall feel your way like someone blind stumbling through thick gloom, finding no success in your paths; day after day you shall suffer oppression and plunder, with none to deliver you. |
| `28:30` | `OLV` | Break ESV echo; keep K/Q *Qere* `lie with her` | Though you pledge yourself to a wife, another man shall lie with her; though you raise a house, you shall never inhabit it; though you plant a vineyard, you shall never taste its fruit. |
| `28:31` | `OLV` | Break ESV echo; keep 3ms `of it` fix | Before your very eyes your ox shall be butchered, yet you shall not taste a bite of it; your donkey shall be torn away from your sight and never returned; your flock shall be surrendered to your foes, with none to come to your aid. |
| `28:32` | `OLV` | Break 18-word ESV echo; keep `H410` lock `power` | Your sons and daughters shall be handed over to a foreign nation; all day long your eyes shall watch and waste away for them, yet no power shall remain in your hand. |
| `28:33` | `OLV` | Break ESV echo | A people unknown to you shall consume the harvest of your soil and all you have labored for, while you endure nothing but constant oppression and crushing abuse, |
| `28:34` | `OLV` | Break 11-word ESV echo | until the horrors unfolding before your eyes drive you out of your mind. |
| `28:35` | `OLV` | Break full-verse ESV echo | Yahweh shall afflict both your knees and legs with malignant boils beyond all cure, spreading from the sole of your foot to the crown of your head. |
| `28:36` | `OLV` | Break full-verse ESV echo; retain `other gods` | Yahweh shall drive you away, along with the king you placed over yourself, to a nation unfamiliar to you and your fathers; there you shall serve other gods, shaped from wood and stone. |
| `28:37` | `OLV` | Break full-verse ESV echo | You shall become a spectacle of horror, a cautionary proverb, and a stinging taunt among every people to whom Yahweh drives you. |
| `28:38` | `OLV` | Break near-verbatim ESV echo | You shall scatter abundant seed across the field yet bring home a meager harvest, for the locust shall devour it utterly. |
| `28:39` | `OLV` | Break near-verbatim ESV echo | You shall plant vineyards and labor over them, yet neither drink the wine nor harvest the clusters, for the worm shall devour them. |
| `28:40` | `OLV` | Break near-verbatim ESV echo | Olive groves shall stand throughout your borders, yet no oil shall touch your skin, for the olives shall fall unharvested. |
| `28:41` | `OLV` | Break near-verbatim ESV echo; retain `captivity` | Sons and daughters shall be born to you, yet they shall not stay with you, for they shall walk into captivity. |
| `28:43` | `OLV` | Break ESV/NIV echo | The sojourner dwelling in your midst shall climb ever higher above you, while you descend ever lower beneath. |
| `28:43` | `ODV` | Freshen `rise higher and higher above you` | The resident aliens living among you will climb higher and higher above you, while you sink lower and lower. |
| `28:44` | `OLV` | Break full-verse ESV/NRSV/NKJV echo | To you he shall lend, yet to him you shall never lend; the head shall be his place, and the tail shall be yours. |
| `28:45` | `OLV` | Break near-verbatim ESV echo | Every one of these curses shall arrive, hunt you down, and overtake you until you are ruined, because you refused to heed the voice of Yahweh your God or guard the commandments and statutes he enjoined upon you. |
| `28:46` | `OLV` | Break full-verse ESV echo | They shall stand forever as a sign and a portent upon you and your offspring. |
| `28:47` | `OLV` | Break 11-word ESV echo | Because you did not serve Yahweh your God with rejoicing and a glad heart amid the plenty of everything you possessed, |
| `28:48` | `OLV` | Break full-verse ESV echo | therefore you shall serve the foes whom Yahweh dispatches against you—enduring hunger and thirst, nakedness and utter want; he shall fasten an iron yoke upon your neck until he brings you to ruin. |
| `28:49` | `OLV` | Break near-verbatim ESV echo | Out of a distant quarter, from earth’s farthest edge, Yahweh shall raise up a nation against you—darting downward like an eagle, a nation speaking a tongue you cannot fathom, |
| `28:49` | `ODV` | Separate from `OLV` (was Jaccard `0.84`) | Yahweh will bring a nation against you from far away, from the ends of the earth, plunging down like an eagle—a people whose language you cannot understand, |
| `28:51` | `OLV` | Harmonize w/ `28:4, 18` | It shall devour the offspring of your livestock and the produce of your ground until you are destroyed; it shall not leave you grain, new wine, or fresh oil, the offspring of your cattle or the newborn of your flocks, until it has brought you to ruin. |
| `28:52` | `OLV` | Break near-verbatim ESV echo | They shall hem you in behind every town gate until the tall, fortified walls in which you placed your confidence crumble across your territory; indeed, they shall lay siege to every town throughout the land Yahweh your God bestowed on you. |
| `28:53` | `OLV` | Break full-verse ESV echo; start siege refrain | You shall even devour the fruit of your own womb—the flesh of the sons and daughters Yahweh your God gave you—amid the siege and crushing straits your enemy forces upon you. |
| `28:54` | `OLV` | Break ESV overlap; match `אֵשֶׁת חֵיקוֹ` | Even the gentlest, most sheltered man among you shall turn a resentful eye toward his brother, toward the wife of his bosom, and toward the surviving children left to him, |
| `28:55` | `OLV` | Break 15-word ESV echo; mirror `28:53` refrain | withholding from every one of them the flesh of his own children he consumes, because nothing else remains to him amid the siege and crushing straits your enemy forces upon you within all your towns. |
| `28:56` | `OLV` | Break 25+ word ESV echo; mirror `28:54` | Even the gentlest, most sheltered woman among you—so dainty and delicate she never dared press the sole of her foot onto bare earth—shall turn a resentful eye toward the husband of her bosom, toward her son, and toward her daughter, |
| `28:57` | `OLV` | Break extensive ESV echo; mirror `28:53, 55` refrain | toward the afterbirth slipping from between her feet, and toward the infants she bears; driven by utter want, she shall devour them in secret amid the siege and crushing straits your enemy forces upon you within your towns. |
| `28:58` | `OLV` | Break 18+ word ESV echo | If you fail to perform diligently every word of this law inscribed in this scroll, holding in reverence this glorious and awesome name—Yahweh your God— |
| `28:59` | `OLV` | Break ESV overlap | then Yahweh shall unleash upon you and your offspring astonishing plagues—severe and unremitting plagues, along with grievous, unyielding illnesses. |
| `28:60` | `OLV` | Freshen cadence; retain `cling` (`דָּבַק`) | And he shall turn back upon you every disease of Egypt that you dreaded, and they shall cling fast to you. |
| `28:61` | `OLV` | Break near-verbatim ESV echo | Beyond these, every illness and every plague unrecorded in the scroll of this law Yahweh shall unleash upon you until you are wiped out. |
| `28:62` | `OLV` | Break full-verse ESV echo | Though once you rivaled the stars of the heavens in number, only a handful of you shall remain, because you refused to heed the voice of Yahweh your God. |
| `28:63` | `OLV` | Break ESV overlap | Just as Yahweh once rejoiced over you to prosper you and make you numerous, so shall Yahweh rejoice over you to shatter and destroy you; you shall be torn from the soil you are crossing into to possess. |
| `28:64` | `OLV` | Break full-verse ESV echo | Yahweh shall disperse you across every nation, from one horizon of the earth to the other; there you shall serve other gods—fashioned from wood and stone—unknown to you or to your fathers. |
| `28:65` | `OLV` | Break full-verse ESV echo; retain `LEV 26` triad | Among those nations you shall know no peace, nor shall the sole of your foot find a place to rest; there Yahweh shall afflict you with a trembling heart, failing eyes, and a languishing soul. |
| `28:66` | `OLV` | Break full-verse ESV echo; keep `night and day` order | Your very life shall dangle suspended before you; night and day you shall live in dread, possessing no certainty of your life. |
| `28:67` | `OLV` | Break 13-word ESV echo | At dawn you shall cry, “Would that evening had come!” and at dusk you shall cry, “Would that morning were here!”—overwhelmed by the dread that fills your heart and the horrors your eyes behold. |
| `28:68` | `OLV` | Break ESV overlap; dignified register | Yahweh shall send you back to Egypt by ship, along the road of which I told you, “You shall never look upon it again”; there you shall put yourselves up for sale to your foes as manservants and maidservants, yet no buyer shall step forward. |
| `28:68` | `ODV` | Break 7-word ESV echo | Yahweh will send you back to Egypt in ships, along a route I told you, “You will never see it again.” There you will try to sell yourselves to your enemies as male and female slaves, but no one will buy you. |
| `28:69` | `OLV` | Break full-verse ESV (`29:1`) echo | These are the terms of the covenant that Yahweh charged Moses to enact with the sons of Israel in the land of Moab, alongside the covenant he had already sealed with them at Horeb. |

### 4.2 Deuteronomy 29 (`ch_29.json` — 18 edits: 17 `OLV`, 1 `ODV`)

| Ref | Tier | Rationale | Revised Text |
| :--- | :---: | :--- | :--- |
| `29:1` | `OLV` | Break ESV (`29:2`) cadence overlap; keep unquoted monologue | Moses summoned all Israel and declared to them: You yourselves have witnessed everything Yahweh performed before your eyes in Egypt—against Pharaoh, against all his servants, and against his entire realm— |
| `29:2` | `OLV` | Break ESV overlap; elevate cadence | those mighty testings your own eyes beheld, those towering signs and wonders. |
| `29:3` | `OLV` | Break 15-word ESV echo | Yet down to this very day Yahweh has not granted you a heart that understands, eyes that perceive, or ears that hear. |
| `29:10` | `OLV` | Break 11-word ESV echo; retain plural `camps` | your children, your wives, and the sojourner dwelling within your camps—from the woodcutter to the water-bearer— |
| `29:12` | `OLV` | Break ESV overlap | to confirm you this day as his own people and to be God to you, exactly as he declared to you and swore to your fathers—Abraham, Isaac, and Jacob. |
| `29:14` | `OLV` | Break 22-word ESV echo | rather, I make it both with all who stand present here with us today before Yahweh our God and with all who are not yet here with us today. |
| `29:15` | `OLV` | Break ESV overlap | You yourselves recall how we dwelt in Egypt and how we marched across the territories of the nations through which you journeyed, |
| `29:17` | `OLV` | Break 17+ word ESV echo; exact `רֹאשׁ וְלַעֲנָה` | Guard yourselves lest any man or woman, clan or tribe among you have a heart that turns away today from Yahweh our God to go and serve those nations’ gods—lest there spring up among you a root yielding poison and wormwood. |
| `29:18` | `OLV` | Break ESV overlap; balanced curly quotes | When such a person hears the terms of this sworn oath, he may congratulate himself inwardly, thinking, “I shall remain secure, even as I follow the stubbornness of my own heart”—bringing ruin that sweeps away the watered and the parched together. |
| `29:19` | `OLV` | Break ESV echo; preserve `H639` `anger` & `3× Yahweh` | Yahweh shall never consent to forgive him; instead, Yahweh’s anger and jealousy shall smoke against that man, every curse inscribed in this scroll shall lie heavily upon him, and Yahweh shall wipe out his name from beneath the heavens. |
| `29:20` | `OLV` | Break full-verse ESV echo | Yahweh shall set him apart from every tribe of Israel for ruin, matching every oath-curse of the covenant inscribed in this scroll of the law. |
| `29:20` | `ODV` | Break 9-word ESV echo; align w/ `בָּדַל` *separate* | Yahweh will separate him from every tribe of Israel for disaster, carrying out every curse of the covenant recorded in this book of the law. |
| `29:21` | `OLV` | Break ESV overlap | Then the coming generation—your sons who follow after you—together with the foreigner traveling from a distant country, shall witness the wounds of that land and the diseases Yahweh inflicted upon it, and declare— |
| `29:22` | `OLV` | Freshen cadence; keep K/Q *Qere* `Zeboiim` | all its territory charred to sulfur and salt, left unsown and fruitless, without a single green sprout emerging—like the ruin of Sodom and Gomorrah, Admah and Zeboiim, which Yahweh overturned in his anger and fury— |
| `29:24` | `OLV` | Break 18+ word ESV echo; keep opening `“` | Then the reply will come, “Because they deserted the covenant of Yahweh, the God of their fathers—the covenant he sealed with them when he brought them out of Egypt, |
| `29:25` | `OLV` | Break ESV overlap | going off to serve other gods and prostrating themselves before them—gods unknown to them, whom he had never assigned to them. |
| `29:26` | `OLV` | Break ESV overlap; preserve `H639` `anger` | Thus Yahweh’s anger blazed against that land, bringing down upon it every curse inscribed in this scroll, |
| `29:27` | `OLV` | Break 18+ word ESV echo; keep closing `”` | and Yahweh tore them up by the roots from their soil in anger, fury, and mighty indignation, hurling them off into a foreign country, where they stand to this day.” |

### 4.3 Deuteronomy 30 (`ch_30.json` — 19 edits: 19 `OLV`, 0 `ODV`)

| Ref | Tier | Rationale | Revised Text |
| :--- | :---: | :--- | :--- |
| `30:1` | `OLV` | Break full-verse ESV echo; preserve `נָדַח` *banished* | When every one of these words falls upon you—both the blessing and the curse I have placed before you—and you recall them to heart among all the nations to which Yahweh your God has banished you, |
| `30:2` | `OLV` | Break 20+ word ESV echo | turning back completely to Yahweh your God—you and your children—and heeding his voice in everything I charge you with today, with your whole heart and your whole soul, |
| `30:3` | `OLV` | Break ESV overlap; preserve `פּוּץ` *scattered* | then Yahweh your God shall restore your fortunes and show you tender compassion, gathering you once more from every people among whom Yahweh your God has scattered you. |
| `30:5` | `OLV` | Break 22+ word ESV echo | Yahweh your God shall lead you into the land your fathers once held, and you shall take it as your own; he shall deal kindly with you and multiply your numbers beyond those of your fathers. |
| `30:6` | `OLV` | Break ESV frame; keep hard-locked heart circumcision & `offspring` | Furthermore, Yahweh your God himself shall circumcise your heart and the heart of your offspring, moving you to love Yahweh your God with your whole heart and your whole soul, so that you may truly live. |
| `30:7` | `OLV` | Tighten cadence; keep `oath-curses` (`אָלָה`) | Then Yahweh your God shall lay every one of these oath-curses upon your foes and upon those who hated and hounded you. |
| `30:8` | `OLV` | Break near-verbatim ESV echo | Once more you shall heed the voice of Yahweh and perform all the commandments I charge you with today. |
| `30:9` | `OLV` | Break 20+ word ESV echo; echo `28:63` `שׂוּשׂ ... לְטוֹב` | Yahweh your God shall grant you overflowing bounty in every work of your hands—in the fruit of your womb, the increase of your livestock, and the yield of your soil; for once more Yahweh shall rejoice over you for good, just as he rejoiced over your fathers, |
| `30:10` | `OLV` | Break full-verse ESV echo | provided you heed the voice of Yahweh your God, guarding the commandments and statutes inscribed in this scroll of the law, and returning to Yahweh your God with your whole heart and your whole soul. |
| `30:11` | `OLV` | Break ESV overlap | For this commandment I lay upon you today is neither beyond your reach nor far removed from you. |
| `30:12` | `OLV` | Break 12-word ESV quote echo; preserve Pass 2A `so that you would say,` | It is not in the heavens, so that you would say, “Who shall go up to the heavens for us and fetch it, announcing it to us that we may perform it?” |
| `30:13` | `OLV` | Break 12-word ESV quote echo; preserve Pass 2A `so that you would say,` | Nor is it across the sea, so that you would say, “Who shall cross beyond the sea for us and fetch it, announcing it to us that we may perform it?” |
| `30:14` | `OLV` | Break 16-word ESV echo; keep MT two-organ reading | Rather, the word is very near to you—in your mouth and in your heart—ready for you to perform. |
| `30:15` | `OLV` | Break full-verse ESV echo; preserve MT pairing | Look—before you today I have laid life and good, alongside death and evil, |
| `30:16` | `OLV` | Break ESV closing clause echo | in charging you today to love Yahweh your God, to walk along his paths, and to guard his commandments, his statutes, and his ordinances; so shall you live and grow numerous, and Yahweh your God shall bless you within the land you are crossing into to possess. |
| `30:17` | `OLV` | Break ESV overlap; keep Pass 2A `ODV` intact | Yet if your heart turns aside and you refuse to listen, letting yourself be pulled away to bow down before other gods and serve them, |
| `30:18` | `OLV` | Break 14-word ESV echo | I announce to you this day that you shall certainly perish; you shall not prolong your days upon the soil you are crossing the Jordan to enter and claim. |
| `30:19` | `OLV` | Break 24+ word ESV echo; climactic covenant cadence | Today I summon the heavens and the earth as witnesses against you: before you I have laid life and death, the blessing and the curse. Choose life, then, that both you and your offspring may live— |
| `30:20` | `OLV` | Break 98% verbatim ESV echo; preserve `2× Yahweh` | by loving Yahweh your God, heeding his voice, and clinging fast to him—for he himself is your life and the span of your days, enabling you to dwell upon the soil Yahweh swore to your fathers, to Abraham, to Isaac, and to Jacob, to give them. |

---

## 5. Final Verification & Boundary Integrity

- **Modified files:** Strictly `translations/ot/DEU/ch_28.json`, `ch_29.json`, and `ch_30.json`, plus this report (`exports/audit/OT_DEU_28_30_literary_audit.md`).
- **Untouched:** `glossary_pentateuch.json`, `GEN–NUM`, `DEU/ch_01..27.json`, `DEU/ch_31..34.json`, `data/nt/`, `translations/nt/`.
- **`auditor_model`:** Left as `""` on all 3 chapters per Pass 2B instructions.
- **Final `export_bible.audit_ot_chapter` gate (3-arg signature `(book, ch, src, tr)`):**
  - `DEU 28`: `([], [])` — **0 errors, 0 warnings**
  - `DEU 29`: `([], [])` — **0 errors, 0 warnings**
  - `DEU 30`: `([], [])` — **0 errors, 0 warnings**
