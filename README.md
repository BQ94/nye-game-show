# NYE game show night

A party game for a TV and phones: trivia, a survey feud and a deal game.
Open the page on the laptop connected to the TV and press "Host a game on this screen". Guests scan the QR code to play.

## Where the questions come from

- Clue board: 25 clues from [The Trivia API](https://the-trivia-api.com) (CC BY-NC 4.0, non-commercial use), picked by hand and included in the game file.
- Pub trivia: fetched from The Trivia API when the host screen first opens, and kept in that browser.
- Surveys: fetched from the [ProtoQA dataset](https://huggingface.co/datasets/community-datasets/proto_qa) of Family Feud survey questions (CC BY 4.0).

A small backup set written for this game is used for trivia and surveys only if those cannot be reached.
