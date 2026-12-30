# Pass 2B Literary / Clean-Room Audit — Job (`JOB`) Chapters 26–28

- **Scope:** `JOB 26–28` (`65` verses, `476` WLC/OSHB tokens; `2` prose intros, `63` poetic verses, incl. the Ch. 28 Wisdom Hymn)
- **Role:** Pass 2B Literary / Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Files Edited:** `translations/ot/JOB/ch_26.json`, `ch_27.json`, `ch_28.json` (`62` verses touched, `64` tier cells polished; `0` changes to `OAV` or Pass 2A notes)
- **Result:** **PASS** — de-echoed verbatim/near-verbatim KJV/ESV/NIV phrasing across `OLV` (with `2` crisp `ODV` tightening edits), restored key Hebrew Leitwort architecture in Ch. 28 (`מָקוֹם` `place` 5×, `חָקַר` `probe` vv. 3/27, `עָלַם` `hidden` vv. 11/21, A–B–B'–A' chiasm vv. 16–19, and `shunning evil` linking `28:28` directly to `1:1, 8; 2:3`), and preserved **all** Pass 2A fixes and hard locks.

---

## 1. Automated Gate & Hard-Lock Verification

| Gate / Hard Lock | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", ch, src, tr)` | `26: ([], [])`, `27: ([], [])`, `28: ([], [])` |
| `verify_wisdom.verify_range("JOB", range(26, 29))` | `0` non-auditor issues (`missing auditor_model` ×3 only), `warnings: []`, `auditor_model == ""` |
| Prose vs. poetry & `\n` parity | `2` prose (`26:1, 27:1`, `0` `\n`), `63` poetry (`100%` 3-tier `\n` parity) |
| Divine names | `H3068=0`, `H3069=0`, `H3050=0`, `0` `LORD`; sole `H136` (`28:28`) → `Lord` in OAV/OLV/ODV |
| Locked underworld / cosmic terms | `26:6` `Sheol` + `Abaddon`; `28:22` `Abaddon`; `26:12` `Rahab`; `26:13` `fleeing serpent`; `26:5` `shades` / `spirits of the dead`; `27:5` `integrity` |
| *Ketiv/Qere* | `3/3` vv, `4/4` pairs (`26:12`, `26:14 [2×]`, `27:15`), Qere in primary tiers (`26:14` `mighty deeds` plural in both `OLV`/`ODV`) |
| Pass 2A fixes preserved | `27:23` `ODV` verbatim (`People clap their hands in mockery at him,\nand hiss him out of his own home.`); all `5` Pass 2A `exegetical_note` fixes (`26:9, 26:14, 27:9, 28:26, 28:28`) untouched |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` meta-language |
| Word-ratio window `[0.85, 4.20]` | Min `1.00` (`26:1` `ODV`, `3/3`); max **`3.60`** (`27:7` `ODV`, `18/5` — lowered from `3.80` watchlist) |

---

## 2. Highlighted Literary & Clean-Room De-Echoing Edits

### Chapter 26 — Sarcastic Rebuke & Cosmic Hymn (`13` vv / `14` cells)
- **`26:2–4` (`OLV`):** De-echoed ESV-like *“How you have helped…” / “With whose help have you uttered…”* into crisp, parallel sarcasm (*“What help you have lent…” / “What counsel you gave…” / “By whose aid did you speak…”*), preserving glossary-locked `sound wisdom` (`26:3`, `H8454`).
- **`26:5–11` (`OLV`):** Broke verbatim/near-verbatim echoes in `26:6` (`Sheol stands naked before him; / no covering veils Abaddon.`), `26:7` (`stretches the north across the empty void; / he suspends the earth over nothingness.`), `26:8` (`bundles the waters inside his dense clouds, / yet no cloud tears open beneath their weight.` — also fixed trailing `;` → `.`), `26:9` (`unfurling his cloud`), `26:10` (`traced a set horizon`), and `26:11` (`rock, / and stand stunned`).
- **`26:12` (`OLV`):** De-echoed verbatim ESV clone (*“By his power he stilled the sea; by his understanding he shattered Rahab”*) → `With his might he calmed the sea; / with his understanding he crushed Rahab.`
- **`26:13` (`OLV`):** Freshened line 1 (`His breath swept the heavens clear;`) while keeping hard-locked `fleeing serpent`.
- **`26:14` (`OLV` + `ODV`):** Re-cadenced the tricolon cleanly (`Look, these are only the fringes of his ways; / what a faint whisper of a word we hear of him! / And the thunder of his mighty deeds—who can fathom it?`) and updated `ODV` `mighty power` → `mighty deeds` to reflect the Qere plural `גְּבוּרוֹתָיו`.

### Chapter 27 — Oath of Integrity & Ruin of the Wicked (`22` vv / `22` cells)
- **`27:1` (`OLV`):** `Then Job raised his discourse once more and said:` (literal to `שְׂאֵת`, distinct from ESV *“again took up”*).
- **`27:2–6` (`OLV`):** Eliminated heavy ESV overlap in `27:2` (`stripped me of justice, / … embittered my soul—`), `27:3` (`own breath … God’s spirit`), `27:4` (`voice injustice, / … murmur deceit.`), `27:5` (`Never may I declare you in the right! / Until I die, I will not yield my integrity.`), and `27:6` (`I hold firm to my righteousness and will not release it; / my heart lays no reproach on any of my days.`).
- **`27:7–12` (`OLV`):** Tightened `27:7` from `19/5 (3.80)` to `13/5 (2.60)` (`May my enemy fare like the wicked, / and whoever opposes me like the unjust!`); de-echoed verbatim ESV clones in `27:9` (`heed his outcry / when trouble falls on him`), `27:10` (`find delight … / or call to God in every hour`), and `27:11` (`about God’s own hand; / what lies with the Almighty I will not hide.`), plus crisp refreshes in `27:8, 27:12`.
- **`27:14–23` (`OLV`; `27:13` clean, `27:23 ODV` untouched):** De-echoed `27:14–18`, preserved staccato MT Niphal in `27:19` (`Rich he lies down, yet goes ungathered; / he opens his eyes—and he is gone.`), restored literal `גָּנַב` in `27:20` (`steals him away`), eliminated `is gone` echo between `27:19` and `27:21` (`and he vanishes;`), and sharpened `27:22–23` (`bolts in flight`, `claps its palms in derision`).

### Chapter 28 — Hymn to Wisdom (`27` vv / `28` cells)
- **Mining Stanza (`28:1–11` `OLV`):** Tuned for taut, percussive craft (`28:1` `Yes, silver has a mine, / and gold a place for refining.`; `28:2` `Iron is pulled from the dust, / and copper poured molten from stone.`; `28:3–5` `They set a bound… / They drive a shaft… / From the earth rises bread, / yet below it is torn up as though by fire.`), anchored `28:6` with Leitwort `place`, tightened `28:7–8` (`never glimpsed it`, `fierce lion stalked across it`), and unified `28:9–11` as a continuous sentence (`Against hard flint the miner sets his hand, …; / he splits open channels through the crags; …; / he binds the streams from trickling in, / and draws what lies hidden into light.`).
- **Refrain Architecture & `מָקוֹם` Leitwort (`28:1, 6, 12, 20, 23`):** All `5` occurrences of `מָקוֹם` lock onto **`place`** in `OLV`; paired refrains sing cleanly (`Yet where can wisdom ever be found? / Where is the place of understanding?` ↔ `From where, then, does wisdom come? / Where is the place of understanding?`).
- **Gem Catalogue & Chiasm (`28:14–19` `OLV`; `28:13` clean):** De-echoed `28:14` (`“Not within me,” / … “Not here with me.”`) and `28:15`, and locked the Hebrew **A–B–B'–A' chiastic frame** across `28:16–19` (`cannot be priced` / `cannot match it` / `cannot match it` / `cannot be priced`) while honoring `Cush`, `lapis lazuli`, and `winning wisdom outweighs pearls`.
- **Creator’s Secret & Finale (`28:20–28` `OLV` + `28:28 ODV`):** Linked `28:21` `hidden` back to `28:11` (`עָלַם`); differentiated `28:22` `Abaddon and Death confess,` from `28:14` `replies`; distilled `28:23` to stark simplicity (`God understands its way; / he alone knows its place.`); de-echoed `28:24–26` (`assigned … gauged`, `gave the rain its fixed decree, / and the thunderbolt its course,`); linked `28:27` `probed it deep` directly back to `28:3` `they probe` (`חָקַר`); aligned `28:28 OLV` **`shunning evil`** verbatim with Yahweh’s own description of Job in `1:1, 8; 2:3` (`shunned`/`shuns evil`), keeping sole `H136` → **`Lord`**; tightened `28:28 ODV` (`true understanding` → `understanding`).

---

## 3. Sign-Off Readiness

All `3` chapters (`65` vv, `476` tokens) pass `export_bible.audit_ot_chapter`, `verify_wisdom.verify_range`, and every clean-room, poetic, and Pass 2A preservation gate. **`auditor_model` remains `""` for Pass 3.**
