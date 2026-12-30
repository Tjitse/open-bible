# Pass 2B Audit Report — 2 Chronicles (`2CH`) Chapters 17–20

- **Scope:** `2CH 17–20` (`101` prose verses, `1,559` Hebrew tokens)
- **Files polished:** `translations/ot/2CH/ch_17.json` (`19` vv), `ch_18.json` (`34` vv), `ch_19.json` (`11` vv), `ch_20.json` (`37` vv)
- **`auditor_model`:** Intentionally left `""` on all 4 chapters for Pass 3
- **Result:** **PASS** — `35` surgical edits applied across `34` verses; `0` hard issues remaining; `export_bible.audit_ot_chapter` returns `([], [])` on all 4 chapters.

---

## 1. Quantitative & Lock Verification Summary

| Chapter | Verses | Tokens | `H3068` (`OAV`/`OLV`/`ODV`) | `H430` | `H136` | `LORD` | `is_poetry` / `\n` | `OLV` `behold` | `OLV`/`ODV` `shall` | `OLV`/`ODV` Contr. / `[...]` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **17** | 19 | 239 | `6` / `6` / `6` | 1 | 0 | 0 | `0` / `0` | 0 | 0 / 0 | 0 / 0 | `([], [])` | `""` |
| **18** | 34 | 558 | `18` / `18` / `18` | 3 | 0 | 0 | `0` / `0` | 0 | 0 / 0 | 0 / 0 | `([], [])` | `""` |
| **19** | 11 | 182 | `11` / `11` / `11` | 3 | 0 | 0 | `0` / `0` | 0 | 0 / 0 | 0 / 0 | `([], [])` | `""` |
| **20** | 37 | 580 | `23` / `23` / `23` | 10 | 0 | 0 | `0` / `0` | 0 | 0 / 0 | 0 / 0 | `([], [])` | `""` |
| **Total** | **101** | **1,559** | **`58` / `58` / `58`** | **17** | **0** | **0** | **`0` / `0`** | **0** | **0 / 0** | **0 / 0** | **All `([], [])`** | **All `""`** |

### Pass 2A Locks Verified Intact
- **Divine names:** `H3068` (`YHWH` in `OAV`, `Yahweh` in `OLV`/`ODV`, `0` `LORD`); `H430` `1 / 3 / 3 / 10`; `H136` `0`.
- **Prose lock:** `101/101` verses strictly `is_poetry: false`, `0` `\n` (incl. `20:6–12, 15–17, 20, 21`).
- **Masoretic *Ketiv/Qere* (`3/3`):** `17:8` (*Shemiramoth*), `18:8` (*Micaiah*), `18:33` (*your hand*) — all follow *Qere* with both *Ketiv* and *Qere* cited in notes.
- **False `Sp2fs` (`2/2`):** `18:23` (`אֹתָךְ`), `19:3` (`עִמָּךְ`) — masculine singular in all tiers and notes.
- **Lexical & apparatus locks:** `17:11` *rams*; `18:13` *lives*; `19:8` `ODV` *wayyiqtol* sequence (*Then they returned to Jerusalem.*); `20:1` *Meunites* LXX & `אחריכן` division note; `20:16, 20, 24` *wilderness*; `20:20` `אָמַן` wordplay + note; `20:21` *holy splendor* + `H2617` prose refrain (*steadfast-love* / *steadfast love* / *unfailing love*, matching `glossary_historical.json`); `20:28` *harps*; `20:35` `ואחריכן` division note; Pass 2A note fixes at `17:3; 18:3, 14, 23` intact.
- **Typography & public note hygiene:** Curly quotes only (`“ ” ‘ ’`), `0` straight ASCII quotes, `100%` balanced double/single quotes across all tiers and notes (incl. multi-verse speeches `18:18–22, 25–26; 19:2–3, 6–7, 9–11; 20:6–12, 15–17`), `0` stray `*`/`_`, `0` doubled words, `0` Qumran/DSS citations, `0` internal filenames or meta-language.

---

## 2. Itemized Pass 2B Surgical Edits (`35` Edits / `34` Verses)

### Chapter 17 (`3` edits)
| Ref | Tier | Change | Rationale |
|---|---|---|---|
| `17:11` | `ODV` | `herds of seven thousand seven hundred rams` → `flocks of seven thousand seven hundred rams` | Natural English collocation (*flocks* for rams/goats, not *herds*). |
| `17:14` | `OLV` | `ancestral houses: Of Judah, the commanders of thousands:` → `ancestral houses—of Judah, the commanders of thousands:` | Eliminates awkward double colon while keeping roster parallelism with `17:17`. |
| `17:16` | `OLV` | `Amasiah the son of Zichri` → `Amasiah son of Zichri` | Consistent patronymic style across `2CH 17–20`. |

