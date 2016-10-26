# Create new game instance:
## request: PUT game.server.api
### header:
``` 
Cookie: player-id=player-unique-id; player-name=player-nick-name
```
## response:
### code: 200
### body:
```
{
    id: game_unique_id,
    status: open,
    board: {},
    players: array_of_players (including the host),
    host: host-player-id
}
```
# Get game status:
## request: GET game.server.api/[game-id]

# Start a game:
## request: GET game.server.api/[game-id]/start
### header:
```
Cookie: player-id=player-unique-id; player-name=player-nick-name
```
## response:
### code: 200
### body:
```
{
    id: game_unique_id,
    status: open,
    board: board: {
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
    players: array_of_players (including the host),
    host: host-player-id,
    active-player: active_player_id
}

## alternative responses:
### code: 403
### body: not a host for this game

### code: 403
### body: game not in open state

