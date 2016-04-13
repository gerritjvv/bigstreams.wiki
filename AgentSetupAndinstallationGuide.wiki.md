# Agent setup and installation Guide

---



---


# Overview

Each agent search for files in a series of specified directories. Each file is added to a queue for uploading, the agent will use a pre-configured pool of threads (default is equal to the number of entries in `stream_directories`) to start sending each file from the queue. The agent will send the file's data in a series of chunks to the collector, and only continues to the next chunk if the collector acknowledged correct receipt. If the agent is out of sync i.e. sending file data that the collector already has or has skipped data, the collector will send a 409 conflict error with the correct pointer, the agent acknowledges this and will send the correct file data on the next send. All files that have been sent but are updated is will be placed in the queue again and the updated part sent to the collector.

All data (including headers) are send compressed to the collector.

The agent does a sanity check on the log files and if an updated log file has been truncated i.e. its file size has decreased, the agent will mark this as an error and not send this file.

# Pre installation
## Preparing the log files for importing

### Overview
Its very important to spend some time to get the application logging file formats and file names correct.

Streams work on the basis by default that log files are created hourly and the daydate and hour is included in the file name. e.g. type.2010-01-01-00.log.

Just logging to one big file and keep on appending to it is not good practice for application log importing. Rolling files in the standard log4j roll is also not correct and will cause files to be resent given that the file name changes but the file data is the same. This will be true for all log importing frameworks.
  * Why hour logging?
    * Logging by hour allows file management and imports to be done more frequently, i.e. on an hourly basis as apposed to on a daily basis, and spread the load across the day.
    * Files can be moved, deleted, compressed more frequently in smaller chunks, rather than doing big 24-48 hour processing batches.
    * When integrated with hadoop, logs are received more frequently.
    * Having log data collected frequently gives more protection against data loss on the agents in case of disaster.

### Log file format
Log files should be uncompressed text files and line separated. This is the case for most application logging. The actual data can be in Plain Text, Google Protocol Buffer (base64), Thrift, or any other encoding as long as each record is separated by a new line. Using this format allows the agent to send complete records at a time and lessens the possibility of data corruption, as a group of records are either sent or not, but records are never sent in fractions.

### Log file naming convention
The ideal solution is having the applications log there data with the daydate and hour in the file name when the logs were written. The collector will recognize this write and sort the files by daydate hour.

The agent can accept any log file name, if the daydate and hour is not specified in the file name the current datedate and hour will be assigned on the collector side.This sorts files by date received, but is not ideal.

The daydate and hour is accepted in the format ` yyyy-MM-dd-HH `.

see:
[http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html](http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html)

File names could be
  * ` anytext[yyyy-MM-dd-HH]anytext `

The daydate hour format is extracted using the java regular expression:

` "\\d{4,4}-\\d\\d-\\d\\d-\\d\\d" `

### Log file retention
Logs need to be kept on the agent only until the agent has completed sending them. The agent can be queried for this purpose and any DONE files can be deleted. Its ideal to keep the agent logs for a certain time period as a security backup buffer.


# Requirements

  * Java 1.6
  * Native compression libraries
    * LZO - install the lzo lib packages on the collector machine(s)

# Download and install
  1. Download the agent rpm or tar.gz from the web site [Releases ]
  1. The rpms are configured to run as user streams:streams but it is not required and the service can be run as root
  1. type rpm -i "rpm name"
  1. The agent service is installed in /opt/streams-agent
  1. init.d startup scripts are provided in /etc/init.d/streams-agent

# Configuration

The agent has two configuration files:
  * ` /opt/streams-agent/conf/stream_directories ` Which directories and files to send
  * ` /opt/streams-agent/conf/streams-agent.properties ` Agent instance properties

**Comments**
All configuration files accept bash type comments.
The streams\_directories file also supports c/c++ java style comments.

## /opt/streams-agent/conf/stream\_directories
Consists of two columns for each line.
Column1 = log type, this is a logical name and allows the collector to tel one log type from another.
Column2 = directory + file glob

e.g. The send all files in directory /data/logs/type1 and only send files with name applog.**.log**

```
 type1 /data/logs/type1/applog.*.log
```


Bash style file globing is applied using the apache commons io package.
See http://commons.apache.org/io/apidocs/org/apache/commons/io/filefilter/WildcardFileFilter.html

