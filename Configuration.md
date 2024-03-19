This section will teach you how to set up the configuration file. **To generate the file you'll need to run the program at least once.**
Let's go through each option:

## Config Version
**DO NOT TOUCH!** This section is for me, please don't touch it or you might break the configuration file.

## General Settings
These are settings that affect the entire bot rather than just bits and pieces.

`Prefix = !`
This can be changed to anything you'd like. But each twitch command needs this prefix for the command to work. 

`Update = true`
This program can automatically update. If you would like to use this feature please keep the value to true. Accepted values are: `true` or `false`.

## Twitch Settings
These settings affect the twitch aspect of the bot. Anything labled as `required` are absolutely needed for the bot to run correctly.    
You'll need a OAuth token, to obtain a twitch OAuth token please visit this [link](https://twitchapps.com/tmi/).

**(Required)**    
Put your twitch username here.    
`twitch_username = `

**(Required)**    
Put your OAuth twitch token here.    
`twitch_password = `

**(Required)**    
Put your channel name here.    
`twitch_channel = `

## Gosumemory Settings
This program works with [gosumemory](https://github.com/l3lackShark/gosumemory), [rosu-memory](https://github.com/486c/rosu-memory),  [tosu](https://github.com/KotRikD/tosu) , [StreamCompanion](https://github.com/Piotrekol/StreamCompanion).    
This is only required if you want to use any of the memory readers for the now playing twitch command. If you just want to use this bot for song requests you don't need to fill out this option.    
Default options for each memory readers:     
gosumemory: http://127.0.0.1:24050    
tosu: http://127.0.0.1:24050     
rosu-memory: ws://127.0.0.1:9001/ws    
StreamCompanion: http://localhost:20727/json (You'll need to click the Enable Remote Access button in the Webserver settings)     
`web_path = http://127.0.0.1:24050`

## Osu Settings
You'll need a few things for the OsuAPI and Song Requests to work properly. An API key and a BanchoIRC key. To obtain the OsuAPI key you'll need to go [here](https://osu.ppy.sh/home/account/edit) and scroll down to the bottom of the page. There you'll see an option to create an **New OAuth Application**. Click that and you can create the new bot. Copy down the **Client ID** and the **Secret**. 

For the BanchoIRC key, you'll need to go the same link above. Scroll down to the same place and you'll find *Legacy API*. Just create a name and a url. You'll get your key.

**(Required)**    
The OAuth Client Id you created.    
`osu_api_clientid = `

**(Required)**    
The OAuth secret you created.    
`osu_api_key = `

**(Required)**    
Your Osu username.    
`osu_username = `

**(Required)**    
Your Osu username. If you have spaces in your name you **MUST** use underscores in the spots where the spaces are.    
`bancho_username = `

**(Required)**    
Your generated banchoirc password. This is going to be different from your normal osu! password.    
`bancho_password = `

This shouldn't change. It's the IRC server you'll be connecting to.    
`bancho_server = irc.ppy.sh`

This shouldn't change. It's the default port for the IRC server.    
`bancho_port = 6667`

This shouldn't change. It's the default channel to join.     
`bancho_channel = #osu`

Change this to any star level you're fine with. This can also be changed on Twitch by typing the command `!starlimit` and the number you want it changed to. For example, `!starlimit 10.0`.    
`osu_star_limit = 6.0`

## Custom Messages
You can customize the few messages sent between Osu! and Twitch. There's a few keywords you can use and to find them you can go to [the keyword wiki](https://github.com/Scoin0/UsagiBot/wiki/Configuration-Keywords).

The message sent when someone sends a beatmap request to twitch chat.    
`received_message = [RECEIVED] > <user_sent> [<ranked_status>] <artist> - <title> [<version>] <music_note_emoji> <length> <star_emoji> <star_rating> BPM:<bpm> AR:<ar> OD:<od>`

The message sent to Osu! in your private message.    
`osu_message = [<user_sent>] > [https://osu.ppy.sh/b/<beatmap_id> <artist> - <title> [<version>]] <music_note_emoji> <length> <star_emoji> <star_rating> BPM:<bpm> AR:<ar> OD:<od>`

The message sent from the Now Playing command.     
`np_message = Here you go! <beatmap_url>`

The message sent when a requested beatmap is over the set star limit.    
`osu_star_limit_message = <red_exclamation> Sorry the star level exceeds the limit of <star_rating_limit>.`