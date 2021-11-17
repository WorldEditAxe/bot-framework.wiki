# Adding your own commands
Unlike other bot frameworks like those found on discordjs.guide, our bot framework differs as it uses TypeScript as opposed to JavaScript and uses ECMAScript modules. This tutorial will walk you through the steps of creating a command.
## Laying out the fundamental components for our command
1. Make a new file ending in `.ts` in the `commands` folder. In our example we'll make a command that sends "Hello, World!" to the command sender.  
*You can put the file inside of a folder inside of the `commands` folder, and it'll still work.*
2. Insert the following content into your file. **The export names are case-sensitive!**
```ts
import { SlashCommandBuilder } from "@discordjs/builders";
import { Client, CommandInteraction } from "discord.js";

// This is our command metadata, or what will tell our framework and/or the Discord API about our command.
export const slashCommand = new SlashCommandBuilder()

// This is the code that will be ran when the command is executed.
// In this function, the first argument (i) is the event and the second argument (c) is the client.
// The second argument may be removed later as you can use global.bot.djsClient instead.
export async function execute(i: CommandInteraction, c: Client) {
    // Put code here
}
```
## Adding a SlashCommandBuilder (command data)
The `SlashCommandBuilder` object is from the package `@discordjs/buiders`. Click [here](https://discordjs.guide/interactions/registering-slash-commands.html#global-commands) for some documentation on this (you do not need to register the command, the framework does it for you!)  
**Read the above tutorial before continuing!**

1. Give our command a name. This step is required! We'll call it `helloworld` for now.
```ts
export const slashCommand = new SlashCommandBuilder()
    .setName("helloworld") // The name has to be all lower-case!
```
2. Give our command a description. This step is also required!
```ts
export const slashCommand = new SlashCommandBuilder()
    .setName("helloworld")
    .setDescription("Says \"Hello, world!\"") // Add this to your code.
```
3. You're pretty much set. Not much to add here.
## Adding code to execute when our command is ran
All commands in this bot framework have an execute method (function). This is ran when the command is ran.  
1. The code block here provides you with the command interaction, and this is where you put the code to be ran when the command is ran. Since we're making a simple "Hello, World!" command, we'll add this line of code to the method.
```ts
await i.reply("Hello, world!") // You have to call await. Otherwise, the error-catching feature will not work and crash the bot if something goes wrong!
```
## Deploy and test our new bot command
1. We're going to make a new folder and call it `dist`. This is where our transpiled code will go.
2. In the folder, make a new file called `.env`. This is an environment variable file and will store crucial data for the bot. Put the below into the file:
```
TOKEN=""
DEV_GUILD_ID=
IS_PRODUCTION=true
```
3. We're going to populate the file we've just created with some variables.  
Put your bot token in `TOKEN`. You can get one [here](https://discordjs.guide/preparations/setting-up-a-bot-application.html#what-is-a-token-anyway).
We're going to put the ID of our Discord server we want our commands to go ([how to get a guild/server ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)). This has to be a server the bot is in, and the bot must have permissions to register them there.
Set `IS_PRODUCTION` to `false`. This will deploy all commands to `DEV_GUILD_ID` and not globally. (global slash commands can take up to a hour (!!) to roll out!)
4. Run `tsc`. This will transpile the bot's code and will take a while depending on your computer's speed.
5. Go to the directory `dist` (run `cd dist`).
6. Run `node index.js`. This is going to start your bot, and you should see this in a little while.  
![Our bot up and running](https://media.discordapp.net/attachments/870150789514022982/910444584818065418/unknown.png)
7. Once the bot starts up, go to the server as listed in `DEV_GUILD_ID` and type `/helloworld`. You should see the below:  
![Our registered slash command](https://cdn.discordapp.com/attachments/870150789514022982/910446232093196298/unknown.png)
8. Run it and we're done!  
![Our slash command in action](https://cdn.discordapp.com/attachments/870150789514022982/910446088165670952/unknown.png)