Multiple directories can be added, to allow the agent to import different type of logs.



## /opt/streams-agent/conf/streams-agent.properties

The most important properties to note are:

  * agent.send.collector This tells to agent to which collector to send the file data to. Only one address is accepted because clustering should be done using load balancing. If a load balancer is used its address should go here.
  * java.library.path where the java native binding libraries for the compression used is stored. The compression used can be different from that used by the collector for writing.
  * agent.send.compression.codec The compression codec that the agent use to send data to the collector.


|**Name**|**Default Value** | **Description**|
|:-------|:-----------------|:---------------|
|agent.dir.poll.interval | 20000            | Interval in milliseconds in which the agent will look in the configured directories for new files or file updates |
|agent.status.cleanout.interval | 86400            | Time in milliseconds that the agent will look for old files in its tracking queue and remove entries |
|agent.status.history.limit | 15778463000      | Time in milliseconds that a file will live in the agent tracking queues. An entry will not be removed if the file still exists on disk. Default is 6 months retention |
|agent.send.compression.codec | `com.hadoop.compression.lzo.LzoCodec` | Compression codec used by agent to send data to the collector. Default will be changed to Gzip because of GPL licencing, but LZO is faster and the recommended codec.|
|java.library.path|/opt/streams-agent/lib/native/Linux-amd64-64/| Where the java native binding libraries for the compression used is stored.|
|agent.mon.port|8085              | The agent status and files being read can be seen at this port, via the agent rest service|
|_Deprecated from Version 0.2.0_ agent.send.thread.count | 1                | The number of threads to use to poll for files to send from the tracking queue. Each thread will take a file and start sending.|
|agent.send.collector | http://localhost:8220 | This tells to agent to which collector to send the file data to. Only one address is accepted because clustering should be done using load balancing. If a load balancer is used its address should go here. |
|agent.send.filestreamer.buffersize | 10485760         | The maximum amount of bytes the agent will send at a time, default is 1MB |
|agent.send.compressor.poolsize | 10               | Each file send thread will use a compressor resource. A pool is managed for these. This value will be automatically managed if not specified.|
|agent.send.clientconnection.timeout | 60000            | Timeout while waiting for the connection to be established|
|agent.send.clientconnection.sendtimeout |20000             |  Timeout for while waiting for the collector to respond|
|agent.status.history.limit.deletefiles | false            | The agent can be configured to delete the log files when its completed sending them and they have expired agent.status.history.limit. This option is dangerous and should be used with care.|
|file.date.extract.pattern| \\d{4,4}-\\d\\d-\\d\\d-\\d\\d | Regex used to extract the date pattern from the file name |
|file.date.format | yyyy-MM-dd-HH    | Used in DateFormat to parse the extracted file date|
|agent.zookeeper | zookeeper hosts  | The agent will use this zookeeper cluster to find collectors and communicate its own heartbeat|
|agent.heartbeat.frequency | 300000           | A heartbeat is sent every N milliseconds to the zookeeper cluster|
|file.late.diff| 2                | I file is considered late if its file date is N hours earlier than the current date. Only files in state READY, READING, and PARKED are considered|
|agent.version| "UNKOWN"         | This property is set by the startup scripts using `-Dagent.version="value" `|
|agent.status.update | 1000             | Frequency in milliseconds with which the agent status is updated with file information|

# Startup and Shutdown

## Using the init scripts

| Start | `/etc/init.d/streams-agent start` |
|:------|:----------------------------------|
| Stop  | `/etc/init.d/streams-agent stop`  |

## Using the streams.sh script

| Start | `/opt/streams-agent/bin/streams.sh -start agent` |
|:------|:-------------------------------------------------|
| Stop  | `/opt/streams-agent/bin/streams.sh -stop agent`  |

# Installation Directories
  * `/var/opt/streams-agent/db ` This is the agent internal storage
  * `/etc/init.d/ ` init startup shutdown scripts
  * `/opt/streams-agent/conf` Agent configuration directory
  * `/opt/streams-agent/logs` Agent log directory
  * `/opt/streams-agent` Agent installation directory

# Monitoring

The agent service can be monitored from its default status page at:
  * `http://<ip - dns address>:8085/agent/status `
To see the files that the agent is reading:
  * `http://<ip - dns address>:8085/files/list/READING `