#Common Errors

# Too Many Open Files

Try the following:

```
 echo "5" > /proc/sys/net/ipv4/tcp_fin_timeout
```

Experiment with
```

 ulimit -n 999999
 vi /etc/sysctl.conf

# Maximum TCP Receive Window
net.core.rmem_max = 33554432

# Maximum TCP Send Window
net.core.wmem_max = 33554432

# others
net.ipv4.tcp_rmem = 4096 16384 33554432
net.ipv4.tcp_wmem = 4096 16384 33554432

# this gives the kernel more memory for tcp which you need with many (100k+) open socket connections
net.ipv4.tcp_mem = 786432 1048576 26777216
net.ipv4.tcp_max_tw_buckets = 360000
net.core.netdev_max_backlog = 2500
vm.min_free_kbytes = 65536
vm.swappiness = 0
net.ipv4.ip_local_port_range = 1024 65535
net.core.somaxconn = 65535
fs.file-max = 999999



and reload the sysctl.conf using "/sbin/sysctl -p /etc/sysctl.conf


```