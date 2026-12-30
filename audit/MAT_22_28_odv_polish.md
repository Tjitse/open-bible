# Matthew 22–28 — ODV (`dynamic`) Prose Polish Audit Report

## Scope & Overview
- **Files edited (in place):** `translations/nt/MAT/ch_22.json` through `ch_28.json` (7 chapters, **343 verses**; only the `dynamic` field was modified).
- **Reference sources checked:** SR-GNT base text (`data/nt/MAT/ch_22.json`–`ch_28.json`) and `reader/data/SYNOPTIC_ACTS_glossary.json`.
- **Objective:** Make `ODV` (`dynamic`) genuinely the easiest, clearest, most natural contemporary English tier—tighter and crisper than `OLV`—with zero alteration of Koine Greek meaning and 100% preservation of all glossary locks and non-`dynamic` fields.

---

## Byte-Exact Preservation Proof (All Non-`dynamic` Fields)
Computed over the canonical sorted JSON serialization of all non-`dynamic` chapter metadata (`book_code`, `chapter`, `translator_model`, `auditor_model`, `pericopes`) and all non-`dynamic` verse fields (`verse`, `pericope_id`, `is_poetry`, `byzantine_only`, `analytical`, `literary`, `exegetical_note`) across `ch_22.json`–`ch_28.json`:

- **BEFORE SHA-256:** `47db63311c0807a6df8e87d95e5abc018170586be3404e18ce23d879fc70ebc2`
- **AFTER SHA-256:**  `47db63311c0807a6df8e87d95e5abc018170586be3404e18ce23d879fc70ebc2`
- **Match:** **100% IDENTICAL**

---

## Before / After Quantitative Metrics

| Chapter | Verses | `OLV` Words | `ODV` Before | `ODV` After | `ODV` Change | `ODV − OLV` | `;` Before → After | `—` Before → After |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| MAT 22 | 46 | 820 | 905 | 772 | −133 (−14.7%) | −48 | 1 → 0 | 5 → 0 |
| MAT 23 | 39 | 822 | 1,024 | 831 | −193 (−18.8%) | +9* | 3 → 0 | 12 → 0 |
| MAT 24 | 51 | 1,053 | 1,186 | 974 | −212 (−17.9%) | −79 | 4 → 0 | 12 → 0 |
| MAT 25 | 46 | 981 | 1,085 | 950 | −135 (−12.4%) | −31 | 13 → 0 | 6 → 0 |
| MAT 26 | 75 | 1,632 | 1,762 | 1,489 | −273 (−15.5%) | −143 | 3 → 0 | 7 → 0 |
| MAT 27 | 66 | 1,333 | 1,408 | 1,238 | −170 (−12.1%) | −95 | 1 → 0 | 14 → 1† |
| MAT 28 | 20 | 427 | 484 | 397 | −87 (−18.0%) | −30 | 1 → 0 | 4 → 0 |
| **Total** | **343** | **7,068** | **7,854** | **6,651** | **−1,203 (−15.3%)** | **−417** | **26 → 0** | **60 → 1** |

\* In MAT 23, glossary-locked `teachers of the Law` (4 words × 9 vs. OLV’s 1-word `scribes`, +27 words) and `How terrible for you` (4 words × 8 vs. `Woe to you`, +8 words) add +35 structural words; net lexical prose is tighter than OLV by ~26 words.  
† Single retained em-dash in `27:46` cleanly separates the Aramaic cry from its translation (`‘Eloi, Eloi, lema sabachthani?’—which means, ‘My God, my God, why have you abandoned me?’`).

---

## Notable Before / After Samples

- **MAT 22:16** *(47-word single sentence → 3 crisp sentences, contractions in dialogue, zero padding)*
  - **Before:** They sent their own disciples to him teamed up with supporters of Herod, who opened with, ‘Teacher, we know you are a man of integrity who faithfully teaches God’s way, and that you never cave in to anyone, because you aren’t swayed by human rank or appearance.
  - **After:** They sent their disciples to him along with some supporters of Herod. ‘Teacher,’ they said, ‘we know you’re a man of integrity and that you faithfully teach God’s way. You don’t defer to anyone, because you aren’t swayed by human status.
