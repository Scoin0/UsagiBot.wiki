# Configuration

In order to generate the configuration file you'll need to run the program at least once. After it generates it will close out and you can edit the config.

The default configuration will look like: 

```
############################################################
# +------------------------------------------------------+ #
# |                      Usagibot                        | #
# |                 Configuration File                   | #
# +------------------------------------------------------+ #
############################################################

# DO NOT TOUCH
configVersion = 1

############################################################
# +------------------------------------------------------+ #
# |                 Settings (Global)                    | #
# +------------------------------------------------------+ #
############################################################

# The prefix for the Twitch bot
# Default is !
prefix = !

# This program is capable to automatically update finding a new version.
# If true, the program will search for new updates and automatically download them.
# If false, the program will not search for new updates. 
# Default is true
update = true

############################################################
# +------------------------------------------------------+ #
# |                  Twitch Settings                     | #
# +------------------------------------------------------+ #
############################################################

# The Twitch bot IRC username and password (required)
#
# See https://help.twitch.tv/customer/portal/articles/1302780-twitch-irc for
# help obtaining a Twitch IRC token
#
# Example: 
#   twitch_username = UsagiBot
#   twitch_password = abc123
twitch_username =
twitch_password =

# Twitch channel name (required)
#
# This might be different if you are running the bot on another Twitch account.
# Change this to the channel you are streaming on.
#
# Example:
#   twitch_channel = Scoin0
twitch_channel = 

############################################################
# +------------------------------------------------------+ #
# |                   GOsu Settings                      | #
# +------------------------------------------------------+ #
############################################################

# GOsuMemory websocket path (required if you want the !np command to work)
#
# Inside the config.ini for GOsuMemory, copy the link from serverip and paste as the gosu_url_path.
#
# Example:
#   gosu_url_path = http://127.0.0.1:24050
#
# Default is http://127.0.0.1:24050
gosu_url_path = http://127.0.0.1:24050

############################################################
# +------------------------------------------------------+ #
# |                    Osu Settings                      | #
# +------------------------------------------------------+ #
############################################################

# Osu! API key (required)
#
# See https://osu.ppy.sh/home/account/edit and scroll down to obtain an osu! API key
#
# Example:
#   osu_api_clientid = 12345
#   osu_api_key = abc123
osu_api_clientid = 
osu_api_key = 

# Bancho API key IRC username, password,  (required)
#
# See https://osu.ppy.sh/p/irc on how to get a Bancho IRC password
#
# Example:
#   bancho_username = UsagiBot
#   bancho_password = abc123
#   bancho_server = irc.ppy.sh
#   bancho_port = 6667
bancho_username = 
bancho_password = 
bancho_server = irc.ppy.sh
bancho_port = 6667
bancho_channel = #osu
```

## Config Version
This section is for me, please don't touch it or you might break the configuration file.

## Global Settings
These are settings that affect the entire bot rather than just bits and pieces.

### Prefix (Default: prefix = !)
This can be changed to anything you'd like. But each twitch command needs this prefix for the command to work. 

### Update (Default: update = true)
This program is capable to automatically update finding a new version. If true, the program will search for new updates and automatically download them. If false, the program will not search for new updates. 

## Twitch Settings
These settings affect the twitch aspect of the bot. Mostly for the Now Playing command and song requests.

### Twitch Username (Required)
Your twitch username or a username of a twitch created bot.

### Twitch Password (Required)
The OAuth2 token for the bot. You can obtain a token by going [here](https://twitchapps.com/tmi/).

### Twitch Channel Name (Required)
This might be different if you're running the bot on another Twitch account. If you are, then switch this to your twitch account. 

## Gosu Settings
This program uses the Gosumemory as it's way to figure out which map the streamer is playing. You can get Gosumemory [here](https://github.com/l3lackShark/gosumemory).

### Gosu_url_path (Default = http://127.0.0.1:24050)
This is only required if you want to use gosumemory for the now playing twitch command. If you just want to use this bot for song requests you don't need to fill out this option.

## Osu Settings
You'll need a few things for the OsuAPI wrapper and Song Requests to work properly. An API key and a BanchoIRC key. To obtain the OsuAPI key you'll need to go [here](https://osu.ppy.sh/home/account/edit) and scroll down to the bottom of the page. There you'll see an option to create an New OAuth Application. Click that and you can create the new bot. Copy down the Client ID and the Secret. 

For the BanchoIRC key, you'll need to go [here](https://osu.ppy.sh/p/irc). It's a bit hard and you might have to validate your account again. What I've found that works is loading up Osu then trying to validate your account. It should work from there. Copy down all values.

### Osu_api_clientid (Required)
The OAuth Client Id you created

### Osu_api_key (Required)
The OAuth secret you created

### Bancho_username (Required)
Your Osu username. If you have spaces in your name you **MUST** use underscores in the spots where the spaces are.

### Bancho_password (Required)
Your generated banchoirc password. This is going to be different from your normal osu! password.

### Bancho_server (Default = irc.ppy.sh)
This shouldn't change. It's the IRC server you'll be connecting to.

### Bancho_port (Default = 6667)
This shouldn't change. It's the default port for the IRC server.

### Bancho_channel (Default = #osu)
This shouldn't change. It's the default channel to join. 