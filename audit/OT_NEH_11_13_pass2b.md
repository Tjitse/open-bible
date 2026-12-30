# Pass 2B Audit Report — Nehemiah (`NEH`) Chapters 11–13

> **Batch:** `NEH 11–13` (**FINAL batch of Nehemiah**; `114` prose verses, `1,322` WLC tokens)
> **Pass:** 2B — Literary Polish, Register Separation & Clean-Room Audit
> **Status:** **PASS** (`auditor_model` intentionally left `""` for Pass 3)
> **Modified Files:** `translations/ot/NEH/ch_11.json`, `translations/ot/NEH/ch_12.json`, `translations/ot/NEH/ch_13.json` (`30` verses / `36` tier fields polished)

---

## 1. Automated Audit & Hard Gate Verification

| Check | `ch_11` (`36` vv) | `ch_12` (`47` vv) | `ch_13` (`31` vv) | Total / Status |
|---|---:|---:|---:|---|
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| WLC tokens | `378` | `471` | `473` | **`1,322`** |
| `H3068` / `H136` exact | `0` / `0` | `0` / `0` | `0` / `0` | **`0` / `0`** (zero `YHWH`, `Yahweh`, `LORD` in primary tiers) |
| `H430` (`אֱלֹהִים`) exact | `3` | `6` | `16` | **`25`** (`ch 11`: 11, 16, 22; `ch 12`: 24, 36, 40, 43, 45, 46; `ch 13`: 1, 2, 4, 7, 9, 11, 14 [2×], 18, 22, 25, 26 [2×], 27, 29, 31) |
| `is_poetry: false` / `\n` | `36/36` / `0` | `47/47` / `0` | `31/31` / `0` | **`114/114` prose, `0` `\n`** |
| *Ketiv/Qere* (`6` vv / `7` pairs) | `1/1` (`11:17`) | `3/3` (`12:9, 14, 16`) + `1/1` (`12:46`) | `1/2` (`13:23` double Yathir) | **PASS** (all follow *Qere*; both cited) |
| `LXX-B` blank verses noted | `9/9` (`16, 20–21, 28–29, 32–35`) | `14/14` (`4–6, 9, 15–21, 38, 40–41`) | `0/0` | **`23/23` PASS** |
| Short vv (`<= 4` tokens) `[0.85, 4.20]` | `7/7` (`1.00–3.67`) | `15/15` (`1.00–1.75`) | `0/0` | **`22/22` PASS** |
| `OLV`/`ODV` `shall` / `behold` / contractions / `[...]` | `0` | `0` | **`0`** (`13:25, 27` `shall` fixed!) | **PASS** |
| Straight ASCII quotes / `*` / `_` / doubled EN words | `0` | `0` | `0` | **PASS** |
| Balanced curly quotes (`“ ”`, `‘ ’`) | `0` errors | `0` errors | `0` errors (`13:17–18, 25–27` balanced) | **PASS** |
| Qumran / DSS / forged fragment mentions | `0` | `0` | `0` | **PASS** |
| Internal filenames / OSHB tags / meta (`WLC`, `OAV`/`OLV`/`ODV`, `locked`, `Overrides`, `primary tiers`) | `0` | `0` | `0` | **PASS** |
| `auditor_model` | `""` | `""` | `""` | **Unstamped for Pass 3** |

*(Notes on `ch_13` apparatus: `Yahweh` appears only inside comparative references to Deut 23:4 at `13:1` and 2 Sam 12:24–25 [Jedidiah] at `13:26`—zero occurrences in translation tiers. Substring regex false positives `H1368` at `11:14` and `H4307` at `12:39` were confirmed distinct from `H136` and `H430`.)*

---

## 2. Preserved Pass 2A Locks

