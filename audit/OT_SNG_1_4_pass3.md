# Pass 3 Two-Stage Blind Back-Translation & Final Certification Report — Song of Songs (`SNG`), Chapters 1–4

- **Scope:** `SNG 1:1–4:16` (`4` chapters, `61` verses, `638` WLC/OSHB tokens; `1` prose title + `60` poetic verses)
- **Governance:** `CHARTER.md` (v2.0), `data/ot/SNG/brief_SNG.md`, `data/ot/glossary_wisdom.json`, `sources/morphhb/wlc/Song.xml`, `sources/LXX-Swete-1930/` (`Sol`), and prior audit reports `OT_SNG_1_4_pass2a.md` & `OT_SNG_1_4_pass2b.md`
- **Files Audited & Stamped:** `json/ot/SNG/ch_01.json` .. `ch_04.json`
- **Edits Applied:** **`4` verses edited (`ch_01.json`: `1:4`, `1:16`; `ch_02.json`: `2:10`, `2:13`; `OLV` only)** + **`auditor_model` stamped on `4/4` files**
- **Final `auditor_model` Stamp (exact):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`

---

## 1. Stage 1 — Blind English-Only Back-Translation & Flags

*(Executed strictly BEFORE consulting `data/ot/SNG/`, `Song.xml`, `brief_SNG.md`, Swete CSV, or prior audit reports.)*

### Blind Narrative & Structural Summary (`1:1–4:16`)
- **Ch. 1 (`1:1–17`):** Prose title attributing the finest of songs to Solomon (`1:1`). A woman longs for her lover’s kisses and praises his caresses and oils above wine, noting that young women adore him (`1:2–3`). She asks to be drawn along to run together; the king has brought her into his chambers, and plural voices celebrate him (`1:4`). Addressing the daughters of Jerusalem, she declares herself dark and lovely like Kedar’s tents and Solomon’s hangings (`1:5`), asking plural listeners not to stare at her sun-scorched skin because her brothers made her guard vineyards while neglecting her own (`1:6`). She asks her lover where he pastures his flock at midday so she will not resemble a veiled woman near his companions’ flocks (`1:7`). She is told to follow the flock’s tracks and graze her young goats near the shepherds’ camps (`1:8`). Her lover compares her to a mare among Pharaoh’s chariots, praising her ornamented cheeks and beaded neck, promising golden circlets studded with silver (`1:9–11`). She recalls her spikenard releasing scent while the king reclined, calling her beloved a pouch of myrrh overnight and En-gedi henna blossoms (`1:12–14`). Mutual praise closes the chapter: dove-eyes (`1:15`), handsome beloved and lush green couch (`1:16`), cedar beams and cypress rafters (`1:17`).
- **Ch. 2 (`2:1–17`):** Sharon crocus and valley lily (`2:1`); lily among thorns (`2:2`); apple tree among forest trees (`2:3`); wine house and banner of love (`2:4`); plea for raisin cakes and apples (`2:5`); left hand beneath head, right hand embracing (`2:6`). First adjuration to daughters of Jerusalem by gazelles/does not to rouse love until it desires (`2:7`). He arrives bounding like a gazelle/stag, standing behind the wall and peering through window and lattice (`2:8–9`). Quoted spring call (`2:10–14`): winter and rain are past, blossoms and song/pruning have come, the turtledove calls, fig trees ripen early figs, flowering vines give scent, and he summons his dove in rock clefts to show her face and voice. Plural plea to catch little foxes ruining blossoming vineyards (`2:15`). Mutual belonging as he grazes among lilies (`2:16`). Call to turn like a gazelle/stag over cleft mountains until day breathes and shadows flee (`2:17`).
- **Ch. 3 (`3:1–11`):** Nighttime search on her bed (`3:1`), through city streets and plazas (`3:2`), past patrolling watchmen (`3:3`), ending in finding and holding him until bringing him to her mother’s house and inner room (`3:4`). Second adjuration refrain (`3:5`). A figure rises from the desert amid fragrant smoke of myrrh, frankincense, and merchant powders (`3:6`). Solomon’s litter escorted by sixty armed Israelite warriors against night terror (`3:7–8`). Palanquin of Lebanon timber with silver pillars, gold backrest/frame, purple seat/cushion, and interior inlaid with love by the daughters of Jerusalem (`3:9–10`). Daughters of Zion are called out to gaze upon King Solomon wearing his mother’s wedding crown (`3:11`).
- **Ch. 4 (`4:1–16`):** Extended praise portrait (`4:1–5`, `4:7`): dove-eyes behind veil, goat-flock hair on Mount Gilead, twin-bearing shorn-ewe teeth, scarlet-thread lips and lovely speech, pomegranate-slice cheek, tower-of-David neck hung with shields, twin-fawn breasts grazing among lilies. Between `4:5` and `4:7`, a speaker resolves to go to the mountain of myrrh and hill of frankincense until day breathes and shadows flee (`4:6`). Summons from Lebanon, Amana, Senir, Hermon, lions’ dens, and leopards’ mountains (`4:8`). She has stolen his heart with one eye-glance and one necklace jewel (`4:9`); her lovemaking surpasses wine and her oils every spice (`4:10`); honeycomb drips from her lips, honey and milk wait under her tongue, and her garments smell of Lebanon (`4:11`). She is a locked garden, locked spring, and sealed fountain (`4:12`), whose shoots form a pomegranate orchard bursting with henna, nard, saffron, calamus, cinnamon, frankincense trees, myrrh, aloes, and finest spices (`4:13–14`), a garden spring and well of living water fed by Lebanon streams (`4:15`). The woman calls north and south winds to blow through her garden so its spices drift out, inviting her beloved to enter his garden and eat its choice fruits (`4:16`).

### Stage 1 Blind Flags Triaged in Stage 2
| Ref | Blind Flag | Stage 2 Source Verdict | Action |
|---|---|---|---|
| `1:2` | Abrupt `him/his` → `your [m.s.]` shift | Authentic Hebrew enallage (`יִשָּׁקֵנִי … דֹדֶיךָ`). | No change |
| `1:4` | `OLV` `Pull me along` sounds rough/tugging; `thrill with joy` slightly tautological; `let us` (`OAV`) vs `We will` (`OLV`/`ODV`) | `מָשְׁכֵנִי` (`draw me`) & `נָגִילָה וְנִשְׂמְחָה` (`exult … be glad`). Both *let us* and *we will* are valid English renderings of cohortatives; `Pull me along` and `thrill with joy` warrant polish. | **Edited `OLV`** (`Draw me close` / `We will exult and be glad in you`) |
| `1:5` | `Black [Dark]` (`OAV`) vs `dark` (`OLV`/`ODV`) + `and lovely` | Coordinating `וְנָאוָה` (`and lovely`, NOT `but`) verified in all 3 tiers. | No change |
| `1:6; 2:5, 7, 15; 3:5` | `[m.p.]` addressing `daughters of Jerusalem` | Verified Late Biblical Hebrew gender neutralization in `Song.xml` (`אַל־תִּרְאוּנִי`, `סַמְּכוּנִי`, `אֶתְכֶם`). | No change |
| `1:7` | `veiled` (`OAV`/`OLV`) vs `veiled stranger` (`ODV`) | Follows MT `כְּעֹטְיָה`; `ODV` conveys social risk idiomatically; note documents `כְּתֹעָה` variant. | No change |
| `1:9` | `my mare [or: a mare]` (`OAV`) vs `a mare` (`OLV`/`ODV`) | MT `לְסֻסָתִי` (1cs suffix or archaic *ḥîreq compaginis*); both options transparently preserved. | No change |
| `1:16` | Back-to-back `yes,` … `Yes,` across line break in `OLV` | Hebrew doubles `אַף … אַף`; varying line 2 to `Indeed,` preserves emphasis while elevating cadence. | **Edited `OLV`** (`Indeed, lush and green is our couch.`) |
| `1:17` | `houses` (pl. `OAV`) vs `dwelling`/`house` (sg. `OLV`/`ODV`) | MT `בָּתֵּינוּ` is poetic plural (`Ncmpc/Sp1cp`); `OAV` exact, `OLV`/`ODV` natural singular. | No change |
| `2:10b, 2:13b` | `OLV` `slip away!` sounds furtive / departing alone vs `ODV` `come out and join me!` | Hebrew `וּלְכִי־לָךְ` (ethical dative, Qere `לָךְ` in `2:13`) is a tender invitation to come away together, not sneak off unobserved. | **Edited `OLV` on BOTH `2:10` & `2:13`** (`—come away!`, keeping exact lock) |
| `2:11` | `ODV` drops `For` (`כִּי`) | Crisp dynamic opening; `OAV`/`OLV` keep `For look,`. | No change |
| `2:12` | `pruning [or: singing]` (`OAV`) vs `song` (`OLV`/`ODV`) | Double entendre `זָמִיר I/II` (`H2158`/`H2159`) documented verbatim in `exegetical_note`. | No change |
| `2:15` | `for [and]` (`OAV`) vs `now that` (`OLV`) vs `while` (`ODV`) | Circumstantial `וְ` (`וּכְרָמֵינוּ סְמָדַר`) rendered naturally across all 3 tiers. | No change |
| `3:11` | Trailing `with` in `OLV` (`in the crown his mother crowned him with`) | Grammatical, intentionally breaks ESV/KJV verbatim *“with the crown with which his mother crowned him”*, preserves cognate play. | No change |
| `4:12` | `are you` (`OAV`/`ODV`) vs 3rd-person `is my sister, my bride` (`OLV`) | Verbless Hebrew clause `גַּן נָעוּל אֲחֹתִי כַלָּה` supports both readings validly. | No change |
| `4:16` | `his choice-things` (`OAV`) vs `its prized fruits` (`OLV`/`ODV`) | Grammatically masc. `גַּן` takes `3ms` `-āw` (`מְגָדָיו`); `OAV` reflects literal suffix, `OLV`/`ODV` natural English `its`. | No change |

---

## 2. Stage 2 — Itemized Surgical Edits Applied (`4` Verses, `OLV` Only)

| File & Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `ch_01.json` (`1:4`) | `literary` | `Pull me along—in your wake let us run!\nThe king has led me inside his inner rooms.\nWe will thrill with joy and be glad in you;\nwe will celebrate your lovemaking more than wine.\nHow deservedly they love you!` | `Draw me close—in your wake let us run!\nThe king has led me inside his inner rooms.\nWe will exult and be glad in you;\nwe will celebrate your lovemaking more than wine.\nHow deservedly they love you!` | Softens rough *“Pull me along”* to tender *“Draw me close”* (`מָשְׁכֵנִי`) and tightens tautological *“thrill with joy”* to *“exult”* (`גִּיל`), preserving clean-room originality and exact 5-line structure. |
| `ch_01.json` (`1:16`) | `literary` | `Look how handsome you are, my beloved—yes, utterly charming!\nYes, lush and green is our couch.` | `Look how handsome you are, my beloved—yes, utterly charming!\nIndeed, lush and green is our couch.` | Eliminates adjacent `yes … Yes,` repetition while honoring Hebrew doubled emphatic `אַף … אַף`. |
| `ch_02.json` (`2:10`) | `literary` | `My beloved answered and called to me:\n“Rise, my darling, my lovely one, and slip away!` | `My beloved answered and called to me:\n“Rise, my darling, my lovely one—come away!` | Replaces furtive *“slip away!”* with faithful, lyrical *“—come away!”* (`וּלְכִי־לָךְ`), preserving the em-dash cadence (clean-room vs. ESV/KJV *“and come away”*) and cross-verse opening quote. |
| `ch_02.json` (`2:13`) | `literary` | `The fig tree ripens its green figs,\nand the flowering vines breathe out their scent.\nRise, my darling, my lovely one, and slip away!` | `The fig tree ripens its green figs,\nand the flowering vines breathe out their scent.\nRise, my darling, my lovely one—come away!` | Exact verbatim lock with `2:10b` following Qere `לָךְ`. |

---

## 3. Hard-Lock & Charter v2.0 Final Audit Checklist

- **Divine Name Hard Lock:** `H3068 = 0`, `H3069 = 0`, `H3050 = 0` (`Song.xml` + `verify_wisdom`); **`0`** occurrences of `YHWH`, `Yahweh`, `LORD`, `Lord`, `Yah`, `God`, `god`, or `gods` in primary tiers across `SNG 1–4`.
- **Grammatical Gender & Number Locks:**
  - `1:4` pausal `בָּךְ`: **`2ms`** (`in you [m.s.]` in `OAV`, documented in note).
  - `1:5` `וְנָאוָה`: **`and lovely`** / **`and comely`** / **`and beautiful`** (never `but`).
  - `2:7` & `3:5` `שֶׁתֶּחְפָּץ`: **`3fs`** agreeing with feminine `הָאַהֲבָה` (`until it [she] desires` in `OAV`).
  - `3:11` `צְאֶינָה וּרְאֶינָה`: explicit **`2fp`** (`[f.p.]` in `OAV`).
  - `4:1–15`: `23` `Sp2fs` suffixes + `4` `2fs` verbs (`4:8–9`) accurately rendered (`4:16` `2fs` wind imperatives also exact).
- **Masoretic *Ketiv/Qere* (`4/4` Verified in Primary Tiers & Notes):** `1:17` (`רחיטנו` / **`רַהִיטֵנוּ`**), `2:11` (`הסתו` / **`הַסְּתָיו`**), `2:13` (`לכי` / **`לָךְ`**), `4:9` (`באחד` / **`בְּאַחַת`**).
- **Verbatim Refrain Locks (`3/3` Exact Across `OAV`, `OLV`, `ODV`):**
  - `2:7 == 3:5`: **TRUE** (`OAV`, `OLV`, `ODV`)
  - `2:17a == 4:6a`: **TRUE** (`OAV`, `OLV`, `ODV`)
  - `2:10b == 2:13b` (stripping opening `“` on `2:10b`): **TRUE** (`OAV`, `OLV`, `ODV`)
- **Pass 2A Apparatus Fixes Preserved Intact (`6/6`):**
  - `1:9` (`Judg 11:37` Ketiv `H7474` / Qere `H7464`) — **INTACT**
  - `2:12` (`זָמִיר I (H2158` / `זָמִיר II (H2159`) — **INTACT**
  - `4:1` (`seven physical features—plus her speech in v. 3`) — **INTACT**
  - `4:8` (`שׁוּר I (H7788` / `שׁוּר II (H7789`) — **INTACT**
  - `4:9` (Swete LXX `ἐν μιᾷ` doublet) — **INTACT**
  - `4:14` (`seven named aromatics`) — **INTACT**
- **Prose / Poetry & Hygiene:** `1:1` prose (`0` `\n`); `60` poetic vv (`1:2–4:16`) exact `\n` parity across all 3 tiers (`>= 2` lines, `0` monocola); `0` straight ASCII quotes; `100%` balanced curly double quotes (incl. cross-verse `2:10–14`); `0` `behold`/`shall`/archaicisms/contractions/`[...]` in `OLV`/`ODV`; `0` doubled words, stray `*`/`_`, ASCII `->`, or internal pipeline meta-language. (`WLC` appears in scholarly apparatus notes solely as the standard manuscript siglum for the Westminster Leningrad Codex.)
- **Edited-Verse Word Ratios (all inside `[0.85, 4.20]`):** `1:4` (`3.00 / 2.71 / 2.79`), `1:16` (`1.88 / 2.00 / 1.88`), `2:10` (`1.70 / 1.40 / 1.90`), `2:13` (`1.77 / 1.69 / 2.38`).
- **`auditor_model` Certification Stamp:** Verified identical across all `4` files (`ch_01.json` .. `ch_04.json`).

---

## 4. Final Automated Verification Output

```text
audit_ot_chapter ch 1: ([], [])
audit_ot_chapter ch 2: ([], [])
audit_ot_chapter ch 3: ([], [])
audit_ot_chapter ch 4: ([], [])
verify_wisdom: {'book': 'SNG', 'chapters': 4, 'verses': 61, 'issues': [], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 60, 'sheol_ok': 0, 'kq_ok': 4, 'kq_total': 4, 'kq_pairs': 4, 'auditor_ok': 4}
ALL FINAL ASSERTIONS PASSED (0 errors, 0 warnings, auditor_ok=4/4)
```

**Final Verdict:** **CERTIFIED — `SNG 1–4` PASSES Pass 3 Two-Stage Blind Back-Translation & Final Certification (`0` errors, `0` warnings, `auditor_ok=4/4`).**
