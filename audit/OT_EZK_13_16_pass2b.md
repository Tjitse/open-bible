# Pass 2B Audit Report — Ezekiel (`EZK`) Chapters 13–16

**Scope:** `translations/ot/EZK/ch_13.json` through `ch_16.json` (`117` verses; `0` poetic / `117` prose).  
**Focus:** Clean-room de-echoing (vs. KJV, ESV, NIV, NASB, BSB, CSB stock phrasings), visionary prose cadence & tier separation, leitmotif & glossary consistency, and typography/hygiene sweep.  
**Governance:** `CHARTER.md` v2.0, `data/ot/EZK/brief_EZK.md`, `data/ot/glossary_major_prophets.json`, Pass 2A report `exports/audit/OT_EZK_13_16_pass2a.md`.  
**`auditor_model`:** Preserved as `""` on all four chapters (reserved for Pass 3).  
**Pass 2A Preservation:** Zero edits made to `exegetical_note`; all `7` Pass 2A fixes remain 100% intact.

---

## 1. Summary of Quantitative & Hygiene Checks (Post-Edit)

| Gate / Metric | Expected | Verified | Status |
|---|---:|---:|---|
| Total verses (`ch 13–16`) | `117` (`23 + 23 + 8 + 63`) | `117` | PASS |
| Prose / Poetic flags & `\n` parity | `117` prose / `0` poetic, exact parity | `117` prose / `0` poetic, `0` mismatches | PASS |
| `YHWH` / `Yahweh` (`H3068` + `H3069`) | `51` / `51` / `51` | `51` / `51` / `51` | PASS |
| `H136 + H3069` compounds | `30` / `30` / `30` | `30` `Lord YHWH` / `30` `Lord Yahweh` / `30` `Sovereign Yahweh` | PASS |
| `בֶּן־אָדָם` (`H1121 + H120`) | `6×` (`13:2, 17; 14:3, 13; 15:2; 16:2`) | `6` `son of man` (`OAV`/`OLV`) / `6` `mortal` (`ODV`) | PASS |
| All-caps `LORD` in primary tiers | `0` | `0` | PASS |
| `H1544` (`גִּלּוּל`) glossary lock | `detestable-idol` / `detestable idol` | `100%` compliant (`7/7` occ.) | PASS |
| `H8077` (`שְׁמָמָה`), `H8441` (`תּוֹעֵבָה`), `H8602b` (`תָּפֵל`) | Consistent per glossary | `3/3` `desolation`/`wasteland`; `10/10` `abomination`/`detestable`; `4/4` `whitewash` | PASS |
| Recognition formula (`וִידַעְתֶּם כִּי־אֲנִי יְהוָה`) | `7×` (`13:9, 14, 21, 23; 14:8; 15:7; 16:62`) | `7/7` consistent across all 3 tiers | PASS |
| `H2617` (`חֶסֶד`) / `H8047` (`שַׁמָּה`) | `0` / `0` in `ch 13–16` | Confirmed `0` / `0` in WLC | PASS |
| Ketiv/Qere (`v/p`) | `14v / 20p` | `14v / 20p` verified by `verify_major_prophets.py` | PASS |
| Straight ASCII quotes (`"` / `'`) | `0` | `0` across all fields & chapters | PASS |
| Double curly quotes (`“ ”`) | Chapter-balanced per tier | `0` errors (`verify_major_prophets.check_chapter_quotes`) | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | `0` | `0` | PASS |
| Contractions in `OLV`/`ODV` | `0` | `0` | PASS |
| Banned archaicisms in `OLV`/`ODV` | `0` | `0` (`behold` retained strictly in `OAV` analytical tier) | PASS |
| Doubled words / double spaces / trim | `0` | `0` | PASS |
| Stray markdown (`*`, `_`, `->`, `` ` ``) / meta-language | `0` | `0` (only legitimate theological English `"sole agent"` in `16:63` note) | PASS |
| NFC Greek & bare OXIA | `100%` NFC, `0` bare OXIA, `0` stray `.` after `;`/`·` | `100%` NFC, `0` bare OXIA, `0` stray dots | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch_13`–`ch_16` | PASS |

*(Note: Precomposed polytonic NFC characters with breathing + acute—e.g., `ἤ`, `ἔ`, `ἄ`, `ἵ`, `ὕ`, `ἴ`—are standard Swete NFC Greek, not bare OXIA.)*

---

## 2. Itemized Surgical Edits Applied (`63` Edits Across `4` Chapters)

Zero changes to `exegetical_note`, `is_poetry`, line breaks, or `auditor_model`. Summary by chapter:

### `ch_13.json` (`18` edits — false prophets, `"Peace!"`, whitewash wall, women diviners)
- **`13:3` `OLV`:** `follow their own spirit and have seen nothing!` → `walk after their own spirit, yet have seen nothing!` (closer to `הֹלְכִים אַחַר`, breaks ESV echo).
- **`13:5` `OLV`:** `gone up into the breaches, nor have you built up a wall ... stand in battle` → `climbed into the breaches or mended the wall ... hold fast in battle` (breaks 9-word ESV echo).
- **`13:6, 7, 9, 23` `OLV`:** `false visions` / `lying divinations` → `empty visions` / `deceitful divinations` (matches `שָׁוְא`/`כָּזָב`, breaks ESV/NIV echo).
- **`13:9` `OAV` / `OLV`:** `council of my people` → `inner-council` (`OAV`) / `inner council` (`OLV`); `OLV` `register of the house of Israel, nor enter the land of Israel` → `written roll of the house of Israel, nor step onto the soil of Israel` (preserves `אֲדָמָה` *soil* vs. `אֶרֶץ` *land*, breaks ESV echo).
- **`13:10` `OAV` / `OLV` / `ODV`:** Broke verbatim `"Peace! when there is no peace"` echo across all 3 tiers (`and [there is] no peace;` / `crying, “Peace!” though peace does not exist; and when someone builds a flimsy wall` / `promising, “Peace!” when peace is nowhere to be found. Whenever the people throw up a flimsy wall, these prophets rush to slap whitewash over it!`). Also restored active voice for `הוּא בֹּנֶה`.
- **`13:16` `OAV` / `OLV` / `ODV`:** Matched `13:10` refrain across all 3 tiers (`yet [there is] no peace!` / `though peace does not exist!` / `when peace was nowhere to be found!`).
- **`13:17` `OLV`:** `set your face against the daughters of your people who prophesy out of their own heart` → `turn your face toward the daughters of your people who prophesy out of their own minds` (distinguishes `אֶל` *toward* from closing `עַל` *against*, breaks 12-word ESV echo).
- **`13:19` `OAV` / `OLV` / `ODV`:** `morsels of bread` → `pieces` (`OAV`) / `scraps` (`OLV`); `OLV` `putting to death lives that should not die and keeping alive lives that should not live, by lying to my people who listen to lies` → `consigning to death lives that ought not die and keeping alive those who ought not live, by speaking falsehood to my people, who listen to falsehood`; `ODV` `listen to lies` → `believe falsehood`.
- **`13:22` `OLV`:** `disheartened the righteous with falsehood—though I myself had not brought him grief—and have strengthened the hands of the wicked so that he would not turn from his wicked way and save his life` → `cast down the heart of the righteous with lies—though I myself had caused him no pain—and have emboldened the hands of the wicked so that he refuses to turn back from his evil path to preserve his life` (reflects Hiphil `לְחַיֹּתוֹ` and breaks ESV echo).

### `ch_14.json` (`16` edits — idolatrous elders & Noah/Daniel/Job refrain)
- **`14:3, 4, 7` `OLV`:** Replaced ESV-echoing `taken ... into their heart(s) and set ...` / `let myself be inquired of` with `raised ... into their hearts and fixed ...` / `allow them to consult me` (`14:3`) and `consult me for himself` (`14:7`), while preserving locked `detestable idols`.
- **`14:8` `OLV`:** `make him a sign and a byword, and I will cut him off from the midst of my people` → `make him a stark sign and a byword of scorn, and I will cut him off from among my people`.
- **`14:9` `OLV`:** `stretch out my hand against him and destroy him from the midst of my people Israel` → `reach out my hand against him and destroy him from among my people Israel`.
- **`14:13` `OLV`:** `acting faithlessly ... break its supply of bread` → `breaking faith treacherously ... snap its staff of bread` (concrete `מַטֵּה־לֶחֶם`).
- **`14:14` `OAV` / `OLV` / `ODV`:** Broke verbatim `"even if these three men"` echo (`if these three men` / `though these three men ... stood within it ... rescue` / `Suppose these three men ... rescue only their own lives`). Also removed un-MT `"righteous"` before `"men"` in `ODV`.
- **`14:16, 18, 20` `OLV` / `ODV`:** Unified the solemn refrain (`though ... stood within it ... rescue` in `OLV`; replaced NIV/CSB echo `as surely as I live` with `by my own life` in `ODV`).
- **`14:23` `OLV`:** `it was not without cause that I have done all that I have done in her` → `it was not without just cause that I carried out everything I did in her` (preserves MT litotes `לֹא חִנָּם`, breaks ESV echo).

### `ch_15.json` (`6` edits — vine wood parable)
- **`15:4` `OLV`:** `thrown into the fire for fuel; the fire has devoured both of its ends ... good for any work` → `fed to the flames for fuel; fire has consumed both its ends ... suited for any craft`.
- **`15:5` `OLV`:** `useless for any work ... once fire has devoured it ... made into anything useful` → `could not be fashioned into any craft ... once flames have consumed it ... shaped into anything useful` (keeps `מְלָאכָה` *craft* consistent across `15:4–5`).
- **`15:6` `OAV` / `OLV`:** `given to the fire for fuel` → `handed-over to the fire for consuming [fuel]` (`OAV`) / `handed over to the flames for fuel` (`OLV`).
- **`15:7` `OLV`:** `come out of the fire, the fire will still devour them` → `stepped out of the fire, the fire will still consume them`.
- **`15:8` `OLV`:** `make the land a desolation, because they have acted faithlessly` → `turn the land into a desolation, because they have broken faith in treachery` (preserves `H8077` `desolation` lock and breaks ESV echo).

### `ch_16.json` (`23` edits — Jerusalem allegory, dignified candor, proverb, Sodom, everlasting covenant)
- **`16:4` `OLV`:** De-echoed near-verbatim ESV birth-rites verse (`on the day you entered the world your umbilical cord went uncut; you were not bathed in water to make you clean, nor salted down, nor bound in swaddling bands.`).
- **`16:5` `OLV`:** De-echoed ESV (`No eye spared you a glance of pity to perform even one of these acts out of compassion; instead, you were flung out upon the bare open field, despised in your very life on the day you were born.`).
- **`16:6, 22` `OLV`:** `kicking in your blood` → `thrashing in your blood` (more poignant/literary, consistent across both verses; preserves MT’s stark double `"In your blood, live!"` and exact quote nesting).
- **`16:7` `OLV`:** De-echoed closing line (`Your breasts took form and your hair sprouted, yet still you were naked and bare.`).
- **`16:8` `OLV`:** De-echoed ESV marriage-covenant verse (`your season had arrived—the season for love. So I draped the hem of my robe over you to shield your nakedness; I pledged my oath to you and bound myself in covenant with you,`).
- **`16:14` `OLV`:** De-echoed ESV (`Your fame spread among the nations on account of your beauty, for it was flawless through the majesty I had laid upon you,`).
- **`16:16` `OLV`:** Replaced archaic KJV/ESV `gaily decked high places` with `multicolored high places` (`בָּמוֹת טְלֻאוֹת`).
- **`16:37` `OLV`:** De-echoed ESV (`every lover to whom you brought delight—all whom you loved alongside all whom you hated. I will assemble them around you from every quarter and expose your nakedness before them, so that they may gaze on all your nakedness.`).
- **`16:41` `OLV`:** De-echoed ESV (`put your houses to the torch and carry out sentences upon you in full view of many women; thus I will end your harlotry, and you will never again bestow payment on lovers.`).
- **`16:44` `OLV` / `ODV`:** Broke verbatim KJV/ESV/NIV/NASB/CSB `"Like mother, like daughter!"` while restoring MT 3fs possessive suffixes (`כְּאִמָּהּ בִּתָּהּ`) and `עָלַיִךְ` (*against you*): `“Like her mother, so is her daughter!”` (`OLV`) and `“Her daughter takes right after her mother!”` (`ODV`).
- **`16:47` `OLV`:** `tiny thing` → `slight matter` (elevated register).
- **`16:48` `ODV`:** `As surely as I live` → `By my own life` (matches `14:16, 18, 20` `ODV`).
- **`16:49` `OAV` / `OLV` / `ODV`:** De-echoed ESV/KJV `"pride, excess of food, and prosperous ease ... strengthen the hand of the poor and needy"`:
  - `OAV`: `satiety of bread, and untroubled ease`
  - `OLV`: `lived in arrogance, sated with bread, and settled into complacent ease, yet she never upheld the hand of the afflicted and the destitute.`
  - `ODV`: `gorged on abundant food and lulled in untroubled ease, yet she refused to lift a hand for the poor and the destitute.`
- **`16:53` `OLV` / `ODV`:** Restored MT `שְׁבִיתַיִךְ` (`H7628a`, *your own captives*) and `בְּתוֹכָהְנָה` (*in their midst*) — previously flattened to `"your own fortunes along with theirs"` — now matching Pass 2A’s `exegetical_note` (`and I will restore the fortunes of your own captives in their midst,` / `and I will bring back the fortunes of your own captives right in their midst,`).
- **`16:60` `OAV` / `OLV` / `ODV`:** Broke 21-word verbatim ESV match (`Yet I will remember my covenant with you in the days of your youth, and I will establish for you an everlasting covenant.`) while retaining `everlasting covenant` (`OAV`/`OLV`) and `enduring covenant` (`ODV`):
  - `OAV`: `and I will raise-up [establish] for you an everlasting covenant.`
  - `OLV`: `Yet I myself will call to mind my covenant with you from the days of your youth, and confirm for you an everlasting covenant.`
  - `ODV`: `remember the covenant I forged with you back in your youth, and I will establish an enduring covenant with you.`
- **`16:63` `OLV`:** Tightened closing rhythm and broke ESV echo (`so that you may call it all to mind and be ashamed, never again opening your mouth for your disgrace, once I make atonement for you for everything you have done,`).

*(Dignity check on ch. 16: candid MT metaphors at `16:4–8, 25–26, 36–39` are preserved faithfully without euphemism or gratuitous coarseness across all three tiers.)*

---

## 3. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("EZK", ch, src, tr)`:**
  - `EZK 13`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `23` vv, `0` poetic)
  - `EZK 14`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `23` vv, `0` poetic)
  - `EZK 15`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `8` vv, `0` poetic)
  - `EZK 16`: `errors=[]`, `warnings=[]` (`auditor_model=''`, `63` vv, `0` poetic)
- **`verify_major_prophets.verify_book("EZK")` (filtered to `ch 13..16`):** `0` errors and `0` warnings except the `4` expected `missing auditor_model` notices (`EZK 13`, `EZK 14`, `EZK 15`, `EZK 16`).
- **Pass 2A `exegetical_note` preservation:** `10/10` substring assertions across all `7` Pass 2A edits (`13:19`, `14:22`, `16:15`, `16:37`, `16:44`, `16:53`, `16:54`) returned `OK`.
- **Clean-room stock-phrase rescan:** Reduced from `48` hits to `0` verbatim commercial echoes (the script’s `2` substring matches at `13:9` are inside `"inner-council of my people"` / `"inner council of my people"`).
