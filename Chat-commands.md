This page describes the commands which can be used in the chat. The required groups to access the commands is also shown but these can be modified by editing `acl.lua`.

**[hidden] means others will not see the command in chat.**



# Builtin commands
## Account commands
### !login [hidden]
Log in to an account using a password and optionally, an username.
```
Usage: !login [username] <password>
```

### !register [hidden]
Register a new account.
```
Usage: !register [username] <password>
```

### !logout [hidden]
Log out from the current account.
```
Usage: !logout
```

### !changepass [hidden]
Change your current account's password.
```
Usage: !changepass <password>
```

### !whoami [hidden]
Tells you your current account's name and lists your groups.
```
Usage: !whoami
```

### !changeuserpass [hidden]
Players in the `op` group can use this command.

Changes the password of an account.
```
Usage: !changeuserpass <username> <password>
```

### !listaccounts
Players in the `op` group can use this command.

Lists all registered accounts. Mainly useful when used on the server console.
```
Usage: !listaccounts
```

### !whois
Players in the `moderator` group can use this command.

Shows a player's account name and groups.
```
Usage: !whois <player/account>
```

### !setgroups
Players in the `op` group can use this command.

Sets an account's groups. You can also append groups if you prefix the list with `+`. or remove groups if the list is prefixed with `-`. Specifying `none` removes the account from all groups.
```
Usage: !setgroups <account/player> group1,group2,...  to set
 or !setgroups <account/player> +group1,group2,...  to append
 or !setgroups <account/player> -group1,group2,...  to remove
 or !setgroups <account/player> none  to reset to default
```
#### Examples
```
> !whois @uuuz
username: 'uuuz', groups: everyone, op, mapper
> !setgroups @uuuz +runcode
Account uuuz groups set to everyone, op, mapper, runcode
> !setgroups @uuuz -runcode
Account uuuz groups set to everyone, op, mapper
> !setgroups @uuuz -runcode,op
Account not in "runcode", ignoring
Account uuuz groups set to everyone, mapper
> !setgroups @uuuz +op,runcode
Account uuuz groups set to everyone, mapper, op, runcode
```


## ACL commands
### !reloadacl
Players in the `op` group can use this command.

Reloads `acl.lua`.

```
Usage: !reloadacl
```

# Admin commands
These commands are provided by the `admin` package.

### Reasons
When specifying a reason for a command (!kick, !ban, etc) you can specify a text reason or you can use one of the predefined shortcuts. These will be replaced with a proper description.

The current short reasons are:
- tk
- tw
- dis
- sfv
- radio
- chat
- lang
- stack
- base

### !tp
Players in the `admin` group can use this command.

Teleport players. This command has 4 forms.

When specifying coordinates, you can prefix them with `~` to make them relative to you, or with `!` to make them relative to you including rotation. For example `!tp ~0 ~0 ~5` teleports you 5 units north and `!tp !0 !0 !5` teleports you 5 units forward.

- `!tp <player>` teleports you to a player.
- `!tp <who> <player>` teleports the first player to the second.
- `!tp <x> <y> <z>` teleports you to the given coordinates.
- `!tp <who> <x> <y> <z>` teleports another player to the given coordinates.

### !switch
Players in the `moderator` group can use this command.

Switch a player to the other team.
```
Usage: !switch <player>
```

### !kick, !k*
Players in the `moderator` group can use this command.

Kick a player from the server. The reason may be a short reason, see above.
```
Usage: !kick <player> [reason]
```
This command has the following aliases which specify the reason automatically: !kbase !kstack !ksfv !ktk !kdis !kchat !kradio !ktw !klang
```
Usage: !kbase <player>
```

### !ban, !b*
Players in the `admin` group can use this command.

Ban a player from the server. Optionally you can specify a duration and/or a reason.

The duration must start with a number, not contain spaces. It is interpreted as seconds by default, however various suffixes can be applied:
- `200`: 200 seconds
- `5m`: 5 minutes
- `1d12h`: 1 day and 12 hours
- `2w`: 2 weeks

The reason may be a short reason, see above.

```
Usage: !ban <player> [duration] [reason]
```
This command has the following aliases which may specify a reason and a duration:
- !bbase !bbase15mins !bbase1day !bbase1hour !bbase1week !bbase3days
- !bchat !bchat15mins !bchat1day !bchat1hour !bchat1week !bchat3days
- !bdis !bdis15mins !bdis1day !bdis1hour !bdis1week !bdis3days
- !blang !blang15mins !blang1day !blang1hour !blang1week !blang3days
- !bradio !bradio15mins !bradio1day !bradio1hour !bradio1week !bradio3days
- !bsfv !bsfv15mins !bsfv1day !bsfv1hour !bsfv1week !bsfv3days
- !bstack !bstack15mins !bstack1day !bstack1hour !bstack1week !bstack3days
- !btk !btk15mins !btk1day !btk1hour !btk1week !btk3days
- !btw !btw15mins !btw1day !btw1hour !btw1week !btw3days

### !warn, !w*
Players in the `moderator` group can use this command.

Display warnings in the chat. This command is meant to mainly used via its aliases (!wbase, etc). Specifying a player is optional, if given, the warning will be addressed to the given player.
```
Usage: !warn <shortreason> [player]
```
This command has the following aliases: !wradio !wlang !wbase !wstack !wsfv !wtk !wchat !wtw !wdis

### !mute, !unmute
Players in the `moderator` group can use this command.

Mute and unmute players. Muted players cannot send chat messages. The reason parameter doesn't support shortreasons and currently it is only for adding a reason to the admin command log.
```
Usage: !mute <player> [reason]
Usage: !unmute <player>
```

### !tag, !untag
Players in the `moderator` group can use this command.

Tag or untag a player.
```
Usage: !tag <player>
Usage: !untag <player>
```

### !kill
Players in the `moderator` group can use this command.

Kill a player.
```
Usage: !kill <player>
```

### !spec [hidden]
Players in the `moderator` group can use this command.

Spectate any player. If you are alive this command will kill you sliently (no death message). This command is hidden from the chat.
```
Usage: !spec <player>
```

### !changemap
Players in the `admin` group can use this command.

Change the current map. Gamemode is optional, if not specified CPM_CQ is assumed. Mod name is optional, if not specified the current running mod is used.
```
Usage: !changemap <map> [gamemode] [mod]
```

### !runnext
Players in the `admin` group can use this command.

Change to the next map.
```
Usage: !changemap
```

### !restart
Players in the `admin` group can use this command.

Restart the round.
```
Usage: !restart
```

### !setpassword
Players in the `admin` group can use this command.

Set the server password. If no parameter is given or it is `none`, the password is removed.
```
Usage: !setpassword [password]
```

### !restartserver
Players in the `admin` group can use this command.

Sets the current map as next and restarts the server.
```
Usage: !restartserver
```

### !timer, !timer*mins
Players in the `moderator` group can use this command.

Change the game timer. 
```
Usage: !timer [+]<duration>/off
```

This command has the following aliases: !timer30mins !timer36mins !timer60mins !timer48mins !timer20mins !timeroff
