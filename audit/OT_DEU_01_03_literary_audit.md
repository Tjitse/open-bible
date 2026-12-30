# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 1–3 (`DEU 1–3`, 112 Verses)

> **Audit Scope:** Pass 2B speech-intro harmonization, clean-room anti-echo audit, and literary/register polish across `ch_01.json`–`ch_03.json` (`46 + 37 + 29 = 112` verses, `654 + 532 + 461 = 1,647` WLC/OSHB tokens).
> **Governance:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — **unmodified**), `data/ot/DEU/brief_01_11.md`, and `exports/audit/OT_DEU_01_03_fidelity_audit.md` (**all 5 Pass 2A fixes preserved**).
> **Pass 3 Stamp Policy:** `auditor_model` intentionally left `""` across all three JSON files (stamped exclusively at Pass 3).
> **Result Summary:** **81 surgical tier-edits applied across 77 verses** (`OAV: 0`, `OLV: 77`, `ODV: 4`); **`export_bible.audit_ot_chapter('DEU', ch, src_ch, tr_ch)`** returns **`0 errors, 0 warnings`** on all three chapters.

---

## 1. Edit Count Summary by Chapter & Tier

| Chapter | Verses Edited | `analytical` (`OAV`) | `literary` (`OLV`) | `dynamic` (`ODV`) | Total Tier-Edits | Primary Categories |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`DEU 1`** | 40 | 0 | 40 | 3 | **43** | 4 speech-intro removals (`1:5` `OLV`/`ODV`, `1:6` `OLV`, `1:28` `OLV`), clean-room anti-echo polish, register cleanup (`word again`, `in your midst`, `give ear`, `a prey`, `murmured`, `for us to do`), 2 `ODV` MT-fidelity tweaks (`1:4`, `1:44`) |
| **`DEU 2`** | 26 | 0 | 26 | 1 | **27** | Clean-room anti-echo polish, register cleanup (`from the midst of`, `breadth`, `reckoned`, `formerly`, `so that I may`), grammar fix (`2:37` `encroach to` → `on`), 1 `ODV` register tweak (`2:7` `Indeed`) |
| **`DEU 3`** | 11 | 0 | 11 | 0 | **11** | Clean-room anti-echo polish, register cleanup (`breadth`, `into which`, `as far over as`), harmony with `DEU 2:32` and `1:38` |
| **Total** | **77** | **0** | **77** | **4** | **81** | **0** residual `OLV`/`ODV` `, saying:` / `, saying,` speech intros |

---

## 2. Quantitative & Machine-Verified Gate Summary

