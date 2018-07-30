Objects/Repositories:

**Kid**
* id
* name
* portrait Image URL
* associated color
* notification boolean
* birthday(age)
* one-to-many(images)
* one-to-many(messages)

**Images**
* id
* image URL
* caption
* date uploaded(timestamp)
* many-to-one(kid)
* one-to-many(comments)

**Comments**
* id
* timestamp
* author Id or author Name
* content
* many-to-one(images)

**Messages**
* id
* timestamp
* content
* many-to-one(kid)
