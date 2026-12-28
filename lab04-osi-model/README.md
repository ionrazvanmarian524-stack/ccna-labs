# LAB 4: OSI model

Looking at real traffic in Packet Tracer's Simulation Mode, to see which OSI layers each device uses.

- LAN: 192.168.1.0/24, gateway 192.168.1.1, DHCP server SRV1 (192.168.1.100)
- R1-R2: 10.0.0.0/24

`ipconfig /release` and `ipconfig /renew` on PC1 generate DHCP traffic.

| Traffic | Layers seen |
|---------|-------------|
| DHCP on SRV1 | 7 (DHCP), 4 (UDP 68 to 67), 3 (0.0.0.0 to 255.255.255.255), 2 (Ethernet broadcast), 1 |
| DHCP on SW2 | only 2 and 1, the switch does not look at the IP packet |
| ARP on SW1 | 2 and 1 |
| ICMP on SRV1 | 3 (no layer 4 port), then 2 and 1 |

## Test

PC1 had 192.168.1.10. After release it had 0.0.0.0, and after renew it received 192.168.1.11 with gateway 192.168.1.1.
Before giving the address, SRV1 sent an ARP request and a ping for 192.168.1.11.

## Topology

![Topology](LAB4.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 3).