| Chapter | Verses | WLC Tokens | `H3068` | `H3069` | `OAV` `YHWH` | `OLV` `Yahweh` | `ODV` `Yahweh` | Double Quotes (`“…”`) | Nested Single (`‘…’`) | Ratios (`min`–`max`) | `auditor_model` | `audit_ot_chapter` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 1`** | 46 | 654 | 24 | 0 | 24 | 24 | 24 | `13/13` (all tiers) | `2/2` (all tiers) | `1.27`–`3.50` | `""` | `0 err / 0 warn` |
| **`DEU 2`** | 37 | 532 | 16 | 0 | 16 | 16 | 16 | `7/7` (all tiers) | `1/1` (all tiers) | `1.25`–`3.00` | `""` | `0 err / 0 warn` |
| **`DEU 3`** | 29 | 461 | 11 | **1** (`3:24`) | 12 | 12 | 12 | `5/5` (all tiers) | `0/0` (all tiers) | `1.25`–`2.69` | `""` | `0 err / 0 warn` |
| **Total** | **112** | **1,647** | **51** | **1** | **52** | **52** | **52** | **`25/25` (all tiers)** | **`3/3` (all tiers)** | **`1.25`–`3.50`** | **`""`** | **`0 err / 0 warn`** |

### Formatting, Lock & Clean-Room Verification
- **Divine Name & `LORD` Ban:** **52 / 52** Tetragrammaton occurrences match exactly per verse (`OAV=YHWH`, `OLV=Yahweh`, `ODV=Yahweh`); **0** all-caps `LORD`.
- **Pass 2A Fixes & Hard Locks Preserved (`100%`):**
  - `DEU 1:3` `OLV`: retained `had commanded him for them,` (Pass 2A fix #1).
  - `DEU 1:36` `OLV`: retained `wholly followed Yahweh` (`NUM 32:12` cross-Pentateuch harmonization lock).
  - `DEU 2:2` & `2:17` (4-token speech intros): `2:2` (`OAV 6w`, `OLV 5w`, `ODV 6w`), `2:17` (`OAV 6w`, `OLV 5w`, `ODV 6w`) — both within `4–16w`, **NO `, saying:`** in `OLV`/`ODV`.
  - `DEU 2:31` `OLV`: retained doubled `יָרַשׁ` lock `begin now to take possession, that you may possess his land.` (Pass 2A fix #2).
  - `DEU 2:33` K/Q: retained `his sons` across all three tiers + explicit `Ketiv`/`Qere` note.
  - `DEU 2:5, 9 (2×), 12, 19 (2×); 3:20`: all **7 Torah occurrences** of `יְרֻשָּׁה` (`H3425`) locked to **`possession`** across all 3 tiers.
  - `DEU 2:34; 3:6 (2×)`: `חָרַם` (`H2763`) harmonized to `devote(d/ing) to complete destruction` in `OLV`.
  - `DEU 3:20` `OLV`: retained `take possession of the land that Yahweh your God is giving them` + `possession` (Pass 2A fix #3).
  - `DEU 3:24`: untouched — **`OAV = Lord YHWH`**, **`OLV = Lord Yahweh`**, **`ODV = Sovereign Yahweh`**, lowercase **`god`**, **0** unflagged `only` (Pass 2A fixes #4–5).
- **Residual Style / Mechanics Gates:**
  - Speech-intro `, saying:` / `, saying,` in `OLV`/`ODV`: **0** *(note: `1:34` `ODV` `what you were saying,` translates Hebrew `קֹל דִּבְרֵיכֶם`, not `לֵאמֹר`, and was rightly retained)*.
  - `in the midst of` / `in your midst` / `thereby` / `so as to` / `exceedingly` / `breadth` / `word again` / `give ear` / `a prey` / `reckoned` / `formerly` / `murmured` / `unto` / `lest` / `behold` / `came to pass` / `forasmuch` / `moreover` / `so that I/you may` in `OLV`/`ODV`: **0**.
  - `ODV` `\bshall\b`: **0**; `ODV` English contractions: **0**.
  - Single square brackets `[...]` in `OLV`/`ODV`: **0**.
  - Straight ASCII quotes (`'`/`"`) in tiers or notes: **0**.
  - Stray markdown (`*` / `_`) in tiers or `exegetical_note`: **0**.
  - Doubled adjacent words: **0**.
  - Poetry (`is_poetry: false`, `\n` count): **0 / 112**.
  - Quote balance verified by nesting state machine (double quotes `25/25`, nested single quotes `3/3` in all tiers; plural possessives `days’`, `Ammonites’` handled accurately).
- **Untouched Files Confirmed:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, and `data/ot/glossary_pentateuch.json` (**146 entries**).

---

## 3. Itemized Audit Ledger (All 81 Tier-Edits Across 77 Verses)

