# Installation #
No files need to be installed, you just need to download and run the current version of HeroBindings.exe

Simply run the application once, and it will create a folder for itself in your home directory, if one doesn't already exist.<br>
On most systems this will be in something like **`C:\Users\<your_name>\Dota2HeroBindings`**<br>
It will create a default config.json file for you, which you will need to configure manually, as described in the next section.

# Configuration #
Open the configuration file **config.json** located in the **Dota2HeroBindings** folder in your home directory.<br>
On windows it should be **`C:\Users\<your_name>\Dota2HeroBindings\config.json`**

You'll need to know your Steam ID, not your nickname, your actual numeric ID which is unique to all steam accounts. The simplest way I've found is to open your steam profile in the steam client, and right click anywhere on the page, and click 'copy page url'. You can simply paste that into the configuration file for your steam id, and remove every part except for the number.

For example, if your profile URL is **`http://steamcommunity.com/profiles/76561198276228570/`** your steam id is then **76561198276228570**

Picture for reference...
![](http://oi67.tinypic.com/t8l0s0.jpg)

Finally, you need to know the install path of Dota 2. If you have no clue where it is, try the following.
+ `C:\\Program Files\\Steam\\steamapps\\common\\dota 2 beta`
+ `C:\\Program Files (x86)\\Steam\\steamapps\\common\\dota 2 beta`

For those of you with custom steam library paths, you must provide the root directory of the dota 2 installation. For example, my steam library is at **`D:\\SteamLibrary\\`** therefore, my Dota 2 path would be **`D:\\SteamLibrary\\steamapps\\common\\dota 2 beta`**

That's all you need!
Your config.json file should end up looking extremely similar to this.

 
`{
"steamid":"76561197994868115",
"dota2":"D:\\SteamLibrary\\steamapps\\common\\dota 2 beta"
}`

Please note that all `\'s` must be `\\'s` like in my example configuration! Also note the " marks around the steamid and the dota2 path! Keep in mind that newline characters are fine in the configuration file, the default configuration file is formatted a little nicer than on this wiki page, so do not feel the need to modify it to be only one line!

You only need to do this once, so once you get it right you'll never have to touch the configuration again.
You'll be given somewhat friendly error messages if something isn't right. For example, if the Dota 2 directory is wrong, or if the steamid doesn't appear to be right, the app will print out some warning messages for you.

# Hero specific key bindings #
Now the real reason you're here is to setup your hero specific keybindings!
In the release section there is a downloadable zip file called DefaultHeroBindings.zip. This is a zip file with a bunch of empty cfg files that you can fill in for each respective hero. You'll need to copy all of them into the directory `game\dota\cfg` in your Dota 2 game folder. You should already know where this is since you need it to setup the hero bindings configuration file.

Note that all of the .cfg files MUST be in the root of the folder, you can't put them in a subfolder. It'll look messy, but it's currently the only way to get this to work.

Now, aside from the hero config files, there's also a special file named `hb_default.cfg` this file is loaded when a hero specific keybinding file can't be found, or if the hero specific keybinding file is empty. This allows you to customize individual heroes and also setup a default profile. There's too much to go into into how to create these .cfg files, but they're just regular cfg files that people have been creating in dota for years, so there's plenty of documentation online about them, I will have a special page on the wiki with some of the configuration files I've been using.

# Dota 2 Launch Options #
You'll need to add the `-vconsole` startup flag to your Dota 2 launch options for this to work. If you don't do this step, then HeroBindings will be unable to connect to Dota 2, and basically nothing will happen.
If you don't know how to set your Dota 2 launch options, you can read about it here on the Steam website.
https://support.steampowered.com/kb_article.php?ref=1040-JWMT-2947

# Final step #
In order for your `hb_default.cfg` and hero specific keybind files to work, you need to clear your keybindings in Dota 2 for the abilities/item slots that you will be customizing.
Your Dota 2 settings should look like something like this when you're done.
![](http://oi64.tinypic.com/de00e9.jpg)

Note that you only need to clear the bindings on hero/neutral/courier/item slots that you will be customizing. So for example, if you only want to customize the hero cast abilities, then you can leave your item keybindings alone and so on and so forth. You **MUST** make sure that there are no conflicts! The keybindings you see in your Dota 2 hotkeys screen will take precedence over the keybindings you set in your .cfg files!

# Final Note #
If you're getting a lot of file related error messages, you may need to run HeroBindings as an administrator. You can do this by right clicking HeroBindings.exe and selecting `Run as administrator`. This is NOT recommended though, only do this if you have to.
