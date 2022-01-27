# Using the command preprocessor
The preprocessor is a small function that can process and validate the command. The preprocessor allows for basic permission requirements, guild-only commands and cooldowns.

## Adding a preprocessor options export
The `CommandPreprocessor` object is passed to the preprocessor, and is used to determine if the user can run the command. This object is read by the framework using the `preprocessorOptions` export.  
**You will need a development setup for the bot ready - refer to the page "How to setup our development platform" to get started!**  

1. Add the export to our code. We'll get on to passing options a bit later.
```ts
export const preprocessorOptions = new CommandPreprocessor({
    // A little empty here, isn't it?
})
```  
### Preprocessor options
There are plenty of preprocessor options available at your disposals. Here is a brief list of them:  
  
`cooldown` - The amount of time before you can run the command again (cooldown).  
`requiredPermissions` - The required user permissions in order to run the command. **This will only be available if the command is ran inside of a server!**  
`botPermissions` - The required bot permissions in order to run the command. **This will only be available if the command is ran inside of a server!**  
`serverOnly` - Whether the bot can be ran only inside of a server. This is useful if you have commands only usable in a server.  
`saveCooldownInDb` - Whether the bot should save cooldown data to a database (disk).  
  
Here is an example of all these variables being used.  
  
```ts
export const preprocessorOptions = new CommandPreprocessor({
    // Use this to set the cooldown of the command. The below line sets a 10 second cooldown.
    cooldown: new CooldownDate({ seconds: 10 }),

    // Set the required permissions for this command.
    requiredPermissions: [Permissions.FLAGS.SEND_MESSAGES],

    // Set the required bot permissions for this command.
    botPermissions: [Permissions.FLAGS.SEND_MESSAGES],

    // Set this to true if the command can only be used in a server.
    serverOnly: true,

    // Set this to true if you want to save the cooldown in the database.
    // This just saves the cooldown data to either SQLite or MongoDB (can be changed in environment variables!)
    // In layman's terms, cooldown data will be retained after the bot is restarted.
    saveCooldownInDb: false
})
```  
As soon as your bot is restarted with this change, it will apply! Enjoy!