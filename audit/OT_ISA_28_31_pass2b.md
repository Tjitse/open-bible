# Pass 2B Literary & Clean-Room Audit Report — Isaiah (`ISA`) Chapters 28–31

- **Scope:** `ISA 28:1–31:9` (`4` chapters, `95` verses, `1,354` WLC/OSHB tokens)
- **Role:** Pass 2B Literary / Clean-Room Auditor
- **Governance:** `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, `data/ot/glossary_major_prophets.json`
- **Files Edited:** `translations/ot/ISA/ch_28.json`–`ch_31.json` (**`95` surgical `OLV` edits** — `ch_28: 29`, `ch_29: 24`, `ch_30: 33`, `ch_31: 9`). Zero `OAV`, `ODV`, or `exegetical_note` Pass 2A fixes altered.
- **`auditor_model`:** `""` (left blank intentionally across all `4` chapters for Pass 3)

---

## 1. Automated Gate & Hard-Lock Verification

| Gate | Target / Ground Truth | Verified Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` (`28..31`) | `([], [])` × 4 | `([], [])` × 4 | **PASS** |
| `verify_major_prophets.py` non-auditor issues (`ISA 28–31`) | `0` issues, `0` warnings | `0` issues, `0` warnings (only expected `missing auditor_model` × 4) | **PASS** |
| `auditor_model` | `""` × 4 | `""` × 4 | **PASS** |
| Poetry & `\n` Parity | `95/95` `is_poetry: true`, exact `\n` parity | `95/95` exact | **PASS** |
| `H3068` (`יְהוָה`) | `27` (`28: 5`, `29: 5`, `30: 11`, `31: 6`) | `27/27` (`YHWH` / `Yahweh` / `Yahweh`) | **PASS** |
| `H3069` (`אֲדֹנָי יְהוִה`) | `3` (`28:16`, `28:22`, `30:15`) | `3/3` (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) | **PASS** |
| Total Tetragrammaton / `LORD` | `30` exact; `0` all-caps `LORD` | `30/30`; `0` `LORD` | **PASS** |
| `H7585` (`שְׁאוֹל`) | `2` (`28:15`, `28:18`) | `2/2` `Sheol` across all `3` tiers | **PASS** |
| Masoretic *Ketiv/Qere* | `5` vv / `6` pairs (`28:15 [2×], 29:11, 30:5, 30:32, 30:33`) | `5/5` follow *Qere*; *Ketiv* preserved in notes | **PASS** |
| Pass 2A Fixes Preserved | `30:6` `ODV` `fiery serpents`; `30:33` `ODV` `abundant wood`; `29:13, 30:1, 30:14` notes | `5/5` verified verbatim intact | **PASS** |
| Typography & Quote Balance | `0` ASCII quotes; `100%` balanced curly quotes | `0` ASCII; `12/12` streams `final=0, max=1` | **PASS** |
| `OLV`/`ODV` Register Bans | `0` `behold`, `0` `shall`, `0` contractions, `0` `[...]`, `0` archaic pronouns/verbs | `0` / `0` / `0` / `0` / `0` | **PASS** |
| Hygiene & Meta-Language | `0` doubled words, `0` stray `*`/`_`, `0` meta terms (`locked`, `primary tiers`, `WLC tokens`, `OAV`/`OLV`/`ODV`) | `0` / `0` / `0` | **PASS** |
| Word Ratios | `[0.85, 4.20]` | **`[1.25, 4.00]`** (`30:9 OLV` – `28:26 ODV`) | **PASS** |

---

## 2. Spotlight Clean-Room De-Echoes & Morphological Sharpening

- **`ISA 28:10, 13` (Echo Parity):** Replaced KJV/ESV *"precept upon precept... line upon line... a little here, a little there"* with crisp, staccato, identical refrain matching Hebrew `זְעֵיר שָׁם` (`there... there`, not `here... there`): *“mandate on mandate, mandate on mandate, / measure on measure, measure on measure, / a little there, a little there!”* (`28:10` ↔ `28:13`).
- **`ISA 28:15–18` (Covenant with Death & Cornerstone):** De-echoed near-verbatim ESV cadence while preserving `Sheol` (`28:15, 18`), `Lord Yahweh` (`28:16`), and *Ketiv/Qere* (`28:15`): *“cut a covenant with Death, / and forged a pact with Sheol; / when the rushing scourge sweeps through…”* (`28:15`); *“Therefore the Lord Yahweh declares: / ‘Look, I have laid a stone in Zion— / a tested stone, a prized cornerstone, a firmly set foundation; / the one who trusts will never flee in panic.’”* (`28:16`); *“measuring cord / plumb weight / scour away the shelter of falsehood”* (`28:17`); *“erased / will not hold / crush you into trampled ground”* (`28:18`).
- **`ISA 29:1–4` (Ariel Oracle):** De-echoed ESV template with bold prophetic diction and exact wordplay: *“town where David pitched camp… let your pilgrimage feasts turn their wheel!”* (`29:1`); *“sighing and sobbing”* echoing `taʾăniyyâ waʾăniyyâ` + *“altar hearth”* (`29:2`); *“pitch camp in a ring… siege ramparts”* (`29:3`); *“Abased, you will murmur… ghost from the soil… speech will chirp”* (`29:4`).
- **`ISA 29:9` & `31:6` (MT Enallage Restored):** Corrected `OLV` where draft echoed ESV smoothing:
  - `29:9`: Restored MT **3cp perfect** *“They are drunk—though not from wine; / they stagger—though not from strong drink!”* (replacing draft imperatives *“Be drunk… stagger…”*) to match `OAV`/`ODV` and MT.
  - `31:6`: Restored MT **2cp→3cp shift** *“Turn back to the One from whom they so deeply defected, / O children of Israel!”* to match `OAV` and the `31:6` note.
