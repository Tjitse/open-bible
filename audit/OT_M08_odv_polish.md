# OT Batch M08 — `ODV` (`dynamic`) Polish Audit: Jeremiah 40–52

- **Scope:** `json/ot/JER/ch_40.json` through `ch_52.json` (`13` chapters, `369` verses; `219` `is_poetry: true` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\JER\ch_40.json`–`ch_52.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_40.json`–`ch_52.json`:

| State | SHA-256 |
|---|---|
| **Before** | `8a6b2225495483a5559e7d189e4bb8b6e12ccbaae77aeacdf76221f09fa9f14f` |
| **After** | `8a6b2225495483a5559e7d189e4bb8b6e12ccbaae77aeacdf76221f09fa9f14f` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Poetry `\n` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 40 | 16 | 589 | 640 | 510 | -13.4% | -20.3% | 1 → 0 | 2 → 0 | 5 → 0 | 0 | 0 | 0/0 | 1.00–1.71 | 0 / 0 |
| 41 | 18 | 524 | 561 | 454 | -13.4% | -19.1% | 1 → 0 | 6 → 0 | 5 → 0 | 0 | 0 | 0/0 | 0.89–1.67 | 0 / 0 |
| 42 | 22 | 664 | 680 | 565 | -14.9% | -16.9% | 0 → 0 | 12 → 0 | 7 → 0 | 0 | 0 | 0/0 | 1.04–2.22 | 0 / 0 |
| 43 | 13 | 413 | 406 | 343 | -16.9% | -15.5% | 1 → 0 | 3 → 0 | 4 → 0 | 0 | 0 | 0/0 | 1.10–1.86 | 0 / 0 |
| 44 | 30 | 1,022 | 1,100 | 890 | -12.9% | -19.1% | 2 → 0 | 18 → 0 | 14 → 0 | 0 | 0 | 0/0 | 1.00–1.92 | 0 / 0 |
| 45 | 5 | 148 | 147 | 127 | -14.2% | -13.6% | 0 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 0/0 | 1.20–1.71 | 0 / 0 |
| 46 | 28 | 756 | 834 | 650 | -14.0% | -22.1% | 6 → 0 | 11 → 0 | 4 → 0 | 0 | 0 | 25/25 | 1.13–2.00 | 0 / 0 |
| 47 | 7 | 194 | 214 | 166 | -14.4% | -22.4% | 0 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 6/6 | 1.21–1.80 | 0 / 0 |
| 48 | 47 | 1,077 | 1,239 | 889 | -17.5% | -28.2% | 13 → 0 | 6 → 0 | 4 → 0 | 0 | 0 | 47/47 | 0.88–2.38 | 0 / 0 |
| 49 | 39 | 1,098 | 1,250 | 873 | -20.5% | -30.2% | 6 → 0 | 6 → 0 | 7 → 0 | 0 | 0 | 38/38 | 1.11–2.14 | 0 / 0 |
| 50 | 46 | 1,363 | 1,513 | 1,125 | -17.5% | -25.6% | 12 → 0 | 13 → 0 | 8 → 0 | 0 | 0 | 45/45 | 1.11–2.64 | 0 / 0 |
| 51 | 64 | 1,692 | 1,891 | 1,361 | -19.6% | -28.0% | 24 → 0 | 15 → 0 | 8 → 0 | 0 | 0 | 58/58 | 0.89–2.36 | 0 / 0 |
| 52 | 34 | 963 | 916 | 721 | -25.1% | -21.3% | 3 → 0 | 4 → 0 | 7 → 0 | 0 | 0 | 0/0 | 0.96–2.62 | 0 / 0 |
| **TOT** | **369** | **10,503** | **11,391** | **8,674** | **-17.4%** | **-23.9%** | **69 → 0** | **100 → 0** | **74 → 0** | **0** | **0** | **219/219** | **0.88–2.64** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **JER 40:16** (natural conversational human dialogue contractions, bloat removed):
  - **Before:** But Gedaliah son of Ahikam answered Johanan son of Kareah: “Do not do any such thing! What you are saying about Ishmael is completely untrue.”
  - **After:** Gedaliah son of Ahikam answered Johanan son of Kareah, “Don’t do that! What you’re saying about Ishmael isn’t true.”

- **JER 42:18** (55w/38w oracle split cleanly; stiff `For this is what` smoothed; `Yahweh of armies` preserved):
  - **Before:** For this is what Yahweh of armies, the God of Israel, says: Just as my blazing anger and fury poured out on the people of Jerusalem, so my fury will pour out on you when you enter Egypt. You will become a dreaded oath, an object of horror, a curse, and a disgrace—and you will never lay eyes on this homeland again.
  - **After:** This is what Yahweh of armies, the God of Israel, says: My anger and fury poured out on Jerusalem. When you enter Egypt, my fury will pour out on you too. You will become an oath, a horror, a curse, and a disgrace, and never see this place again.

- **JER 44:7** (43w sentence split; `Yahweh God of armies`, `man and woman`, and `remnant` preserved):
  - **Before:** Now, this is what Yahweh God of armies, the God of Israel, says: Why are you inflicting such terrible destruction on yourselves—cutting off man and woman, child and nursing infant from the midst of Judah, until not a single remnant of you survives?
  - **After:** Now this is what Yahweh God of armies, the God of Israel, says: Why do you bring such great harm on yourselves? You cut off man and woman, child and nursing infant from Judah, leaving yourselves no remnant.

- **JER 46:10** (locked poetry, 5 lines / 4 `\n` preserved verbatim; both `Sovereign Yahweh of armies` preserved; em-dash removed):
  - **Before:** Yet that day belongs to Sovereign Yahweh of armies—\na day of vengeance to pay back his enemies!\nThe sword will devour until it is full, drinking deep of their blood,\nfor Sovereign Yahweh of armies is preparing a great sacrificial slaughter\nin the northern land beside the Euphrates River!
  - **After:** That day belongs to Sovereign Yahweh of armies,\na day of vengeance against his foes!\nThe sword will devour and be satisfied, drinking its fill of their blood.\nSovereign Yahweh of armies holds a sacrifice\nin the north, beside the Euphrates River.

- **JER 46:28** (locked poetry, 6 lines / 5 `\n` preserved; `H3617` `complete destruction` preserved):
  - **Before:** Do not let fear grip you, my servant Jacob, declares Yahweh,\nfor I am right here with you!\nI will wipe out every nation where I banished you,\nyet I will never wipe you out.\nI will correct you fairly and with restraint,\nyet I will never let you off unpunished.”
  - **After:** Do not fear, my servant Jacob, declares Yahweh,\nfor I am with you!\nI will bring complete destruction on every nation where I drove you,\nyet I will not destroy you completely.\nI will discipline you in justice,\nand never leave you unpunished.”

- **JER 50:21** (locked poetry, 4 lines / 3 `\n` preserved; inline interpretive glosses `—Double Rebellion—` and `—Appointed Punishment—` removed per playbook rule):
  - **Before:** Advance against the land of Merathaim—Double Rebellion—\nand march against the people of Pekod—Appointed Punishment!\nCut them down and wipe them out completely, declares Yahweh,\nand carry out every single order I have given you!
  - **After:** Attack the land of Merathaim\nand the people of Pekod!\nKill and devote them to destruction, declares Yahweh.\nDo everything I command you.

- **JER 52:31** (restores amnesty echo with `2KI 25:27`, removes 44w run-on):
  - **Before:** Then, in the thirty-seventh year of the exile of King Jehoiachin of Judah, on the twenty-fifth day of the twelfth month, King Evil-merodach of Babylon, in the year he ascended the throne, showed favor to King Jehoiachin of Judah and released him from prison.
  - **After:** In the thirty-seventh year of King Jehoiachin’s exile, on the twenty-fifth day of the twelfth month, Evil-merodach became king of Babylon. In his accession year, he lifted up Jehoiachin’s head and brought him out of prison.

- **JER 52:33–34** (removes unattested gloss `with royal garments` and filler `every single`; preserves echo with `2KI 25:29–30`):
  - **Before (`33`):** Jehoiachin replaced his prison clothes with royal garments and dined regularly at the king’s own table for the rest of his life.
  - **After (`33`):** So Jehoiachin put off his prison clothes and ate regularly at the king’s table for the rest of his life.
  - **Before (`34`):** And the king of Babylon provided him with a regular daily allowance every single day until the day he died, for the rest of his life.
  - **After (`34`):** The king of Babylon granted him a steady allowance, a daily portion for each day, until the day he died, for the rest of his life.

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (chs 40–52):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS — `164/164`** (`0` deficits across all 369 verses).
- **`Sovereign Yahweh` (`H136 + H3069`):** **PASS — `6/6` occurrences** (`44:26`; `46:10` [2×]; `49:5`; `50:25`; `50:31`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`):** `0`.
- **Semicolons (`;`):** `69 → 0`.
- **Em-dashes (`—`):** `100 → 0`.
- **Sentences `>= 32` words:** `74 → 0`.
- **Contractions:** `5` total across 3 verses (`40:16` `Don’t`/`you’re`/`isn’t`; `41:8` `Don’t`; `43:2` `You’re`), ALL strictly inside conversational human prose dialogue (`dq_depth == 1`, `is_poetry == false`), **`0`** in ALL `is_poetry: true` verses, prophetic oracles, divine speeches, prayers, and `JER 52`.
- **Poetry `\n` Parity (chs 46–51):** **219/219 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances across all 13 chapters.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.88–2.64`** (strictly inside bounds; `43:7`, `52:29`, and `52:30` tightened/adjusted to stay cleanly above the `0.85` floor).
- **Special locks & glossary terms preserved:** `46:11` (`virgin daughter Egypt`), `46:28` (`complete destruction`, `H3617`), `44:7` / `51:22` (`man and woman`), `48:19` (`fleeing man and escaping woman`), `49:1` (`no sons`), `50:29` / `51:5` (`Holy One of Israel`), `Yahweh of armies` / `Yahweh God of armies`, `declares Yahweh` / `declares Sovereign Yahweh`, `remnant` / `surviving remnant`, `JER 52:31–34` amnesty echo with `2KI 25:27–30`.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JER 46:17 | is only noise. He let the moment pass. | שָׁאוֹן הֶעֱבִיר הַמּוֹעֵד | Ruin has passed the appointed time / Noise-maker | Wordplay mocking Pharaoh’s bluster; keeps crisp prophetic dignity without modern slang (`missed his big chance`). |
| JER 47:7 | How can it rest | אֵיךְ תִּשְׁקֹטִי | How can you be quiet [O sword]? | MT shifts from 2fs to 3fs (`לָהּ`, `יְעָדָהּ`); ODV follows 3fs smoothing matching Swete LXX (`Jer.29:7`), as documented in the exegetical note. |
| JER 49:23 | like a restless sea that cannot calm | בַּיָּם דְּאָגָה הַשְׁקֵט לֹא יוּכָל | in the sea is anxiety; it cannot rest | Follows well-attested `כַּיָּם` (`like the sea`, cf. Isa 57:20), matching OLV and the exegetical note. |
| JER 50:21 | Merathaim / Pekod | מְרָתַיִם / פְּקוֹד | Double Rebellion / Appointed Punishment | Dual wordplay on Babylonian regions (`Māt Marrāti` / `Puqūdu`); inline interpretive glosses removed from ODV and preserved in the apparatus. |
| JER 50:37 | so they become helpless | וְהָיוּ לְנָשִׁים | and they will become like women | Ancient battlefield idiom for losing martial vigor (cf. 51:30; Nah 3:13); clarified idiomatically per the exegetical note. |
| JER 51:41 | How Sheshach is captured! | אֵיךְ נִלְכְּדָה שֵׁשַׁךְ | How Babylon (in code) is captured! | Jeremiah’s second Atbash cipher for `בָּבֶל` (cf. 25:26); inline gloss `codenamed` removed to let the apparatus unpack the cipher. |
| JER 52:15 | the remaining craftsmen | יֶתֶר הָאָמוֹן | the rest of the multitude | MT reads `הָאָמוֹן` (`artisans/craftsmen`), contrasting with parallel `2KI 25:11` `הֶהָמוֹן` (`multitude`). |
| JER 52:31 | lifted up Jehoiachin’s head and brought him out of prison | נָשָׂא ... אֶת־רֹאשׁ יְהוֹיָכִין ... וַיֹּצֵא אֹתוֹ מִבֵּית הַכְּלוּא | pardoned Jehoiachin and released him | Preserves the distinctive amnesty idiom echoing Gen 40:13, 20 and `2KI 25:27`. |

---

## Note-vs.-ODV Flags

None. All 6 `exegetical_note` entries explicitly mentioning `ODV` or `dynamic` across Jeremiah 40–52 remain faithful to the polished `ODV` text:
- `JER 47:7` — 3fs smoothing (`How can it rest`).
- `JER 49:23` — `like a restless sea` (`כַּיָּם`).
- `JER 49:28` — harmonized `Nebuchadnezzar`.
- `JER 50:2` — `Marduk` (for `מְרֹדָךְ`).
- `JER 50:37` — idiomatic clarification of `וְהָיוּ לְנָשִׁים` (`so they become helpless`).
- `JER 51:19` — explicit `Israel` (`Israel is the tribe of his inheritance`).
