# Kalimah

A word-by-word Qur'an vocabulary reference. Every word carries its root, what it
means in that verse, the rhetorical point, the grammar, why that exact word was
chosen, and a memory hook — plus flashcards, a quiz, never-forget traps, and the
threads that run between surahs.

Tap the verse pill on any word's card — or open a surah's **Read** tab — and the
verse itself opens: the Arabic, every word glossed in English below it, and the
translation. The word you are studying is picked out in colour.

Then tap any word inside a verse. A card opens under it with that word's
three-letter root, its dictionary form, what it is grammatically (verb Form II,
past tense, passive, "she/it"), and the little pieces stuck to its front and
back — the *wa-*, the *al-*, the attached pronoun. If the root turns up anywhere
else on the site, it says where. A verb's card also carries its full **ṣarf
ṣaghīr** — past, present, maṣdar, doer, both passives, done-to, command,
prohibition, place/time and instrument — with the form you tapped marked
"this word".

Currently **61 surahs, 1,739 words, 1,525 verses, 10,021 words of Qur'an text** —
every surah from Al-Ḥāqqah (69) to An-Nās (114), plus Al-Fatḥ (48),
Al-Ḥujurāt (49), Qāf (50), Adh-Dhāriyāt (51),
Aṭ-Ṭūr (52), An-Najm (53),
Al-Qamar (54), Ar-Raḥmān (55), Al-Wāqiʿah (56),
Al-Ḥadīd (57), Al-Mujādilah (58), Al-Ḥashr (59), Al-Mumtaḥanah (60), Aṣ-Ṣaff (61) and
At-Taghābun (64). Al-Fatḥ and Al-Ḥujurāt are the newest; a new surah's Qur'an text and grammar are
fetched by the publish workflow the first time it runs with it.
The home screen lists each surah under the juz it begins in, so a guide from any
part of the Qur'an finds its own place.

**The Qur'an's words in Arabic script.** The guides write Arabic in English
letters inside their notes — *mā gharraka bi-rabbika'l-Karīm*. On the site, every
such word or phrase is shown in Arabic instead: مَا غَرَّكَ بِرَبِّكَ ٱلْكَرِيمِ. Nothing is
spelled out letter by letter; each one is looked up — in the verse the note points
at ("Infiṭār 82:6 —"), in the word's own verse, in its surah, anywhere in the
Qur'an, among the dictionary forms of its words and in the verb tables — and the
Arabic is copied from there. A phrase that can't be found stays in English letters,
and so do surah names, people's names and grammar terms (*iḍāfah*, *maṣdar*,
*sukūn*). Hover an Arabic word on a computer to see the guide's own spelling.
This is `arabize.py`, run by `build.py`; the guides themselves don't change.

