#Kafka to Hadoop Import

# Introduction

Kafka-Collector reads logs from Kafka, allows ETL scripts to treat the logs, and then imports them into Hadoop much the same way as is done by the Streams Collector.


# Configuration


## Topics

This file tells the Kafka-Collector which topics to read from Kafka, how to process, partition and upload to Hadoop.

The file is `/opt/kafka-collector/conf/topics `

**Format**

topic:process script(clojure or js):timeout in millis,roll size ein bytes:compression codec:directory to save logs locally.


**Example**

Lets say we have:
topic = test, test2
script = myscript.clj
timeout=60000
roll size = 1073741824
codec = com.hadoop.compression.lzo.LzopCodec
local dir = /data/mylogs

Then the topics file will contain:

test:myscript.clj:60000:1073741824:com.hadoop.compression.lzo.LzopCodec:/data/mylogs


**Class**
The class that is used to configure the topics is:

[TopcisConfig.scala](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/TopicConfig.scala)

## Topic Scripts

Topic scripts can be written in Java Script or Clojure.

The script is passed in instance of the [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala) and should return an instance of [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala)

The [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala) has 4 main parameters

**message: array of bytes** topics: list of String
**valid : boolean** time stamp : long milliseconds as per Java's java.lang.System.currentTimeInMillis()

**message**

The message is the bytes of the actual message.

**topics**

The processing script must set the correct topic(s), if more than one topic is set the message will be written to a file for each topic (this file is date hour partitioned).

**valid**

If false the message is discarded

**time stamp**

The message timestamp. The date hour partition for the file and for hadoop is extracted from this timestamp (which is UTC).

