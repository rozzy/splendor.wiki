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
# Game status:
## request: GET game.server.api/[game-id]
## response:
### code: 200
### body:
```
{
    id: game_unique_id,
    status: game_status,
    board: {board-status},
    players: array_of_players,
    host: host-player-id,
    active-player: active_player_id,
    final-round: boolean
}
```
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
```
## alternative responses:
### code: 403
### body: not a host for this game

### code: 403
### body: game not in open state

# Acquire tokens action:
## request: PUT game.server.api/[game-id]/acquire-tokens
### header:
```
Cookie: player-id=player-unique-id; player-name=player-nick-name
```
### body:
```
{
    tokens: array_of_token_type-value_pair[]
}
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
    active-player: active_player_id (next player),
    final-round: boolean
}
```
## alternative responses:
### code: 403
### body: not your turn

### code: 403
### body: too much tokens in hand

### code: 403
### body: tokens not available

### code: 403
### body: not enough tokens in one color

# Reserve a card:
## request: PUT game.server.api/[game-id]/reserve-card
### header:
```
Cookie: player-id=player-unique-id; player-name=player-nick-name
```
### body:
```
{
    card: card-id
}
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
    players: array_of_players,
    host: host-player-id,
    active-player: active_player_id, (next)
    final-round: boolean
}
```
## alternative responses:
### code: 403
### body: not your turn

### code: 403
### body: too much cards reserved

### code: 403
### body: card not available

# Purchase a card:
## request: PUT game.server.api/[game-id]/purchase-card
### header:
```
Cookie: player-id=player-unique-id; player-name=player-nick-name
```
### body:
```
{
    card: card-id,
    tokens-spent: array_of_tokens[]
}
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
    players: array_of_players,
    host: host-player-id,
    active-player: active_player_id, (next)
    final-round: boolean
}
```
## alternative responses:
### code: 403
### body: not your turn

### code: 403
### body: card not available

### code: 403
### body: not enough tokens/bonus
