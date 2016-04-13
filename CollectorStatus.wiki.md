# Collector Status


---



---



# Introduction

This document describes how the collector status is created in the streams collector code.

There are two status representations of the collector:
  1. `org.streams.collector.mon.impl.CollectorStatusImpl  `
  1. `org.streams.commons.group.GroupStatus `

# Representation

  1. `org.streams.collector.mon.impl.CollectorStatusImpl `

The status is represented to the outside world as Json via the http call `http://<collector address>:8282/collector/status`
> This page is updated live and the internal code on the Collector instance sets the parameters to the agent class accordingly.

  1. `org.streams.commons.group.GroupStatus `
> > The status is written as GPB to the zookeeper instance. Normally to the folder ` /streams_groups/default/COLLECTORS/<collectoraddress>:<collector port> `
> > To get the GPB value type in the `zkCli.sh` instance
> > ` get /streams_groups/default/AGENTS/<collectoraddress>:<collector port> `


> To visually see this status go to the collector at:
> `http://<collector address>:8282/view/collectors/status`


> The `GroupStatus` code is set by the heartbeat service, so is only updated on the heartbeat count.

# Extra fields

The `org.streams.commons.group.GroupStatus ` uses the interface `org.streams.commons.group.ExtrasBuilder` to allow code for agent of collector to add extra information.

> The agent uses the class `org.streams.collector.mon.impl.StatusExtrasBuilder` to add in the values:

All values are integers except for version which is a string.

  * ` connectionsReceived` connections received per second
  * ` connectionsProcessed`  connections processed per second
  * ` errors` errors per second
  * ` freeDiskSpaceKb ` for directory specified by writer.basedir
  * ` version `


## Monitoring

` curl -i -H "Accept: application/json" http://[address]:8282/view/collector/status`


## Code



