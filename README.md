# NYE game show night

A party game for a TV and phones: trivia, a survey feud and a deal game.
Open the page on the laptop connected to the TV and press "Host a game on this screen". Guests scan the QR code to play.

## Where the questions come from

Everything is picked by hand and included in the game file, sorted by category and difficulty (easy, medium, hard).

- Trivia (352 questions, 16 categories) and the Big Board (178 clues, 20 categories): [OpenTriviaQA](https://github.com/uberspot/OpenTriviaQA), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes: punctuation repaired, a few phrases trimmed, categories, difficulty and accepted answers added. This selection is shared under the same license.
- Surveys (144): [ProtoQA](https://github.com/iesl/protoqa-data), a research dataset of Family Feud surveys, licensed CC BY 4.0. Changes: capitals and typos repaired, themes and difficulty added.
- Optional extras fetched from the host panel: [The Trivia API](https://the-trivia-api.com) (CC BY-NC 4.0, non-commercial use) and random ProtoQA surveys. These are not reviewed.

## Logos

The four game signs are drawn as vectors inside `index.html`, with copies in `logos/`. Lettering is based on [Bowlby One](https://fonts.google.com/specimen/Bowlby+One) (SIL Open Font License).