- **MAT 23:23** *(59 words → 44 words across 3 punchy sentences; sharp Seven Woes cadence)*
  - **Before:** How terrible it will be for you, teachers of the Law and Pharisees, you hypocrites! You carefully measure out a tenth of tiny garden herbs like mint, dill, and cumin, while ignoring the matters of real weight in the Law: justice, mercy, and faithful loyalty to God. You should have practiced those essentials without neglecting the smaller duties either.
  - **After:** How terrible for you, teachers of the Law and Pharisees, you hypocrites! You give a tenth of herbs like mint, dill, and cumin, yet you’ve neglected the weightier matters of the Law: justice, mercy, and faithfulness. You should have practiced these without neglecting the others.
- **MAT 23:28** *(cut amplified doublet & filler modifiers)*
  - **Before:** In the exact same way, on the outside you put on an impressive show of righteousness before people, while inside you are packed with play-acting hypocrisy and disregard for God’s Law.
  - **After:** In the same way, on the outside you look righteous to people, yet inside you’re full of hypocrisy and lawlessness.
- **MAT 24:30** *(45-word single sentence → 2 crisp sentences; zero filler)*
  - **Before:** Then the unmistakable sign of the Son of Man will appear in the sky, and all the peoples of the earth will beat their breasts in mourning as they watch the Son of Man arriving on the clouds of heaven in radiant power and majesty.
  - **After:** Then the sign of the Son of Man will appear in the sky, and all the peoples of the earth will mourn. They’ll see the Son of Man coming on the clouds of heaven with power and great glory.
- **MAT 25:35–36** *(removed sentence-initial `For ` and 4 semicolons → vivid short sentences)*
  - **Before:** For when I was hungry, you fed me; when I was thirsty, you gave me water to drink; when I was a stranger far from home, you took me in; / when I lacked clothing, you dressed me; when I fell ill, you looked after me; when I was locked in prison, you came to see me.”
  - **After:** I was hungry and you fed me. I was thirsty and you gave me a drink. I was a stranger and you welcomed me in. / I needed clothes and you clothed me. I was sick and you cared for me. I was in prison and you came to see me.”
- **MAT 26:45–46** *(cut `handed over into the hands` redundancy, em-dashes; natural dialogue contractions)*
  - **Before:** Then he came back to the disciples and told them, ‘Are you still sleeping and resting? Look—the hour has arrived, and the Son of Man is being handed over into the hands of sinners. / Get up—let us go! Look, my betrayer is right here!’
  - **After:** Then he returned to the disciples and said, ‘Are you still sleeping and resting? Look, the hour is here, and the Son of Man is being handed over to sinners. / Get up, let’s go! Look, my betrayer is here!’
- **MAT 28:7–8, 17, 19** *(cut stiff phrasing, `gripped by...`, `Take note`, `Go out, therefore`)*
  - **Before (28:7):** Now hurry and tell his disciples: “He has been raised from the dead, and he is already going ahead of you into Galilee—that is where you will see him.” Take note: I have delivered this message to you.’
  - **After (28:7):** Now go quickly and tell his disciples, “He’s been raised from the dead, and he’s going ahead of you to Galilee. You’ll see him there.” Remember, I’ve told you.’
  - **Before (28:8):** Hurrying away from the tomb, gripped by deep awe and overflowing joy, the women ran off to carry the news to his disciples.
  - **After (28:8):** So the women hurried away from the tomb, filled with fear and great joy, and ran to tell his disciples.
  - **Before (28:17):** When they laid eyes on him, they bowed down and worshiped him—yet some were still gripped by uncertainty.
  - **After (28:17):** When they saw him, they worshiped him, though some still doubted.
  - **Before (28:19):** Go out, therefore, and make disciples from every nation, baptizing them into the name of the Father, the Son, and the Holy Spirit,
  - **After (28:19):** So go and make disciples of all nations, baptizing them into the name of the Father, the Son, and the Holy Spirit,

---

## Verifier Output
All automated checks passed with zero errors and zero warnings:

```text
BEFORE_SHA256: 47db63311c0807a6df8e87d95e5abc018170586be3404e18ce23d879fc70ebc2
AFTER_SHA256:  47db63311c0807a6df8e87d95e5abc018170586be3404e18ce23d879fc70ebc2
SHA256_MATCH:  True
audit ch_22: errs=[] warns=[]
audit ch_23: errs=[] warns=[]
audit ch_24: errs=[] warns=[]
audit ch_25: errs=[] warns=[]
audit ch_26: errs=[] warns=[]
audit ch_27: errs=[] warns=[]
audit ch_28: errs=[] warns=[]
LONG_SENTENCES (>=32w): 0
QUOTE_ISSUES: []
FORMAT_ISSUES: []
GLOSSARY_ISSUES: []
```

