# Läsfart

A web game that trains children to read faster while keeping their comprehension. Hobby project. The game is in Swedish and aimed at children aged 6 to 13. Code comments, docs and commits are in English.

## Principles not to change without asking

- No ads, no purchases, no pay-to-win. Rewards (stars, the animal ladder, days in a row) may only be based on how the child actually reads.
- No accounts and no server. Progress is stored in the browser's localStorage under the key `lasfart-v1`.
- No build step. The files in the root are published exactly as they are.
- Nothing is loaded from other sites. The fonts Atkinson Hyperlegible and Fredoka are in `fonts/` (SIL OFL, license texts alongside) and loaded with `@font-face` in `index.html`. Do not link to Google Fonts, it sends the visitor's IP address to Google.
- Comprehension controls speed. In Läsbanan the next text only gets faster when the child answers the questions correctly.
- The youngest are never rushed. Children who are still decoding read in their own pace by default.

## Structure

```
index.html   the game: HTML, CSS and JS in one file
content.js   parsers for texter.md and ord.md (shared with the check script)
texter.md    all texts and questions for Läsbanan
ord.md       the words for Blixtordet and their lookalikes
fonts/       the fonts (woff2) with their OFL licenses
CHANGELOG.md release notes, newest first; add an entry for every change players notice
CNAME        custom domain for GitHub Pages
.nojekyll    makes GitHub Pages serve the .md files as they are
scripts/
  check-content.js   checks the content files
.github/workflows/check.yml   runs the check script on push and pull request
```

## Game modes

**Läsbanan.** A text is shown one word at a time (two at a time on level Stor), followed by three multiple-choice questions. There are two paces, chosen before the text starts and saved per player in `pace`:

- *I min takt* (`own`, default on Liten): each word stays until the child taps Nästa, and Förra goes back one word. The speed is measured but never forced. A record requires all answers right, so tapping through without reading does not pay off. Taps within 250 ms are ignored.
- *Automatiskt* (`auto`, default on Mellan and Stor): words advance at a chosen speed in words per minute. All right raises the speed by 12 % for the next text, one wrong keeps it, more wrong lowers it by 10 %. A record requires at most one wrong answer.

Changing level resets the pace to the level's default. Moving down a level also caps the speed at that level's starting speed.

Texts are picked at random among those the player has not read, and read texts are saved per level by title in `seen`. A text counts as read once it has been shown in full. When all are read the bank starts over, but the most recently read text never comes twice in a row.

**Blixtordet.** A word is shown briefly between a fixation cross and a mask. The child then picks the right word out of four. The display time gets shorter after a right answer (15 %, but 8 % on Liten) and 25 % longer after a wrong one, up to 3 seconds. Liten starts at 1.5 seconds. The wrong options are primarily similar real words from `ord.md`. About every third time one of them is replaced by a generated misspelling of the right word.

**The animal ladder.** The record in words per minute decides which animal the child is, from snail (0) via tortoise (40), rabbit (70), fox (110), horse (160) and cheetah (220) to peregrine falcon (300).

## Content files

The formats are described at the top of each file. Most important: in `texter.md` the correct answer always comes first among the options, and titles must be unique within a level because read texts are saved by title.

Requirements for new content:
- Correct Swedish spelling and grammar. Proofread everything before committing, since the game teaches children to read.
- Facts must be right. Prefer ”ungefär” and ”omkring” to exact figures that are uncertain.
- About half facts and half stories, with something that makes the text interesting or a little exciting.
- Approximate length: Liten 30–45 words, Mellan 60–90 words, Stor 90–130 words.
- The questions must be answerable from the text, and the wrong options plausible but clearly wrong.
- In `ord.md` the lookalikes must be real words that children recognise. No swearing or unsuitable words.
- Swedish quotation marks (” ”) and en dashes (–) in text that children read.

Run `node scripts/check-content.js` after every content change.

## Running locally

```
npx serve .
```

Run it in the repo root (or use any other static server, such as `python3 -m http.server`). The page needs a server because it fetches `texter.md` and `ord.md`. Opening `index.html` directly as a file does not work.

## Publishing

GitHub Pages publishes the `main` branch from the root. A push to `main` is live after a minute or so at https://lashastighet.chandler.se (the `CNAME` file; the DNS record points to `dlundin-private.github.io`). The old address dlundin-private.github.io/lashastighet/ redirects there. The check script runs in GitHub Actions at the same time. A failure there does not stop publishing, so run `node scripts/check-content.js` before pushing.

Saved progress in `localStorage` belongs to the domain. Do not change domain, or every player starts over.
