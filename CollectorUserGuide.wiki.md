# Collector User Guide




# Overview

The collector will receive file data from agents and write to a local directory.
The collector currently only provides an interface for querying the collector status. To see how files and their collected states you need to query the coordination service.

Each collector provides two interfaces for monitoring:
  1. Command line unix style interface
  1. Rest Web Service interface


# Command line

The command line interface is accessed via the `/opt/streams-collector/bin/streams.sh` script:

Typing in -help or nothing prints the below help screen:
```

usage: streams.sh
 -collectorStatus
 -help
 -json              prints to json format
 -start <command>   e.g. collector will start the collector service
 -stop <command>    e.g. collector will stop the collect

```

## Collector Command List
|**Command**|**Options**|**Output**|
|:----------|:----------|:---------|
|`streams.sh -collectorStatus` |           | prints out the json format for the collector status e.g. {"status":"OK","msg":"Working","counterMap":"ConnectionsProcessedPerSecond":0,"ConnectionsPerSecond":0,"FileKiloBytesWrittenPerSecond":0,"ErrorsPerSecond":0,"KilobytesWrittenPerSecond":0,"KilobytesReceivedPerSecond":0}}|
| `streams.sh -start ` | `collector` | starts the collector instance, this is good for testing but its better practice to use the init scripts |
| `streams.sh -stop ` | `collector` | stops the collector instance, this is good for testing but its better practice to use the init scripts |


---


# Rest Interface

All rest communication is done using Json and standard Http Rest.

| **URL** | Description |
|:--------|:------------|
| ` http://<host>:8282/view/collector/status ` | Shows the collector status and metric counters|
| ` http://<host>:8282/view/config ` | Shows the collector configuration|
| ` http://<host>:8282/view/collectors/status ` | Shows all the collectors in the cluster and their heartbeat status|
| ` http://<host>:8282/view/agents/status ` | Shows all agents in the cluster and their heartbeat status|



