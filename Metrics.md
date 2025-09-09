At the moment, there are a few [metrics](https://github.com/travis-james/DBCache/blob/main/internal/metrics/metrics.go) done via Prometheus.
* Cache hits, when the requested data is in the cache.
* Cache misses, when the requested data is not in the cache.
* Cache items total, the number of items currently in the cache. This is a request to the cache every 30 seconds.