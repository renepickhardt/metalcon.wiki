See [[setupZookeeperHadoopHbaseTomcatSolrNutch]] for an advanced setup.

## Stopping HBase

Sometimes the usual `./stop-mapred.sh && ./stop-dfs.sh` won't stop all processes (especially if you messed up configuration/dependencies). This is how you can kill all remaining ones:

    $ cd /tmp
    $ cat hadoop*
    ; will print some PIDs
    $ kill -9 <pid> ; for every PID