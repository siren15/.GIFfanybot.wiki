# Moderation [Mods]
### `.ban`
"makes me ban members"

This allows people with ban member perms to ban members. You can ban multiple members at once.

**Usage:**

`.ban 'member(s)' 'reason'`

Bans a member, with optional reason. If reason is not inputted the reason will automatically be as "no reason given".

***

### `.unban`
"makes me unban members"

This allows people with ban member perms to unban members. You can unban multiple members at once.

**Usage:**

`.unban 'member(s)' 'reason'`

Unbans a member, with optional reason. If reason is not inputted the reason will automatically be as "no reason given".

***

### `.kick`
"makes me kick member(s)"

This allows people with kick member perms to kick members. You can kick multiple members at once.

**Usage:**

`.kick 'member(s)' 'reason'`

Kicks a member, with optional reason. If reason is not inputted the reason will automatically be as "no reason given".

***

### `.delete`
"makes me mass delete messages"

Mass deletes given number of messages. The larger the number the slower it will be.

**Usage:**

`.delete 'amount'`

**Aliases:** `.purge` `.clear` `.clean` `.remove`


***

### `.mute`
"makes me temporarily mute a member"

This allows people with kick member perms to mute members, so they cannot type or speak. When you use the command on Muted person again, it will extend the time they are muted for. For now you have to create 'Muted' role by yourself, but I want to make a bot setup command in the future, which will cover that.

**Usage:**

`.mute 'member' 'time' 'time type' 'reason'`

Temporarily mutes a member. Member is a guild member, time is for how long the member is gonna be muted for (just a number). Time type is if it's gonna be minutes hours or days. You can use: ['d', 'day', 'days'], ['h', 'hour', 'hours'], ['m', 'min', 'minute', 'minutes']. Reason is optional and if not inputted the reason will automatically be as "no reason given".


***

### `.unmute`
"makes me unmute muted members"

This allows people with kick member perms to unmute muted members. This command only works if the members has the 'Muted' role and is in the database. So it will only work if the member was muted with .GIFfany.

**Usage:**

`.unmute 'member' 'reason'`

Unmutes member. Member is a guild member, reason is optional and if not inputted the reason will automatically be as "no reason given".


***

### `.warn`
"makes me warn members"

This allows people with kick member perms to warn members.

**Usage:**

`.warn 'member' 'reason'`

Warns a member. Member is a guild member, reason is optional and if not inputted the reason will automatically be as "no reason given". It will try to DM the member and log it into the database, if it can't DM the member it will just log it.


***

### `.warnings`
"makes me show you members warnings"

This will show you all of the warnings the member has, even if they're not in the server. 

**Usage:**

`.warnings 'member'`

**Aliases:** `.warns`


***

### `.strikes`
"makes me show you members strikes"

This will show you all of the strikes the member has, even if they're not in the server. 

**Usage:**

`.strikes 'member'`

**Aliases:** `.modlogs`