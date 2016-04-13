# Streams and data integrity



# Introduction

Streams aims to provide the same guarantees for data transfer similar to tools like rsync.

Although the requirements and problem areas are different for continuous big data collection, there are some expectations that are the same.

Apart from the data expectations streams operate under the following assumptions:
  * Its not acceptable to corrupt data
  * Its not acceptable to miss records. Any record written even if its one out of a billion must and will always be transfered exactly as it was written.
  * Its not acceptable to duplicate records. If one and exactly one entry/record was written, exactly one and only one record will be transfered.

## Data integrity Expectations

  * No data duplication. One record written must be collected and reach its end point as only one record.
  * No data corruption or half written records.


### File Pointers

All data transfer systems keep some form of file offset or pointer that indicates which bytes should be sent on the next transfer. Streams uses an in-process instance of HSQLDB to store these pointers as apposed to a plain files, this guarantees that file pointers do not become corrupt during the transfer, and are persisted and recoverable even if the program instance fails or crashes.


### No data duplication

Preventing data duplication when collecting and merging big data is not always as trivial as it may first seem. Duplication can happen on various levels and especially when program or machine failure happens.

Streams strives to guarantee no data duplication in case of:
  * agent failures or bugs
  * collector failures or bugs
  * network failures
  * machine failures

## Case studies

### Case: Agent Failure on Collector ACK

**Problem**
> The agent writes data to the collector. The collector writes to a local file, and sends back a ACK, but the agent just after receiving ACK crashes and fails to update its local file pointer. The collector will not see this failure. The agent when restarted will start sending records from its last known file pointer, thus sending as many duplicate records as is its buffer size.

**Solution**
> The coordination service keeps track of all agent file appointers that have been successfully written to the collector as a replicated backup. The collector reports on the pointer as soon as it has successfully written data. If an agent's file pointer becomes out of sync with the coordination service file pointer the agent will automatically resync itself when it tries to send duplicate data to the collector and the collector will not write this duplicate data.

> You might ask what happens if the coordination service's file pointers are out of sync? If a collector cannot update its file pointer to the coordination service, the collector will rollback all data that was written from that agent, up to the last successful write.



### Case: Two Agents running on the same box by error

**Problem**
> This can happen very easily and is extremely difficult to prevent two instances from being launched by a user. Sure we can add checks in init scripts (and do) and even to the start script, but if the PID file gets lost or the process is not seen by the current user it might be possible to have two instances running. Two instances would mean that two agents are sending a log file without the one knowing about the other. Data duplication in this case is unbounded.

**Solution**
> The coordination service keeps track of the file pointers, and the collector will always ensure via a distributed lock on the coordination service that any agent can only send one message for one log type and file name at any one time.
> That is: (Same Machine) A sends block\_0-100 from file\_1.log, and another instance B sends block\_0-100 from file\_1.log at the same time. The distributed lock will ensure that lets say A gets the lock first B will wait until A has written. When B gets the lock the coordination service will already have the file pointer for block\_0-100 and send an OutOfSyncError to agent B, thus preventing duplicate data from being written.


## Case: One agent send is submitted to more than one collector

**Problem**
> When running multiple collectors at a time and having agents load balance across these, either by the agent doing the load balancing or having a proper load balancer, we can never 100% guarantee that a single agent send will not land at two or more collectors by error. If the collectors had no way of interacting or coordinating they will write the data and thus creating duplicate entries.

**Solution**
> The coordination service provides a lock service that acts as a distributed lock across all collectors. Only one collector will be allowed to hold a lock for any agent, log type, file name combination at any one time. If collectors A and B both receive block\_0-100 from agent X, then lets say collector A gets the lock first, collector B will wait until A has released the lock. Once B gets the lock it gets the last file pointer from the coordination service, and see that the block\_0-100 has already been written by another collector and will send a OutOfSyncError to the agent. The agent will automatically resync its pointer and start sending the next correct block.


# Word on Performance

Streams use non blocking algorithms in all its code and avoids using synchronized. This allows multiple concurrent processes to work in parallel without blocking or waiting when there is no need to do so.

Using non blocking algorithms makes streams extremely fast and efficient, but still allows it to meet the data integrity requirements.

