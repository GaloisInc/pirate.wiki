Throughput and latency benchmarks for various interprocess communication mechanisms.

The following implementations are measured:
* shmem - interprocess shared memory in userspace
* uio - userspace IO device. Kernel memory is mapped to userspace
* process-vm-device - character device copies memory directly from writer process to reader process without passing through kernelspace
* unix-socket - Unix domain socket
* unix-pipe - Unix named pipe
* fuse-unix-pipe - character device running in userspace using the FUSE library. Underlying implementation is a Unix named pipe.

## Throughput

[[/images/channel-throughput-plot.png|channel throughput graph]]

[[/images/channel-throughput-table.png|channel throughput table]]

## Latency

[[/images/channel-latency-plot.png|channel latency graph]]

[[/images/channel-latency-table.png|channel latency table]]