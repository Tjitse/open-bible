# OT Batch M05 — `ODV` (`dynamic`) Polish Audit: Jeremiah 1–13

- **Scope:** `json/ot/JER/ch_01.json` through `ch_13.json` (`13` chapters, `347` verses, `246` poetic verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\JER\ch_01.json`–`ch_13.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_13.json`:

| State | SHA-256 |
|---|---|
| **Before** | `4f40247f046af781cedcb93b4095cc6e101d7f7bbf9708942c53f8783bb3eca1` |
| **After** | `4f40247f046af781cedcb93b4095cc6e101d7f7bbf9708942c53f8783bb3eca1` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 19 | 492 | 480 | 399 | -18.9% | -16.9% | 2 → 0 | 7 → 0 | 1 → 0 | 0 | 0 | 1.17–2.64 | 0 / 0 |
| 2 | 37 | 1,001 | 1,062 | 866 | -13.5% | -18.5% | 13 → 0 | 12 → 0 | 0 → 0 | 0 | 0 | 1.00–2.50 | 0 / 0 |
| 3 | 25 | 761 | 803 | 631 | -17.1% | -21.4% | 6 → 0 | 12 → 0 | 3 → 0 | 0 | 0 | 1.17–2.50 | 0 / 0 |
| 4 | 31 | 798 | 903 | 653 | -18.2% | -27.7% | 15 → 0 | 8 → 0 | 0 → 0 | 0 | 0 | 1.15–2.00 | 0 / 0 |
| 5 | 31 | 833 | 921 | 668 | -19.8% | -27.5% | 20 → 0 | 11 → 0 | 0 → 0 | 0 | 0 | 1.13–2.40 | 0 / 0 |
| 6 | 30 | 759 | 882 | 609 | -19.8% | -31.0% | 11 → 0 | 8 → 0 | 0 → 0 | 0 | 0 | 1.15–2.00 | 0 / 0 |
| 7 | 34 | 922 | 963 | 709 | -23.1% | -26.4% | 9 → 0 | 17 → 0 | 11 → 0 | 0 | 0 | 1.00–1.92 | 0 / 0 |
| 8 | 23 | 661 | 714 | 545 | -17.5% | -23.7% | 12 → 0 | 8 → 0 | 0 → 0 | 0 | 0 | 0.96–2.33 | 0 / 0 |
| 9 | 25 | 674 | 781 | 569 | -15.6% | -27.1% | 9 → 0 | 6 → 0 | 1 → 0 | 0 | 0 | 1.00–2.10 | 0 / 0 |
| 10 | 25 | 598 | 723 | 502 | -16.1% | -30.6% | 14 → 0 | 4 → 0 | 0 → 0 | 0 | 0 | 1.22–2.38 | 0 / 0 |
| 11 | 23 | 657 | 757 | 518 | -21.2% | -31.6% | 5 → 0 | 8 → 0 | 8 → 0 | 0 | 0 | 0.95–2.17 | 0 / 0 |
| 12 | 17 | 481 | 607 | 375 | -22.0% | -38.2% | 9 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 1.00–2.15 | 0 / 0 |
| 13 | 27 | 696 | 725 | 546 | -21.6% | -24.7% | 3 → 0 | 9 → 0 | 3 → 0 | 0 | 0 | 0.96–2.40 | 0 / 0 |
| **TOT** | **347** | **9,333** | **10,321** | **7,590** | **-18.7%** | **-26.5%** | **128 → 0** | **115 → 0** | **29 → 0** | **0** | **0** | **0.95–2.64** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JER 1:5** (call anchor — poetic tricolon tightened, covenantal `יָדַע` restored as `knew you`, `set you apart as holy` aligned with `OLV`/note, `;` removed, 3 lines / 2 `\n` exact):
  - **Before:** “Before I shaped you in the womb, I chose you as my own,\nand before you were born, I set you apart for myself;\nI have designated you a prophet to the nations.”
  - **After:** “Before I formed you in the womb, I knew you,\nand before you were born, I set you apart as holy.\nI appointed you a prophet to the nations.”

- **JER 1:6** (call anchor — `Sovereign Yahweh` preserved, em-dash removed, crisp rhythm):
  - **Before:** I replied, “Ah, Sovereign Yahweh! Look, I cannot speak skillfully—I am just a youth.”
  - **After:** I replied, “Ah, Sovereign Yahweh! I cannot speak well. I am only a youth.”

- **JER 3:24** (inline interpretive gloss `Baal` removed to preserve prophetic dysphemism `הַבֹּשֶׁת` = `the shameful thing`, documented in note & alternatives table):
  - **Before:** From our earliest days, that shameful idol Baal has consumed\neverything our ancestors worked for—\ntheir flocks and their herds,\nand even their sons and daughters.
  - **After:** From our youth the shameful thing devoured\nall our ancestors worked for:\ntheir flocks and herds,\ntheir sons and daughters.

- **JER 7:22** (Temple Sermon follow-up — inline interpretive gloss `primarily` removed to preserve Semitic dialectical negation explained in note; `;` and stiff `For ` removed):
  - **Before:** For on the day I brought your ancestors out of the land of Egypt, I did not speak to them or give them commands primarily about burnt offerings and sacrifices;
  - **After:** When I brought your ancestors out of Egypt, I did not speak to them or give commands about burnt offerings and sacrifices.

- **JER 9:23** (`EV 9:24`, theological summit anchor — `>=32w` sentence split cleanly, em-dash removed, locked `unfailing love, justice, and righteousness` and `declares Yahweh` preserved):
  - **Before:** Instead, if anyone wants to boast, let them boast only about this: that they understand and know me—that I am Yahweh, who acts with unfailing love, justice, and righteousness on the earth, for these are the very things in which I delight,” declares Yahweh.
  - **After:** Instead, whoever boasts should boast only of this: understanding and knowing me. I am Yahweh, who acts with unfailing love, justice, and righteousness on earth. In these I delight,” declares Yahweh.

- **JER 10:16** (idol-polemic climax — filler `completely` removed, `;` cleared, locked `Yahweh of armies` preserved):
  - **Before:** How completely different is the God who is Jacob’s portion!\nHe is the Creator who shaped all things,\nand Israel is the tribe he claims as his own inheritance;\nYahweh of armies is his name.
  - **After:** Unlike these is Jacob’s portion,\nwho formed all things.\nIsrael is his inherited tribe.\nYahweh of armies is his name.

- **JER 11:4** (3-level nested quote preserved with crisp sentence split; em-dashes removed):
  - **Before:** that I commanded your ancestors on the day I rescued them out of Egypt—out of that iron-smelting furnace—saying, “Obey my voice and carry out everything I command you; then you will be my own people, and I will be your God.”
  - **After:** that I gave your ancestors when I rescued them from Egypt, that iron furnace. I said, “Obey my voice and keep all I command. Then you will be my people, and I will be your God.”

- **JER 12:1** (lament anchor — padding trimmed, `;` cleared, Jeremiah’s judicial urgency preserved):
  - **Before:** You are always righteous, O Yahweh,\nwhenever I bring a legal dispute before you;\nyet I must speak with you about your justice:\nWhy does the way of the wicked succeed so well?\nWhy do all who deal in treachery live in comfort and ease?
  - **After:** You are righteous, Yahweh,\nwhenever I bring a case before you.\nYet I must ask about justice:\nWhy does the wicked way succeed?\nWhy do all traitors live at ease?

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (chs 1–13):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py JER` (whole-book run, read-only):** **`0` errors and `0` warnings in chs 1–13** (all 7 remaining errors and 2 warnings are outside M05 scope in chs 28, 31, 32, 34, 36).
- **Divine Name Lock (`H3068` + `H3069`):** `H3068=166, H3069=5` (`171` total) | **`ODV Yahweh=171`** (**exact match, `0` deficits** across all 347 verses).
- **`Sovereign Yahweh` (`אֲדֹנָי יְהוִה`):** **`5/5`** (`1:6`, `2:19`, `2:22`, `4:10`, `7:20`).
- **`Yahweh of armies` / `Yahweh God of armies`:** **`14/14`** (`2:19`, `5:14`, `6:6`, `6:9`, `7:3`, `7:21`, `8:3`, `9:6`, `9:14`, `9:16`, `10:16`, `11:17`, `11:20`, `11:22`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`.
- **Contractions:** `0` verses (strictly excluded from all `246` poetic verses, all prophetic oracles, divine speeches, and prayers).
- **Poetry `\n` Parity (`246` verses):** **`246/246` exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`, 3-level nesting at `11:3–8`):** **`0` imbalances** across all 13 chapters (`dq_end=0`, `0` single quotes outside double quotes).
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.95–2.64`** (strictly inside bounds; `7:5` brought from transient `0.81` to `1.06` and `13:13` from `0.85` to `1.00`).
- **Critical Anchors Preserved:** `1:4–10` (call of Jeremiah), `7:1–15` (Temple Sermon), `9:22–23` [`EV 9:23–24`] (boast in knowing Yahweh), `10:1–16` (idol satire and Creator hymn), `12:1–5` (Jeremiah’s complaint and Yahweh’s reply).
- **Glossary Locks Preserved:** `declares Yahweh`, `unfailing love` (`3:12`, `9:23`), `surviving remnant` (`8:3`, `11:23`) / `remnant` (`6:9`), `complete destruction` (`4:27`, `5:10`, `5:18`), `This is what Yahweh says`, `Sovereign Yahweh`, `Yahweh of armies`, plus gendered terms (`man`, `men`, `sons`, `brothers`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JER 1:5 | I knew you | יְדַעְתִּיךָ | I chose you / set my affection on you | `יָדַע` (H3045) denotes covenantal election; `knew you` retains canonical echo and avoids over-paraphrase. |
| JER 1:13 | tilting from the north | וּפָנָיו מִפְּנֵי צָפוֹנָה | tilted away from the north | Literally “its face is from the face of the north” (leaning southward toward Judah); `tilting from the north` is crisp and vivid. |
| JER 2:16 | the men of Memphis and Tahpanhes | בְּנֵי־נֹף וְתַחְפַּנְחֵס | the armies / people of Memphis and Tahpanhes | Keeps literal masculine idiom `בְּנֵי` (`men`/`sons`) aligned with `OLV` and Charter §4.2. |
| JER 2:20 | I will not transgress | אֶעֱבוֹר (Qere) | I will not serve (Ketiv `אעבד` / LXX) | Follows Masoretic Qere (and `OLV`/note); Ketiv differs by one stroke (`ד`/`ר`). |
| JER 3:24 | the shameful thing | הַבֹּשֶׁת | that shameful idol Baal | Preserves the Hebrew dysphemism substituting `שֶׁת`/`בֹּשֶׁת` for Baal without adding an inline gloss; explained in the verse note. |
| JER 7:22 | did not speak to them or give commands about burnt offerings and sacrifices | לֹא־דִבַּרְתִּי … וְלֹא צִוִּיתִים | did not give commands *primarily* about burnt offerings | Removes inline interpretive gloss `primarily` to preserve classic Semitic dialectical negation (“not X, rather Y”), explained in the verse note. |
| JER 13:22 | your heels abused | נֶחְמְסוּ עֲקֵבָיִךְ | your body humiliated / heels suffered violence | `עֲקֵבַיִךְ` (“your heels”) functions as a Hebrew euphemism for the lower body; preserves concrete Hebrew imagery with vivid urgency. |

---

## Note-vs.-ODV Flags

None. No `exegetical_note` in Jeremiah 1–13 explicitly names `ODV` or `dynamic`, and all checked key notes (`1:5`, `1:6`, `1:13`, `2:16`, `2:20`, `3:24`, `7:22`, `9:22`, `9:23`, `13:22`) align cleanly with the polished `ODV` text (with `1:5`, `3:24`, and `7:22` now matching their notes even more tightly).
