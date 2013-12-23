## Implementation

For implementation you have the choice between *JZMQ* (a JNI binding to the C API) and *JeroMQ* (a pure java ZMQ implementation). JZMQ runs a bit faster, since it accesses native C bindings, but needs to be compiled by hand. I recommend using Jeromq, for ease of deployment, better cross-plattform-support, and since runtime speed of the library is unlikely to become a bottleneck.

To use JeroMq, add this to your Maven project's `pom.xml`

    <dependency>
      <groupId>org.zeromq</groupId>
      <artifactId>jeromq</artifactId>
      <version>0.3.2</version>
    </dependency>

## Documentation

* [Website](http://zeromq.org/)
  * [Guide](http://zguide.zeromq.org/page:all)
  * [Reference](http://api.zeromq.org/)
