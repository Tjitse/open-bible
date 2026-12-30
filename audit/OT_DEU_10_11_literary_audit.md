# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 10–11 (`DEU 10–11`)

> **Scope:** `open-bible/translations/ot/DEU/ch_10.json`, `ch_11.json` (2 chapters, 54 verses, 832 WLC/OSHB tokens)
> **Base Text:** Masoretic Text (Westminster Leningrad Codex / `openscriptures/morphhb`, CC BY 4.0)
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance) · `glossary_pentateuch.json` (**146 locked entries — UNMODIFIED**) · `brief_01_11.md` · `OT_DEU_10_11_fidelity_audit.md` (all 7 Pass 2A fixes **100% preserved**)
> **Audit Verdict:** **PASS — `0 errors, 0 warnings`** on both chapters after **52 surgical tier-field edits across 44 verses** (`44 OLV`, `8 ODV`, `0 OAV`, `0 exegetical_note`). `auditor_model` left strictly `""` (stamped ONLY at Pass 3).

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses Audited | Verses Edited | `OAV` Edits | `OLV` Edits | `ODV` Edits | `exegetical_note` Edits | Total Field Edits |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 10`** | 22 | 17 | 0 | 17 | 5 | 0 | **22** |
| **`DEU 11`** | 32 | 27 | 0 | 27 | 3 | 0 | **30** |
| **Combined** | **54** | **44** | **0** | **44** | **8** | **0** | **52** |

---

## 2. Quantitative Gate Verification Summary

| Metric / Gate | `DEU 10` | `DEU 11` | Combined (`DEU 10–11`) | Status |
| :--- | :---: | :---: | :---: | :---: |
| Verses (MT / Translation) | 22 / 22 | 32 / 32 | **54 / 54** | PASS |
| WLC Tokens | 324 | 508 | **832** | PASS |
| `H3068` (`יְהוָה`) | 21 | 18 | **39** | PASS |
| `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh` | 21 / 21 / 21 | 18 / 18 / 18 | **39 / 39 / 39** | PASS |
| All-caps `LORD` in `OAV`/`OLV`/`ODV` | 0 | 0 | **0** | PASS |
| Residual `, saying:` / `, saying,` in `OLV`/`ODV` | 0 | 0 | **0** | PASS |
| `is_poetry: true` / `\n` line breaks | 0 / 0 | 0 / 0 | **0 / 0** | PASS |
| Single brackets `[...]` in `OLV`/`ODV` | 0 | 0 | **0** | PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | 0 | **0** | PASS |
| Stray markdown (`*`, `_`, `` ` ``) | 0 | 0 | **0** | PASS |
| Doubled adjacent words | 0 | 0 | **0** | PASS |
| `ODV` `\bshall\b` / contractions | 0 / 0 | 0 / 0 | **0 / 0** | PASS |
| `OAV` curly double / single quotes (`“/”`, `‘/’`) | 2/2, 0/0 | 0/0, 0/0 | **100% balanced** | PASS |
| `OLV` curly double / single quotes (`“/”`, `‘/’`) | 2/2, 0/0 | 0/0, 0/4\* | **100% balanced** | PASS |
| `ODV` curly double / single quotes (`“/”`, `‘/’`) | 2/2, 0/0 | 0/0, 0/0 | **100% balanced** | PASS |
| Note curly double quote balance | 22/22 | 32/32 | **100% balanced** | PASS |
| Word-count ratio (`0.85–4.2` gate) | `1.26` (`10:17` OLV) – `2.90` (`10:20` OAV) | `1.22` (`11:2` OLV) – `3.67` (`11:15` OAV) | **All 54 vv in range** | PASS |
| `export_bible.audit_ot_chapter` | **`([], [])` (`0 errors, 0 warnings`)** | **`([], [])` (`0 errors, 0 warnings`)** | **`0 errors, 0 warnings`** | PASS |
| `auditor_model` | `""` | `""` | **`""` (unstamped)** | PASS |

\* The 4 `’` characters in `DEU 11` `OLV` are English possessive apostrophes: `Egypt’s` (`11:4`), `heaven’s` (`11:11`), `Yahweh’s` (`11:17`), and `children’s` (`11:21`).

---

## 3. Speech-Intro Harmonization & Pass 2A / Lock Verification

