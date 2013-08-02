This tutorial will create a simple Nutch 2.2.1 + Solr 4.3.1 setup.

Since 2.x Nutch uses Apache Gora as a datastore backend. You will have to choose a specific Gora datastore. In this tutorial we use HBase 0.90.4.

Be careful only certain versions of these tools work together seamlessly. Don't always choose the latest version of a program.

## Download

Create a new directory, download these files and extract them. We will call this directory `trynutch` in this tutorial.

* [Nutch](http://www.apache.org/dyn/closer.cgi/nutch/). This tutorial uses `Nutch 2.2.1`.
* [HBase](http://archive.apache.org/dist/hbase/). This tutorial uses `HBase 0.90.4`.
* [Solr](http://archive.apache.org/dist/lucene/solr/). This tutorial uses `Solr 4.3.1`.

## Configure HBase

You will need to set HBase and Zookeeper storage dirs. Edit `trynutch/hbase-0.90.4/conf/hbase-site.xml`:

    <configuration>
      <property>
        <name>hbase.rootdir</name>
        <value>file:///path/to/trynutch/hbase</value>
      </property>
      <property>
        <name>hbase.zookeeper.property.dataDir</name>
        <value>/path/to/trynutch/zookeeper</value>
      </property>
    </configuration>

After this you should be able to start HBase with the following command:

    $ ./trynutch/hbase/bin/start_hbase.sh

You can stop HBase again with this command:

    $ ./trynutch/hbase/bin/stop_hbase.sh

## Sources

* http://wiki.apache.org/nutch/NutchTutorial
* http://wiki.apache.org/nutch/Nutch2Tutorial
* http://hbase.apache.org/book/quickstart.html