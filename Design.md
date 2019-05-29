## Database design (NoSQL)

The PAckTrack-APi introduces MongoEngine as the DB driver — we will walk through how to database is designed as a simple CRUD application. The actual DB supports mixed media content, including text, images, links, video, audio, etc.

MongoDB is schemaless, which means that no schema is enforced by the database — we may add and remove fields however we want and MongoDB won’t complain. This makes life a lot easier in many regards, especially when there is a change to the data model. However, defining schemas for our documents can help to iron out bugs involving incorrect types or missing fields, and also allow us to define utility methods on our documents in the same way that traditional ORMs do.

In our Tumblelog application we need to store several different types of information. We will need to have a collection of users, so that we may link posts to an individual. We also need to store our different types of posts (eg: text, image and link) in the database. To aid navigation of our Tumblelog, posts may have tags associated with them, so that the list of posts shown to the user may be limited to posts that have been assigned a specific tag. Finally, it would be nice if comments could be added to posts. We’ll start with users, as the other document models are slightly more.

Just as if we were using a relational database with an ORM, we need to define which fields a User may have, and what types of data they might store:

![alt text](https://imgur.com/W9VTmG9.png)

Happily MongoDB isn’t a relational database, so we’re not going to do it that way. As it turns out, we can use MongoDB’s schemaless nature to provide us with a much nicer solution. We will store all of the posts in one collection and each post type will only store the fields it needs. If we later want to add messages, we don’t have to modify the collection at all, we just start using the new fields we need to support messages posts. This fits with the Object-Oriented principle of inheritance nicely. We can think of Post as a base class, and TextPost, ImagePost and LinkPost as subclasses of Post. In fact, MongoEngine supports this kind of modeling out of the box — all you need do is turn on inheritance by setting allow_inheritance to True in the meta:

An API class model is typically associated with the users requests. In a relational database, to display a post request with its results, we would have to retrieve the request data from the we bserver and then query the database again for retrieving the cdata associated with the user request. This works, but there is no real reason to be storing the API requests separately from their associated responses, other than to work around the relational model. Using MongoDB we can store the comments as a list of embedded documents directly on a post document. An embedded document should be treated no differently than a regular document; it just doesn’t have its own collection in the database. Using MongoEngine, we can define the structure of embedded documents, along with utility methods, in exactly the same way we do with regular documents:

![alt text](https://imgur.com/LQbC2ac.png)

This will print the titles of our posts, one on each line. But what if we want to access the type-specific data (RedisDB)? One way is simply to use the objects attribute of a subclass of redis JWT data:

So now we’ve got a couple of posts in our database, how do we display them? Each document class (i.e. any class that inherits either directly or indirectly from Document) has an objects attribute, which is used to access the documents in the database collection associated with that class. So let’s see how we can get our JWT tokens:

![alt text](https://imgur.com/wd6LXoH.png)

#### How is JWT relational data designed

In MongoDB, a document is roughly equivalent to a row in an RDBMS. When working with relational databases, rows are stored in tables, which have a strict schema that the rows follow. MongoDB stores documents in collections rather than tables — the principal difference is that no schema is enforced at a database level.

MongoEngine allows you to define schemata for documents as this helps to reduce coding errors, and allows for utility methods to be defined on fields which may be present.

To define a schema for a document, create a class that inherits from Document. Fields are specified by adding field objects as class attributes to the document class:

![alt text](https://imgur.com/egi2rmT.png)

One of the benefits of MongoDB is dynamic schemas for a collection, whilst data should be planned and organised (after all explicit is better than implicit!) there are scenarios where having dynamic / expando style documents is desirable.

DynamicDocument documents work in the same way as Document but any data / attributes set to them will also be saved

## GUI

![alt text](https://i.imgur.com/szTWN0V.png)
![alt text](https://i.imgur.com/FhdvGdG.png)
![alt text](https://i.imgur.com/24GkUJG.png)
![alt text](https://i.imgur.com/xKoNkyc.png)
![alt text](https://i.imgur.com/BJZ2FMo.png)
![alt text](https://i.imgur.com/DQaoVzy.png)
![alt text](https://i.imgur.com/3Jz50iP.png)
![alt text](https://i.imgur.com/tmexvjg.png)
![alt text](https://i.imgur.com/tmexvjg.png)
