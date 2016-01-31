# What is hero bindings? #
Hero bindings is a Java application you run in the background while playing Dota 2 that will automatically detect what hero you're playing, and load your custom keybindings. This project is still in early development, so quite a bit of the configuration needs to be done manually, but fortunately it isn't all that complicated.

I've built and tested this on **Windows only**. I have no clue if it works on OSX or Linux, and right now they aren't supported. It's written in Java though and I'm not doing anything all that platform dependent, so I wouldn't be too surprised if it does function on OSX at the very least. 

# Is it VAC safe? #
Since I'm not an official source from Valve, I can't responsibly give a definitive yes or no answer. What I will do is lay out exactly how the app works and how it interfaces with Dota 2, and you can make the determination yourself.

## Start flags ##
Hero bindings requires that user's run Dota 2 with the -vconsole startup flag. This is slightly different from the regular -console flag that most people have. Effectively what -vconsole does is that it allows external applications to connect to the Dota 2 console over a TCP port. You can see this for yourself by running vconsole.exe which can be found right next to your dota2.exe in your steam library. From everything I've read and seen, this just lets you read the console and send console commands from an external program, it's effectively no different than if you typed the commands yourself in the game.

## Console commands ##
The following console commands are used.
+ exec
+ status
+ record
+ stop

I won't go into detail on all of the commands, but basically they're regular console commands that are executable in every game, i.e. they aren't cheat protected or banned. No console enabling trickery is used to gain access to them.

The important takeaway is that the record command is used to record a very short replay of your current gameplay, which is then read by hero bindings, and the relevant information is extracted. Note that this is different from the replay files you get when you finish playing a game. This replay file is from your perspective only, i.e. if you can't see it on your screen, then it more or less isn't in the replay file.
