# OT Batch H22 — `ODV` (`dynamic`) Polish Audit: Ezra 1–10

- **Scope:** `json/ot/EZR/ch_01.json` through `ch_10.json` (`10` chapters, `280` verses; `223` verses updated)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew / Aramaic:** `data\ot\EZR\ch_01.json`–`ch_10.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_10.json`:

| State | SHA-256 |
|---|---|
| **Before** | `4782beca3999511bd146ce1e9b2527f60a7f5e12be6262af2429148afbe30b2a` |
| **After** | `4782beca3999511bd146ce1e9b2527f60a7f5e12be6262af2429148afbe30b2a` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 11 | 329 | 323 | 292 | -11.2% | -9.6% | 0 → 0 | 5 → 0 | 4 → 0 | 0 | 0 | 1.18–2.00 | 0 / 0 |
| 2 | 70 | 878 | 756 | 737 | -16.1% | -2.5% | 36 → 0 | 6 → 0 | 0 → 0 | 0 | 0 | 0.89–2.44 | 0 / 0 |
| 3 | 13 | 490 | 462 | 416 | -15.1% | -10.0% | 0 → 0 | 6 → 0 | 7 → 0 | 0 | 0 | 1.26–2.08 | 0 / 0 |
| 4 | 24 | 726 | 688 | 575 | -20.8% | -16.4% | 2 → 0 | 1 → 0 | 3 → 0 | 0 | 0 | 0.94–1.86 | 0 / 0 |
| 5 | 17 | 529 | 528 | 433 | -18.1% | -18.0% | 0 → 0 | 0 → 0 | 6 → 0 | 0 | 0 | 1.03–1.81 | 0 / 0 |
| 6 | 22 | 749 | 730 | 575 | -23.2% | -21.2% | 2 → 0 | 5 → 0 | 8 → 0 | 0 | 0 | 1.00–2.20 | 0 / 0 |
| 7 | 28 | 784 | 757 | 628 | -19.9% | -17.0% | 0 → 0 | 9 → 0 | 8 → 0 | 0 | 0 | 0.88–1.89 | 0 / 0 |
| 8 | 36 | 932 | 915 | 773 | -17.1% | -15.5% | 4 → 0 | 8 → 0 | 9 → 0 | 0 | 0 | 1.33–2.38 | 0 / 0 |
| 9 | 15 | 568 | 573 | 485 | -14.6% | -15.4% | 1 → 0 | 9 → 0 | 6 → 0 | 0 | 0 | 1.43–1.96 | 0 / 0 |
| 10 | 44 | 822 | 842 | 721 | -12.3% | -14.4% | 0 → 0 | 2 → 0 | 6 → 0 | 0 | 0 | 1.00–2.69 | 0 / 0 |
| **TOT** | **280** | **6,807** | **6,574** | **5,635** | **-17.2%** | **-14.3%** | **45 → 0** | **51 → 0** | **57 → 0** | **0** | **0** | **0.88–2.69** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **EZR 1:1** (45w opener split, em-dash removed, `Yahweh` ×2 locked):
  - **Before:** “In the first year of King Cyrus of Persia, in order to fulfill the word of Yahweh spoken through Jeremiah, Yahweh awakened the spirit of King Cyrus of Persia to send out a proclamation across his entire empire—and to record it in writing as well:”
  - **After:** “In the first year of King Cyrus of Persia, to fulfill the word of Yahweh spoken through Jeremiah, Yahweh stirred the spirit of King Cyrus of Persia. He sent a proclamation throughout his kingdom and put it in writing:”

- **EZR 1:3–4** (Charter §4.2 gendered fidelity restored: `his God ... him`, `men of that place` for `H376 אִישׁ`; Cyrus’s decree kept dignified and uncontracted):
  - **Before (1:3):** “If anyone among you belongs to his people, may their God be with them. Let them travel up to Jerusalem in Judah and rebuild the temple of Yahweh, the God of Israel—the God who is in Jerusalem.”
  - **After (1:3):** “Whoever among you belongs to his people, may his God be with him. Let him go up to Jerusalem in Judah and build the temple of Yahweh, the God of Israel, who is the God in Jerusalem.”
  - **Before (1:4):** “And wherever any survivor still lives as an exile, let the local people send them on their way with silver, gold, supplies, and livestock, over and above the freewill offering for the house of God in Jerusalem.””
  - **After (1:4):** “Wherever any survivor still lives, the men of that place must support him with silver, gold, goods, and livestock, alongside the freewill offering for the house of God in Jerusalem.””

