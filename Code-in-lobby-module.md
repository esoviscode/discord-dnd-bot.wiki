## Classes:
### User:
defines discord user representation in context of the game and lobby
### Multiverse:
contains all the games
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
        - user_channel_id: private discord channel id
        - username: username
    - returns: None
- **all_users_ready**(): checks if all users are ready in lobby
    - returns boolean
