#Kafka to Hadoop Import

# Introduction

Kafka-Collector reads logs from Kafka, allows ETL scripts to treat the logs, and then imports them into Hadoop much the same way as is done by the Streams Collector.

# Installation

  * Download the most recent copy of the Kafka Collector from https://code.google.com/p/bigstreams/downloads/list

  * Note that the rpm is provided, to create a deb package use alien.
  * Install the package
  * The package installs to `/opt/kafka-collector`

# Kafka and Zookeeper Version

The rpm/deb comes prepackaged with jars for kafka, but if you have a newer or older version of kafka, replace these jars with that of your kafka broker's version.

The same goes for the zookeeper client.


# Configuration

There are 2 main configuration files:

  * /opt/kafka-collector/conf/topics

  * /opt/kafka-collector/conf/kafka.properties

## Topics

This file tells the Kafka-Collector which topics to read from Kafka, how to process, partition and upload to Hadoop.

The file is `/opt/kafka-collector/conf/topics `

**Format**

topic:process script(clojure or js):timeout in millis,roll size ein bytes:compression codec:directory to save logs locally.


**Example**

Lets say we have:

  * topic = test, test2
  * script = /opt/kafka-collector/conf/myscript.clj
  * timeout=60000
  * roll size = 1073741824
  * codec = com.hadoop.compression.lzo.LzopCodec
  * local dir = /data/mylogs

Then the topics file will contain:

test:/opt/kafka-collector/conf/myscript.clj:60000:1073741824:com.hadoop.compression.lzo.LzopCodec:/data/mylogs


**Class**

The class that is used to configure the topics is:

[TopcisConfig.scala](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/TopicConfig.scala)

## Topic Scripts

Topic scripts can be written in Java Script or Clojure.

The script is passed in instance of the [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala) and should return an instance of [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala)

The [MessageMetaData](https://code.google.com/p/bigstreams/source/browse/trunk/streams-log/src/main/scala/org/streams/streamslog/log/file/MessageMetaDataParser.scala) has 4 main parameters

  * message: array of bytes
  * topics: list of String
  * valid : boolean
  * time stamp : long milliseconds as per Java's java.lang.System.currentTimeInMillis()

**message**

The message is the bytes of the actual message.

**topics**

The processing script must set the correct topic(s), if more than one topic is set the message will be written to a file for each topic (this file is date hour partitioned).

**valid**

If false the message is discarded

**time stamp**

The message timestamp. The date hour partition for the file and for hadoop is extracted from this timestamp (which is UTC).


**Example**

This script reads a protobuf message, gets the timestamp from the message and returns a MessageMetaData instance.

```
(import '(org.streams.streamslog.log.file MessageMetaData MessageMetaDataParser))
(import '(mydata.proto.model MessageProto$Message))
(defn parse [topic, msg]
  (let [msgObj (.build (.mergeFrom (MessageProto$Message/newBuilder) msg) )
        cr (System/currentTimeMillis)
        msgTs  (.getTimestamp msgObj)
        ts (if (> msgTs cr) cr msgTs)
       ]
   (MessageMetaData. msg (into-array String [topic]) true, ts)
  )
)

```

## Kafka Properties

This file contains the normal Kafka Client configuration properties.

For more information see:

[http://kafka.apache.org/08/configuration.html

### Specific to Kafka-collector

| httpPort | http port for monitoring default 7001 |
|:---------|:--------------------------------------|


## Monitoring

Monitoring is done using the http://metrics.codahale.com/ library.

Health checks include zk connection errors.

` http://localhost:7001/metrics/health `

Metrics for how many messages per second read from kafka using a meter, and how many bytes read using a histogram.

` http://localhost:7001/metrics/metrics `

` http://localhost:7001/metrics/ping `