- **`11:5` `OLV`:** *son of the Shilonite* — preserved verbatim.
- **`12:24`:** *Davidic mandate* — preserved in apparatus.
- **`12:27`:** *harps* (`נֶבֶל II`) — preserved across all 3 tiers.
- **`12:37`:** *Fountain Gate* — preserved across all 3 tiers.
- **`13:14, 22, 29, 31`:** *Remember me / Remember them, O my God!* refrains — preserved across all 3 tiers.
- **`13:18`:** `יָסַף` (*add / increase*) — sharpened in `OLV` (*adding fierce wrath*).
- **`13:24`:** *Ashdodite* / *Judahite* — preserved in `OAV` and unpacked in apparatus; natural idiomatic phrasing in `OLV`/`ODV`.
- **Zero DSS/Qumran citations** across all `114` verses.

---

## 3. Itemized Surgical Edits (`30` Verses / `36` Tier Fields)

### `ch_11.json` (`6` verses / `7` tier fields)

| Ref | Tier | Key Change | Reason |
|---|---|---|---|
| `11:2` | `OLV` | *willingly offered themselves to live* → *freely offered to dwell* | Breaks NIV echo; dignified cadence |
| `11:2` | `ODV` | *volunteered willingly to live* → *stepped forward willingly to live* | Eliminates *volunteered willingly* tautology |
| `11:17` | `ODV` | *who directed the choir in beginning the thanksgiving in prayer* → *who led the opening song of thanksgiving in prayer* | Smoother contemporary prose |
| `11:20` | `OLV` | *were in all the towns of Judah* → *dwelt throughout the towns of Judah* | Richer literary flow |
| `11:23` | `OLV` | *a fixed regulation for the singers as each day required* → *a standing provision for the singers for each day’s need* | Breaks ESV/NIV/NRSV echo |
| `11:24` | `OLV` | *was at the king’s side in all matters concerning the people* → *stood at the king’s hand for every matter concerning the people* | Breaks NIV/ESV echo; honors `לְיַד הַמֶּלֶךְ` |
| `11:30` | `OLV` | *all the way to the Valley of Hinnom* → *to the Valley of Hinnom* | Removes colloquialism in `OLV` |

### `ch_12.json` (`9` verses / `10` tier fields)

| Ref | Tier | Key Change | Reason |
|---|---|---|---|
| `12:22` | `OLV` | *As for the Levites … they were recorded* → *The Levites … were recorded* | Tighter literary syntax |
| `12:27` | `OLV` | *celebrate the dedication with gladness, with thanksgivings and with singing, with cymbals, harps, and lyres* → *observe the dedication with gladness—with thanksgivings and song, accompanied by cymbals, harps, and lyres* | Removes 4× *with*; breaks ESV/NRSV echo; locks *harps* |
| `12:27` | `ODV` | *celebrate the dedication joyfully with songs of thanksgiving and with the music of cymbals, harps, and lyres* → *When the time came to dedicate the wall of Jerusalem, the Levites were brought in from every town where they lived so they could mark the occasion with joyful celebration—singing thanksgivings and playing cymbals, harps, and lyres* | Breaks verbatim NIV echo; locks *harps* |
| `12:28` | `OLV` | *surrounding region around Jerusalem* → *countryside around Jerusalem* | Eliminates *surrounding … around* pleonasm |
| `12:31` | `ODV` | *led the leaders … marching … top of the wall* → *brought the leaders … positioned two large choirs to march in a procession of thanksgiving. One choir moved to the right along the wall* | Eliminates *led the leaders* & repeated *top of the wall* |
| `12:37` | `ODV` | *continued straight ahead … and continuing on* → *headed straight up … along the wall’s ascent … and on to the Water Gate to the east* | Eliminates *continued/continuing* echo; locks *Fountain Gate* |
| `12:38` | `OLV` | *following it upon the wall* → *following it along the wall* | More natural literary idiom |
| `12:42` | `ODV` | *sang out loudly* → *lifted their voices in a resounding chorus* | Vivid Hiphil `וַיַּשְׁמִיעוּ`; avoids *sang loudly* echo |
| `12:43` | `ODV` | *offered great sacrifices and rejoiced, because God had given them great joy … sound of rejoicing in Jerusalem could be heard far away* → *presented great sacrifices and celebrated exuberantly, because God had filled them with deep joy. Even the women and children joined the celebration, and Jerusalem’s gladness could be heard from far away* | Breaks NIV/ESV verbatim echoes |
| `12:44` | `ODV` | *storerooms for the contributions, firstfruits, and tithes* → *storerooms for the **treasuries**, contributions, firstfruits, and tithes* | **Fidelity fix:** restores omitted `לָאוֹצָרוֹת` |

