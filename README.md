# Word Quest

_The quest to learn how words work._

A browser word game for Year 2 and Year 3 students, aligned to the Western Australian Curriculum: English (SCSA, based on Australian Curriculum v9).

Quinn the quokka guides players through three games:

| Game | What the player does | Curriculum focus |
|---|---|---|
| **Spell It** | Hears a word, reads a clue, types the spelling | Phonic and word knowledge (WA2ELAP3–6, WA3ELAP1–4) |
| **Word Detective** | Picks what a word means, or the right homophone | Vocabulary, homophones, apostrophes, tense (WA2ELALA4, WA2ELAP3, WA3ELALA3/5/6, WA3ELAP3) |
| **Sentence Builder** | Orders colour-coded word tiles into a sentence | Compound sentences, noun groups, list commas, subject–verb agreement (WA2ELALA1/2/5, WA3ELALA1/3/6) |

Points, streak bonuses, levels and badges reward play. Each game starts at Year 2. Three strong rounds (5+ out of 6) move that game up to Year 3, and Year 3 rounds keep one Year 2 review question.

## Run it

No build step. Open `index.html` in a browser. Progress is saved in that browser (localStorage).

## Add or edit questions

Questions live in `content/year2.js` and `content/year3.js`. The comment at the top of each file explains the fields. To add a new year level, copy one of these files (e.g. `content/year4.js` setting `CONTENT.y4`), add a `<script>` tag for it in `index.html`, and add `"y4"` to `LADDER`.

## Hosting

Any static host works: GitHub Pages (free for public repos), Netlify or Cloudflare Pages.
