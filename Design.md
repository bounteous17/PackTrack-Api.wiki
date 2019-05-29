The PAckTrack-APi introduces MongoEngine as the DB driver — we will walk through how to database is designed as a simple CRUD application. The actual DB supports mixed media content, including text, images, links, video, audio, etc.

MongoDB is schemaless, which means that no schema is enforced by the database — we may add and remove fields however we want and MongoDB won’t complain. This makes life a lot easier in many regards, especially when there is a change to the data model. However, defining schemas for our documents can help to iron out bugs involving incorrect types or missing fields, and also allow us to define utility methods on our documents in the same way that traditional ORMs do.

In our Tumblelog application we need to store several different types of information. We will need to have a collection of users, so that we may link posts to an individual. We also need to store our different types of posts (eg: text, image and link) in the database. To aid navigation of our Tumblelog, posts may have tags associated with them, so that the list of posts shown to the user may be limited to posts that have been assigned a specific tag. Finally, it would be nice if comments could be added to posts. We’ll start with users, as the other document models are slightly more.

Just as if we were using a relational database with an ORM, we need to define which fields a User may have, and what types of data they might store:

![alt text](https://imgur.com/W9VTmG9.png)