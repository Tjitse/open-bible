# OT Batch H13 ODV Polish Audit — 1 Kings 15–22

- **Scope:** `dynamic` (`ODV`) field only in `json/ot/1KI/ch_15.json`–`ch_22.json` (8 chapters, 285 verses, 0 poetry verses)
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\1KI\ch_15.json`–`ch_22.json`
- **Total Verses Edited:** 243 / 285 (final pass totals across initial + surgical refinement passes)

## Section 1: Before / After Non-`dynamic` SHA-256

Computed over all non-`dynamic` fields across `1KI` chapters 15–22 (UTF-8 canonical JSON with `sort_keys=True`, stripping only top-level `dynamic` on each verse object):

| State | SHA-256 |
|---|---|
| **Before** | `144c8c514784d7be7d97158914abe3b2c191caffe3e84868a6e4a1a96ebb9602` |
| **After** | `144c8c514784d7be7d97158914abe3b2c191caffe3e84868a6e4a1a96ebb9602` |
| **Match** | **100% IDENTICAL (`True`)** |

## Section 2: Per-Chapter Quantitative Metrics

| Ch | Verses | OLV w | ODV before | ODV after | Δ (after−before) | Δ vs OLV | `;` (b→a) | `—` (b→a) | `≥32w` (b→a) | Ratio min–max | `Yahweh` / H3068+H3069 | `errs/warns` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 15 | 34 | 908 | 885 | 815 | −70 | −93 | 0 → 0 | 6 → 0 | 2 → 0 | 0.90–2.43 | 11 / 11 | 0 / 0 |
| 16 | 34 | 968 | 938 | 820 | −118 | −148 | 0 → 0 | 5 → 0 | 7 → 0 | 1.06–2.45 | 11 / 11 | 0 / 0 |
| 17 | 24 | 639 | 634 | 542 | −92 | −97 | 1 → 0 | 3 → 0 | 3 → 0 | 1.11–2.04 | 14 / 14 | 0 / 0 |
| 18 | 46 | 1,333 | 1,358 | 1,038 | −320 | −295 | 2 → 0 | 3 → 0 | 7 → 0 | 1.00–1.94 | 23 / 23 | 0 / 0 |
| 19 | 21 | 689 | 697 | 560 | −137 | −129 | 0 → 0 | 1 → 0 | 2 → 0 | 1.06–2.18 | 12 / 12 | 0 / 0 |
| 20 | 43 | 1,357 | 1,353 | 998 | −355 | −359 | 1 → 0 | 4 → 0 | 10 → 0 | 0.92–2.00 | 9 / 9 | 0 / 0 |
| 21 | 29 | 858 | 815 | 627 | −188 | −231 | 0 → 0 | 3 → 0 | 7 → 0 | 0.94–2.40 | 9 / 9 | 0 / 0 |
| 22 | 54 | 1,432 | 1,375 | 1,071 | −304 | −361 | 2 → 0 | 3 → 0 | 5 → 0 | 0.96–2.40 | 23 / 23 | 0 / 0 |
| **Total** | **285** | **8,184** | **8,055** | **6,471** | **−1,584 (−19.7%)** | **−1,713 (−20.9%)** | **6 → 0** | **28 → 0** | **43 → 0** | **0.90–2.45** | **112 / 112** | **0 / 0** |

*Note on `≥32w`: sentence count uses `(?<=[.!?])[’”]*\s+` so nested closing quotes (`?’`, `.”`) properly terminate sentences.*

## Section 3: Notable Before / After Samples

- **1 Kings 15:5** (removed `—`, split 32w sentence, kept `H3068` = 1)
  - *Before:* `because David had done what was right in the sight of Yahweh and never turned away from anything he commanded him throughout his entire life—except in the matter of Uriah the Hittite.`
  - *After:* `David had done what was right in Yahweh’s sight. Throughout his life he never turned away from anything he commanded him, except in the matter of Uriah the Hittite.`
- **1 Kings 16:7** (dropped `Moreover,`, removed `—`, split 57w sentence, preserved both `Yahweh` tokens)
  - *Before:* `Moreover, the word of Yahweh had come through the prophet Jehu son of Hanani against Baasha and his household—both because of all the evil Baasha did in the sight of Yahweh, provoking him to anger by the idols his hands made and becoming just like the house of Jeroboam, and also because he had slaughtered Jeroboam’s family.`
  - *After:* `The word of Yahweh had also come through the prophet Jehu son of Hanani against Baasha and his house. This was for all the evil Baasha did in Yahweh’s sight, provoking him with the idols his hands made and becoming like Jeroboam’s house, and because he slaughtered that house.`
- **1 Kings 17:22** (eliminated `;`, tightened)
  - *Before:* `Yahweh answered Elijah’s cry; the boy’s life returned to him, and he came back to life.`
  - *After:* `Yahweh heard Elijah’s cry. The boy’s life returned, and he lived again.`
- **1 Kings 18:21 & 18:26** (restored Hebrew `פָּסַח` wordplay `limp` / `limped`, eliminated `;`)
  - *Before (18:21):* `Elijah stepped forward before all the people and challenged them: “How long will you keep hopping back and forth between two sides? If Yahweh is God, follow him; if Baal is God, follow him!” But the people did not say a single word in reply.`
  - *After (18:21):* `Elijah stepped before the people and asked, “How long will you limp between two sides? If Yahweh is God, follow him. If Baal is God, follow him.” The people said not a word.`
  - *After (18:26):* `They took the bull, prepared it, and called on Baal’s name from morning until noon. “O Baal, answer us!” they shouted. There was no sound, no answer. They limped wildly around the altar they built.`
- **1 Kings 18:27** (kept Elijah’s taunt vivid and unsoftened, added natural dialogue contractions)
  - *Before:* `At noon Elijah began taunting them. “Shout louder!” he said. “Surely he is a god! Maybe he is lost in thought, or off relieving himself, or away on a trip. Perhaps he is asleep and needs to be woken up!”`
  - *After:* `At noon Elijah mocked them. “Shout louder! Surely he’s a god! Maybe he’s lost in thought, or relieving himself, or away on a trip. Maybe he’s asleep and needs waking up!”`
- **1 Kings 18:46** (removed `;`, tightened `outran Ahab` matching Hebrew `לִפְנֵי אַחְאָב`)
  - *Before:* `Then the power of Yahweh came upon Elijah; tucking his cloak into his belt, he ran ahead of Ahab’s chariot all the way to the entrance of Jezreel.`
  - *After:* `The power of Yahweh came on Elijah. Tucking his cloak into his belt, he outran Ahab all the way to Jezreel’s entrance.`
- **1 Kings 19:12** (preserved `קוֹל דְּמָמָה דַקָּה` as *sound of a low whisper*)
  - *Before:* `After the earthquake came a fire, yet Yahweh was not in the fire either. And after the fire came a soft, hushed murmur.`
  - *After:* `After the earthquake came a fire, but Yahweh was not in the fire. After the fire came the sound of a low whisper.`
- **1 Kings 19:18** (removed `—`, aligned with `ROM 11:4` and Hebrew `לוֹ` = `him`)
  - *Before:* `Yet I will preserve seven thousand people in Israel—every knee that has not bowed down to Baal, and every mouth that has not kissed his image.”`
  - *After:* `Yet I will preserve seven thousand in Israel, every knee that has not bowed to Baal, and every mouth that has not kissed him.”`
- **1 Kings 20:30** (preserved `חֶדֶר בְּחֶדֶר` echo with `22:25`)
  - *Before:* `The remaining soldiers fled into the city of Aphek, where the city wall collapsed on 27,000 of the survivors. Ben-hadad also fled into the city and went hiding from room to room until he reached an inner chamber.`
  - *After:* `The survivors fled into Aphek, where the wall collapsed on 27,000 of them. Ben-hadad fled into the city and ran from room to room to hide.`
- **1 Kings 20:42** (split 40w sentence, used glossary-aligned `devoted to destruction`)
  - *Before:* `Then the prophet declared to him, “This is what Yahweh says: ‘Because you let slip from your grasp the man I had marked for complete destruction, it will be your life for his life, and your people for his people.’”`
  - *After:* `He told the king, “This is what Yahweh says: ‘You let slip the man I devoted to destruction. Now it will be your life for his life, and your people for his people.’”`
- **1 Kings 21:19** (kept indictment punchy, preserved `גַּם־אָתָּה`, `Yahweh` = 2)
  - *Before:* `Tell him, ‘This is what Yahweh says: Have you murdered a man and seized his property as well?’ Then tell him, ‘This is what Yahweh says: In the very place where dogs licked up Naboth’s blood, dogs will lick up your own blood!’”`
  - *After:* `Tell him, ‘This is what Yahweh says: Have you murdered and also taken possession?’ Then say, ‘This is what Yahweh says: Where dogs licked up Naboth’s blood, dogs will lick up your blood too!’”`
- **1 Kings 21:23** (fixed nested single quotes inside Elijah’s continuing outer speech)
  - *Before:* `And Yahweh has also pronounced judgment on Jezebel: ‘The dogs will devour Jezebel by the wall of Jezreel.’`
  - *After:* `Yahweh also spoke against Jezebel: ‘Dogs will devour Jezebel by the wall of Jezreel.’`
- **1 Kings 22:19** (dropped `Therefore,`, preserved heavenly council `host` and both `Yahweh` tokens)
  - *Before:* `Micaiah continued, “Therefore, hear the word of Yahweh: I saw Yahweh seated on his throne, with the entire host of heaven standing around him on his right and on his left.`
  - *After:* `Micaiah continued, “Hear the word of Yahweh! I saw Yahweh seated on his throne, with all heaven’s host standing beside him on his right and left.`
- **1 Kings 22:34** (tightened, kept `at random` and `joints of his armor`)
  - *Before:* `However, a soldier drew his bow at random and struck the king of Israel right between the joints of his armor. Ahab told his chariot driver, “Turn around and get me out of the fighting, because I have been badly wounded!”`
  - *After:* `A soldier drew his bow at random and struck Israel’s king between the joints of his armor. Ahab told his driver, “Turn around and get me out! I’m badly wounded!”`

## Section 4: Verifier & Gate Results

- **`export_bible.audit_ot_chapter("1KI", ch, src, tr)`:** `errs=[]`, `warns=[]` on **all 8 chapters** (15–22).
- **`verify_historical.py 1KI` (full book, 22 ch, 817 vv):** `Status: PERFECT (0 errors, 0 warnings)` — `auditor_model: 22/22`, `H3068=255, H3069=2 | OAV YHWH=257, OLV Yahweh=257, ODV Yahweh=257`, `Poetry: 3/3`, `Sheol: 2/2`, `K/Q noted: 44/44 (45 pairs)`.
- **Divine Name Lock (Batch H13):** `112 / 112` exact per-verse match (`H3068 + H3069 = ODV Yahweh` with 0 collapses, 0 diffs). All-caps `LORD`: **0**.
- **Archaic `shall`:** **0** (`\bshall\b` = 0 across ch 15–22).
- **Contractions:** Verified manually line-by-line — **0** contractions in narrative prose, prayers, divine speeches, prophetic oracles, covenant formulas, or poetry (0 poetry vv in ch 15–22); natural `’` contractions appear **only** inside conversational human dialogue (`“ ... ”`). Note: `20:36` (prophetic judgment sentence) intentionally kept uncontracted (`did not`).
- **Typography & Encoding:**
  - `;` = **0** | `—` = **0** | Sentences `≥32w` = **0**
  - ASCII quotes (`'`/`"`) = **0** | Single brackets `[...]` = **0** | Markdown (`*`/`_`) = **0** | Unicode NFC = **100% clean**
  - Exact curly quote balance per chapter:
    - ch 15: `“=1 ”=1 | ‘=0 ’=0`
    - ch 16: `“=2 ”=2 | ‘=0 ’=0`
    - ch 17: `“=14 ”=14 | ‘=1 ’=1`
    - ch 18: `“=34 ”=34 | ‘=5 ’=5`
    - ch 19: `“=14 ”=14 | ‘=0 ’=0`
    - ch 20: `“=35 ”=35 | ‘=10 ’=10`
    - ch 21: `“=15 ”=15 | ‘=5 ’=5`
    - ch 22: `“=33 ”=33 | ‘=9 ’=9`
