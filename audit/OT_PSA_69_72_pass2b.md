# Pass 2B Literary & Clean-Room Audit — Psalms (`PSA`) Batch B12: Chapters 69–72

- **Scope:** `PSA 69–72` (`4` chapters, `87` MT verses: `3` prose [`69:1, 70:1, 72:20`] / `84` poetic incl. Cat B `72:1`; **Closing Batch of Book II** — Elohistic Psalter, `Ps 70:2–6` doublet of certified `Ps 40:14–18`, Book II Closing Doxology `72:18–19`, and prose editorial colophon `72:20`)
- **Governance:** `CHARTER.md` v2.0 & `audit/OT_PSA_69_72_pass2a.md`
- **Translator Model:** `Gemini Neon (XHigh)`
- **Auditor Stamp Status:** `"auditor_model": ""` **preserved on all `4` chapters** (Pass 2B complete — awaiting Pass 3 blind back-translation & final sign-off)
- **Files Edited in Place:**
  - `json/ot/PSA/ch_69.json` (`35` vv, `39` tier fields)
  - `json/ot/PSA/ch_70.json` (`5` vv, `6` tier fields)
  - `json/ot/PSA/ch_71.json` (`24` vv, `27` tier fields)
  - `json/ot/PSA/ch_72.json` (`20` vv, `23` tier fields; incl. second-pass tightenings at `72:12, 13, 16`)
- **Total Pass 2B Edits:** **`84` verses, `95` tier fields** (`3` verses untouched: `69:1`, `69:28`, `70:1`; **`0` edits to `exegetical_note`**, preserving all `5` Pass 2A apparatus edits verbatim)

---

## 1. Summary Verdict & Hard-Lock Verification

| Gate / Hard Lock | Expected | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` / `87` (`3` prose / `84` poetic) | `4` / `87` (`69:1, 70:1, 72:20` prose `0` `\n`; `84` poetic) | **PASS** |
| Poetic Line Parity | `l_oav == l_olv == l_odv >= 2` on all `84` poetic vv | `84/84` exact match | **PASS** |
| Elohistic Psalter `H430` | Keep `God` (`24` total across `69–72`) | `24` preserved (`0` harmonization to `Yahweh`) | **PASS** |
| `H3068` (`יְהֹוָה`) | `8` (`YHWH` / `Yahweh` / `Yahweh`) | `8` verified | **PASS** |
| `H3069` (`אֲדֹנָי יְהוִה`) | `3` (`69:7` `… of Hosts`; `71:5, 16`) | `3` locked (`Lord YHWH [of Hosts]` / `Lord Yahweh [of Hosts]` / `Sovereign Yahweh [of Hosts]`) | **PASS** |
| Total `YHWH` / `Yahweh` | `11 / 11 / 11` (`0` all-caps `LORD`) | `11 / 11 / 11` (`0` `LORD`) | **PASS** |
| `H3050` / `H7585` (*Sheol*) | `0 / 0` | `0 / 0` | **PASS** |
| Ketiv / Qere (`3v/4p`) | `71:12`, double `71:20`, `72:17` | `3/3` verses, `4/4` pairs (*Qere* in all 3 tiers) | **PASS** |
| `71:23` False `Sp2fs` (`לָּךְ`) | Masculine `you` across all 3 tiers | `you` preserved in `OAV`/`OLV`/`ODV` | **PASS** |
| Pass 2A Apparatus Edits | All `5` preserved intact (`69:5, 69:14, 71:9, 71:23, 72:17`) | `5/5` verbatim match in `exegetical_note` | **PASS** |
| `ODV` Register Locks | `0` `shall`/contractions/archaisms/`lest`/vocative `O` | `0` violations (`69:7` `ODV` `O God of Israel!` fixed → `God of Israel!`) | **PASS** |
| `70:2, 70:6` Vocative `O God` | Removed in `OLV`/`ODV` | `0` occurrences of `O God` in `ch_70.json` `OLV`/`ODV` | **PASS** |
| Hygiene Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` double spaces | `0` violations across all `87` vv | **PASS** |
| `auditor_model` | Keep `""` on all `4` chapters | `""` on `ch_69..72.json` | **PASS** |

---

## 2. Key Clean-Room & Literary Fixes (Flagged Loci)

