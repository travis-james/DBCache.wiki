Why gRPC? Because I wanted to make something with it!

My understanding gRPC is often used in backend and infrastructure projects due to the payloads being smaller (thus faster transmission) than something like REST because the data is encoded into binary format.

There's also a design/maintainability advantage of defining the API with protocol buffers as the proto file is a contract of what the schemas and API look like. It also generates code stubs which helps in getting started with development.