### Chapter 18 (`12` edits)
| Ref | Tier | Change | Rationale |
|---|---|---|---|
| `18:5` | `OLV` | `“Shall we go ... or shall I refrain?”` → `“Should we go ... or should I refrain?”` | Pass 2B zero-`shall` rule (2 tokens; deliberative question). |
| `18:7` | `OLV` | `yet one man by whom ... Micaiah the son of Imlah; ... always evil.” And Jehoshaphat said, “Let not the king say so.”` → `still one man through whom ... —Micaiah son of Imlah— ... only evil.” Jehoshaphat replied, “May the king not say such a thing.”` | Clean-room freshness vs. ESV/RSV `Let not the king say so.`; patronymic consistency. |
| `18:8` | `OLV` | `“Bring quickly Micaiah the son of Imlah.”` → `“Bring Micaiah son of Imlah quickly.”` | Natural literary word order; patronymic consistency. |
| `18:10` | `OLV` | `‘With these you shall gore` → `‘With these you will gore` | Pass 2B zero-`shall` rule. |
| `18:12` | `OLV` | `“Behold, the words of the prophets with one accord ... like the word of one of them,` → `“See now, the prophets speak with one voice ... like one of theirs,` | Pass 2B zero-`behold` rule; fresh phrasing mirroring MT `כְּאַחַד מֵהֶם`. |
| `18:14` | `OLV` | `“Micaiah, shall we go ... or shall I refrain?”` → `“Micaiah, should we go ... or should I refrain?”` | Pass 2B zero-`shall` rule (2 tokens; deliberative question). |
| `18:19` | `OLV` | `And one said one thing, and another said another.` → `One proposed this course, and another proposed that.` | Clean-room freshness vs. ESV/NRSV verbatim phrasing in Micaiah’s council vision. |
| `18:21` | `OLV` | `and you shall succeed;` → `and you will prevail;` | Pass 2B zero-`shall` rule; sharper match for Qal `תּוּכָל`. |
| `18:22` | `OLV` | `So now, behold, Yahweh has placed ... has spoken disaster` → `So now, see for yourself: Yahweh has placed ... has decreed disaster` | Pass 2B zero-`behold` rule; dignified judicial cadence. |
| `18:23` | `OLV` | `Zedekiah the son of Chenaanah came near` → `Zedekiah son of Chenaanah stepped forward` | Patronymic consistency with `18:10`; livelier verb. |
| `18:24` | `OLV` | `“Behold, you shall see on that day when you go into an inner chamber to hide yourself.”` → `“You will see for yourself on the day you flee into an inner chamber to hide.”` | Pass 2B zero-`behold` and zero-`shall` rules; tighter cadence. |
| `18:33` | `ODV` | `for I have been wounded.”` → `for I have been badly wounded.”` | Faithfully captures Hophal `הָחֳלֵיתִי` (*severely wounded*). |

### Chapter 19 (`8` edits)
| Ref | Tier | Change | Rationale |
|---|---|---|---|
| `19:2` | `OLV` | `But Jehu the son of Hanani` → `But Jehu son of Hanani` | Patronymic consistency. |
| `19:3` | `OLV` | `for you destroyed the Asherah poles out of the land` → `for you swept away the Asherah poles from the land` | Natural literary idiom matching `בִעַרְתָּ` (*purge/sweep away*); distinct from ESV. |
| `19:4` | `OLV` | `Jehoshaphat lived at Jerusalem;` → `Jehoshaphat lived in Jerusalem;` | Idiomatic English preposition. |
| `19:8` | `OLV` | `Moreover, in Jerusalem Jehoshaphat appointed certain Levites and priests and heads of ancestral houses of Israel to give judgment for Yahweh and to decide disputed cases.` → `In Jerusalem as well, Jehoshaphat appointed Levites, priests, and heads of ancestral houses of Israel to administer the justice of Yahweh and settle disputed cases.` | Clean-room freshness vs. ESV phrasing; keeps `And they returned to Jerusalem.` intact. |
| `19:9` | `OLV` | `“Thus you shall do in the fear of Yahweh,` → `“Thus you are to act: in the fear of Yahweh,` | Pass 2B zero-`shall` rule; cohesive royal mandate cadence. |
| `19:10` | `OLV` | `you shall warn them so that they do not incur guilt against Yahweh and wrath come` → `you are to warn them so that they do not incur guilt before Yahweh and wrath fall` | Pass 2B zero-`shall` rule; sharper collocation (*incur guilt before / wrath fall*). |
| `19:10` | `ODV` | `guilty before Yahweh, otherwise wrath will fall` → `guilty before Yahweh; otherwise, wrath will fall` | Fixes comma splice. |
| `19:11` | `OLV` | `And behold, Amariah the chief priest` → `Now take note: Amariah the chief priest` | Pass 2B zero-`behold` rule; dignified judicial charge. |

