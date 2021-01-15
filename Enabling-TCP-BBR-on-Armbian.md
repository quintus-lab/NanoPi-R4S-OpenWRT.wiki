### This tutorial shows you how to enable TCP BBR on Ubuntu. TCP BBR is a TCP congestion control algorithm developed by Google.

1. Make sure the tcp_bbr module exists in that director
```
# ls /lib/modules/5.10.7-rockchip64/kernel/net/ipv4/tcp_bbr*
/lib/modules/5.10.7-rockchip64/kernel/net/ipv4/tcp_bbr.ko
```
2. Check TCP Congestion Control Algorithms on system. By default, Linux uses the Reno and CUBIC congestion control algorithm.
```
# sysctl net.ipv4.tcp_available_congestion_control
net.ipv4.tcp_available_congestion_control = reno cubic
sysctl net.ipv4.tcp_congestion_control
net.ipv4.tcp_congestion_control = cubic

```
3. Enable bbr effected even reboot system
```
# modprobe tcp_bbr
# echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
# echo "net.core.default_qdisc=fq" >> /etc/sysctl.d/12-tcp-bbr.conf
# echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.d/12-tcp-bbr.conf
# sysctl -p 
```
4. Check if bbr is enabled.
```
# sysctl net.ipv4.tcp_available_congestion_control
net.ipv4.tcp_available_congestion_control = reno cubic bbr
# sysctl net.ipv4.tcp_congestion_control
net.ipv4.tcp_congestion_control = bbr
# lsmod | grep bbr
tcp_bbr                24576  6
```