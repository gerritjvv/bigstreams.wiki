# Collector setup and installation Guide

---



---


# Overview

All agents will send file log data to one or a cluster of Collectors. The collector receives each request and if the log file data is in sync with the Coordination Service the log file data will be written to local storage using the configured compression.


# Redis

As of version 0.5.0 the collector uses Redis instead of Zookeeper to do coordination and locking. This makes the collection process more stable and faster.

Zookeeper is still used for monitoring and stats collection, but a single low resource instance can be used.

The property redis.host must point to a live redis server before the collector is started.


# Requirements

  * Java 1.6
  * Native compression libraries
    * LZO - install the lzo lib packages on the collector machine(s)

# Download and install
  1. Download the collector rpm or tar.gz from the web site [Releases ]
  1. The rpms are configured to run as user streams:streams but it is not required and the service can be run as root
  1. type rpm -i "rpm name"
  1. The collector service is installed in /opt/streams-collector
  1. init.d startup scripts are provided in /etc/init.d/streams-collector

# Configuration


The most important properties to note are:
  * ` writer.basedir ` The default value is ` /data/streams-collector/logs ` This is where the collector will write the received files. Space requirements depend on the amount of log sizes to be collected but a good 400Gb storage should be good for this partition.
  * ` java.library.path ` The native compression library bindings for java are loaded from this directory. Its default value is ` /opt/streams-collector/lib/native/Linux-amd64-64 `
  * ` writer.compressions.codec `. The compression codec that will be used to write the collected log data.
    * GZIP ` org.apache.hadoop.io.compress.GzipCodec ` Supports non native libraries
    * Bzip2 ` org.apache.hadoop.io.compress.BZip2Codec ` Supports non native libraries
    * LZO ` com.hadoop.compression.lzo.LzopCodec ` Requires native libraries
  * ` coordination.host ` The host address of the zookeeper service. The default is localhost, multiple hosts can be defined using a comma separated string

The configuration properties file is in:
/opt/streams-collector/conf/streams-collector.properties

|**Name**|**Default Value** | **Description**|
|:-------|:-----------------|:---------------|
|writer.basedir | /data/streams-collector/logs | Directory where the collector will write the collected logs|
|java.library.path | /opt/streams-collector/lib/native/Linux-amd64-64 | Native java library bindings |
|writer.logname.keys|logType           | Which keys are used apart from the date time hour to define files written by the collector|
|writer.logsize | 127              | Files that reach near to this size in megabytes will be rolled. This should be near the hadoop cluster block size.|
|writer.logrotate.time|3600000           | A file with creation time (milliseconds) larger than this value will be rolled|
|writer.logrotate.inactivetime | 60000            | An open file that has not received data from the agents longer than this time (milliseconds) will be rolled |
|writer.logrotate.check.period | 1000             | check for log rotation every second (time in milliseconds). This operation should be run frequently to close files not needed|
|writer.compressions.codec | ` org.apache.hadoop.io.compress.GzipCodec ` | Note if using LZO use `LzopCodec` the `LzoCodec` class will return `.lzo_deflate` as the default lzo extension, `LzopCodec` returns `.lzo` |
|writer.compress.output | true             | If false no compression codec is used, and files will be written in plain text. This is discouraged because file sizes may quickly become huge on the collected machine.|
|collector.mon.port | 8282             | The port on which status information is available|
|collector.port | 8220             | The port on which the collector expects agents to send file log data|
|coordination.host | localhost        | ZooKeeper Service host name |
|coordination.lock.port | 5420             | Deprecated     |
|coordination.unlock.port | 5430             | Deprecated     |
|openfile.limit | 2000             | the application will throw an IO exception when trying to open a new file if this limit is reached |
| collector.worker.thread.pool | CACHED           | Collector ` ExecutorService ` types used. Values accepted are CACHED, FIXED, MEMORY|
|collector.worker.thread.count | 100              | If type FIXED pool is used this value will be the upper limit of the worker threads|
|collector.workerboss.thread.count | 2                | If type FIXED pool is used this value will be the upper limit of the worker boss threads|
| collector.worker.channel.memorysize | 0                | If type MEMORY pool is used this controls the upper limit of memory allowed per channel, 0 is unlimited|
|collector.worker.total.memorysize | 0                | If type MEMORY pool is used this controls the upper limit of memory allowed per worker, 0 is unlimited|
|metric.refresh.period | 10000            | Time in milliseconds on which the Metrics will be refreshed.|
|collector.read.timeout | 10000            | Time in milliseconds in which the agent has to start sending data after initiating a connection to the collector.|
|collector.write.timeout | 10000            | Time in milliseconds in which the collector has to start sending data after initiating a response to the agent.|
|hearbeat.frequency      | 1 second         | The collector will send a heartbeat update every N milliseconds |
|redis.host | localhost        | Redis host used for coordination and locking between agent sends to collectors |