### Chapter 20 (`12` edits)
| Ref | Tier | Change | Rationale |
|---|---|---|---|
| `20:2` | `OLV` | `is coming against you ...; and behold, they are in Hazazon-tamar”` → `is advancing against you ...; even now they are in Hazazon-tamar”` | Pass 2B zero-`behold` rule; conveys immediacy of `הִנָּם`. |
| `20:10` | `OLV` | `And now behold the people of Ammon,` → `And now look upon the people of Ammon,` | Pass 2B zero-`behold` rule; flows smoothly into `20:11`. |
| `20:11` | `OLV` | `behold how they repay us` → `see how they repay us` | Pass 2B zero-`behold` rule; preserves `יְרֻשָּׁתְךָ ... הוֹרַשְׁתָּנוּ` wordplay. |
| `20:14` | `OLV` | `Jahaziel the son of Zechariah,` → `Jahaziel son of Zechariah,` | Patronymic consistency within the pedigree chain. |
| `20:15` | `ODV` | `This is what Yahweh says to you: ‘Do not be afraid or discouraged because of this vast army, for the battle is not yours, but God’s.` → `This is what Yahweh tells you: ‘Do not be afraid or lose heart at this immense force, for the battle belongs not to you, but to God.` | Clean-room freshness vs. NIV’s iconic wording in Jahaziel’s oracle. |
| `20:16` | `OLV` | `Behold, they will come up by the ascent of Ziz. You will find them` → `They will be coming up by the ascent of Ziz, and you will find them` | Pass 2B zero-`behold` rule; preserves `wilderness` lock. |
| `20:17` | `ODV` | `Do not be afraid or discouraged.` → `Do not be afraid or lose heart.` | Clean-room freshness and internal echo with `20:15`. |
| `20:20` | `OLV` | `Put your faith in Yahweh your God, and you will stand firm; trust his prophets,` → `Have faith in Yahweh your God, and you will stand firm; have faith in his prophets,` | Preserves the repeated `הַאֲמִינוּ ... הַאֲמִינוּ` (`אָמַן`) parallelism while staying distinct from `OAV` (*Believe*) and `ODV` (*Trust*). |
| `20:24` | `OLV` | `and behold, there were dead bodies lying on the ground;` → `and there were dead bodies fallen on the ground;` | Pass 2B zero-`behold` rule; mirrors `נֹפְלִים` and preserves `wilderness` lock. |
| `20:29` | `OLV` | `And the fear of God came on all the kingdoms of the countries` → `And the dread of God fell upon all the kingdoms of the lands` | Restores exact `פַּחַד` / *lands* inclusio with `17:10`. |
| `20:31` | `OLV` | `Azubah the daughter of Shilhi.` → `Azubah daughter of Shilhi.` | Patronymic consistency. |
| `20:34` | `OLV` | `Jehu the son of Hanani,` → `Jehu son of Hanani,` | Patronymic consistency with `19:2`. |

---

## 3. Clean-Room & Register Assessment
- **3-tier separation:** `OAV` maintains tight formal/analytical mirroring (hyphenated glosses, bracketed supplied words, `YHWH`), `OLV` carries dignified literary rhythm free of archaisms (`0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`), and `ODV` delivers vivid, contemporary narrative prose (`0` `shall`, `0` contractions, `0` single `[...]`, Hebraisms smoothed naturally).
- **Signature passages verified fresh:** Micaiah’s vision (`18:18–22`), Jehoshaphat’s prayer (`20:6–12`), Jahaziel’s oracle (`20:15–17`), `אָמַן` wordplay (`20:20`), and the prose liturgical refrain (`20:21`).
- **Ready for Pass 3** (final verification and `auditor_model` stamping).
