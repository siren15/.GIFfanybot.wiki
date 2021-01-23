# Giverole
### `.giveyou [Mods]`
"gives a role to another user"

This command allows mods who normally do not have permissions to assign roles to assign preset roles to users. Assigning a giveyou to a member who already has the role will remove it.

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

To recieve a giveme, a user must meet requirements, all of which are set by the server admins. For now it's just a role but more will be added in the future. You can remove a giveme role by requesting the bot to add it again.

**Usage:**

`.giveme 'name'`

Assigns or removes a giveme role. Name is the name of the giveme.

`.giveme list`

Lists the available giveme roles as well as their requirements.

**Creating Givemes:** [Administrator]

`.giveme create 'name' 'role' 'requirement'` (case sensitive)

Creates a giveme for users to assign to themselves. Name is the giveme name, role is the role you want it to represent and requirement is optional requirement role. **IMPORTANT: Names can't have spaces, and if the role has spaces use "" brackets and put the role inside them. I'll try to find some way around this but for now it's like this, so do keep in mind this will change.**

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