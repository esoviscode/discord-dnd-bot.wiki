# Game concept

A turn-based multiplayer game that is loosely based on D&D, with the action taking place in a dungeon. 

The players explore a dungeon in a party, interacting with the game in a turn-based fashion. The enemies are also a part of the turn order, that means that they can move in between the players' moves. The game is meant to be played by 2-6 players.

The game is played by interacting with a bot on Discord via clicking buttons and sending commands on a private chat with the bot.

# Koncepcja modułów

## Moduły
- discorda
- logiki gry
- komunikacji z bazą danych

Moduły składają się z submodułów. Moduł udostępnia na zewnątrz niektóre funkcjonalności submodułów.

## Moduł Discorda

### Opis
Moduł, który realizuje obsługę discord.py. 
- Rejestruje bota
- rejestruje komendy
- przeprowadza komunikację
- zapisuje numery kanałów oraz id użytkowników

### Submoduły
- communication - bezpośrednia komunikacja z graczem
    - każda komenda jest oddzielnym *modułem*
- init - inicjalizacja bota


## Moduł logiki gry

### Opis
Moduł zajmuje się obsługą wszystkich zdarzeń zachodzących podczas rozgrywki.
- poruszanie się po mapie
- system walki
- system tur
- system zarządzania postacią:
    - ekwipunkiem
    - skillami
- tworzenie postaci
- generowanie grafik mapy i UI
- system fabuły 
    - generowanie scenariusza gry
    - opisywanie świata przez GM
    - generowanie losowych zdarzeń
- obsługa wydarzeń pomiędzy lochami
- obsługa wydarzeń/akcji działających na graczach (np. debuffy)
Moduł definiuje model danych

### Submoduły
- moduł generowania grafik 
    - wygenerowanie mapy na podstawie widoku gracza
- moduł danych 
    - zawiera klasy np. gracz, istota, item, świat
- moduł lobby
    - tworzy i dodaje graczy do lobby
- moduł fabuły i wydarzeń w grze
    - wie o wszystkim co się dzieje w świecie gry
    - wtrąca się w akcje istot
    - podejmuje znaczące decyzje
- moduł tur 
    - wykonywanie tur istot
    - w trakcie wykonywania akcji sprawdzenie w module fabuły i wydarzeń w grze czy nie nastąpiło zdarzenie wyjątkowe, które może zakończyć się przerwaniem akcji
- moduł zarządzania postacią
    - daje możliwość edycji ekwipunku i wyposażenia graczy
    - udostępnia informacje o statystykach, ekwipunku i wyposażeniu gracza



## Moduł BD

### Opis
Łączy się z bazą danych, udostępnia odpowiedni interfejs. 
Wstępna technologia: **Python Database API**

### Submoduły

## How to start a game

1. The host creates the game by executing a command on a discord server
2. The bot allows for some configuration and creates an ID that is used to join the created lobby
3. Any player interested in joining the game executes another command with the specified ID
4. Players are put in a lobby to wait for the others
5. The host manually starts the game

## What every player sees and what he can do (GUI)
- UI
    - wstępny *draft* może być zrobiony w html/css
    - możliwość wyabstrahowania elementów w UI, aby używać funkcji, które będą umieszczać dane elementy w odpowiednich sekcjach np. (jest przeznaczone miejsce na ikonkę i istnieje funkcja, która przyjmuję wybraną ikonke jako parametr i automatycznie ją tam wstawia) - wszystko w procesie tworzenia grafiki np. w openCV

## How to end the game

## Lobby
### ERD
![lobby erd](https://github.com/esoviscode/docs/blob/main/wiki_images/lobby_erd.png)

### Sekwencja działania lobby

1. Host wywołuje komendę `/create` na kanale prywatnym lub na kanale serwerowym. 
    - wyświetlona zostaje wiadomość zapraszająca oraz *password* do dołączenia do gry
2. Każdy z graczy (w tym host) wywołuje komendę `/join <password>`
    - bot pisze do gracza: *Witaj w lobby [...]* oraz wypisuje:
        - jacy gracze są już w lobby oraz ich gotowość
        - jakie są ustawienia gry(kampania, poziom trudności itp) 
        - przycisk *Ready* do zaanansowania swojej gotowości 
3. Host w lobby ma możliwość zmiany ustawień gry
    - przyciski lub jeden przycisk
4. Host ma dostępny przycisk start, który stanie się aktywny po tym gdy wszyscy gracze zaanonsują swoją gotowość.
5. Host klika przycisk start
    - w ramach dewelopmentu zostanie wyświetlone każdemu graczowi, że gra została rozpoczęta z danymi graczami

### Description
Description of all entity sets

#### Game
Main entity set, each entity describes single game. 

##### Attributes
* id_game: long
* password: string  <br/>
password which each player must type (after join command)
* id_host: long  <br/>
id of the discord account of the host of this game
* id_campaign: long  <br/>
it describes campaign (it is not used in the lobby), possibly it is set after going from starting to active.
* game_state: enum  <br/>
game can be in the following states: <br/>
 lobby -> in the first phase <br/>
 starting -> when characters are created <br/>
 active -> when is played <br/>
 inactive -> when is stopped (host quitted) <br/>
 finished -> when the game is over(possibly a candidate to delete from database)


#### User
Each user entity describes a single player in a game. It is linked with the discord account and with the game.

##### Attributes
* id_user: long
* id_game: long <br/>
foreign key to the Game table
* discord_id: long <br/>
discord id of the player


### Possible commands
Quick notes about how can specific commands interact with database. <br/>
/create-> Bot creates a new game object and adds it to the collection of open games. Creates a unique id for this game and a unique password among all games in the lobby state. Bot also creates a new game record in Game table in database, sets discord identity of caller as id_host. It also creates a new Player record with id of the host.

/join password -> Bot seeks for the game linked with this password in the collection of games in the lobby state. If succeeded (and id_campaign is NULL which means the game is newly created, not resumed) it creates a new Player record linked with this game. Otherwise it gives a proper statement. It should also check if number of players in this game is lower than limit.

/start password -> Bot checks if the discord member who wrote that command is a host of a game with the given password. If so and if the game is in a lobby state, it initiates the game -> changes game_state to starting if the game is resumed (id_campaign is NULL) or active when it is newly created and if so, it also creates new campaign record. Otherwise it gives a proper statement.

/resume id -> Bot checks if the discord member who wrote that command is the host of the game with the given id. If so and if game_state of this game is inactive it changes it to lobby state. Otherwise it gives a proper statement.
## Class diagram