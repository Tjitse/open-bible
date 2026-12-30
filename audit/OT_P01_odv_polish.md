# OT Batch P01 ODV Polish Audit Report — Genesis 1–10

- **Scope:** `dynamic` (`ODV`) field ONLY across `json/ot/GEN/ch_01.json` through `ch_10.json` (267 verses)
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json` (146 total entries; 116 covering `GEN`)
- **Source Hebrew:** `data\ot\GEN\ch_01.json`–`ch_10.json`
- **Verifier:** `export_bible.audit_ot_chapter("GEN", ch, src, tr)` (`pipeline`)
- **Edits Applied:** 105 verses polished (100% `dynamic` only; UTF-8, `ensure_ascii=False, indent=2` + trailing newline)

---

## 1. Before / After Non-`dynamic` SHA-256

Computed across all 10 chapter JSONs with every verse’s `dynamic` key popped and serialized via `json.dumps(..., ensure_ascii=False, sort_keys=True)`:

| State | SHA-256 |
|---|---|
| **BEFORE** | `22f5481c651a52307640e8cef04b887eaf80b135d2650d8ffe17a56f3dcf2bb2` |
| **AFTER** | `22f5481c651a52307640e8cef04b887eaf80b135d2650d8ffe17a56f3dcf2bb2` |
| **Match** | **100% IDENTICAL** (zero changes to `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, or metadata) |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Vv | OLV w | ODV before | ODV after | Δ (after vs. before) | vs. OLV | `;` (b→a) | `—` (b→a) | `>=32w` (b→a) | Ratio min–max | `errs` / `warns` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| 1 | 31 | 736 | 702 | 695 | -7 | -5.6% | 6 → 0 | 11 → 0 | 3 → 0 | 1.08–2.44 | 0 / 0 |
| 2 | 25 | 621 | 579 | 568 | -11 | -8.5% | 3 → 0 | 5 → 0 | 3 → 0 | 1.30–2.40 | 0 / 0 |
| 3 | 24 | 656 | 654 | 635 | -19 | -3.2% | 4 → 0 | 2 → 0 | 5 → 0 | 1.25–2.25 | 0 / 0 |
| 4 | 26 | 573 | 600 | 572 | -28 | -0.2% | 7 → 0 | 2 → 0 | 2 → 0 | 0.94–2.20 | 0 / 0 |
| 5 | 32 | 494 | 482 | 474 | -8 | -4.0% | 1 → 0 | 0 → 0 | 0 → 0 | 0.90–2.00 | 0 / 0 |
| 6 | 22 | 529 | 529 | 508 | -21 | -4.0% | 5 → 0 | 10 → 0 | 2 → 0 | 1.00–2.12 | 0 / 0 |
| 7 | 24 | 533 | 512 | 490 | -22 | -8.1% | 2 → 0 | 7 → 0 | 2 → 0 | 1.05–2.08 | 0 / 0 |
| 8 | 22 | 546 | 492 | 487 | -5 | -10.8% | 1 → 0 | 5 → 0 | 1 → 0 | 1.00–2.56 | 0 / 0 |
| 9 | 29 | 617 | 605 | 587 | -18 | -4.9% | 6 → 0 | 6 → 0 | 2 → 0 | 1.11–2.33 | 0 / 0 |
| 10 | 32 | 448 | 455 | 444 | -11 | -0.9% | 1 → 0 | 4 → 0 | 0 → 0 | 0.88–2.56 | 0 / 0 |
| **Total** | **267** | **5,753** | **5,610** | **5,460** | **-150** | **-5.1%** | **36 → 0** | **52 → 0** | **20 → 0** | **0.88–2.56** | **0 / 0** |

*Every single chapter is now tighter than `OLV` (`-0.2%` to `-10.8%`; batch total `-5.1%`).*

---

## 3. Notable Before / After Samples

- **GEN 1:6** *(filler intensifier `vast` removed; glossary `expanse` preserved)*
  - **Before:** Then God said, “Let there be a vast expanse in the midst of the waters, separating water from water.”
  - **After:** Then God said, “Let there be an expanse in the midst of the waters, separating water from water.”
- **GEN 1:26** *(42w sentence split; `humanity`, `image`, `likeness`, `rule over` preserved)*
  - **Before:** Then God said, “Let us make humanity in our image, in our likeness, so that they may rule over the fish of the sea, the birds of the sky, the livestock, all the earth, and every creature that moves across the earth.”
  - **After:** Then God said, “Let us make humanity in our image, in our likeness. Let them rule over the fish of the sea, the birds of the sky, the livestock, all the earth, and every creature that moves across the earth.”
- **GEN 2:3** *(glossary alignment `set it apart as holy`; dignity preserved)*
  - **Before:** God blessed the seventh day and set it apart as sacred, because on that day he rested from all the work he had created and made.
  - **After:** God blessed the seventh day and set it apart as holy, because on that day he rested from all the work he had created and made.