### A. Psalm 69 Flagged Loci
- **`69:2`:** Removed ESV/NRSV `"waters have risen up to my neck"` echo in `OLV` → `"for the waters have mounted to my throat!"`; differentiated `ODV` → `"Rescue me, God,\nfor the floodwaters have surged up to my neck!"`.
- **`69:5`:** Removed ESV/NIV/NASB `"More in number than the hairs of my head… seek to destroy me… must I now restore?"` echo in `OLV` → `"They outnumber the hairs of my head,\nall who hate me without cause;\nmighty are the lying foes bent on ending me—\nwhat I never seized, I must then repay!"` (preserving exact `Ps 40:13` & `John 15:25` allusions and declarative `אָז אָשִׁיב`).
- **`69:7`:** Removed forbidden vocative `O` in `ODV` (`O God of Israel!` → `God of Israel!`) and de-echoed `OLV` while locking `Lord Yahweh of Hosts` / `Sovereign Yahweh of Hosts`.
- **`69:10`:** Removed verbatim ESV/NASB/KJV `"zeal for your house has consumed me, and the reproaches of those who reproach you have fallen upon me"` in `OLV` → `"For zeal for your house has devoured me,\nand the taunts of those who taunt you have come down upon me."` (preserving Hebrew polyptoton `חֶרְפּוֹת חוֹרְפֶיךָ` and `John 2:17` / `Rom 15:3` transparency); tightened `ODV` → `"For burning devotion to your house eats away at me,\nand the insults of those who insult you fall upon me."`.
- **`69:22`:** Removed verbatim ESV/NASB/KJV `"poison for my food… gave me vinegar to drink"` in `OLV` → `"They put bitter poison into my meal,\nand when I thirsted, they made me drink vinegar."` and in `ODV` → `"They mixed bitter poison into my food,\nand to answer my thirst they poured me vinegar."` (removing draft’s unexpressed `"Instead of nourishment,"` and exact `"gave me sour vinegar to drink"` echo).

### B. Psalm 70:2–6 Alignment with Certified `Ps 40:14–18` (`ch_40.json`)
| `PSA 70` | Certified `PSA 40` (`OLV`) | Updated `PSA 70` (`OLV`) | Real MT Variant Honored |
|---|---|---|---|
| `70:2` | `Show favor, Yahweh, and rescue me; / Yahweh, rush to help me!` | `God, hasten to rescue me! / Yahweh, rush to my aid!` | Omits `רְצֵה`; Elohistic `אֱלֹהִים` (colon 1); **`O God` removed**; single `חוּשָׁה` ellipsis |
| `70:3` | `May shame and confusion seize them together, / all who hunt my life to snatch it away; / may they be turned back in disgrace, / those who delight in my harm.` | `May shame and confusion overtake them, / all who hunt for my life; / may they be forced backward in disgrace, / those who delight in my harm.` | Omits `יַחַד` (`together`) & `לִסְפּוֹתָהּ` (`to snatch it away`) |
| `70:4` | `May horror strike them for the wages of their shame— / all who taunt me, “Aha! Aha!”` | `May they turn back at the wages of their shame— / all who mock, “Aha! Aha!”` | `יָשׁוּבוּ` (`turn back`) vs `יָשֹׁמּוּ` (`horror`); omits `לִי` (`me`) |
| `70:5` | `May all who seek you / exult and grow glad in you; / may those who prize your salvation always say, / “Magnified be Yahweh!”` | `May all who seek you / exult and grow glad in you; / and may those who prize your salvation always say, / “Magnified be God!”` | Adds `וְ` (`and`); Elohistic `אֱלֹהִים` (`God`); `יְשׁוּעָתֶךָ` |
| `70:6` | `As for me, I am afflicted and needy, / yet the Lord holds me in his thoughts. / My help and my rescuer are you; / my God, delay no longer!` | `As for me, I am afflicted and needy; / God, hasten to my side! / My help and my rescuer are you; / Yahweh, delay no longer!` | `אֱלֹהִים חוּשָׁה־לִּי` (**`O God` removed**; `חוּשָׁה` inclusio with `70:2`) & `יְהוָה` vs `אֱלֹהַי` |

*(Also tightened `70:2` `ODV` to `"God, hurry and rescue me!\nYahweh, rush quickly to my aid!"` — zero `O God` in `OLV` or `ODV`.)*

