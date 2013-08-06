## Configuration

See [Apache HBase Configuration](http://hbase.apache.org/book/configuration.html).

## Notes

* HBase provides a web interface on port `60010` (master) and `60030` (region). So if HBase is running on `localhost` you can access it under [http://localhost:60010](http://localhost:60010) and [http://localhost:60030](http://localhost:60030).
* Loopback IP must be `127.0.0.1`. This is *not* the case for current Ubuntu versions. See [Why does HBase care about /etc/hosts?](http://blog.devving.com/why-does-hbase-care-about-etchosts/)

## Sources

* [Introduction to HBase](http://hadoop-hbase.blogspot.de/2011/12/introduction-to-hbase.html)
* [The Apache HBase™ Reference Guide](http://hbase.apache.org/book/book.html)