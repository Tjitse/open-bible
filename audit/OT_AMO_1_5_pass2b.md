# Pass 2B Literary & Clean-Room Audit — Amos (`AMO`) 1–5 (`86` vv)

- **Auditor:** Pass 2B Literary / Clean-Room Auditor (leaving `auditor_model: ""` for Pass 3)
- **Scope:** `translations/ot/AMO/ch_01.json`–`ch_05.json` (`86` verses) vs. WLC/OSHB source (`data/ot/AMO/ch_01.json`–`ch_05.json`), `data/ot/AMO/brief_AMO.md`, and `data/ot/glossary_minor_prophets.json`
- **Translator:** `Gemini Neon (XHigh)` · **`auditor_model`:** `""` across all 5 chapters
- **Final `export_bible.audit_ot_chapter("AMO", ch, src, tr)`:** `([], [])` for all `ch` in `1..5`

---

## 1. Hard Locks, Pass 2A Preservation & Typography Verification

| Check | Expected | Actual | Status |
|---|---|---|---|
| Prose vs. Poetry | `1:1` prose (`0` `\n`) · `85` poetic vv (exact `\n` parity) | `1` prose + `85` poetry, exact `\n` parity | PASS |
| `H3068` (`יהוה`) | `38` (`YHWH` / `Yahweh` / `Yahweh`, `0` `LORD`) | `38` exact parity, `0` `LORD` | PASS |
| `H3069` (`אֲדֹנָי יְהוִה`) | `8` (`1:8, 3:7, 3:8, 3:11, 3:13, 4:2, 4:5, 5:3`) | `8/8` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | PASS |
| Combined Tetragrammaton | `46` | `46` | PASS |
| Pass 2A Fixes | `1:11` `destroyed his own compassion`; `3:11` `your strength`; `4:1` `ODV` `Bring it over, and let us drink!`; `5:16` `ODV` `call in`; `5:24` `OAV` `roll` / `OLV` `perennial stream` | All preserved verbatim | PASS |
| Word Ratios | `[0.85, 4.20]` across all 3 tiers | `1.23` (`3:7` `OLV`) to `3.50` (`5:10` `ODV`) | PASS |
| Curly Quotes & ASCII | `0` ASCII quotes, balanced curly quotes (`max_depth=1` ch-level) | `0` ASCII quotes, chapter-level balance `0` across all tiers & notes | PASS |
| Clean Register & Hygiene | `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language, `0` prohibited refs in notes | `0` hits across all `86` vv | PASS |
| `auditor_model` | `""` (left for Pass 3) | `""` across `ch_01`–`ch_05` | PASS |

---

## 2. Itemized Surgical Edits Applied (`20` replacements across `5` files)

### `ch_01.json` (`5` replacements)
1. **`AMO 1:1` (`dynamic`)** — Trim unattested adjective (`הָרָעַשׁ`, *the earthquake*):
   - `two years before the great earthquake.` → `two years before the earthquake.`
2. **`AMO 1:2` (`exegetical_note`)** — Fix awkward repeated `both`:
   - `Both verbs evoke both a predator lion’s terrifying roar` → `The two verbs evoke both a predator lion’s terrifying roar`
3. **`AMO 1:3` (`literary`)** — Break verbatim 5-word commercial tail and tighten trochaic cadence:
   - `with threshing sledges of iron.` → `with iron threshing sledges.`
4. **`AMO 1:6` (`dynamic`)** — Tighten unattested verb `sold` for `לְהַסְגִּיר` (*hand over*):
   - `and sold them over to Edom.` → `and turned them over to Edom.`
5. **`AMO 1:9` (`dynamic`)** — Tighten `broke a sacred treaty` for `וְלֹא זָכְרוּ בְּרִית אַחִים` (*did not remember a covenant of brothers*):
   - `and broke a sacred treaty of brotherhood.` → `and disregarded a treaty of brotherhood.`

### `ch_02.json` (`7` replacements)
6. **`AMO 2:4` (`literary`)** — De-echo verbatim 14-word commercial clause, align `תּוֹרָה` (`H8451`) to `instruction` (matching `OAV`/`ODV`), and match simple-past tense rhythm of `1:3–2:1`:
   - `because they have rejected the law of Yahweh / and have not kept his statutes; / instead, their deceptive idols have led them astray,` → `because they spurned the instruction of Yahweh / and did not keep his statutes; / instead, their deceptive idols led them astray,`
7. **`AMO 2:6` (`literary`)** — Break verbatim commercial phrasing while restoring exact Hebrew chiastic word order (`בַּכֶּסֶף צַדִּיק` // `וְאֶבְיוֹן בַּעֲבוּר נַעֲלָיִם`):
   - `because they sell the righteous for silver / and the needy for a pair of sandals—` → `because they sell for silver the righteous, / and the needy for a pair of sandals—`
8. **`AMO 2:7` (`literary`)** — Replace slightly archaic `they who trample`:
   - `they who trample the head of the poor into the dust of the earth` → `those who trample the head of the poor into the dust of the earth`
9. **`AMO 2:9` (`literary`)** — De-echo 31/32-word verbatim commercial match while preserving doubled `שָׁמַד` (`destroyed ... destroyed`), emphatic `וְאָנֹכִי` (`I myself`), `מִפְּנֵיהֶם`, and `מִמַּעַל`/`מִתָּחַת`:
   - `Yet it was I who destroyed the Amorite before them, / whose height was like the height of cedars / and who was strong as the oaks; / I destroyed his fruit above / and his roots beneath.` → `Yet I myself destroyed the Amorite from before them— / whose height rivaled the cedars, / who stood strong as the oaks; / I destroyed his fruit from above / and his roots from beneath.`
10. **`AMO 2:10` (`literary`)** — Lock prophetic anaphora with `2:9` (`Yet I myself ... / And I myself ...` for `וְאָנֹכִי ... וְאָנֹכִי`) and clear commercial wording:
    - `It was I who brought you up from the land of Egypt / and led you forty years in the wilderness, / to take possession of the land of the Amorite.` → `And I myself brought you up from the land of Egypt, / and guided you forty years through the wilderness, / to inherit the land of the Amorite.`
11. **`AMO 2:15` (`literary`)** — Remove pleonasm/echo `archer who handles the bow`:
    - `The archer who handles the bow will not stand his ground,` → `The bowman will not stand his ground,`
12. **`AMO 2:16` (`literary`)** — Tighten redundant `flee away`:
    - `will flee away naked on that day,”` → `will flee naked on that day,”`

### `ch_03.json` (`3` replacements)
13. **`AMO 3:2` (`literary`)** — De-echo 19/19-word verbatim KJV/ESV match while keeping `יָדַעְתִּי` (`known`) and forceful `פָּקַד` (`call you to account`):
    - `“You only have I known of all the families of the earth; / therefore I will punish you for all your iniquities.”` → `“You alone have I known among all the families of the earth; / therefore I will call you to account for all your iniquities.”`
14. **`AMO 3:3` (`literary` & `dynamic`)** — Break verbatim commercial `agreed to meet` while faithfully rendering Niphal `נוֹעָדוּ` (*meet by appointment*):
    - `unless they have agreed to meet?` → `unless they have arranged to meet?` (applied cleanly in both `OLV` and `ODV`)

### `ch_04.json` (`1` replacement)
15. **`AMO 4:6` (`dynamic`)** — Trim double-gloss padding (`empty stomachs and`) so the biting Hebrew idiom `נִקְיוֹן שִׁנַּיִם` (`clean teeth`) stands sharply beside `a shortage of bread`:
    - `I myself gave you empty stomachs and clean teeth in every one of your cities,` → `I myself left you with clean teeth in every one of your cities,`

### `ch_05.json` (`4` replacements)
16. **`AMO 5:12` (`literary`)** — Break commercial `how great are your sins` and sharpen `עֲצֻמִים` (`mighty`, matching `OAV`):
    - `and how great are your sins—` → `and how mighty are your sins—`
17. **`AMO 5:19` (`literary`)** — De-echo 29/31-word verbatim commercial match while aligning tense to Hebrew gnomic imperfect (`יָנוּס`):
    - `It is as if a man fled from a lion, / and a bear met him; / or went into his house and leaned his hand against the wall, / and a serpent bit him!` → `It is like a man running from a lion, / when a bear confronts him; / he steps inside the house and rests his hand upon the wall, / and a serpent bites him!`
18. **`AMO 5:21` (`literary`)** — De-echo `take no delight in your solemn assemblies` and restore the olfactory/sensory covenant-curse force of `וְלֹא אָרִיחַ` (*will not smell/savor*, Lev 26:31):
    - `I hate, I despise your festivals, / and I take no delight in your solemn assemblies.` → `I hate, I despise your festivals, / and I will not savor your solemn assemblies.`
19. **`AMO 5:22` (`literary`)** — De-echo commercial wording while aligning singular `שֶׁלֶם` (`peace offering`) and `fattened beasts` with `OAV`:
    - `Even though you offer me burnt offerings and your grain offerings, / I will not accept them; / and the peace offerings of your fattened cattle / I will not look upon.` → `Even if you bring me burnt offerings and your grain offerings, / I will not accept them; / and the peace offering of your fattened beasts / I refuse to look upon.`

---

## 3. Clean-Room Spot-Checks Kept Intact

- **`1:3–2:6` opening refrain:** `“For three transgressions of [X], / and for four, I will not turn it back:` — distinct from commercial *revoke / relent*, preserves `שׁוּב` wordplay (`1:8`, `4:6–11`).
- **`3:4–8`:** Fresh, vivid predator/trap imagery and exact `3:8` symmetry (`who will not be afraid?` / `who will not prophesy?`).
- **`4:7–13`:** Preserves MT `הַרְבּוֹת` (`4:9`), sharp `staggered` (`4:8`), `burning stick snatched from the blaze` (`4:11`), and canonical `prepare to meet your God, O Israel!` (`4:12`).
- **`5:4–6, 5:14–15, 5:18, 5:20, 5:23–24`:** Crisp prophetic cadence throughout; iconic `5:24` completely free of KJV/ESV/NIV/BSB echoes.
- **Verdict:** Clean, original, and ready for Pass 3 audit (`auditor_model: ""`).
