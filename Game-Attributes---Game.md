# Game

* Player(s) - do we want to cap this number? I think we could essentially just have this as a array of foreign keys to players if we're using MongoDB. If we're going relational, may be harder.

* Players hands - the tiles that they've drawn. In order to prevent people from like refreshing the app or whatever to reroll their hand, we'll have to persist this data. Probably just a similarly sized array as above? Perhaps there's a better way to store this, though... A potential (and potentially complex) solution would be to nest a player object in the game Document, and just have a list of those player objects. See [https://docs.mongodb.com/manual/tutorial/query-embedded-documents/](https://docs.mongodb.com/manual/tutorial/query-embedded-documents/)

* List of tiles that haven't been handed out already - essentially the bag for scrabble.

* List of tiles already on the board with their positions - Not sure the best way to store this. An array where index of array matches index on board would be easiest, but not most performant. 
