# NYE game show night

A party game for a TV and phones: trivia, a survey feud and a deal game.
Open the page on the laptop connected to the TV and press "Host a game on this screen". Guests scan the QR code to play.

## Where the questions come from

Everything is picked by hand and included in the game file, sorted by category and difficulty (easy, medium, hard).

- Trivia and the Big Board (174 clues, 20 categories): [OpenTriviaQA](https://github.com/uberspot/OpenTriviaQA) and [Open Trivia Database](https://opentdb.com) (via [OTDB-Source](https://github.com/QuartzWarrior/OTDB-Source)), both licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). 638 trivia questions in 17 categories. Changes: wording and punctuation repaired, answers cleaned up, extra accepted answers, categories and difficulty added. These questions stay under CC BY-SA 4.0.
- Best picks: every question was rated by two independent AI reviewers for how many people would get it and how fun it is. The first number on each line is the difficulty from those ratings; a minus sign keeps it out of the default set. Default: 398 trivia questions, 63 surveys, 116 board clues.
- Surveys (144): [ProtoQA](https://github.com/iesl/protoqa-data), a research dataset of Family Feud surveys, licensed CC BY 4.0. Changes: capitals and typos repaired, themes and difficulty added.
- Optional extras fetched from the host panel: [The Trivia API](https://the-trivia-api.com) (CC BY-NC 4.0, non-commercial use) and random ProtoQA surveys. These are not reviewed.

## Optional twists

Each game's setup has one, and all of them start off.

- Pub Trivia, double or nothing: once a game, a team can bet a round before it starts. At least 60% right counts double; fewer, and the round's points are gone.
- Friendly Feud, Fast Final: two winners answer five quick surveys in 25 and 30 seconds. 200 points or more wins 1,000 extra for everyone on the team; otherwise they each get the total.
- The Big Board, hidden doubles: one or two secret clues. Whoever picks one plays alone and bets from 100 up to their board score, or 1,000 if that is more.

## Logos

The four game signs are drawn as vectors inside `index.html`, with copies in `logos/`. Lettering is based on [Bowlby One](https://fonts.google.com/specimen/Bowlby+One) (SIL Open Font License).
