# Pass 2A Fidelity & Lexical Audit — 1 Kings (`1KI`) Chapters 17–19

**Scope:** `91` prose verses (`ch 17`: `24`, `ch 18`: `46`, `ch 19`: `21`), `1,468` WLC/OSHB tokens, checked verse-by-verse against WLC Hebrew, morphology, Masoretic *Ketiv/Qere* (`1Kgs.xml`), Swete LXX (*3 Kingdoms*, Codex Vaticanus [B]), and `glossary_historical.json`.  
**Status:** Complete. **`auditor_model` left `""`** for Pass 3 stamping.

## 1. Hard Locks & Counts

| Chapter | Verses | Prose (`is_poetry: false`, `0` `\n`) | Tokens | `H3068` (`YHWH`/`Yahweh`) | `H3069` | `H430` | `K/Q` Pairs | Swete LXX | Qumran / DSS |
|---:|---:|:---:|---:|---:|---:|---:|---:|:---:|:---:|
| 17 | 24 | 24 / 24 | 356 | **14 / 14** | 0 | 7 | **2 / 2** (`17:14, 15`) | 24 / 24 | **0 extant** |
| 18 | 46 | 46 / 46 | 741 | **23 / 23** | 0 | 12 | **2 / 2** (`18:36, 42`) | 46 / 46 | **0 extant** |
| 19 | 21 | 21 / 21 | 371 | **12 / 12** | 0 | 4 | **1 / 1** (`19:4`) | 21 / 21 | **0 extant** |
| **Total** | **91** | **91 / 91** | **1,468** | **49 / 49** | **0** | **23** | **5 / 5** | **91 / 91** | **0 citations** |

- **Zero all-caps `LORD`** across all three tiers and all `91` verses.
- **Zero `H3069`** occurrences confirmed.
- **Zero Qumran/DSS citations** (only explicit statements at `17:1`, `18:1`, and `19:1` noting zero extant fragments).
- **Typography & Hygiene:** Zero ASCII quotes, zero stray `*`/`_`, zero single `[...]` in `OLV`/`ODV`, zero doubled adjacent words, 100% balanced curly quotes (`end_dbl=0`, `end_sng=0`), zero internal filenames or raw OSHB tags (`HV*`, `HTa`, `Sp2fs`, `AUDIT`, `glossary #`, `offset`, `OSHB`).

## 2. Key Cruces Verified

- **`17:8–24` (`2fs` vs pausal `2ms`):** Genuine `2fs` addressing the widow of Zarephath verified at `17:10` (`קְחִי־נָא`), `17:11` (`לִקְחִי־נָא`, `בְּיָדֵךְ`), `17:13` (`אַל־תִּירְאִי`, `בֹּאִי`, `עֲשִׂי`, `כִדְבָרֵךְ`, `וְהוֹצֵאתְ`, `וְלָךְ`, `וְלִבְנֵךְ`, `תַּעֲשִׂי`), `17:19` (`תְּנִי`, `בְּנֵךְ`), and `17:23` (`רְאִי`, `בְּנֵךְ`). Pausal `2ms` mis-tagged as `2fs` in digital morphology correctly rendered `2ms` and documented at `17:18` (`וָלָךְ`), `18:12` (`מֵאִתָּךְ`), and `19:20` (`לָךְ`).
- **`17:14–15`, `18:36, 42`, `19:4` (*Ketiv/Qere*):** Verified directly against `sources/morphhb/wlc/1Kgs.xml`. All primary tiers follow *Qere* and document both `Ketiv` and `Qere` in `exegetical_note`:
  - `17:14`: K `תתן` / Q `תֵּת`
  - `17:15`: K `הוא־והיא` (second element `והיא`) / Q `הִיא וָהוּא`
  - `18:36`: K `ובדבריך` / Q `וּבִדְבָרְךָ`
  - `18:42`: K `ברכו` / Q `בִּרְכָּיו`
  - `19:4`: K `אחת` / Q `אֶחָד`
