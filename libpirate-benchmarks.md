Throughput and latency benchmarks for various interprocess communication mechanisms.

The following implementations are measured:

* shmem - interprocess shared memory in userspace
* uio - userspace IO device. Kernel memory is mapped to userspace
* process-vm-device - character device copies memory directly from writer process to reader process without passing through kernelspace
* unix-pipe - Unix named pipe
* unix-socket - Unix domain socket
* tcp-socket - TCP/IP socket
* udp-socket - UDP socket

Sysctl settings are increased on the UDP socket benchmarks to ensure that no packets are dropped:
net.core.rmem_default, net.core.wmem_default, net.ipv4.udp_rmem_min, net.ipv4.udp_wmem_min.

## Throughput

[[/images/channel-throughput-plot.png|channel throughput graph]]

[[/images/channel-throughput-table.png|channel throughput table]]

## Latency

[[/images/channel-latency-plot.png|channel latency graph]]

[[/images/channel-latency-table.png|channel latency table]]
