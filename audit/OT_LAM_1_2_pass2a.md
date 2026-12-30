# Pass 2A Fidelity Audit — Lamentations (`LAM`) Chapters 1–2

> **Scope:** `LAM 1–2` (`44` poetic verses, `756` WLC/OSHB tokens: `ch 1 = 375`, `ch 2 = 381`).  
> **Governance:** `CHARTER.md` v2.0 & `data/ot/LAM/brief_LAM.md`. `auditor_model` left `""` for Pass 3.  
> **Final Gate:** `export_bible.audit_ot_chapter("LAM", 1, src, tr)` → **`([], [])`**; `export_bible.audit_ot_chapter("LAM", 2, src, tr)` → **`([], [])`**.

---

## 1. Hard-Lock & Apparatus Verification

| Check | Result | Verified Detail |
|---|---|---|
| **Poetry Lock** | **PASS** | `44/44` (`100%`) `is_poetry: true`; exact `\n` line parity across `OAV`/`OLV`/`ODV` on every verse. |
| **`H3068` (`יְהֹוָה`)** | **PASS** | `7×` ch 1 (`vv. 5, 9, 11, 12, 17, 18, 20`) + `7×` ch 2 (`vv. 6, 7, 8, 9, 17, 20, 22`) = `14×`. Exact `YHWH` (`OAV`) / `Yahweh` (`OLV`/`ODV`); zero `LORD`. |
| **`H136` (`אֲדֹנָי`)** | **PASS** | `3×` ch 1 (`vv. 14, 15 bis`) + `7×` ch 2 (`vv. 1, 2, 5, 7, 18, 19, 20`) = `10×`. Exact standalone `Lord` across all three tiers. |
| **Masoretic *Ketiv/Qere* (`6/6`)** | **PASS** | All `6` pairs (`1:6 מן־בת / מִבַּת`, `1:11 מחמודיהם / מַחֲמַדֵּיהֶם [Yathir]`, `1:18 עמים / הָעַמִּים`, `2:2 לא / וְלֹא`, `2:14 שביתך / שְׁבוּתֵךְ`, `2:19 בליל / בַלַּיְלָה`) follow *Qere* in primary tiers and cite both `Ketiv` and `Qere` in `exegetical_note`. |
| **Acrostic Sequences** | **PASS** | Programmatically confirmed: `ch 1` = standard **`ע–פ`** (`1:16 ע`, `1:17 פ`); `ch 2` = transposed **`פ–ע`** (`2:16 פ`, `2:17 ע`). `4QLam` (`4Q111`, col. III) note at `1:17` and `2:16` confirmed accurate (`1:17` *Pe* precedes `1:16` *Ayin*). |
| **Swete `LXX-B` Quotes & Superscription** | **PASS** | `1:1` Greek prose superscription documented **notes-only** (not in primary tiers). Every quoted Greek reading in `ch 1–2` verified against `data/ot/LAM/ch_01..02.json` `lxx_text` (3 isolated phrase quotes use standard acute vs. running-clause grave: `1:6 ὡς κριοί`, `1:16 Ὁ ὀφθαλμός μου`, `1:21 Ἀκούσατε δή`). `2:16 Ἄιν` / `2:17 Φή` heading mismatch verified verbatim. |
| **Hapax / OT Frequency Claims** | **PASS** | Programmatically verified across full WLC `data/ot/`: **1× OT** (`H4868 1:7`, `H5206 1:8`, `H8244 1:14`, `H5743 2:1`, `H7900 2:6`, `H4065 2:14`, `H6314 2:18`, `H2949 2:20`); **2× OT** (`H8276 1:14` + `Job 40:17`; `H5010 2:7` + `Ps 89:40`; `H8386`/`H592 2:5` + `Isa 29:2`). `H4032` (`8×`) vs. `H4033` (`11×`) confirmed at `2:22`; `H5541` (`Ps 119:118`) confirmed at `1:15`. |
| **Typography & Note Hygiene** | **PASS** | `0` ASCII quotes, `100%` balanced curly quotes (`2:17` note has 3 matched `‘…’` pairs + plural possessive `enemies’`), `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`). |
| **`word_ratio`** | **PASS** | All `44` verses within `[0.85, 4.20]` across all three tiers. |
| **`auditor_model`** | **PASS** | `""` in both `ch_01.json` and `ch_02.json`. |

---

## 2. Itemized Surgical Edits Applied (`9` Replacements Across `8` Verses)

### `translations/ot/LAM/ch_01.json` (`3` edits)
1. **`LAM 1:13` (`literary`)**: `into my bones, and it overpowered them.` → **`into my bones, and he overpowered them.`**  
   *Reason:* `וַיִּרְדֶּנָּה` is `3ms` (`HVqw3ms/Sp3fs`), agreeing with Yahweh (`שָׁלַח`, `3ms`), not feminine `אֵשׁ` (compare `2:3` `אֵשׁ לֶהָבָה אָכְלָה`, `3fs`).
2. **`LAM 1:16` (`dynamic`)**: `for the enemy has overwhelmed us.` → **`for the enemy has prevailed.`**  
   *Reason:* `כִּי גָבַר אוֹיֵב` carries no `1cp` object suffix (`"us"`), and Lady Zion speaks strictly in `1cs` (`I`, `my eyes`, `my life`, `my children`) throughout the stanza.
