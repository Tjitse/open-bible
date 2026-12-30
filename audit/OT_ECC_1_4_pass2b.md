# Pass 2B Literary & Clean-Room Audit — Ecclesiastes (`ECC`), Chapters 1–4

- **Scope:** `ECC 1–4` (`4` chapters, `83` verses, `1,106` WLC/OSHB tokens: ch. 1 = `18 vv / 215 tok`, ch. 2 = `26 vv / 381 tok`, ch. 3 = `22 vv / 273 tok`, ch. 4 = `17 vv / 237 tok`)
- **Governance:** `CHARTER.md` v2.0, `data\ot\ECC\brief_ECC.md`, `data\ot\glossary_wisdom.json`
- **Prior Pass Preserved:** All `11` Pass 2A fixes from `audit/OT_ECC_1_4_pass2a.md` verified **verbatim (`12/12` substring checks)** — `4:7` `ODV` untouched and all `10` apparatus/BDB notes untouched (`1:13, 2:2, 2:10, 3:2, 3:10, 4:1, 4:2, 4:6, 4:12, 4:13`).
- **Auditor Stamp:** `auditor_model: ""` intentionally preserved across all 4 chapters (Pass 3 stamps `auditor_model`).
- **Total Edits Applied:** **`88` field edits across `71` verses** (`71` `OLV` + `17` `ODV`: ch. 1 = `15 OLV / 6 ODV`, ch. 2 = `21 OLV / 3 ODV`, ch. 3 = `21 OLV / 4 ODV`, ch. 4 = `14 OLV / 4 ODV`). Zero changes to `OAV` (`analytical`) or `exegetical_note`.

---

## 1. Hard-Lock, Hygiene & Clean-Room Summary

| Gate | Requirement | Verified Result |
|---|---|---|
| **ZERO-YHWH Hard Lock** | `H3068=0, H3069=0, H3050=0`; `0` `YHWH`/`Yahweh`/`Yah`/`LORD` | **PASS** (`0` across all 3 tiers & notes) |
| **`H430` (`אֱלֹהִים`)** | `12×` in `ECC 1–4` rendered `God` | **PASS** (`OAV=12`, `OLV=13`, `ODV=14` — implicit subject made explicit at `2:26` in `OLV`/`ODV` and `3:11` in `ODV`) |
| **`H1892` (`הֶבֶל`)** | `19×` across `15` distinct vv locked `vapor` / `fleeting vapor` | **PASS** (`15/15` vv in `OLV` and `ODV`; `4:7 ODV` Pass 2A fix preserved verbatim) |
| **`רְעוּת/רַעְיוֹן רוּחַ` *Leitwort*** | Consistent, de-echoed rendering across all `8` wind-chasing vv (`1:14, 17; 2:11, 17, 26; 4:4, 6, 16`) | **PASS** (`OLV`: **`a chase after wind`** `8/8`; `ODV`: **`grasping at the wind`** `8/8`, per `glossary_wisdom.json`) |
| **Ketiv/Qere (`2/2`)** | `4:8` (`עיניו`/`עֵינוֹ`), `4:17` (`רגליך`/`רַגְלְךָ`) — Qere in primary tiers | **PASS** (`kq_ok: 2/2`, singular `his eye` & `your foot`/`step` preserved) |
| **Poetry / Prose Lock** | `15` poetic (`1:4–11`, `3:2–8` at `4` lines/v, exact `\n` parity) + `68` prose (`0` `\n`) | **PASS** (`15/15` poetic, `68/68` prose, `3:2–8` all `4` lines/v) |
| **Word Ratios** | All verses inside `[0.85, 4.20]` | **PASS** (min `1.25` [`1:2 OLV`, `10/8`], max `2.75` [`3:4 ODV`, `22/8`]) |
| **Typography & Charter Cleanliness** | Curly quotes; `0` ASCII quotes; `0` `[...]`/`behold`/`shall`/contractions/archaicisms in `OLV`/`ODV`; `0` doubled words; `0` stray `*`/`_`; `0` meta-language; `0` ASCII `->` | **PASS** (`0` violations) |
| **Pass 2A Verbatim Preservation** | `4:7 ODV` + all `10` apparatus/BDB notes untouched | **PASS** (`12/12` exact substring assertions) |
| **`auditor_model` Stamp** | Must remain `""` on all 4 chapters | **PASS** (`''` on ch. 1–4) |

