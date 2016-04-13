# Streams setup and installation

---

![](img/deployment.jpg)

---


# Overview

## Requirements

Streams is currently only supported no Unix/Linux systems.
Technically it could be run on Windows but a non native codec like GzipCodec is required to run.

  1. Java 1.6 - http://java.sun.com/javase/downloads/index.jsp
  1. Streams Collector
  1. Streams Agent
  1. Codec native libraries for Gzip,Bzip2, LZO - [Streams and Lzo Compression](StreamsAndLzoCompression.md)

# Installing Streams

The Streams framework is split into three logical modules.
  1. Zookeeper
  1. Collector
  1. Agent


## Deployment

## Zookeeper

The Collectors and Agents user Zookeeper to keep track of status and file pointers used for collecting data.

## Collector
The collector receives file log data from the agents and writes them in an coordinated way to the local storage. From the local storage logs are sent to the HDFS cluster.

Please follow the [Collector Setup and Installation Guide](CollectorSetupAndInstallationGuide.md)

## Agents
Each agent is installed directly on each machine where the application log data is produced. The agent will tail the logs produced and send them in compressed chunks to the collector.

Please follow the
Please follow the [Agent Setup and Installation Guide](AgentSetupAndinstallationGuide.md)


## Trouble Shooting

  * All rpms are built with the glibc version 2.4+ (i.e. 2.4, 2.5 ...) If your local box has a version older than 2.4 e.g. 2.3 of glibc there are three solutions:
    * Upgrade the glibc
    * Build the rpms from the source on a box with glibc 2.3
    * Request an rpm on this site as a Jira Issue and we will build one for you :).
    * Install the rpm using `--nodeps` and not use the LZO Codecs. Use GZip.
  * Java `UknownHostException` : This means that the `localhost` resolution does not work.
    * To solve you could put the ip address and local host name in the /etc/hosts, To test type in ` hostname ` then ping the host name with ` ping <hostname> `
    * Configure the box to do proper hostname resolution with dns.