3. **`LAM 1:19` (`literary`)**: `to keep their lives intact.` → **`to restore their lives.`**  
   *Reason:* Restores fidelity to the Hiphil idiom `וְיָשִׁיבוּ אֶת־נַפְשָׁם` (`שׁוּב` H7725 + `נֶפֶשׁ` H5315) and preserves the deliberate echo of `1:11` (`to restore life`) and `1:16` (`one-restoring my life`).

### `translations/ot/LAM/ch_02.json` (`6` edits)
4. **`LAM 2:3` (`exegetical_note`)**: `Codex Leningradensis preserves an unusual pointing on בָּחֳרִי (with qamets under bet before chatef-qamets) paired with the noun אַף (‘anger’, H639).` → **`Codex Leningradensis marks בָּֽחֳרִי with an anomalous meteg under the bet (qamets-hatuf before chatef-qamets, without maqqef; compare Exod 11:8 בָּחֳרִי־אָף), paired here with the noun אַף (‘anger’, H639).`**  
   *Reason:* *Qamets-hatuf* before *chatef-qamets* is standard in `בָּחֳרִי` (`Exod 11:8`, `1 Sam 20:34`, `Isa 7:4`, `2 Chr 25:10`); what `Lam.xml` flags (`n="n"`) is the anomalous *meteg* (`0x5bd`) and lack of *maqqef* before `אַף`.
5. **`LAM 2:11` (`literary`)**: `my bile is poured out on the ground` → **`my liver is poured out on the ground`**  
   *Reason:* `כְּבֵדִי` (`כָּבֵד` H3516) strictly denotes `liver`, not `bile` (`מְרֵרָה` H4846, e.g. `Job 16:13`); also removes a commercial-translation echo (RSV/NRSV).
6. **`LAM 2:14` (`analytical`)**: `to restore your fortunes,` → **`to turn-back your captivity,`**  
   *Reason:* Restores hyper-literal `OAV` alignment with `לְהָשִׁיב שְׁבוּתֵךְ` (*Qere* `שְׁבוּתֵךְ`, H7622; LXX `τοῦ ἐπιστρέψαι αἰχμαλωσίαν σου`), matching tier hierarchy (`OLV` already renders `to turn back your captivity`).
7. **`LAM 2:15` (`analytical`)**: `“Is this the city of which they said, ‘Perfection of beauty,` → **`“Is this the city of which they used-to-say, ‘Perfection of beauty,`**  
   *Reason:* `שֶׁיֹּאמְרוּ` is `Qal Yiqtol 3mp` (habitual/iterative imperfect), not simple past *qatal*.
8. **`LAM 2:15` (`exegetical_note`)**: `Their taunt quotes Jerusalem’s proud Zion hymns verbatim—combining כְּלִילַת יֹפִי (‘perfection of beauty’, Ps 50:2) with מָשׂוֹשׂ לְכָל־הָאָרֶץ (‘joy of all the earth’, Ps 48:3 [Eng. 48:2])—` → **`Their taunt echoes Jerusalem’s proud Zion hymns—combining כְּלִילַת יֹפִי (‘perfection of beauty’, echoing מִכְלַל־יֹפִי in Ps 50:2) with מָשׂוֹשׂ לְכָל־הָאָרֶץ (‘joy of all the earth’, echoing מְשׂוֹשׂ כָּל־הָאָרֶץ in Ps 48:3 [Eng. 48:2])—`**  
   *Reason:* Verified against WLC `data/ot/PSA/`: `Ps 50:2` reads `מִכְלַל־יֹפִי` (not `כְּלִילַת יֹפִי`) and `Ps 48:3` reads `מְשׂוֹשׂ כָּל־הָאָרֶץ` (without `לְ`). Not a verbatim quotation.
9. **`LAM 2:16` (`dynamic`)**: `they hiss and bare their teeth,` → **`they hiss and grind their teeth,`**  
   *Reason:* `וַיַּחַרְקוּ־שֵׁן` (`חָרַק` H2786) strictly means `gnash / grind teeth` (in rage/mockery), not `bare their teeth`.

---

## 3. Non-Blocking Observations (For Pass 3 Awareness)
- `LAM 1:10` token 17 `לָךְ` is tagged `HR/Sp2fs` in `morphhb`, while context and LXX (`εἰς ἐκκλησίαν σου`) confirm pausal `2ms` (`לְךָ`) — already accurately explained in the `1:10` note.
- `LAM 2:7` `LXX-B` reads `συνέτριψεν ἐν χειρὶ αὐτοῦ` (`shattered with his own hand`) vs. MT `הִסְגִּיר בְּיַד־אוֹיֵב` (`delivered into the hand of the enemy`), alongside omitting `Κυρίου` (noted).
- `LAM 2:22` `LXX-B` shifts `תִּקְרָא` (`2ms`) to `Ἐκάλεσεν` (`3ms`) and reads `כֻּלָּם` (`πάντας`) for MT `כִלָּם` (`finished them off`); already notes `παροικίας μου` (`H4033`/`H4032`).
- `LAM 1:6`, `1:16`, `1:21` isolated Greek phrase citations normalize Swete's running-clause graves (`κριοὶ`, `ὀφθαλμὸς`, `δὴ`) to standard citation acutes (`κριοί`, `ὀφθαλμός`, `δή`).