---

## 2. Clean-Room De-Echoing Strategy & Signature Choices

1. **Systemic de-echoing of ESV/NIV/KJV/NASB/CSB phrasing:** The Pass 1/2A `OLV` text contained several verbatim or near-verbatim runs matching ESV (notably `1:3, 1:4, 1:5, 1:6, 1:7, 1:8, 1:9, 1:18, 2:3, 2:9, 2:12, 2:16, 2:18, 2:20, 2:23, 2:24, 2:26, 3:1, 3:6, 3:7, 3:15, 3:18, 3:20, 3:22, 4:8, 4:9, 4:10, 4:11, 4:12, 4:13, 4:16, 4:17`), plus NIV overlap on `1:7–8`, `1:14`, `3:11`, and `4:9`. All were surgically rewritten directly from the MT Hebrew so Qoheleth’s dry, austere, existential voice stands completely free of modern commercial echoes.
2. **`רְעוּת/רַעְיוֹן רוּחַ` de-echoed *Leitwort*:** Replacing `a chasing after wind` / `chasing the wind` (which mirrored NIV/ESV/CSB conventions) with **`a chase after wind`** in `OLV` (`8/8`) and **`grasping at the wind`** in `ODV` (`8/8`) maintains tight cross-chapter unity while honoring `glossary_wisdom.json` (`chasing / striving after` in `OLV`; `chasing / grasping after` in `ODV`).
3. **Closer Hebraic precision gained through de-echoing:** Several de-echoed lines actually move *closer* to MT than before — e.g., `1:4` `stands` (`עֹמָדֶת`), `1:7` `torrents` (`נַחַל`) and `does not fill` (`אֵינֶנּוּ מָלֵא`), `1:8` anarthrous `no eye ... no ear` (`עַיִן` / `אֹזֶן`), `1:11` broad `former ones` / `later ones`, `2:9` `stood firm by me` (`עָמְדָה לִּי`), `2:20` causative `drove my heart to despair` (`לְיַאֵשׁ`), `2:23` `pains` and `does not lie down` (`מַכְאֹבִים` / `לֹא־שָׁכַב`), `2:26` `good before him` (`טוֹב לְפָנָיו`), `3:4` construct `for mourning / for dancing` (`עֵת סְפוֹד וְעֵת רְקוֹד`), `3:8` construct `of war / of peace` (`עֵת מִלְחָמָה וְעֵת שָׁלוֹם`), `3:13` anarthrous `a gift of God` (`מַתַּת אֱלֹהִים`), `3:18` `sifting them` (`לְבָרָם`), `3:19` `preeminence` (`מוֹתַר`), `4:1` `in the hand of` (`וּמִיַּד`) and `comforter` (`מְנַחֵם`), `4:3` singular `evil work` (`הַמַּעֲשֶׂה הָרָע`), `4:6` `open palm` vs. `two fists` (`כַּף` / `חָפְנַיִם`), `4:8` `second` and `starving my soul of good`, `4:12` `three-ply cord does not snap quickly`, and `4:13` `heed a warning` (`לְהִזָּהֵר`).

---

## 3. Itemized Surgical Edits (`88` Field Edits across `71` Verses)

