# Pass 2B: Literary, Register & Clean-Room Audit — 1 Kings (`1KI`) Chapters 1–3

- **Scope:** `json/ot/1KI/ch_01.json` – `ch_03.json` (`127` prose verses)
- **Status:** Complete — **`35` surgical edits across `33` verses** (`ch_01`: 19 edits / 18 vv; `ch_02`: 9 edits / 8 vv; `ch_03`: 7 edits / 7 vv)
- **Pipeline Verification:** `audit_ot_chapter` returned `([], [])` (`0` errors, `0` warnings) on chapters `1`, `2`, and `3`
- **`auditor_model`:** `""` preserved across all 3 chapters (ready for Pass 3 stamp)

---

## 1. Key Findings & Remediation Summary

1. **`OLV` `behold` Removal (`11` edits; `13` occurrences → `0`):** Eliminated all residual `behold` / `Behold` in `OLV` across `11` verses (`1:14, 18, 22, 25, 42, 51`; `2:8, 39`; `3:12` [×2], `3:15`, `3:21` [×2]), replacing each with natural, vivid literary equivalents faithful to Hebrew `הִנֵּה` / `וְהִנֵּה`.
2. **Clean-Room Freshness & Cadence Polish (`17` edits):** Broke lingering KJV/ESV-adjacent phrasing and tightened repetitive prose across `OLV` (`1:1, 5, 6, 12, 21, 23, 40`; `2:2, 4, 5, 16, 20, 23`; `3:2, 9`) while sharpening `ODV` conversational naturalness (`2:5`, `3:13`).
3. **Apparatus Capitalization (`7` edits):** Capitalized sentence-start `key term` / `key terms` → `Key term` / `Key terms` in `exegetical_note` (`1:8, 10, 29, 34, 42, 46`; `3:4`).

---

## 2. Itemized Surgical Edits

### Chapter 1 (`ch_01.json` — `19` edits / `18` vv)

| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `1:1` | `OLV` | `Now King David was old and advanced in years, and although they covered him with bedclothes, he could not get warm.` | `Now King David had grown old and advanced in years; though they draped coverings over him, he could not grow warm.` | Break ESV-echo opening cadence |
| `1:5` | `OLV` | `…exalted himself, saying, “I will be king.” So he provided for himself chariots and horsemen, and fifty men to run before him.` | `…exalted himself, proclaiming, “I will be king.” So he equipped himself with chariots and horsemen, and fifty runners to go before him.` | Break ESV-echo cadence |
| `1:6` | `OLV` | `Moreover, he was also a very handsome man, and he had been born next after Absalom.` | `Moreover, he was a remarkably handsome man, born next after Absalom.` | Trim redundant `Moreover … also` |
| `1:8` | `NOTE` | `key term הַגִּבּוֹרִים` | `Key term הַגִּבּוֹרִים` | Sentence-start capitalization |
| `1:10` | `NOTE` | `. key term הַגִּבּוֹרִים` | `. Key term הַגִּבּוֹרִים` | Sentence-start capitalization |
| `1:12` | `OLV` | `Now therefore, come, let me give you counsel, so that you may save your own life…` | `Now come, let me offer you counsel, that you may safeguard your own life…` | Break ESV cadence |
| `1:14` | `OLV` | `Behold, while you are still speaking there with the king, I myself will come in after you…` | `Even while you are still speaking there with the king, I will enter behind you…` | Remove `Behold` (`OLV` lock) |
| `1:18` | `OLV` | `And now, behold, Adonijah has become king, and now, my lord the king…` | `And now, look—Adonijah has become king, and now, my lord the king…` | Remove `behold`; retain doubled `now` |
| `1:21` | `OLV` | `…will be counted as offenders.”` | `…will be branded as offenders.”` | Break KJV/ESV wording |
| `1:22` | `OLV` | `And behold, while she was still speaking with the king, Nathan the prophet arrived.` | `Even as she was still speaking with the king, Nathan the prophet arrived.` | Remove `behold` (`OLV` lock) |
| `1:23` | `OLV` | `When he came before the king, he bowed before the king with his face to the ground.` | `When he entered the king’s presence, he bowed low before him with his face to the ground.` | Eliminate repeated `before the king` |
| `1:25` | `OLV` | `; and behold, they are eating and drinking before him and saying, ‘Long live King Adonijah!’` | `; and even now they are eating and drinking in his presence and crying, ‘Long live King Adonijah!’` | Remove `behold` (`OLV` lock) |
| `1:29` | `NOTE` | `! key terms פָּדָה` | `! Key terms פָּדָה` | Sentence-start capitalization |
| `1:34` | `NOTE` | `. key term שׁוֹפָר` | `. Key term שׁוֹפָר` | Sentence-start capitalization |
| `1:40` | `OLV` | `…so that the earth seemed to split open at their roar.` | `…so that the very earth split open at their roar.` | Match MT hyperbolic force |
| `1:42` | `OLV` | `While he was still speaking, behold, Jonathan the son of Abiathar the priest arrived.` | `While he was still speaking, Jonathan the son of Abiathar the priest suddenly appeared.` | Remove `behold` (`OLV` lock) |
| `1:42` | `NOTE` | `. key terms חַיִל` | `. Key terms חַיִל` | Sentence-start capitalization |
| `1:46` | `NOTE` | `. key term כִּסֵּא` | `. Key term כִּסֵּא` | Sentence-start capitalization |
| `1:51` | `OLV` | `“Behold, Adonijah fears King Solomon; indeed, he has taken hold of the horns of the altar,` | `“Adonijah fears King Solomon; look, he has grasped the horns of the altar,` | Remove `Behold`; crisp diction |

