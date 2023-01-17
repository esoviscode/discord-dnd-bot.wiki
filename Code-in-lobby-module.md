## Classes:

### User:
defines discord user representation in context of the game and lobby

### Multiverse:
contains the list of all the games (objects of [Game](/esoviscode/discord-bot/wiki/Code-in-lobby-module#game) class) that are being played
- **get_game**(*token*): returns game object with given token
    - params:
        - *token* - game token
    - returns: game object

### Game:
represents particular games and lobbies
- **add_player**(*user_id, user_channel_id, username*): adds player to the game
    - params:
        - user_id: users discord id
        - user_channel_id: private discord channel id
        - username: username
    - returns: None
- **add_host**(*user_id, user_channel_id, username*): adds player as the host to the game
    - params:
        - user_id: users discord id
        - user_channel_id: private discord message channel with host
        - username: discord username
    - returns: None
- **all_users_ready**(): checks if all users in lobby are ready
    - returns boolean

### HandlerCreate:
handles joining to the lobby
- **generate_game_id**(): generates unique and random game token
    - returns: int
- **create_lobby**(*host_id, host_dm_channel, host_username*): creates an actual lobby and returns status
    - params:
        - host_id: discord id of the host/user who used the command
        - host_dm_channel: discord private channel
        - host_username: username
    - returns: 
        - boolean -> if game was created successfully
        - int -> game token
        - string -> optional error message

### HandlerJoin:
handles joining to the lobby
- **join_lobby**(*token, user_id, user_dm_channel, username*): tries to join the player to the lobby
    - params:
        - token: token of the lobby/game
        - user_id: user discord id
        - user_dm_channel: users private channel 
        - username: username
    - returns: *boolean*
        - true if everything went correctly
            - second argument is an empty string;
        - false if an error happened
            - players in lobby is the third argument (list consisting of (player name, readiness, is_host, id_player) tuple),
            - error message is the fourth argument

### HandlerStart:
handles starting of the game when all players in lobby are ready
- **start_game**(*token, user_id*): on lobby, starts a game; have an effect when used by the host of the lobby
    - params:
        - token: game token
        - user_id: id of the user who ran the command or the host that pressed the start button
    - returns:
        - boolean -> if game started successfully
        - int -> list of users
        - string -> optional error message


## Database interface
Functions representing database queries

- **player_eq**(*id_player*): returns Player's Equipment object
  - params:
    - id_player: player's id
  - returns Equipment

- **nearby_entities**(*id_player*): returns list of entities in Player's view range
  - params:
    - id_player: player's id
  - returns Entity[]

- **player_skills**(*id_player*): returns list of Player's skills
  - params:
    - id_player: player's id
  - returns Skill[]

- **get_creature**(*id_creature*): returns Creature object (especially its stats)
  - params:
    - id_creature: creture's id
  - returns Creature

- **creature_items**(*id_creature*): returns list of Creature's items
  - params:
    - id_creature: creture's id
  - returns Item[]

- **game_entities**(*id_game*): returns list of all entities in a game
  - params:
    - id_game: game's id
  - returns Entity[]

- **creature_by_entity**(*id_entity*): returns Creature object by its Entity
  - params:
    - id_entity: entity's id
  - returns Creature

- **player_by_creature**(*id_creature*): returns Player object by its Creature
  - params:
    - id_creature: creature's id
  - returns Player

- **player_by_entity**(*id_entity*): returns Player object by its Entity
  - params:
    - id_entity: entity's id
  - returns Player

- **new_entity**(*entity*): creates entity in game
  - params:
    - entity: Entity object
  - returns bool

- **new_creature**(*creature*): creates creature in game
  - params:
    - creature: Creature object
  - returns bool

- **new_creature**(*creature*): creates creature in game
  - params:
    - creature: Creature object
  - returns bool

- **new_skill**(*skill*): creates new skill
  - params:
    - skill: skill object
  - returns bool

- **add_skill**(*id_skill*, *id_entity*): adds skill to an Entity
  - params:
    - id_skill: Skill's id
    - id_enetity: Enetity's id
  - returns bool

- **new_item**(*item*): creates new item
  - params:
    - item: Item object
  - returns bool

- **add_item**(*id_item*, *id_creature*, amount): adds Item of specified amount to a Creature
  - params:
    - id_item: Item's id
    - id_creature: Item's id
    - amount: Item's amount
  - returns bool

- **new_event**(*event*): creates new Event
  - params:
    - event: Event object
  - returns bool

- **new_dialog**(*dialog*): creates new Dialog
  - params:
    - dialog: Dialog object
  - returns bool

- **new_player**(*player*): creates new Player of a User
  - params:
    - player: Player object
  - returns bool