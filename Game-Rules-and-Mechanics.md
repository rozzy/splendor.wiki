# Players
Game can be played with 2-4 players.

# Game Content
## Chips (aka Tokens)
There are 40 chips of 6 types (colors) in the game:
* emerald (7)
* sapphire (7)
* ruby (7)
* diamond (7)
* onyx (7)
* gold (5)
## Development Cards
There are 90 Development Cards in three decks:
level 1 (40)
level 2 (30)
level 3 (20)
## Noble tiles
There are 10 different noble tiles.

#Game state (board) setup
When the game is started:
* all three decks of development cards are shuffled (separately) and four cards of each deck are revealed (i.e. set up in game state API and consequently presented face-up on the board)
* noble tiles are shuffled and [no-of-players]+1 tile are revealed (i.e. set up in game state and so presented on the board)
* available tokens are setup (and so placed in separate piles on the board) according to the rules:
 * if [no-of-players] = 2 -> 4 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 3 -> 5 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 4 -> 7 tokens of each stone-color (and 5 gold tokens) are available
* the first player who joined after the host turn starts

#Turns
## Active player
The player whose turn started become _active player_. It is indicated in the game state API and should be reflected in frontend application for all players. _Active player_ can update the game state API (thru manipulating the board in frontend application with any valid action). Other players cannot update game state (i.e. their requests to game API are ignored with "not permitted" error response, frontend application should remain "passive" for them - no action is "clickable").

## Valid Actions
[TBD]