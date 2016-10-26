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

Structure:
    token = {type: e|s|r|d|o|g}

## Development Cards
There are 90 Development Cards in three decks:
* level 1 (40)
* level 2 (30)
* level 3 (20)

Structure:
    card = {
            id: card_unique_id
            level: 1|2|3
            cost: [{token_type, value},...]
            bonus: {token_type, value}
           }

## Noble tiles
There are 10 different noble tiles.


#Game state (board) setup
When the game is started:
* all three decks of Development Cards are shuffled (separately) and four cards of each deck are revealed (i.e. set up in game state API and consequently presented face-up on the board)
* Noble Tiles are shuffled and [no-of-players]+1 tile are revealed (i.e. set up in game state and so presented on the board)
* available tokens are setup (and so placed in separate piles on the board) according to the rules:
 * if [no-of-players] = 2 -> 4 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 3 -> 5 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 4 -> 7 tokens of each stone-color (and 5 gold tokens) are available
* the first player who joined after the host turn starts

#Turns
## Active player
The player whose turn started become _active player_. It is indicated in the game state API and should be reflected in frontend application for all players. _Active player_ can update the game state API (thru manipulating the board in frontend application with any valid action). Other players cannot update game state (i.e. their requests to game API are ignored with "not permitted" error response, frontend application should remain "passive" for them - no action is "clickable").

## Valid Actions
On their turn a player can update the game sate by performing *one* of the following actions:
* (A) acquire 3 different colors from currently available stone-color tokens (emerald, sapphire, ruby, diamond, onyx)
* (B) acquire 2 tokens of the same stone-color (Emerald, Sapphire, Ruby, Diamond, Onyx) -> tokens become assigned to the player's pool and are subtracted from _available tokens_
* (C) reserve 1 Development Card (whichever Development Card from currently revealed ones) and be given 1 Gold token (if available)
* (D) purchase 1 Development Card (either one from currently revealed ones or any of previously reserved by the player)

## Action Details:
### Action A - Three Tokens
* selected tokens become assigned to the player's pool and are subtracted from _available tokens_
* as a player can never have more than 10 tokens (including Gold ones) so he is limited to select no more than (10 - current-player-token-sum)

### Action B - Two Same Tokens
* selected tokens become assigned to the player's pool and are subtracted from _available tokens_
* this action allowe only for token colors with 4 or more tokens available
* as a player can never have more than 10 tokens (including Gold ones) so he is limited to select no more than (10 - current-player-token-sum)

### Action C - Card Reservation
* reserved card is taken from the board and assigned to the player's _reserved-cards_
* the card is to be replaced by the new one revealed from the same level pool (if there are any left)
* when reserving a card player is given one Gold token, but only if:
 * there are still Gold tokens available
 * player has less than 10 tokens in his pool
* a player cannot can never have more than 3 cards reserved at once, so this action is not permitted if player has already 3 cards assigned to _reserved-cards_

### Action D - Card Purchase 
[TBD]






## Action Restrictions
* a player can never have more than 10 tokens (including Gold ones) so if his action caused player's token pool to increase (a,b,c) - it must be validated and tokens exceeding the maximum must be returned
* a player cannot perform action (b) if there are less than 4 tokens of that color available
* a player cannot perform action (c) if has already three cards reserved