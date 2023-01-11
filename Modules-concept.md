## Modules
- discord
- game logic
- communication with database

Modules consist of submodules. A single module provides some functionalities of submodules

Description of the modules in code can be found [here](/esoviscode/discord-bot/wiki/Reference-guide)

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