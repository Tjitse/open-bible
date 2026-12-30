# Pass 2A: Fidelity & Lexical Audit — 2 Kings (`2KI`) Chapters 20–22

**Scope:** `67` prose verses (`1,131` WLC tokens) — `ch_20.json` (`21` vv), `ch_21.json` (`26` vv), `ch_22.json` (`20` vv).  
**Sources Verified:** WLC/OSHB (`data/ot/2KI/ch_20..22.json`, `sources/morphhb/wlc/2Kgs.xml`), Swete LXX (`4 Kingdoms 20–22`, Codex Vaticanus `[B]`, *kaige* `γδ` recension), `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`, and local parallel texts (`ISA 38:8; 39:1–8`, `2CH 33:6; 34:20–21`, `2KI 10:21; 12:10–16, 21; 14:19; 17:17; 18:2; 19:34; 23:24, 29–30; 24:4; 25:22`).  
**`auditor_model`:** left `""` per Pass 2A rules (for Pass 3 stamp).

---

## 1. Hard-Lock Verification Summary

| Lock | Result |
|---|---|
| `H3068` (`יְהֹוָה`) | **43 / 43 exact** per-verse across all 3 tiers (`ch 20`: `14`, `ch 21`: `14`, `ch 22`: `15`); `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`; **0** all-caps `LORD` |
| `H3069` / `H136` / `H3050` | **`0` / `0` / `0`** across all 3 chapters |
| `H430` (`אֱלֹהִים`) | **`6`** (`ch 20`: `1`, `ch 21`: `2`, `ch 22`: `3`) — verified singular God vs. plural `other gods` (`22:17`) |
| *Ketiv/Qere* (`4` vv / `5` pairs) | **All verified:** `20:4` (`העיר`/`חָצֵר`), `20:18` (`יקח`/`יִקָּחוּ`), `21:12` (`שמעיו`/`שֹׁמְעָהּ`), `22:5` double (`ויתנה`/`וְיִתְּנֻהוּ`, `בבית`/`בֵּית`). Primary tiers follow *Qere*; all `exegetical_note` entries cite both `Ketiv` and `Qere` in Hebrew |
| OSHB Traps & Cruces | `20:5` false `Sp2fs` (`לָךְ` pausal `2ms` → Hezekiah, verified); `20:13` WLC `n="q"` placement after `נְכֹתֹה` + `וַיִּשְׁמַע` vs `ISA 39:2` `וַיִּשְׂמַח` (verified); `20:18` `סָרִיסִים` semantic range (verified); `21:6` `אוֹב`/`יִדְּעֹנִים` (mediums and necromancers/spiritists, verified); `22:14–20` Huldah (verified); `22:19` `kaige` `γδ` marker `καί γε` (verified) |
| Prose & Qumran Lock | **67 / 67** `is_poetry: false`, **0** `\n`, **0** Qumran/DSS citations |
| Public Note & Typography Hygiene | **0** internal filenames, **0** raw OSHB/XML/JSON tags (`HV*`, `HTa`, `Sp2fs`, `AUDIT`, `glossary #`, `offset`, `OSHB`), **0** ASCII quotes, **0** stray `*`/`_`, **0** `[...]` in `OLV`/`ODV`, **0** doubled adjacent words, **100%** balanced nested curly quotes |
| `export_bible.audit_ot_chapter` | `ch 20: ([], [])` · `ch 21: ([], [])` · `ch 22: ([], [])` |

---

## 2. Itemized Surgical Edits Applied (`12` Edit Blocks / `13` Field Updates)

### Chapter 20 (`ch_20.json` — 5 edit blocks / 6 fields)
1. **`20:6` (`exegetical_note`):** Corrected false `"verbatim"` parallel claim against `2KI 19:34` (which reads `אֶל־הָעִיר הַזֹּאת` and adds `לְהוֹשִׁיעָהּ` ‘to save it’) → `closely echoes 19:34 (which reads אֶל־הָעִיר הַזֹּאת and adds לְהוֹשִׁיעָהּ ‘to save it’)`.
2. **`20:7` (`literary`):** `“Bring a cake of figs.” And they brought it` → `“Take a cake of figs.” And they took it` (tighter fidelity to `לָקַח` `H3947`; removes ESV echo).
3. **`20:11` (`literary`):** `and he brought the shadow back ten steps, by which it had gone down on the steps of Ahaz.` → `and he turned the shadow back ten steps along the steps of Ahaz where it had descended.` (fixes awkward `"by which"` / ESV echo).
4. **`20:18` (`dynamic`):** `Even some of your own descendants—your own flesh and blood—will be taken away` → `Even some of the sons born to you—your own direct offspring—will be taken away` (removes verbatim NIV echo `"your own flesh and blood"`; closer to `בָּנֶיךָ אֲשֶׁר יֵצְאוּ מִמְּךָ אֲשֶׁר תּוֹלִיד`).
5. **`20:18` (`exegetical_note`):** **Hebrew vocalization correction.** Replaced erroneous `(vocalized as passive ‘shall be taken’ or impersonal 3mp ‘they shall take,’ matching Isa 39:7 without K/Q)` with `(Qal imperfect 3mp active, ‘they shall take,’ used impersonally for the passive ‘shall be taken’—contrast the true Qal passive יֻקְּחוּ; Isa 39:7 reads יִקָּחוּ without K/Q)`.
6. **`20:19` (`analytical`, `literary`):** `OAV`: `peace and security` → `peace and truth [stability]` (matches `20:3` `אֱמֶת`, removes ESV echo). `OLV`: `if peace and security remain in my days?` → `if peace and lasting stability endure in my days?` (removes ESV `"peace and security in my days"` echo).

### Chapter 21 (`ch_21.json` — 5 edit blocks / 5 fields)
7. **`21:3` (`literary`):** `For he rebuilt the high places ... and worshiped all the host` → `He turned back and rebuilt the high places ... and bowed down to all the host` (faithful to `וַיָּשָׁב וַיִּבֶן` and `וַיִּשְׁתַּחוּ`; removes unattested `For` / ESV echo).
8. **`21:6` (`exegetical_note`):** Sharpened `ἐλλὴν` corruption note citing verified local evidence `23:24 θελητάς` (`reading אוֹב via אָבָה ‘be willing’`) alongside `ἐγγαστρίμυθον`.
9. **`21:8` (`dynamic`):** `let the Israelites be driven wandering from the land` → `let the Israelites wander away from the land` (cleaner English for `לְהָנִיד רֶגֶל יִשְׂרָאֵל`).
10. **`21:14` (`literary`):** `a prey and a spoil` → `plunder and spoil` (lexically faithful to `לְבַז וְלִמְשִׁסָּה`, `H957` = plunder/spoil).
11. **`21:26` (`exegetical_note`):** Cited the exact Leningrad Codex pointing `וַיִּקְבְֹּר` (with both *shewa* and *cholem/dagesh*) underlying WLC's textual note `n="1"`.

### Chapter 22 (`ch_22.json` — 2 edit blocks / 2 fields)
12. **`22:16` (`dynamic`):** `every curse written in the scroll` → `every word written in the scroll` (avoids over-translating `כָּל־דִּבְרֵי הַסֵּפֶר` as `curse`).
13. **`22:20` (`exegetical_note`):** Clarified `(3) the hallmark kaige literalism ἐγώ εἰμι ἐπάγω for אֲנִי מֵבִיא (elsewhere usually reserved for אָנֹכִי)`.
