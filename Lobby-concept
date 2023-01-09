## Creating lobby sequence

1. Host call `/create` command on private channel or server.
    - system sends message which contains *token* and **Join button**
2. Every player (except the host) clicks the button or calls `/join <token>`
   command
    - bot messages the player:
        - which players are in the lobby and if they are ready
        - what are the settings of the game (campain, difficulty, etc.)
        - the *Ready button* to define his readiness
3. The host is able to change the game settings
   - a button or buttons
4. If everyone is ready, the host will receive the **start button** 
5. Host klika przycisk start
    - w ramach dewelopmentu zostanie wyświetlone każdemu graczowi, że gra
      została rozpoczęta z danymi graczami
5. Host click the start button
   - every player will receive message informing that the game has started and
     what players are in the game

## Commands

`/create` -> Bot creates a new game object and adds it to the collection of open
games. Creates a unique id for this game and a unique password among all games
in the lobby state. Bot also creates a new game record in Game table in
database, sets discord identity of caller as id_host. It also creates a new
Player record with id of the host.

`/join token` -> Bot seeks for the game linked with this password in the
collection of games in the lobby state. If succeeded (and id_campaign is NULL
which means the game is newly created, not resumed) it creates a new Player
record linked with this game. Otherwise it gives a proper statement. It should
also check if number of players in this game is lower than limit.

`/start token` -> Bot checks if the discord member who wrote that command is a
host of a game with the given password. If so and if the game is in a lobby
state, it initiates the game -> changes game_state to starting if the game is
resumed (id_campaign is NULL) or active when it is newly created and if so, it
also creates new campaign record. Otherwise it gives a proper statement.

`/resume token` -> Bot checks if the discord member who wrote that command is
the host of the game with the given id. If so and if game_state of this game is
inactive it changes it to lobby state. Otherwise it gives a proper statement.

## Entities description
- Game - main entity set, each entity describes single game. 
- User - describes a single player in a game. It is linked with the discord account and with the game.

## Entities structure

### Game
* **id_game**: long
* **password**: string  \
password which each player must type (after join command)
* **id_host**: long  \
id of the discord account of the host of this game
* **id_campaign**: long  \
it describes campaign (it is not used in the lobby), possibly it is set after
going from starting to active.
* **game_state**: enum  \
game can be in the following states: \
 *lobby* -> in the first phase \
 starting -> when characters are created \
 *active* -> when is played \
 *inactive* -> when is stopped (host quitted) \
 *finished* -> when the game is over(possibly a candidate to delete from database)

### User
* **id_user**: long
* **id_game**: long \
foreign key to the Game table
* **discord_id**: long \
discord id of the player
