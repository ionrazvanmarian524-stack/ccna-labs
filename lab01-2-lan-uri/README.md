# LAB 1: 2 LANs and one router

I configured 2 networks connected by a router.

- LAN1: 192.168.10.0/24, gateway 192.168.10.1
- LAN2: 192.168.20.0/24, gateway 192.168.20.1

## Test

Ping between the 2 PCs works, TTL (Time To Live) = 127.
It starts at 128 and the router between them lowers it by 1.

## Topology

! [Topology](LAB1.png)