# Pass 2A: Fidelity & Lexical Audit — 2 Kings (`2KI`) Chapters 17–19

- **Scope:** `2KI 17:1–19:37` (`115` verses: `107` prose + `8` locked poetic verses in `19:21–28`, `1,929` WLC tokens)
- **Sources Checked:** WLC Hebrew & morphology (`data/ot/2KI/ch_17..19.json`), Swete LXX (`B`, `sources/LXX-Swete-1930/`), `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`, and `ISA 36–37` parallel variants as noted in `brief_2KI.md`.
- **Status:** **57 surgical, source-verified edits applied** across `ch_17..19.json` (`24` in `ch_17`, `18` in `ch_18`, `15` in `ch_19`; `10` primary-tier fidelity/precision refinements + `47` Swete LXX [`B`] apparatus enrichments). All hard locks verified; `auditor_model` left `""` for Pass 3 stamping.

## 1. Hard-Lock Verification Matrix

| Lock / Metric | Required | Observed | Status |
|---|---|---|---|
| `H3068` (`YHWH` in OAV / `Yahweh` in OLV, ODV) | `63` (`28 / 16 / 19`) | Exact per-verse match: ch 17 `28` (vv. 2, 7, 8, 9, 11 [2×], 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 23, 25 [2×], 28, 32, 33, 34 [2×], 35, 36, 39, 41); ch 18 `16` (vv. 3, 5, 6 [2×], 7, 12 [2×], 15, 16, 22, 25 [2×], 30 [2×], 32, 35); ch 19 `19` (vv. 1, 4 [2×], 6, 14 [2×], 15 [2×], 16 [2×], 17, 19 [2×], 20, 21, 31, 32, 33, 35) | PASS |
| All-caps `LORD` / `H3069` | `0 / 0` | `0 / 0` across all 3 chapters | PASS |
| Standalone `H136` (`אֲדֹנָי`) | `1` (`19:23` → `Lord`) | `1` at `19:23`: `the Lord` across ALL 3 tiers (`0` in ch 17–18) | PASS |
| `H430` (`אֱלֹהִים`) | `37` (`16 / 7 / 14`) | Exact per-verse match with accurate singular/plural (`God`/`god`/`gods`): ch 17 `16`, ch 18 `7`, ch 19 `14` | PASS |
| Locked poetry (`19:21–28`) | `8` vv / `26` lines `[3, 3, 5, 2, 4, 3, 2, 4]` | Exact across ALL 3 tiers: OAV `[3, 3, 5, 2, 4, 3, 2, 4]`, OLV `[3, 3, 5, 2, 4, 3, 2, 4]`, ODV `[3, 3, 5, 2, 4, 3, 2, 4]`; `19:26` `וּשְׁדֵפָה` (*blighted/scorched*) preserved vs `ISA 37:27` `וּשְׁדֵמָה` | PASS |
| Prose lock (all other `107` vv) | `is_poetry: false`, `0` `\n` | `107/107` strictly `is_poetry: false` with `0` `\n` | PASS |
| Masoretic *Ketiv/Qere* | `8` vv / `10` pairs | ch 17: `17:13`, `17:16`, `17:21`, `17:31` (double); ch 18: `18:27` (double euphemistic); ch 19: `19:23` (`n="q"`), `19:31` (*qĕrê wĕlōʾ kĕtîb* `צְבָאוֹת`), `19:37` (*qĕrê wĕlōʾ kĕtîb* `בָּנָיו`). All primary tiers follow *Qere*; all notes cite BOTH *Ketiv* and *Qere*. | PASS |
| Cruces & traps | Preserve all | `17:30–31` exact foreign deity names (*Succoth-benoth, Nergal, Ashima, Nibhaz, Tartak, Adrammelech, Anammelech*); `18:4` *Nehushtan*; `19:9` false `Sp2fs` (`אִתָּךְ` pausal `2ms` → Sennacherib); `0` Qumran/DSS citations (`0` `1QIsaᵃ`, `4Q54`, `5Q2`, `6Q4`; only negative non-extant notice at `ch 17–19:1`) | PASS |
| Typography & note hygiene | Clean | `0` ASCII quotes, `0` stray `*`/`_`, `0` single `[...]` in OLV/ODV, `0` doubled adjacent words, `0` internal filenames or raw morph tags, balanced cross-verse curly quotes (`ch 17`: dbl 5/5 all tiers; `ch 18`: dbl 10/10 all tiers; `ch 19`: OAV/ODV 10/10, OLV 9/9 indirect speech at `19:10`; `0` unclosed/nesting errors across all 9 streams and 115 notes) | PASS |
| `auditor_model` | `""` | `""` across all 3 chapters | PASS |