**The word being taught.** Most entries in the guides are a phrase, often the
whole verse, but each one is really about one or two of its words. The site works
out which, by lining the phrase up against the verse and seeing which words the
guide's notes keep naming (the headword of the root line, a root written out as
√q-r-r, the CAPITALISED word in the hook). Those words are picked out in colour
inside the verse and on the card, and they are what the quiz and the game
test, each with its own word-by-word meaning. A phrase the guide teaches as one
unit (*kulū wa'shrabū*, *mā lakum*) stays whole. Nothing in the guides has to
change for this; it is all in `focusOf()` in `index.html`.

The quiz walks each surah ten words at a time, and no word comes back until every word in the surah has had its turn. Each round mixes multiple choice on every field of the card with two hands-on kinds: **Match** (pair four words with their meanings) and **Arrange** (rebuild a verse from its words, guided by the word-by-word English). Any question can open its word's card for revision. Every slip goes into a **mistakes basket**, which you can practise on its own when a round ends; getting a word right later takes it out. On a keyboard, 1–4 answer and Enter moves on.

**Cards** are flashcards you grade yourself: *Got it* counts the word as learned, *Still learning* puts it in the mistakes basket. Swipe or use the arrow keys to move through the deck.

**Play & Learn** is the fifth section of every surah: *Word Rush*. Meanings on the left, Arabic on the right — tap a word and the meaning it carries before the clock runs out. Every pair buys back a little time, a streak raises the multiplier (up to ×5), every twelve pairs the clock runs faster, and ten in a row sets off a **Frenzy**: the clock stops and pairs score double. Pick *Relaxed*, *Classic* or *Blitz*, this surah or all of them. Unseen words and your mistakes come first; a mix-up goes into the mistakes basket and a clean pair takes it out.

Every word you get right — in the quiz, the cards or the game — counts toward the surah's **learned** bar, shown on the surah list and at the top of each surah. The home screen picks up where you left off. Progress, the basket, best scores and saved words are kept in the browser.

**Links and the Back button.** Every screen has its own address after the `#` —
`#/surah/96`, `#/surah/96/quiz`, `#/threads/roots`, and `?w=…` for a word's card
on top of any of them — so the phone's Back button steps back through the app
instead of leaving it, and any surah, mode or word can be shared as a link.

Saved words, mistakes and quiz progress are remembered by each word's surah,
verse and letters, not its position in the guide, so editing a guide never moves
them onto the wrong word.

English is set in Source Serif 4 — the surah names, the meanings, the notes and
the translations all read like a printed book, while the sans-serif stays on the
controls. The whole type scheme is one block at the end of the stylesheet marked
`the reading voice`.

**The Words tab** is the surah itself: every verse once, in order, numbered,
with its English underneath and nothing else. The words it teaches are coloured
inside the verse (blue; green once learned, red while in your mistakes) and open
their card when tapped.

The surfaces are thick, polished glass. A lapis and gold light washes the page,
and every panel catches it the same way: a sheen across its top, a bright bevel
along the top edge, and three layered shadows that make it float. Surah numbers
are cut like gems, the Arabic headings are gold leaf, the tab bar floats as a
glass capsule, and panes press down when tapped. The whole effect lives in one
block of the stylesheet, marked `liquid glass`, and is driven by tokens. Drop the
block and everything falls back to solid cards.

---

## Adding a surah — the whole process

1. Go to the **`guides`** folder on GitHub.
2. Click **Add file → Upload files**.
3. Drag in the new `.md` guide.
4. Click **Commit changes**.

That's it. About a minute later the website has the new surah in it — the word
list, the flashcards, the quiz, the traps and the threads, all built automatically.

You never touch the HTML.

If you are building locally rather than letting GitHub do it, run the four
scripts in order — `build.py` for the vocabulary (and the Arabic script in its
notes), `fetch_verses.py` for that surah's Qur'an text, `build_morph.py` for its
roots and grammar, then `build_sarf.py` for the verb tables.

### What the file has to look like

The build script reads the same format your existing guides use. The parts it
looks for:

| In the file | Becomes |
|---|---|
| `# Surah Al-ʿAlaq (96) — …` on the first line | the surah name and number |
| `**Order:** mushaf (v.1–19)` | the verse count |
| `## ⭐ The One Thing That Makes This Surah Special` | the gold callout on the surah page |
| `## The Big Picture` (a numbered list) | "The surah in N moves" |
| Each `**1. الْكَلِمَة — *al-kalimah*** · v.3` block | one word entry |
| `## ⚠️ Never-Forget Traps` (a numbered list) | the traps section |
| `## 🔗 Connect It to…` (a table) | the threads to other surahs |

Inside a word block it reads these six lines, in any order:

```
- **Root feeling:** …
- **Here it means:** …
- **Word magic:** …
- **Grammar bite:** …
- **Why this exact word:** …
- 🧠 **Never forget:** …
```

Only *Here it means* and the Arabic word are required; anything missing is simply
left out of that word's card. Stars, warning signs and bold markers are stripped
automatically — write the guide however you normally would.

**Length is handled for you.** The guides run several paragraphs per field; the
site shows the opening claim only — one or two sentences per category — and puts
everything else behind a **Go deeper** tap on the word's card. Nothing is
lost, and no card is a wall of text. The limits are the `BUDGET` line near the top
of `build.py` if you ever want them looser or tighter.

---

## Running it on your own machine (optional)

```bash
python3 build.py         # rebuilds data/surahs.js from guides/ (about a minute and a half)
python3 fetch_verses.py  # pulls the Qur'an text for any surah not yet fetched
python3 build_morph.py   # rebuilds data/morph.js — root and grammar per word
python3 build_sarf.py    # rebuilds data/sarf.js from sarf.json — the verb tables
python3 stamp.py         # fingerprints the data files in index.html
python3 -m http.server   # then open http://localhost:8000
```

No installs, no dependencies — just Python 3 and a browser. `fetch_verses.py` and
`build_morph.py` are the parts that need the internet; add `--all` to
`fetch_verses.py` to re-pull every surah (it does this by itself when the
translation changes). `build_morph.py` keeps its 6 MB source file in
`.morph-cache.txt` so it only downloads it once; `build.py` reads the same file to
put the notes' Arabic into Arabic script, and if it can't be had, the notes simply
stay in English letters.

---

## What's in here

```
index.html              the whole website (HTML, CSS and JavaScript in one file)
data/surahs.js          generated — every surah's vocabulary. Don't edit by hand.
data/verses.js          generated — the Qur'an text and word-by-word. Same.
data/morph.js           generated — root, base form and grammar per word. Same.
data/sarf.js            generated — the ṣarf ṣaghīr of every verb. Same.
build.py                turns guides/*.md into data/surahs.js
arabize.py              finds the Arabic the notes write in English letters and
                        marks it ⟦arabic|letters⟧ for the site to show in Arabic
fetch_verses.py         pulls data/verses.js from the Quran.com API
build_morph.py          builds data/morph.js from the Quranic Arabic Corpus
build_sarf.py           builds data/sarf.js from sarf.json
sarf.json               the verb tables, hand-checked — edit this, not sarf.js
stamp.py                fingerprints the data files' script tags in index.html
guides/*.md             the source guides
guides/_manual.json     Al-Qiyāmah (75) and Al-Mursalāt (77), typed in by hand
                        rather than parsed — they came from image sheets
.github/workflows/      rebuilds and republishes on every push
```

### The verb tables

`sarf.json` holds one row per verb (root and form): its past, present, maṣdar,
doer, both passives, done-to, command, prohibition, place/time and instrument,
its bāb, and an English gloss. Each row was written out in full and the verbal
forms cross-checked against an independent conjugator — except the eight added
with An-Nabaʾ and ʿAbasa (fataḥa, dhāqa, takallama, taṣaddā, amāta, aqbara,
ansharah, shaqqa), which were written by hand and are worth a second look.
The fifteen surahs added last (48–61 and 64) bring 208 verbs that have no row yet
(among them anfaqa, anshaʾa, tawakkala, ḥalafa, ayyada, istaḥwadha, tabāraka,
intaṣara, ḍaḥika, bakā, iṣṭabara, rāgha, awjasa, istaʿjala, bāyaʿa, aṣlaḥa,
tajassasa); their words
show everything but the table until rows are added.
`build_sarf.py` turns it into `data/sarf.js`, which the site loads; a verb with
no row simply shows no table.

`stamp.py` stamps each data file's script tag in `index.html` with a
fingerprint of its contents (`data/verses.js?v=89c91d12`). The workflow runs it
on every publish, so the fingerprint changes exactly when the data does and a
browser never pairs a new page with old cached data.

### Where the Qur'an text comes from

`fetch_verses.py` reads the Quran.com API, which serves the Uthmani text and the
word-by-word glosses of the Quranic Arabic Corpus. The verse translation is
**M.A.S. Abdel Haleem's** (*The Qur'an*, Oxford), credited on the site under the
verses. The Clear Quran (Khattab) was the first choice, but it is copyrighted and
the free API returns it empty. The translation number is the `TRANSLATION` line
near the top of the script, with the other options listed beside it. Change it
and the next run fetches every surah again by itself. If the chosen translation
ever comes back empty, the script uses Saheeh International (`FALLBACK`) and
prints the English translations the API does offer.