### Chapter 1 (`15` vv: `15` `OLV`, `6` `ODV` = `21` edits)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `1:3` | `OLV` | De-echo ESV (`all the toil at which he toils under the sun`); restore `his toil` (`עֲמָלוֹ`) & cognate | `What gain remains for a person from all his toil—all his toiling under the sun?` |
| `1:4` | `OLV` | De-echo verbatim ESV; literal `stands` (`עֹמָדֶת`) | `A generation passes, and a generation arrives,\nbut the earth stands forever.` |
| `1:5` | `OLV` | De-echo ESV (`goes down, and hastens to the place where it rises`) | `The sun rises, and the sun sets,\nand pants back to its place—there to rise again.` |
| `1:6` | `OLV` | De-echo ESV (`round and round goes the wind, and on its circuits the wind returns`) & CSB `rounds` | `Going toward the south,\nand veering toward the north,\nturning and turning goes the wind,\nand along its cycles the wind returns.` |
| `1:7` | `OLV` | De-echo NIV/ESV; exact `torrents` (`נַחַל`) & `does not fill` | `All the torrents run to the sea,\nyet the sea does not fill;\nto the place where the torrents run,\nthere they turn back to run again.` |
| `1:7` | `ODV` | Align `מָלֵא` (`fills up` vs. `overflows`) | `Every river flows down into the sea,\nyet the sea never fills up;\nto the very place where the rivers run,\nthey keep returning to run once more.` |
| `1:8` | `OLV` | De-echo ESV/KJV; anarthrous `no eye` / `no ear`; `sated` | `All things are wearying;\nno one can put them into words;\nno eye is sated by seeing,\nno ear is filled by hearing.` |
| `1:8` | `ODV` | De-echo NIV (`never has enough of seeing`) | `Everything wears on without end—\nmore than any tongue can tell.\nEyes never get enough of watching,\nand ears are never done with listening.` |
| `1:9` | `OLV` | De-echo verbatim ESV; emphatic `אֵין כָּל־חָדָשׁ` | `What once existed is what will exist,\nand what was done is what will be done;\nnot a single thing is new under the sun.` |
| `1:9` | `ODV` | De-echo iconic line 3 string | `Whatever has already happened will happen again,\nand whatever has been done will be done once more;\nnothing genuinely new exists under the sun.` |
| `1:10` | `OLV` | De-echo ESV (`Is there a thing of which... in the ages before us`) | `Is there a matter of which one says, “Look—this is new”?\nIt existed already in the ages that went before us.` |
| `1:11` | `OLV` | De-echo ESV; keep broad `former ones` / `later ones` | `No remembrance lasts for the former ones;\nand for the later ones still to come, there will be no remembrance\namong those who follow after.` |
| `1:13` | `OLV` | De-echo ESV (`applied my heart to seek... grievous task`); note untouched | `I set my heart to inquire and to scout out by wisdom everything done under the heavens. It is a grievous occupation God has given the children of humanity to busy themselves with.` |
| `1:14` | `OLV` | De-echo wind *Leitwort* (`a chase after wind`) | `I have observed all the deeds performed under the sun, and look—all is vapor and a chase after wind.` |
| `1:14` | `ODV` | De-echo NIV (`grasping at the wind`) | `I have observed everything that is done under the sun, and all of it is fleeting vapor—like grasping at the wind.` |
| `1:15` | `OLV` | De-echo verbatim ESV/KJV proverb | `What is bent cannot be straightened, and what is missing cannot be numbered.` |
| `1:16` | `OLV` | De-echo + avoid repeating `great` (`הַרְבֵּה` = `much`) | `I spoke with my own heart, saying, “Look, I have grown great and increased in wisdom beyond all who came before me over Jerusalem, and my heart has observed much wisdom and knowledge.”` |
| `1:17` | `OLV` | De-echo ESV + wind *Leitwort* | `So I set my heart to know wisdom, and to know madness and folly; I came to know that this too is a chase after wind.` |
| `1:17` | `ODV` | De-echo NIV wind *Leitwort* | `So I set my mind to understanding wisdom as well as madness and folly—and I realized that this, too, is merely grasping at the wind.` |
| `1:18` | `OLV` | De-echo verbatim ESV; concrete `pain` (`מַכְאוֹב`) | `For abundant wisdom holds abundant vexation, and whoever adds knowledge adds pain.` |
| `1:18` | `ODV` | De-echo NIV (`with much wisdom comes much`) | `For deeper wisdom brings deeper frustration, and the more knowledge anyone gains, the more pain they carry.` |