## 2. Itemized Surgical Edits (`57` total)

### `ch_17.json` (`24` edits — `4` primary-tier, `20` note)
1. **`17:4` (`exegetical_note`):** Noted Swete `ἐν τῷ ἐνιαυτῷ ἐκείνῳ` (*in that year*) vs MT `כְּשָׁנָה בְשָׁנָה` (*year by year*).
2. **`17:6` (`exegetical_note`):** Noted Swete plural `ποταμοῖς Γωζάρ` (*rivers of Gozar*) vs MT singular `נְהַר גּוֹזָן`.
3. **`17:13` (`exegetical_note`):** Noted Swete `καὶ πάντα τὸν νόμον` (*and all the law*) vs MT `כְּכָל־הַתּוֹרָה`, and 3mp `αὐτοῖς` (*to them*) vs MT 2mp `אֲלֵיכֶם` (*to you*).
4. **`17:14` (`exegetical_note`):** Noted Swete comparative `ὑπὲρ τὸν νῶτον` (*more than the back/neck*) vs MT `כְּעֹרֶף`.
5. **`17:15` (`exegetical_note`):** Noted Swete omits `יְהוָה` in `ὧν ἐνετείλατο αὐτοῖς`.
6. **`17:16` (`OLV` + `exegetical_note`):** Aligned `OLV` with MT singular collective `מַסֵּכָה`: `cast metal images of two calves` → `a cast metal image of two calves`. Noted Swete omits `כָּל` before `τὰς ἐντολὰς` and renders `עֲגָלִים` as feminine `δύο δαμάλεις` (*two heifers*).
7. **`17:20` (`exegetical_note`):** Noted Swete `ἐσάλευσεν αὐτοὺς` (*and shook them*) for MT `וַיְעַנֵּם` (*and afflicted them*).
8. **`17:23` (`ODV` + `exegetical_note`):** Tightened `ODV`: `and they remain there to this day.` → `and they remain in exile to this day.` (avoids over-specifying `there` for `עַד הַיּוֹם הַזֶּה`). Noted Swete supplies `Κύριος` as subject of `ἐλάλησεν`.
9. **`17:24` (`exegetical_note`):** Noted Swete passive `κατῳκίσθησαν` (*and they were settled*) vs MT active `וַיֹּשֶׁב`.
10. **`17:27` (`exegetical_note`):** Noted Swete drops `אֱלֹהֵי` in `τὸ κρίμα τῆς γῆς`.
11. **`17:28` (`exegetical_note`):** Noted Swete 3mp active `καὶ ἤγαγον ἕνα τῶν ἱερέων` (*and they brought one of the priests*) vs MT 3ms `וַיָּבֹא`.
12. **`17:29` (`exegetical_note`):** Noted Swete simplifies the second `גּוֹי גּוֹי` to `ἔθνη`.
13. **`17:31` (`OLV` + `ODV` + `exegetical_note`):** Restored exact lexical `בְּנֵיהֶם` (*sons*, contrasting `17:17` *sons and daughters*): `their children` → `their sons` (`OLV`) and `their own children` → `their own sons` (`ODV`). Added Swete spelling `Ἀνημέλεχ` and insertion `καὶ τὴν Σεπφαρούν, ἡνίκα`.
14. **`17:33` (`exegetical_note`):** Noted Swete singular `ἀπῴκισεν` (*he exiled*) vs MT 3cp `הִגְלוּ`.
15. **`17:34` (`OLV` + `exegetical_note`):** Removed interpretive addition `truly` from `OLV`: `They do not truly fear Yahweh,` → `They do not fear Yahweh,` (preserves stark MT negation `אֵינָם יְרֵאִים אֶת־יְהוָה`). Noted Swete singular `κατὰ τὸ κρίμα αὐτῶν` vs MT `כַּמִּשְׁפָּטִים הָרִאשֹׁנִים`.
16. **`17:35` (`exegetical_note`):** Noted Swete omits second negation `οὐ` before `προσκυνήσετε αὐτοῖς`.
17. **`17:36` (`exegetical_note`):** Noted Swete `ἐν βραχίονι ὑψηλῷ` (*with an uplifted arm*) vs MT `וּבִזְרוֹעַ נְטוּיָה`.
18. **`17:37` (`exegetical_note`):** Noted Swete pluralizes MT singular collective `הַמִּצְוָה` to `τὰς ἐντολὰς`.
19. **`17:39` (`exegetical_note`):** Noted Swete omits `מִיַּד` (*from the hand of*).
20. **`17:40` (`exegetical_note`):** Noted Swete adds `ἔτι` (*still*) and omits `הָרִאשׁוֹן` (*former*).