### Decompressor and Compressor pools
These resources allocates fixed native memory
The higher the pool size the less thread contention but the more memory is used
On average a single Decompressor and Compressor allocates 64Kb each.
|collector.compressor.poolsize | 100 | amount of compressors available to the collector|
|:-----------------------------|:----|:------------------------------------------------|
|collector.decompressor.poolsize | 100 | amount of decompressors available to the collector|

### Version 0.2.1 and after

|**Name**|**Default Value** | **Description**|
|:-------|:-----------------|:---------------|
| zstore.timeout.delay | 10000            | delay before the collector checks for timed out data (default 10 seconds)|
| zstore.timeout.check | 86400            | interval to check for data that have timed out (defualt 1 day) |
| zstore.timeout.seconds | 2592000          | the amount of seconds a piece of data can live since its last update (default 30 days) |
|coordination.group | default          | coordination group to which the collector belongs In zookeeper the node is ` /coordination/" + group ` |
| blocked.ips | -                | comma separated list of ips that should be blocked. |
|orphaned.check.frequency| 1200000          | orphaned files will be searched for with this frequency|
| orphaned.filelowermod | 3600000L         | found orphaned files will not be rolled if there last modification time is lower than this value.|
| `diskfull.freespacekb.activation` | 1024             | When this amount of kilobytes are available on the disk where ` writer.base.dir` is located the collector will perform the action specified in `diskfull.freespacekb.activation` |
| ` diskfull.action ` | ALERT            | The action to perform when disk space is full, otions are DIE (kill the collector instance), ALERT ( show status) |
| `diskfull.check.frequency` | 10000            | Time in milliseconds to check for disk space |


# Startup and Shutdown

## Using the init scripts

| Start | `/etc/init.d/streams-collector start` |
|:------|:--------------------------------------|
| Stop  | `/etc/init.d/streams-collector stop`  |

## Using the streams.sh script

| Start | `/opt/streams-collector/bin/streams.sh -start collector` |
|:------|:---------------------------------------------------------|
| Stop  | `/opt/streams-collector/bin/streams.sh -stop collector`  |

# Installation Directories
  * `/etc/init.d/ ` init startup shutdown scripts
  * `/opt/streams-collector/conf` Collector Service configuration directory
  * `/opt/streams-collector/logs` Collector Service log directory
  * `/opt/streams-collector` Collector installation directory

# Monitoring

The collector service can be monitored from its default status page at:
  * `http://<ip - dns address>:8282/collector/status `

# Hadoop HDFS Integration

## Install hadoop client
Install a hadoop client on the collector box.
See http://hadoop.apache.org/

The hadoop command should be available on the default path.

## Configure the import script
For the moment a bash script is used to load the collected logs to HDFS, future releases will use a Java Service to check and import the log files to hdfs.

HDSF log files are imported from
  * ` collectedmachine:/data/stream-collector/logs/ `
  * into the hdfs folder location: ` /log/raw/[logType]/[yyyy]/[mm]/[dd]/[HH]/[collectorname]-[logfilename] `
  * Then moved to ` collcetedmachine:/data/stream-collector/sync `

## Running the HDFS import script
The bash script is /opt/streams-collector/bin/logToHdfsSync.sh

To run this script in cron copy the /opt/streams-collector/bin/logToHdfsSyncCron script to /etc/cron.d/

The script is pre-configured to:
  * check the /data/streams-collector/log directory every half an hour for new uploads
  * remove files older than two days from the /data/streams-collector/sync folder
  * use gz compression, change this to lzo for lzo compression

Note on LZO:
> To enable the script to test the compressed files before uploading the lzop needs to be installed on the local machine.