### Chapter 2 (`21` vv: `21` `OLV`, `3` `ODV` = `24` edits)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `2:1` | `OLV` | De-echo ESV (`I said in my heart, Come now, I will test you`) | `I spoke within my heart, “Come now, let me test you with gladness and see what is good!” Yet look—that too was vapor.` |
| `2:3` | `OLV` | De-echo extensive ESV run; Hebraic `flesh`, `steering`, `numbered days` | `I searched out in my heart how to gladden my flesh with wine—my heart still steering with wisdom—and how to take hold of folly, until I could discern what is good for the children of humanity to do under the heavens during the numbered days of their life.` |
| `2:5` | `OLV` | De-echo ESV (`made myself gardens and parks`) | `I laid out gardens and orchards for myself, and planted in them trees bearing every fruit.` |
| `2:7` | `OLV` | De-echo ESV (`great possessions of herds and flocks...`) | `I acquired male and female servants, and had others born within my household; I also owned great holdings of herds and flocks, surpassing all who came before me in Jerusalem.` |
| `2:8` | `OLV` | Harmonize `בְּנֵי הָאָדָם` (`children of humanity`) with ch. 1–3 | `I also amassed for myself silver and gold, and the treasure of kings and provinces. I acquired male and female singers, and the delights of the children of humanity—many concubines.` |
| `2:9` | `OLV` | De-echo verbatim ESV; literal `stood firm by me` (`עָמְדָה לִּי`) | `So I grew great and outstripped all who came before me in Jerusalem; what is more, my wisdom stood firm by me.` |
| `2:10` | `OLV` | De-echo ESV; preserve `toil ... toil`; note untouched | `Nothing my eyes asked for did I withhold from them; I held my heart back from no gladness, because my heart rejoiced in all my toil—and this was my portion from all my toil.` |
| `2:11` | `OLV` | De-echo ESV + wind *Leitwort* | `Then I turned to inspect everything my hands had made and the toil I had poured into making it; and look—all was vapor and a chase after wind, with no gain under the sun.` |
| `2:11` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `Yet when I stepped back and surveyed everything my hands had built and all the toil I had poured into achieving it, it was all fleeting vapor—like grasping at the wind—with no lasting gain under the sun.` |
| `2:12` | `OLV` | De-echo verbatim ESV | `Then I turned to look at wisdom alongside madness and folly; for what can anyone do who follows the king? Only what was done already.` |
| `2:14` | `OLV` | De-echo ESV; brisk existential cadence | `A wise person keeps his eyes in his head, while a fool walks in darkness; yet I knew as well that a single fate meets them all.` |
| `2:15` | `OLV` | De-echo ESV (`What happens to the fool will happen to me also`) | `So I said within my heart, “The fool’s own fate will overtake me too; why then have I been so exceedingly wise?” And I concluded in my heart that this too is vapor.` |
| `2:16` | `OLV` | De-echo ESV (`enduring remembrance ... dies just like the fool`) | `No lasting remembrance remains for the wise, nor for the fool—already in the coming days everything is forgotten. And how the wise dies right alongside the fool!` |
| `2:17` | `OLV` | De-echo ESV + wind *Leitwort* | `So I hated life itself, because the work done under the sun weighed bitterly upon me; all is vapor and a chase after wind.` |
| `2:17` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `So I came to hate life itself, because everything done under the sun weighed heavily on me; all of it is fleeting vapor, like grasping at the wind.` |
| `2:18` | `OLV` | De-echo verbatim ESV | `I hated all my toil—everything I toiled at under the sun—because I must leave it behind to whoever follows me.` |
| `2:19` | `OLV` | De-echo ESV | `And who knows whether he will prove wise or foolish? Yet he will rule over all my toil, for which I labored and exercised wisdom under the sun. This too is vapor.` |
| `2:20` | `OLV` | De-echo verbatim ESV (`gave my heart up to despair`); causative `drove` | `So I turned back and drove my heart to despair over all the toil I had toiled at under the sun.` |
| `2:21` | `OLV` | De-echo + literal `hand over` (`יִתְּנֶנּוּ`) | `For there is someone who toils with wisdom, knowledge, and skill, yet must hand over his portion to another who never toiled for it. This too is vapor and a great evil.` |
| `2:22` | `OLV` | De-echo ESV; literal `comes to` (`הֹוֶה`) | `What comes to a person from all his toil and the striving of his heart, by which he toils under the sun?` |
| `2:23` | `OLV` | De-echo verbatim ESV; concrete `pains`, `does not lie down` | `For all his days are pains, and his occupation is vexation; even in the night his heart does not lie down. This too is vapor.` |
| `2:24` | `OLV` | De-echo verbatim ESV (`eat and drink and find enjoyment in his toil`) | `Nothing is better for a person than to eat and drink, letting his soul savor good in his toil. This too, I saw, comes from the hand of God.` |
| `2:26` | `OLV` | De-echo ESV; literal `good before him`, `occupation`, `heaping up` | `To the person who is good before him, God gives wisdom, knowledge, and gladness; but to the sinner he assigns the occupation of gathering and heaping up, only to pass it on to one who is good before God. This too is vapor and a chase after wind.` |
| `2:26` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `To the person who pleases him, God gives wisdom, knowledge, and joy; but to the one who displeases him, he assigns the weary business of gathering and stockpiling wealth—only to pass it on to someone who pleases God. Even this is fleeting vapor, like grasping at the wind.` |

