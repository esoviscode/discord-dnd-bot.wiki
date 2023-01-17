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