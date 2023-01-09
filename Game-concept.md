
A turn-based multiplayer game that is loosely based on D&D, with the action taking place in a dungeon. 

The players explore a dungeon in a party, interacting with the game in a turn-based fashion. The enemies are also a part of the turn order, that means that they can move in between the players' moves. The game is meant to be played by 2-6 players.

The game is played by interacting with a bot on Discord via clicking buttons and
sending commands on a private chat with the bot.

- [Modules concept](/esoviscode/discord-bot/wiki/Modules-concept)
- [How to start a game](#how-to-start-a-game)
- [How to end the game](#how-to-end-the-game)
- [Lobby concept](/esoviscode/discord-bot/wiki/Lobby-concept)
- [Class diagram](#class-diagram)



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





# Class diagram
![image](https://github.com/esoviscode/docs/blob/main/wiki_images/class_diagram.png?raw=true)