### Chapter 2 (`ch_02.json` — `9` edits / `8` vv)

| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `2:2` | `OLV` | `“I am about to go the way of all the earth. Be strong, therefore, and show yourself a man,` | `“I am about to tread the way of all the earth. Be strong, therefore, and stand firm as a man,` | Break ESV-echo farewell cadence |
| `2:4` | `OLV` | `‘If your sons take care of their way, to walk before me in faithfulness with all their heart and with all their soul,’` | `‘If your sons keep watch over their way, walking before me in faithfulness with all their heart and all their soul,’` | Sharper rendering of `שָׁמַר` + rhythm |
| `2:5` | `OLV` | `Moreover, you also know what Joab…` | `Moreover, you know what Joab…` | Trim redundant `Moreover … also` (preserves sg. `sandal`) |
| `2:5` | `ODV` | `Furthermore, you well know what Joab…` | `You also know very well what Joab…` | Natural contemporary transition (preserves `wartime blood`) |
| `2:8` | `OLV` | `And behold, there is with you Shimei the son of Gera, the Benjaminite from Bahurim, who cursed me…` | `Remember too that Shimei the son of Gera, the Benjaminite from Bahurim, is still with you—he who cursed me…` | Remove `behold` (`OLV` lock) |
| `2:16` | `OLV` | `“And now I have one request to ask of you; do not refuse me.”` | `“And now I have one request to make of you; do not refuse me.”` | Avoid tautological `request to ask` |
| `2:20` | `OLV` | `“I have one small request to ask of you; do not refuse me.”` | `“I have one small request to make of you; do not refuse me.”` | Parallel polish matching `2:16` |
| `2:23` | `OLV` | `“May God do so to me and more also, if Adonijah has not spoken this word at the cost of his own life!` | `“May God deal so with me, and even more, if Adonijah has not spoken this word at the price of his own life!` | Break KJV/ESV oath cliché |
| `2:39` | `OLV` | `“Behold, your slaves are in Gath,”` | `“Look, your slaves are in Gath,”` | Remove `Behold` (preserves `slaves` lock) |

### Chapter 3 (`ch_03.json` — `7` edits / `7` vv)

| Ref | Field | Before | After | Rationale |
|---|---|---|---|---|
| `3:2` | `OLV` | `…for the name of Yahweh until those days.` | `…for the name of Yahweh up to that time.` | Smoother cadence |
| `3:4` | `NOTE` | `. key term עֹלוֹת` | `. Key term עֹלוֹת` | Sentence-start capitalization |
| `3:9` | `OLV` | `…for who is able to govern this great people of yours?”` | `…for who is able to govern this weighty people of yours?”` | Preserve `הַכָּבֵד` richness; differentiate from `ODV` `vast` |
| `3:12` | `OLV` | `behold, I now do according to your word. Behold, I give you a wise and discerning heart…` | `I now act according to your word—yes, I bestow on you a wise and discerning heart…` | Remove double `behold`; preserve performative present qatal |
| `3:13` | `ODV` | `Moreover, I am giving you what you did not ask for—both wealth and honor—` | `I am also giving you what you did not ask for—both wealth and honor—` | Replace stiff `Moreover` in `ODV` |
| `3:15` | `OLV` | `Then Solomon awoke, and behold, it was a dream. He came to Jerusalem` | `Then Solomon awoke, and found that it was a dream. He returned to Jerusalem` | Remove `behold` (`OLV` lock) |
| `3:21` | `OLV` | `When I rose in the morning to nurse my child, behold, he was dead! But when I looked at him closely in the morning light, behold, he was not the son whom I had borne.”` | `When I rose in the morning to nurse my child, there he lay, dead! But when I examined him closely in the morning light, I saw that he was not the son whom I had borne.”` | Remove double `behold`; dramatic immediacy |

---

## 3. Hard-Lock & Hygiene Verification Matrix

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter('1KI', c, ...)` for `c in (1,2,3)` | `1 ([], [])`, `2 ([], [])`, `3 ([], [])` |
| `auditor_model` | `""` on `ch_01`, `ch_02`, `ch_03` |
| `is_poetry` / `\n` | `false` / `0` across all `127` vv |
| `H3068` (`28×`: ch 1 `6`, ch 2 `17`, ch 3 `5`) + `H3069` (`2:26`) | `OAV` `YHWH` (`6/18/5`), `OLV`/`ODV` `Yahweh` (`6/18/5`); `2:26` `Lord YHWH` / `the Lord Yahweh` / `Sovereign Yahweh`; `0` `LORD` |
| `Sheol` (`2:6, 2:9`) | Strictly `Sheol` across all 3 tiers (`0` `hell`/`grave`) |
| Pass 2A locks (`1:2`, `2:3`, `2:5`, `2:6`, `2:39–40`, `3:6`, `3:26`) | `100%` intact |
| `K/Q` notes (`1:27, 37, 47; 2:24`) | `4/4` follow *Qere*, cite `Ketiv` + `Qere` |
| `OLV` & `ODV` `behold` / `ODV` `shall` / contractions / single `[...]` | `0` / `0` / `0` / `0` |
| Curly quotes / ASCII quotes / stray `*`/`_` / doubled words | 100% balanced / `0` / `0` / `0` |
| Public note leaks (`4Q54`, filenames, raw XML/JSON/OSHB tags) | `0` |