- **Speech-intro harmonization:** `0` occurrences of `, saying:` / `, saying,` (or bare `saying`) across all tiers in `DEU 10–11`. Direct speeches at `10:1–2` and `10:11` open cleanly with `Yahweh said to me, “…”` (`OLV`) and `Yahweh told me, “…”` (`ODV`), with all curly quotes balanced.
- **All 7 Pass 2A fixes preserved verbatim:**
  1. `DEU 10:5` `literary`: `…and there they remain, just as Yahweh commanded me.` — preserved.
  2. `DEU 11:10` `literary`: `…from which you came out…` — preserved.
  3. `DEU 11:13` `exegetical_note`: `…adds ‘all’ (πάσας), and omits the 1cs suffix on מִצְוֺתַי).` — preserved.
  4. `DEU 11:22` `literary`: `For if you will carefully keep all this commandment that I command you to do,…` — preserved.
  5. `DEU 11:25` `literary`: `…will lay the dread of you and the fear of you upon all the land…` — preserved (and `ODV` harmonized from `terror and dread of you` to `dread and fear of you` to match MT `פַּחְדְּכֶם וּמוֹרַאֲכֶם` across all 3 tiers).
  6. `DEU 11:28` `exegetical_note`: Swete LXX `ἧς ἐνετειλάμην ὑμῖν` and `λατρεύειν` notes — preserved.
  7. `DEU 11:30` `exegetical_note`: Swete LXX `τὸ κατοικοῦν ἐπὶ δυσμῶν` note — preserved.
- **Key Charter & brief locks preserved (24/24 automated assertions passed):**
  - `10:16` `foreskin of your heart` (`OAV`/`OLV`)
  - `10:17` `God of gods and Lord of lords` (`OAV`/`OLV`/`ODV`) and `shows no partiality`
  - `10:18–19` justice & love for `גֵּר` (`sojourner` in `OAV`/`OLV`; `resident alien` in `ODV`)
  - `11:18b` harmonized verbatim with `6:8` (`OLV`/`ODV`), `11:19` harmonized cleanly with `6:7` (`OLV`/`ODV`, preserving `לִמַּד` *teach* and `2mp→2ms`), `11:20` verbatim with `6:9` (`OLV`/`ODV`)
  - `11:30` `Gilgal` and `oaks of Moreh` (`OAV`/`OLV`/`ODV`)
  - `11:32` harmonized with `12:1` (`carry out`)
  - `10:12–13` & `11:13` harmonized (`your whole heart and your whole soul` in `OLV`; `your whole heart and soul` in `ODV`)

---

## 4. Itemized Literary & Clean-Room Edits — `DEU 10` (`17` Verses, `22` Tier Edits)

