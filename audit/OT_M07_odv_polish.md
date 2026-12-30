# OT Batch M07 — `ODV` (`dynamic`) Polish Audit: Jeremiah 27–39

- **Scope:** `json/ot/JER/ch_27.json` through `ch_39.json` (`13` chapters, `345` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\MAJOR_PROPHETS_glossary.json`
- **Source Hebrew:** `data\ot\JER\ch_27.json`–`ch_39.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_27.json`–`ch_39.json`:

| State | SHA-256 |
|---|---|
| **Before** | `c2a5c8521a7197f89c8bf008c7fe45c78379c74bb7befb96b29c00b80b7b6001` |
| **After** | `c2a5c8521a7197f89c8bf008c7fe45c78379c74bb7befb96b29c00b80b7b6001` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 27 | 22 | 687 | 699 | 570 | -17.0% | -18.5% | 4 → 0 | 4 → 0 | 6 → 0 | 0 | 0 | 0.96–2.07 | 0 / 0 |
| 28 | 17 | 490 | 521 | 415 | -15.3% | -20.3% | 0 → 0 | 3 → 0 | 5 → 0 | 0 | 0 | 0.96–1.75 | 0 / 0 |
| 29 | 32 | 889 | 939 | 792 | -10.9% | -15.7% | 5 → 0 | 10 → 0 | 14 → 0 | 0 | 0 | 1.18–2.57 | 0 / 0 |
| 30 | 24 | 647 | 713 | 592 | -8.5% | -17.0% | 5 → 0 | 4 → 0 | 1 → 0 | 0 | 0 | 0.88–2.55 | 0 / 0 |
| 31 | 40 | 1,138 | 1,280 | 1,041 | -8.5% | -18.7% | 7 → 0 | 8 → 0 | 10 → 0 | 0 | 0 | 1.22–2.27 | 0 / 0 |
| 32 | 44 | 1,267 | 1,328 | 1,028 | -18.9% | -22.6% | 2 → 0 | 17 → 0 | 16 → 0 | 0 | 0 | 1.00–2.00 | 0 / 0 |
| 33 | 26 | 771 | 780 | 649 | -15.8% | -16.8% | 1 → 0 | 9 → 0 | 7 → 0 | 0 | 0 | 1.17–2.20 | 0 / 0 |
| 34 | 22 | 732 | 745 | 566 | -22.7% | -24.0% | 3 → 0 | 3 → 0 | 9 → 0 | 0 | 0 | 0.91–2.00 | 0 / 0 |
| 35 | 19 | 612 | 625 | 490 | -19.9% | -21.6% | 2 → 0 | 2 → 0 | 7 → 0 | 0 | 0 | 1.07–1.65 | 0 / 0 |
| 36 | 32 | 1,008 | 1,008 | 764 | -24.2% | -24.2% | 1 → 0 | 10 → 0 | 12 → 0 | 0 | 0 | 0.90–2.10 | 0 / 0 |
| 37 | 21 | 559 | 574 | 451 | -19.3% | -21.4% | 2 → 0 | 4 → 0 | 5 → 0 | 0 | 0 | 1.07–1.80 | 0 / 0 |
| 38 | 28 | 862 | 918 | 678 | -21.3% | -26.1% | 3 → 0 | 10 → 1* | 7 → 0 | 0 | 0 | 0.85–1.69 | 0 / 0 |
| 39 | 18 | 491 | 534 | 403 | -17.9% | -24.5% | 2 → 0 | 1 → 0 | 4 → 0 | 0 | 0 | 1.04–1.87 | 0 / 0 |
| **TOT** | **345** | **10,153** | **10,664** | **8,439** | **-16.9%** | **-20.9%** | **37 → 0** | **85 → 1\*** | **103 → 0** | **0** | **0** | **0.85–2.57** | **0 / 0** |

*\*Single retained em-dash is `JER 38:28`, the genuine incomplete temporal clause / anacoluthon (`וְהָיָה כַּאֲשֶׁר נִלְכְּדָה יְרוּשָׁלִָם`, “When Jerusalem was captured—”) bridging the chapter break into ch. 39, explicitly documented in the verse’s `exegetical_note`.*

---

## 3. Notable Before / After Samples

- **JER 27:8** (42w oracle sentence split & tightened; `sword` aligned with Hebrew `חֶרֶב`):
  - **Before:** Yet if any nation or kingdom refuses to serve King Nebuchadnezzar of Babylon and will not submit its neck to his yoke, I will punish that nation with war, famine, and plague, declares Yahweh, until I wipe them out by his hand.
  - **After:** Yet if any nation or kingdom refuses to serve King Nebuchadnezzar of Babylon or submit to his yoke, I will punish it with sword, famine, and plague, declares Yahweh. I will destroy them by his hand.

- **JER 29:11** (exilic promise — stiff `For` opener and em-dashes removed; doubled `אָנֹכִי` and `future and a hope` preserved):
  - **Before:** For I myself know the plans I am forming for you, declares Yahweh—plans for peace and well-being, not disaster—to bring you a hopeful future.
  - **After:** I myself know the plans I have for you, declares Yahweh. They are plans for peace and not disaster, to give you a future and a hope.

- **JER 31:22** (poetry, 4 lines / 3 `\n` exact match; filler `entirely` trimmed; protective-encirclement reading preserved per `exegetical_note`):
  - **Before:** How long will you hesitate and wander,\nO wayward daughter?\nFor Yahweh has created something entirely new on earth:\na woman will shelter and protect a warrior!
  - **After:** How long will you waver,\nwayward daughter?\nYahweh has created a new thing on earth:\na woman will shelter and protect a warrior.

- **JER 31:31–34** (**New Covenant anchor** — filler trimmed, `fathers`/`law within them`/`write it on their hearts`/`forgive their iniquity`/`remember their sin no more` aligned with Hebrew and `HEB 8:8–12`):
  - **31:31 Before:** “Look, the days are coming, declares Yahweh, when I will establish a new covenant with the house of Israel and the house of Judah.
  - **31:31 After:** “The days are coming, declares Yahweh, when I will make a new covenant with the house of Israel and the house of Judah.
  - **31:32 Before:** It will not be like the covenant I made with their ancestors on the day I took them by the hand to lead them out of the land of Egypt—a covenant they shattered, even though I was a faithful husband to them, declares Yahweh.
  - **31:32 After:** It will not be like the covenant I made with their fathers when I took them by the hand to lead them out of Egypt. They broke my covenant, though I was a husband to them, declares Yahweh.
  - **31:33 Before:** Rather, this is the covenant I will make with the house of Israel after those days, declares Yahweh: I will place my instruction deep within them and write it directly on their hearts. I will be their God, and they will be my people.
  - **31:33 After:** This is the covenant I will make with the house of Israel after those days, declares Yahweh. I will put my law within them and write it on their hearts. I will be their God, and they will be my people.
  - **31:34 Before:** No longer will anyone have to teach his neighbor or his brother, saying, ‘Come to know Yahweh,’ because every single one of them will already know me, from the least to the greatest, declares Yahweh. For I will forgive their wickedness and never remember their sins again.”
  - **31:34 After:** No longer will one teach his neighbor or his brother, saying, ‘Know Yahweh!’ All of them will know me, from the least to the greatest, declares Yahweh. I will forgive their iniquity and remember their sin no more.”

- **JER 33:15–16** (Righteous Branch oracle — tightened while keeping royal/messianic wording dignified and exact):
  - **33:15 Before:** When those days and that appointed time arrive, I will cause a righteous Branch to sprout from David’s line, and he will uphold justice and righteousness throughout the land.
  - **33:15 After:** In those days and at that time I will cause a righteous Branch to sprout for David. He will uphold justice and righteousness throughout the land.
  - **33:16 Before:** In those days Judah will be rescued, and Jerusalem will live in complete safety. And this is the name the city will be given: ‘Yahweh Is Our Righteousness.’
  - **33:16 After:** In those days Judah will be saved, and Jerusalem will dwell in safety. This is the name she will be called: ‘Yahweh Is Our Righteousness.’

- **JER 38:15** (conversational human dialogue with Zedekiah — natural curly-apostrophe contractions, crisp rhythm):
  - **Before:** Jeremiah replied to Zedekiah: “If I tell you the truth, will you not surely have me executed? And even if I give you advice, you will not listen to me anyway.”
  - **After:** Jeremiah answered Zedekiah: “If I tell you, won’t you kill me? And if I give advice, you won’t listen to me.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)` (chs 27–39):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_major_prophets.py JER` (M07 slice check):** **`0` errors, `0` warnings** across all assigned chapters 27–39 (note: 10 pre-existing errors and 3 warnings were reported exclusively in out-of-scope chapters 19–26 and left untouched).
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS — `src(H3068+H3069)=202`, `ODV=202`** (`0` deficits across all 345 verses).
- **`Sovereign Yahweh` (`אֲדֹנָי יְהוִה`, H136+H3069):** **2/2 exact match** (`32:17, 25`).
- **Glossary Terms Preserved:** `Yahweh of armies` (`23×`), `declares Yahweh` (`43×`), `This is what Yahweh says` (`32×`), `unfailing love` (`3×`), `remnant` (`1×`), `new covenant` (`1×`), `man of God` (`1×`).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says `):** `0`.
- **Contractions:** `9` verses (`37:13, 14, 19`; `38:5, 9, 14, 15, 19, 25`), ALL verified programmatically inside conversational human prose dialogue (`dq_depth > 0`), **0** in `is_poetry: true`, **0** in prophetic oracles, divine speeches, letters, or prayers.
- **Poetry `\n` Parity (`30:5–7, 10–24`; `31:2–22, 35–37`):** **42/42 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances, **0** negative depths, **0** unclosed chapter endings.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.85–2.57`** (strictly inside bounds; lowest is `38:4` at `34/40 = 0.850`).
- **Doctrinal & Anchor Verses Verified:** `JER 29:11–14`, `JER 31:3, 15, 22, 31–34`, `JER 33:14–16`, and `JER 38:28` preserved cleanly and faithfully.

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| JER 27:1 | Early in the reign of King Jehoiakim son of Josiah of Judah | בְּרֵאשִׁית מַמְלֶכֶת יְהוֹיָקִם בֶּן־יֹאושִׁיָּהוּ מֶלֶךְ יְהוּדָה | Early in the reign of King Zedekiah (or omit verse, per LXX) | WLC MT explicitly reads `Jehoiakim` though context (vv. 3, 12, 20; 28:1) is Zedekiah; Swete LXX omits v. 1. ODV follows MT faithfully. |
| JER 29:11 | plans for peace and not disaster, to give you a future and a hope | מַחְשְׁבוֹת שָׁלוֹם וְלֹא לְרָעָה לָתֵת לָכֶם אַחֲרִית וְתִקְוָה | plans for welfare and not harm, to give you an outcome and a hope | `שָׁלוֹם` spans peace/welfare/well-being; `אַחֲרִית וְתִקְוָה` is a hendiadys addressed corporately to the Babylonian exiles. |
| JER 31:3 | Yahweh appeared to them from afar | מֵרָחוֹק יְהוָה נִרְאָה לִי | Yahweh appeared to me from afar | MT reads 1cs `לִי` (“to me”); Swete LXX reads 3ms `לוֹ` (“to him”). ODV smooths the transition from v. 2 per `exegetical_note`. |
| JER 31:22 | a woman will shelter and protect a warrior | נְקֵבָה תְּסוֹבֵב גָּבֶר | a woman will surround / embrace a man | Classic crux; Polel `סָבַב` can denote protective encirclement (cf. Deut 32:10), courtship reversal, or domestic peace. Dynamic tier reflects protective encirclement as noted in `exegetical_note`. |
| JER 31:32 | though I was a husband to them | וְאָנֹכִי בָּעַלְתִּי בָם | so I disregarded / turned away from them | MT `בָּעַל` (“be husband/master to”); Swete LXX (`ἠμέλησα`) and Heb 8:9 reflect either variant `בחל` (“loathe”) or a different cognate nuance. |
| JER 33:16 | This is the name she will be called: ‘Yahweh Is Our Righteousness.’ | וְזֶה אֲשֶׁר־יִקְרָא־לָהּ יְהוָה צִדְקֵנוּ | This is the name he will be called (parallel 23:6) | MT 3fs `לָהּ` transfers the Davidic throne name of 23:6 directly onto redeemed Jerusalem. |
| JER 38:28 | When Jerusalem was captured— | וְהָיָה כַּאֲשֶׁר נִלְכְּדָה יְרוּשָׁלִָם | (omit trailing clause, per LXX) | Genuine incomplete temporal clause bridging into ch. 39 (resumed at 39:3 after the flashback of 39:1–2); justifies the sole retained em-dash. |

---

## Note-vs.-ODV Flags

None. Both `exegetical_note` entries that explicitly reference the `Dynamic` tier (`JER 31:3` speaker transition smoothing from v. 2 and `JER 31:22` protective-encirclement rendering *“a woman will shelter and protect a warrior”*) remain 100% consistent with the polished `ODV` text, as do `JER 31:33` (*“my law within them and write it on their hearts”*), `JER 31:34` (*“forgive their iniquity and remember their sin no more”*), `JER 33:15–16`, and `JER 38:28` (incomplete temporal clause em-dash).
