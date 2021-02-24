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

`.tag create` which will start a tag creation process. 

Or old way which is limited and not really recommended `.tag create 'name' 'content'`

This allows you to create a tag within a single message by pasting your content. Name is the tags name, content is the tags content. Tag names the old way can't have spaces.

**Editing tags:**

`.tag edit 'tag name' 'new content'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can edit it. Admins can edit any tag with `.tag aedit 'tag name' 'new content'`.

**Deleting tags:**

`.tag delete 'tag name'`

Every tag has an author. The author is the member that created the tag. Only the author of the tag can delete it. Admins can delete any tag with `.tag adelete 'tag name'`.

**Viewing already created tags:**

`.tag list`

This will post the list of all tags in the server, this needs rework.