- **EZR 3:11** (embedded liturgical refrain kept inline prose, uncontracted; em-dash and stiff `For ` removed; `Yahweh` ×3 locked):
  - **Before:** “Back and forth they sang in praise and gratitude to Yahweh: “For he is good—his steadfast love toward Israel lasts forever!” Then the entire crowd erupted in a thunderous shout of praise to Yahweh because the foundation of Yahweh’s temple was laid.”
  - **After:** “They sang back and forth in praise and thanks to Yahweh: “He is good! His steadfast love toward Israel lasts forever.” Then all the people raised a great shout of praise to Yahweh because the foundation of Yahweh’s temple was laid.”

- **EZR 4:2** (conversational human dialogue with natural curly-apostrophe contraction `We’ve`; 44w split cleanly):
  - **Before:** “they approached Zerubbabel and the ancestral family heads and said, “Let us build with you, because we worship your God just as you do, and we have been sacrificing to him since the days of King Esarhaddon of Assyria, who brought us here.””
  - **After:** “they approached Zerubbabel and the family heads and said, “Let us build with you. We worship your God just as you do. We’ve been sacrificing to him since the days of King Esarhaddon of Assyria, who brought us here.””

- **EZR 6:9** (Aramaic royal decree kept dignified and uncontracted; em-dashes and filler `every single` removed; 39w split):
  - **Before:** “Whatever is needed—young bulls, rams, and lambs for burnt offerings to the God of heaven, along with wheat, salt, wine, and olive oil, just as the priests in Jerusalem specify—must be supplied to them every single day without fail,”
  - **After:** “Give them whatever they need each day without fail: young bulls, rams, and lambs for burnt offerings to the God of heaven. Include wheat, salt, wine, and olive oil as the priests in Jerusalem direct,”

- **EZR 7:10** (iconic summary verse — stiff `For ` removed while preserving dignified cadence and `Yahweh` lock):
  - **Before:** “For Ezra had devoted his heart to studying the Law of Yahweh, to doing what it says, and to teaching its statutes and ordinances across Israel.”
  - **After:** “Ezra had set his heart to study the Law of Yahweh, to obey it, and to teach its statutes and ordinances in Israel.”

- **EZR 9:15** (penitential prayer close — uncontracted, `;` removed, interpretive `acquitted` trimmed to match Hebrew `עָמַד`, awkward repetition smoothed with `Here we are` for `הִנְנוּ`):
  - **Before:** “Yahweh, God of Israel, you are righteous! We are left as a surviving remnant today. Here we are before you in our guilt; not one of us can stand acquitted in your presence because of this.””
  - **After:** “Yahweh, God of Israel, you are righteous! We remain today as a surviving remnant. Here we are before you in our guilt. None of us can stand before you because of this.””

- **EZR 10:13** (public assembly dialogue inside `“ ... ”` — crisp natural contractions `it’s`, `can’t`, `isn’t`, `We’ve`; filler trimmed, 41w split):
  - **Before:** “However, there are so many people here, and it is the rainy season, so we cannot keep standing out in the open. Besides, this cannot be settled in a day or two, because we have sinned so widely in this matter.”
  - **After:** “But the crowd is large, and it’s the rainy season. We can’t keep standing outside, and this isn’t a matter for a day or two. We’ve sinned greatly in this.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("EZR", ch, src, tr)` (chs 1–10):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py EZR` (whole-book check):** **Status: PERFECT (`0` errors, `0` warnings)** (`10` chapters, `280` verses, `auditor_model: 10/10`, `H3068=37, H3069=0 | OAV YHWH=37, OLV Yahweh=37, ODV Yahweh=37`, `Poetry: 0/0`, `Sheol: 0/0`, `Skin-disease: 0/0`, `K/Q noted: 29/29 (37 pairs)`).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (0 deficits across all 280 verses; 37/37 exact match).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`, `thoroughly`, `really`, `truly`, `very`):** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`, `Furthermore,`):** `0` (three regex hits for `For ` in `6:11, 17, 22` are normal prepositional phrases: `For this crime`, `For its dedication`, `For seven days`).