- **OT Ratio Band:** Strictly **`0.90–2.45`** (well inside `[0.85, 4.20]`, 0 floor warnings).
- **Poetry Parity:** 0 `is_poetry: true` verses in 1KI 15–22; 0 unexpected `\n` line breaks.
- **Formatting:** All 8 JSON files saved UTF-8 with `json.dump(..., ensure_ascii=False, indent=2)` + trailing newline.
- **Editorial Note on Numerals:** Spelled out `four hundred and fifty` / `four hundred` in `18:19`, `18:22`, and `22:6` to match `1KI 1–14` and `19:18` (`seven thousand`); preserved pre-existing numerals in `20:15, 29, 30` (`232`, `7,000`, `100,000`, `27,000`).
- **Editorial Note on Openers:** Only two `For ` chapter-initial words remain (`20:29` `For seven days...`, `22:1` `For three years...`), both temporal prepositions rather than stiff causal conjunctions.

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 1KI 18:21 | `How long will you limp between two sides?` | `עַד־מָתַי אַתֶּם פֹּסְחִים עַל־שְׁתֵּי הַסְּעִפִּים` | `How long will you waver between two opinions?` | `limp` preserves the biting verb-root echo with Baal’s priests in v. 26 (`וַיְפַסְּחוּ`) and the spatial `forked branches / crutches` image of `סְּעִפִּים`. |
| 1KI 18:27 | `or relieving himself` | `וְכִי־שִׂיג לוֹ` | `or busy / conducting business` (LXX `χρηματίζει`) | Hapax `שִׂיג` is widely read as a sarcastic euphemism for withdrawing to relieve oneself; LXX softens it to `conducting business`. |
| 1KI 19:12 | `the sound of a low whisper` | `קוֹל דְּמָמָה דַקָּה` | `the sound of utter stillness` / `a thin, delicate breeze` (LXX) | Celebrated crux spanning silence, hush, whisper, and gentle breeze; `low whisper` preserves `קוֹל` (`sound`) and sets up the spoken voice of v. 13. |
| 1KI 20:34 | `set up markets in Damascus` | `וְחוּצוֹת תָּשִׂים לְךָ בְדַמֶּשֶׂק` | `establish trade quarters / streets in Damascus` | Plural `חוּצוֹת` (literally `streets / outside quarters`) denotes extraterritorial commercial bazaars. |
| 1KI 21:23 | `by the wall of Jezreel` | `בְּחֵל יִזְרְעֶאל` | `within the rampart / outer wall of Jezreel` | `חֵל` denotes a fortified fore-wall/rampart, echoing phonetically with `חֵלֶק יִזְרְעֶאל` (`plot of Jezreel`) in 2 Kgs 9:10, 36. |
| 1KI 22:38 | `where the prostitutes bathed` | `וְהַזֹּנוֹת רָחָצוּ` | `and they washed the weapons/armor` (Targum / H2185) | MT vocalization and Swete LXX read `the prostitutes bathed`; Targum and medieval commentators construe `הַזֹּנוֹת` as weapons. |

## Note-vs.-ODV Flags

None. (During final review, `1KI 20:28` was aligned back to `a god of the hills and not a god of the valleys` to match the wording quoted in its `exegetical_note`.)
