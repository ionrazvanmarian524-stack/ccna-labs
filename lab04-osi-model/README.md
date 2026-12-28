# LAB 4: OSI model

Looking at DHCP, ARP and ping traffic in Simulation Mode to see which OSI layers each device uses. The LAN is 192.168.1.0/24 and SRV1 (192.168.1.100) is the DHCP server.

After ipconfig /release and ipconfig /renew, PC1 went from 192.168.1.10 to 192.168.1.11. The server opens the DHCP message up to layer 7. The switch only looks at layers 1 and 2, because it doesn't care about the IP packet inside. ARP stays at layer 2, and ping uses layer 3 without any port numbers.

Before giving the new address, SRV1 sent an ARP request and a ping to check if anyone was already using it.

![Topology](LAB4.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 3).