- **Poetic line parity:** `22:44` (`\n` = 2) and `23:39` (`\n` = 2) match `literary` exactly; all non-poetry verses have 0 newlines.
- **Formatting & hygiene:** 0 straight ASCII quotes (`'`, `"`), 0 single brackets `[...]`, `[[...]]` intact on Byzantine-only `23:14`, 0 markdown italics, 100% Unicode NFC clean, balanced outer `‘ ... ’` and nested `“ ... ”` across every chapter, 0 contractions in narrative voice, consistent natural contractions in spoken dialogue (solemn OT Scripture citations kept dignified).
- **Glossary locks verified:** `kingdom of heaven`, `Son of Man`, `Son of God`, `teachers of the Law` (also aligned in `23:34`), `inner sanctuary` (`ναός`) vs. `temple courts` (`ἱερόν`, also aligned in `24:1`), `Messiah`, `I tell you the truth`, `brothers and sisters`, `slave`, `Gehenna`, `high council`, `devil`.

---

## Notable Alternative Renderings

Places in Matthew 22–28 where the Greek syntax, lexical range, or punctuation genuinely permits a valid alternative rendering:

| Reference | Greek Phrase | Current `ODV` | Viable Alternative | Brief Rationale |
|---|---|---|---|---|
| **MAT 22:12** | `Ἑταῖρε` | `“Friend,”` | `“Comrade,”` / `“Fellow,”` | Exclusively Matthean vocative (`20:13; 22:12; 26:50`), carrying polite distance or mild rebuke rather than warm affection (`φίλος`). |
| **MAT 22:16** | `οὐ γὰρ βλέπεις εἰς πρόσωπον ἀνθρώπων` | `because you aren’t swayed by human status` | `because you don’t judge by outward appearances` | Semitic idiom (“look at the face of humans”) denoting impartiality toward either social rank or external appearance. |
| **MAT 23:2** | `Ἐπὶ τῆς Μωϋσέως καθέδρας ἐκάθισαν` | `sit in Moses’s seat of authority` | `have seated themselves in Moses’s seat` | The aorist `ἐκάθισαν` can be read as gnomic/resultative (“occupy”) or ingressive/usurpative (“have taken it upon themselves to sit”). |
| **MAT 23:23** | `τὴν κρίσιν, καὶ τὸ ἔλεος, καὶ τὴν πίστιν` | `justice, mercy, and faithfulness` | `justice, mercy, and faith` | Paired with `κρίσις` and `ἔλεος` (echoing Mic 6:8; Zech 7:9), `πίστις` most likely reflects Heb. *ʾĕmûnâ* (“faithfulness / reliability”), though “faith” remains lexically valid. |
| **MAT 24:22** | `οὐκ ἂν ἐσώθη πᾶσα σάρξ` | `no one would survive` | `no living creature would survive` | Semitic `πᾶσα σάρξ` (*kol-bāśār*) usually means all human beings, though occasionally it encompasses all mortal life. |
| **MAT 24:28** | `ἐκεῖ συναχθήσονται οἱ ἀετοί` | `that’s where the vultures will gather` | `that’s where the eagles will gather` | `ἀετός` (like Heb. *nešer* in Job 39:27–30) covers both carrion-eating vultures and eagles; “eagles” also carries a possible allusion to Roman legionary standards. |
| **MAT 24:33** | `γινώσκετε ὅτι ἐγγύς ἐστιν ἐπὶ θύραις` | `you’ll know he’s right at the door` | `you’ll know it’s right at the door` | Greek `ἐστίν` leaves the third-person subject unexpressed—either personal (“he,” the Son of Man of vv. 30–31) or impersonal (“it,” the end/coming). |
| **MAT 24:40–41** | `εἷς παραλαμβάνεται, καὶ εἷς ἀφίεται` | `one will be taken, and the other left` | `one will be taken away, and the other left behind` | `παραλαμβάνω` is intentionally open to two readings: swept away in judgment (paralleling the flood in v. 39) or gathered into safety by the Lord (cf. v. 31; John 14:3). |
| **MAT 24:51** | `καὶ διχοτομήσει αὐτόν` | `He’ll cut him to pieces` | `He’ll punish him severely` / `He’ll cut him off` | Literally “cut in two”; because the slave is then assigned a place with the hypocrites, many scholars take the verb idiomatically as severe flogging or expulsion. |
| **MAT 25:1** | `λαβοῦσαι τὰς λαμπάδας αὐτῶν` | `who took their torches` | `who took their oil lamps` | In first-century nocturnal wedding processions, `λαμπάς` normally denoted an oil-soaked rag torch on a staff (matching the separate oil flasks in v. 4), though “oil lamps” is traditional. |
| **MAT 25:21, 23** | `εἴσελθε εἰς τὴν χαρὰν τοῦ κυρίου σου` | `Come and share your master’s joy!` | `Come into your master’s banquet!` | `χαρά` primarily means “joy,” yet in Jewish idiom and papyri it can also denote a celebratory feast or banquet. |
| **MAT 25:40** | `ἑνὶ τούτων τῶν ἀδελφῶν μου τῶν ἐλαχίστων` | `one of the least of these brothers and sisters of mine` | `one of the least of these followers of mine` | Contextually, `ἀδελφοί μου` in Matthew refers to Jesus’s disciples/emissaries (cf. `10:40–42; 12:49–50; 28:10`), though a wider universalist reading embracing all vulnerable people is also widely held. |
| **MAT 26:25, 64; 27:11** | `Σὺ εἶπας` / `Σὺ λέγεις` | `You’ve said it yourself` / `You say so` | `Yes, it is as you say` | Semitic idiom functioning as a qualified affirmation (“Yes, though the words—and their framing—are yours”). |
| **MAT 26:45** | `Καθεύδετε τὸ λοιπὸν καὶ ἀναπαύεσθε;` | `Are you still sleeping and resting?` | `Go ahead and keep sleeping and resting.` | The second-person plural Greek forms are identical in indicative and imperative; punctuation is editorial (SR-GNT punctuates as a question). |
| **MAT 26:50** | `Ἑταῖρε, ἐφʼ ὃ πάρει;` | `Friend, why have you come?` | `Friend, do what you came for.` | `ἐφʼ ὅ` is strictly a relative pronoun rather than interrogative `ἐπὶ τί`, supporting an elliptical imperative (“[Do] that for which you are here”), though late Koine occasionally uses `ὅ` interrogatively (as punctuated in SR-GNT). |
| **MAT 27:46** | `Ἐλωί, Ἐλωί, λεμὰ σαβαχθάνι; ... ἵνα τί με ἐγκατέλιπες;` | `why have you abandoned me?` | `why did you forsake me?` | Aorist `ἐγκατέλιπες` may be rendered with present-result perfect (“have you abandoned”) or simple past (“did you forsake”). Note also Byzantine `Ἠλί, Ἠλί` (Heb. *ʾĒlî*), which makes the Elijah wordplay in v. 47 even tighter than SR-GNT’s Aramaic `Ἐλωί`. |
| **MAT 27:54** | `Ἀληθῶς Υἱὸς Θεοῦ ἦν οὗτος` | `Truly, this man was the Son of God!` | `Truly, this man was a son of God!` | Anarthrous pre-verbal predicate `Υἱὸς Θεοῦ` is grammatically definite/qualitative in Matthew’s Christological arc, though on a pagan centurion’s lips “a son of God” (divine hero) is a valid historical-level rendering. |
| **MAT 27:65** | `Ἔχετε κουστωδίαν` | `You have a guard.` | `Take a guard.` | Present `Ἔχετε` is morphologically ambiguous between indicative (“You already have a guard [at your disposal]”) and imperative (“Have / Take a guard [of my soldiers]”). |
| **MAT 28:1** | `Ὀψὲ δὲ Σαββάτων, τῇ ἐπιφωσκούσῃ εἰς μίαν σαββάτων` | `After the Sabbath, as the first day of the week was dawning` | `Late on the Sabbath, as the first day of the week was drawing near` | `ὀψέ` + genitive means “after” in late Koine, and `ἐπιφώσκω` normally means “dawn” (Sunday morning), though Jewish evening reckoning (“drawing on toward sunset”) is also proposed. |
| **MAT 28:17** | `προσεκύνησαν, οἱ δὲ ἐδίστασαν` | `they worshiped him, though some still doubted` | `they worshiped him, even though they hesitated in doubt` | Without a preceding `οἱ μέν`, `οἱ δέ` can mean either a subset (“some doubted”) or the whole group in mixed awe (“yet they hesitated”). |
| **MAT 28:19** | `Πορευθέντες οὖν, μαθητεύσατε πάντα τὰ ἔθνη` | `So go and make disciples of all nations` | `As you go, therefore, make disciples of all nations` | Aorist participle `Πορευθέντες` before an aorist imperative (`μαθητεύσατε`) is standard Greek attendant circumstance carrying imperatival force (“Go and...”), though a temporal reading (“As you go...”) is grammatically possible. |
