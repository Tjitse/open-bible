# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 4–9 (`DEU 4–9`, 182 Verses)

> **Audit Scope:** Pass 2B speech-intro harmonization, clean-room anti-echo audit, and literary/register polish across `ch_04.json`–`ch_09.json` (`49 + 33 + 25 + 26 + 20 + 29 = 182` verses, `813 + 472 + 318 + 412 + 293 + 499 = 2,807` WLC/OSHB tokens).
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — **unmodified**), `data/ot/DEU/brief_01_11.md`, `exports/audit/OT_DEU_04_09_fidelity_audit.md` (**all 3 Pass 2A apparatus fixes preserved**), and `translations/ot/EXO/ch_20.json` (**Decalogue harmonization preserved**).
> **Pass 3 Stamp Policy:** `auditor_model` intentionally left `""` across all six JSON files (stamped exclusively at Pass 3).
> **Result Summary:** **115 surgical tier-edits applied across 107 verses** (`OAV: 0`, `OLV: 107`, `ODV: 8`); **`export_bible.audit_ot_chapter('DEU', ch, src_ch, tr_ch)`** returns **`0 errors, 0 warnings`** on all six chapters.

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses Edited | `analytical` (`OAV`) | `literary` (`OLV`) | `dynamic` (`ODV`) | Total Tier-Edits | Primary Categories |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`DEU 4`** | 41 | 0 | 41 | 4 | **45** | Clean-room anti-echo across Horeb aniconism & monotheism (`4:1–45`), register cleanup (`from your midst`, `out of the midst of`, `from the midst of`, `Furthermore`, `so as to`, `prolong your days`, `lay it to your heart`), preserving `4:2` `from it`, `4:24` `consuming fire`, `4:32` `created`, `4:34` `trials`, `4:35/39` monotheism, `4:48` `Mount Sion` |
| **`DEU 5`** | 16 | 0 | 16 | 3 | **19** | Frame verses (`5:1, 3–5, 22–29, 31–33`) clean-room anti-echo & register cleanup (`out of the midst of`, `from the midst of`, `such a heart`) + unique `5:14` `OLV` tail (`as well as you` → `just as you do`); **shared `EXO 20:2–17` Decalogue harmonies 100% untouched** |
| **`DEU 6`** | 13 | 0 | 13 | 1 | **14** | Clean-room anti-echo (`6:1–3, 7, 10–13, 15, 17–18, 20, 23`), register cleanup (`in your midst`, `What is the meaning of`); **`6:4–5` *Shema* 100% untouched** |
| **`DEU 7`** | 20 | 0 | 20 | 0 | **20** | Clean-room anti-echo across seven-nations `חֵרֶם`, election love (`7:6–10`), fertility (`7:13`), and contagious ban (`7:25–26`); register cleanup (`Moreover`, `in your midst`); **`7:6` `treasured possession` preserved** |
| **`DEU 8`** | 7 | 0 | 7 | 0 | **7** | Clean-room anti-echo (`8:1–2, 9–10, 15–16, 18`), register cleanup (`so as to`); **`8:3` *not by bread alone* 100% untouched** |
| **`DEU 9`** | 10 | 0 | 10 | 0 | **10** | Clean-room anti-echo across anti-meritocratic conquest (`9:4–6`) & Golden Calf recap (`9:10, 12–14, 18–20`), register cleanup (`out of the midst of`, `Furthermore`, `indeed,`, `on that occasion`, `exceedingly`); **`9:3` `consuming fire` & `9:26` compound lock 100% untouched** |
| **Total** | **107** | **0** | **107** | **8** | **115** | **0** residual `OLV`/`ODV` `, saying:` / `, saying,` speech intros |

---

