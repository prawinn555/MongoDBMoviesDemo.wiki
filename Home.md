Welcome to the MongoDBMoviesDemo wiki!

🎞️ 📽️ 🎬 🎥 🎦

# See also 👀
* UI (ReactJS) Project : https://github.com/prawinn555/reactdemo/wiki
(Choose "Finding movies" demo).

* README  (how to run, configure etc) :  https://github.com/prawinn555/MongoDBMoviesDemo  

# Architecture (classic)

***
<div style="width:500px" >
🌐 Web Client  ↔️  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="40" height="40" /> ReactDemo (Javascript app)  ↔️  
<img src="http://icon-library.com/images/rest-api-icon/rest-api-icon-23.jpg" width="40" height="40" /> REST Service
</div>

***


# How to configure Database

Documentation : https://www.mongodb.com/docs/atlas/connect-to-database-deployment/

The screen to get the connection is here :+1: (access by the 'Connect' button).

![mongo_connect](https://user-images.githubusercontent.com/50048285/177046376-8e7e1951-c2f1-42c2-8ff7-c978e2ceceec.png)

Add you IP adresse with the network tap


![image](https://user-images.githubusercontent.com/50048285/177046916-75a04566-dd4d-4ea0-8f22-aedca2c81fea.png)


# Code explanation

## Access Database `db.js`

* `MongoClient.connect(...)` allows us to access the server (returning `client`)
* `client.db(<database_name>)` allows us to access the specific database.

```
const url = require('url');
const MongoClient = require('mongodb').MongoClient;

let cachedDb = null;
let config = require('../config'); // database name

Object.defineProperty(RegExp.prototype, "toJSON", {
  value: RegExp.prototype.toString
});

async function connectToDatabase() {
  let uri = process.env.DB_URI;
  if (cachedDb) {
    return cachedDb;
  }
  let dbname = config.DB_NAME;
  const client = await MongoClient.connect(uri, { useNewUrlParser: true, useUnifiedTopology: true  });
  const db = await client.db(dbname);
  cachedDb = db;
  return db;
}
module.exports = {connectToDatabase}
```

## Execute query (`movies.js`).

* `dbservice.connectToDatabase()` refers to the function of the previous code (`db.js`), returning the database connection object `db`.
* `db.collection('movies').find(...)` lets us acccess the [Collection](https://mongodb.github.io/node-mongodb-native/3.6/api/Collection.html) object (similar to an SQL table), then apply a search criteria, returning a [Cursor](https://mongodb.github.io/node-mongodb-native/3.6/api/Cursor.html) object.
*  `cursor.count()` lets us count the results.
*  `cursor.sort(order).limit(limit).toArray()` lets us access all the sorted result, in a specified order, and in limited number.
*  `await` allows us to write the code in a simple way (no callback functions).

```
let findMovies = async (query) => {
      console.log('findMovies', query);
      let cri =  ...
	  let limit = query.limit? parseInt(query.limit) : 3;
	  const db = await dbservice.connectToDatabase();
	  const cursor = db.collection('movies').find(cri);
	  const [count, movies] = await Promise.all([cursor.count(), cursor.sort(order).limit(limit ).toArray() ] );
	  return {count, movies};
}
```


# Some deployment features on VERCEL

## VERCEL GIT integration

![image](https://user-images.githubusercontent.com/50048285/81803727-64232500-9518-11ea-8ffb-af7c77721b54.png)


## Deployment inspection

![image](https://user-images.githubusercontent.com/50048285/81803940-a6e4fd00-9518-11ea-803f-036fea4d2bc0.png)