- **GEN 3:17** *(48w poetic sentence broken into crisp cadence; exact 4 `\n` parity preserved; verbatim command quotation retained)*
  - **Before:** Then to Adam he said, / “Because you listened to your wife and ate from the tree about which I commanded you, ‘You must not eat from it,’ / the ground is cursed on your account; / through painful toil you will eat from it / all the days of your life.
  - **After:** Then to Adam he said, / “You listened to your wife and ate from the tree about which I commanded you, ‘You must not eat from it.’ / So the ground is cursed on your account. / Through painful toil you will eat from it / all the days of your life.
- **GEN 3:22** *(aposiopesis preserved using ellipsis `…` instead of em-dash; see Note-vs.-ODV Flags)*
  - **Before:** Then Yahweh God said, “Look, the man has become like one of us, knowing good and evil. And now, what if he reaches out his hand, takes from the tree of life as well, eats from it, and lives forever—”
  - **After:** Then Yahweh God said, “Look, the man has become like one of us, knowing good and evil. And now, what if he reaches out his hand, takes from the tree of life as well, eats from it, and lives forever…”
- **GEN 4:9** *(sole conversational human-dialogue contraction `don’t`; sharp tone fits Cain’s reply)*
  - **Before:** Then Yahweh asked Cain, “Where is your brother Abel?” “I do not know,” he replied. “Am I my brother’s guardian?”
  - **After:** Then Yahweh asked Cain, “Where is your brother Abel?” “I don’t know,” he replied. “Am I my brother’s guardian?”
- **GEN 4:15** *(stiff `Therefore,` smoothed while remaining faithful to MT `לָכֵן`)*
  - **Before:** Yahweh answered him, “Therefore, whoever kills Cain will suffer vengeance seven times over.” Then Yahweh put a mark on Cain so that no one who found him would kill him.
  - **After:** Yahweh answered him, “So anyone who kills Cain will suffer vengeance seven times over.” Then Yahweh put a mark on Cain so that no one who found him would kill him.
- **GEN 5:5, 8, 11, 14, 17, 20, 27, 31** *(`Altogether ... a total of` tautology trimmed while keeping ratios ≥ 0.90)*
  - **Before:** Altogether, Seth lived a total of 912 years, and then he died.
  - **After:** The days of Seth totaled 912 years, and then he died.
- **GEN 6:7** *(39w sentence split; fillers `deeply` and `ever` removed; em-dashes eliminated)*
  - **Before:** So Yahweh said, “I will wipe out humanity, whom I created, from the face of the ground—people and animals alike, along with crawling creatures and the birds of the sky—for I am deeply sorry that I ever made them.”
  - **After:** So Yahweh said, “I will wipe out humanity, whom I created, from the face of the ground. I will destroy people, animals, crawling creatures, and birds of the sky, for I regret that I made them.”
- **GEN 8:21** *(45w sentence split; semicolon eliminated; `Yahweh` lock and `pleasing aroma` preserved)*
  - **Before:** Yahweh breathed in the pleasing aroma, and Yahweh resolved in his heart, “I will never again curse the ground on humanity’s account, even though every human heart inclines toward evil from youth; never again will I strike down all living things, as I just did.
  - **After:** Yahweh breathed in the pleasing aroma and resolved in his heart, “I will never again curse the ground on humanity’s account, even though every human heart inclines toward evil from youth. Never again will I strike down all living things, as I just did.
- **GEN 9:2** *(40w sentence trimmed & split; semicolon eliminated)*
  - **Before:** Every wild animal on the earth, every bird in the sky, every creature that moves along the ground, and all the fish of the sea will live in fear and dread of you; they have been placed into your hands.
  - **After:** Every wild animal on earth, every bird in the sky, every creature on the ground, and every fish in the sea will fear you. They have been placed into your hands.
- **GEN 10:8** *(tightened from 20w to 15w while preserving `הֵחֵל לִהְיוֹת` and `mighty warrior`)*
  - **Before:** Cush also became the father of Nimrod, who was the first to gain renown as a mighty warrior on earth.
  - **After:** Cush also fathered Nimrod, who was the first to become a mighty warrior on earth.

---

## 4. Verifier & Gate Results

