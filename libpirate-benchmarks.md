Throughput and latency benchmarks for various interprocess communication mechanisms.

The following implementations are measured:

* shmem - interprocess shared memory in userspace
* uio - userspace IO device. Kernel memory is mapped to userspace and used as shared memory
* process-vm-device - character device copies memory directly from writer process to reader process without passing through kernelspace
* unix-pipe - Unix named pipe
* unix-socket - Unix domain socket
* tcp-socket - TCP/IP socket
* udp-socket - UDP socket
* shmem-udp - UDP packets transmitted over interprocess shared memory. UDP and IP packets are constructed in userspace. UDP and IP checksums are computed. AVX2 vector instructions are used to compute checksum. Checksum implementation copied from the [Snabb](https://github.com/snabbco/snabb) project.

Sysctl settings are increased on the UDP socket benchmarks to ensure that no packets are dropped:

```
sudo sysctl -w net.core.wmem_default=268435456
sudo sysctl -w net.core.rmem_default=268435456
sudo sysctl -w net.core.wmem_max=268435456
sudo sysctl -w net.core.rmem_max=268435456
sudo sysctl -w net.ipv4.udp_rmem_min=268435456
sudo sysctl -w net.ipv4.udp_wmem_min=268435456
sudo sysctl -w fs.pipe-max-size=268435456
```

## Throughput

[[/images/channel-throughput-small-plot.png|channel throughput small graph]]

[[/images/channel-throughput-medium-plot.png|channel throughput medium graph]]

[[/images/channel-throughput-large-plot.png|channel throughput large graph]]

[[/images/channel-throughput-table.png|channel throughput table]]

### Vector reads and writes

Throughput benchmarks for vectorized reads and writes (`readv`/`writev`).
unix-pipe, unix-socket, and tcp-socket are stream-based transports.
Vector reads and writes are unnecessary for stream-based transports.
They are shown for comparison purposes only. The socket equivalent
of `readv`/`writev` is `recvmmsg`/`sendmmsg`. UDP sockets are a
datagram-based transport. UDP has no improvement for small packet sizes
(< 512 bytes) and a relatively small (~20%) improvement for large packet
sizes. Similar findings have been [reported](http://vger.kernel.org/lpc_net2018_talks/willemdebruijn-lpc2018-udpgso-paper-DRAFT-1.pdf) [elsewhere](https://netdevconf.info/2.1/slides/apr6/varadhan-rdbms-perf.pdf).

[[/images/channel-throughput-readv-table.png|channel vector throughput table]]

## Latency

[[/images/channel-latency-small-plot.png|channel latency small graph]]

[[/images/channel-latency-medium-plot.png|channel latency medium graph]]

[[/images/channel-latency-table.png|channel latency table]]
