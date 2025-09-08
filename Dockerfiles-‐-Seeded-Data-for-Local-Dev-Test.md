For local development, there are two dockerfiles: PostgreSQL and Redis. 

PostgreSQL is the database, and Redis is the cache. 

These are used for local development. 

Both come seeded with data, PostgreSQL can be seen [here](https://github.com/travis-james/DBCache/blob/c489a63fd661b6f6565a0f2e08ccb43848d18e42/dockerfiles/postgres/data/dump.sql#L71-L76). The redis dump can be seen as follows:
```
users:1{"id":1, "name":"Alice", "email":"alice@example.com", "age":30}
users:4{"id":4, "name":"Nishiwaki", "email":"aoaoan@neo.net", "age":49}
```
The key is `users:1`, and the value is the JSON object.