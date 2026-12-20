# Deckmonger

An incremental deckbuilder that runs in the browser. Your deck plays itself each turn, you buy and thin cards to grow the engine, then retire for permanent Renown.

Play: https://valerykurchev-bit.github.io/deckmonger/

Progress is saved in your browser. Use Copy save and Load to move it to another device.

## Online features

The Online button opens a public leaderboard and cloud saves. They use the free public API at restful-api.dev, so there is no server to run.

- A cloud save is one object on that service. Its ID is the save code. Anyone who has the code can load the save, so keep it private.
- The leaderboard is one shared object. Scores are sent by players' browsers and are not verified, and anyone who knows the object's ID can edit it.
- The free tier allows 50 requests a day per user and does not promise how long data is kept. The game keeps its own use well below that and works fully offline without it.
- To move to a real backend, change `NET` in `index.html`.
