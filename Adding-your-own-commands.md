# Adding your own commands
Unlike other bot frameworks like those found on discordjs.guide, our bot framework differs as it uses TypeScript as opposed to JavaScript and uses ECMAScript modules. This tutorial will walk you through the steps of creating a command.
## Laying out the fundamental components for our command
1. Make a new file ending in `.ts` in the `commands` folder. In our example we'll make a command that sends "Hello, World!" to the command sender.  
*You can put the file inside of a folder inside of the `commands` folder, and it'll still work.*
2. Insert the following content into your file.
```ts
