# Pass 3 Two-Stage Blind Back-Translation & Final Certification — Psalms (`PSA`) Batch B20: Chapters 107–111

- **Corpus / Book:** Psalms (`PSA`, #19), Book V opening (`107–111`)
- **Scope:** `5` chapters, `105` verses (`43 + 14 + 31 + 7 + 10`), `1` prose (`108:1`) / `104` poetry (`109:1, 110:1` Cat B; `107, 111` Cat C; exact line parity)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\PSA\brief_PSA.md`
- **Prior Passes Preserved:**
  - Pass 2A (`OT_PSA_107_111_pass2a.md`): `12/12` `exegetical_note` edits preserved untouched (`0` note edits in Pass 3)
  - Pass 2B (`OT_PSA_107_111_pass2b.md`): `104` vv, `128` main-tier edits preserved; `10` surgical refinements applied in Pass 3
- **Final Stamp:** `"auditor_model": "Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"` set on `ch_107.json`–`ch_111.json`
- **Status:** **CERTIFIED — `10` surgical main-tier edits across `4` chapters (`ch_107`: 5, `ch_108`: 0, `ch_109`: 3, `ch_110`: 1, `ch_111`: 1); `0` errors, `0` warnings, `5/5` `auditor_ok`**

---

## 1. Hard-Lock & Charter Hygiene Verification Matrix

| Check / Hard Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `5` ch / `105` vv | `5` ch / `105` vv (`107`: 43, `108`: 14, `109`: 31, `110`: 7, `111`: 10) | PASS |
| Prose vs. Poetry | `1` prose (`108:1`) / `104` poetry | `1` prose (`0` `\n`) / `104` poetry (`l_oav == l_olv == l_odv >= 2`) | PASS |
| `H3068` / `H3069` / `H3050` | `26 / 1 / 1` | `26 / 1 / 1` | PASS |
| Total `YHWH` / `Yahweh` (`OAV`/`OLV`/`ODV`) | `27 / 27 / 27` | `27 / 27 / 27` (`0` all-caps `LORD`) | PASS |
| `109:21` Inverted `H3069` | `YHWH my Lord` / `Yahweh my Lord` / `Yahweh my Sovereign` (zero brackets) | Exact match across all 3 tiers (`0` brackets between `YHWH`/`Yahweh` and `Lord`/`Sovereign`) | PASS |
| `110:1` `H113` (`לַאדֹנִי`) | Lowercase `my lord` across all 3 tiers | Exact match (`to my lord:`; NOT `my Lord`) | PASS |
| `111:1` `H3050` (`הַלְלוּ יָהּ`) | `Praise Yah!` (`OAV`/`OLV`) / `Hallelujah!` (`ODV`) | Exact match on Line 1 | PASS |
| `PSA 111` 22-Colon Acrostic | `v.1`=3L, `vv.2–8`=2L, `vv.9–10`=3L | Exact `3L`/`2L`/`3L` parity across all 3 tiers (`1` frame line + `22` acrostic cola = `23` lines/tier) | PASS |
| `PSA 107` 7 Inverted Nuns | Documented at `vv.20–25, 39` | All `7/7` preserved in `exegetical_note` | PASS |
| `PSA 107` Refrain Parity | `vv.8/15/21/31` verbatim; `vv.6/13/19/28` L1 aligned & verb-specific L2 | `8/15/21/31` 100% verbatim per tier; `6/13/19/28` L1 identical in `OLV`/`ODV` (`OAV` `;` vs `,` matching `וּ` on `v.28`) w/ `נָצַל`/`יָשַׁע`/`יָצָא` preserved | PASS |
| `PSA 108` Doublet Harmonization | Aligned w/ `57:8–12` + `60:7–14` honoring MT variants | All `13` doublet vv verified live against `ch_57.json` & `ch_60.json` (see §4) | PASS |
| Vocative `O` / `shall` / `unto` / `lest` / archaisms | `0` | **`0` across all 3 tiers** | PASS |
| `ODV` Contractions | `0` (possessives OK) | **`0`** | PASS |
| Tier Collisions (`OAV==OLV`, `OLV==ODV`, `OAV==ODV`) | `0` | **`0`** | PASS |
| Commercial Echoes | `0` | **`0`** across all 12 targeted phrases & blind read | PASS |
| Formatting / Unicode | `0` ASCII quotes, balanced curly quotes, `0` `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, NFC, `0` bare OXIA | **ALL PASS** (`108:8–10` multi-verse quote balanced `“...“”`→`108:8` opens `“`, `108:10` closes `”`) | PASS |
| Pass 2A Preservation | All `12/12` `exegetical_note` edits intact | **`12/12` verified** (`0` note edits made) | PASS |
| `auditor_model` | Exact final stamp on all 5 files | **`5/5` stamped & verified** | PASS |

---

## 2. Two-Stage Protocol Log (Stage 1 Blind Read → Stage 2 Source Verification)

Stage 1 extracted **English-only** `OAV`, `OLV`, and `ODV` verse text (`105` verses, `1,195` lines) into scratch file `blind_read_107_111.txt` with **zero** Hebrew, Strong’s, LXX, or `exegetical_note` visible. Every single verse was read in full before Stage 2 consulted `data/ot/PSA/ch_107..111.json`, **direct Swete LXX CSVs** (`00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, mapped `107→106, 108→107, 109→108, 110→109, 111→110`), `ch_57.json`, `ch_60.json`, and prior audit reports.

### 2.1 Stage 1 Flags Resolved by Surgical Edit (`10` Edits)

| Ref | Tier | Stage 1 Blind Flag | Stage 2 WLC / Swete Evidence | Verdict |
|---|---|---|---|---|
| `107:17` | `OLV` | `along the path of their transgression` softens causal parallelism with Line 2 `and for their own iniquities` | MT `מִדֶּרֶךְ פִּשְׁעָם וּמֵעֲוֺנֹתֵיהֶם` (twin causal `מִן` prepositions); Swete `106:17` `ἐξ ὁδοῦ ἀνομίας αὐτῶν, διὰ γὰρ τὰς ἀνομίας` | **EDITED** |
| `107:25` | `OLV` | Ungrammatical transitive use of intransitive verb `surge` (`surging high the rolling waves`) | MT `וַתְּרוֹמֵם גַּלָּיו` (active transitive Polel `רוּם`, fem. subject `רוּחַ סְעָרָה`); Swete `106:25` `ὑψώθη τὰ κύματα αὐτῆς` | **EDITED** |
| `107:26` | `OLV` | Dangling participial modifier (`Tossed high... plunged down..., their spirit dissolved` attaches tossing to `spirit` instead of sailors) | MT `יַעֲלוּ שָׁמַיִם יֵרְדוּ תְהוֹמוֹת` (explicit 3mp finite verbs); Swete `106:26` `ἀναβαίνουσιν... καὶ καταβαίνουσιν` | **EDITED** |
| `107:40` | `OLV` | Awkward idiom clash `spills disdain` for deliberate judicial judgment | MT `שֹׁפֵךְ בּוּז עַל־נְדִיבִים` (`שָׁפַךְ` = *pour out*, echoing Job 12:21); Swete `106:40` `ἐξεχύθη ἐξουδένωσις` | **EDITED** |
| `107:43` | `OLV` | Drops opening rhetorical question & softens `these things` to abstract `these truths` | MT `מִי־חָכָם וְיִשְׁמָר־אֵלֶּה` (Hos 14:10 wisdom-epilogue question + demonstrative `אֵלֶּה`); Swete `106:43` `τίς σοφὸς καὶ φυλάξει ταῦτα` | **EDITED** |
| `109:13` | `ODV` | `within a single generation` risks echoing LXX variant `אֶחָד` instead of MT `אַחֵר` | MT `בְּדוֹר אַחֵר` (*another/next generation*, `H312`); Swete `108:13` `ἐν γενεᾷ μιᾷ` (variant) | **EDITED** |
| `109:15` | `OLV` | **Mood/addressee glitch:** 2nd-person imperative `Keep them` addressed to a 3rd party who then speaks of Yahweh in 3rd person | MT `יִהְיוּ נֶגֶד־יְהוָה תָּמִיד` (3mp jussive *let them be*, referring to parental sins of v.14); Swete `108:15` `γενηθήτωσαν ἔναντι Κυρίου` | **EDITED** |
| `109:16` | `OLV` | `forgot to practice steadfast love` softens intentional moral refusal into absent-mindedness | MT `לֹא זָכַר עֲשׂוֹת חָסֶד` (moral failure/refusal); Swete `108:16` `οὐκ ἐμνήσθη τοῦ ποιῆσαι ἔλεος` | **EDITED** |
| `110:2` | `OLV` | `Exercise dominion` feels flat/bureaucratic next to regal poetic line 1 | MT `רְדֵה בְּקֶרֶב אֹיְבֶיךָ` (`BDB רָדָה I`, royal imperative); Swete `109:2` `κατακυρίευε ἐν μέσῳ τῶν ἐχθρῶν σου` | **EDITED** |
| `111:8` | `ODV` | `founded on truth and uprightness` shifts active verb `done/enacted` to `founded` | MT `עֲשׂוּיִם בֶּאֱמֶת וְיָשָׁר` (Qal pass. ptc. `עָשָׂה`, *done, performed*); Swete `110:8` `πεποιημέναι ἐν ἀληθείᾳ καὶ εὐθύτητι` | **EDITED** |

### 2.2 Stage 1 Flags Verified & Intentionally Retained (No Edit Needed)

- `107:2` `OLV` (`So let Yahweh’s redeemed declare,`): crisp elliptic rendering mirroring Hebrew `יֹאמְרוּ` after `v.1`.
- `107:3` (`sea [south]` / `southern sea` / `south`): merism documented in note (`יָם` + `מַעֲרָב`).
- `107:9` `ODV` (`thirsty soul`): supported by `שָׁקַק` (long/thirst, Isa 29:8) & `v.5`.
- `107:12` `ODV` (`proud spirit`): idiomatic for `לִבָּם` humbled by toil (`exegetical_note` confirms *pride*).
- `107:22` `OLV` (`joyful ringing cries`): musical rendering of `בְּרִנָּה`.
- `107:29` (`their waves` `OAV` / `its surging waves` `OLV` / `towering waves` `ODV`): exact `גַּלֵּיהֶם` vs. Swete `αὐτῆς` explained in note.
- `107:36–41` (`OAV` past `wayyiqtol` vs. `OLV`/`ODV` gnomic present): intentional formal vs. literary/dynamic distinction.
- `107:42` `OAV` (`will see ... shuts`): mirrors exact `yiqtol → qatal` shift (`יִרְאוּ → קָפְצָה`).
- `108:2` `OLV` (`with my whole glory!`): poetic rendering of `אַף־כְּבוֹדִי`, locked in Pass 2B.
- `108:11` `OAV` (`Who has led me`): literal Qal `qatal` `נָחַנִי` (future-modal force noted in `exegetical_note`).
- `109:6` `ODV` (`wicked judge` / `ruthless accuser`): vivid forensic dynamic gloss for `vv.6–7` courtroom scene.
- `109:10` `OLV`/`ODV` (`scavenging far from their ruined dwellings/homes`): explicitly noted construal of `מֵחָרְבוֹתֵיהֶם`.
- `109:12, 16` `ODV` (`covenant kindness` / `kindness`): thoughtful distinction between human `חֶסֶד` (`vv.12, 16`) and divine `חֶסֶד` (`unfailing love`, `vv.21, 26`, `107`, `108:5`).
- `109:17–18` `ODV` (jussive/precative force `let curses come... let it soak...`): deliberately documented scholarly reading in `109:17` note.
- `109:24` `OLV` (`for want of oil`): standard elevated literary English (not an archaism).
- `109:28` `OAV` (`they have risen-up and been-ashamed`): exact `qatal + wayyiqtol` `קָמוּ וַיֵּבֹשׁוּ`.
- `109:29` `OAV` (`like the robe their shame!`): preserves Hebrew word order `כַמְעִיל בָּשְׁתָּם`.
- `109:30` `OLV`/`ODV` (`with my voice`): idiomatic for `בְּפִי`.
- `110:3` `OLV` (`clad in sacred majesty`): mirrors Hebrew syntactic attachment ambiguity `בְּהַדְרֵי־קֹדֶשׁ`.
- `110:7` `ODV` (`pause to drink ... refreshed, he will lift his head in victory`): clear dynamic rendering of `מִנַּחַל בַּדֶּרֶךְ יִשְׁתֶּה / עַל־כֵּן יָרִים רֹאשׁ`.

---

## 3. Exact Before / After Surgical Edits (`10` Main-Tier Field Edits)

### `ch_107.json` (`5` edits — all `OLV`; `0` `OAV`/`ODV`/note edits)
1. **`107:17` (`OLV`):**
   - **Before:** `Fools, along the path of their transgression\nand for their own iniquities, were laid low in affliction.`
   - **After:** `Fools, for their path of transgression\nand for their own iniquities, were laid low in affliction.`
2. **`107:25` (`OLV`):**
   - **Before:** `At his word a gale-force wind arose,\nsurging high the rolling waves.`
   - **After:** `At his word a gale-force wind arose,\nheaving high the rolling waves.`
3. **`107:26` (`OLV`):**
   - **Before:** `Tossed high toward the sky, plunged down to the abyss,\ntheir spirit dissolved beneath the terror.`
   - **After:** `They climbed high toward the sky, plunged down to the abyss;\ntheir spirit dissolved beneath the terror.`
4. **`107:40` (`OLV`):**
   - **Before:** `he spills disdain over nobles,\nand drives them astray across pathless wastes.`
   - **After:** `he pours out scorn over nobles,\nand drives them astray across pathless wastes.`
5. **`107:43` (`OLV`):**
   - **Before:** `Let the wise hold fast to these truths,\nand weigh well Yahweh’s deeds of steadfast love!`
   - **After:** `Who is wise? Let them mark these things well,\nand weigh Yahweh’s deeds of steadfast love!`

### `ch_108.json` (`0` text edits — verified clean; `auditor_model` stamped)

### `ch_109.json` (`3` edits — `2` `OLV`, `1` `ODV`; `0` `OAV`/note edits)
6. **`109:13` (`ODV`):**
   - **Before:** `May his descendants be cut off completely;\nwithin a single generation may their family name be wiped out.`
   - **After:** `May his descendants be cut off completely;\nwithin the next generation may their family name be wiped out.`
7. **`109:15` (`OLV`):**
   - **Before:** `Keep them always in Yahweh’s sight,\nso he wipes every trace of their memory from the earth—`
   - **After:** `Let them stay always in Yahweh’s sight,\nso he wipes every trace of their memory from the earth—`
8. **`109:16` (`OLV`):**
   - **Before:** `because he forgot to practice steadfast love,\ninstead chasing down the oppressed and needy,\nhunting the brokenhearted to their death.`
   - **After:** `because he took no thought to practice steadfast love,\ninstead chasing down the oppressed and needy,\nhunting the brokenhearted to their death.`

### `ch_110.json` (`1` edit — `OLV`; `0` `OAV`/`ODV`/note edits)
9. **`110:2` (`OLV`):**
   - **Before:** `From Zion Yahweh extends the scepter of your strength:\n“Exercise dominion right among your foes!”`
   - **After:** `From Zion Yahweh extends the scepter of your strength:\n“Hold dominion right among your foes!”`

### `ch_111.json` (`1` edit — `ODV`; `0` `OAV`/`OLV`/note edits)
10. **`111:8` (`ODV`):**
    - **Before:** `standing firm forever and ever,\nfounded on truth and uprightness.`
    - **After:** `standing firm forever and ever,\nenacted in truth and uprightness.`

---

## 4. Doublet Verification: `PSA 108:2–14` vs. `PSA 57:8–12` & `PSA 60:7–14`

Verified line-by-line directly against live `ch_57.json` and `ch_60.json`:
- **`108:2` vs. `57:8`:** Single `Firm is my heart, God;` + drawn-up `—yes, with my whole glory!` (`אַף־כְּבוֹדִי`).
- **`108:3` vs. `57:9`:** Bicolon omitting `עוּרָה כְבוֹדִי` (`Rouse yourselves, harp and lyre! / I will rouse the coming dawn!`).
- **`108:4` vs. `57:10`:** `Yahweh` (`H3068`) replacing `אֲדֹנָי` + added `and`.
- **`108:5` vs. `57:11`:** `above the heavens` (`מֵעַל־שָׁמַיִם` vs. `to the heavens`).
- **`108:6` vs. `57:12`:** Added `and` (`וְ`) before `let your glory span the whole earth!`.
- **`108:7` vs. `60:7`:** Verbatim match honoring `וַעֲנֵנִי` (`and answer me!`).
- **`108:8–9` vs. `60:8–9`:** Harmonized verbatim in `OLV`; `108:8` opens `“`; `OAV` drops `and` on `108:9` matching MT asyndeton.
- **`108:10` vs. `60:10`:** Lines 1–2 harmonized; Line 3 strictly preserves 1cs MT variant `over Philistia I raise my triumphal shout!”` (closes `”`).
- **`108:11` vs. `60:11`:** `fortified stronghold` (`מִבְצָר` vs. `walled stronghold` `מָצוֹר`).
- **`108:12` vs. `60:12`:** Omits `אַתָּה` (`Have you not spurned us, God?` vs. `Was it not you, God, who spurned us?`).
- **`108:13–14` vs. `60:13–14`:** Harmonized verbatim in `OLV` and `OAV`.

---

## 5. Final Automated Verification Output

- **`verify_wisdom.verify_range("PSA", range(107, 112))`:**
  ```json
  {"book": "PSA", "chapters": 5, "verses": 105, "issues": [], "warnings": [], "info": [], "h3068": 26, "h3069": 1, "h3050": 1, "oav_yhwh": 27, "olv_yahweh": 27, "odv_yahweh": 27, "poetry": 104, "sheol_ok": 0, "kq_ok": 0, "kq_total": 0, "kq_pairs": 0, "auditor_ok": 5}
  ```
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `AUDIT PSA 107: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `AUDIT PSA 108: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `AUDIT PSA 109: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `AUDIT PSA 110: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
  - `AUDIT PSA 111: errs=[], warns=[], auditor_model='Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)'`
- **Custom Charter & Preservation Sweep (`full_check_107_111.py`):** `0` errors across all `105` verses (sole informational note: `OAV` `107:28` comma vs. `107:6,13,19` semicolon matching Hebrew `וּ` prefix).

---

*Batch B20 (`PSA 107–111`) is **Pass 3 CERTIFIED** and ready for publication.*
