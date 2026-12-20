# Next Pass

A study tool that answers one question: what should I review today, from my own notes?

Paste a page of your notes. Next Pass turns its key ideas into recall cards, gives every card its own
review date, and puts a single number at the top of the page: how many ideas are due today.

Built for Cosmo Hacks 2026, theme: Tech for Student & Community Life.

## Why

Most study tools ask you to answer a question someone else wrote about a page they chose. The useful
moment is smaller and more specific: you have your own page, you have a pass of ten minutes, and you
need to know which ideas from it are worth pulling out of memory right now.

A page of notes does not become knowledge by being read again. It becomes knowledge by coming back,
one idea at a time, on dates that spread out as each idea sticks.

## What it does

1. **Builds the cards.** It reads the page, picks the ideas worth recalling (repeated two-word phrases
   first, then the long technical words that carry a page), and for each idea takes the sentence it
   lives in, preferring the sentence with the most context. The card is that sentence with the idea
   blanked out.
2. **One number at the top.** How many ideas are due today. Nothing else competes with it.
3. **Grades your recall.** You type the missing idea. Grading is word by word on stems, with a
   one-letter tolerance on long words, so "retrieval" matches "retrieve" but "recognition" does not
   match "recall". No model, no network.
4. **Schedules each idea separately.** Right, and the card moves out: 1 day, 2, 4, 8, up to 60. Wrong,
   and it comes back tomorrow and once more before the pass ends.
5. **A map of the ideas.** Two ideas are joined when they appear in the same sentence of your notes.
   Colour is the card's state: due, learning, mastered. You can see the part of the page you have
   never recalled as a cluster of red.
6. **A mastery sheet you can hand to someone.** One export produces a static HTML page: every idea,
   how many times you got it right, how many times you missed it, the next review date, and a single
   mastery percentage. It opens anywhere, needs no account, and is the thing a parent, a teacher or a
   study partner can actually read.
7. **Progress stays in the browser.** localStorage, no account. Rebuilding cards from the same page
   keeps the progress you already have on the ideas that are still there.

## How the scheduling works

- A card you answer right doubles its interval, starting at one day and capping at 60.
- A card you miss drops to zero and is due tomorrow, and is pushed back into the current pass so you
  see it again before you stop.
- "Mastered" means answered right at least twice and not due yet. It is a plain rule, not a model,
  and it is deliberately conservative.

## Honest limits

- Grading is word-level. It rewards the idea coming back, not an elegant sentence, and it cannot tell
  a correct paraphrase with different vocabulary from a wrong answer. Show answer exists for that.
- Cards are only as good as the page. A page of pure narrative gives weak cards; a page with a
  technical vocabulary gives good ones.
- The idea map is built from shared sentences, not from meaning. Two ideas that are related but never
  appear together stay unjoined.
- It is a scheduler and a grader, not a tutor. It will not explain the page.

## Run it

Open `index.html`. One file, no dependencies, no build step, nothing leaves the page.

## Files

- `index.html` - the whole tool
- `test.js`, `test2.js` - headless tests: card building, grading right and wrong, requeue on a miss,
  mastery sheet generation, and a console-error check

MIT licensed.
