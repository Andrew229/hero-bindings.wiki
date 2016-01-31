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