One deliberate change is made to the text on the way in: the Qur'anic recitation
marks (waqf signs and the small superscript letters, U+06D6–U+06ED) are removed.
They are pause and tajwīd aids rather than part of a word's spelling, and the
Amiri webfont has no glyphs for several of them, which breaks the letter joins on
screen. The dagger alef, which is a real long ā, is kept.

### Where the root and grammar come from

`build_morph.py` reads the Quranic Arabic Corpus morphology — the scholarly
word-by-word tagging of the whole Qur'an. Every word there is split into
segments (the *wa-*, the *al-*, the stem that carries the root, the attached
pronoun), each with its own tag. The script glues the segments back into one
word and turns the corpus shorthand into plain English: `PERF|VF:2|PASS|3FS`
becomes "Form II · past tense · passive · she / it". The translation table sits
near the top of the script if any wording needs changing.

`build.py` also holds a table of all 114 surah names (Arabic name, English name,
Makkan/Madinan). If a name ever needs correcting, it's near the top of that file.

---

## Publishing it

**Settings → Pages → Source: GitHub Actions.** The site goes live at
`https://<your-username>.github.io/<repo-name>/`.

To use your own domain, add it under **Settings → Pages → Custom domain** and
point a CNAME record at `<your-username>.github.io`.

---

## Notes

Transliteration follows a light academic scheme. The glosses are study notes for
learning vocabulary, not a translation of the Qur'an.