### 3.1 Deuteronomy 1 (`43` Tier-Edits Across `40` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`1:2`** | `OLV` | Clean-room anti-echo (ESV clause order) | `From Horeb to Kadesh-barnea by way of Mount Seir is a journey of eleven days.` |
| **`1:4`** | `OLV` | Clean-room anti-echo; literal `הַכֹּתוֹ` (`struck down`) | `after he struck down Sihon king of the Amorites, who lived in Heshbon, and Og king of Bashan, who lived in Ashtaroth and at Edrei.` |
| **`1:4`** | `ODV` | Remove unexpressed `fought` before `at Edrei` (MT `יוֹשֵׁב` governs both) | `This took place after he had defeated Sihon king of the Amorites, who ruled in Heshbon, and Og king of Bashan, who ruled in Ashtaroth and at Edrei.` |
| **`1:5`** | `OLV` | **Speech-intro removal** (drop `, saying:`) | `Beyond the Jordan, in the land of Moab, Moses undertook to expound this law:` |
| **`1:5`** | `ODV` | **Speech-intro removal** (drop `, saying:`) | `East of the Jordan, in the land of Moab, Moses began to explain this law clearly:` |
| **`1:6`** | `OLV` | **Speech-intro removal** (drop `, saying,`); anti-echo | `Yahweh our God spoke to us at Horeb: “You have remained long enough at this mountain.` |
| **`1:8`** | `OLV` | Clean-room anti-echo; retain `יָרַשׁ` & `זֶרַע` locks | `Look, I have laid the land before you. Enter and take possession of the land that Yahweh swore to your fathers—Abraham, Isaac, and Jacob—to give to them and to their offspring after them.”` |
| **`1:9`** | `OLV` | Clean-room anti-echo; crisp cadence | `At that time I told you, “I am unable to bear you alone.` |
| **`1:11`** | `OLV` | Clean-room anti-echo; rhythmic cadence | `May Yahweh, the God of your fathers, increase you a thousand times over and bless you, just as he promised you!` |
| **`1:13`** | `OLV` | Clean-room anti-echo (`Select ... respected men`) | `Select for your tribes wise, discerning, and respected men, and I will set them as your heads.”` |
| **`1:14`** | `OLV` | Clean-room anti-echo; drop unexpressed `for us` | `You answered me, “What you have proposed is good to carry out.”` |
| **`1:15`** | `OLV` | Clean-room anti-echo; preserve double `רֹאשׁ` (`heads`) | `So I took the heads of your tribes, wise and respected men, and appointed them as heads over you: commanders of thousands, of hundreds, of fifties, and of tens, together with officers for your tribes.` |
| **`1:16`** | `OLV` | Clean-room anti-echo; literal `גֵּרוֹ` (`his sojourner`) | `At that time I charged your judges: “Listen carefully to disputes among your brothers, and render righteous judgment between a man and his brother or his sojourner.` |
| **`1:17`** | `OLV` | Clean-room anti-echo; vivid judicial cadence | `Show no partiality when rendering judgment; hear the lowly and the prominent alike. Do not shrink back in dread before anyone, for justice belongs to God. Any matter that proves too difficult for you, bring it before me, and I will hear it.”` |
| **`1:18`** | `OLV` | Clean-room anti-echo | `At that time I instructed you in everything you were to do.` |
| **`1:19`** | `OLV` | Clean-room anti-echo; smoother flow | `Then we departed from Horeb and traveled across all that vast and terrifying wilderness you saw, along the road to the Amorite hill country, just as Yahweh our God had commanded us, until we reached Kadesh-barnea.` |
| **`1:21`** | `OLV` | Clean-room anti-echo; retain `יָרַשׁ` lock | `Look, Yahweh your God has placed the land before you. Go up and take possession of it, just as Yahweh, the God of your fathers, promised you. Do not be afraid or dismayed.”` |
| **`1:22`** | `OLV` | Clean-room anti-echo; remove archaic `word again` & stiff `by which`/`into which` | `Then all of you approached me and said, “Let us send men ahead of us to scout out the land and bring back a report on the route we should take up and the cities we will reach.”` |
| **`1:23`** | `OLV` | Clean-room anti-echo | `The proposal pleased me, so I chose twelve men from among you—one from each tribe.` |
| **`1:24`** | `OLV` | Clean-room anti-echo; retain `spied it out` | `They turned and climbed into the hill country, reached the Valley of Eshcol, and spied it out.` |
| **`1:25`** | `OLV` | Clean-room anti-echo; remove archaic `brought us word again` | `They gathered some of the land’s fruit in their hands, carried it down to us, and brought back their report: “The land that Yahweh our God is giving us is good.”` |
| **`1:26`** | `OLV` | Clean-room anti-echo; preserve `אָבָה` + `מָרָה` | `Yet you were unwilling to go up, and you rebelled against the command of Yahweh your God.` |
| **`1:27`** | `OLV` | Clean-room anti-echo; replace archaic `murmured` with `grumbled` | `You grumbled in your tents: “Because Yahweh hates us, he brought us out of the land of Egypt to hand us over to the Amorites and wipe us out.` |
| **`1:28`** | `OLV` | **Speech-intro removal** (drop `, saying,`); anti-echo | `Where are we going up? Our brothers have melted our courage: ‘The people are larger and taller than we are, the cities are great and fortified to the sky, and we even saw the sons of the Anakim there.’”` |
| **`1:29`** | `OLV` | Clean-room anti-echo; vivid `עָרַץ` (`tremble`) | `Then I told you, “Do not tremble or be afraid of them.` |
| **`1:30`** | `OLV` | Clean-room anti-echo | `Yahweh your God, who walks ahead of you, will fight for you himself, just as he acted for you in Egypt before your very eyes,` |
| **`1:31`** | `OLV` | Clean-room anti-echo; preserve `אִישׁ` (`a man`) | `and in the wilderness, where you saw how Yahweh your God carried you, just as a man carries his son, throughout the entire way you traveled until you reached this place.”` |
| **`1:32`** | `OLV` | Register trim (`in spite of` → `despite`) | `Yet despite this word, you did not trust Yahweh your God,` |
| **`1:33`** | `OLV` | Clean-room anti-echo; follow WLC clause order | `who traveled ahead of you along the way to scout out places for you to camp—in fire by night to show you the road to follow, and in the cloud by day.` |
| **`1:34`** | `OLV` | Tighter cadence & anti-echo | `And Yahweh heard the sound of your words and grew angry; he swore,` |
| **`1:35`** | `OLV` | Clean-room anti-echo; preserve `אִישׁ בָּאֲנָשִׁים` | `“Not one man among these men of this evil generation shall see the good land I swore to give to your fathers,` |
| **`1:36`** | `OLV` | Clean-room anti-echo; WLC order (`to his sons`); **preserve `wholly followed Yahweh`** | `except Caleb son of Jephunneh. He shall see it, and to him I will give the land on which he has walked, and to his sons, because he has wholly followed Yahweh.”` |
| **`1:37`** | `OLV` | Clean-room anti-echo | `Yahweh was angry with me too because of you, and he said, “You too shall not enter there.` |
| **`1:38`** | `OLV` | Clean-room anti-echo; align `חַזֵּק` (`Strengthen`) with `3:28` | `Joshua son of Nun, who stands before you, shall enter there. Strengthen him, for he will cause Israel to inherit it.` |
| **`1:39`** | `OLV` | Clean-room anti-echo; replace `a prey` → `plunder`, align `יָרַשׁ` | `And your little ones, whom you claimed would become plunder, and your children, who today do not know good from evil—they shall enter there. To them I will give it, and they shall take possession of it.` |
| **`1:40`** | `OLV` | Clean-room anti-echo; harmonize with `2:1` | `As for you, turn back and set out into the wilderness along the road to the Red Sea.”` |
| **`1:41`** | `OLV` | Clean-room anti-echo; vivid `הוּן` (`presumed`) | `Then you answered me, “We have sinned against Yahweh! We will go up and fight ourselves, just as Yahweh our God commanded us.” So each of you strapped on his weapons of war and presumed it easy to march up into the hill country.` |
| **`1:42`** | `OLV` | Remove `in your midst` clutter; anti-echo | `Then Yahweh told me, “Say to them, ‘Do not go up or fight, for I am not among you; otherwise you will be struck down before your enemies.’”` |
| **`1:43`** | `OLV` | Clean-room anti-echo; vivid `זוּד` (`arrogantly`) | `I spoke to you, but you would not listen; you rebelled against Yahweh’s command and arrogantly pushed up into the hill country.` |
| **`1:44`** | `OLV` | Clean-room anti-echo; vivid `כָּתַת` (`crushed`) | `Then the Amorites living in that hill country poured out against you, pursued you like bees, and crushed you in Seir all the way to Hormah.` |
| **`1:44`** | `ODV` | MT fidelity (`בְּשֵׂעִיר` `in Seir`, avoiding LXX `ἀπὸ Σηείρ` drift) | `Then the Amorites who lived in those hills poured out against you, chased you like a swarm of bees, and routed you in Seir all the way to Hormah.` |
| **`1:45`** | `OLV` | Clean-room anti-echo; replace archaic `give ear` | `You turned back and wept before Yahweh, but Yahweh would not listen to your voice or turn his ear to you.` |
| **`1:46`** | `OLV` | Clean-room anti-echo; mirror Hebrew *idem per idem* | `So you stayed at Kadesh many days—as many days as you stayed there.` |

