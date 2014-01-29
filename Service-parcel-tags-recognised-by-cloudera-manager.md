# Service parcel tags recognised by cloudera manager

Each built-in service managed by Cloudera Manager generally has one required tag, indicating the program binaries need to run any processes, and one optional tag, indicating any plugins or extensions for that service.

## Required program tags

* hdfs
* mapreduce
* zookeeper
* hbase
* yarn
* hive
* hue
* sqoop2
* impala
* solr
* cdh - any parcel providing this tag will be loaded for all of the built-in services

## Optional plugin tags

* hdfs-plugin
* mapreduce-plugin
* hbase-plugin
* etc
* cdh-plugin - any parcel providing this tag will be loaded for all of the built-in services