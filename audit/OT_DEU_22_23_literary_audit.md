# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 22–23 (`DEU 22–23`)

- **Scope:** `translations/ot/DEU/ch_22.json`–`ch_23.json` (2 chapters, 55 verses, 776 WLC/OSHB tokens)
- **Governing Standards:** `CHARTER.md` v2.0 (§5 Old Testament Governance), `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md` (`DEU 22–23`, esp. §6.9 sexual-assault verb matrix), `exports/audit/OT_DEU_22_23_fidelity_audit.md` (all 4 Pass 2A fixes preserved verbatim)
- **Audit Status:** **PASS — `0 errors, 0 warnings`** across both chapters via `export_bible.audit_ot_chapter('DEU', ch, src, tr)`
- **`auditor_model`:** Intentionally left `""` across both chapters (reserved for Pass 3 stamp)
- **Total Surgical Edits Applied:** **34 tier edits** across **32 verses** in **2 files** (`31` `OLV`, `3` `ODV`, `0` `OAV`, `0` `exegetical_note`)

---

## 1. Per-Chapter Edit Summary & Post-Edit Quantitative Matrix

| Chapter | Verses | WLC Tokens | Edits (`OLV` / `ODV` / Total) | `H3068` (`OAV`/`OLV`/`ODV`) | `LORD` | `H113` (`his master`) | Poetry / `\n` | `ODV` `shall` / Contr. | Single `[...]` (`OLV`/`ODV`) | ASCII Quotes | Curly Quotes (`OAV`/`OLV`/`ODV`/`note`) | Ratio Range (`OAV` / `OLV` / `ODV`) | `audit_ot_chapter` | `auditor_model` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 22`** | 29 | 437 | `17` / `0` / **17** | `1` (`1`/`1`/`1`) | `0` | `0` | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `2/2` / `2/2` / `2/2` / `0/0` (nested `22:17` `1/1` all tiers; `note` stack-balanced) | `[1.33–2.74]` / `[1.47–2.89]` / `[1.20–3.22]` | `0 err, 0 warn` | `""` |
| **`DEU 23`** | 26 | 339 | `14` / `3` / **17** | `16` (`16`/`16`/`16`) | `0` | `2` (all tiers lowercase) | `0` / `0` | `0` / `0` | `0` / `0` | `0` | `0/0` / `0/0` / `0/0` / `0/0` (`note` stack-balanced) | `[1.67–3.17]` / `[1.40–2.50]` / `[1.16–2.50]` | `0 err, 0 warn` | `""` |
| **TOTAL** | **55** | **776** | **`31` / `3` / `34`** | **`17×` exact** | **`0`** | **`2×`** | **`0` / `0`** | **`0` / `0`** | **`0` / `0`** | **`0`** | **100% balanced** | **`[1.16–3.22]` (all in `[0.85, 4.2]`)** | **`0 err, 0 warn`** | **`""`** |

*(Note: `exegetical_note` single-quote stack check passed with zero unmatched quote pairs across all 55 verses; the sole flagged apostrophe inside `23:19` is possessive `v. 18’s`.)*

---

## 2. Speech-Intro, Register & Clean-Room Findings

- **Speech-intro harmonization:** Scanned all 55 verses across `OLV` and `ODV` — **`0` residual `, saying:` / `, saying,` occurrences** found. Direct-speech introductions (`22:14` `declaring,`, `22:16` `shall say to the elders,`, `22:17` `claiming,`) are dignified, varied, and natural.
- **Archaic diction & register check:**
  - `ODV`: `0` `shall`, `0` contractions (all `’s` hits are possessive nouns), `0` archaic tokens (`lest`, `unto`, `thou`, `thee`, `thy`, `shalt`, `thereof`, `wherein`, `therein`, `behold`, `lo,`).
  - `OLV`: `0` archaic tokens; formal-equivalence cadence preserved throughout.
- **Wave D2 refrain & idiom harmonization:**
  - Harmonized judicial purge refrain in `OLV` at **`22:21`, `22:22`, `22:24`** from `So you shall purge` → **`Thus you shall purge`**, matching `17:7`, `17:12`, `19:19`, and `21:21` across Wave D2 while removing the ESV refrain echo.
  - Harmonized `וְהִתְעַלַּמְתָּ`/`לְהִתְעַלֵּם` (`turn away from`) across **`22:1, 3, 4`** `OLV`.
  - Harmonized `הוֹצִיא שֵׁם רָע` (`spread[s] an evil name against`) across **`22:14, 19`** `OLV`.
  - Harmonized `לֹא־יוּכַל שַׁלְּחָה כָּל־יָמָיו` (`he may never divorce her all his days`) across **`22:19, 29`** `OLV`.
  - Harmonized `not even in the tenth generation shall any of his/their line` across **`23:3, 4`** `OLV`.
- **Clean-room anti-echo audit:** Identified and refined verbatim or multi-clause ESV/NIV echoes across lost-property/attire/safety/tassel laws (`22:1–5, 7–8, 12`), bride-slander and assault statutes (`22:14–15, 19, 21–22, 24, 26–27, 29`), assembly exclusions (`23:2–7, 9`), camp holiness (`23:15` `OLV` & `ODV`), slave asylum (`23:17`), cult prostitution (`23:18–19`), interest (`23:20–21`), and vows (`23:23–24`). Every edit strengthens or preserves WLC Hebrew fidelity (e.g., `כְּלִי־גֶבֶר` as `articles belonging to a man` in `22:5`, `וְהַאֲרַכְתָּ יָמִים` as `your days may be long` in `22:7`, Eden-echoing `walks` preserved in `23:15` `OLV`/`ODV`, `לֹא־תִהְיֶה קְדֵשָׁה ... וְלֹא־יִהְיֶה קָדֵשׁ` in `23:18`, `יִשָּׁךְ` passive precision in `23:20` `ODV`, `מִשְׁלַח יָדֶךָ` hand imagery in `23:21` `OLV`, MT word order mirrored in `23:9` and `23:24` `OLV`).

---

## 3. Hard Locks & Pass 2A Fixes Verification

All required hard locks and Pass 2A fixes passed automated post-edit verification:

- **`H3068`:** `1 + 16 = 17×` exact (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`), **`0` `LORD`**.
- **`23:16` `H113`:** lowercase `his master` (`2×`) across all 3 tiers — **PASS**.
- **All 11 *Ketiv/Qere* verses (`22:15, 16, 20, 21, 23, 24, 25, 26, 27, 28, 29`):** `young-woman` (`OAV`) / `young woman` (`OLV`/`ODV`) + explicit `Ketiv` and `Qere` in every `exegetical_note` — **PASS**.
- **`22:22–29` sexual-assault verb precision:**
  - `22:25`: `seizes her by force` (`OLV`) / `overpowers her` (`ODV`) — **PASS**.
  - `22:26`: `murders him` (all 3 tiers) — **PASS**.
  - `22:28`: `seizes` / `seizes her` (all 3 tiers; `0` `seduces` anywhere) — **PASS**.
  - `22:24` & `22:29`: `violated` (all 3 tiers) — **PASS**.