### Chapter 3 (`21` vv: `21` `OLV`, `4` `ODV` = `25` edits)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `3:1` | `OLV` | De-echo verbatim ESV/KJV (`For everything there is a season...`) | `Everything has its season, and every affair its proper time under the heavens:` |
| `3:1` | `ODV` | De-echo NIV (`activity under the heavens`) | `Everything has its appointed season, and every human venture under heaven has its moment:` |
| `3:3` | `OLV` | De-echo ESV/NIV (`kill/break down/tear down`) — 4 lines locked | `a time to slay,\nand a time to heal;\na time to pull down,\nand a time to build;` |
| `3:4` | `OLV` | De-echo KJV/ESV/NIV; mirror bare construct `עֵת סְפוֹד וְעֵת רְקוֹד` | `a time to weep,\nand a time to laugh;\na time for mourning,\nand a time for dancing;` |
| `3:5` | `OLV` | De-echo KJV/ESV/NIV (`cast away / scatter / refrain`) | `a time to fling stones,\nand a time to collect stones;\na time to embrace,\nand a time to draw back from embracing;` |
| `3:6` | `OLV` | De-echo verbatim ESV/KJV; Piel `לְאַבֵּד` (`give up as lost`) | `a time to search,\nand a time to give up as lost;\na time to guard,\nand a time to fling away;` |
| `3:6` | `ODV` | De-echo NIV (`give up / throw away`) | `a time to pursue,\nand a time to let go;\na time to safeguard,\nand a time to discard;` |
| `3:7` | `OLV` | De-echo ESV/NIV; mourners’ `rend` / `sew` | `a time to rend,\nand a time to sew;\na time to stay silent,\nand a time to speak;` |
| `3:7` | `ODV` | De-echo NIV (`tear/mend/silent/speak`) | `a time to tear,\nand a time to mend;\na time to fall quiet,\nand a time to speak out;` |
| `3:8` | `OLV` | Mirror MT construct `עֵת מִלְחָמָה וְעֵת שָׁלוֹם` (`of`) | `a time to love,\nand a time to hate;\na time of war,\nand a time of peace.` |
| `3:9` | `OLV` | De-echo ESV; harmonize with `1:3` | `What gain remains for the worker in the labor he toils at?` |
| `3:10` | `OLV` | De-echo ESV; harmonize with `1:13`; note untouched | `I have observed the occupation God has given the children of humanity to busy themselves with.` |
| `3:11` | `OLV` | De-echo ESV/NIV (`set eternity in their heart`); front `Eternity too` | `He has made everything fitting in its own time; eternity too he has placed within their heart, yet so that humanity cannot fathom the work God has done from beginning to end.` |
| `3:11` | `ODV` | Tighten redundant `yet still` | `God has made everything fitting and beautiful in its own time. He has also planted a sense of eternity in the human heart, yet no one can fathom the whole scope of what God does from beginning to end.` |
| `3:12` | `OLV` | De-echo ESV (`as long as they live`) | `I know that nothing is better for them than to rejoice and to do good throughout their life;` |
| `3:13` | `OLV` | De-echo ESV; anarthrous `a gift of God` (`מַתַּת אֱלֹהִים`) | `and also that every person who eats and drinks and finds good in all his toil—it is a gift of God.` |
| `3:14` | `OLV` | De-echo ESV; mirror Hebrew word order `to it ... from it` | `I know that all God does stands forever; to it nothing can be added, and from it nothing subtracted. God has acted so that people stand in awe before him.` |
| `3:15` | `OLV` | De-echo ESV; preserve dual nuance of `נִרְדָּף` (`pursued`) | `What exists now has been already, and what is yet to be happened before; and God seeks what has been pursued.` |
| `3:16` | `OLV` | De-echo ESV; crisp verbless MT cadence | `And further I saw under the sun: the place of justice—there was wickedness; the place of righteousness—there was wickedness.` |
| `3:17` | `OLV` | De-echo ESV; echo `3:1` `every affair` | `I spoke within my heart, “God will judge the righteous and the wicked alike, for every affair and every deed has its appointed time there.”` |
| `3:18` | `OLV` | De-echo verbatim ESV; exact `sifting` (`לְבָרָם`) | `I reflected in my heart about the children of humanity: God is sifting them so they may recognize that, in themselves, they are beasts.` |
| `3:19` | `OLV` | De-echo ESV; exact `preeminence` (`מוֹתַר`) | `For the children of humanity and the beast share one lot—a single fate meets them: as this one dies, so that one dies; one breath belongs to all. No preeminence belongs to humanity over the beast, for all is vapor.` |
| `3:20` | `OLV` | De-echo verbatim ESV | `All head to one place; all arose from the dust, and all go back to the dust.` |
| `3:21` | `OLV` | De-echo ESV; preserve interrogative reading (`whether`) | `Who knows whether the spirit of humanity rises upward, and whether a beast’s spirit sinks downward to the earth?` |
| `3:22` | `OLV` | De-echo verbatim ESV (`nothing better than that a man should rejoice...`) | `So I saw that nothing is better than for a person to take joy in his deeds, since that is his portion; for who can bring him to look upon what comes after him?` |

