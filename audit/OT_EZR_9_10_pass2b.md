# Pass 2B Audit Report — Ezra (`EZR`) Chapters 9–10

- **Scope:** `EZR 9–10` (`59` prose verses, `751` WLC/OSHB tokens: `286` in ch. 9, `465` in ch. 10 — **final batch of `Ezra`**)
- **Stage:** Pass 2B (Literary Polish, 3-Tier Register Separation & Clean-Room Audit)
- **Target files polished:**
  - `translations/ot/EZR/ch_09.json` (`15` vv — `auditor_model` left `""` for Pass 3)
  - `translations/ot/EZR/ch_10.json` (`44` vv — `auditor_model` left `""` for Pass 3)
- **Governance:** `CHARTER.md` v2.0, `data/ot/EZR/brief_EZR.md`, `data/ot/glossary_historical.json`

---

## 1. Automated Gate Verification (Post-Edit)

| Check | `EZR 9` | `EZR 10` | Result |
|---|---:|---:|:---:|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | PASS |
| Verses / `is_poetry: false` / `\n` | `15 / 15 / 0` | `44 / 44 / 0` | PASS |
| `H3068` (`OAV` `YHWH` / `OLV`+`ODV` `Yahweh` / `LORD`) | `3 / 3 / 0` | `1 / 1 / 0` | PASS |
| `H430` (*ʾĕlōhîm*) / `H426` / `H136` | `11 / 0 / 0` | `8 / 0 / 0` | PASS |
| Ketiv/Qere (*Qere* followed; both cited in note) | `0 / 0` | `7 / 7` (`10:2, 12, 29, 35, 37, 43, 44`) | PASS |
| Word-count ratio `[0.85, 4.20]` (all tiers, all vv) | `15/15` (`[1.46, 2.60]`) | `44/44` (`[1.00, 3.00]`) | PASS |
| Short verses (`<= 4` tok; `10:20, 32, 35–42`) | — | `10/10` (`[1.00, 2.25]`) | PASS |
| `OLV` zero `behold`, `shall`, contractions, `[...]` | `0` hits *(fixed `9:10, 14, 15`)* | `0` hits | PASS |
| `ODV` zero `shall`, contractions, `[...]` | `0` hits | `0` hits | PASS |
| Curly quotes only, 0 straight quotes, 0 stray `*`/`_`, 0 doubled words | `0` issues | `0` issues | PASS |
| Chapter-level double-quote balance (`OAV`/`OLV`/`ODV`) | `2/2` (`9:1–2, 6–15`) | `3/3` (`10:2–4, 10–11, 12–14`) | PASS |
| Single-quote balance (all tiers & all `exegetical_note` fields) | `0` errors | `0` errors | PASS |
| Zero Qumran/DSS citations & zero internal meta-language | `0` hits | `0` hits | PASS |
| `auditor_model` left unstamped for Pass 3 | `""` | `""` | PASS |

*(Note: the 4 occurrences of `'LORD'` inside `exegetical_note` at `9:5, 8, 15` and `10:11` appear solely in quotation marks explaining the traditional English substitution rejected in the main tiers, per `CHARTER.md` §5.1.)*

### Pass 2A Lock Verification
- **`9:6–15` (Ezra’s penitential prayer):** Strictly `is_poetry: false`, `0` `\n`; elevated prose cadence polished and freed of ESV echoes.
- **`9:8` (*tent peg* & *brighten our eyes*):** Preserved across all three tiers (`OAV`: *tent-peg*, `OLV`: *firm tent peg*, `ODV`: *sturdy tent peg*; all three: *brighten our eyes*).
- **`9:9–10` (`עָזַב` verbal echo):** Preserved in `OLV` (*not forsaken us* / *forsaken your commandments*) and `ODV` (*not abandoned us* / *abandoned your commands*).
- **`10:4` (masculine `2ms` `עִמָּךְ`):** Preserved across all three tiers (*with you* / *behind you* addressed to Ezra).
- **`10:8` (`יָחֳרַם`):** Preserved (*put-under-the-ban [forfeited]* / *forfeited* / *confiscated*).
- **`10:14` (`אַף` `H639`):** Preserved (*anger* across all three tiers).
- **`10:15` (`אַךְ`):** Preserved (*Only* across all three tiers).
- **`10:2, 12, 29, 35, 37, 43, 44` K/Q:** All `7/7` follow *Qere* across all three tiers with both *Ketiv* and *Qere* cited in `exegetical_note` (incl. `10:2` `עולם`/`עֵילָם`).

---

## 2. Summary of Surgical Pass 2B Edits

