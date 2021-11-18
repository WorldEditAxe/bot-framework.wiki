# Setting up our environment
This page will go over how to set up a development environment for your bot.
## Installing node.js
There are many platforms where node.js can be ran on. Refer to [this website](https://nodejs.org/en/download/) for further instructions.  
**Always download latest (v16+)!**
## Cloning from GitHub
1. Run `git clone https://github.com/WorldEditAxe/bot-framework.git`.
2. Run `cd bot-framework`.
3. Run `npm i`.
## Other methods
I guess you can directly download the source code but it is very suboptimal and you'll miss out on Git and its features.  
1. Get the source code.
2. Go to the source code directory, and run `npm i`.
## Transpilation and Environmentorment Variables
1. Install TypeScript if you haven't already (`npm i typescript --save-dev`).
2. The transpiled code will appear in the folder `dist`. In that directory, make an environment file (`.env`) and fill it out with the below.  
```
TOKEN=your token here
DEV_GUILD_ID=the guild id of the server where you want commands to be deployed to
IS_PRODUCTION=true for global command rollout, false for vice versa
```
2. Run `node index.js` in the folder `dist` to start the bot.