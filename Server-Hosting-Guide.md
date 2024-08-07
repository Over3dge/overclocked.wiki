### LICENSE
OVERCLOCKED is mostly licensed under AGPL-3.0-or-later, with some parts being available under the MIT License and some parts being all rights reserved. In order to avoid facing problems in the future, please fully understand the permissions, conditions, and limitations of the licenses used within the project before setting up a server.
- Official server builds come with a copy of the exact license used in the project and a list of copyright holders for files marked as all rights reserved
- Choose a License does a good job of summarizing the licenses
  - https://choosealicense.com/licenses/agpl-3.0/
  - https://choosealicense.com/licenses/mit/

### PRIOR KNOWLEDGE
This guide assumes that you have the knowledge needed to host a regular BombSquad server. If you don't, you should try and learn that before heading over here.

### EXPECTED SERVER ENVIRONMENT
This is an example of what your servers directory could look like and this example will be used for our demonstrations:
```
server_root
|
└───bso_server_data
|   |   galliancenames.json
|   |   ginfo.json
|   |   glang.json
|   |   gleagues.json
|   |   gshop.json
|   |
|   └───gallianceinvites
|   |   |   ...
|   |
|   └───galliances
|   |   |   ...
|   |
|   └───gstats
|   |   |   anon.json
|   |   |   ...
|   |
|   └───superdata
|       |
|       └───ffa
|       |   |   tops.json
|       |
|       └───teams
|       |   |   tops.json
|       |
|       |   ...
|
└───ffa1
|   |   ballisticakit_server
|   |   config.yaml
|   |
|   └───dist
|       |   ...
|
└───teams1
|   |   ballisticakit_server
|   |   config.yaml
|   |
|   └───dist
|       |   ...
|
|   ...
```

At first OVERCLOCKED was a package of BombSquad server scripts that I was writing for a server I used to host; many features added at that time are still in the project to this day and even though they're quite messy, they have been cleaned up enough to have them be used by others. Here's a list of features server owners and players of those servers can utilize:

# Server Features

## Server Tops System
A feature present in a lot of modern servers, as players win minigames against eachother, they earn points that help them climb a leaderboard exclusive to that server until they become the "top" of that server. After some amount of time passes the top few players get a reward at the end of that "season", with all the scores resetting afterwards.

