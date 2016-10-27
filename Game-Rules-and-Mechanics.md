# Players
Game can be played with 2-4 players.

Structure:
```javascript
player = {
    id: player_unique_id,
    name: string,
    cards: array_of_purchased_cards[],
    reserved-cards: array_of_reserved_cards[],
    tokens: [{type:token_type, value:number},...],
    nobles: array_of_nobles[],
    prestige: number
}
```

# Game Content
## Chips (aka Tokens)
There are 40 chips of 6 types (colors) in the game:
* emerald (7)
* sapphire (7)
* ruby (7)
* diamond (7)
* onyx (7)
* gold (5)

Tokens representing gems are the currency in the game and players use them to pay for Development Cards. Gold tokens are a little bit different, they have special meaning - like jokers - can represent any gem type.

Structure:
```javascript
token = {type: e|s|r|d|o|g}
```

## Development Cards
There are 90 Development Cards in three decks:
* level 1 (40)
* level 2 (30)
* level 3 (20)

All cards have their cost (amount of tokens required to purchase the card) and all give constant bonus on one token of specified type. Some cards (more expensive ones) give also prestige points.
Basically, the easiest to get (cheapest) are the cards from level 1 deck. The hardest to get (but also the most valuable ones) are in the level 3 deck.

Sample cards:

![](http://www.spacecowboys.fr/img/games/splendor/cards/card8.jpg)

This cards costs seven emerald (green) tokens; gives a ruby (red) bonus and brings 4 prestige points.

![](http://www.spacecowboys.fr/img/games/splendor/cards/card6.jpg)

This cards costs two diamonds (white), two ruby (red) and three onyx (chocolate) tokens; gives a ruby (red) bonus and 1 prestige point.

![](http://www.spacecowboys.fr/img/games/splendor/cards/card4.jpg)

And this cards costs one emerald (green), three ruby (red) and one onyx (chocolate) tokens; gives an onyx (chocolate) bonus but no prestige points.

Structure:
```javascript
card = {
    id: card_unique_id,
    level: 1|2|3,
    cost: [{type:token_type, value:number},...],
    bonus: {type:token_type, value:number},
    prestige: number
}
```
## Noble tiles
There are 10 different noble tiles.
Each is unique and has different combination of bonuses required for a player to be rewarded with this noble visit (and the prestige that this brings).

Tiles in the game:
![](http://boardgameblueprint.com/wp-content/uploads/2014/10/1-Nobels-1024x415.jpg)

Structure:
```javascript
noble = {
    id: noble_unique_id,
    bonus-threshold: [{type:token_type, value:number},...],
    prestige: number
}
```

#Game state (board) setup
When the game is started:
* all three decks of Development Cards are shuffled (separately) and four cards of each deck are revealed (i.e. set up in game state API and consequently presented face-up on the board)
* Noble Tiles are shuffled and [no-of-players]+1 tile are revealed (i.e. set up in game state and so presented on the board)
* available tokens are setup (and so placed in separate piles on the board) according to the rules:
 * if [no-of-players] = 2 -> 4 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 3 -> 5 tokens of each stone-color (and 5 gold tokens) are available
 * if [no-of-players] = 4 -> 7 tokens of each stone-color (and 5 gold tokens) are available
* the host (1st player) turn starts

Structure:
```javascript
game = {
    id: game_unique_id,
    status: open|started|finished,
    board: {
        cards: {
            level1: array_of_cards[],
            level2: array_of_cards[],
            level3: array_of_cards[]
        },
        nobles: array_of_nobles[],
        tokens: {
            e: number,
            s: number,
            r: number,
            d: number,
            o: number,
            g: number
        }
    },
    players: array_of_players,
    active-player: active_player_id,
    final-round: boolean,
    host: host_player_id,
    winner: null|winner_player_id (when game status = `finished`)
}
```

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
* this action allowed only for token colors with 4 or more tokens available
* as a player can never have more than 10 tokens (including Gold ones) so he is limited to select no more than (10 - current-player-token-sum)

### Action C - Card Reservation
* reserved card is taken from the board and assigned to the player's _reserved-cards_
* the card is to be replaced by the new one revealed from the same level pool (if there are any left)
* when reserving a card player is given one Gold token, but only if:
 * there are still Gold tokens available
 * player has less than 10 tokens in his pool
* a player cannot can never have more than 3 cards reserved at once, so this action is not permitted if player has already 3 cards assigned to _reserved-cards_
* previously reserved cards cannot be returned (player can only buy them)

### Action D - Card Purchase 
* to purchase a Development Card a player must spend the number of tokens as indicated on the Card
* player can choose to purchase any of revealed Cards or any of previously reserved Cards
* Card can be paid by any combination of:
 * tokens owned by player according to their colors
 * bonuses given by Development Cards owned by the player (but not _reserved_cards_!)
 * gold tokens owned by player - treated as "jokers" that can replace any stone-color
* purchased Card is assigned to player's _cards_ pool and removed from revealed board cards (or _reserved-cards_)
* if the card is purchased from board, the card is to be replaced by the new one revealed from the same level pool (if there are any left)

## Post-turn operations
* if any card has been taken from the board, it is replaced by new one from the same pool (if there are any left).
* if any player has enough bonus points (not the tokens!) to attract a noble (i.e. equal or more then its bonus-threshold) the tile is assigned to him (and prestige points increased respectively). Tile is removed from board (noble tiles are not replaced during the game)
* if any player reaches 15 prestige points, the _final round_ is indicated and game is continued only to let all players play the same number of turns and is to be finished
* if _final round_ is indicated and all players played the same amount of turns, game status is changed to finished and the winner is calculated and assigned to the game state. 
* if the game is not finished, turn of the next player starts

# End of the Game - Calculating the Winner
When the game status is `finished' (i.e. at least one player has 15 or more prestige points and all players played the same amount of turns, the player who has the highest number of prestige points (from purchased Development Cards and given Noble Tiles) is declared the winner. In case of a tie, the player who has purchased the fewest Development Cards wins.