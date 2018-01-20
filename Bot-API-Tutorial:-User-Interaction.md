# Documentation for each command (WIP):

## Defining Simple Commands with `defineSimpleCommand()`:
Simple Commands have two parts, a `command`, and a `response`.

Whenever a user types `command`, your bot will respond with the provided `response`.

This code defines a bot, `SimpleBot`, which will respond `~beep` whenever someone says `~boop`, and `~boop` whenever anyone says `~beep`:
```
//We don't need a header character, so we leave it as undefined.
var simpleBot = new Bot("SimpleBot");

function initializeBots() {
	simpleBot.register();
	//Whenever anyone says ~boop, say ~beep.
	simpleBot.defineSimpleCommand("~boop","~beep");
	//Whenever anyone says ~beep, say ~boop.
	simpleBot.defineSimpleCommand("~beep","~boop");
}

```

Notice that we create these Simple Commands in the `initializeBots()` function. This is important, as it is called only once, so the Simple Commands are defined only once. If a bot has two Simple Commands with the same name, both of the responses are sent to the user in the order they were defined. This can be useful at times, but in this example, we do not want this. If we put them before the bot is registered, they will not work.