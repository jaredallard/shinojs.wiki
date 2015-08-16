# Creating a bot

I realized shortly after writing this that I didn't really clarify how to create a bot, in short you have to create two important files;

 * commands.json
 * lib/command_functions.js

The commands.json file is documented [here](https://github.com/jaredallard/shinojs/wiki/commands.json).
 
You can start quickly by renaming the example files into production:

```sh
mv commands.example.json commands.json
mv lib/command_functions.example.js lib/command_functions.js
```

Now you can look over the example files, and refer to the aforementioned docs. After that, run the bot!

```sh
nodejs index.js
```

It'll ask for your [Twitter](https://apps.twitter.com) OAuth Tokens. Both Consumer Keys and your credentials generated for that application. Plug those in and then it'll start taking a command!

Have your bot follow you, then tweet `hw` and watch as it responds with `Hello, world!`

That's it, happy coding!