## 2. Quantitative & Machine-Verified Gate Summary

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | Double Quotes (`“…”`) | Nested Single (`‘…’`) | `auditor_model` | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 4`** | 49 | 813 | 29 | 0 | 29 | 29 | 29 | `2/2` (all tiers) | `0/0` (all tiers) | `""` | `0 err / 0 warn` |
| **`DEU 5`** | 33 | 472 | 24 | 0 | 24 | 24 | 24 | `3/3` (all tiers) | `1/1` (`5:30`, all tiers) | `""` | `0 err / 0 warn` |
| **`DEU 6`** | 25 | 318 | 22 | 0 | 22 | 22 | 22 | `2/2` (all tiers) | `0/0` (all tiers) | `""` | `0 err / 0 warn` |
| **`DEU 7`** | 26 | 412 | 20 | 0 | 20 | 20 | 20 | `1/1` (all tiers) | `0/0` (all tiers) | `""` | `0 err / 0 warn` |
| **`DEU 8`** | 20 | 293 | 13 | 0 | 13 | 13 | 13 | `1/1` (all tiers) | `0/0` (all tiers) | `""` | `0 err / 0 warn` |
| **`DEU 9`** | 29 | 499 | 33 | **1** (`9:26`) | 34 | 34 | 34 | `6/6` (all tiers) | `1/1` (`9:28`, all tiers) | `""` | `0 err / 0 warn` |
| **Total** | **182** | **2,807** | **141** | **1** | **142** | **142** | **142** | **`15/15` (all tiers)** | **`2/2` (all tiers)** | **`""`** | **`0 err / 0 warn`** |

### Formatting, Lock & Clean-Room Verification
- **Word Ratios (`0.85–4.20`):** **MIN `0.95`** (`4:42` `ODV`, `21w / 22t`), **MAX `3.80`** (`6:7` `OAV`, `38w / 10t`).
- **Divine Name & `LORD` Ban:** **142 / 142** Tetragrammaton occurrences match exactly per verse (`OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh`); **0** all-caps `LORD`; **0** cross-tier leaks.
- **Pass 2A Apparatus Fixes Preserved (`100%`):**
  - `DEU 5:22` `exegetical_note`: retained `the cloud and the thick darkness`.
  - `DEU 7:9` `exegetical_note`: retained `3rd of 4 in Deut 1–11`.
  - `DEU 9:22` `exegetical_note`: retained `וּבְתַבְעֵרָה` and `וּבְקִבְרֹת הַתַּאֲוָה`.
- **Hard Locks & Shared Harmonies Preserved (`100%`):**
  - **`DEU 5:6–21` ↔ `EXO 20:2–17`:** Verbatim match across all 3 tiers preserved on `5:6` (`20:2`), `5:7` (`20:3`), `5:10` (`20:6`), `5:11` (`20:7`), `5:13` (`20:9`), and `5:17` (`20:13`); `5:17–19` strictly **`4–6w`** (`5:17` = `4w/4w/4w`, `5:18` = `6w/6w/5w`, `5:19` = `5w/5w/4w`); only the unique Deuteronomic `5:14` `OLV` tail (`as well as you` → `just as you do`) was polished.
  - **`DEU 6:4–5` (*Shema*):** Untouched across all 3 tiers (`OLV`: `Hear, O Israel: Yahweh our God, Yahweh is one.` / `And you shall love Yahweh your God with all your heart, with all your soul, and with all your might.`).
  - **`DEU 7:6`:** `treasured possession` preserved in `OLV` and `ODV` (`treasured-possession` in `OAV`).
  - **`DEU 8:3` (*not by bread alone*):** Untouched across all 3 tiers.
  - **`DEU 9:26` (Compound `אֲדֹנָי יְהוִה`):** Untouched — **`OAV = Lord YHWH`**, **`OLV = Lord Yahweh`**, **`ODV = Sovereign Yahweh`** (`2×` Tetragrammaton).
  - **`DEU 4:2`:** `from it` (`מִמֶּנּוּ` 3ms); **`4:24` / `9:3`:** `consuming fire`; **`4:35, 39`:** `there is no other besides him` / `there is no other`; **`5:27`:** masculine 2ms sense for `וְאַתְּ`; **`5:10, 7:9, 8:2`:** K/Q *Qere* (`my/his commandments`) preserved.
- **Residual Style / Mechanics Gates:**
  - Speech-intro `, saying:` / `, saying,` in `OLV`/`ODV`: **0** *(note: `9:2` `ODV` `heard the saying,` translates the noun/proverb idiom, not `לֵאמֹר`, and was retained)*.
  - `in/out of/from the midst of`, `in your midst`, `so as to`, `thereby`, `exceedingly`, `moreover`, `furthermore`, `indeed,`, `such a heart`, `lay it to your heart`, `prolong your days`, `what is the meaning of`, `on that occasion`, `as well as you`, `unto`, `lest`, `behold`, `came to pass` in `OLV`/`ODV`: **0**.
  - `ODV` `\bshall\b`: **0**; `ODV` English contractions: **0**.
  - Single square brackets `[...]` in `OLV`/`ODV`: **0**.
  - Straight ASCII quotes (`'`/`"`) in tiers or notes: **0**.
  - Stray markdown (`*`/`_`) in tiers or notes: **0**.
  - Doubled adjacent words: **0**.
  - Poetry (`is_poetry: false`, `\n` count): **0 / 182**.
  - Plural possessives (`sons’` in `4:9 OLV`, `fathers’` in `5:9 ODV`) verified separately from true nested single quotes (`5:30`: `1/1`, `9:28`: `1/1`).