### Chapter 4 (`14` vv: `14` `OLV`, `4` `ODV` = `18` edits)

| Ref | Tier | Rationale | New Reading |
|---|---|---|---|
| `4:1` | `OLV` | De-echo ESV; literal `in the hand of`, single `comforter`; note untouched | `Once more I looked and saw every act of oppression carried out under the sun: look—the tears of the oppressed, with no comforter for them! In the hand of their oppressors lies power, with no comforter for them.` |
| `4:3` | `OLV` | De-echo ESV; singular `evil work` (`הַמַּעֲשֶׂה הָרָע`) | `and better than both is the one who has not yet come to be—who has never seen the evil work carried out under the sun.` |
| `4:4` | `OLV` | De-echo ESV + wind *Leitwort* | `I also saw all toil and every skillful achievement—it stems from one person’s envy of his neighbor. This too is vapor and a chase after wind.` |
| `4:4` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `Then I observed that all hard labor and every skillful achievement stem from people’s envy and rivalry with their neighbors. This, too, is fleeting vapor—like grasping at the wind.` |
| `4:6` | `OLV` | De-echo ESV; `open palm` vs. `two fists`; note untouched | `Better one open palm filled with quiet than two fists crammed with toil and a chase after wind.` |
| `4:6` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `Better is one handful with peace and quiet than two fists full of hard labor and grasping at the wind.` |
| `4:8` | `OLV` | De-echo ESV; keep Qere `his eye`, `second`, `harsh occupation` | `There is one alone, with no second beside him—no son, no brother—yet his toil has no end, and his eye takes no fill of wealth. “For whom am I toiling,” he fails to ask, “and starving my soul of good?” This too is vapor and a harsh occupation.` |
| `4:9` | `OLV` | De-echo verbatim ESV/NIV; concrete `wage` (`שָׂכָר`) | `Two fare better than one, since together they win a good wage for their toil.` |
| `4:10` | `OLV` | De-echo ESV; keep `woe` (`אִי`) & `lone one` | `If they fall, one raises his companion; yet woe to the lone one who falls when there is no second to lift him up!` |
| `4:11` | `OLV` | De-echo verbatim ESV | `Moreover, if two lie down together, warmth is theirs; but how can one alone grow warm?` |
| `4:11` | `ODV` | Tighten word ratio (`2.89 → 2.22`); drop gloss `on a cold night` | `Likewise, if two people lie down together, they keep each other warm; how can someone stay warm all alone?` |
| `4:12` | `OLV` | De-echo ESV/NIV (`threefold cord is not quickly broken`); note untouched | `And if someone overpowers the lone one, two will hold their ground against him; and a three-ply cord does not snap quickly.` |
| `4:13` | `OLV` | De-echo ESV; literal `heed a warning` (`לְהִזָּהֵר`); note untouched | `Better a poor, wise youth than an aging, foolish king who no longer knows how to heed a warning.` |
| `4:14` | `OLV` | De-echo ESV | `For out of prison he emerged to take the throne, even though he was born destitute within his own kingdom.` |
| `4:15` | `OLV` | De-echo ESV | `I saw all the living who walk beneath the sun gathered beside the second youth—the one who would rise in his place.` |
| `4:16` | `OLV` | De-echo ESV + wind *Leitwort* | `There was no limit to the people—all whom he led—yet the generation following will not rejoice in him. Truly this too is vapor and a chase after wind.` |
| `4:16` | `ODV` | Wind *Leitwort* (`grasping at the wind`) | `There was no end to the crowds of people he led, yet the generation that comes later will take no delight in him either. Truly, this too is fleeting vapor—like grasping at the wind.` |
| `4:17` | `OLV` | De-echo ESV; keep Qere `your foot` (`EV 5:1`) | `Keep watch over your foot when you go to the house of God; drawing near to listen outweighs the sacrifice fools bring, for they do not realize they are doing evil.` |

