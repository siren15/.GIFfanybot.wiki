# Tags [Mystery Twins]
### `.tag`
"lets me store and recall messages and image links"

Tags are like bookmarks. You can create them and then later recall them. This could be for links, messages, images(wip). Currently supported links and messages. If you want to save a image, link the image.

**Usage:**

`.tag 'name'`

Every tag will have a name, which is unique on your server. To recall a tag, you can just use that name. Name is the tag to fetch.

***

### **General Editing**
This section will describe how to create and edit tags, and how to delete them too.

**Creating tags:**

`.tag create 'name' 'content'`

This allows you to create a tag within a single message by pasting your content. Name is the tags name, content is the tags content. Tag names can't have spaces.

**Editing tags:**

`.tag edit 'tag name' 'new content'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can edit it. Admins can edit any tag with `.tag aedit 'tag name' 'new content'`.

**Deleting tags:**

`.tag delete 'tag name'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can delete it. Admins can delete any tag with `.tag adelete 'tag name'`.

***

**Blacklisting users from using the command:** 

[Admins] Any person in the server can be added to the blacklist and won't be able to use any of the above mentioned commands.

`.tag fadd 'member'` **Aliases:** `.tag filteradd` `.tag blacklist`

**To remove them from the blacklist:**

`.tag fremove 'member'` **Aliases:** `.tag filterremove` `.tag whitelist` `.tag filterdelete` `.tag fdelete`