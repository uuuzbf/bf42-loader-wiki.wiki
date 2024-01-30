## connect
Triggered when a player joins the server, before the game is fully loaded, you probably want to use [join](#join) instead.
## authenticationOK
Triggered when a player's keyhash is received when connecting, after [connect](#connect) and before [join](#join).
## quit
Triggered when a player leaves the game.
## _disconnect
Internal event for when a client disconnects, do not use! Use [quit](#quit) instead.
## spawn
Triggered when a player is spawned.
## chat
Triggered on chat messages.
## explosion
Triggered when an explosion happens.
## score
Triggered when a score related event happens: kill, death, capture, flag capture, etc.
## death
Triggered when a player dies.
## destroyObject
Triggered when an object is destroyed, like vehicles, player's BFSoldier, etc.
## input
Triggered when a player's input state is changed.
## pickup

## changename
Triggered when a player changes name.
## changeteam
Triggered when a player tries to change team.
## radio
Triggered when a player sends a radio message.
## entervehicle
Triggered when a player tries to enter a vehicle.
## exitvehicle
Triggered when a player tries to exit a vehicle. A seat change is an exitvehicle followed by an entervehicle
## update
Triggered on each server tick. TODO: 30tps or 60tps ?
## console
Triggered when a line is entered on the server console.
## votestart
Triggered when a player tries to start a vote.
### Parameters
- `number playerid` ID of the player who started the vote.
- `number votetype` 0: map, 1: kick, 2: teamkick
- `number votetarget` playerid if kick vote, maplist id if map vote.
## vote
Triggered when a player votes yes on an active vote. Voting no can not be detected.
## voteend
Triggered when a vote ends, either successfully or unsuccessfully.
### Parameters
- `boolean executeaction` If true the vote's default action will be executed (map change, kick, etc)
- `number votetarget` playerid if a kick vote, maplist id starting from 0 if a map vote.
- `number num_yes` Number of yes votes.
- `number num_no` Number of no votes. Always zero, voting no just closes the vote window clientside.
- `number votesneeded` Number of votes needed to pass the vote.
- `number action` 2 if the vote suceeded, 1 if it failed.
## namechange
Duplicate of namechange? TODO: fix this.
## spawnrequest
Triggered when a player selects a spawnpoint.
## tkaction
Triggered when a player types ftk or ptk in the console.
### Parameters
- `number playerid` The player who typed ftk/ptk.
- `string action` `"forgive"` or `"punish"`
- `number attackerid` The last player's ID who teamkilled the player.
## join
Triggered when a player joins.
### Parameters
- `number playerid` The player who joined.
## suicide
Triggered when a player types kill in the console or presses the Suicide button on the spawnscreen.
## inputstate
Duplicate of input? TODO: fix this
## controlpoint
Triggered when a control point changes.
## damage
Triggered when an object (BFSoldier, vehicles, etc.) is damaged.
### Parameters
- `object` The object that is damaged.
- `number damage` The damage in hitpoints.
- `number attackerid` Player ID of the attacker, or -1
- `number attackerteam` Team ID of the attacking player.
- `number weapon` Template ID of the weapon/vehicle used.
- `Vec3 pos` Hit position? May be buggy.
- `number bodypart` Bodypart that is attacked. Some kind of ID for the object's model.
- `boolean splashdamage` true if the damage is due to an explosion.
- `boolean playerinflicted` TODO what is exactly this?
- `boolean canTK` Wether the damage can cause team damage? TODO test it.
- `string source` Source of the damage

 | Damage source | Description |
 | ------------- | ----------- |
 | kickback | Kickback damage for teamwounding |
 | killplayer | Player killed by the server |
 | outsidemap2 | Damage when outside map (vehicle?) |
 | outsidemap1 | Damage when outside map (BFSoldier?) |
 | bullet | Projectile (bullet, etc) direct hit |
 | fallground | Fall damage on terrain |
 | fallwater | Fall damage in water |
 | collision | Collision between objects (falling on objects?) |
 | deepwater | Deep water damage, unused? |
 | water | Vehicle in water / player drowning damage |
 | upsidedown | Vehicle upside down |
 | critical | ? |
 | material99 | Large amount of damage given when someone gets stuck inside a wall |
 | obstacle | Barbwires, etc. |
 | submarinetoodeep | Damage when submarine goes too deep |
 | timetolive | Damage to abandoned vehicles when the server destroys them |
 | vehicleoutsidemap | Large damage given to unoccupied vehicles outside map? |
 | aienvironment | TODO what is this? |
## gameStatus
Triggered when the game status changes (PREGAME, PLAYING, PAUSE, ENDGAME, ENDMAP)