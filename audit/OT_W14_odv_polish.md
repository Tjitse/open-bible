# OT Batch W14 — `ODV` (`dynamic`) Polish Audit: Proverbs 21–31

- **Scope:** `json/ot/PRO/ch_21.json` through `ch_31.json` (`11` chapters, `331` verses, `328` `is_poetry: true`)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\WISDOM_glossary.json`
- **Source Hebrew:** `data\ot\PRO\ch_21.json`–`ch_31.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_21.json`–`ch_31.json`:

| State | SHA-256 |
|---|---|
| **Before** | `920e2e68b2700d2a277691f2304764da0f487a50c363e5ada26be22e467b2bd9` |
| **After** | `920e2e68b2700d2a277691f2304764da0f487a50c363e5ada26be22e467b2bd9` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 21 | 31 | 449 | 539 | 401 | -10.7% | -25.6% | 3 → 0 | 3 → 0 | 0 → 0 | 0 | 0 | 1.25–2.17 | 0 / 0 |
| 22 | 29 | 483 | 518 | 401 | -17.0% | -22.6% | 5 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.22–2.17 | 0 / 0 |
| 23 | 35 | 583 | 638 | 503 | -13.7% | -21.2% | 15 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.33–3.00 | 0 / 0 |
| 24 | 34 | 546 | 617 | 463 | -15.2% | -25.0% | 14 → 0 | 2 → 0 | 0 → 0 | 0 | 0 | 1.00–2.40 | 0 / 0 |
| 25 | 28 | 471 | 556 | 418 | -11.3% | -24.8% | 4 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.38–2.29 | 0 / 0 |
| 26 | 28 | 446 | 509 | 394 | -11.7% | -22.6% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.40–2.57 | 0 / 0 |
| 27 | 27 | 445 | 542 | 371 | -16.6% | -31.5% | 5 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.25–2.33 | 0 / 0 |
| 28 | 28 | 470 | 540 | 386 | -17.9% | -28.5% | 1 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.12–2.29 | 0 / 0 |
| 29 | 27 | 403 | 476 | 341 | -15.4% | -28.4% | 3 → 0 | 0 → 0 | 0 → 0 | 0 | 0 | 1.25–2.50 | 0 / 0 |
| 30 | 33 | 588 | 661 | 493 | -16.2% | -25.4% | 10 → 0 | 1 → 0 | 1 → 0 | 0 | 0 | 1.00–2.25 | 0 / 0 |
| 31 | 31 | 459 | 524 | 389 | -15.3% | -25.8% | 6 → 0 | 1 → 0 | 0 → 0 | 0 | 0 | 1.33–2.40 | 0 / 0 |
| **TOT** | **331** | **5,343** | **6,120** | **4,560** | **-14.7%** | **-25.5%** | **67 → 0** | **10 → 0** | **2 → 0** | **0** | **0** | **1.00–3.00** | **0 / 0** |

---

## 3. Notable Before / After Samples

- **PRO 22:6** (tightened to punchy proverbial cadence while preserving `עַל־פִּי דַרְכּוֹ`):
  - **Before:** “Guide a young person early down the path made for him,\nand he will not abandon it even in old age.”
  - **After:** “Train a youth in the path suited to him.\nEven in old age he will not leave it.”

- **PRO 24:15** (trimmed padding, preserved adverbial syntax matching note):
  - **Before:** “Do not lurk like a wicked bandit outside a righteous person’s home,\nand do not raid the place where he rests;”
  - **After:** “Do not lurk like a wicked man at a righteous man’s home.\nDo not raid his resting place.”

- **PRO 26:13** (restored locked Wisdom glossary term `sluggard`, removed bloat):
  - **Before:** “The lazy person makes excuses, “There is a fierce lion out on the road!\nA lion is prowling through the city streets!””
  - **After:** “The sluggard says, “A lion is on the road!\nA fierce lion prowls the open squares!””

- **PRO 27:10** (split 34w sentence into three crisp, memorable aphorisms):
  - **Before:** “Never abandon your own friend or your father’s longtime friend,\nand do not run to your brother’s house when disaster strikes;\na nearby neighbor is better in a crisis than a relative who lives far away.”
  - **After:** “Never forsake your friend or your father’s friend.\nDo not enter your brother’s house in disaster.\nBetter a nearby neighbor than a distant brother.”

- **PRO 27:17** (razor-sharp, preserves explicit `אִישׁ` + `רֵעֵהוּ`):
  - **Before:** “Just as iron sharpens iron,\none person sharpens the mind and character of another.”
  - **After:** “As iron sharpens iron,\nso a man sharpens his friend.”

- **PRO 30:4** (Agur’s cosmic riddle — tightened, vivid, dignified, exact 6-line parity):
  - **Before:** “Who has ever traveled up to heaven and back down?\nWho has captured the wind in his cupped hands?\nWho has bundled up the waters inside a cloak?\nWho has anchored every far edge of the earth?\nWhat is he called, and what name does his son bear?\nTell me, if you really know!”
  - **After:** “Who has climbed to heaven and come down?\nWho has cupped the wind in his hands?\nWho has wrapped the waters in a cloak?\nWho has fixed all the ends of the earth?\nWhat is his name, and what is his son’s name?\nTell me, if you know!”

- **PRO 30:19** (trimmed 32w sentence to 26w while preserving `גֶּבֶר` + `עַלְמָה` and exact 4-line parity):
  - **Before:** “the path of an eagle gliding through the sky,\nthe trail of a snake across a rock,\nthe course of a ship through the heart of the sea,\nand the mystery of a man with a young woman.”
  - **After:** “the way of an eagle in the sky,\nof a serpent on rock,\nof a ship at sea,\nand of a man with a young woman.”

- **PRO 31:30** (acrostic hymn climax — `vapor` and `fears Yahweh` locked, trimmed filler):
  - **Before:** “Charm can deceive, and outward beauty fades like vapor;\nyet a woman who fears Yahweh deserves true praise.”
  - **After:** “Charm deceives, and beauty fades like vapor.\nA woman who fears Yahweh deserves praise.”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("PRO", ch, src, tr)` (chs 21–31):** **PASS — `0` errors, `0` warnings** on every chapter.
