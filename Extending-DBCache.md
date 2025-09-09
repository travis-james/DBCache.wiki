Currently DBCache has been developed/tested with PostgreSQL as the DB and Redis as the cache. Interfaces were created in [datastore](https://github.com/travis-james/DBCache/blob/main/internal/datastore/datastore.go) so that one can use a DB and cache of their choosing that meets the requirements of the given interfaces.

```
type DB interface {
	Ping() error
	QueryRows(query string, args ...any) ([]byte, error)
	Close() error
}
```

```
type Cache interface {
	Ping(ctx context.Context) (string, error)
	Get(ctx context.Context, key string) ([]byte, int64, error)
	Set(ctx context.Context, key string, value []byte, ttl time.Duration) error
	Delete(ctx context.Context, keys []string) (int64, error)
	Close() error
	Flush(ctx context.Context) int64
	NumberOfItems(ctx context.Context) (int64, error)
}
```

As I have not looked into using other caches/DBs at this time, the interfaces may be not as flexible as I had hoped and need to be redefined.