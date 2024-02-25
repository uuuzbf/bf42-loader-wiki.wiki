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