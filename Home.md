Objects/Repositories:

**Kid**
* id
* name
* notification boolean
* birthday(age)
* one-to-many(images)
* one-to-many(messages)

**Images**
* id
* image
* caption
* date uploaded(timestamp)
* many-to-one(kid)
* one-to-many(comments)

**Comments**
* id
* timestamp
* content
* many-to-one(images)

**Messages**
* id
* timestamp
* content
* many-to-one(kid)