### 3.2 Deuteronomy 2 (`27` Tier-Edits Across `26` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`2:1`** | `OLV` | Clean-room anti-echo; faithful `סָבַב` (`circled`) | `Then we turned back and set out into the wilderness toward the Red Sea, just as Yahweh had instructed me, and for many days we circled Mount Seir.` |
| **`2:3`** | `OLV` | Clean-room anti-echo | `“You have gone around this mountain long enough; turn toward the north.` |
| **`2:4`** | `OLV` | Clean-room anti-echo; vivid `וְנִשְׁמַרְתֶּם` | `Give the people this command: ‘You are about to cross the border of your brothers, the descendants of Esau who live in Seir. They will be afraid of you, so keep a strict watch over yourselves.` |
| **`2:5`** | `OLV` | Remove archaic `breadth`; anti-echo; keep `יְרֻשָּׁה` | `Do not stir up strife with them, for I will give you none of their land—not even space to set a foot—because I have given Mount Seir to Esau as a possession.` |
| **`2:6`** | `OLV` | Remove `so that you may` clutter; preserve dual verbs | `You shall buy food from them with silver to eat, and purchase water from them with silver to drink.’”` |
| **`2:7`** | `OLV` | Clean-room anti-echo; faithful `לֹא חָסַרְתָּ דָּבָר` | `For Yahweh your God has blessed you in all that your hands have done; he has known your path through this vast wilderness. For these forty years Yahweh your God has been with you, and you have not lacked a thing.` |
| **`2:7`** | `ODV` | Soft register polish (`Indeed,` → `truly`) | `Yahweh your God has truly blessed you in everything your hands have undertaken. He has watched closely over your journey through this vast wilderness. For these forty years Yahweh your God has been with you, and you have not gone without a single thing.` |
| **`2:8`** | `OLV` | Clean-room anti-echo; smoother flow | `So we turned away from our brothers, the descendants of Esau who live in Seir, leaving the Arabah road near Elath and Ezion-geber, and headed along the road toward the wilderness of Moab.` |
| **`2:9`** | `OLV` | Clean-room anti-echo; keep `יְרֻשָּׁה` (2×) | `Then Yahweh spoke to me: “Do not harass Moab or provoke them to war, for I will give you none of their land as a possession, because I have granted Ar to the descendants of Lot as a possession.”` |
| **`2:10`** | `OLV` | Remove `formerly`; anti-echo; align with `2:12` | `The Emim lived there in earlier times—a great, numerous people as tall as the Anakim.` |
| **`2:11`** | `OLV` | Replace stiff `reckoned`; anti-echo | `Like the Anakim, they too were counted among the Rephaim, though the Moabites call them Emim.` |
| **`2:12`** | `OLV` | Clean-room phrasing; keep `יָרַשׁ` & `יְרֻשָּׁה` | `The Horites also lived in Seir in earlier times, but the descendants of Esau dispossessed them, destroyed them from before them, and settled in their place—just as Israel did in the land of its possession that Yahweh gave them.` |
| **`2:14`** | `OLV` | Clean-room anti-echo; crisp cadence | `Thirty-eight years passed between our departure from Kadesh-barnea and our crossing of the Valley of Zered—until that entire generation of warriors had died out from the camp, just as Yahweh had sworn to them.` |
| **`2:15`** | `OLV` | Remove `from the midst of` clutter; anti-echo | `More than that, Yahweh’s own hand was turned against them to eliminate them from the camp until they had all perished.` |
| **`2:16`** | `OLV` | Clean-room anti-echo | `Once the last of the fighting men had perished from among the people,` |
| **`2:19`** | `OLV` | Clean-room anti-echo; harmonize with `2:9`; keep `יְרֻשָּׁה` (2×) | `When you come near the border of the Ammonites, do not harass them or provoke them to war, for I will give you none of the Ammonites’ land as a possession, because I have granted it to the descendants of Lot as a possession.”` |
| **`2:20`** | `OLV` | Replace `reckoned` & `formerly`; harmonize with `2:10–11` | `That too is counted as a land of Rephaim; Rephaim lived there in earlier times, though the Ammonites call them Zamzummim—` |
| **`2:21`** | `OLV` | Harmonize with `2:10`; tighter syntax | `a great, numerous people as tall as the Anakim. Yet Yahweh destroyed them before the Ammonites, who dispossessed them and settled in their place,` |
| **`2:22`** | `OLV` | Clean-room anti-echo; crisp cadence | `just as he had done for the descendants of Esau living in Seir, destroying the Horites before them so that they dispossessed them and settled in their place down to this very day.` |
| **`2:23`** | `OLV` | Clean-room anti-echo; smoother flow | `Likewise, the Avvim who inhabited villages stretching to Gaza were wiped out by the Caphtorim who came from Caphtor and settled in their place.` |
| **`2:24`** | `OLV` | Clean-room anti-echo; preserve `חָלַל` (`Begin`) | `“Rise up, break camp, and cross the Valley of the Arnon. Look, I have delivered Sihon the Amorite, king of Heshbon, and his land into your hand. Begin to take possession, and engage him in battle!` |
| **`2:25`** | `OLV` | Clean-room anti-echo; vivid `רָגַז`/`חוּל` | `Today I will begin to strike dread and terror of you into the peoples under all the heavens; when they hear news of you, they will tremble and writhe in anguish before you.”` |
| **`2:28`** | `OLV` | Remove `so that I may` clutter; align with `2:6` | `You shall sell me food for silver to eat, and supply me water for silver to drink; only let me pass through on foot,` |
| **`2:30`** | `OLV` | Clean-room anti-echo; crisp `כַּיּוֹם הַזֶּה` | `Yet Sihon king of Heshbon refused to let us pass by him, for Yahweh your God had hardened his spirit and stiffened his heart in order to place him in your hand, as it stands today.` |
| **`2:32`** | `OLV` | Clean-room anti-echo; harmonize with `3:1` | `Then Sihon marched out with all his people to meet us in battle at Jahaz.` |
| **`2:33`** | `OLV` | Clean-room anti-echo; **preserve K/Q `his sons`** | `Yet Yahweh our God delivered him over to us, and we struck him down—him, his sons, and all his people.` |
| **`2:37`** | `OLV` | Grammar fix (`encroach to` → `encroach on`); smooth flow | `Only on the land of the Ammonites did you not encroach—staying clear of the whole stretch along the Jabbok River, the cities in the hill country, and every place that Yahweh our God had forbidden us.` |