- **`ISA 29:13–14` (Lip-Service & Wonder):** Preserved MT **sg→pl shift** (*“its mouth / its lips / its heart”* → *“their fear”*) with zero ESV echo: *“mere human precept drilled by rote”* (`29:13`); *“wonder upon striking wonder! / The wisdom of its wise will perish, / and the insight of its discerning will hide itself away.”* (`29:14`, active Hithpael).
- **`ISA 30:7` (Rahab Nickname):** Eliminated verbatim ESV *“Rahab who sits still”* → ***“Rahab the Idle.”***
- **`ISA 30:11` ↔ `30:21` (Road Inclusio):** Linked Judah’s rebellion (*“Step off that road, swerve clear of that path”*, `30:11`) directly to Yahweh’s guiding voice (*“Here lies the road—travel it!”*, `30:21`), eliminating verbatim ESV *“This is the way, walk in it.”*
- **`ISA 30:15` (Quiet Trust):** Eliminated verbatim ESV while locking `Lord Yahweh` and `Holy One of Israel`: *“For the Lord Yahweh, the Holy One of Israel, declared: / ‘By turning back and resting calm you will be saved; / in stillness and steady trust lies your strength’— / yet you refused!”*
- **`ISA 30:18–20` (Grace & Teacher):** De-echoed verbatim ESV in `30:18` (*“waits to show you favor / rises high to hold you in mercy… blessed are all who wait on him!”*, preserving `חָכָה` inclusio); preserved Hebrew prophetic perfect in `30:19` (*“he has answered you”*) and rare hapax `יִכָּנֵף` in `30:20` (*“withdraw into a corner no longer”*).
- **`ISA 31:1–5` (Egypt’s Flesh & Yahweh’s Protection):** Shattered near-verbatim ESV echoes across all `5` verses: *“head down to Egypt for rescue… because they swarm”* (`31:1`), *“summons disaster… never takes back his spoken words”* (`31:2`), *“the helper stumbles and the helped collapses— / together they vanish, every one”* (`31:3`), *“snarling over its kill… unshaken… unbowed”* (`31:4`), and *“Like hovering birds in flight, / Yahweh of hosts will shield Jerusalem— / shielding and delivering her, / passing over and setting her free!”* (`31:5`, preserving Passover `פָּסֹחַ`).

---

## 3. Itemized Edit Ledger (`95` `OLV` Replacements)

| Chapter | `OLV` Edits | Verses Edited | Key Internal Cohesion & Clean-Room Highlights |
|---|---:|---|---|
| **`ch_28.json`** | `29` | `28:1–29` | `arrogant garland / oil-rich valley` refrain (`1, 3, 4`); `swallowed up` (`7`↔`4`); `mandate/measure/a little there` (`10`↔`13`); `Death/Sheol/rushing scourge` (`15`↔`18`); `shelter of falsehood` (`15`↔`17`); `settled decree of ruin` (`22`); parables de-echoed (`23–29`). |
| **`ch_29.json`** | `24` | `29:1–24` | `Ariel` / `pitched camp` (`1`↔`3`); `sighing and sobbing` (`2`); `chirp` (`4`); MT 3cp restored (`9`); `drenched` libation verb (`10`); K/Q `sealed scroll` (`11–12`); MT sg→pl enallage (`13`); `hallow` ×2 (`23`, `Holy One of Jacob`). |
| **`ch_30.json`** | `33` | `30:1–33` | `seal a pact by libation` (`1`); `“Rahab the Idle.”` (`7`); `road` inclusio (`11`↔`21`); `Lord Yahweh` quiet-trust maxim (`15`); `חָכָה` inclusio (`18`); prophetic perfect `he has answered you` (`19`); `withdraw into a corner` (`20`); `“Out!”` (`22`); `Topheth… abundant wood… torrent of sulfur` (`33`). |
| **`ch_31.json`** | `9` | `31:1–9` | Full de-echo of `31:1–5`; `helper stumbles / helped collapses` (`3`); `unbowed` (`4`); `passing over` (`5`); MT 2cp→3cp shift restored (`6`); `worthless silver/gold idols` (`7`); `fire burns… furnace blazes` (`9`). |
| **Total** | **`95`** | **`95/95` vv** | **Pass 2B Complete — Ready for Pass 3 Final Sign-Off** |