### `ch_18.json` (`18` edits — `4` primary-tier, `14` note)
1. **`18:4` (`OAV`):** Exposed active 3ms `וַיִּקְרָא` (matching Swete `καὶ ἐκάλεσεν αὐτὸν`): `and it was called Nehushtan.` → `and he [or: one] called it Nehushtan.`
2. **`18:6` (`OLV`):** Restored dropped 3ms suffix on `מִצְוֺתָיו`: `but kept the commandments` → `but kept his commandments`.
3. **`18:13` (`exegetical_note`):** Noted Swete omits `כָּל` before `τὰς πόλεις Ἰούδα τὰς ὀχυρὰς`.
4. **`18:14` (`exegetical_note`):** Noted Swete adds `ἀγγέλους` (*messengers*) after `ἀπέστειλεν`.
5. **`18:16` (`exegetical_note`):** Noted Swete omits `Κυρίου` after `ναοῦ`.
6. **`18:18` (`exegetical_note`):** Noted Swete reads `πρὸς Ἑζεκίαν` for MT `אֶל־הַמֶּלֶךְ` and plural `ἦλθον` (*they came*) for MT singular `וַיֵּצֵא`.
7. **`18:22` (`exegetical_note`):** Noted Swete omits `ἡμῶν` (*our*) in `ἐπὶ Κύριον θεὸν`.
8. **`18:23` (`exegetical_note`):** Noted Swete shifts MT 2ms imperative `הִתְעָרֶב` to 2mp `μίχθητε`.
9. **`18:24` (`exegetical_note`):** Noted Swete shifts MT 2ms `תָּשִׁיב` to 2mp `ἀποστρέψετε`.
10. **`18:26` (`exegetical_note`):** Noted Swete rephrases the final clause as a rhetorical question (`καὶ ἵνα τί λαλεῖς ἐν τοῖς ὠσὶν τοῦ λαοῦ`).
11. **`18:27` (`exegetical_note`):** Noted Swete adds `ἅμα` (*together*) at clause end.
12. **`18:29` (`exegetical_note`):** Noted Swete adds `λόγοις` (*with words*) after `Ἑζεκίας`.
13. **`18:30` (`exegetical_note`):** Noted Swete omits the 1cp suffix (`us`) on `Ἐξαιρούμενος ἐξελεῖται`.
14. **`18:31` (`exegetical_note`):** Noted Swete reads `πίεται` (*will drink*) for MT `אִכְלוּ` (*eat*) before *his vine*.
15. **`18:32` (`OLV` + `exegetical_note`):** Restored dropped `יִצְהָר` (*fresh oil*) in `OLV`: `a land of olive trees and honey` → `a land of oil-bearing olive trees and honey`. Noted Swete 2mp `ὑμᾶς` (*you*) vs MT 1cp `יַצִּילֵנוּ` (*us*).
16. **`18:34` (`ODV` + `exegetical_note`):** Preserved sarcastic 3cp pronoun referent in `ODV`: `Did any gods rescue Samaria from my hand?` → `Did they rescue Samaria from my hand?`. Noted Swete spellings `Ἀρφάλ`/`Σεπφαρουμάιν` and singular `ὁ θεὸς` (2×) for MT plural construct `אֱלֹהֵי`.