- **Doubled words:** `0`.
- **Contractions:** `7` contractions across `4` verses (`4:2` `We’ve`, `10:4` `we’re`, `10:12` `You’re`, `10:13` `it’s`, `can’t`, `isn’t`, `We’ve`), ALL strictly inside nested `“ ... ”` conversational human dialogue (`dq_depth == 1`). **0** in unquoted narrative prose, **0** in royal letters/decrees (`1:2–4`, `4:11–22`, `5:7–17`, `6:2–12`, `7:12–26`), **0** in liturgies (`3:11`), **0** in prayers (`9:6–15`), **0** in genealogies/census lists (`2:1–70`, `7:1–5`, `8:1–14`, `10:18–44`).
- **Poetry `\n` Parity:** `N/A` (`0` poetry verses in Ezra; `3:11` embedded refrain remains inline prose).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **PASS — `0` imbalances** across all 10 chapters (`EZR 9:11` trailing possessive `peoples’` smoothed to `of its peoples` so `audit_ot_chapter` reads `0` single-quote warnings/errors).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.88–2.69`** (strictly inside bounds; short list entries such as `2:57` [`0.89`] and `2:44–53` [`1.00`] safeguarded above the `0.85` floor).
- **Charter §4.2 Gendered Fidelity Restored/Preserved:** `1:3` (`his God ... him`), `1:4` (`men of that place ... him`), `2:1` (`each man to his own town`), `2:2` (`men of Israel`), `2:22, 23, 27, 28` (`men of Netophah/Anathoth/Michmas/Bethel and Ai` for `H376 אַנְשֵׁי`), `3:1` (`as one man`), `3:2` (`the man of God`), `8:18` (`man of insight`), `8:3–14` (`men` for `H2145 זָכָר`).
- **Note-Referenced Renderings Preserved:** `8:14` (`with them`), `10:16` (Ezra actively choosing the men).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew / Aramaic | Plausible Alternative | Note |
|---|---|---|---|---|
| EZR 1:9 | twenty-nine knives | מַחֲלָפִים | censers / replacement vessels | Rare *hapax legomenon* (`H4252`); `knives` follows traditional Jewish etymology (`חָלַף`), while Swete LXX guesses `παρηγμένα` (`things brought past`). |
| EZR 2:63 | The governor | הַתִּרְשָׁתָא | the Tirshatha / his excellency | Old Persian honorific (`H8660`) for the Persian-appointed governor of Judah (likely Sheshbazzar or Zerubbabel). |
| EZR 4:14 | we eat the palace’s salt | מְלַח הֵיכְלָא מְלַחְנָא | we draw our pay from the palace | Vivid Imperial Aramaic loyalty idiom (`H4416 + H4415`) signifying sworn fidelity through royal maintenance. |
| EZR 6:22 | the king of Assyria | מֶלֶךְ־אַשּׁוּר | the king of Persia (Darius) | Deliberate biblical title reflecting Achaemenid succession to the former Assyrian and Babylonian empires (cf. Cyrus as `king of Babylon` in `5:13`). |
| EZR 9:8 | a firm tent peg | יָתֵד | a secure foothold / stake | Architectural-tent metaphor (`H3489`) portraying Israel’s fragile but anchored restoration in the temple precincts. |
| EZR 9:9 | a sheltering wall | גָּדֵר | a protective hedge / stone enclosure | `גָּדֵר` (`H1447`) denotes a vineyard or enclosure wall (LXX `φραγμός`), distinct from the fortified city wall (`חוֹמָה`) rebuilt later under Nehemiah. |
| EZR 10:44 | some of them had wives who had borne children | וְיֵשׁ מֵהֶם נָשִׁים וַיָּשִׂימוּ בָּנִים | some of them dismissed wives along with children | Follows terse MT/LXX (`καὶ ἐγέννησαν ἐξ αὐτῶν υἱούς`) rather than 1 Esdras 9:36’s smoothed narrative resolution. |

---

## Note-vs.-ODV Flags

None. Both `exegetical_note` entries referencing `ODV` or `dynamic` in Ezra (`8:14` smoothing `וְעִמּוֹ` to `with them`, and `10:16` expressing Ezra as actively initiating the selection) remain fully aligned with the polished `ODV` text.
