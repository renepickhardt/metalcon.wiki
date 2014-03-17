# JSON compiler
The middleware is bound to Jackson JSON due to Spring.  
In many other projects we use json-simple from Google which is very lightweight but less powerful.  
You should which one is matching your needs best.

## Serialization
We need JSON for serialization and deserialization (e.g. for ZeroMQ), in order to have the data human-readable.  
Each component (backend component) can either implement it on their own or let Jackson JSON do its magic.  

### TODO
show how to serialize via Jackson JSON  
benchmark the two methods (manual via Streaming API vs. automated via Jackson)

## Links
* [JSON Schema Spec](http://json-schema.org/documentation.html)
* [Jackson JSON Databind (Serialization)](https://github.com/FasterXML/jackson-databind)
* [Jackson JSON Schema Module](https://github.com/FasterXML/jackson-module-jsonSchema)
* [JSON Schema Validator](https://github.com/fge/json-schema-validator)
* [Manual JSON deserialization suggestions](http://stackoverflow.com/questions/16120560/jackson-vs-json-simple-for-stream-parsing)
* [Benchmarking for JSON](http://www.cowtowncoder.com/blog/archives/2011/05/entry_455.html)