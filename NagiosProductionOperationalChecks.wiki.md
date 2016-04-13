# Nagios Production Operational Checks




## Introduction

This document describes the aspects of the streams deployment to monitor in a production environment. These checks to not have to be in nagios but nagios is preferred.

## Done File Checks

This script can be used to check for files send from agents and is the most secure way of checking if an agent is sending or not. If done files are not appearing the agent is not sending.

This script also works with tracing in nagios.

```

 check_streams_logs.sh
#!/bin/bash
# Check how many streams files have been send in previous hour
 
LOG_FILE="/opt/streams-agent/logs/streams-agent.log"
OK_STRING="FILE SEND DONE"
WARN_THRESHOLD=$1
CRIT_THRESHOLD=$2
 
if [ "$WARN_THRESHOLD" = "" -o "$CRIT_THRESHOLD" = "" ]; then
    echo "Usage: $0 warning critical"
    exit
fi
 
#check if successfully run in the previous hours
NUM_OK=`cat $LOG_FILE | grep "$OK_STRING" | grep $(date --date='1 hour ago' +"%Y-%m-%d/%H") | wc -l`
 
if [ $NUM_OK -le $CRIT_THRESHOLD ]; then
    echo "CRITICAL - $NUM_OK files (<$CRIT_THRESHOLD) in previous hour|DONE=$NUM_OK"
    exit 2
elif [ $NUM_OK -le $WARN_THRESHOLD ]; then
    echo "WARNING - $NUM_OK files (<$WARN_THRESHOLD) in previous hour|DONE=$NUM_OK"
    exit 1
else
    echo "OK - $NUM_OK files in previous hour|DONE=$NUM_OK"
    exit 0
fi


```

Usage: ./check\_streams\_logs.sh 5 0

> 0 for critical.

Contributed by Andrew van Dyk (Thanks).



## Collector Service Checks

Monitoring port:
` collector.mon.port=8282 `

| **Check** | **Path/URL** | **Description** |
|:----------|:-------------|:----------------|
| Service Up | ` http://<collector-service-addess>:8282/view/collector/status ` | If it responds the collector service is up |
| Service is running | See above    | Scrape for or parse the JSON output for status:"OK". Example output is : ` { status: "OK" msg: "running" } ` |
| Single instance running | check process tree | Only a single instance should be running on the same box |
| Memory checks | pmap or other | This process uses native memory apart from the java heap size. In case of any defect with any part of the system its important to check the amount of native memory used by this process. and easy way to do this is: ` pmap -x <pid> | grep anon | awk '{ SUM += $2 } END { print SUM }' ` This will give the total native anon memory used by this process. |
| Disk space | ` writer.basedir=/data/streams-collector/logs ` | Check that this directory's mount does not run out of space. |
| Cron job running | Last modified time on ` /opt/streams-collector/logs/logToHdfsSync.log ` | Check that the last time this file was modified is not older than an hour, this means that the cron job that loads the data into hdfs is not running. Please note in the next release there will be a proper java deamon|


## Agent Service Checks

Monitoring port:
` agent.mon.port=8085 `

| **Check** | **Path/URL** | **Description** |
|:----------|:-------------|:----------------|
| Service Up | ` http://<agent-service-addess>:8085/agent/status ` | If it responds the collector service is up |
| Service is running | See above    | Scrape for or parse the JSON output for status:"OK". Example output is : ` { status: "OK" Working: "running" } ` |
| Single instance running | check process tree | Only a single instance should be running on the same box |
| Disk space | /var/opt/streams-agent/db | Check that this folder's total file size does not grow out of proportion normal values should never be bigger than a few gigs. |
| Memory checks | pmap or other | This process uses native memory apart from the java heap size. In case of any defect with any part of the system its important to check the amount of native memory used by this process. and easy way to do this is: ` pmap -x <pid> | grep anon | awk '{ SUM += $2 } END { print SUM }' ` This will give the total native anon memory used by this process. |