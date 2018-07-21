Objects/Repositories:

**Grandchild**
* id
* name
* birthday(age)
* many-to-many(images)
* one-to-many(comments)

**Images**
* id
* image
* caption
* date uploaded(timestamp)
* many-to-many(grandchildren)

**Comments**
* id
* timestamp
* content
* many-to-one(grandchild)
