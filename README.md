# NYE game show night

A party game for a TV and phones: trivia, a survey feud and a deal game.
Open the page on the laptop connected to the TV and press "Host a game on this screen". Guests scan the QR code to play.

## Where the questions come from

The game fetches its questions when the host screen first opens, and keeps them in that browser:

- Trivia: [Open Trivia Database](https://opentdb.com), licensed CC BY-SA 4.0.
- Clue board: [The Trivia API](https://the-trivia-api.com), licensed CC BY-NC 4.0 (non-commercial use).
- Surveys: the [ProtoQA dataset](https://huggingface.co/datasets/community-datasets/proto_qa) of Family Feud survey questions, licensed CC BY 4.0.

A small backup set written for this game is used only if those cannot be reached.
