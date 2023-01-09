
A turn-based multiplayer game that is loosely based on D&D, with the action taking place in a dungeon. 

The players explore a dungeon in a party, interacting with the game in a turn-based fashion. The enemies are also a part of the turn order, that means that they can move in between the players' moves. The game is meant to be played by 2-6 players.

The game is played by interacting with a bot on Discord via clicking buttons and
sending commands on a private chat with the bot.

- [Modules concept](#modules-concept)
  - [Modules](#modules)
  - [Discord module](#discord-module)
    - [Description](#description)
    - [Submodules](#submodules)
  - [Game logic module](#game-logic-module)
    - [Description](#description-1)
    - [Submodules](#submodules-1)
  - [Database module](#database-module)
    - [Description](#description-2)
    - [Submodules](#submodules-2)
- [How to start a game](#how-to-start-a-game)
- [How to end the game](#how-to-end-the-game)
- [Lobby concept](#lobby-concept)
  - [Creating lobby sequence](#creating-lobby-sequence)
  - [Commands](#commands)
  - [Entities description](#entities-description)
  - [Entities structure](#entities-structure)
    - [Game](#game)
    - [User](#user)
- [Class diagram](#class-diagram)

# Modules concept

## Modules
- discord
- game logic
- communication with database

Modules consist of submodules. A single module provides some functionalities of submodules

## Discord module

### Description
A module that implements discord.py support.
- registers the bot
- registers commands
- provides communication with discord
- stores identification numbres of channels and users

### Submodules
- communication - direct communication with users
    - every command is a different *module*
- init - initialization of bot


## Game logic module

### Description
A module that handles every event that takes place during the game.
- moving on the map
- the combat system
- the turn system
- character management:
    - equipment
    - skills
- creating characters
- generaing map graphics and user interface
- the story system :
    - generating game scenario
    - describing the world by Game Master
    - generating random events
- handling events between dungeons
- handling player-related events/actions (e.g. debuff)
Moduł definiuje model danych

### Submodules
- graphics generating 
    - generating map from player's perspective
- data (prototype)
    - contains classes e.g. player, creature, item, game
- lobby
    - creates lobby and adds players to it
- story and events
    - knows everything that happens in the game
    - manages actions of creatures
    - makes important decisions
- turns
    - makes the movements of creatures 
    - checks if special event happened, that leads to interruption of action
- character management
    - allows editing equipment of the player

    - provides information about statistics, equipment and inventory



## Database module

### Description

Connects to the database, provides a proper interface **Python Database API**

### Submodules

# How to start a game

1. The host creates the game by executing a command ``/create`` on a discord
   server
2. The bot creates an ID that is used to join the created lobby
3. Any player interested in joining the game executes another command `/join
   <token>` with the specified ID or clicks the join button that is located under ID
4. Players are put in a lobby to wait for the others
5. To start the game every palyer must click the ready button, which is sent
   to everyone by DM

# How to end the game

# Lobby concept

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




# Class diagram
![image](https://github.com/esoviscode/docs/blob/main/wiki_images/class_diagram.png?raw=true)