- **`18:27` (Elijah’s mockery of Baal):** `שִׂיחַ` (*musing / deep in thought*), `שִׂיג` (*turning aside / relieving himself* — euphemism noted vs. Swete `χρηματίζει`), `דֶּרֶךְ` (*on a journey*), `יָשֵׁן` (*asleep*).
- **`18:36–39` (Carmel prayer & vindication):** *Turned their heart(s) back again* (`הֲסִבֹּתָ`), *fire of YHWH/Yahweh*, *YHWH—he [is] the God! / Yahweh, he is God!* Exact prayer word count corrected in `18:37` note from `37` to **`34` Hebrew lexical words (`30` maqqef-joined orthographic words)**.
- **`19:12` (`קוֹל דְּמָמָה דַקָּה`):** Clean-room original across all three tiers (zero KJV/NIV/ESV/NRSV echoes):
  - `OAV`: *a sound of a thin stillness [hush].*
  - `OLV`: *the sound of a thin hush.*
  - `ODV`: *a soft, hushed murmur.*
  - `exegetical_note` expanded to cover the full Hebrew lexical range (*hush / stillness / calm silence / whisper*) alongside Swete `φωνὴ αὔρας λεπτῆς`.

## 3. Itemized Surgical Edits Applied

### Chapter 17 (`ch_17.json` — 5 edits)
1. **`17:3` (`exegetical_note`):** Typo fix: `Reflective ethic dative` → `Reflexive ethic dative`.
2. **`17:14` (`dynamic`):** Glossary lock (`H127` `אֲדָמָה`): `upon the earth again` → `upon the ground again`.
3. **`17:15` (`dynamic`, `exegetical_note`):** Restored verb *eat* and accurate quantifier `יָמִים` in `ODV` (`there was food every day for her, for Elijah, and for her family.` → `she, Elijah, and her family had food to eat for many days.`). Removed internal reference `recorded in brief apparatus via its second element והיא` in `exegetical_note` → `with Ketiv written הוא־והיא (second element והיא; ‘he and she,’ transposed pronoun order)`.
4. **`17:18` (`exegetical_note`):** Removed internal token index (`token 6`) and wording `automated morphology mis-tags it as 2fs` → `sometimes mis-tagged as 2fs in digital morphology`.
5. **`17:20` (`dynamic`):** Removed theological softening of Hiphil `לְהָמִית`: `by letting her son die?` → `by killing her son?`.

### Chapter 18 (`ch_18.json` — 6 edits)
1. **`18:1` (`dynamic`):** Glossary lock (`H127` `אֲדָמָה`): `on the land.` → `on the ground.`.
2. **`18:5` (`dynamic`):** Tightened Hiphil `וְלוֹא נַכְרִית מֵהַבְּהֵמָה`: `so we do not have to destroy any of the livestock.` → `so we do not lose some of the livestock.`.
3. **`18:10` (`exegetical_note`):** Documented singular `3ms` verb `יִמְצָאֶכָּה` (`he could not find you`, collective/envoy, smoothed to `they` in `OLV`/`ODV`).
4. **`18:12` (`exegetical_note`):** Removed internal token index (`token 4`) and wording `automated morphology mis-tags it as 2fs` → `sometimes mis-tagged as 2fs in digital morphology`.
5. **`18:18` (`exegetical_note`):** Documented Hebrew `2mp → 2ms` number shift (`בַּעֲזָבְכֶם` → `וַתֵּלֶךְ`).
6. **`18:37` (`exegetical_note`):** Corrected factual word count of Elijah’s prayer: `only 37 Hebrew words` → `only 34 Hebrew lexical words (30 maqqef-joined orthographic words)`.

### Chapter 19 (`ch_19.json` — 4 edits)
1. **`19:12` (`exegetical_note`):** Broadened transparent lexical range for `דְּמָמָה` (`hush / stillness / calm silence / whisper` and `‘a faint, quiet hush’ or ‘a soft whisper’`).
2. **`19:18` (`dynamic`):** Aligned *weqatal* `וְהִשְׁאַרְתִּי` aspect with `וְהָיָה` (v. 17) and `OAV`/`OLV`: `Yet I have preserved` → `Yet I will preserve`.
3. **`19:20` (`exegetical_note`):** Removed internal token index (`token 21`) and wording `automated morphology mis-tags it as 2fs` → `sometimes mis-tagged as 2fs in digital morphology`.
4. **`19:21` (`analytical`, `literary`):** Removed unbracketed `wooden-` in `OAV` (`[the] wooden-equipment of the cattle` → `[the] equipment of the cattle`) and tightened `OLV` (`with the yokes of the oxen` → `with the gear of the oxen`) to avoid duplicating `yoke` from the preceding clause and reflect `כְּלִי`.

## 4. Verification Output

```text
17 ([], [])
18 ([], [])
19 ([], [])
```
All three chapters return `(0, 0)` from `export_bible.audit_ot_chapter`, with `auditor_model == ""` preserved.
