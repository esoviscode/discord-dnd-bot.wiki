# Technology Research
Welcome to Technology Research wiki page!
## Quick notes
In discord API and documentation Server is called Guild.
## Discord API
The Discord API consists of two pieces: the **WebSocket API** and the **REST API**. Broadly speaking, the WebSocket API is used to receive
events from Discord in real time while the REST API is used to perform actions inside of Discord. Discord doesn't recommend using Discord API
directly, but instead of it using one of the integrated libraries such as discord.py.
![Discord API illustration](https://bs-uploads.toptal.io/blackfish-uploads/public-files/discord_bot-2-59937a470869f73338e16c83e9a09668.png)
## WebSocket API
The WebSocket API focuses on receiving Discord events, including message creation, message deletion, user kick/ban events, user permission updates, and more. Communication from a bot to the WebSocket API, on the other hand, is more limited. A bot uses the WebSocket API to request a connection, identify itself, maintain a heartbeat, manage voice connections, and do a few more fundamental things. \
\
Events from the WebSocket API contain a payload, including information that depends on the type of the event. For example, all Message Create events will be accompanied by a user object representing the author of the message.
## REST API
The Discord REST API is used by bots to perform most actions, such as sending messages, kicking/banning users, and updating user
permissions.
The REST API can also be used to query for information; however, bots mainly rely on events from the WebSocket API instead and cache the
information received from the WebSocket events.\
\
Why? There are two main reasons. Querying the REST API to get user information every time a Message Create event is received, for example,
does not scale due to the REST API’s rate limits. It’s also redundant in most cases, as the WebSocket API delivers the necessary information
and you should have it in your cache.\
\
There are some exceptions, however, and you may sometimes need information that is not present in your cache. When a bot initially connects
to a WebSocket gateway, one Ready event and one Guild Create event per guild are initially sent to the bot so that it can populate its cache
with the current state.

## Gathering information for the user
### Override  _on_message_ method
If you want to gather information about the users, we need to update the __init__ function a bit. Be sure to add the following intent to the
Client constructor:
```python
intents = discord.Intents.default()
intents.members = True
super().__init__(intents=intents) 
```
We will override the default on_message method to match action to message that user sent. In exaple below if user use command _!members_,
Bot will send messages with list of members to he same channel. Any command can be added as a case statement.
```python
async def on_message(self, message: discord.Message) -> None:
    match message.content:
        case "!members":
            members = [member.name for member in self._guild.members]
            await message.channel.send(f"Members: {members}")
```
This method is very easy to implement application with few commands that aren't dependent  on the state of the application. It's poorly
scalable. In large projects the _on_message_ method would be very long and difficult to understand
