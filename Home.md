# **Welcome to the .GIFfany bot docs!**
![](https://media.discordapp.net/attachments/799214881151909938/802489255657734144/GIFfany5756.gif?width=100&height=100)

### A discord bot poorly made in discord.py rewrite for [r/GravityFalls server.](discord.gg/gravityfalls)
***

### Modules:
* **Bot tools** [Administrator]
* **Chat Exporter** [Admin]
* **Fun**
* **General**
* **Limbo** [Mods]
* **Moderation** [Mods]
* **Tags**
* **Welcomer**
* **Giverole**

***

## **Bot tools [Administrator]**
   
  **Change prefix:**

  `.prefix 'prefix'`
 
  **Load and unload modules:**

  `.load 'module name'`

  `.unload 'module name'`

## **Chat Exporter**

  ### `.archive [Administrator]`

  "export channels into a .html file"

  Exports and archives channels into an .html file. For large channels it can take several minutes.

  **Usage:**

  `.archive` 

  You use this command inside the channel you want to archive.

  **Aliases:** `.export` `.logchannel` `.log`

## **Fun**

### `.hello`

"makes me say one of my hello messages"

Simple starting command. This just makes .GIFfany send one of her hello messages. This could be used for testing if the bot is awake.

**Aliases:** `.hi`

***

### `.slap [Mystery Twins]`

"makes me slap a user"

A fun slap command, that "slaps" members. It has a cooldown and can only be used by users with Mystery Twins rank and above.

**Usage:**

`.slap 'member'`

**Aliases:** `.hit` `.punch`
***
### `animal fact`

"makes me say some random fact about an animal"

**Usage:**

`.fact 'animal'`

## **General**

### `.whois`

"makes me show info about a member"

Shows info about a member. Any member can use this command. If member is not provided it will show your info.

**Usage:**

`.whois 'member'`

**Aliases:** `.userinfo` `.whodat`

***
### `.serverinfo`

"makes me show info about the server"

Shows info about the server. Any member can use this command.
**Usage:**

`.serverinfo`

**Aliases:** `.whatsdat`
***
### `.avatar`

"makes me show members avatar"

Shows members avatar, if member is not provided it will show your avatar.

**Usage:** 

`.avatar 'member'`

**Alias:** `.pfp`

***

### `.echo [Mods]`

"makes me repeat a message"

Repeats a message.

**Usage:**

`.echo 'message'`

**Alias:** `.say`

### `.uptime`

Shows for how long is .GIFfany online.

## **Limbo** [Mods]

### `.limbo`

"makes me throw members to limbo"

Takes away all roles the member has and stores them in a database, then it gives the said user a `Limbo` role.

**Usage:**

`.limbo 'member'`

**Unlimboing members:**

`.unlimbo 'member'`

Releases member from limbo and gives them all their previous roles back.

## **Moderation** [Mods]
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

**Aliases:** `purge` `clear` `clean` `remove`

## **Tags** [Mystery Twins]
### `.tag`

"lets me store and recall messages and image links"

Tags are like bookmarks. You can create them and then later recall them. This could be for links, messages, images(wip). Currently supported links and messages. If you want to save a image, link the image.

**Usage:** 

`.tag 'name'`

Every tag will have a name, which is unique on your server. To recall a tag, you can just use that name. Name is the tag to fetch.

***

### `General Editing`

**This section will describe how to create and edit tags, and how to delete them too.**

**Creating tags:**

`.tag create 'name' 'content'`

This allows you to create a tag within a single message by pasting your content. Name is the tags name, content is the tags content. Tag names can't have spaces. 

**Editing tags:**

`.tag edit 'tag name' 'new content'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can edit it. Admins can edit any tag with 
`.tag aedit 'tag name' 'new content'`.

**Deleting tags:**

`.tag delete 'tag name'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can delete it. Admins can delete any tag with 
`.tag adelete 'tag name'`.

**Blacklisting users from using the command:**
[Admins] Any person in the server can be added to the blacklist and won't be able to use any of the above commands.

`.tag fadd 'member'` **Aliases:** `.tag filteradd` `.tag blacklist`

**To remove them from the blacklist:**

`.tag fremove 'member'` **Aliases:** `.tag filterremove` `.tag whitelist` `.tag filterdelete` `.tag fdelete`

## **Welcomer** [Administrator]

Manages welcome message of the server.

`.welcome`

Shows setup commands.

`.welcome channel 'channel'`

Sets up to which channel to send the welcome message.

`.welcome message 'contents'`

Sets up what message to send or edits current welcome message.

## **Giverole**

  ###  `.giveyou [Mods]`

  "gives a role to another user" 

  This command allows mods who normally do not have permissions to assign roles to assign preset roles to users.
  Assigning a giveyou to a member who already has the role will remove it.

  **Usage:**

  `.giveyou 'member' 'name'`

  Assigns or removes a member. Member is who is affected, name is the giveyou name.

  `.giveyou list`

  Lists the available giveyous.

  **Creating Giveyous:** [Administrator]

  `.giveyou create 'name' 'role'` (case sensitive)

  Creates a giveyou for Mods to assign roles to members. Name is the giveyou name, role is the role you want it to represent.

  **Deleting giveyous:**
  
  `.giveyou delete 'name'`

  Deletes a giveyou, name is the name of the giveyou.

***

  ### `.giveme`

  "lets you collect a preset role"

  To recieve a giveme, a user must meet requirements, all of which are set by the server admins. For now it's just a role but more will be added in the 
  future. You can remove a giveme role by requesting the bot to add it again.

  **Usage:**

  `.giveme 'name'`

  Assigns or removes a giveme role. Name is the name of the giveme.

  `.giveme list`

  Lists the available giveme roles as well as their requirements.

  **Creating Givemes:** [Administrator]

  `.giveme create 'name' 'role' 'requirement'` (case sensitive)

  Creates a giveme for users to assign to themselves. Name is the giveme name, role is the role you want it to represent and requirement is optional 
  requirement role. **IMPORTANT: Names can't have spaces, and if the role has spaces use "" brackets and put the role inside them. I'll try to find 
  some way around this but for now it's like this, so do keep in mind this will change.**

  **Deleting gievmes:**
  
  `.giveme delete 'name'`

  Deletes a giveme, name is the name of the giveme.

***

  ### `.role [Administrator]`

  "add/remove a user to a role"

  A simple command which will give member a role. I plan to make it so that you can give member more than one role.

  **Usage:**

  `.role 'member' 'role'` (case sensitive)

  Assigns or removes a role. Member is the member you want to give the role to, role is the name or id of the role. 

  **To add to more than one member you use:**

  `.role add 'member(s)' 'role'`

  **To remove a role:**

  `.role remove 'member(s)' 'role'`

***
### `.colourme`
"lets you collect a preset colour role"

Colourmes are identical to givemes with one difference. A user may only have one colourme at a time. Requesting the colourme that you already have will remove the colourme role you have. If you request another colourme role while still having your current one, it will be automatically removed and the new one will be assigned.

**Usage:**

`.colourme 'name'`

Assigns or removes a colourme role. Name is the name of the colourme.

`.colourme list`

Lists the available colourme roles *as well as their requirements.

(*wip)

**Creating Colourmes: [Administrator]**

`.colourme create 'name' 'role' 'requirement'` (case sensitive)

Creates a colourme for users to assign to themselves. Name is the colourme name, role is the role you want it to represent and requirement is optional requirement role. **IMPORTANT: Names can't have spaces, and if the role name has spaces use "" brackets and put the role name inside them. I'll try to find some way around this but for now it's like this, so do keep in mind this will change.**

**Deleting colourmes:**

`.colourme delete 'name'`

Deletes a colourme, name is the name of the colourme.