- **Untouched Protected Files:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..03.json`, and `data/ot/glossary_pentateuch.json` (**146 entries**).

---

## 3. Itemized Audit Ledger (All 115 Tier-Edits Across 107 Verses)

### 3.1 Deuteronomy 4 (`45` Tier-Edits Across `41` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`4:1`** | `OLV` | Clean-room anti-echo (ESV clause cadence) | `Now, Israel, listen to the statutes and ordinances I am teaching you to practice, so that you may live, enter, and take possession of the land Yahweh, the God of your fathers, is giving you.` |
| **`4:2`** | `OLV` | Clean-room anti-echo; preserve `from it` lock | `Do not add to the word I command you, nor take anything from it, in order to keep the commandments of Yahweh your God that I command you.` |
| **`4:3`** | `OLV` | Remove `from your midst`; crisp cadence | `With your own eyes you saw what Yahweh did at Baal-peor: every man who went after Baal-peor, Yahweh your God destroyed from among you.` |
| **`4:6`** | `OLV` | Clean-room anti-echo | `Observe them and put them into practice, for this will prove your wisdom and discernment before the peoples. When they hear all these statutes, they will say, “Surely this great nation is a wise and discerning people.”` |
| **`4:7`** | `OLV` | Clean-room anti-echo | `What great nation has a god as close to it as Yahweh our God is to us every time we call on him?` |
| **`4:8`** | `OLV` | Clean-room anti-echo | `And what great nation possesses statutes and ordinances as righteous as all this law I place before you today?` |
| **`4:9`** | `OLV` | Clean-room anti-echo; keep `soul` & `sons` | `Only watch yourself closely and guard your soul with care, so that you never forget what your eyes have seen or let those things slip from your heart all the days of your life. Make them known to your sons and to your sons’ sons:` |
| **`4:10`** | `OLV` | Clean-room anti-echo | `remember the day you stood before Yahweh your God at Horeb, when Yahweh told me, “Assemble the people before me so I can let them hear my words; then they will learn to fear me all the days they live on the earth, and teach their children.”` |
| **`4:11`** | `OLV` | Clean-room anti-echo; drop unexpressed `wrapped in`, mirror `thick darkness` | `You approached and stood below the mountain while it blazed with fire reaching to the heart of heaven—darkness, cloud, and thick darkness.` |
| **`4:12`** | `OLV` | Remove `out of the midst of`; anti-echo | `Then Yahweh spoke to you from within the fire. You heard the sound of words, yet saw no form at all—nothing but a voice.` |
| **`4:12`** | `ODV` | Remove `from the midst of` | `Then Yahweh spoke to you from inside the fire. You heard the sound of his words, yet saw no visible shape at all—only a voice.` |
| **`4:13`** | `OLV` | Clean-room anti-echo; keep `Ten Words` | `He announced his covenant to you—the Ten Words—commanding you to fulfill them, and inscribed them on two stone tablets.` |
| **`4:14`** | `OLV` | Clean-room anti-echo | `At that time Yahweh instructed me to teach you statutes and ordinances to practice in the land you are crossing over to possess.` |
| **`4:15`** | `OLV` | Remove `out of the midst of`; anti-echo | `Guard yourselves closely, therefore, since you saw no form on the day Yahweh spoke to you at Horeb from within the fire.` |
| **`4:15`** | `ODV` | Remove `from the midst of` | `Watch yourselves very carefully! Remember that you saw no visible shape on the day Yahweh spoke to you at Horeb from inside the fire.` |
| **`4:16`** | `OLV` | Clean-room anti-echo | `Do not corrupt yourselves by crafting a carved image—a figure of any kind, whether shaped like male or female,` |
| **`4:17`** | `OLV` | Clean-room anti-echo; align `שָׁמַיִם` (`sky`, not `air`) | `shaped like any beast on the earth, any winged bird flying across the sky,` |
| **`4:18`** | `OLV` | Clean-room anti-echo | `anything creeping on the ground, or any fish in the waters beneath the earth.` |
| **`4:19`** | `OLV` | Clean-room anti-echo; preserve `allotted` lock | `And do not lift your eyes to heaven, gazing at the sun, the moon, and the stars—all the heavenly host—and let yourself be lured away to bow down and serve them; Yahweh your God has allotted them to all the peoples under all heaven.` |
| **`4:20`** | `OLV` | Clean-room anti-echo | `You, however, Yahweh claimed for himself and led out of Egypt’s iron-smelting furnace, to be a people of his inheritance, as you are today.` |
| **`4:21`** | `OLV` | Remove `Furthermore,`; anti-echo | `Yet Yahweh grew angry with me on your account and swore that I would not cross the Jordan or enter the good land Yahweh your God is giving you as an inheritance.` |
| **`4:22`** | `OLV` | Clean-room anti-echo | `I am to die in this land and will never cross the Jordan; you, however, are crossing over to take possession of this good land.` |
| **`4:23`** | `OLV` | Clean-room anti-echo | `Watch yourselves carefully, never forgetting the covenant Yahweh your God made with you by fashioning a carved image—any form Yahweh your God has forbidden.` |
| **`4:25`** | `OLV` | Remove `so as to`; anti-echo | `When you have had children and grandchildren and have lived long in the land—if you corrupt yourselves by crafting a carved image of any kind and doing evil in Yahweh your God’s sight, provoking him to anger—` |
| **`4:26`** | `OLV` | Remove `prolong your days`; anti-echo | `I summon heaven and earth as witnesses against you today that you will swiftly perish from the land you are crossing the Jordan to possess. You will not remain long upon it; you will be completely destroyed.` |
| **`4:27`** | `OLV` | Clean-room anti-echo | `Yahweh will disperse you among the peoples, and only a few of you will remain among the nations where Yahweh drives you.` |
| **`4:28`** | `OLV` | Clean-room anti-echo | `There you will serve gods shaped by human hands—wood and stone that cannot see or hear, eat or smell.` |
| **`4:29`** | `OLV` | Clean-room anti-echo | `Yet from there you will seek Yahweh your God and find him, whenever you pursue him with your whole heart and your whole soul.` |
| **`4:30`** | `OLV` | Clean-room anti-echo | `In your distress, when all these things overtake you in the days to come, you will turn back to Yahweh your God and heed his voice.` |
| **`4:31`** | `OLV` | Clean-room anti-echo | `Because Yahweh your God is a merciful God, he will not forsake you or destroy you, nor forget the covenant he swore to your fathers.` |
| **`4:32`** | `OLV` | Clean-room anti-echo; preserve `created` lock | `Inquire now of bygone days before your time, from the very day God created humankind on the earth, searching from one horizon of heaven to the other: has anything so immense ever occurred, or been heard of before?` |
| **`4:33`** | `OLV` | Remove `out of the midst of`; anti-echo | `Has any people ever heard God’s voice speaking from within fire, as you heard, and survived?` |
| **`4:33`** | `ODV` | Remove `from the midst of` | `Has any people ever heard God’s voice speaking from inside the fire, as you heard, and survived?` |
| **`4:34`** | `OLV` | Remove `from the midst of`; anti-echo; keep `trials` lock | `Or has any god ever ventured to claim a nation for himself out of another nation through trials, signs, and wonders, through war, a strong hand, and an outstretched arm, and through terrifying deeds—like everything Yahweh your God accomplished for you in Egypt before your very eyes?` |
| **`4:35`** | `OLV` | Clean-room anti-echo; keep monotheism lock | `You were shown this so you would know that Yahweh is God; there is no other besides him.` |
| **`4:36`** | `OLV` | Remove `out of the midst of`; anti-echo | `From heaven he made you hear his voice to discipline you, and upon the earth he showed you his great fire; you heard his words from within the fire.` |
| **`4:36`** | `ODV` | Remove `from the midst of` | `From heaven he let you hear his voice to instruct and discipline you; on earth he showed you his mighty fire, and you heard his words coming from inside the flames.` |
| **`4:37`** | `OLV` | Clean-room anti-echo | `Because he loved your fathers, he chose their offspring after them and brought you out of Egypt personally, by his mighty power,` |
| **`4:38`** | `OLV` | Clean-room anti-echo | `dispossessing nations larger and stronger than you ahead of you, to bring you in and grant you their land as an inheritance, as stands true today.` |
| **`4:39`** | `OLV` | Remove `lay it to your heart`; anti-echo; keep monotheism lock | `Acknowledge today, and take deeply to heart, that Yahweh is God in heaven above and on the earth below; there is no other.` |
| **`4:40`** | `OLV` | Remove `prolong your days`; anti-echo | `Keep his statutes and commandments that I command you today, so that things go well for you and your children after you, and you live long on the land Yahweh your God is giving you for all days to come.` |
| **`4:41`** | `OLV` | Clean-room anti-echo; preserve `בָּדַל` (`set apart`) | `Then Moses set apart three cities across the Jordan, facing the sunrise,` |
| **`4:42`** | `OLV` | Clean-room anti-echo; keep `kills` | `where a manslayer could flee—one who kills a neighbor unwittingly, bearing him no prior hatred; fleeing to one of these cities, he shall live:` |
| **`4:44`** | `OLV` | Subtle anti-echo trim | `This is the law Moses placed before the people of Israel.` |
| **`4:45`** | `OLV` | Clean-room anti-echo | `These are the testimonies, statutes, and ordinances Moses declared to the people of Israel after they left Egypt—` |

### 3.2 Deuteronomy 5 (`19` Tier-Edits Across `16` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`5:1`** | `OLV` | Clean-room anti-echo (quote-free frame preserved) | `Moses called all Israel together and addressed them: Hear, Israel, the statutes and ordinances I proclaim in your hearing today; learn them and take care to obey them.` |
| **`5:3`** | `OLV` | Clean-room anti-echo | `It was not with our fathers that Yahweh made this covenant, but with us—all of us alive here today.` |
| **`5:4`** | `OLV` | Remove `out of the midst of` | `Yahweh spoke with you face to face at the mountain from within the fire,` |
| **`5:4`** | `ODV` | Remove `from the midst of` | `Yahweh spoke with you face to face at the mountain from inside the fire,` |
| **`5:5`** | `OLV` | Clean-room anti-echo | `while I stood between Yahweh and you at that time to relay Yahweh’s word to you—since you dreaded the fire and did not ascend the mountain—and he spoke:` |
| **`5:14`** | `OLV` | Polish unique DEU tail only (`as well as you` → `just as you do`); shared `EXO 20:10` clauses untouched | `but the seventh day is a Sabbath to Yahweh your God. On it you shall not do any work—you, or your son, or your daughter, or your male servant, or your female servant, or your ox, or your donkey, or any of your livestock, or the sojourner who is within your gates—so that your male servant and your female servant may rest just as you do.` |
| **`5:22`** | `OLV` | Remove `out of the midst of`; anti-echo | `Yahweh spoke these words with a great voice to your entire assembly at the mountain, from within the fire, the cloud, and the thick darkness, and added nothing more. He inscribed them on two stone tablets and gave them to me.` |
| **`5:22`** | `ODV` | Remove `from the midst of` | `Yahweh spoke these words with a mighty voice to your entire assembly at the mountain from inside the fire, the cloud, and the thick gloom, and he added nothing more. Then he inscribed them on two stone tablets and handed them to me.` |
| **`5:23`** | `OLV` | Remove `out of the midst of`; anti-echo | `When you heard the voice coming from within the darkness, while the mountain burned with fire, all the heads of your tribes and your elders approached me.` |
| **`5:24`** | `OLV` | Remove `out of the midst of`; anti-echo | `You said, “Look, Yahweh our God has revealed his glory and greatness to us, and we have heard his voice from within the fire. Today we have seen that God can speak with humankind and a person still live.` |
| **`5:25`** | `OLV` | Clean-room anti-echo | `Why should we die now? This mighty fire will devour us! If we keep hearing the voice of Yahweh our God any longer, we will die.` |
| **`5:26`** | `OLV` | Remove `out of the midst of`; anti-echo | `Who among all mortal flesh has ever heard the voice of the living God speaking from within fire, as we have, and stayed alive?` |
| **`5:26`** | `ODV` | Remove `from the midst of` | `After all, what mortal creature has ever heard the voice of the living God speaking from inside the fire, as we have, and survived?` |
| **`5:27`** | `OLV` | Clean-room anti-echo; preserve 2ms sense for `וְאַתְּ` | `Approach him yourself and listen to everything Yahweh our God says; then relay to us all that Yahweh our God tells you, and we will hear and obey.”` |
| **`5:28`** | `OLV` | Clean-room anti-echo | `Yahweh heard your words as you spoke to me, and Yahweh told me, “I have heard what these people have said to you; they have spoken rightly in everything.` |
| **`5:29`** | `OLV` | Remove `such a heart`; anti-echo | `If only this heart stayed in them always—to fear me and keep all my commandments—so that things would go well for them and their children forever!` |
| **`5:31`** | `OLV` | Clean-room anti-echo | `You, however, remain here with me, and I will speak to you the entire commandment, along with the statutes and ordinances you must teach them to practice in the land I am giving them to possess.”` |
| **`5:32`** | `OLV` | Clean-room anti-echo | `Be careful, then, to act just as Yahweh your God commanded you; do not veer to the right or to the left.` |
| **`5:33`** | `OLV` | Clean-room anti-echo | `Follow every path Yahweh your God commanded you to walk, so you may live, prosper, and remain long in the land you are about to possess.` |

### 3.3 Deuteronomy 6 (`14` Tier-Edits Across `13` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`6:1`** | `OLV` | Clean-room anti-echo | `This is the commandment—the statutes and ordinances—that Yahweh your God charged me to teach you, to practice in the land you are crossing over to possess,` |
| **`6:2`** | `OLV` | Clean-room anti-echo | `so you, your son, and your grandson will fear Yahweh your God all your days, keeping all his statutes and commandments that I give you, and enjoying a long life.` |
| **`6:3`** | `OLV` | Clean-room anti-echo | `Listen, therefore, Israel, and be careful to obey them, so things go well with you and your numbers multiply greatly—in a land flowing with milk and honey, just as Yahweh, the God of your fathers, promised you.` |
| **`6:7`** | `OLV` | Clean-room anti-echo (`שָׁנַן` `incisively`) | `Teach them incisively to your children, speaking of them while sitting at home and walking on the road, when lying down and when rising.` |
| **`6:10`** | `OLV` | Clean-room anti-echo | `When Yahweh your God brings you into the land he swore to give your fathers—Abraham, Isaac, and Jacob—with large, good cities you never built,` |
| **`6:11`** | `OLV` | Tighten cadence | `houses brimming with every good thing you never stocked, stone-cut cisterns you never dug, and vineyards and olive trees you never planted—once you eat and are full,` |
| **`6:12`** | `OLV` | Clean-room anti-echo; keep `house of slavery` | `guard yourself carefully, never forgetting Yahweh, who brought you out of the land of Egypt, out of the house of slavery.` |
| **`6:13`** | `OLV` | Clean-room anti-echo | `Fear Yahweh your God, serve him, and swear by his name.` |
| **`6:15`** | `OLV` | Remove `in your midst` | `for Yahweh your God, who dwells among you, is a jealous God; otherwise the anger of Yahweh your God will flare against you and wipe you off the face of the earth.` |
| **`6:15`** | `ODV` | Remove `in your midst` | `because Yahweh your God, who lives right among you, is a jealous God. Otherwise the anger of Yahweh your God will blaze against you, and he will wipe you off the face of the earth.` |
| **`6:17`** | `OLV` | Clean-room anti-echo | `Diligently keep the commandments of Yahweh your God, along with his testimonies and statutes that he gave you.` |
| **`6:18`** | `OLV` | Clean-room anti-echo | `Do what is right and good before Yahweh, so things go well with you and you enter to take possession of the good land Yahweh swore to your fathers,` |
| **`6:20`** | `OLV` | Remove `What is the meaning of`; anti-echo | `In days to come, when your son asks you, “What do these testimonies, statutes, and ordinances mean that Yahweh our God commanded you?”` |
| **`6:23`** | `OLV` | Clean-room anti-echo | `He led us out from there to bring us in and grant us the land he swore to our fathers.` |

### 3.4 Deuteronomy 7 (`20` Tier-Edits Across `20` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`7:1`** | `OLV` | Clean-room anti-echo | `When Yahweh your God leads you into the land you are entering to possess and sweeps away many nations ahead of you—Hittites, Girgashites, Amorites, Canaanites, Perizzites, Hivites, and Jebusites, seven nations larger and stronger than you—` |
| **`7:2`** | `OLV` | Clean-room anti-echo; keep `devote them to complete destruction` | `and Yahweh your God gives them over to you and you strike them down, you must devote them to complete destruction. Cut no covenant with them and show them no mercy.` |
| **`7:3`** | `OLV` | Clean-room anti-echo | `Do not intermarry with them: give no daughter of yours to his son, and take no daughter of his for your son,` |
| **`7:4`** | `OLV` | Clean-room anti-echo | `for they would pull your son away from following me to serve other gods; then Yahweh’s anger would flare against you and swiftly destroy you.` |
| **`7:5`** | `OLV` | Clean-room anti-echo | `Deal with them like this instead: pull down their altars, smash their sacred pillars, fell their Asherah poles, and burn their carved images in the fire.` |
| **`7:6`** | `OLV` | Clean-room anti-echo; preserve `treasured possession` lock | `For you are a people holy to Yahweh your God; out of every people on the face of the earth, Yahweh your God has chosen you to be his treasured possession.` |
| **`7:7`** | `OLV` | Clean-room anti-echo; preserve `set his love` (`חָשַׁק`) | `Yahweh did not set his love on you and choose you because you outnumbered all other peoples—in fact, you were the smallest of every people;` |
| **`7:8`** | `OLV` | Clean-room anti-echo; keep `2× Yahweh` | `it was because of Yahweh’s love for you and his keeping the oath he swore to your fathers that Yahweh led you out with a mighty hand and redeemed you from the house of slavery, out of the grip of Pharaoh king of Egypt.` |
| **`7:9`** | `OLV` | Clean-room anti-echo; preserve `faithful God`, `steadfast love`, `his commandments` | `Know then that Yahweh your God is God indeed—the faithful God, holding to his covenant and steadfast love across a thousand generations for those who love him and keep his commandments,` |
| **`7:10`** | `OLV` | Clean-room cadence polish | `repaying to their face those who hate him by destroying them; he will not hesitate with one who hates him, but will repay him to his face.` |
| **`7:13`** | `OLV` | Clean-room anti-echo | `He will love you, bless you, and make you flourish in number. He will bless your womb’s fruit and your ground’s yield—grain, new wine, and fresh oil, the offspring of your herds and young of your flocks—upon the land he swore to give your fathers.` |
| **`7:16`** | `OLV` | Clean-room anti-echo | `You must devour all the peoples Yahweh your God places in your hands; look on them with no pity and do not serve their gods, for that would prove a snare to you.` |
| **`7:18`** | `OLV` | Clean-room anti-echo | `do not fear them; remember well what Yahweh your God did to Pharaoh and all Egypt:` |
| **`7:19`** | `OLV` | Clean-room anti-echo; keep `trials` | `those great trials your own eyes witnessed—the signs and wonders, the strong hand and outstretched arm by which Yahweh your God brought you out. Just as he acted then, Yahweh your God will act toward every people you dread.` |
| **`7:20`** | `OLV` | Remove `Moreover,` | `Yahweh your God will even send the hornet against them, until those left behind and hiding from you perish.` |
| **`7:21`** | `OLV` | Remove `in your midst`; anti-echo | `Do not tremble in dread before them, for Yahweh your God stands among you—a great and awesome God.` |
| **`7:22`** | `OLV` | Clean-room anti-echo | `Yahweh your God will drive out these nations ahead of you little by little; you will not be able to wipe them out quickly, otherwise the wild beasts of the field would multiply against you.` |
| **`7:24`** | `OLV` | Clean-room anti-echo | `He will hand their kings over to you, and you will erase their names from under heaven; no one will hold ground before you until you destroy them.` |
| **`7:25`** | `OLV` | Clean-room anti-echo; keep `abomination` | `Burn the carved images of their gods in the fire. Do not covet the silver or gold overlaid on them or take it for yourself, or you will be snared by it; it is an abomination to Yahweh your God.` |
| **`7:26`** | `OLV` | Clean-room anti-echo; keep `detestable thing` & `thing devoted to destruction` | `Never bring a detestable thing into your house, or you will become a thing devoted to destruction just like it. Detest it utterly and abhor it completely, for it is a thing devoted to destruction.` |

### 3.5 Deuteronomy 8 (`7` Tier-Edits Across `7` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`8:1`** | `OLV` | Clean-room anti-echo | `Take care to carry out every part of the commandment I give you today, so that you live, multiply, and enter to possess the land Yahweh swore to your fathers.` |
| **`8:2`** | `OLV` | Clean-room anti-echo; keep `his commandments` (K/Q) | `Remember the whole journey along which Yahweh your God led you these forty years in the wilderness—humbling and testing you to reveal what lay in your heart, whether you would keep his commandments or not.` |
| **`8:9`** | `OLV` | Clean-room anti-echo | `a land where you will eat bread unrationed and want for nothing—whose stones are iron, and from whose hills you will dig copper.` |
| **`8:10`** | `OLV` | Clean-room anti-echo | `Once you eat and are full, bless Yahweh your God for the good land he has given you.` |
| **`8:15`** | `OLV` | Clean-room anti-echo; keep `fiery serpents` | `who guided you through the great and terrifying wilderness—fiery serpents, scorpions, and waterless desert waste—and drew water for you from the flinty rock;` |
| **`8:16`** | `OLV` | Remove `so as to`; anti-echo; dignified register | `who fed you manna in the wilderness—food your fathers never knew—to humble and test you, that in the end he might do you good.` |
| **`8:18`** | `OLV` | Remove `so as to`; anti-echo | `Remember instead Yahweh your God, for he is the one granting you strength to gain wealth, confirming the covenant he swore to your fathers, as stands true today.` |

### 3.6 Deuteronomy 9 (`10` Tier-Edits Across `10` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`9:4`** | `OLV` | Clean-room anti-echo; keep `righteousness` & `dispossessing` | `Once Yahweh your God pushes them out ahead of you, never tell yourself, “Because of my righteousness Yahweh brought me in to take possession of this land.” Rather, Yahweh is dispossessing these nations before you because of their own wickedness.` |
| **`9:5`** | `OLV` | Clean-room anti-echo | `You are not entering to possess their land for your righteousness or upright heart; instead, Yahweh your God is dispossessing these nations before you for their wickedness, and to fulfill the word Yahweh swore to your fathers—Abraham, Isaac, and Jacob.` |
| **`9:6`** | `OLV` | Clean-room anti-echo | `Recognize then that it is not for your righteousness that Yahweh your God gives you this good land to possess; you are a stiff-necked people.` |
| **`9:10`** | `OLV` | Remove `out of the midst of` | `Yahweh gave me the two stone tablets inscribed by the finger of God, bearing all the words Yahweh had spoken with you at the mountain from within the fire on the day of the assembly.` |
| **`9:12`** | `OLV` | Clean-room anti-echo | `Then Yahweh told me, “Stand up and hurry down from here, for your people whom you led out of Egypt have corrupted themselves. They were quick to turn away from the path I commanded them and have cast themselves a metal image.”` |
| **`9:13`** | `OLV` | Remove `Furthermore` and `and indeed,` | `And Yahweh spoke to me, “I have watched this people closely, and see—they are a stiff-necked people.` |
| **`9:14`** | `OLV` | Clean-room anti-echo; keep `blot out` | `Stand aside, so I can destroy them and blot out their name from under heaven; I will raise up from you a nation stronger and larger than they.”` |
| **`9:18`** | `OLV` | Clean-room cadence polish | `Then I fell prostrate before Yahweh as before, forty days and forty nights—eating no bread and drinking no water—because of all the sin you committed, doing evil in Yahweh’s sight and provoking him to anger.` |
| **`9:19`** | `OLV` | Replace `on that occasion` with literal `that time` | `For I dreaded the fierce anger and hot fury Yahweh held toward you, ready to destroy you; yet Yahweh listened to me that time as well.` |
| **`9:20`** | `OLV` | Replace `exceedingly` with `fiercely` | `Yahweh was fiercely angry with Aaron too, ready to destroy him; so I prayed for Aaron at that same time.` |

---

## 4. Final Post-Edit Status

- **All 6 chapters (`DEU 4–9`):** **`0 errors, 0 warnings`** via `export_bible.audit_ot_chapter('DEU', ch, src, tr)`.
- **`auditor_model`:** Intentionally left `""` across `ch_04.json`–`ch_09.json` (ready for Pass 3 Blind Back-Translation and final committee stamp).
