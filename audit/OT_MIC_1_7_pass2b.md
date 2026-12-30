# Pass 2B Literary / Clean-Room Audit Report — Micah (`MIC 1–7`)

**Scope:** Entire book of Micah (`7` chapters · `105` verses · `1,396` WLC/OSHB tokens)  
**Stage:** Pass 2B (Literary Cadence, Prophetic Craft & Clean-Room Originality)  
**Status:** Complete — **`17` surgical edits applied** (`16` `OLV`, `1` `ODV`); **`auditor_model: ""`** intentionally preserved for Pass 3.

---

## 1. Automated Gate Verification (Post-Edit)

| Gate | Result |
|---|---|
| `export_bible.audit_ot_chapter("MIC", ch, src, tr)` (`ch 1–7`) | **`([], [])` on all 7 chapters** |
| `verify_minor_prophets.verify_book("MIC")` | **`0` non-auditor issues, `0` warnings, `0` info** (`7` expected `missing auditor_model` for Pass 3) |
| Divine names (`H3068=39`, `H3069=1`, `H3050=0`) | **`40/40` exact per-verse parity** (`OAV`: `YHWH`, `OLV`/`ODV`: `Yahweh`; `0` `LORD`) |
| `MIC 1:2` compound `אֲדֹנָי יְהוִה` | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` (preserved) |
| Prose vs. poetry | `1:1` prose (`0` `\n`) · `104` poetic vv (exact `\n` parity across all 3 tiers) |
| Masoretic *Ketiv/Qere* | **`4/4`** (`1:3`, `1:8`, `1:10`, `3:2`) — primary tiers follow *Qere*; notes document both |
| Versification `[EV]` tags | `4:14` → `5:1`, `5:1–14` → `5:2–15` (all `15` verified) |
| Typography & hygiene | `0` ASCII quotes · balanced curly quotes (including multi-verse speeches `1:6–7`, `2:3–5`, `2:7–11`, `2:12–13`, `3:1–4`, `3:6–7`, `4:6–7`, `5:9–14`, `6:3–5`, `6:9–16`) · `0` `behold` in `OLV`/`ODV` · `0` `shall`/contractions/`[...]` in `OLV`/`ODV` · `0` doubled words · `0` stray `*`/`_` · `0` meta-language |
| Word ratios | **`[1.32, 3.57]`** across all `315` tier entries (strictly inside `[0.85, 4.20]`) |
| `auditor_model` | `""` on all 7 chapters |

---

## 2. Pass 2A Hard Locks Confirmed Intact

- `MIC 1:10` `OLV`: `Do not tell it in Gath;` + `exegetical_note` contains `eleven town-name puns`.
- `MIC 4:2–3`, `7:4`, `7:12`: all Pass 2A `exegetical_note` fixes untouched.
- `MIC 6:5` `ODV`: `righteous, saving acts` preserved verbatim.
- `MIC 6:8` `OLV`/`ODV`: `practice justice, to cherish steadfast love, and to walk humbly with your God` / `live out justice, cherish steadfast love, and walk humbly with your God` — clean, de-echoed, locks intact.

---

## 3. Iconic Passages Audited Closely

- **`1:2–4`:** Crisp, original storm-theophany cadence (`Pay heed`, `stride across the heights`, `beneath his tread`, `cascading down a steep slope`). No edits needed.
- **`1:10–15`:** Hard lock on `1:10` preserved; `1:13` `OLV` repaired for singular/plural personification (`dwellers` → `She`) and de-echoed.
- **`3:5–12`:** Surgical de-echo & Hebrew precision edits in `3:5` (`consecrate war`), `3:8` (broke near-verbatim ESV phrasing), and `3:12` (restored Hebrew plurals `heaps` and `wooded heights`).
- **`4:1–4`:** De-echoed `4:1` and `4:2` (restoring `יָרָה`/`תּוֹרָה` root echo and partitive `מִדְּרָכָיו`), aligned sg/pl grammar in `4:4`; `4:3` already crisp and original.
- **`5:1–4 [EV 5:2–5]`:** De-echoed `5:1–3` while preserving locked `Bethlehem Ephrathah` and `from of old, from ancient days` in `5:1` and `for now` (`כִּי־עַתָּה`) in `5:3`; `5:4` already strong.
- **`6:6–8`:** De-echoed `6:6` while deepening `אֲקַדֵּם`/`אִכַּף` nuance; `6:7–8` already crisp and original.
- **`7:18–20`:** De-echoed near-verbatim ESV phrasing in `7:18` while preserving the `מִיכָה` pun (`Who is a God like you,`), `remnant`, and `steadfast love`; `7:19–20` already strong.

---

## 4. Itemized Surgical Edits (`17` Total)

| # | Ref | Tier | Reason | Before | After |
|---:|---|---|---|---|---|
| 1 | `1:7` | `OLV` | Restore 3× `אֶתְנַן` echo; remove euphemistic `sacred wages` | `all her sacred wages will be consumed by fire,` | `all her prostitute’s wages will be consumed by fire,` |
| 2 | `1:13` | `OLV` | Fix `dwellers` → `She` clash; de-echo `the beginning of sin` / `transgressions of Israel were found` | `Harness the chariot to the swift steeds, O dwellers of Lachish! / She was the beginning of sin for Daughter Zion, / for in you the transgressions of Israel were found.` | `Hitch the chariot to the racing team, O inhabitant of Lachish! / She was the very root of sin for Daughter Zion, / for within you Israel’s rebellions were found.` |
| 3 | `2:2` | `ODV` | Remove unattested verb `see` | `and they see houses and claim them for themselves.` | `and grab houses and carry them off.` |
| 4 | `2:8` | `OLV` | Match gender-neutral Hebrew plural `שׁוּבֵי מִלְחָמָה` | `men returning from war.` | `those returning from war.` |
| 5 | `3:5` | `OLV` | Restore sacral irony of `קִדְּשׁוּ`; de-echo `declare a holy war` | `they declare a holy war:` | `they consecrate war against him:` |
| 6 | `3:8` | `OLV` | De-echo near-verbatim commercial phrasing while retaining `justice`, `transgression`, `Spirit of Yahweh` | `Yet as for me, I am filled with power, / with the Spirit of Yahweh, / and with justice and courage, / to declare to Jacob his transgression / and to Israel his sin.` | `Yet as for me, I stand filled with strength, / with the Spirit of Yahweh, / with justice and fearless might, / to confront Jacob with his transgression / and lay bare to Israel his sin.` |
| 7 | `3:12` | `OLV` | Restore Hebrew plurals `עִיִּין` & `בָמוֹת`; de-echo `heap of ruins` / `wooded height` | `Zion will be plowed like a field, / Jerusalem will become a heap of ruins, / and the mountain of the temple a wooded height.` | `Zion will be plowed under like a field, / Jerusalem will collapse into heaps of rubble, / and the temple mountain into wooded heights.` |
| 8 | `4:1` | `OLV` | De-echo `come to pass in the latter days` / `highest of the mountains` | `It will come to pass in the latter days / that the mountain of Yahweh’s house will stand established / as the highest of the mountains, / and be lifted high above the hills;` | `In the days that are to come, / the mountain of Yahweh’s house will stand established / at the summit of the mountains, / and rise exalted above the hills;` |
| 9 | `4:2` | `OLV` | De-echo `teach us his ways` / `go forth from Zion`; tighten `יָרָה`/`תּוֹרָה` echo & partitive `מִדְּרָכָיו` | `“Come, let us climb to the mountain of Yahweh, / to the house of the God of Jacob, / so he may teach us his ways / and we may walk in his paths.” / For instruction will go forth from Zion, / and the word of Yahweh from Jerusalem.` | `“Come, let us ascend the mountain of Yahweh, / the house of the God of Jacob, / so he may instruct us from his ways / and we may walk along his paths.” / For instruction will issue forth from Zion, / and Yahweh’s word from Jerusalem.` |
| 10 | `4:4` | `OLV` | Align plural Hebrew verb `וְיָשְׁבוּ` + distributive `אִישׁ` with `them` | `Every person will sit beneath his own vine / and beneath his own fig tree, / with no one left to make them afraid;` | `They will sit, each beneath his own vine / and beneath his own fig tree, / with no one to make them afraid;` |
| 11 | `4:7` | `OLV` | De-echo `from this time forth and forevermore` | `from this time forth and forevermore.”` | `from this hour onward and forever.”` |
| 12 | `5:1` [EV `5:2`] | `OLV` | De-echo opening & middle lines while keeping locked `Bethlehem Ephrathah` & `from of old, from ancient days` | `“But you, O Bethlehem Ephrathah, / though you are small among the clans of Judah, / from you will come forth for me / one who will be ruler in Israel, / whose origins are from of old, / from ancient days.”` | `“Yet you, O Bethlehem Ephrathah, / so small to stand among Judah’s clans, / out of you one will emerge for me / to hold rule over Israel, / one whose origins reach back from of old, / from ancient days.”` |
| 13 | `5:2` [EV `5:3`] | `OLV` | De-echo `until the time when she who is in labor has given birth` | `until the time when she who is in labor has given birth;` | `until the hour when the travailing woman gives birth;` |
| 14 | `5:3` [EV `5:4`] | `OLV` | De-echo `stand firm and shepherd his flock in the strength of...`; keep `for now` (`כִּי־עַתָּה`) | `He will stand firm and shepherd his flock in the strength of Yahweh, / in the majesty of the name of Yahweh his God. / And they will dwell in security, / for now his greatness will reach to the ends of the earth.` | `He will take his stand and shepherd them in Yahweh’s strength, / in the majesty of the name of Yahweh his God. / They will dwell secure, / for now his greatness will reach to the farthest ends of the earth.` |
| 15 | `6:6` | `OLV` | De-echo `With what am I to come before... / bow myself before God on high`; sharpen `אֲקַדֵּם`/`אִכַּף` | `With what am I to come before Yahweh / and bow myself before God on high? / Should I approach him with burnt offerings, / with calves a year old?` | `What can I bring when I approach Yahweh, / bowing low before God on high? / Should I greet him with burnt offerings, / with year-old calves?` |
| 16 | `7:8` | `OLV` | Match verbless Hebrew nominal clause `יְהוָה אוֹר לִי` (present, contrasting LXX future) | `Yahweh will be a light to me.` | `Yahweh is a light to me.` |
| 17 | `7:18` | `OLV` | De-echo `pardoning iniquity / and passing over transgression`; preserve `מִיכָה` pun, `remnant`, `steadfast love` | `pardoning iniquity / and passing over transgression / for the remnant of his inheritance? / He does not hold onto his anger forever, / for he delights in steadfast love!` | `lifting away iniquity / and overlooking transgression / for the remnant of his inheritance? / He does not cling to his anger forever, / for steadfast love is his delight!` |

---

## 5. Pass 3 Handoff

All 7 chapters of Micah (`ch_01.json`–`ch_07.json`) are clean-room verified, poetically crisp, aligned with `glossary_minor_prophets.json` and `brief_MIC.md`, and pass every automated gate with `auditor_model: ""` ready for Pass 3 Blind Back-Translation auditing and sign-off.
