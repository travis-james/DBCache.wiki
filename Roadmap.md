There's quite a few features I'd like to implement in the future:
* Actually deploy to a cloud vendor like AWS and have flexible deployment options with something like a Cloudformation template.
* Live cache updates: I'm unsure of the practicality of this, but would like to implement it to learn more about streaming in gRPC. I want to let clients subscribe to updates for a given key or query pattern. When the cache is updated, the server streams the new value.
* Handle environment variables/secrets in an appropriate way. Right now everything is stored in a Config struct and .env file which is terrible for security if deployed.
* Implement TTL feature.
