# OT Batch H20 — `ODV` (`dynamic`) Polish Audit: 2 Chronicles 13–24

- **Scope:** `json/ot/2CH/ch_13.json` through `ch_24.json` (`12` chapters, `251` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\2CH\ch_13.json`–`ch_24.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_13.json`–`ch_24.json`:

| State | SHA-256 |
|---|---|
| **Before** | `e05ef36c9eafdfb450ee301fca3cb2cde0fba1a167512ee86279fa02264b403e` |
| **After** | `e05ef36c9eafdfb450ee301fca3cb2cde0fba1a167512ee86279fa02264b403e` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 13 | 23 | 618 | 629 | 531 | -14.1% | -15.6% | 0 → 0 | 2 → 0 | 2 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 14 | 14 | 398 | 398 | 339 | -14.8% | -14.8% | 2 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.15–2.38 | 0 / 0 |
| 15 | 19 | 499 | 496 | 403 | -19.2% | -18.8% | 0 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 1.08–2.00 | 0 / 0 |
| 16 | 14 | 454 | 440 | 368 | -18.9% | -16.4% | 0 → 0 | 0 → 0 | 2 → 0 | 0 | 0 | 1.04–1.79 | 0 / 0 |
| 17 | 19 | 405 | 399 | 332 | -18.0% | -16.8% | 3 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.05–1.86 | 0 / 0 |
| 18 | 34 | 951 | 935 | 765 | -19.6% | -18.2% | 2 → 0 | 1 → 0 | 2 → 0 | 0 | 0 | 0.91–2.00 | 0 / 0 |
| 19 | 11 | 339 | 352 | 279 | -17.7% | -20.7% | 1 → 0 | 2 → 0 | 4 → 0 | 0 | 0 | 1.38–1.75 | 0 / 0 |
| 20 | 37 | 1,043 | 1,063 | 840 | -19.5% | -21.0% | 4 → 0 | 5 → 0 | 5 → 0 | 0 | 0 | 1.00–2.33 | 0 / 0 |
| 21 | 20 | 568 | 570 | 416 | -26.8% | -27.0% | 0 → 0 | 3 → 0 | 2 → 0 | 0 | 0 | 1.05–1.57 | 0 / 0 |
| 22 | 12 | 433 | 430 | 311 | -28.2% | -27.7% | 1 → 0 | 2 → 0 | 3 → 0 | 0 | 0 | 1.09–1.62 | 0 / 0 |
| 23 | 21 | 730 | 731 | 536 | -26.6% | -26.7% | 1 → 0 | 2 → 0 | 5 → 0 | 0 | 0 | 1.08–2.27 | 0 / 0 |
| 24 | 27 | 881 | 843 | 667 | -24.3% | -20.9% | 0 → 0 | 1 → 0 | 7 → 0 | 0 | 0 | 1.00–2.22 | 0 / 0 |
| **TOT** | **251** | **7,319** | **7,286** | **5,787** | **-20.9%** | **-20.6%** | **14 → 0** | **21 → 0** | **34 → 0** | **0** | **0** | **0.91–2.38** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **2CH 14:10** (Asa’s battle prayer — `;` cleared, `vast` trimmed, all 4 `Yahweh` retained, dignified uncontracted prayer, `mortal man` faithful to `אֱנוֹשׁ`):
  - **Before:** “Then Asa cried out to Yahweh his God, “Yahweh, no one besides you can help the powerless against the mighty. Help us, Yahweh our God, for we rely on you, and in your name we have marched out against this vast army. Yahweh, you are our God; do not let mere mortals prevail against you.””
  - **After:** “Asa cried out to Yahweh his God, “Yahweh, no one besides you can help the weak against the strong. Help us, Yahweh our God, because we rely on you. In your name we have come against this army. Yahweh, you are our God. Do not let mortal man prevail against you.””

- **2CH 16:9** (Hanani’s classic axiom — stiff `For ` opener removed, faithful idiom retained, crisp ending split):
  - **Before:** “For the eyes of Yahweh range throughout the whole earth to lend his strength to those whose hearts are wholeheartedly loyal to him. You have acted foolishly in this matter, and from now on you will face wars.””
  - **After:** “The eyes of Yahweh range throughout the earth to show himself strong for those whose heart is wholly devoted to him. You have acted foolishly in this. From now on you will face wars.””

- **2CH 18:7** (Ahab & Jehoshaphat dialogue — `—` and bloat `every single` cleared, `always` honors MT `כָל־יָמָיו`, natural human dialogue contractions):
  - **Before:** “The king of Israel answered Jehoshaphat, “There is still one man through whom we can consult Yahweh—Micaiah son of Imlah. But I hate him, because he never prophesies anything good about me, only disaster, every single time.” Jehoshaphat replied, “The king should not speak that way.””
  - **After:** “The king of Israel answered, “There’s still one man through whom we can consult Yahweh: Micaiah son of Imlah. But I hate him. He never prophesies good about me, only disaster, always.” Jehoshaphat replied, “The king shouldn’t speak like that.””

- **2CH 19:10** (46w judicial charge — `;` and `—` cleared, split into three crisp sentences, gendered `brothers` retained per `אֲחֵיכֶם`):
  - **Before:** “Whenever any case is brought before you by your fellow citizens living in their towns—whether it involves bloodshed or questions of law, command, statutes, or ordinances—you must warn them so they do not become guilty before Yahweh; otherwise, wrath will fall on you and your people. Carry this out faithfully, and you will not incur guilt.”
  - **After:** “Whenever your brothers in their towns bring a dispute involving bloodshed, law, command, statute, or ordinance, warn them so they do not incur guilt before Yahweh. Otherwise wrath will fall on you and your brothers. Do this, and you will not incur guilt.”

- **2CH 20:24** (aftermath reveal — `;`, `—`, `vast`, and 32w sentence turned into three punchy beats):
  - **Before:** “When the forces of Judah reached the lookout overlooking the wilderness, they looked out toward the vast army—and saw only corpses lying strewn across the ground; not a single enemy had escaped.”
  - **After:** “When Judah reached the desert lookout, they looked toward the horde. Only corpses lay on the ground. Not one had escaped.”

- **2CH 21:12–13** (Elijah’s letter — stiff `Here is the declaration` and 44w/em-dash sentence split cleanly, uncontracted prophetic speech, `brothers` and `men` preserved):
  - **Before:** “Then a letter arrived for him from the prophet Elijah. It read: “Here is the declaration of Yahweh, the God of your ancestor David: Because you have not followed the example of your father Jehoshaphat or of Asa king of Judah, / but instead have followed the ways of the kings of Israel, leading Judah and the inhabitants of Jerusalem into spiritual unfaithfulness just as the house of Ahab did, and have even murdered your own brothers from your father’s household—men who were better than you—”
  - **After:** “A letter arrived from the prophet Elijah: “Yahweh, the God of your ancestor David, says: You did not follow your father Jehoshaphat or King Asa of Judah. / Instead, you followed Israel’s kings and led Judah and Jerusalem into unfaithfulness like Ahab’s house. You even murdered your brothers from your father’s house, men better than you.”

- **2CH 23:18** (50w temple administration sentence split into three crisp sentences, all 3 `Yahweh` tokens preserved):
  - **Before:** “Jehoiada placed the administration of the temple of Yahweh under the care of the Levitical priests whom David had organized for the temple of Yahweh, so they would present the burnt offerings of Yahweh as written in the Law of Moses, with joy and singing just as David had directed.”
  - **After:** “Jehoiada placed Yahweh’s temple under the Levitical priests whom David had assigned to Yahweh’s temple. They were to offer Yahweh’s burnt offerings as written in Moses’ Law. They did so with joy and singing, as David directed.”

- **2CH 24:6** (46w dialogue split cleanly with natural human contractions `haven’t`, `That’s`):
  - **Before:** “So the king called in Jehoiada the chief priest and asked him, “Why have you not required the Levites to collect from Judah and Jerusalem the tax assessed by Moses, the servant of Yahweh, and by the assembly of Israel for the Tent of the Testimony?””
  - **After:** “So the king summoned chief priest Jehoiada. “Why haven’t you required the Levites to collect the tax from Judah and Jerusalem? That’s the tax Moses, Yahweh’s servant, and Israel’s assembly set for the Tent of the Testimony.””

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("2CH", ch, src, tr)` (chs 13–24):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py 2CH` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`36` chapters, `822` verses, `auditor_model: 36/36`, `H3068=384, H3069=0 | OAV YHWH=384, OLV Yahweh=384, ODV Yahweh=386`, `Poetry: 5/5`, `Skin-disease: 4/4`, `K/Q noted: 38/38 (38 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** across all 251 verses (`H3068=136, H3069=0, ODV Yahweh=137`; `18:21` makes implicit Yahweh explicit as `[INFO]` in `verify_historical.py`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`.
- **Bloat intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `massive`, `immense`):** `0`.
- **Contractions:** `8` verses (`18:6, 7, 17, 24, 29, 31, 33`; `24:6`), ALL strictly inside conversational human dialogue (`“ ... ”`); **0** in narrative prose, prayers (`14:10`; `20:6–12`), prophetic oracles, liturgies, genealogies/lists, legal/judicial charges, or covenant formulas.
- **Poetry `\n` Parity:** N/A (`0` `is_poetry: true` verses in 2 Chronicles 13–24).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances across all 12 chapters.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **Formatting:** UTF-8, `indent=2`, `ensure_ascii=False`, single trailing newline verified on all 12 files.
- **OT Ratio Band `[0.85, 4.20]`:** **`0.91–2.38`** (strictly inside bounds; transient low ratios on `13:19` and `16:4` restored cleanly to `>= 1.04`).
- **Charter §4.2 / §4.3 & Glossary Fidelity:** Preserved explicit gendered idioms (`sons of Aaron`, `sons of David`, `Sons of Israel`, `fathers`, `men of Judah`, `mortal man`, `each man`, `brothers`, `men better than you`, `sons of wicked Athaliah`), `unfailing love` (`20:21`), `loyal kindness` (`24:22`), `high places`, `Asherah poles`, `Spirit of Yahweh`/`Spirit of God`, and `2CH 16:9` intact.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| 2CH 14:10 | help the weak against the strong | לַעְזוֹר בֵּין רַב לְאֵין כֹּחַ | help equally whether strong or weak | Ambiguous `בֵּין ... לְ` construction; LXX (`14:11`) reads “whether with many or with few,” echoing 1 Sam 14:6. |
| 2CH 15:8 | the prophecy of Oded the prophet | וְהַנְּבוּאָה עֹדֵד הַנָּבִיא | the prophecy of Azariah son of Oded | MT omits “Azariah son of” (cf. v. 1), matching Swete LXX; ODV follows MT transparently. |
| 2CH 20:1 | joined by some of the Ammonites | וְעִמָּהֶם מֵהָעַמּוֹנִים | joined by some of the Meunites | Swete LXX (`Μειναίων`) reflects `מֵהַמְּעוּנִים` (ayin/mem transposition; cf. 26:7), whereas MT reads `Ammonites`. |
| 2CH 20:2 | from Aram | מֵאֲרָם | from Edom | Classic `ר`/`ד` graphic pair (`אֲרָם` vs. `אֱדוֹם`); geography south of the Salt Sea points to Edom, while ODV follows MT. |
| 2CH 22:2 | became king at forty-two | בֶּן־אַרְבָּעִים וּשְׁתַּיִם שָׁנָה | became king at twenty-two | Parallel 2 Kgs 8:26 reads `22` (fitting Jehoram’s death at 40); ODV retains MT `42` without silently harmonizing. |
| 2CH 22:6 | Ahaziah son of Jehoram | וַעֲזַרְיָהוּ בֶן־יְהוֹרָם | Azariah son of Jehoram | MT writes `Azariah` (scribal interchange), while 2 Kgs 8:29, LXX, Syriac, Vulgate, and context read `Ahaziah` (retained literally in OAV/OLV, clarified in ODV per note). |
| 2CH 24:25 | the sons of Jehoiada the priest | בְּנֵי יְהוֹיָדָע הַכֹּהֵן | the son of Jehoiada the priest | MT reads plural `sons` (collective bloodguilt or unrecorded brothers), while LXX, Syriac, and Vulgate read singular `son`. |

---

## Note-vs.-ODV Flags

None. All 4 `exegetical_note` entries explicitly describing `ODV`/`dynamic` rendering choices across 2 Chronicles 13–24 remain 100% consistent with the polished text:
- `2CH 22:5`: standardized to `Joram` (distinguishing Israel’s king from Jehoram of Judah).
- `2CH 22:6`: clarified to `Ahaziah` for narrative continuity.
- `2CH 23:10`: architectural `right/left shoulder` clarified to `south` and `north`.
- `2CH 24:22`: `his father` clarified to `Zechariah’s father Jehoiada`.