### `ch_19.json` (`15` edits — `2` primary-tier, `13` note)
1. **`19:3` (`exegetical_note`):** Noted Swete singular `εἶπεν` vs MT plural `וַיֹּאמְרוּ` and `τῇ τικτούσῃ` (*for the woman giving birth*) vs MT `לְלֵדָה`.
2. **`19:6` (`exegetical_note`):** Noted Swete omits final `אֹתִי` (*me*).
3. **`19:11` (`exegetical_note`):** Noted Swete adds `πάντα` (*all*) before `ὅσα ἐποίησαν`.
4. **`19:12` (`exegetical_note`):** Noted Swete converts relative clause `אֲשֶׁר שִׁחֲתוּ אֲבוֹתַי` into a rhetorical question (`οὐ διέφθειραν οἱ πατέρες μου`).
5. **`19:18` (`OLV`):** Restored active 3mp `וַיְאַבְּדוּם` (matching MT and Swete `καὶ ἀπώλεσαν αὐτούς`): `Therefore they were destroyed.` → `So they destroyed them.`
6. **`19:19` (`exegetical_note`):** Noted Swete omits `נָא` (*please*).
7. **`19:21` (`exegetical_note`):** Noted Swete renders `אַחֲרֶיךָ` (*behind you*) as `ἐπὶ σοὶ` (*over/against you*).
8. **`19:23` (`OLV` + `exegetical_note`):** Preserved `כַּרְמִלּוֹ` (*lush/fruitful*) in `OLV` line 5 (keeping line count locked at `5`): `its densest forest.` → `its lush forest.`. Added Swete tense/person shifts (`ἀναβήσομαι`, `ἔκοψα`, 3ms `ἦλθεν`, and `δρυμοῦ καὶ Καρμήλου`).
9. **`19:24` (`exegetical_note`):** Noted Swete aorist `ἐξηρήμωσα` vs MT yiqtol `וְאַחְרִב` and singular `τοῦ ποδός μου` vs MT plural `פְּעָמַי`.
10. **`19:25` (`exegetical_note`):** Noted Swete `συνήγαγον αὐτήν` and `ἐπάρσεις ἀπὸ οἰκεσιῶν μαχίμων`.
11. **`19:27` (`exegetical_note`):** Noted Swete aorist `ἔγνων` (*I knew*) for stative `יָדָעְתִּי` (*I know*).
12. **`19:28` (`exegetical_note`):** Noted Swete omits the 1cs suffix on `χαλινὸν` vs MT `מִתְגִּי`.
13. **`19:29` (`exegetical_note`):** Noted Swete turns imperatives `זִרְעוּ וְקִצְרוּ וְנִטְעוּ` into nouns (`σπορὰ καὶ ἄμητος καὶ φυτεία`).
14. **`19:32` (`exegetical_note`):** Noted Swete masculine `αὐτὸν` (*him*) vs MT feminine `יְקַדְּמֶנָּה` (*it*, referring to the city).

## 3. Mandatory Verification Output

```text
17 ([], []) auditor_model= ''
18 ([], []) auditor_model= ''
19 ([], []) auditor_model= ''

19:21–28 line counts:
  analytical: [3, 3, 5, 2, 4, 3, 2, 4] (sum=26)
  literary:   [3, 3, 5, 2, 4, 3, 2, 4] (sum=26)
  dynamic:    [3, 3, 5, 2, 4, 3, 2, 4] (sum=26)
```