### 3.3 Deuteronomy 3 (`11` Tier-Edits Across `11` Verses)

| Ref | Tier | Rationale / Pass 2B Issue | Final Reading |
| :--- | :--- | :--- | :--- |
| **`3:1`** | `OLV` | Clean-room anti-echo; harmonize with `2:32` | `Then we turned and climbed the road to Bashan, and Og king of Bashan marched out with all his people to meet us in battle at Edrei.` |
| **`3:2`** | `OLV` | Clean-room anti-echo | `Yahweh told me, “Do not fear him, for I have delivered him into your hand—him, all his people, and his land. You shall do to him just as you did to Sihon king of the Amorites, who lived in Heshbon.”` |
| **`3:3`** | `OLV` | Clean-room anti-echo; replace passive `was left to him` | `So Yahweh our God delivered Og king of Bashan and all his people into our hand as well, and we struck him down without leaving him a single survivor.` |
| **`3:4`** | `OLV` | Clean-room anti-echo; keep `חֶבֶל` (`region`) | `At that time we captured every one of his cities; not a single town escaped us—sixty cities in all, the entire region of Argob, Og’s kingdom in Bashan.` |
| **`3:5`** | `OLV` | Clean-room anti-echo; dual `דְּלָתַיִם` (`double gates`) | `Every one of these cities was fortified with high walls, double gates, and bars, in addition to a great many unwalled villages.` |
| **`3:11`** | `OLV` | Remove archaic `breadth`; anti-echo; `cubit of a man` | `For only Og king of Bashan remained of the remnant of the Rephaim. Look—his bedstead was made of iron; is it not still in Rabbah of the Ammonites? It measured nine cubits long and four cubits wide, by the standard cubit of a man.` |
| **`3:16`** | `OLV` | Tighten `as far over as` (anti-echo) | `To the Reubenites and the Gadites I gave the territory from Gilead to the Valley of the Arnon—the middle of the valley marking the boundary—and northward to the River Jabbok, the border of the Ammonites;` |
| **`3:17`** | `OLV` | Clean-room anti-echo; crisp topographical flow | `along with the Arabah, with the Jordan forming its border, from Chinnereth down to the Sea of the Arabah—the Salt Sea—beneath the eastern slopes of Pisgah.` |
| **`3:21`** | `OLV` | Remove stiff `into which`; anti-echo | `At that time I also charged Joshua: “Your own eyes have seen everything Yahweh your God did to these two kings. Yahweh will do the very same to all the kingdoms where you are about to cross over.` |
| **`3:27`** | `OLV` | Clean-room anti-echo; dignified cadence | `Climb to the summit of Pisgah; lift up your eyes to the west, north, south, and east, and gaze on it with your own eyes, for you shall not cross this Jordan.` |
| **`3:28`** | `OLV` | Clean-room anti-echo; align `נָחַל` (`inherit`) with `1:38` | `Instead, charge Joshua, and strengthen and encourage him; for he shall cross over ahead of this people and cause them to inherit the land you will see.”` |
