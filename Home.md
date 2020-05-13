Welcome to the MongoDBMoviesDemo wiki!

🎞️ 📽️ 🎬 🎥 🎦

# See also 👀
* UI (ReactJS) Project : https://github.com/prawinn555/reactdemo/wiki
* README  (how to run, configure etc) :  https://github.com/prawinn555/MongoDBMoviesDemo  

# Architecture (classic)

***
<div style="width:500px" >
🌐 Web Client  ↔️  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="40" height="40" /> ReactDemo (Javascript app)  ↔️  
<img src="http://icon-library.com/images/rest-api-icon/rest-api-icon-23.jpg" width="40" height="40" /> REST Service
</div>

***

# Code explanation

## Access Database `db.js`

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

Execute query (`movies.js`).

```
let findMovies = async (query) => {
      console.log('findMovies', query);
      let cri = {};
	  if(query.filter) { 
		  cri = JSON.parse( utils.correctJson(query.filter) ) ; 
	  }
      let order = { year : -1};
	  if(query.order) {
		  order = JSON.parse( utils.correctJson(query.order) ) ; 
	  }
      if(typeof cri !== 'object') {
	      cri = {};
      }
      processRegex(cri);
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




