# Flow typing

Typing practice that adapts to you: https://gh-alpha7.github.io/typing-lab/

Every round is a fresh paragraph of tricky word combinations. The site tracks which
characters, letter pairs and words you mistype or type slowly, then leans the next
paragraph toward those weak spots.

- **Flow** (`index.html`): text runs on one line past a fixed caret. The caret's colour
  shows which finger should press the next key.
- **Classic** (`classic/`): the first version, with everything on one page.

## Features

- Natural paragraphs: adaptive mode picks real, original sentences (`js/bank.js`) that
  contain your weak keys and pairs, then adds a short line for any missing character
- Spaced repetition: weak keys, pairs and words sit in Leitner boxes; due items come back
  more often, mastered ones rest. Weakness uses your recent error rate, so improvement counts
- Rhythm: a bar for every keystroke gap, a steadiness score, pauses and the keys you
  hesitate before
- Daily goal and streak: pick 5–30 minutes a day; the ring at the top fills as you practise
- Lesson path: 10 lessons from the home row to symbols; pass with 95% accuracy and the
  lesson's speed target to unlock the next
- Finger report: error rate, speed and share of keystrokes for each finger, with advice
- Timed tests (15 s, 30 s, 60 s, 2 min) with a best score for each length
- Code mode: JavaScript, Python, Go, SQL and HTML/CSS snippets; Enter at line ends,
  indentation filled in automatically
- Your own text: paste anything and practise it
- Mistake replay: retype the words and pairs you missed in the last round
- Daily 30-second warm-up before the first round of the day
- Ghost race against your best recent pace, and optional key sounds
- Share card: a PNG of your result with a slip heatmap
- Keyboard layouts (QWERTY, Dvorak, Colemak) and your own finger map
- Hindi on the Inscript layout: type on an English keyboard, each key becomes its Hindi letter
- Backup file and copy-paste sync code to move stats between devices
- Installable as an app (PWA) that also works offline

- Modes: adaptive, tough words, weak-key drill, numbers & symbols
- Key sets: a–z only, letters + capitals, letters + numbers, every key. Every paragraph
  uses every character of the chosen set, so rare keys like q, x, z get practice.
- Insights: keyboard error heatmap, weakest characters and pairs, what you press instead,
  slowest keys, missed words, progress chart, coaching tips
- Finger guide: your slowest words drawn on a keyboard coloured by finger, with the
  typing order and why the word is slow (same-finger jumps, one-hand words, Shift use)

No LLM calls: error detection and paragraph weighting are plain JavaScript in the browser.
Stats stay in the browser's localStorage.

## Local preview

A static site with no build step. Serve the folder, e.g. `npx serve .`.

## Deploy

GitHub Pages serves the `main` branch from the root.