### `translations/ot/EZR/ch_09.json` (`15` edits, `28` lines modified)
| Ref | Tier | Change | Rationale |
|---|:---:|---|---|
| `9:1` | `OLV`/`ODV` | `After these things had been done…` → `When these matters were finished…`; `ODV` `Once all this was finished…` | Eliminated ESV opening echo; kept `בָּדַל` *separated* and tighter diction |
| `9:2` | `OLV`/`ODV` | Refreshed clause flow (`daughters from among them`, `has been first in this unfaithfulness`); `ODV` `married daughters from these peoples` | Removed ESV `"has been foremost"` echo; retained `יַד` (*hand*), `זֶרַע` (*seed* / *offspring*) |
| `9:3` | `OLV`/`ODV` | `As soon as I heard… pulled hair` → `When I heard… plucked hair`; `ODV` `completely devastated` → `completely stunned` | Eliminated ESV `"As soon as I heard"` echo; closer to `מְשׁוֹמֵם` |
| `9:4` | `OLV` | `returned exiles` → `exiles` | Closer to MT `הַגּוֹלָה` (no added *returned*); differentiates `OLV` from `ODV` |
| `9:5` | `OLV`/`ODV` | `At the evening offering… fell upon my knees and spread out my hands` → `When the evening offering came… sank to my knees and spread out my palms`; `ODV` dropped `posture of` | Eliminated ESV echo; restored `כַּפַּי` (*palms*) in `OLV` and tightened `ODV` |
| `9:6` | `OLV`/`ODV`/`note` | Recast `OLV` (`filled with shame and disgrace… climbed above our heads… towers up`); `ODV` `to the sky` → `to the heavens`; `note` `...` → `…` | Eliminated ESV `"risen higher than our heads / mounted up to the heavens"` echo; aligned `ODV` `שָׁמַיִם` (`H8064`); clean Unicode ellipsis |
| `9:7` | `OLV`/`ODV` | Recast `OLV` (`Since the days of our fathers… surrendered into the hand… public disgrace`); `ODV` tightened closing clause | Eliminated near-verbatim ESV phrasing while keeping `fathers` vs. `ancestors` and `into the hand` |
| `9:8` | `OLV`/`ODV` | Polished `OLV` (`favor has come… firm tent peg… servitude`); `ODV` `firm foothold` → `sturdy tent peg` + purpose clause `so that our God can brighten our eyes` | Eliminated ESV `"favor has been shown"` echo; aligned `tent peg` lock and purpose syntax across all 3 tiers |
| `9:9` | `OLV`/`ODV` | Recast `OLV` (`Though we are slaves… poured out steadfast love… sheltering wall`); `ODV` `protective shelter` → `sheltering wall` | Eliminated ESV echo; kept `forsaken` echo with `9:10` and concrete `גָּדֵר` (*wall*) |
| `9:10` | `OLV`/`ODV` | **`what shall we say` → `what will we say`** (dropped `O`); `ODV` `what can we even say… commands—` | **Pass 2B gate fix: removed forbidden `shall` in `OLV`**; smooth lead-in to `9:11` |
| `9:11` | `OLV`/`ODV` | Recast `OLV` (`through your servants the prophets: ‘The land… defiled… from one end to the other`); tightened `ODV` | Removed ESV echo and redundant `by their abominations with which` |
| `9:12` | `OLV` | `Therefore do not give… prosperity… leave it` → `So now do not give… well-being… hand it down` | Removed ESV echo; preserved concrete `eat the good of the land` |
| `9:13` | `OLV` | `come upon us… seeing that… given us such a remnant` → `overtaken us… though… granted us an escaped remnant like this` | Eliminated near-verbatim ESV phrasing; preserved `פְּלֵיטָה` nuance |
| `9:14` | `OLV`/`ODV` | **`shall we again break` → `will we once again break`**; `ODV` tightened (`turn around and break… wiped us out completely`) | **Pass 2B gate fix: removed forbidden `shall` in `OLV`**; eliminated ESV echo |
| `9:15` | `OLV`/`ODV` | **`Behold, we are before you` → `Here we are before you`** (dropped `O`); `ODV` `Here we stand` → `Here we are` | **Pass 2B gate fix: removed forbidden `Behold` in `OLV`**; removed `stand… stand` repetition in `ODV` |

