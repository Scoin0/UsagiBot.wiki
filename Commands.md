# Commands
Here's a list of the available commands:

### Help Command
**Default Prefix:** !    
**Name:** help    
**Description:** Sends a link to this page    
**Alias:** commands    
**Usage:** help, help {command}

### Now Playing Command
**Default Prefix:** !    
**Name:** nowplaying    
**Description:** Sends the currently playing map to twitch chat.    
**Alias:** np    
**Usage:** np    

### Osu Track Command (Coming soon)
**Default Prefix:** !    
**Name:** osutrack    
**Description:** An implementation of osu!Track    
**Alias:** ot    
**Usage:** *See Below*     
ot = Default command that leads back to this command list  
`Update User (mode 0=osu, 1=taiko, 2=fruits, 3=maina)`     
ot u = Updates self with the default Gamemode (Osu)    
ot u {user} = Updates another user with the default Gamemode (Osu)     
ot u {user} {mode} = Updates another user with a Gamemode     
ot update = Updates self with the default Gamemode (Osu)    
ot update {user} = Updates another user with the default Gamemode (Osu)     
ot update {user} {mode} = Updates another user with a Gamemode     
     
`Stats History (mode 0=osu, 1=taiko, 2=fruits, 3=maina) (timestamp must be in YYYY/MM/DD format)`    
ot sh = Gets all stats updates for self with default Gamemode (Osu)    
ot sh {user} = Gets all stats updates a user with default Gamemode (Osu)    
ot sh {user} {mode} = Gets all stats updates a user with a Gamemode    
ot sh {user} {mode} {from} {to} = Gets all stats updates a user with a Gamemode within a date range    
ot statshistory = Gets all stats updates for self with default Gamemode (Osu)    
ot statshistory {user} = Gets all stats updates a user with default Gamemode (Osu)    
ot statshistory {user} {mode} = Gets all stats updates a user with a Gamemode    
ot statshistory {user} {mode} {from} {to} = Gets all stats updates a user with a Gamemode within a date range    

`High Scores (mode 0=osu, 1=taiko, 2=fruits, 3=maina) (timestamp must be in YYYY/MM/DD format)`    
ot hi = Gets all recorded hiscores for self with default Gamemode (Osu)    
ot hi {user} = Gets all recorded hiscores a user with default Gamemode (Osu)    
ot hi {user} {mode} = Gets all recorded hiscores a user with a Gamemode    
ot hi {user} {mode} {from} {to} = Gets all recorded hiscores a user with a Gamemode within a date range        
ot hiscores = Gets all recorded hiscores for self with default Gamemode (Osu)    
ot hiscores {user} = Gets all recorded hiscores a user with default Gamemode (Osu)    
ot hiscores {user} {mode} = Gets all recorded hiscores a user with a Gamemode    
ot hiscores {user} {mode} {from} {to} = Gets all recorded hiscores a user with a Gamemode within a date range        
ot highscores = Gets all recorded hiscores for self with default Gamemode (Osu)    
ot highscores {user} = Gets all recorded hiscores a user with default Gamemode (Osu)    
ot highscores {user} {mode} = Gets all recorded hiscores a user with a Gamemode    
ot highscores {user} {mode} {from} {to} = Gets all recorded hiscores a user with a Gamemode within a date range        

`Peak (mode 0=osu, 1=taiko, 2=fruits, 3=maina)`  
ot p = Gets peak rank + accuracy for self with the default Gamemode (Osu)    
ot p {user} = Gets peak rank + accuracy for another user with the default Gamemode (Osu)    
ot p {user} {mode} = Gets peak rank + accuracy for another user with a Gamemode    
ot peak = Gets peak rank + accuracy for self with the default Gamemode (Osu)    
ot peak {user} = Gets peak rank + accuracy for another user with the default Gamemode (Osu)    
ot peak {user} {mode} = Gets peak rank + accuracy for another user with a Gamemode    

`Get the best plays by pp for all users in a given mode (mode 0=osu, 1=taiko, 2=fruits, 3=maina) (timestamp must be in YYYY/MM/DD format) (max limit is 5)`     
ot bp = Gets all best plays for pp for all users with default Gamemode (Osu | limit of 5)    
ot bp {user} = Gets all best plays for pp for all users with a Gamemode (Osu | limit of 5)     
ot bp {user} {mode} = Gets all best plays for pp for all users with a Gamemode within a date range (Optional | limit of 5)     
ot bp {mode} {from} {to} {limit} =Gets all best plays for pp for all users with a Gamemode within a date range and a limit (Optional | limit of 5)  
ot bestplays = Gets all best plays for pp for all users with default Gamemode (Osu | limit of 5)    
ot bestplays {user} = Gets all best plays for pp for all users with a Gamemode (Osu | limit of 5)     
ot bestplays {user} {mode} = Gets all best plays for pp for all users with a Gamemode within a date range (Optional | limit of 5)     
ot bestplays {mode} {from} {to} {limit} =Gets all best plays for pp for all users with a Gamemode within a date range and a limit (Optional | limit of 5)     

### Request Toggle Command
**Default Prefix:** !    
**Name:** requesttoggle    
**Description:** Turns on/off the requesting feature. (Default = on)    
**Alias:** rq    
**Usage:** rq, tq toggle, rq on, rq off    

### Star Limit Command
**Default Prefix:** !    
**Name:** starlimit    
**Description:** Set the star limit    
**Alias:** sl    
**Usage:** sl, sl {number}   

### Stats Command
**Default Prefix:** !    
**Name:** stats    
**Description:** Sends streamers osu stats    
**Alias:** none    
**Usage:** stats   