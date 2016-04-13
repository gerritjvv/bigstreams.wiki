# Agent Status


---



---



# Introduction

This document describes how the agent status is created in the streams agent code.

There are two status representations of the agent:
  1. `org.streams.agent.mon.status.impl.AgentStatusImpl `
  1. `org.streams.commons.group.GroupStatus `

# Representation

  1. `org.streams.agent.mon.status.impl.AgentStatusImpl `

The status is represented to the outside world as Json via the http call `http://<agentaddress>:8085/agent/status`
> This page is updated live and the internal code on the Agent instance sets the parameters to the agent class accordingly.

  1. `org.streams.commons.group.GroupStatus `
> > The status is written as GPB to the zookeeper instance. Normally to the folder ` /streams_groups/default/AGENTS/<agentaddress>:<agent port> `
> > To get the GPB value type in the `zkCli.sh` instance
> > ` get /streams_groups/default/AGENTS/<agentaddress>:<agent port> `


> To visually see this status go to the collector at:
> `http://<collector address>:8282/view/agents/status`


> The `GroupStatus` code is set by the heartbeat service, so is only updated on the heartbeat count.

# Extra fields

The `org.streams.commons.group.GroupStatus ` uses the interface `org.streams.commons.group.ExtrasBuilder` to allow code for agent of collector to add extra information.

> The agent uses the class `org.streams.agent.mon.status.impl.StatusExtrasBuilder` to add in the values:

All values are integers except for version which is a string.

  * ` lateFiles`
  * ` readyFiles`
  * ` parkedFiles`
  * ` doneFiles `
  * ` freeDiskSpaceKb `
  * ` version `

# Late Files

A late file is defined as a file with that has state READY, READING or PARKED that has a file date in the file name which is older than N hours.

The property that controls how old the file can be in hours is `file.late.diff`, the default value is 1 hour.

## Monitoring

We only use the late file count to know when files are being sent late continuously, and do not really care about the odd file that might just be a server writing data late. For this reason we do not analyse the files already sent. A file that is having problems being sent, and will arrive either late or never (because of collector or other problems), will have status READY, PARKED, or READING.

this value can be monitored by going to the collector screen   `http://<collector address>:8282/view/agents/status`. If the value is 1 or more it would indicate something is wrong and the administrator will need to investigate where the error may lie.


## Code

Late files are calculated by the class `org.streams.agent.mon.status.impl.LateFileCalculator`

Its primary method implementation is:

```
public int calulateLateFiles() {
		Collection<FileTrackingStatus> files = new ArrayList<FileTrackingStatus>(
				20);

		files.addAll(fileTrackerMemory.getFiles(STATUS.READY));
		files.addAll(fileTrackerMemory.getFiles(STATUS.READING));
		files.addAll(fileTrackerMemory.getFiles(STATUS.PARKED));

		int lateCount = 0;

		long millisInHours = (1000 * 60 * 60);

		Date date = null;
		long now = new Date().getTime();

		for (FileTrackingStatus file : files) {
			date = file.getFileDate();

			if (date == null)
				continue;

			long diff = (now - date.getTime()) / millisInHours;

			if (diff >= diffInHours) {
				lateCount++;
			}

		}

		return lateCount;
	}
```



