The operations of DBCache essentially are:
## GetData
A client makes the request with an ID corresponding to a given object in cache.
If it's in the cache, the server returns it to the client.
If it is not in the cache, the server takes the query in the client's request to get the requested data from the database. It then saves it to cache. Finally it returns the object to the cache.

## InsertData
This directly inserts an object from the client into the cache. I'm not too sure about the practicality of an operation that can put data in the cache that's potentially not in the DB, but implemented it anyways for development purposes.

## InvalidateCache
Takes key(s) from the client's request and removes the corresponding objects in cache.

## FlushCache
Remove all items from cache.