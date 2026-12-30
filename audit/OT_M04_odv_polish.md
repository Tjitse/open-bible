# OT Batch M04 — `ODV` (`dynamic`) Polish Audit: Isaiah 50–66

- **Scope:** `json/ot/ISA/ch_50.json` through `ch_66.json` (`17` chapters, `283` verses — all `is_poetry: true`)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\ISA\ch_50.json`–`ch_66.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_50.json`–`ch_66.json`:

| State | SHA-256 |
|---|---|
| **Before** | `75382c0883ca2b98a8b431d74401cefbcf122452a12c3052865f2403b80930c1` |
| **After** | `75382c0883ca2b98a8b431d74401cefbcf122452a12c3052865f2403b80930c1` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 11 | 377 | 422 | 315 | -16.4% | -25.4% | 3 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.36–2.90 | 0 / 0 |
| 51 | 23 | 745 | 827 | 630 | -15.4% | -23.8% | 9 → 0 | 8 → 0 | 11 → 0 | 0 | 0 | 1.25–2.69 | 0 / 0 |
| 52 | 15 | 384 | 461 | 333 | -13.3% | -27.8% | 3 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 1.37–2.29 | 0 / 0 |
| 53 | 12 | 403 | 457 | 344 | -14.6% | -24.7% | 5 → 0 | 3 → 0 | 5 → 0 | 0 | 0 | 1.50–2.45 | 0 / 0 |
| 54 | 17 | 494 | 524 | 420 | -15.0% | -19.8% | 5 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 1.57–2.50 | 0 / 0 |
| 55 | 13 | 387 | 430 | 343 | -11.4% | -20.2% | 5 → 0 | 3 → 0 | 6 → 0 | 0 | 0 | 1.35–2.33 | 0 / 0 |
| 56 | 12 | 340 | 373 | 306 | -10.0% | -18.0% | 4 → 0 | 8 → 0 | 4 → 0 | 0 | 0 | 1.30–2.11 | 0 / 0 |
| 57 | 21 | 574 | 661 | 517 | -9.9% | -21.8% | 10 → 0 | 6 → 0 | 5 → 0 | 0 | 0 | 1.55–3.25 | 0 / 0 |
| 58 | 14 | 492 | 546 | 441 | -10.4% | -19.2% | 5 → 0 | 4 → 0 | 10 → 0 | 0 | 0 | 1.71–2.45 | 0 / 0 |
| 59 | 21 | 575 | 693 | 499 | -13.2% | -28.0% | 18 → 0 | 3 → 0 | 12 → 0 | 0 | 0 | 1.29–2.82 | 0 / 0 |
| 60 | 22 | 634 | 746 | 530 | -16.4% | -29.0% | 15 → 0 | 5 → 0 | 15 → 0 | 0 | 0 | 1.33–2.55 | 0 / 0 |
| 61 | 11 | 363 | 415 | 309 | -14.9% | -25.5% | 6 → 0 | 2 → 0 | 7 → 0 | 0 | 0 | 1.50–2.29 | 0 / 0 |
| 62 | 12 | 348 | 404 | 303 | -12.9% | -25.0% | 4 → 0 | 0 → 0 | 5 → 0* | 0 | 0 | 1.28–2.10 | 0 / 0 |
| 63 | 19 | 540 | 590 | 457 | -15.4% | -22.5% | 4 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.56–2.67 | 0 / 0 |
| 64 | 11 | 284 | 333 | 243 | -14.4% | -27.0% | 4 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.50–2.23 | 0 / 0 |
| 65 | 25 | 734 | 895 | 673 | -8.3% | -24.8% | 16 → 0 | 3 → 0 | 10 → 0 | 0 | 0 | 1.35–2.71 | 0 / 0 |
| 66 | 24 | 754 | 911 | 675 | -10.5% | -25.9% | 9 → 0 | 5 → 0 | 6 → 0 | 0 | 0 | 1.47–2.17 | 0 / 0 |
| **TOT** | **283** | **8,428** | **9,688** | **7,338** | **-12.9%** | **-24.3%** | **125 → 0** | **68 → 0** | **106 → 0*** | **0** | **0** | **1.25–3.25** | **0 / 0** |

*\*Quote-aware sentence count is `0` (`ISA 62:4` comprises three distinct sentences ending inside closing curly quotes: `...“Desolation.”` [11w], `...“Married.”` [14w], and `Yahweh delights...` [9w]).*

---

## 3. Notable Before / After Samples

- **ISA 53:4–6** (Suffering Servant Song IV — substitutionary atonement stripped of padding, classic cadence sharpened; `his own way`, `Yahweh laid on him`, `iniquity`, `pierced`, `crushed`, `wounds` preserved):
  - **53:4 Before:** Yet in reality, it was our own infirmities he lifted onto himself, / and our own pains he shouldered and carried! / All the while, we assumed he was under a divine plague, / struck down by God and punished in disgrace.
  - **53:4 After:** Yet it was our sicknesses he bore. / Our pains he carried. / Still we considered him plague-stricken, / struck by God, and afflicted.
  - **53:5 Before:** Yet he was pierced through because of our rebellions / and crushed beneath the weight of our guilt; / the discipline that secured our peace fell squarely on him, / and through his wounds we receive healing.
  - **53:5 After:** He was pierced for our transgressions. / He was crushed for our iniquities. / The punishment that brought our peace lay on him. / By his wounds we are healed.
  - **53:6 Before:** Every one of us drifted off like lost sheep, / each person choosing his own selfish road; / and Yahweh brought down upon him / the crushing guilt of us all.
  - **53:6 After:** All of us wandered off like sheep. / Each turned to his own way. / And Yahweh laid on him / the iniquity of us all.

- **ISA 53:10–12** (restored exact `guilt offering` for `אָשָׁם`, forensic `justify many` for `יַצְדִּיק ... לָרַבִּים`, and `bore the sin of many` + `intercedes for transgressors`, echoing `transgressions`/`transgression`/`transgressors` across `53:5, 8, 12`):
  - **53:10 Before:** Yet it was Yahweh’s sovereign purpose to crush him and lay deep grief upon him; / when he yields his life as a reparation offering for sin, / he will see his own offspring and live on for abundant days, / and Yahweh’s saving plan will flourish through his hand.
  - **53:10 After:** Yet it was Yahweh’s will to crush him and make him suffer. / When his life is laid down as a guilt offering, / he will see his offspring and prolong his days. / Yahweh’s purpose will prosper through his hand.
  - **53:11 Before:** Looking beyond his soul’s agonizing labor, he will see its harvest and be deeply satisfied; / through his intimate knowledge, my righteous servant will set many people right, / for he himself will shoulder their guilt.
  - **53:11 After:** After the anguish of his soul, he will see and be satisfied. / By his knowledge my righteous servant will justify many. / He himself will bear their iniquities.
  - **53:12 Before:** For this reason I will grant him a victorious share among the great, / and he will divide the spoils alongside the mighty; / because he willingly poured out his very life to death / and allowed himself to be counted among lawbreakers— / yet he carried the sin of many people / and continually pleads on behalf of the rebellious.
  - **53:12 After:** So I will give him a portion with the great. / He will divide the spoils with the strong. / He poured out his life to death / and was counted with transgressors. / Yet he bore the sin of many / and intercedes for transgressors.

- **ISA 61:1–2** (Jubilee herald oracle — preserved `Spirit of Sovereign Yahweh`, `good news to the poor`, and restored exact `year of Yahweh’s favor`):
  - **61:1 Before:** The Spirit of Sovereign Yahweh is on me, / because Yahweh has anointed me / to carry good news to the humble and poor; / he sent me to heal the wounds of the broken in heart, / to declare release to every captive, / and to throw wide the cell doors for the imprisoned;
  - **61:1 After:** The Spirit of Sovereign Yahweh is on me, / because Yahweh has anointed me / to proclaim good news to the poor. / He sent me to bind up the brokenhearted, / to proclaim freedom to the captives, / and wide-open doors for the prisoners,
  - **61:2 Before:** to declare the year of Yahweh’s gracious welcome / and the day of our God’s retribution, / to comfort everyone who grieves;
  - **61:2 After:** to proclaim the year of Yahweh’s favor / and the day of our God’s vengeance, / to comfort all who mourn,

- **ISA 55:7** (restored singular masculine `his` matching Hebrew `אִישׁ אָוֶן` and `דַּרְכּוֹ` / `מַחְשְׁבֹתָיו`):
  - **Before:** Let the wicked walk away from their twisted ways, / and let wrongdoers abandon destructive plans; / let them turn back to Yahweh so that he may pour out compassion on them— / back to our God, who delights to forgive lavishly!
  - **After:** Let the wicked forsake his way, / and the unrighteous man his thoughts. / Let him return to Yahweh for compassion. / Return to our God, for he forgives abundantly.

- **ISA 62:5** (restored `virgin` for `בְּתוּלָה` and `sons` for `בָּנָיִךְ` per MT/note):
  - **Before:** Just as a young man joyfully marries a young woman, / so your returning children will claim and cherish you; / and just as a bridegroom delights over his bride, / so your God will delight over you!
  - **After:** As a young man marries a virgin, / so your sons will marry you. / As a bridegroom rejoices over his bride, / so your God will rejoice over you.

- **ISA 65:17** (crisp new creation climax matching 2 Pet 3:13 / Rev 21:1):
  - **Before:** Look what I am doing! I am creating new heavens / and a new earth! / The pain of the former things will never again be remembered / or even cross anyone’s mind!
  - **After:** Look, I am creating new heavens / and a new earth. / The former things will not be remembered / or come to mind.

- **ISA 66:24** (sobering judicial inclusio matching Mark 9:48):
  - **Before:** “Then the worshipers will go outside and see the dead bodies of the people / who rebelled against me; / for the worm that devours them will never die, / and the fire that burns them will never be put out; / they will remain a scene of horror and loathing to all humanity!”
  - **After:** “Then they will go out and see the corpses / of the people who rebelled against me. / Their worm will not die. / Their fire will not be put out. / They will be a loathing to all humanity.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)` (chs 50–66):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py ISA` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`66` chapters, `1,291` verses, `auditor_model: 66/66`, `H3068=425, H3069=25, H3050=4 | OAV YHWH=450, OLV Yahweh=450, ODV Yahweh=450`, `Poetry: 1163`, `Sheol: 10/10`, `K/Q noted: 49/49 (53 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (0 deficits across all 283 verses).
- **Compound `Sovereign Yahweh` (`H136+H3069`):** **PASS** (`50:4, 5, 7, 9`; `52:4`; `56:8`; `61:1, 11`; `65:13, 15`).
- **Locked `Yahweh of armies` (`H3068+H6635`):** **PASS** (`51:15`, `54:5`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Contractions:** **`0`** (all 283 verses are `is_poetry: true`).
- **Poetry `\n` Parity (chs 50–66):** **283/283 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **100% balanced** across every chapter (`0` unclosed, `0` negative depth).
- **Speech-boundary Quote Parity vs. `OLV`:** Verified (`50:3`, `66:6`, `66:13` aligned to `OLV`; `61:3` preserves a single title quote around `“Oaks of Righteousness,”` with `planted by Yahweh` as crisp apposition).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.25–3.25`** (strictly inside bounds on every verse).
- **Stiff Bible-ese openers:** `0` conjunctional `For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Thus says` (`54:7` `For a brief moment` and `62:1` `For Zion’s sake` / `For Jerusalem’s sake` are natural prepositional phrases, not stiff conjunctions).
- **Special locks preserved:** `52:14` (MT 2s `at you` + `any man`), `53:4–12` (exact substitutionary atonement verbs), `57:9` (`Sheol`), `61:1–2` (`Spirit of Sovereign Yahweh`, `good news to the poor`, `year of Yahweh’s favor`), `62:5` (`virgin`, `sons`), `65:17` (`new heavens` / `new earth`), `66:1–2, 22–24`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| ISA 52:14 | disfigured beyond any man | מִשְׁחַת מֵאִישׁ | I anointed (1QIsaᵃ) / without glory (LXX) | Hapax `מִשְׁחַת` (H4893a); MT yields “disfigured,” while 1QIsaᵃ reads `משחתי` (“I anointed”). |
| ISA 53:8 | stricken for my people’s transgression | מִפֶּשַׁע עַמִּי נֶגַע לָמוֹ | led to death (LXX Vorlage למות) | Poetic suffix `לָמוֹ` (“to them” / singular “to him”) vs. LXX `ἤχθη εἰς θάνατον`. |
| ISA 53:10 | laid down as a guilt offering | אִם־תָּשִׂים אָשָׁם נַפְשׁוֹ | reparation offering / restitution sacrifice | `אָשָׁם` (H817) invokes Lev 5:14–6:7; `guilt offering` preserves classic Messianic anchor clarity. |
| ISA 53:11 | he will see and be satisfied | יִרְאֶה יִשְׂבָּע | he will see light and be satisfied (1QIsaᵃ/ᵇ, LXX) | MT omits direct object; Qumran scrolls and LXX supply `אוֹר` / `φῶς` (“light”). |
| ISA 59:20 | to Zion, to those in Jacob who turn from rebellion | לְצִיּוֹן וּלְשָׁבֵי פֶשַׁע בְּיַעֲקֹב | out of Zion ... turn ungodliness from Jacob (Rom 11:26) | Preserves MT `לְצִיּוֹן` while noting LXX/Pauline citation shift in `exegetical_note`. |
| ISA 61:1 | wide-open doors for the prisoners | וְלַאֲסוּרִים פְּקַח־קוֹחַ | recovery of sight for the blind (LXX / Luke 4:18) | Reduplicated hapax `פְּקַח־קוֹחַ` (H6495) denotes wide-opening of prison (MT) or eyes (LXX). |
| ISA 63:9 | In all their distress, he was distressed | בְּכָל־צָרָתָם לוֹ צָר | there was no adversary / neither envoy nor angel (Ketiv `לא`, LXX) | Primary tiers follow Masoretic Qere `לוֹ` (“to him”). |
| ISA 65:16 | the God of truth | בֵּאלֹהֵי אָמֵן | the God of Amen | Hebrew `אָמֵן` (H543) links directly to LXX `τὸν θεὸν τὸν ἀληθινόν` and Rev 3:14 `ὁ Ἀμήν`. |

---

## Note-vs.-ODV Flags

None. `0` `exegetical_note` entries across Isaiah 50–66 explicitly quote or name `ODV`/`dynamic`, and all doctrinal, lexical, and Ketiv/Qere notes align faithfully with the polished `ODV` text (`53:10` `guilt offering`, `53:11` `justify`, `57:9` `Sheol`, `62:5` `virgin`/`sons`, `63:9` Qere `he was distressed`, `65:16` `God of truth`, `66:17` Qere `the one in the center`).
