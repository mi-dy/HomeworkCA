## 2.

```bash
sudo useradd test_user
sudo groupadd test_group
sudo usermod -aG test_group test_user
touch test_chmod.txt
chmod 750 test_chmod.txt
```

## 3.

```bash
ping -c 8 google.com
```

**Output:**

```text
PING google.com (2a00:1450:4025:800::8b) 56 data bytes
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=1 ttl=114 time=41.2 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=2 ttl=114 time=36.3 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=3 ttl=114 time=35.6 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=4 ttl=114 time=33.2 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=5 ttl=114 time=31.7 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=6 ttl=114 time=37.8 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=7 ttl=114 time=31.9 ms
64 bytes from zr-in-f139.1e100.net (2a00:1450:4025:800::8b): icmp_seq=8 ttl=114 time=34.7 ms

--- google.com ping statistics ---
8 packets transmitted, 8 received, 0% packet loss, time 7010ms
rtt min/avg/max/mdev = 31.713/35.298/41.181/2.991 ms
```

---

```bash
sudo traceroute -I -4 google.com
```

**Output:**

```text
traceroute to google.com (142.250.130.101), 30 hops max, 60 byte packets
 1  192.168.32.1 (192.168.32.1)  1.135 ms  1.177 ms *
 2  * * *
 3  * * *
 4  * * *
 5  * * *
 6  zq-in-f101.1e100.net (142.250.130.101)  39.685 ms  20.400 ms  20.614 ms
```

## 4.

The `netstat` output gives me insight into information about active Internet connections, shows their protocols, incoming data queue size, sent data queue size, local and foreign addresses, and current state.

It also provides information about domain sockets - their socket protocol, reference count, socket flags, type, state, inode number associated with the socket and filepath used to access the socket.

The ifconfig shows that i have 4 network interfaces: physical etherner, loopback, wireless network and docker virtual. It shows their IPv4 and IPv6 adressess, received and transmited data size.

## 5.

```bash
sudo service ssh start
ssh mindaugas@localhost.
ssh-keygen -t ed25519 -f ~/.ssh/ssh_server_test
ssh-copy-id -i ~/.ssh/ssh_server_test.pub mindaugas@localhost
exit
ssh -i /home/mindaugas/.ssh/ssh_server_test 'mindaugas@localhost'
```

## 6.