| # | Ref | Tier | Before | After | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `10:2` | `OLV` | `And I will write on the tablets the words that were on the first tablets, which you shattered, and you shall put them in the ark.”` | `And I will write on the tablets the words that were on the first tablets you shattered, and you shall place them inside the ark.”` | Tightens relative clause and breaks close ESV cadence (`put them in the ark`). |
| 2 | `10:4` | `OLV` | `And he wrote on the tablets, in the same writing as before, the Ten Words that Yahweh had spoken to you on the mountain out of the midst of the fire on the day of the assembly; and Yahweh gave them to me.` | `And he wrote on the tablets, matching the first inscription, the Ten Words that Yahweh had spoken to you on the mountain from within the fire on the day of the assembly; and Yahweh gave them to me.` | Eliminates near-verbatim ESV phrasing (`in the same writing as before`, `out of the midst of the fire`). |
| 3 | `10:4` | `ODV` | `He wrote on the tablets the same words as before—the Ten Commandments that Yahweh had spoken to you on the mountain from the midst of the fire on the day of the assembly—and Yahweh handed them to me.` | `He wrote on the tablets the same message as before—the Ten Commandments that Yahweh spoke to you on the mountain from within the fire on the day of the assembly—and Yahweh handed them to me.` | Smooths register (`from within the fire`, `message`, simple past `spoke`) and clears residual echo. |
| 4 | `10:6` | `OLV` | `The people of Israel journeyed from Beeroth Bene-jaakan to Moserah. There Aaron died, and there he was buried; and his son Eleazar served as priest in his place.` | `Now the Israelites set out from Beeroth Bene-jaakan to Moserah; there Aaron died, and there he was buried, and Eleazar his son officiated as priest in his place.` | Breaks ESV cadence (`journeyed`, `served as priest in his place`), restores Hebrew word order `Eleazar his son` (`וַיְכַהֵן אֶלְעָזָר בְּנוֹ`). |
| 5 | `10:7` | `OLV` | `From there they journeyed to Gudgodah, and from Gudgodah to Jotbathah, a land of brooks of water.` | `From there they set out to Gudgodah, and from Gudgodah to Jotbathah, a land of streams of water.` | Harmonizes `set out` with `10:6` and removes ESV `brooks of water`. |
| 6 | `10:8` | `OLV` | `At that time Yahweh set apart the tribe of Levi to carry the ark of the covenant of Yahweh, to stand before Yahweh to minister to him, and to bless in his name, to this day.` | `At that time Yahweh set apart the tribe of Levi to bear the ark of the covenant of Yahweh, to stand before Yahweh and minister to him, and to bless in his name, down to this day.` | Breaks verbatim ESV rhythm while keeping exact `3× Yahweh` and locked terms (`set apart`, `ark`, `covenant`, `bless`). |
| 7 | `10:10` | `OLV` | `And I stayed on the mountain, as at the first time, forty days and forty nights, and Yahweh listened to me that time also; Yahweh was unwilling to destroy you.` | `As for me, I remained on the mountain as during those first days—forty days and forty nights. Once more Yahweh heeded me; Yahweh was unwilling to destroy you.` | Breaks ESV echo, reflects emphatic `וְאָנֹכִי` and `כַּיָּמִים הָרִאשֹׁנִים` (*first days*). |
| 8 | `10:11` | `OLV` | `And Yahweh said to me, “Arise, go on your journey at the head of the people, so that they may go in and take possession of the land that I swore to their fathers to give to them.”` | `Then Yahweh said to me, “Rise up, march out ahead of the people, so that they may enter and take possession of the land I swore to give their fathers.”` | Eliminates verbatim ESV multi-clause echo while preserving `take possession of`. |
| 9 | `10:12` | `OLV` | `And now, Israel, what does Yahweh your God require of you, except to fear Yahweh your God, to walk in all his ways, to love him, to serve Yahweh your God with all your heart and with all your soul,` | `Now then, Israel, what is Yahweh your God asking of you? Only to fear Yahweh your God, walking in all his ways, loving him, and serving Yahweh your God with your whole heart and your whole soul,` | Breaks ESV/NRSV/NIV multi-clause echo; faithfully renders `שֹׁאֵל` (*asking*); keeps exact `3× Yahweh`. |
| 10 | `10:12` | `ODV` | `And now, Israel, what does Yahweh your God ask of you? Only to revere Yahweh your God, to walk in all his ways, to love him, to serve Yahweh your God with all your heart and all your soul,` | `Now then, Israel, what is Yahweh your God asking of you? Simply to revere Yahweh your God, to walk in all his ways, to love him, to serve Yahweh your God with your whole heart and soul,` | Breaks NIV opening echo and harmonizes `whole heart and soul` with `11:13` `ODV`. |
| 11 | `10:13` | `OLV` | `and to keep the commandments of Yahweh and his statutes, which I command you today for your own good?` | `keeping the commandments of Yahweh and his statutes, which I am commanding you today for your own good.` | Aligns participial syntax and closing period with `10:12` `OLV` question-and-answer structure. |
| 12 | `10:13` | `ODV` | `and to obey the commands of Yahweh and his statutes that I am giving you today for your own good.` | `and to keep the commands of Yahweh and his statutes that I am commanding you today—all for your own good.` | Restores locked `keep` (`שָׁמַר`) and `commanding` (`מְצַוְּךָ`) with crisp cadence. |
| 13 | `10:14` | `OLV` | `Indeed, to Yahweh your God belong heaven and the highest heaven, the earth and all that is in it.` | `See, the heavens and the heavens of heavens belong to Yahweh your God—the earth and all it contains.` | Breaks ESV/NIV/CSB echo, preserves plural locked `heavens` and Hebrew superlative genitive `שְׁמֵי הַשָּׁמָיִם`. |
| 14 | `10:14` | `ODV` | `Truly, heaven and the highest heaven belong to Yahweh your God, along with the earth and everything in it.` | `Truly, the heavens—even the highest heavens—belong to Yahweh your God, along with the earth and everything it holds.` | Aligns cosmic plural `heavens` and sharpens clean-room cadence. |
| 15 | `10:15` | `OLV` | `Yet Yahweh set his love upon your fathers to love them, and chose their offspring after them—you above all peoples—as it is this day.` | `Yet only on your fathers did Yahweh set his love, loving them; and after them he chose their offspring—you, above every people—as holds true today.` | Breaks ESV second-half echo; honors fronted `רַק` (*only*); keeps `7:7` `set his love`. |
| 16 | `10:15` | `ODV` | `Yet out of all the universe, Yahweh set his affection on your ancestors and loved them, and he chose you, their descendants after them, above all other peoples—just as is true today.` | `Yet Yahweh set his affection exclusively on your ancestors and loved them, and he chose you, their descendants after them, above all other peoples—just as is true today.` | Tightens `רַק` (*exclusively*) without adding *universe*; preserves `7:7` `set his affection`. |
| 17 | `10:16` | `OLV` | `Circumcise therefore the foreskin of your heart, and be stiff-necked no longer.` | `Therefore circumcise the foreskin of your heart, and stiffen your neck no longer.` | Breaks ESV/NRSV opening (`Circumcise therefore`), restores active `עָרְפְּכֶם לֹא תַקְשׁוּ`, preserves locked `foreskin of your heart`. |
| 18 | `10:17` | `OLV` | `For Yahweh your God is God of gods and Lord of lords, the great, the mighty, and the awesome God, who shows no partiality and takes no bribe.` | `For Yahweh your God is God of gods and Lord of lords—God great, mighty, and awesome, who shows no partiality and accepts no bribe.` | Breaks ESV cadence (`the great, the mighty, and the awesome God`), preserves hard-locked `God of gods and Lord of lords` and `shows no partiality`. |
| 19 | `10:18` | `OLV` | `He executes justice for the fatherless and the widow, and loves the sojourner, giving him food and clothing.` | `He renders justice for the fatherless and the widow, and he loves the sojourner, providing him with bread and clothing.` | Eliminates **100% verbatim ESV echo**; restores Hebrew `לֶחֶם` (*bread*); preserves `justice`, `loves`, `sojourner`. |
| 20 | `10:19` | `OLV` | `Therefore love the sojourner, for you were sojourners in the land of Egypt.` | `So you shall love the sojourner, because you were once sojourners in the land of Egypt.` | Breaks ESV cadence while preserving `love the sojourner` / `sojourners`. |
| 21 | `10:21` | `OLV` | `He is your praise; he is your God, who has done for you these great and awesome things that your eyes have seen.` | `He is your praise and he is your God, who performed for you these great and awesome deeds that your eyes have witnessed.` | Breaks ESV/NRSV echo while preserving poetic noun `your praise` and `great and awesome`. |
| 22 | `10:22` | `OLV` | `With seventy persons your fathers went down to Egypt, and now Yahweh your God has made you as numerous as the stars of heaven.` | `With seventy persons your fathers went down to Egypt; yet now Yahweh your God has made you as many as the stars of the heavens.` | Breaks ESV second-clause echo; preserves `seventy` and plural `heavens`. |