- In OVERCLOCKED, servers with the same "super_dir" in their config.yaml files will share the same leaderboards. Useful for when you have multiple of the same server. (eg "MyServer | FFA 1" and "MyServer | FFA 2" which use the same configuration can both set their super_dir to "ffa", sharing their Tops Leaderboard)
- Each "season" ends after 30 days. (2592000 seconds after the start of the season. Note that a season doesn't end after exactly this amount of time, instead it ends after a player earns a spot in the new season, the new season also starts from this point in time. This means that the exact time of season endings and beginnings are unpredictable)
- After the season ends, the top 3 players earn 10000, 5000, and 2500 SPoints respectively
- Tops data is stored in `server_root/bso_server_data/superdata/${SUPER_DIR}/tops.json`

## Leagues System
A system that works similar to [the tops system](https://github.com/EraOSBeta/overclocked/wiki/Home/#server-tops-system), but is also quite different.

- All servers placed in the same directory will share this leaderboard
- Each "season" ends after 7 days (604800 seconds; same season beginning/ending method as the tops system) instead of 30
- No one gets any SPoints as a reward
- There is never a full reset for leagues
- There are 6 "leagues" with each player starting at the bottom league. At the end of each season, each league is cut in half, with the top half players climbing to the next league and the worse half of them being placed in the previous league (unless in the top league, where the top half remains in the same league; in addition, if a player is neither part of the top or bottom half in any league, they simply remain in their current league). After the placements are done, the bottom league is purged, leaving fresh space for new competitors
- Leagues data is stored in `server_root/bso_server_data/gleagues.json`

This system was originally planned to be used to make some servers exclusive to certain leagues, allowing a better competitive space for those who want to play with people their own size and for people not interested in casual play; however, that aspect was never introduced due to time, playerbase, and resource limitations.

## AltLstr
An alternative implementation of Ballistica's Lstr, made since custom Lstrs are not supported.

- Needs the player to confirm their language using [the `/lang` command](https://github.com/Over3dge/overclocked/wiki/Server-Player-Commands#lang)
- Only works with screenmessages
- Currently supports English and Persian by default
- AltLstr values are pulled from `server_root/bso_server_data/glang.json`

## VIP Accounts
Any account with `vip@other` in its inventory will be considered a VIP account and will receive the following perks:

- Double SPoints from finishing games
- Free wheel from daily login rewards
- Free random powerup from daily login rewards
- Double SPoint cap for daily login rewards
- Infinite free custom tags
- VIP tag

## ANON Account
In order to stop many problems caused by logged out players joining OVERCLOCKED servers, an "anonymous" server account was added under the name of "ANON" that is shared between all logged out users, this account is normally unable to chat and use the commands system because of how BombSquad works, this account's data is stored in `server_root/bso_server_data/gstats/anon.json`, next to where all player data is stored.

## Commands System
A system accessible to all players through the BombSquad chat. An extensive list of commands can be found [here](https://github.com/Over3dge/overclocked/wiki/Server-Player-Commands). Some commands need extra configuration to work.

# Extra Configurations
Other than the `config.yaml` file in each server, OVERCLOCKED has some extra global configurations in `server_root/bso_server_data` that need to be changed in order to enable certain commands and extra functionality. Example files will be used here for demonstration, however it is recommended that you use your own configuration files instead of the example files in order to make your server unique.

## Head-Start
in case you just want a configuration that works and don't need to know exactly how to do the configuration on your own, you can use these files.

### ginfo.json
```
{"pcodes": {}, "purchases": {}, "staff_list": {}, "wgc0": ["self powerup triple_bombs", "self powerup ice_bombs", "self powerup punch", "self powerup impact_bombs", "self powerup sticky_bombs", "self powerup icepact_bombs"], "wbc0": ["self powerup curse", "self die", "self portal_trap 10", "self explode normal"], "wgc1": ["self powerup land_mines", "self powerup shield", "self powerup health", "self powerup inv"], "wbc1": ["self portal_trap 20", "self explode tnt", "self knockout 1500"], "wgc2": ["everyone powerup inv", "self powerup deflect", "everyone powerup big_bombs", "self powerup dev", "everyone powerup portal"], "wbc2": ["self dev 10 20", "self disable", "others powerup impulse_bombs", "random powerup deflect"], "wgc3": ["everyone powerup dev", "everyone powerup deflect", "severyone reward 30", "sself reward 60"], "wbc3": ["self dev 20 20", "activity dev center 25 30", "activity dev random 20 40"]}
```

### gshop.json
```
{"trail": {"ice": {"price": 120, "eactions": [["emitfx", {"count": 5, "scale": 0.5, "spread": 0.35, "chunk_type": "ice"}], ["emitfx", {"count": 5, "scale": 0.5, "spread": 2, "chunk_type": "ice", "emit_type": "stickers"}], 0.2]}, "spark": {"price": 100, "eactions": [["emitfx", {"count": 5, "scale": 0.5, "spread": 0.5, "chunk_type": "spark"}], ["emitfx", {"count": 5, "scale": 0.5, "spread": 0.5, "chunk_type": "spark", "emit_type": "stickers"}], 0.2]}, "sticky": {"price": 80, "eactions": [["emitfx", {"count": 5, "scale": 0.5, "spread": 0.35, "chunk_type": "slime"}], ["emitfx", {"count": 5, "scale": 0.5, "spread": 2, "chunk_type": "slime", "emit_type": "stickers"}], 0.2]}}, "glow": {"rainbow": {"price": 500, "eactions": {"radius": 0.5, "intensity": 0.5, "height_attenuated": false, "color": "rainbow"}}, "red": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.6, "height_attenuated": false, "color": "1 0 0"}}, "yellow": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.45, "height_attenuated": false, "color": "1 1 0"}}, "green": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.6, "height_attenuated": false, "color": "0.2 1 0.2"}}, "blue": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.6, "height_attenuated": false, "color": "0.1 0.1 1"}}, "purple": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.6, "height_attenuated": false, "color": "0.65 0 1"}}}, "emote": {"celebrate": {"price": 100}, "wave": {"price": 50}}, "powerup": {"triple_bombs": {"price": 10}, "ice_bombs": {"price": 10}, "punch": {"price": 10}, "impact_bombs": {"price": 10}, "land_mines": {"price": 20}, "sticky_bombs": {"price": 10}, "shield": {"price": 20}, "health": {"price": 30}, "curse": {"price": 30}, "inv": {"price": 20}, "uno": {"price": 20}, "dev": {"price": 30}, "impulse_bombs": {"price": 20}, "icepact_bombs": {"price": 10}, "pap": {"price": 20}, "big_bombs": {"price": 20}, "0g": {"price": 20}, "light_bombs": {"price": 20}, "speed": {"price": 30}, "coins": {"price": 30}, "powerups": {"price": 30}, "bot": {"price": 30}}, "other": {"tag": {"price": 250}, "wheel": {"price": 5}}}
```

## Manual
### ginfo.json
This file is supposed to contain some general information about the servers you host. Example:
```
{"pcodes": {"release": [100, "vip@other␟86400"], "test": [1]}, "purchases": {"p1234": ["vip@other", 1000]}, "staff_list": {"pb-ExaMpLE==": "owner", "pb-WHokNoWsthisGuY==": "manager", "pb-crINGypLaYEr==": "moderator"}, "wgc0": ["self powerup triple_bombs", "self powerup icepact_bombs"], "wbc0": ["self powerup curse", "self die"], "wgc1": ["self powerup health", "self powerup inv"], "wbc1": ["self portal_trap 20", "self explode tnt"], "wgc2": ["everyone powerup inv", "self powerup deflect"], "wbc2": ["self dev 10 20", "self disable"], "wgc3": ["everyone powerup dev", "sself reward 60"], "wbc3": ["self dev 20 20", "activity dev center 25 30", "activity dev random 20 40"]}
```

`"pcodes"` is a dict of promo codes, each player can use each promo code once. For the example above `/code promo release` will give the player who sent the command 100 SPoints and 86400 seconds (1 day) of VIP.

- ␟ is a special character used throughout OVERCLOCKED for setting timers for items in the player's inventory and can be used for all items 
- Any integer represents SPoints
- Any string can be an item that can be added to the player's inventory, but only some items have functionality without configurations

`"purchases"` is similar to promo codes, with the difference being that a purchase code will automatically be removed from the `ginfo.json` file once someone uses it. For the example above `/code purchase p1234` will give the player who sent the command 1000 SPoints and a permanent VIP subscription.

- If the player is unable to claim all of the rewards inside a purchase code (eg. there's an ice trail in the purchase code but the player already has an ice trail), the purchase code will not be removed and the items that they were able to claim will be removed from the code instead

`"staff_list"` is a dict with the pb-id of the servers' staff team and their roles. This doesn't give the staff any special powers and simply adds a tag above them while in-game

- You can find your pb-id by opening BombSquad, going to `Settings -> Advanced -> Send Info`, typing `getaccountid` and hitting Send
- possible roles for staff members are `"owner"`, `"manager"`, or `"moderator"`

`"wgc0"`, `"wbc0"`, `"wgc1"`, `"wbc1"`, `"wgc2"`, `"wbc2"`, `"wgc3"`, and `"wbc3"` are lists used by [the `/wheel` command](https://github.com/Over3dge/overclocked/wiki/Server-Player-Commands#wheel) to determine what should happen once the wheel has spun. each of them is selected based on the conditions: good luck and no chaos, bad luck and no chaos, good luck and chaos 1, bad luck and chaos 1, good luck and chaos 2, bad luck and chaos 2, good luck and chaos 3, and bad luck and chaos 3 in that order. once one of them is selected, one of the actions inside that list is randomly selected and executed

- There are yet no clear documentations on how wheel actions can be made, but you can check the game files to fully understand them or try to learn through trial and error with the example configuration

### gshop.json
This file is supposed to contain prices for buying items using [the `/shop` command](https://github.com/Over3dge/overclocked/wiki/Server-Player-Commands#shop) and instructions on how certain types of items work with [the `/equip` command](https://github.com/Over3dge/overclocked/wiki/Server-Player-Commands#equip). Example:
```
{"trail": {"spark": {"price": 100, "eactions": [["emitfx", {"count": 5, "scale": 0.5, "spread": 0.5, "chunk_type": "spark"}], ["emitfx", {"count": 5, "scale": 0.5, "spread": 0.5, "chunk_type": "spark", "emit_type": "stickers"}], 0.2]}}, "glow": {"rainbow": {"price": 500, "eactions": {"radius": 0.5, "intensity": 0.5, "height_attenuated": false, "color": "rainbow"}}, "red": {"price": 200, "eactions": {"radius": 0.5, "intensity": 0.6, "height_attenuated": false, "color": "1 0 0"}}}, "emote": {"celebrate": {"price": 100}, "wave": {"price": 50}}, "powerup": {"punch": {"price": 10}, "health": {"price": 30}}, "other": {"tag": {"price": 250}, "wheel": {"price": 5}}}
```

the shop file is a dict containing other dicts called "Categories" in-game. inside of these categories are items with prices (and sometimes instructions as `"eactions"`)

- Trails and glows require some BombSquad modding knowledge to be configured
- Some commands automatically try to use the shop if the player doesn't have an item that they need, therefor they may fail if the shop isn't configured properly.
- The price is in SPoints
- Instruction-based items (trails and glows) need to be in the shop in order to work, therefor it isn't possible to make exclusive trails and glows without extra programming
- For obtaining a list of all powerups' internal names check out the game's code