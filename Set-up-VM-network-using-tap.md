The (VM) testing network environment overview:
<!--This guide describes how to set up a testing network environment for HeterSec using qemu virtual machines.-->
```
--------------     --------------
|   Node 0   |     |   Node 1   |
|            |     |            |
| linux-x86  |     | linux-arm  |
|  10.2.0.4  |     |  10.2.1.4  |
--------------     --------------
|  qemu-x86  |     |  qemu-arm  |
---------------------------------
| tap0:10.2.0.1   tap1:10.2.1.1 |
|                               |   ---------------
|    host (x86, ip forward)     |   |   Gateway   |
|  <Your NIC> e.g.,192.168.1.6  |---| 192.168.1.1 |--- Internet
---------------------------------   ---------------
```

Use the [init_tap_network.sh](https://github.com/ssrg-vt/HeterSec/blob/master/scripts/init_tap_network.sh) script to set up the `tap0`/`tap1` interfaces and enable IP forwarding on the host machine (`eth0` is your ethernet NIC name):
```
$ ./init_tap_network.sh eth0
```
<!--
Use the following script to create `tap0` and `tap1` interfaces and set up the iptable rules (replace `wlp59s0` in the iptables rule with your laptop's NIC name):
```
sudo ip tuntap add mode tap tap0
sudo ip addr add 10.2.0.1/24 dev tap0
sudo ip link set tap0 up

sudo ip tuntap add mode tap tap1
sudo ip addr add 10.2.1.1/24 dev tap1
sudo ip link set tap1 up

sudo iptables -t nat -A POSTROUTING -o wlp59s0 -j MASQUERADE
sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```
-->