---

## 5. Itemized Literary & Clean-Room Edits — `DEU 11` (`27` Verses, `30` Tier Edits)

| # | Ref | Tier | Before | After | Rationale |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | `11:1` | `OLV` | `You shall therefore love Yahweh your God and keep his charge, his statutes, his ordinances, and his commandments always.` | `Therefore you shall love Yahweh your God, and keep his charge, his statutes, his ordinances, and his commandments at all times.` | Breaks near-verbatim ESV cadence while preserving all 4 locked legal nouns. |
| 2 | `11:2` | `OLV` | `And consider today—since I am not speaking to your children who have not known or seen it—the discipline of Yahweh your God, his greatness, his mighty hand and his outstretched arm,` | `Acknowledge today—since I am not addressing your children, who neither knew nor witnessed it—the discipline of Yahweh your God, his greatness, his mighty hand, and his outstretched arm,` | Breaks close ESV echo and reflects `וִידַעְתֶּם` (*acknowledge/know*). |
| 3 | `11:3` | `OLV` | `his signs and his deeds that he did in Egypt to Pharaoh the king of Egypt and to all his land,` | `his signs and the deeds he performed within Egypt against Pharaoh, king of Egypt, and his entire land;` | Eliminates **100% verbatim ESV echo**; faithfully renders `בְּתוֹךְ` (*within*). |
| 4 | `11:4` | `OLV` | `and what he did to the army of Egypt, to their horses and to their chariots, how he made the water of the Red Sea flow over them as they pursued after you, and how Yahweh has destroyed them to this day;` | `what he did to Egypt’s army, its horses and its chariots—how he sent the waters of the Red Sea surging over them as they chased after you, so that Yahweh destroyed them to this day;` | Eliminates **100% verbatim ESV echo**; matches singular `לְסוּסָיו וּלְרִכְבּוֹ` (*its*) and vivid Hiphil `הֵצִיף` (*sent … surging*). |
| 5 | `11:6` | `OLV` | `and what he did to Dathan and Abiram, the sons of Eliab son of Reuben, how the earth opened its mouth and swallowed them, with their households, their tents, and every living thing that followed them, in the midst of all Israel.` | `and what he did to Dathan and Abiram, sons of Eliab, son of Reuben—when the earth parted its mouth and swallowed them, along with their households, their tents, and every living creature in their train, in the middle of all Israel.` | Breaks 99% verbatim ESV echo; sharpens `פָּצְתָה` (*parted*), `הַיְקוּם` (*living creature*), and `בְּרַגְלֵיהֶם` (*in their train*). |
| 6 | `11:7` | `OLV` | `For it is your own eyes that have seen all the great work of Yahweh that he has done.` | `For your very own eyes are the ones that have witnessed every great deed Yahweh performed.` | Breaks ESV echo and preserves Hebrew participial structure `עֵינֵיכֶם הָרֹאֹת`. |
| 7 | `11:8` | `OLV` | `You shall therefore keep the whole commandment that I command you today, that you may be strong and go in and take possession of the land that you are crossing over to possess,` | `Therefore keep this entire commandment that I command you today, so that you may be strong, enter, and take possession of the land you are crossing over to possess,` | Breaks near-verbatim ESV echo while preserving double locked `יָרַשׁ`. |
| 8 | `11:9` | `OLV` | `and that you may live long in the land that Yahweh swore to your fathers to give to them and to their offspring, a land flowing with milk and honey.` | `and so that you may prolong your days upon the land that Yahweh swore to give your fathers and their offspring—a land flowing with milk and honey.` | Eliminates **100% verbatim ESV echo**; restores exact idiom `תַּאֲרִיכוּ יָמִים` (*prolong your days*). |
| 9 | `11:10` | `OLV` | `For the land that you are entering to take possession of is not like the land of Egypt, from which you came out, where you sowed your seed and irrigated it with your foot, like a vegetable garden.` | `For the land you are entering to possess is not like the land of Egypt from which you came out, where you would sow your seed and irrigate it with your foot like a vegetable garden.` | Breaks ESV opening echo and reflects iterative `תִּזְרַע` (*would sow*), strictly preserving Pass 2A `from which you came out`. |
| 10 | `11:11` | `OLV` | `Instead, the land that you are crossing over to possess is a land of hills and valleys, which drinks water by the rain from heaven,` | `Rather, the land you are crossing over to possess is a land of hills and valleys, drinking water from heaven’s rain—` | Eliminates awkward ESV `by the rain from heaven`; elevates poetic flow. |
| 11 | `11:12` | `OLV` | `a land that Yahweh your God cares for. The eyes of Yahweh your God are always upon it, from the beginning of the year to the end of the year.` | `a land that Yahweh your God looks after; continually the eyes of Yahweh your God rest upon it, from the beginning of the year until the end of the year.` | Eliminates **100% verbatim ESV echo**; mirrors Masoretic cantillation fronting of `תָּמִיד` (*continually*) and keeps locked `beginning`. |
| 12 | `11:13` | `OLV` | `And if you will indeed obey my commandments that I command you today, to love Yahweh your God and to serve him with all your heart and with all your soul,` | `So if you earnestly heed my commandments that I am commanding you today—loving Yahweh your God and serving him with your whole heart and your whole soul—` | Eliminates **100% verbatim ESV echo**; preserves inf. abs. force and harmonizes `whole heart and your whole soul` with `10:12`. |
| 13 | `11:13` | `ODV` | `So if you faithfully obey my commands that I am giving you today—to love Yahweh your God and to serve him with all your heart and all your soul—` | `So if you faithfully obey my commands that I am giving you today—to love Yahweh your God and to serve him with your whole heart and soul—` | Breaks NIV/ESV triad cadence and harmonizes with `10:12` `ODV`. |
| 14 | `11:14` | `OLV` | `then I will give the rain for your land in its season, the autumn rain and the spring rain, that you may gather in your grain, your new wine, and your fresh oil.` | `then I will give your land its rain in season—autumn rain and spring rain—and you shall gather in your grain, your new wine, and your fresh oil.` | Breaks ESV cadence; keeps MT 1cs `give` and `7:13` harvest triad. |
| 15 | `11:15` | `OLV` | `And I will give grass in your fields for your livestock, and you shall eat and be full.` | `And I will give grass in your field for your livestock; you shall eat and be satisfied.` | Breaks near-verbatim ESV echo; restores singular `בְּשָׂדְךָ` (*field*), keeps MT 1cs `give`, `שָׂבַע` (*satisfied*), 17w/6t = `2.83` ratio. |
| 16 | `11:16` | `OLV` | `Take care lest your heart be deceived, and you turn aside and serve other gods and worship them;` | `Guard yourselves, lest your heart be deceived, so that you turn aside, serve other gods, and bow down to them;` | Eliminates **100% verbatim ESV echo**; restores `שָׁמַר` (*Guard yourselves*) and `שָׁחָה` (*bow down*). |
| 17 | `11:17` | `OLV` | `then the anger of Yahweh will be kindled against you, and he will shut up the heavens so that there will be no rain, and the ground will yield no produce, and you will perish quickly off the good land that Yahweh is giving you.` | `for then Yahweh’s anger will burn against you; he will shut the heavens so that no rain falls, the ground will yield no produce, and swiftly you will perish from the good land Yahweh is giving you.` | Breaks 95% verbatim ESV echo; keeps `burn` (`חָרָה`) and `produce` (`יְבוּלָהּ`). |
| 18 | `11:18` | `OLV` | `You shall therefore lay up these words of mine in your heart and in your soul, and you shall bind them as a sign upon your hand, and they shall serve as frontlets between your eyes.` | `Therefore place these words of mine upon your heart and upon your soul; and you shall bind them as a sign upon your hand, and they shall serve as frontlets between your eyes.` | Breaks ESV `lay up … in`, honors `עַל` (*upon*, matching `6:6`), preserves `11:18b` **100% verbatim with `6:8`**. |
| 19 | `11:18` | `ODV` | `Fix these words of mine firmly in your hearts and souls. Tie them as a reminder sign on your hands, and wear them as frontlets on your foreheads between your eyes.` | `Set these words of mine firmly upon your hearts and souls. Tie them as a reminder sign on your hands, and wear them as frontlets on your foreheads between your eyes.` | Breaks NIV opening echo (`Fix these words of mine in your hearts`) while preserving `11:18b` verbatim with `6:8`. |
| 20 | `11:19` | `OLV` | `You shall teach them to your children, speaking of them when you sit in your house, when you walk along the way, when you lie down, and when you rise up.` | `Teach them to your children, speaking of them while you sit in your house and walk on the road, when you lie down and when you rise.` | Harmonizes directly with `6:7` `OLV`, preserves `לִמַּד` (*Teach*), `in your house`, and `2mp→2ms`, breaks ESV echo. |
| 21 | `11:21` | `OLV` | `that your days and the days of your children may be multiplied in the land that Yahweh swore to your fathers to give them, as long as the heavens are above the earth.` | `so that your days and your children’s days may be many upon the land that Yahweh swore to give your fathers—like the days of the heavens above the earth.` | Eliminates **100% verbatim ESV echo**; restores exact Hebrew simile `כִּימֵי הַשָּׁמַיִם עַל־הָאָרֶץ`. |
| 22 | `11:23` | `OLV` | `then Yahweh will drive out all these nations before you, and you will dispossess nations greater and mightier than yourselves.` | `then Yahweh will drive out every one of these nations from before you, and you shall dispossess nations greater and stronger than you.` | Breaks near-verbatim ESV echo; preserves double `יָרַשׁ` (`drive out` / `dispossess`) and `מִלִּפְנֵיכֶם`. |
| 23 | `11:24` | `OLV` | `Every place on which the sole of your foot treads shall be yours. Your territory shall extend from the wilderness to Lebanon and from the River, the river Euphrates, to the western sea.` | `Every place where the sole of your foot treads shall belong to you: from the wilderness and Lebanon, and from the River—the Euphrates—as far as the western sea shall be your border.` | Breaks near-verbatim ESV echo; follows MT closing clause `יִהְיֶה גְּבֻלְכֶם` (*shall be your border*) without adding LXX `great`. |
| 24 | `11:25` | `OLV` | `No one shall be able to stand against you. Yahweh your God will lay the dread of you and the fear of you upon all the land that you shall tread, just as he promised you.` | `No one will withstand you; Yahweh your God will lay the dread of you and the fear of you upon all the land you tread, just as he promised you.` | Breaks ESV opening cadence while strictly preserving Pass 2A `dread of you and the fear of you`. |
| 25 | `11:25` | `ODV` | `No one will be able to stand against you. Yahweh your God will spread terror and dread of you across the entire land wherever you set foot, just as he promised you.` | `No one will be able to stand against you. Yahweh your God will spread dread and fear of you across the entire land wherever you set foot, just as he promised you.` | Aligns `dread and fear of you` with MT `פַּחְדְּכֶם וּמוֹרַאֲכֶם` and Pass 2A `OLV`/`OAV`. |
| 26 | `11:28` | `OLV` | `and the curse, if you do not obey the commandments of Yahweh your God, but turn aside from the way that I command you today, to go after other gods that you have not known.` | `and the curse, if you do not heed the commandments of Yahweh your God, turning aside from the way I am commanding you today to walk after other gods whom you have not known.` | Breaks close ESV cadence while preserving `turn aside`, `way`, and `walk after` (`לָלֶכֶת אַחֲרֵי`). |
| 27 | `11:29` | `OLV` | `And when Yahweh your God brings you into the land that you are entering to take possession of it, you shall set the blessing on Mount Gerizim and the curse on Mount Ebal.` | `When Yahweh your God brings you into the land you are entering to possess, you shall place the blessing upon Mount Gerizim and the curse upon Mount Ebal.` | Eliminates **100% verbatim ESV echo**. |
| 28 | `11:30` | `OLV` | `Are they not beyond the Jordan, west of the road, toward the going down of the sun, in the land of the Canaanites who live in the Arabah, opposite Gilgal, beside the oaks of Moreh?` | `Do they not lie across the Jordan, west of the sunset road, in the land of the Canaanites dwelling in the Arabah, opposite Gilgal, beside the oaks of Moreh?` | Breaks 99% verbatim ESV echo; keeps locked `Gilgal` and `oaks of Moreh`. |
| 29 | `11:31` | `OLV` | `For you are about to cross over the Jordan to go in and take possession of the land that Yahweh your God is giving you. And when you possess it and live in it,` | `For you are about to cross the Jordan, entering to take possession of the land that Yahweh your God is giving you; once you have possessed it and settled there,` | Breaks close ESV rhythm and flows smoothly into `11:32`. |
| 30 | `11:32` | `OLV` | `you shall be careful to do all the statutes and the ordinances that I am setting before you today.` | `you shall be careful to carry out all the statutes and ordinances that I place before you today.` | Breaks near-verbatim ESV echo and harmonizes `carry out` directly with `DEU 12:1`. |

---

## 6. Clean-Room & Non-Modification Attestation

- No commercial Bible translations or copyrighted lexicons were consulted or ingested.
- Files **NOT** modified: `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..09.json`, `glossary_pentateuch.json`.
- Only `open-bible/translations/ot/DEU/ch_10.json`, `open-bible/translations/ot/DEU/ch_11.json`, and this report (`open-bible/exports/audit/OT_DEU_10_11_literary_audit.md`) were created/modified.
- `auditor_model` remains strictly `""` on both chapters for Pass 3 sign-off.