> **Untouched by design:** `1:1, 1:2, 1:12, 2:2, 2:4, 2:6, 2:13, 2:25, 3:2, 4:2, 4:5, 4:7` (all clean, original, and/or Pass 2A-locked — including `4:7 ODV`: `Once again I looked and saw something as fleeting as vapor under the sun:`).

---

## 4. Post-Edit Automated Verification Output

- `export_bible.audit_ot_chapter("ECC", ch, src, tr)` for `ch = 1..4`:
  - `ch 1: ([], [])` | `auditor_model=''`
  - `ch 2: ([], [])` | `auditor_model=''`
  - `ch 3: ([], [])` | `auditor_model=''`
  - `ch 4: ([], [])` | `auditor_model=''`
- `verify_wisdom.verify_range("ECC", range(1, 5))`:
  - `{'book': 'ECC', 'chapters': 4, 'verses': 83, 'issues': ['ECC 1: missing auditor_model', 'ECC 2: missing auditor_model', 'ECC 3: missing auditor_model', 'ECC 4: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 0, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 0, 'olv_yahweh': 0, 'odv_yahweh': 0, 'poetry': 15, 'sheol_ok': 0, 'kq_ok': 2, 'kq_total': 2, 'kq_pairs': 2, 'auditor_ok': 0}`
  - **`0` warnings**, **`0` non-auditor issues** (only the 4 expected `missing auditor_model` notices).
- Custom clean-room, typography, ratio, poetry parity, `Leitwort`, and Pass 2A verbatim suite: **`12/12` Pass 2A checks PASS, `0` issues found.**
