# Server Features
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

## Server Tops System
A feature present in a lot of modern servers, as players win minigames against eachother, they earn points that help them climb a leaderboard exclusive to that server until they become the "top" of that server. After some amount of time passes the top few players get a reward at the end of that "season", with all the scores resetting afterwards.

- In OVERCLOCKED, servers with the same "super_dir" in their config.yaml files will share the same leaderboards. Useful for when you have multiple of the same server. (eg "MyServer | FFA 1" and "MyServer | FFA 2" which use the same configuration can both set their super_dir to "ffa", sharing their Tops Leaderboard)
- Each "season" ends after 30 days. (2592000 seconds after the start of the season. Note that a season doesn't end after exactly this amount of time, instead it ends after a player earns a spot in the new season, the new season also starts from this point in time. This means that the exact time of season endings and beginnings are unpredictable)
- After the season ends, the top 3 players earn 10000, 5000, and 2500 SPoints respectively.
- Tops data is stored in `server_root/bso_server_data/superdata/${SUPER_DIR}/tops.json`

## Leagues System
A system that works similar to [the tops system](https://github.com/EraOSBeta/overclocked/wiki/Home/#server-tops-system), but is also quite different.

- All servers placed in the same directory will share this leaderboard.
- Each "season" ends after 7 days (604800 seconds; same season beginning/ending method as the tops system) instead of 30.
- No one gets any SPoints as a reward.
- There is never a full reset for leagues.
- There are 6 "leagues" with each player starting at the bottom league. At the end of each season, each league is cut in half, with the top half players climbing to the next league and the worse half of them being placed in the previous league (unless in the top league, where the top half remains in the same league; in addition, if a player is neither part of the top or bottom half in any league, they simply remain in their current league). After the placements are done, the bottom league is purged, leaving fresh space for new competitors.
- Leagues data is stored in `server_root/bso_server_data/gleagues.json`

This system was originally planned to be used to make some servers exclusive to certain leagues, allowing a better competitive space for those who want to play with people their own size and for people not interested in casual play; however, that aspect was never introduced due to time, playerbase, and resource limitations.

## AltLstr
An alternative implementation of Ballistica's Lstr, made since custom Lstrs are not supported.

- Needs the player to confirm their language using the `/lang` command.
- Only works with screenmessages.
- Currently supports English and Persian by default.
- AltLstr values are pulled from `server_root/bso_server_data/glang.json`

## ANON Account
In order to stop many problems caused by logged out players joining OVERCLOCKED servers, an "anonymous" server account was added under the name of "ANON" that is shared between all logged out users, this account is normally unable to chat and use the commands system because of how BombSquad works, this account's data is stored in `server_root/bso_server_data/gstats/anon.json`, next to where all player data is stored.

## Commands System
A list of all the commands players can send in the chat.

### tba