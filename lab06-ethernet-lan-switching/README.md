# LAB 6: Ethernet LAN switching

How two switches learn MAC addresses, starting with empty tables. The network is 192.168.1.0/24 and PC1 to PC4 have the addresses .1 to .4.

When PC1 pings PC3 for the first time, it sends an ARP request as a broadcast, so all the PCs receive it. Only PC3 answers, straight to PC1, and after that the ping goes only between the two of them.

After pinging everyone from PC1, SW1 knew all four PCs, but SW2 was missing PC2. That's because PC2 only talked to PC1, and both are on SW1. The tables were emptied at the end with clear mac address-table dynamic.

![Topology](LAB6.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 6).