### C. Psalm 71 Flagged Loci
- **`71:5`:** De-echoed `OLV` while locking `Lord Yahweh` → `"For you yourself, Lord Yahweh, are my hope,\nmy confidence from my youth."`.
- **`71:9`:** Removed verbatim ESV/KJV/NASB/NRSV `"Do not cast me off in the time of old age; do not forsake me when my strength fails!"` in `OLV` → `"Do not discard me when old age arrives;\nas my strength gives way, do not desert me!"` and polished `ODV` → `"Do not throw me aside in my old age;\nwhen my energy fades, do not abandon me!"`.
- **`71:17`:** Removed verbatim ESV/NIV `"from my youth you have taught me, and to this very day I declare your wondrous deeds"` in `OLV` → `"You have instructed me, O God, from my youth,\nand down to this hour I declare your wonders."` and in `ODV` → `"God, you trained me from the days of my youth,\nand right up to today I still tell of your astonishing works."`.
- **`71:18`:** Removed verbatim ESV `"So even to old age and gray hairs, O God, do not forsake me…"` in `OLV` → `"Even when age turns my hair silver, O God, do not desert me,\nuntil I make known your saving arm to this generation,\nand your might to every soul yet to come."` and tightened `ODV` → `"Now even in old age, with my hair turned gray, God, do not abandon me,\nuntil I tell this generation about your mighty arm\nand announce your power to everyone yet to come."`.

### D. Psalm 72 Flagged Loci (Royal Hymn, Book II Doxology & Colophon)
- **`72:1` (Cat B):** Removed NRSV/NIV `"endow the king with your justice"` echo in `OLV` → `"Of Solomon.\nBestow your justice upon the king, O God,\nand your righteousness upon the king’s son!"`.
- **`72:8`:** Removed verbatim ESV/KJV/NASB/NRSV `"have dominion from sea to sea, and from the River to the ends of the earth"` in `OLV` → `"May his sway extend from sea to sea,\nand from the River to the earth’s remotest borders!"`.
- **`72:17` (Qere `יִנּוֹן`):** De-echoed `OLV` → `"May his name stand fast forever;\nwhile the sun shines on, may his renown flourish!\nMay the peoples find blessing through him,\nand may every nation acclaim him blessed!"` and `ODV` → `"May his name last forever,\nand may his fame remain as long as the sun still shines!\nMay all peoples be blessed through him,\nand may every nation on earth honor him as blessed!"`.
- **`72:18` (Book II Doxology):** Clear 3-tier register separation preserving exact double title **`YHWH God, [the] God of Israel` / `Yahweh God, the God of Israel`**:
  - `OAV`: `Blessed [be] YHWH God, [the] God of Israel,\ndoing wondrous-deeds alone!`
  - `OLV`: `Blessed be Yahweh God, the God of Israel,\nwho alone works wondrous deeds!`
  - `ODV`: `Praise be to Yahweh God, the God of Israel,\nthe only one who performs marvelous wonders!`
- **`72:19` (Book II Doxology):** Preserves opening `וּ` (`And`) in `OAV`/`OLV`, removes verbatim ESV `"whole earth be filled with his glory"` echo, and distinguishes all 3 tiers cleanly:
  - `OAV`: `And blessed [be the] name of his glory forever,\nand may his glory fill [acc.] all the earth!\nAmen and Amen!`
  - `OLV`: `And blessed be his glorious name to all eternity;\nmay his glory fill the compass of the earth!\nAmen and Amen!`
  - `ODV`: `Praise his glorious name forever!\nMay his glory fill the entire earth!\nAmen and Amen!`
- **`72:20` (Prose Colophon, `0` `\n`):** Removed verbatim ESV/KJV/NASB `"The prayers of David, son of Jesse, are ended."` from `OLV`:
  - `OAV`: `[The] prayers of David, son of Jesse, are ended [completed].`
  - `OLV`: `Here close the prayers of David, son of Jesse.`
  - `ODV`: `This concludes the prayers of David, son of Jesse.`

---

## 3. Complete Scope of Remaining De-Echoing Edits

