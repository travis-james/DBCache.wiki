The makefile is the entry point for using this application.
Generally speaking, one will need to build/run docker instances of DBs, then run the application to do anything meaningful.

# DB Commands
* `make build-dbs` builds the docker images for PostgreSQL and Redis.
* `make run-dbs` uses the docker compose to run a docker instance of PostgreSQL and Redis.
* `make stop-dbs` stops and removes the instances created by `make run-dbs`

# Application Commands
This app has 3 modes.
* `make run-server` runs a gRPC server of the application.
* `make run-client` runs a gRPC client to interact with the application.
* `make run-dev` is the most functional command. It creates an HTTP server over a gRPC server for easier local development. It also creates a Prometheus server for metrics.

# Test Commands
* `make tests` runs a PostgreSQL and Redis Docker instance then runs integration tests. Once the tests complete, it stops the Docker instances. Because integration tests are stateful, I intentionally made this command so that new Docker instances of the DBs would be created each time.
Currently unit tests are not being utilized in much capacity as much of the code is boilerplate and testing behavior via integration tests is more important than hitting a given test coverage percentage.

# Protobuf Commands
* `make protobuf` will create the gRPC/protobuf auto-generated code based on the [.proto](https://github.com/travis-james/DBCache/blob/main/pkg/protobuf/dbcache.proto) file. If one makes changes to the dbcache.proto file, the auto-generated code will need to be created again.
It's been a while since I've had to setup protocol buffers locally, but this repo should contain (proto_deps) any dependencies not included in a standard installation. The dependencies in this repo are for the HTTP plugin that's used over gRPC.