| Check | Result | Threshold / Requirement |
|---|---|---|
| `export_bible.audit_ot_chapter("GEN", ch, src, tr)` | **0 errs, 0 warns** (all 10 chapters) | `errs=[], warns=[]` |
| Non-`dynamic` SHA-256 | **MATCH** (`22f5481c...f3dcf2bb2`) | 100% identical |
| Ratio band (`len(dynamic.split()) / max(tok, 1)`) | **0.88–2.56** | Strictly `[0.85, 4.20]` |
| Semicolons (`;`) | **0** (down from 36) | `0` |
| Em-dashes (`—`) | **0** (down from 52) | `0` |
| Sentences `>= 32` words | **0** (down from 20) | `0` |
| Outer `“ ”` / nested `‘ ’` quote balance | **0 issues** (`3:1`, `3:3`, `3:17` nested pairs balanced) | 100% balanced |
| Straight ASCII quotes (`"` / `'`) | **0** | `0` |
| Single brackets (`[...]`) | **0** | `0` |
| Markdown italics (`*` / `_`) | **0** | `0` |
| Unicode NFC clean | **0 issues** | 100% NFC |
| Divine Name lock (`H3068`/`H3069` → `Yahweh`) | **0 missing** | Every source verse |
| All-caps `LORD` | **0** | `0` |
| Poetry `\n` parity (`is_poetry: true`) | **0 mismatches** (`1:27`, `2:23`, `3:14–19`, `4:23–24`, `8:22`, `9:6`, `9:25–27`) | Exact match with `literary` |
| Contractions check | **1** (`don’t`, `GEN 4:9` conversational human dialogue only) | Uncontracted outside conversational human dialogue |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| GEN 1:2 | `the Spirit of God was hovering` | וְרוּחַ אֱלֹהִים מְרַחֶפֶת | `a mighty wind from God swept over` | `רוּחַ` spans ‘Spirit,’ ‘breath,’ and ‘wind’; glossary locks `Spirit of God`. |
| GEN 2:6 | `an underground spring would rise up` | וְאֵד יַעֲלֶה מִן־הָאָרֶץ | `a mist would rise up` | Hapax-like `אֵד` (also Job 36:27): BDB gives ‘mist,’ while LXX `πηγή` and Akkadian `edû` favor subterranean spring (cited explicitly in note). |
| GEN 3:15 | `He will crush your head, / and you will strike his heel.` | הוּא יְשׁוּפְךָ רֹאשׁ וְאַתָּה תְּשׁוּפֶנּוּ עָקֵב | `He will strike your head, / and you will strike his heel.` | Both cola repeat the same rare verb `שׁוּף`; `crush` vs. `strike` conveys the lethal asymmetry while preserving singular `offspring` and `he`. |
| GEN 3:16 | `Yet your desire will be for your husband` | וְאֶל־אִישֵׁךְ תְּשׁוּקָתֵךְ | `Your longing will be for your husband` (or `Your turning…`, LXX) | Rare `תְּשׁוּקָה` (3× OT) echoes `4:7` (desire for mastery) and Song `7:11` (relational longing). |
| GEN 4:1 | `With Yahweh’s help, I have brought forth a man!` | קָנִיתִי אִישׁ אֶת־יְהוָה | `I have gained a man, namely Yahweh` (taking `אֶת` as direct-object marker) | Cooperative `אֶת` (‘with [the help of]’) aligns with LXX `διὰ τοῦ θεοῦ` and context. |
| GEN 4:15 | `So anyone who kills Cain…` | לָכֵן כָּל־הֹרֵג קַיִן | `Not so! Anyone who kills Cain…` (reading unpointed `לֹא כֵן`) | MT points `לָכֵן` (‘therefore’ / ‘so’); LXX, Peshitta, and Vulgate read `לֹא כֵן` (‘not so’). |
| GEN 6:3 | `My Spirit will not remain in humanity forever` | לֹא־יָדוֹן רוּחִי בָאָדָם לְעֹלָם | `My Spirit will not contend with humanity forever` | Hapax `יָדוֹן` is read as ‘remain/abide’ (LXX/Vulgate) or linked to `דִּין` (‘contend/strive/judge’). |
| GEN 10:11 | `From that land he expanded into Assyria` | מִן־הָאָרֶץ הַהִוא יָצָא אַשּׁוּר | `From that land Asshur went out` | Both Nimrod-as-subject (directional `אַשּׁוּר`, cf. Mic 5:5) and `Asshur`-as-subject (LXX, Vulgate) are grammatically viable. |

---

## Note-vs.-ODV Flags

1. **GEN 3:22:** The existing `exegetical_note` states: *“Syntactically, the speech breaks off abruptly in dramatic Hebrew aposiopesis after וְעַתָּה פֶּן (‘And now, lest…—’, preserved across all three tiers with an em-dash)…”* To satisfy the batch `0 —` punctuation target while keeping the abrupt Hebrew aposiopesis intact, `ODV` now closes with a curly ellipsis (`…`) instead of an em-dash (`—`). `exegetical_note` was left untouched per preservation rules.

All other `ODV`-referencing notes in Genesis 1–10 (`2:4`, `2:6`, `3:15`, `8:20`, `8:21`, `9:13`, `9:20`, `9:26`, `10:9`, `10:16`) remain fully consistent with the polished `ODV` text.