- **Divine Name Lock (`Yahweh` per verse `>= count(H3068+H3069)`):** **PASS** (`H3068+H3069=22`, `ODV Yahweh=22`, `0` deficits).
- **All-caps `LORD`:** `0`.
- **Archaic `\bshall\b`:** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0` (down from `10`).
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Indeed,`, `Moreover,`, `Now it came to pass`, `And it happened that`):** `0`.
- **Contractions:** `0` across all `331` verses (`0` in poetry, `0` in aphorisms, `0` in prose headers).
- **Poetry `\n` Parity (`328` `is_poetry: true` verses):** **328/328 exact match** (`0` mismatches).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`1.00–3.00`** (strictly inside bounds on every verse).
- **Glossary & Charter §4.2/§4.3 anchors preserved:** `fear of Yahweh`, `Sheol`, `Abaddon`, `fool`, `scoffer`, `sluggard`, `unfailing love`, `righteousness`, `justice`, `blameless`, `integrity`, `upright`, `wisdom`, `understanding`, `discipline`, `knowledge`, `vapor`, explicit male nouns (`man`/`men`, `sons`, `brothers`, `fathers`), and key texts (`PRO 22:6`, `27:17`, `30:4–9`, `31:10–31`).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| PRO 22:6 | Train a youth in the path suited to him. | חֲנֹךְ לַנַּעַר עַל־פִּי דַרְכּוֹ | Train a child in the way he should go. | Idiomatic `עַל־פִּי דַרְכּוֹ` (“according to the measure/opening of his way”) admits either individualized bent/stage or proper moral path. |
| PRO 23:4 | Have the sense to know when to stop. | מִבִּינָתְךָ חֲדָל | Stop relying on your own cleverness. | Matches the `ODV` interpretation recorded in the `PRO 23:4` exegetical note (cf. 3:5). |
| PRO 24:22 | Who knows what ruin both of them may bring? | וּפִיד שְׁנֵיהֶם מִי יוֹדֵעַ | Who knows the ruin waiting for both of them? | Subjective genitive (“ruin dealt by Yahweh and the king”) matches `PRO 24:22` note; objective genitive targets dissenters and accomplices. |
| PRO 26:2 | a groundless curse comes back to its sender. | קִלְלַת חִנָּם לוֹ תָבֹא | a groundless curse will not alight. | Reflects Masoretic Qere `לוֹ` (“to him”) matching OAV/OLV; Ketiv `לֹא` (“not”) is widely followed in modern versions. |
| PRO 26:10 | Like an archer wounding all in sight, | רַב מְחוֹלֵל־כֹּל | Like a master who fashions everything, | Reads `רַב` as “archer” (BDB `רַב` III) matching the `PRO 26:10` exegetical note; alternative reads `רַב` as “great one / master.” |
| PRO 27:16 | or grasping oil with a bare right hand. | וְשֶׁמֶן יְמִינוֹ יִקְרָא | and his right hand cries out, “Oil!” | Obscure verb `יִקְרָא` (“calls/meets”); `grasping oil` captures the slippery-oil proverb sense smoothly. |
| PRO 30:31 | and a king leading his troops. | וּמֶלֶךְ אַלְקוּם עִמּוֹ | and a king against whom no one rises. | Hapax `אַלְקוּם` is analyzed either as “band of troops” (Arab. *al-qawm*) or negated “no rising up.” |
| PRO 31:10 | Who can find a woman of noble strength? | אֵשֶׁת חַיִל מִי יִמְצָא | Who can find a valiant wife? | `חַיִל` conveys vigor, competence, and moral valor (same idiom as Ruth 3:11); `coral` renders `פְּנִינִים` (often translated “rubies” or “jewels”). |

---

## Note-vs.-ODV Flags

- **`PRO 24:15` (minor wording delta only):** The `exegetical_note` cites `adverbially (‘like a wicked person,’ ODV)`. The polished `ODV` retains the exact adverbial syntax (`like a wicked man at a righteous man’s home`) while tightening `person` → `man` for masculine parallel clarity. No exegetical contradiction; note may optionally update its quoted phrase from `person` to `man` in a future note-sync pass.
- All other `4` notes mentioning `ODV`/`dynamic` (`23:4`, `24:22`, `25:22`, `26:10`) remain fully consistent with the polished `ODV` text.
