# LAB 10: Troubleshooting static routes

PC1 and PC2 couldn't ping each other, and each of the three routers had one mistake.

On R1 the route to 192.168.3.0/24 pointed to 192.168.12.3, which doesn't exist. The right next hop is 192.168.12.2. On R2 the route to the same network was going out G0/0, back to R1, and it should go to 192.168.13.3. On R3, G0/0 had the address 192.168.23.3 instead of 192.168.13.3. Because of that, its static route was in the config but didn't show in show ip route.

After fixing all three, ping works in both directions.

![Topology](LAB10.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 11).
