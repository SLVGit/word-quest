# Word Quest

_The quest to learn how words work._

A browser word game for Year 1 to Year 5 students, aligned to the Western Australian Curriculum: English (SCSA, based on Australian Curriculum v9).

Quinn the quokka guides players through three games:

| Game | What the player does | Curriculum focus |
|---|---|---|
| **Spell It** | Hears a word, reads a clue, types the spelling | Phonic and word knowledge (WA2ELAP3–6, WA3ELAP1–4) |
| **Word Detective** | Picks what a word means, or the right homophone | Vocabulary, homophones, apostrophes, tense (WA2ELALA4, WA2ELAP3, WA3ELALA3/5/6, WA3ELAP3) |
| **Sentence Builder** | Orders colour-coded word tiles into a sentence | Compound sentences, noun groups, list commas, subject–verb agreement (WA2ELALA1/2/5, WA3ELALA1/3/6) |

Players set up a profile with their name, an icon that matches their interests (soccer, footy, dinosaurs, art, space and more) and the year they start at (Year 1 to 5). Points, streak bonuses, levels and badges reward play. Three strong rounds (5+ out of 6) in a game move that game up a year, and every round above the starting year keeps one review question from the year below.

| Year | Spell It | Word Detective | Sentence Builder |
|---|---|---|---|
| 1 | 20 | 20 | 15 |
| 2 | 20 | 23 | 20 |
| 3 | 20 | 26 | 20 |
| 4 | 20 | 20 | 15 |
| 5 | 20 | 20 | 15 |

## Run it

No build step. Open `index.html` in a browser. Progress is saved in that browser (localStorage).

## Add or edit questions

Questions live in `content/year1.js` to `content/year5.js`. The comment at the top of each file explains the fields. To add a new year level, copy one of these files (e.g. `content/year6.js` setting `CONTENT.y6`), add a `<script>` tag for it in `index.html`, and add `"y6"` to `LADDER`.

## Hosting

Any static host works: GitHub Pages (free for public repos), Netlify or Cloudflare Pages.