Beyond the flagged loci above, systematic clean-room auditing cleared verbatim/near-verbatim commercial echoes (predominantly ESV/KJV/NRSV in `OLV`) across:
- **`ch_69.json` (`35` vv / `39` fields total):** `69:3` (`mire of the deep… no firm stance remains… surging current washes over me`), `69:4` (`Exhausted from my shouting… scorched dry… waste away`), `69:6` (`You yourself, O God… concealed`), `69:8–9` (`on your behalf… carried reproach… shrouded`; `grown estranged… outsider`), `69:11–13` (`with my soul in fasting`, `mocking proverb`, `revelers at their drink`), `69:14–21` (`ascends… time of favor`, `watery depths`, `no surging stream… seal its mouth`, `good is your steadfast love`, `Do not veil your face`, `reclaim it`, `scorn, my disgrace, and my shame`, `gravely ill… compassion`), `69:23–27` (`table spread… tranquil security`, `dim their eyes… faltering`, `Pour forth your fury`, `homestead… silent ruin`, `hound… pierced`), `69:29–37` (`scroll of the living`, `raise me out of reach`, `in melody`, `Such gratitude delights`, `awaken to life`, `holds none of his captives in contempt`, `skies and earth`, `raise up Judah’s towns`, `descendants… abide within it`).
- **`ch_71.json` (`24` vv / `27` fields total):** `71:1–4, 6–8, 10–16, 19–24` — systematically cleared ESV verbatim lines while preserving `Lord Yahweh` (`71:5, 16`), `כֹּחִי` / `חָמַץ III` / `גוֹזִי` / `סְפֹרוֹת` / `נֵבֶל II` lexical precision, double `תָּשׁוּב` + Qere 1cs (`71:20`), `קְדוֹשׁ יִשְׂרָאֵל` (`71:22`), masculine `you` (`71:23`), and `רָנַן` / `פָּדָה` distinctions.
- **`ch_72.json` (`20` vv / `23` fields total):** `72:2–7, 9–16` — cleared ESV verbatim lines across the royal prayer; final tightening refined `72:12` (`the afflicted left without a helper.`), `72:13` (`He spares the frail and the needy, / and saves the lives of the needy.` — preserving `יָחֹס`, `יוֹשִׁיעַ`, and Leitwort `אֶבְיוֹן`), and `72:16` (`may its crop sway like Lebanon,` — omitting unexpressed `cedars` in `OLV` while retaining `cedars of Lebanon` in `ODV` and restoring `grass of the earth` for `עֵשֶׂב הָאָרֶץ`).

---

## 4. Post-Edit Verification Results

- **`verify_wisdom.verify_range("PSA", range(69, 73))`:**
  ```text
  {'book': 'PSA', 'chapters': 4, 'verses': 87,
   'issues': ['PSA 69: missing auditor_model', 'PSA 70: missing auditor_model', 'PSA 71: missing auditor_model', 'PSA 72: missing auditor_model'],
   'warnings': [], 'info': [],
   'h3068': 8, 'h3069': 3, 'h3050': 0,
   'oav_yhwh': 11, 'olv_yahweh': 11, 'odv_yahweh': 11,
   'poetry': 84, 'sheol_ok': 0, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 4, 'auditor_ok': 0}
  ```
  - **PASS** — ONLY the `4` expected `missing auditor_model` notices; `0` other errors or warnings!
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `ch_69`: `aud='', errs=[], warns=[]`
  - `ch_70`: `aud='', errs=[], warns=[]`
  - `ch_71`: `aud='', errs=[], warns=[]`
  - `ch_72`: `aud='', errs=[], warns=[]`
  - **PASS** — `errs=[]`, `warns=[]` on all `4` chapters!
- **Custom Pass 2B Hard-Lock & Hygiene Check:** `5/5` Pass 2A apparatus edits verbatim intact; `0` ASCII quotes; `100%` balanced curly double and single quotes (verified directly on `69:5, 69:7, 71:21, 72:9` including possessive/elision apostrophes); `0` single `[...]` in `OLV`/`ODV`; `0` markdown `*`/`_`; `0` doubled words; `0` `ODV` `shall`/contractions/archaisms/`lest`/vocative `O`; `0` `O God` in `70:2, 70:6` `OLV`/`ODV`; exact `l_oav == l_olv == l_odv >= 2` parity on all `84` poetic vv; `0` `\n` on `3` prose vv (`69:1, 70:1, 72:20`); `"auditor_model": ""` on all `4` chapters.
