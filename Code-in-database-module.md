# Database interface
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