### `ch_13.json` (`15` verses / `19` tier fields)

| Ref | Tier | Key Change | Reason |
|---|---|---|---|
| `13:4` | `OLV` | *closely allied with Tobiah* → *closely connected to Tobiah* | Breaks NIV echo |
| `13:5` | `ODV` | *converted a large room … had previously been stored, which were prescribed by law* → *set up a large room … formerly used to store … mandated* | Cleaner syntax, closer to `וַיַּעַשׂ` |
| `13:6` | `OLV` | *asked leave of the king* → *requested leave from the king* | Less archaic, crisper |
| `13:11` | `OLV` | *confronted the officials and said* → *called the officials to account and asked* | Breaks ESV/NIV echo; sharpens legal `רִיב` |
| `13:11` | `ODV` | *called the Levites back together and restored them to their posts* → *gathered the Levites together and put them back at their posts* | Eliminates double *back* & ESV echo |
| `13:14` | `OLV` | *my loyal deeds that I have done* → *the loyal deeds I have done* | Tighter cadence; locks refrain |
| `13:14` | `ODV` | *do not blot out the faithful deeds* → *do not erase the faithful deeds* | Breaks NIV *blot out* echo; locks refrain |
| `13:15` | `OLV` | *every kind of load* → *every kind of burden* | Mirrors `מַשָּׂא` distinctly from *loading* |
| `13:17` | `OLV` | *confronted the nobles of Judah* → *called the nobles of Judah to account* | Consistent `רִיב` rendering with `13:11` |
| `13:18` | `OLV` | *bringing even more fierce wrath* → *adding fierce wrath* | Sharper rendering of locked root `יָסַף` |
| `13:19` | `OLV` | *When the shadows began to fall … I ordered that the doors be shut and gave command that they should not be opened until after the Sabbath* → *As shadows deepened across the gates of Jerusalem before the Sabbath, I ordered the doors shut and commanded that they remain closed until the Sabbath was over* | Breaks ESV/NIV phrasing; vivid literary cadence |
| `13:19` | `ODV` | *When evening shadows began to fall on the gates of Jerusalem* → *As twilight darkened the gates of Jerusalem … keep them closed until the Sabbath had ended* | Breaks NIV verbatim echo |
| `13:20` | `OLV` | *Once or twice the merchants and sellers of all kinds of wares spent the night* → *Once or twice, traders and sellers of every kind of merchandise lodged* | Breaks ESV/NIV echo |
| `13:21` | `ODV` | *I will arrest you by force!* → *I will use force against you!* | Avoids anachronistic modern policing term |
| `13:22` | `OLV` | *Remember this also in my favor, O my God, and spare me according to the greatness of your steadfast love!* → *Remember me for this as well, O my God, and have mercy on me according to the abundance of your steadfast love!* | Breaks verbatim ESV echo; honors `רֹב`; locks refrain |
| `13:22` | `ODV` | *according to the greatness of your unfailing love* → *in the richness of your unfailing love* | Breaks NIV/ESV echo; locks refrain |
| `13:25` | `OLV` | *confronted them and called down curses … “You **shall** not give* → *challenged them and pronounced curses … “You **will** not give* | **Mandatory `shall` → `will` fix** + breaks echo |
| `13:27` | `OLV` | ***Shall** we then listen to you* → ***Will** we then listen to you* | **Mandatory `shall` → `will` fix** |
| `13:28` | `OLV` | *chased him away from me* → *drove him away from me* | Dignified literary rendering of Hiphil `בָּרַח` |
