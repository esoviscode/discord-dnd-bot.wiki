
# Quick notes
In discord API and documentation Server is called Guild.
# Discord API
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

# Gathering information for the user
## Override  _on_message_ method
If you want to gather information about the users, we need to update the __init__ function a bit. Be sure to add the following intent to the
Client constructor:
```python
intents = discord.Intents.default()
intents.members = True
super().__init__(intents=intents) 
```
We will override the default on_message method to call
the fuction that matches the command sent by user. In exaple below if user sends message  _"!members"_,
Bot will send messages with list of members to he same channel. Any command can be added as a case statement. 
```python
async def on_message(self, message: discord.Message) -> None:
    match message.content:
        case "!members":
            members = [member.name for member in self._guild.members]
            await message.channel.send(f"Members: {members}")
```
### Summary on_message
This method is very easy to implement application with few commands that aren't dependent  on the state of the application. It's poorly
scalable. In large projects the _on_message_ method would be very long and difficult to understand.
## Commands extension
discord.py has an extension called discord.ext.commands  
:warning: You must have access to the message_content intent for the commands extension to function. This must be set both in the developer
portal and within your code. So in Client constructor you should add:
```python
intents = discord.Intents.default()
intents.message_content = True
super().__init__(intents=intents)
```
There are two ways of registering a command. The first one is by using Bot.command() decorator. The second is using the command() decorator
followed by Bot.add_command() on the instance. A command must always have at least one parameter, ctx, which is the Context as the first one. In the example below _"bot"_ is the name of Bot instance.
```python
import discord
from discord.ext import commands

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.command()
async def test(ctx):
    pass

# or:

@commands.command()
async def test(ctx):
    pass

bot.add_command(test)
```
We can change the name of function simply changing name parameter in the decorator:
``` python
@bot.command(name='list')
async def _list(ctx, arg):
    pass
```
Many parameters can be passed to a single command, but if you want call function with parameter that has spaces in it, you have to use quotes:
```python
@bot.command()
async def test(ctx, arg1, arg2):
    await ctx.send(f'You passed {arg1} and {arg2}')    
```
Example of command that takes one argument and sends it: \
\
![test_photo1](https://discordpy.readthedocs.io/en/latest/_images/positional2.png)
![test_photo2](https://discordpy.readthedocs.io/en/latest/_images/positional3.png)

When you want to handle parsing of the argument yourself or do not feel like you want to wrap multi-word user input into quotes, you can ask the library to give you the rest as a single argument. We do this by using a keyword-only argument, seen below:
tuple.
```python 
@bot.command()
async def test(ctx, *, arg):
    await ctx.send(arg)
```

As seen earlier, every command must take at least a single parameter, called the Context.
This parameter gives you access to something called the “invocation context”. Essentially all the information you need to know how the
command was executed. It contains a lot of useful information:
* **Context.guild** returns the Guild of the command, if any.
* **Context.message** returns the Message of the command.
* **Context.author** returns the Member or User that called the command.
* **Context.send()** to send a message to the channel the command was used in.

Checking if command came from DM message.
```python
@bot.command()
async def dm_command(ctx):
    if isinstance(ctx.channel, discord.channel.DMChannel):
        #do stuff here
```

Sending DM to author of command
```python
@bot.command()
async def dm(ctx):
     await ctx.author.send('Hi im a discord bot!')
```
### Summary Commands extension 
This method is more scalable and code is easy to read. It's easy in implementation and is more flexible.

## Button
To use buttons as as commands we have to first create Button object, then create method that will be run after clicking button. After that
we assign this method to callback field in Button object. Now, to send it, you have to create View object and add created Button to it with
*add_item* method. Finally assign View object to view parameter of *ctx.send* method.
```python
from discord.ui import Button, View

@bot.command()
async def test(ctx):
    button = Button(label="label", style=discord.ButtonStyle.green)

    async def button_callback(interaction):
        await interaction.response.send_message("Test is working")
    
    button.callback = button_callback

    view = View()
    view.add_item(button)
    await ctx.send("Hello!", view = view)
```


