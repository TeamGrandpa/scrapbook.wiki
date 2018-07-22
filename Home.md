Objects/Repositories:

**Kid**
* id
* name
* notification boolean
* birthday(age)
* many-to-many(images)
* one-to-many(comments)

**Images**
* id
* image
* caption
* date uploaded(timestamp)
* many-to-many(kid)

**Comments**
* id
* timestamp
* content
* many-to-one(kid)