### `translations/ot/EZR/ch_10.json` (`20` edits, `25` lines modified)
| Ref | Tier | Change | Rationale |
|---|:---:|---|---|
| `10:1` | `OLV`/`ODV` | Recast `OLV` (`vast assembly gathered to him from Israel—men, women, and children`); `ODV` `wept bitterly` → `wept deeply` | Eliminated verbatim ESV sentence; differentiated `OLV`/`ODV` closing verb |
| `10:2` | `OLV` | `addressed Ezra… married foreign women… in spite of this` → `spoke up and said to Ezra… brought home foreign wives… concerning this` | Eliminated ESV echo; reflected `וַנֹּשֶׁב` (*brought home*) |
| `10:3` | `OLV`/`ODV` | `put away` → `send away`; `commandment` → `command`; `ODV` `in accordance with the law` → `just as the law instructs` | Eliminated ESV echo; matched `לְהוֹצִיא` and natural contemporary `ODV` register |
| `10:4` | `OLV`/`ODV` | `Arise, for it is your task… do it!` → `Rise up, for this matter rests with you… act!`; `ODV` tightened | Eliminated ESV echo; preserved masculine `2ms` (`עִמָּךְ`) |
| `10:5` | `OLV` | Recast `OLV` (`put the leaders of the priests… under oath to act according to this word; and they swore`) | Eliminated verbatim ESV phrasing; mirrored `שָׁבַע` wordplay |
| `10:6` | `OLV` | `withdrew from before` → `left the front of`; tighter two-sentence cadence | Removed ESV echo and clunky `neither… nor` participial tail |
| `10:7` | `OLV` | Recast `OLV` (`a proclamation was sent out through Judah and Jerusalem to all the exiles, summoning them to gather`) | Eliminated verbatim ESV sentence |
| `10:8` | `OLV` | `banned` → `separated`; `by order of` → `by decision of`; smooth indirect clause | Eliminated ESV echo; echoed `בָּדַל` (*separated*) and retained *forfeited* |
| `10:9` | `OLV` | Recast `OLV` (`Within three days… trembling over the crisis and from the heavy rains`) | Eliminated ESV echo; honored plural `גְּשָׁמִים` (*heavy rains*) |
| `10:10` | `OLV` | `stood up and said… and so increased` → `rose and addressed them… adding still more to` | Eliminated ESV echo; tighter pacing |
| `10:11` | `OLV` | `make confession… do his will` → `give confession… carry out his will` | Eliminated ESV echo; echoed `תְּנוּ תוֹדָה` idiom literally |
| `10:12` | `OLV` | `It is so; we must do as you have said` → `Yes, it is right—we must do according to your word` | Eliminated ESV echo; mirrored singular `Qere` `כִּדְבָרְךָ` |
| `10:13` | `OLV` | Recast `OLV` (`Yet the crowd is large… season of heavy rains; we have no strength to remain standing outside… multiplied our transgression`) | Eliminated verbatim ESV phrasing; restored `וְאֵין כֹּחַ` and `הִרְבִּינוּ לִפְשֹׁעַ` |
| `10:14` | `OLV`/`ODV` | Polished `OLV` (`on behalf of… appear at appointed times… regarding this matter turns away`); differentiated `ODV` (`act for the whole crowd… scheduled time`) | Eliminated ESV echo and `OLV`/`ODV` overlap; kept `anger` (`H639`) in all tiers |
| `10:15` | `OLV`/`note` | `opposed this… supported` → `stood against this… aiding`; `note` `...` → `…` | Eliminated verbatim ESV phrasing; preserved `Only` and clean Unicode ellipses |
| `10:16` | `OLV` | Recast `OLV` (`The exiles did so… appointed men… according to each family line, all designated by name… convened to investigate`) | Eliminated ESV phrasing and doubled `fathers’ houses` repetition |
| `10:17` | `OLV` | `had come to the end of` → `had concluded their review of` | Eliminated verbatim ESV phrase |
| `10:18` | `OLV` | `Now there were found some of` → `Among the sons of the priests, the following were found to have` | Replaced stiff passive with clear, dignified prose |
| `10:19` | `OLV` | `They pledged themselves to put away` → `They gave their hand as a pledge to send away` | Eliminated verbatim ESV sentence; preserved `וַיִּתְּנוּ יָדָם` idiom |
| `10:44` | `OLV` | `had wives by whom they had children` → `had wives by whom children had been born` | Differentiated from ESV/NIV phrasing with sober closing cadence |

---

## 3. Clean-Room & Book-Completion Readiness
- **Three-tier separation:** Distinct across all narrative and prayer verses (`9:1–15; 10:1–19, 44`); proper-name list verses (`10:20–43`) preserve clean, faithful MT/*Qere* names with safe short-verse word-count ratios (`[1.00, 2.25]`).
- **Final Ezra batch status:** With `EZR 9–10` passing Pass 2B, all 10 chapters of `Ezra` are ready for final Pass 3 certification on chs. 9–10 (leaving `auditor_model: ""` unstamped here as instructed).
