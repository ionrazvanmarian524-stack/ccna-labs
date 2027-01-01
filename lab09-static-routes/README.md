# LAB 9: Static routes

Two LANs, 192.168.1.0/24 and 192.168.3.0/24, connected through three routers with static routes. R1 needs a route only to the second LAN and R3 only to the first one. R2 is in the middle and needs both.

PC1 can ping PC2, but the first packets are lost while ARP finds the MAC addresses on each link. Tracert shows the whole path: 192.168.1.254, 192.168.12.2, 192.168.13.3 and then PC2 at 192.168.3.1.

![Topology](LAB9.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 11).
