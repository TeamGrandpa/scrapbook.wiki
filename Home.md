Objects/Repositories:

**Kid**
* id
* name
* notification boolean
* birthday(age)
* many-to-many(images)

**Images**
* id
* image
* caption
* date uploaded(timestamp)
* many-to-many(kid)
* one-to-many(comments)

**Comments**
* id
* timestamp
* content
* many-to-one(images)
