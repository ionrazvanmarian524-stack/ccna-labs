# LAB 5: Basic device security

Hostnames and enable passwords on a router and a switch. The passwords CCNA and Cisco come from the lab and are only for practice.

With enable password, the password can be read directly in the running config. After service password-encryption it shows up as type 7. Then enable secret was added, which is stored as an MD5 hash (type 5).

When both are set, the router and the switch accept only the secret. CCNA is rejected and Cisco works. The configuration is saved on both devices.

![Topology](LAB5.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 4).
