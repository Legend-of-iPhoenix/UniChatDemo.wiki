UniChat bots have very simple syntax.

To get started, we recommend copying the following code into `bots.js`, located in the `/js/` folder of the download. You will need to remove all of the pre-generated sample code.

We recommend the text editor Sublime Text.

```
//when UniChat is ready to load bots, register the bot(s). If you are doing multiple bots, you should put the registerBot commands in the same initializeBots block. Syntax: registerBot(bot_username, bot_header_char, callback). Note that callback is the name of the function *in quotes* to be called whenever a message starts with the command header.
function initializeBots() {
  registerBot("testBot", "!", "executeTestBot");
}

//this is the function called whenever a message starts with the command header. We recommend function names of the format execute<bot_username> to prevent overlap.
function executeTestBot(data) {
  //This code initializes the variables:
  var poster = data.poster;
  var message = data.message;
  var timestamp = data.timestamp;
  var raw_timestamp = data.rawTimestamp;
  //if the first 4 characters of the message (starting from 0), minus the command header, are "ping", then highlight the user and say, "Pong!".
  if (message.substring(0,4) == "ping") {
  	respond(poster + ": Pong!","testBot",data);
  }
}
```

Save this file, and you are done! You can now test out your new bot by launching `index.html` from the download.

This code creates a bot called `testBot`, which is called whenever a message starts with `!` that responds `Pong!` whenever a user types `!ping`.

Note that all commands are made lowercase when they are called, so `!ping` is the same as `!PiNg`, which is the same as `!piNG`, which is the same as `!Ping`.

An example of this demo running correctly:
```
[02:15:51] user_de83fe: !ping
[02:15:51] [testBot]: user_de83fe: Pong!
```

Note that, for bots to work on the full version of UniChat, they have to be added to the admin console, which is currently something only `_iPhoenix_` can do.

If your bot is done, then you can submit your bot's code to us, and we will implement it. We recommend sending us the bot's code somehow. A good option is to create a Github repo for the bot and send us a link to the repo by highlighting the "user" `bots` and pasting the link.

We will add your bot as soon as possible if it is good enough.