- **`22:17` nested quotes:** Balanced double outer + single inner curly quotes (`“... ‘...’ ...”`) across all 3 tiers — **PASS**.
- **`23:3` `מַמְזֵר`:** `0` `bastard` in `OAV`/`OLV`/`ODV` — **PASS**.
- **`23:15` `עֶרְוַת דָּבָר`:** `anything indecent` (`OAV`) / `nothing indecent` (`OLV`/`ODV`) — **PASS**.
- **All 4 Pass 2A fixes preserved verbatim:**
  - `22:2` `exegetical_note`: `inquires after it` — **PASS**.
  - `22:8` `analytical`: `in your [sg.] house` — **PASS**.
  - `23:5` `exegetical_note`: `Moabites living in Ar` — **PASS**.
  - `23:17` `exegetical_note`: `οὐ θλίψεις αὐτόν` — **PASS**.
- **Formatting gates:** `0` poetry/`\n`, `0` `shall`/contractions in `ODV`, `0` single `[...]` in `OLV`/`ODV`, `0` straight ASCII quotes, `0` stray markdown `*`/`_`, `0` double spaces, `0` doubled adjacent words, `auditor_model: ""` on both chapters.

---

## 4. Itemized Surgical Edits Applied (`34` Edits Across `2` Files)

### `ch_22.json` (`17` edits: `17` `OLV`, `0` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `22:1` | `OLV` | `You shall not see your brother’s ox or his sheep going astray and ignore them; you shall certainly bring them back to your brother.` | `You shall not see your brother’s ox or his sheep straying and turn away from them; you shall surely bring them back to your brother.` | Break ESV echo; reflect Hithpael `וְהִתְעַלַּמְתָּ` (`turn away from`) |
| 2 | `22:2` | `OLV` | `And if your brother does not live near you or if you do not know who he is, you shall bring it into your own house, and it shall stay with you until your brother comes looking for it; then you shall restore it to him.` | `And if your brother does not live near you, or if you do not know him, you shall take it into your house, and it shall remain with you until your brother comes seeking it; then you shall return it to him.` | Break ESV echo (`stay ... restore it to him`); align with `וְלֹא יְדַעְתּוֹ` / `דְּרֹשׁ` / `הֲשֵׁבֹתוֹ` |
| 3 | `22:3` | `OLV` | `And you shall do the same with his donkey, and you shall do the same with his cloak, and you shall do the same with any lost thing of your brother’s that he loses and you find; you may not ignore it.` | `And so you shall do for his donkey, and so you shall do for his cloak, and so you shall do for any lost possession of your brother’s that he loses and you find; you may not turn away from it.` | Break ESV echo; preserve triple anaphora & harmonize `turn away from` |
| 4 | `22:4` | `OLV` | `You shall not see your brother’s donkey or his ox fallen down along the road and ignore them; you shall certainly help him lift them up.` | `You shall not see your brother’s donkey or his ox collapsed on the road and turn away from them; you shall surely help him raise them up.` | Break ESV echo; harmonize `turn away from` & reflect `הָקֵם תָּקִים` |
| 5 | `22:5` | `OLV` | `A woman shall not wear a man’s attire, nor shall a man put on a woman’s garment; for whoever does these things is an abomination to Yahweh your God.` | `A woman shall not wear articles belonging to a man, nor shall a man dress in a woman’s garment; for everyone who does these things is an abomination to Yahweh your God.` | Break verbatim ESV echo; reflect asymmetrical `כְּלִי־גֶבֶר` vs. `שִׂמְלַת אִשָּׁה` |
| 6 | `22:7` | `OLV` | `You shall surely let the mother go, but the young you may take for yourself, so that it may go well with you and that you may live long.` | `You shall surely release the mother, though the young you may take for yourself, so that it may go well with you and your days may be long.` | Break multi-clause ESV echo; reflect `וְהַאֲרַכְתָּ יָמִים` |
| 7 | `22:8` | `OLV` | `When you build a new house, you shall make a parapet for your roof, so that you do not bring the guilt of bloodshed upon your house if anyone should fall from it.` | `When you build a new house, you shall set a parapet around your roof, so that you do not bring bloodguilt upon your house if someone falls from it.` | Break multi-clause ESV echo; retain `build` & hapax `parapet`; crisp `bloodguilt` |
| 8 | `22:12` | `OLV` | `You shall make tassels for yourself on the four corners of the cloak with which you cover yourself.` | `You shall attach twisted tassels to the four corners of the cloak you wrap around yourself.` | Break ESV echo; reflect `גְּדִלִים` (`twisted tassels`) & cognate cloak imagery |
| 9 | `22:14` | `OLV` | `and brings baseless charges against her and gives her a bad name, declaring, “I married this woman, and when I approached her, I found no evidence of her virginity,”` | `and brings baseless charges and spreads an evil name against her, declaring, “I married this woman, and when I approached her, I found no evidence of her virginity,”` | Harmonize `הוֹצִיא שֵׁם רָע` with `22:19` & remove `bad name` echo |
| 10 | `22:15` | `OLV` | `then the father and mother of the young woman shall take and bring out the evidence of the young woman’s virginity to the elders of the city at the gate.` | `then the father and mother of the young woman shall take the evidence of the young woman’s virginity and bring it out to the elders of the city at the gate.` | Smooth `shall take and bring out`; retain both K/Q `young woman` tokens |
| 11 | `22:19` | `OLV` | `and they shall fine him a hundred shekels of silver and give them to the father of the young woman, because he has brought an evil name upon a virgin of Israel. She shall remain his wife; he may not divorce her all his days.` | `and they shall impose on him a fine of a hundred shekels of silver, to be paid to the father of the young woman, because he has spread an evil name against a virgin of Israel. She shall remain his wife; he may never divorce her all his days.` | Break ESV echo; harmonize `spread an evil name` (`22:14`) & `never divorce` (`22:29`) |
| 12 | `22:21` | `OLV` | `...So you shall purge the evil from your midst.` | `...Thus you shall purge the evil from your midst.` | Harmonize Wave D2 purge refrain (`17:7, 12; 19:19; 21:21`); remove ESV `So` |
| 13 | `22:22` | `OLV` | `...So you shall purge the evil from Israel.` | `...Thus you shall purge the evil from Israel.` | Harmonize Wave D2 purge refrain; remove ESV `So` |
| 14 | `22:24` | `OLV` | `...So you shall purge the evil from your midst.` | `...Thus you shall purge the evil from your midst.` | Harmonize Wave D2 purge refrain; remove ESV `So` |
| 15 | `22:26` | `OLV` | `You shall do nothing to the young woman; the young woman has committed no offense punishable by death. For this case is just like that of a man who attacks his neighbor and murders him,` | `To the young woman you shall do nothing; the young woman bears no sin deserving death. For this matter is just like that of a man who rises against his neighbor and murders him,` | Break ESV echo; preserve K/Q `young woman` (2×), `sin`, & locked `murders him` |
| 16 | `22:27` | `OLV` | `because he came upon her in the open country, and though the betrothed young woman cried out, there was no one to rescue her.` | `for it was in the open country that he came upon her; the betrothed young woman cried out, yet there was no one to rescue her.` | Break ESV clause cadence; keep `open country`, K/Q `young woman`, & `rescue` |
| 17 | `22:29` | `OLV` | `then the man who lay with her shall pay the father of the young woman fifty shekels of silver, and she shall become his wife, because he has violated her; he may not divorce her all his days.` | `then the man who lay with her shall pay fifty shekels of silver to the father of the young woman, and she shall become his wife, because he has violated her; he may never divorce her all his days.` | Break ESV echo; harmonize `he may never divorce her all his days` with `22:19` |

