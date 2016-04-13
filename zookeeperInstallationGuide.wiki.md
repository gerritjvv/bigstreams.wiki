# Zookeeper instalation guide


---



---



# Overview

Zookeeper is used to coordinate work between a cluster of collectors. The collectors via zookeeper guarantee the data integrity via zookeeper.

# Requirements

  * Java 1.6

# Download and install
  1. Download the zookeeper rpm or tar.gz from the web site [Releases ]
  1. type rpm -i "rpm name" or use yum install
  1. The zookeeper service is installed in /opt/zookeeper
  1. init.d startup scripts are provided in /etc/init.d/zookeeper

# Configuration

Zookeeper is configured by `/opt/zookeper/conf/zoo.cfg`

Example:
Configure 3 zookeeper servers:

Typical configuration

  1. n each server insert the file /var/zookeeper/data/myid with context `1` for `server1`, `2` for server2 and `3` for `server3`
  1. dd the server configuration to `/opt/zookeeper/conf/zoo.cfg` as below
  1. tart up zookeeper

```

# The number of milliseconds of each tick
tickTime=2000
# The number of ticks that the initial 
# synchronization phase can take
initLimit=10
# The number of ticks that can pass between 
# sending a request and getting an acknowledgement
syncLimit=5
# the directory where the snapshot is stored.
dataDir=/var/zookeeper/data
dataLogDir=/var/zookeeper/datalog

# the port at which the clients will connecti
clientPort=2181

server.1=server1-address:2888:3888
server.2=server2-address:2888:3888
server.3=server3-address:2888:3888

```

# Startup and Shutdown

## Using the init scripts

| Start | `/etc/init.d/zookeeper start` |
|:------|:------------------------------|
| Stop  | `/etc/init.d/zookeeper stop`  |