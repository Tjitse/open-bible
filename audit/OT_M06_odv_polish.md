# OT Batch M06 — `ODV` (`dynamic`) Polish Audit: Jeremiah 14–26

- **Scope:** `json/ot/JER/ch_14.json` through `ch_26.json` (`13` chapters, `303` verses, `122` poetry verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\JER\ch_14.json`–`ch_26.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_14.json`–`ch_26.json`:

| State | SHA-256 |
|---|---|
| **Before** | `4ec7de9598708cba15f33ee3a45f860db08e5c440017f6dadf46addf6ce71bba` |
| **After** | `4ec7de9598708cba15f33ee3a45f860db08e5c440017f6dadf46addf6ce71bba` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 14 | 22 | 646 | 726 | 580 | -10.2% | -20.1% | 8 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 1.22–2.33 | 0 / 0 |
| 15 | 21 | 637 | 751 | 571 | -10.4% | -24.0% | 14 → 0 | 3 → 0 | 8 → 0 | 0 | 0 | 1.40–2.67 | 0 / 0 |
| 16 | 21 | 601 | 696 | 548 | -8.8% | -21.3% | 6 → 0 | 9 → 0 | 9 → 0 | 0 | 0 | 1.10–2.00 | 0 / 0 |
| 17 | 27 | 748 | 820 | 693 | -7.4% | -15.5% | 10 → 0 | 10 → 0 | 9 → 0 | 0 | 0 | 1.17–2.50 | 0 / 0 |
| 18 | 23 | 602 | 636 | 513 | -14.8% | -19.3% | 7 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 0.88–2.36 | 0 / 0 |
| 19 | 15 | 491 | 535 | 430 | -12.4% | -19.6% | 1 → 0 | 7 → 0 | 6 → 0 | 0 | 0 | 1.19–2.00 | 0 / 0 |
| 20 | 18 | 544 | 580 | 467 | -14.2% | -19.5% | 6 → 0 | 5 → 0 | 3 → 0 | 0 | 0 | 1.06–2.17 | 0 / 0 |
| 21 | 14 | 438 | 440 | 356 | -18.7% | -19.1% | 1 → 0 | 5 → 0 | 3 → 0 | 0 | 0 | 1.00–2.08 | 0 / 0 |
| 22 | 30 | 792 | 883 | 701 | -11.5% | -20.6% | 4 → 0 | 10 → 0 | 6 → 0 | 0 | 0 | 1.00–2.09 | 0 / 0 |
| 23 | 40 | 1,055 | 1,201 | 982 | -6.9% | -18.2% | 6 → 0 | 7 → 0 | 7 → 0 | 0 | 0 | 1.22–2.42 | 0 / 0 |
| 24 | 10 | 317 | 322 | 265 | -16.4% | -17.7% | 2 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 1.12–2.14 | 0 / 0 |
| 25 | 38 | 1,019 | 1,093 | 869 | -14.7% | -20.5% | 16 → 0 | 8 → 0 | 9 → 0 | 0 | 0 | 0.86–2.14 | 0 / 0 |
| 26 | 24 | 729 | 763 | 562 | -22.9% | -26.3% | 2 → 0 | 6 → 0 | 8 → 0 | 0 | 0 | 0.91–2.25 | 0 / 0 |
| **TOT** | **303** | **8,619** | **9,446** | **7,537** | **-12.6%** | **-20.2%** | **83 → 0** | **84 → 0** | **77 → 0** | **0** | **0** | **0.86–2.67** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JER 14:13** (`Sovereign Yahweh` compound preserved, em-dash/semicolon and padding cleared):
  - **Before:** “Then I protested, “Ah, Sovereign Yahweh! Look—the prophets keep telling them, ‘You will never see war, and famine will never strike you; instead, I will give you assured, lasting peace right here in this place!’””
  - **After:** “I protested, “Ah, Sovereign Yahweh! Look, the prophets tell them, ‘You will never see the sword or suffer famine. I will give you lasting peace in this place.’””

- **JER 15:3** (`>=32w` sentence split into three crisp clauses, `declares Yahweh` locked):
  - **Before:** “I will assign four distinct agents of ruin against them, declares Yahweh: the sword to slay, dogs to drag their corpses away, and the birds of the sky and wild beasts of the earth to devour and finish them off.”
  - **After:** “I will send four kinds of destroyers against them, declares Yahweh. The sword will kill, and dogs will drag them off. Birds of the sky and wild beasts of the earth will devour and destroy them.”

- **JER 17:5 & 17:7** (Charter §4.2 gendered `הַגֶּבֶר` restored as `the man`, bloat trimmed, exact poetry lineation preserved):
  - **Before (17:5):** “This is what Yahweh says:\n“Cursed is anyone who depends on mere humans,\nresting on fragile human power\nwhile his heart abandons Yahweh.”
  - **After (17:5):** “This is what Yahweh says:\n“Cursed is the man who trusts in mere humans,\nmaking flesh his strength,\nwhile his heart turns away from Yahweh.”
  - **Before (17:7):** “Blessed is anyone who counts on Yahweh,\nfinding complete security in Yahweh himself.”
  - **After (17:7):** “Blessed is the man who trusts in Yahweh,\nwhose confidence is Yahweh himself.”

- **JER 17:9** (critical anchor — restored **`heart is more deceitful`**, semicolon & em-dash removed, exact 2 lines / 1 `\n` preserved):
  - **Before:** “Nothing is more devious than the human heart; its sickness defies all cure—\nwho could ever understand it?”
  - **After:** “The heart is more deceitful than anything else, and incurably sick.\nWho can understand it?”

- **JER 18:4** (potter’s house anchor — tight, clear modern English):
  - **Before:** “The clay pot he was shaping became flawed in his hands, so the potter reshaped that same clay into another vessel, just as he saw fit to make it.”
  - **After:** “The clay pot he was shaping became flawed in his hands. So he reshaped it into another vessel, just as he saw fit.”

- **JER 20:7 & 20:9** (Confession anchor — `enticed` & `fire trapped in my bones` retained, padding cut, `;` removed, exact 4 lines / 3 `\n` preserved):
  - **Before (20:7):** “You enticed me, Yahweh, and I let myself be won over;\nyou were simply too strong for me, and you prevailed!\nFrom morning to night I am treated like a joke;\neveryone sneers at me.”
  - **After (20:7):** “You enticed me, Yahweh, and I gave in.\nYou were stronger than I, and you prevailed.\nAll day long I am a laughingstock.\nEveryone mocks me.”
  - **Before (20:9):** “Yet whenever I say, “I will never mention him again\nor speak another word in his name,”\nhis word burns inside my heart like a blazing fire trapped in my bones;\nI grow exhausted trying to hold it in, and I simply cannot!”
  - **After (20:9):** “When I say, “I will not mention him\nor speak in his name again,”\nhis word burns in my heart like fire trapped in my bones.\nI grow weary holding it in. I cannot.”

- **JER 23:5–6** (Messianic anchor — **`righteous Branch`** and **`Yahweh Is Our Righteousness`** preserved, quote nesting standardized inside `23:5–8` speech):
  - **Before (23:5):** “Watch! A time is coming, declares Yahweh, when I will raise up a righteous Branch from David’s line. He will rule as a wise king, securing justice and righteousness everywhere in the land.”
  - **After (23:5):** ““The days are coming, declares Yahweh, when I will raise up a righteous Branch for David. He will reign as a wise king, upholding justice and righteousness in the land.”
  - **Before (23:6):** “During his reign, Judah will be rescued and Israel will live in complete security. And this is the name he will be given: “Yahweh Is Our Righteousness.””
  - **After (23:6):** “In his days Judah will be saved, and Israel will live in safety. This is the name he will be called: ‘Yahweh Is Our Righteousness.’”

- **JER 24:8** (parenthetical em-dash clause & stiff `for` smoothed cleanly):
  - **Before:** ““Yet just like those bad figs that are far too rotten to eat—for this is what Yahweh says—that is how I will treat King Zedekiah of Judah, his officials, the survivors of Jerusalem left behind in this land, and those who have settled in Egypt.”
  - **After:** “Yet this is what Yahweh says: Think of those bad figs, too rotten to eat. That is how I will treat King Zedekiah of Judah, his officials, Jerusalem’s survivors in this land, and those living in Egypt.”

- **JER 26:8, 26:16, 26:19** (natural conversational contractions strictly in human prose dialogue, exact `Yahweh` count restored in `26:19`):
  - **Before (26:16):** “Then the officials and all the people answered the priests and the prophets: “This man does not deserve the death sentence, because he has spoken to us in the name of Yahweh our God!””
  - **After (26:16):** “The officials and all the people told the priests and prophets, “This man doesn’t deserve death. He spoke to us in the name of Yahweh our God.””
  - **Before (26:19):** “Did King Hezekiah of Judah or anyone in Judah execute him? Not at all! Did Hezekiah not revere Yahweh and plead for Yahweh’s favor, so that Yahweh relented and held back the disaster he had pronounced against them? Yet here we are, about to bring a terrible calamity down on our own heads!””
  - **After (26:19):** “Did King Hezekiah or anyone in Judah kill him? No! Didn’t he fear Yahweh and seek Yahweh’s favor, so Yahweh relented from the disaster he announced? Yet we are about to bring terrible harm on ourselves.””

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (chs 14–26):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py JER` (whole-book check):** **0 errors and 0 warnings anywhere in JER 14–26** (the sole whole-book flags are outside this batch: `JER 44:23` `YAHWEH_LOW` and `JER 43:7` `ratio 0.82`).
- **Divine Name Lock (`odv.count("Yahweh") >= count(H3068+H3069)` per verse):** **PASS** (`0` deficits across all 303 verses; `23:38`, `24:1`, `25:17`, `26:2`, and `26:19` explicitly brought up to full parity).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Compound & Glossary Locks:** **`Sovereign Yahweh`** (`14:13`), **`Yahweh of armies`**, **`Yahweh God of armies`** (`15:16`), **`This is what Yahweh says`**, **`declares Yahweh`**, **`surviving remnant`** (`15:9`, `23:3`, `25:20`), **`unfailing love`** (`16:5`), **`righteous Branch`** (`23:5`), **`Yahweh Is Our Righteousness`** (`23:6`), **`burden`** (`23:33–38`), **`Nebuchadnezzar`** (`21:2`), **`groan`** (`22:23`), **`Woe`**, **`detestable idols`**, **`abominations`**, **`Baal`** — all preserved.
- **Punctuation & Sentence Length:** `;` **`83 → 0`**, `—` **`84 → 0`**, `>=32w` **`77 → 0`**.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0` stiff conjunctions (only natural temporal preposition `“For twenty-three years,` in `25:3`).
- **Filler intensifiers / bloat words:** `0` (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `whatsoever`, `altogether`).
- **Contractions:** `3` verses (`26:8` `You’re`, `26:16` `doesn’t`, `26:19` `Didn’t`), ALL strictly inside outer human prose dialogue (`dq_depth = 1`), **0** in `is_poetry: true` verses, **0** in prophetic oracles, divine speeches, or prayers.
- **Poetry `\n` Parity:** **122 / 122 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`, triple-nested `“ ... ‘ ... “ ... ” ... ’ ... ”` in `23:38`):** **0** imbalances across all 13 chapters.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.86–2.67`** (strictly inside bounds on all 303 verses).
- **Note-sensitive MT choice preserved:** `JER 15:14` kept as MT `send you away with your enemies` (`וְהַעֲבַרְתִּי`) rather than conflating with LXX/17:4 `make you serve`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JER 14:18 | wander the land without understanding | סָחֲרוּ אֶל־אֶרֶץ וְלֹא יָדָעוּ | went into a land they did not know | MT coordinates `סָחֲרוּ` (`go about/traffic`) with `וְלֹא יָדָעוּ` (`without knowing`); Swete LXX construes exile into an unknown land. |
| JER 15:11 | set you free for good | אִם־לֹא שֵׁרִיתִיךָ לְטוֹב | strengthened you for good / (LXX) Jeremiah’s protest | Qere `שֵׁרִיתִיךָ` (vs. Ketiv `שרותך`) can mean `deliver/release` or Aramaizing `fortify`; LXX attributes the verse to Jeremiah rather than Yahweh. |
| JER 15:14 | send you away with your enemies | וְהַעֲבַרְתִּי אֶת־אֹיְבֶיךָ | make you serve your enemies | MT reads `עָבַר` (`pass over`), whereas LXX and the parallel in `17:4` read graphically near-identical `עָבַד` (`serve/enslave`). |
| JER 17:9 | more deceitful than anything else, and incurably sick | עָקֹב הַלֵּב מִכֹּל וְאָנֻשׁ הוּא | deep beyond all things, and it is a human | `עָקֹב` echoes Jacob (`יַעֲקֹב`); Swete LXX vocalizes consonantally identical `אנוש` as `אֱנוֹשׁ` (`mortal human`) rather than `אָנוּשׁ` (`incurably sick`). |
| JER 17:16 | hurried away from serving as a shepherd after you | לֹא־אַצְתִּי מֵרֹעֶה אַחֲרֶיךָ | pressed you for calamity | Re-vocalizing `מֵרֹעֶה` (`from shepherding`) as `מֵרָעָה` (`for evil/disaster`) shifts the line from pastoral fidelity to denying eagerness for judgment. |
| JER 22:23 | how you will groan | מַה־נֵּחַנְתְּ | how pitied you will be! | MT points as Niphal of `חָנַן` (`be pitied`, ironic); ODV/OLV follow LXX/Syriac/Vulgate pointing as Niphal of `אָנַח` (`groan`), matching the `exegetical_note`. |
| JER 23:33 | What burden? I will cast you off | אֶת־מַה־מַּשָּׂא וְנָטַשְׁתִּי אֶתְכֶם | You are the burden, and I will cast you off | Swete LXX reads `אַתֶּם הַמַּשָּׂא` (`You are the burden`), dividing the consonantal string slightly differently from MT `אֶת־מַה־מַּשָּׂא`. |

---

## Note-vs.-ODV Flags

None. Both `exegetical_note` entries that explicitly reference `ODV` (`JER 21:2` standardized **`Nebuchadnezzar`** and `JER 22:23` **`how you will groan`** from `אָנַח`), as well as the MT-vs.-LXX reading highlighted in `JER 15:14` (`וְהַעֲבַרְתִּי`, `send you away`), remain 100% consistent with the polished `ODV` text.