### `ch_23.json` (`17` edits: `14` `OLV`, `3` `ODV`)

| # | Ref | Tier | Previous Text | Revised Text | Rationale |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 18 | `23:2` | `OLV` | `No one whose testicles are crushed or whose male organ is cut off shall enter the assembly of Yahweh.` | `No man who is wounded by crushing or severed in his male organ shall enter the assembly of Yahweh.` | Break verbatim ESV echo; reflect `פְצוּעַ־דַּכָּא וּכְרוּת שָׁפְכָה` |
| 19 | `23:3` | `OLV` | `No one born of a forbidden union shall enter the assembly of Yahweh; even to the tenth generation, none of his descendants shall enter the assembly of Yahweh.` | `No one born of a forbidden union shall enter the assembly of Yahweh; not even in the tenth generation shall any of his line enter the assembly of Yahweh.` | Break ESV echo; keep `מַמְזֵר` free of `bastard` |
| 20 | `23:4` | `OLV` | `No Ammonite or Moabite shall enter the assembly of Yahweh; even to the tenth generation, none of their descendants shall ever enter the assembly of Yahweh,` | `No Ammonite or Moabite shall enter the assembly of Yahweh; not even in the tenth generation shall any of their line ever enter the assembly of Yahweh,` | Harmonize with `23:3` `OLV` & break ESV echo |
| 21 | `23:5` | `OLV` | `because they did not meet you with bread and water on the way when you came out of Egypt, and because they hired against you Balaam son of Beor from Pethor of Aram-naharaim to curse you.` | `because they did not come out to meet you with bread and water along the road when you departed from Egypt, and because they hired Balaam son of Beor from Pethor of Aram-naharaim against you to curse you.` | Break ESV echo; reflect Piel `קִדְּמוּ` & `בַּדֶּרֶךְ` |
| 22 | `23:6` | `OLV` | `Yet Yahweh your God would not listen to Balaam; instead, Yahweh your God turned the curse into a blessing for you, because Yahweh your God loved you.` | `Yet Yahweh your God refused to listen to Balaam; rather, Yahweh your God transformed the curse into a blessing for you, because Yahweh your God loved you.` | Break near-verbatim ESV echo; reflect `לֹא אָבָה` |
| 23 | `23:7` | `OLV` | `You shall never seek their peace or their prosperity all your days, forever.` | `You shall never pursue their peace or their good, all your days forever.` | Break near-verbatim ESV echo; keep locked `peace` & `good` |
| 24 | `23:9` | `OLV` | `Children born to them in the third generation may enter the assembly of Yahweh.` | `Of children born to them, the third generation may enter the assembly of Yahweh.` | Break verbatim ESV echo; mirror MT word order |
| 25 | `23:15` | `OLV` | `For Yahweh your God walks in the midst of your camp to deliver you and to give your enemies over before you; therefore your camp must be holy, so that he may not see anything indecent among you and turn away from you.` | `For Yahweh your God walks in the midst of your camp to rescue you and surrender your enemies to you. Therefore your camp shall be holy, so that he sees nothing indecent among you and turns away from you.` | Break multi-clause ESV echo; keep Eden `walks` & `עֶרְוַת דָּבָר` (`indecent`) |
| 26 | `23:15` | `ODV` | `For Yahweh your God moves about inside your camp to protect you and hand your enemies over to you. Your camp must therefore be kept holy, so that he will not see anything indecent among you and turn away from you.` | `Yahweh your God himself walks among you in your camp to defend you and hand your enemies over to you. Keep your camp holy, so that nothing indecent appears among you to drive him away from you.` | Break multi-clause NIV echo; preserve `walks` & `עֶרְוַת דָּבָר` (`indecent`) |
| 27 | `23:17` | `OLV` | `He shall dwell with you in your midst, in the place that he chooses in any of your towns, wherever it pleases him; you shall not oppress him.` | `He shall dwell with you in your midst, in the place he chooses within one of your towns, wherever seems good to him; you shall not oppress him.` | Break ESV echo; echo sanctuary formula & locked `טוֹב` |
| 28 | `23:18` | `OLV` | `None of the daughters of Israel shall be a cult prostitute, and none of the sons of Israel shall be a cult prostitute.` | `There shall be no female cult prostitute among the daughters of Israel, nor shall there be a male cult prostitute among the sons of Israel.` | Break verbatim ESV echo; preserve gender-paired `קְדֵשָׁה`/`קָדֵשׁ` |
| 29 | `23:19` | `OLV` | `You shall not bring the fee of a prostitute or the wages of a dog into the house of Yahweh your God in payment for any vow, for both of these are an abomination to Yahweh your God.` | `You shall not bring a prostitute’s hire or the price of a dog into the house of Yahweh your God to fulfill any vow, for both of them are an abomination to Yahweh your God.` | Break verbatim ESV echo; crisp `אֶתְנַן` / `מְחִיר` / `גַּם־שְׁנֵיהֶם` |
| 30 | `23:20` | `ODV` | `Do not charge interest on loans to a fellow Israelite, whether on money, food, or anything else that can earn interest.` | `Do not charge interest on loans to a fellow Israelite, whether on money, food, or anything else on which interest is charged.` | Precision polish for passive `יִשָּׁךְ` |
| 31 | `23:21` | `OLV` | `To a foreigner you may charge interest, but to your brother you shall not charge interest, so that Yahweh your God may bless you in all that you undertake in the land that you are entering to possess.` | `To a foreigner you may charge interest, but to your brother you shall not, so that Yahweh your God may bless you in all the work of your hand in the land you are entering to possess.` | Break ESV echo; restore concrete `hand` imagery of `מִשְׁלַח יָדֶךָ` |
| 32 | `23:21` | `ODV` | `You may charge interest on loans to a foreigner, but you must not charge interest to a fellow Israelite, so that Yahweh your God will bless everything you put your hand to in the land you are about to enter and possess.` | `You may charge interest on loans to a foreigner, but not to a fellow Israelite, so that Yahweh your God will bless all your endeavors in the land you are about to occupy.` | Break multi-clause NIV echo |
| 33 | `23:23` | `OLV` | `But if you refrain from making a vow, you will not be guilty of sin.` | `Yet if you hold back from vowing, no sin will be charged to you.` | Break ESV echo; reflect `לֹא־יִהְיֶה בְךָ חֵטְא` |
| 34 | `23:24` | `OLV` | `You shall be careful to perform what has passed your lips, for you have voluntarily vowed to Yahweh your God what you promised with your mouth.` | `Whatever goes forth from your lips you shall keep and carry out, just as you vowed freely to Yahweh your God with your own mouth.` | Break near-verbatim ESV echo; mirror MT word order & locked `keep` |

---

## 5. Protected Files Confirmed Untouched

- `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..21.json`, `DEU/ch_24..34.json`, `data/ot/glossary_pentateuch.json`: **untouched**.
- `auditor_model`: **`""`** across both chapters (`ch_22.json`, `ch_23.json`).
