# LAB 2: Introduction to Packet Tracer

A network diagram with two branches connected through the Internet, built from the drawing in the Day 1 video.

| Location | Devices |
| --- | --- |
| New York Branch | PC1, PC2, SW1 (2960), R1 (2911), FW1 (ASA 5505) |
| Tokyo Branch | SRV1, SRV2, SW2 (2960), R2 (2911), FW2 (ASA 5505) |
| Outside | The Internet (cloud), Attacker (laptop) |

## Connections

- PC1 and PC2 > SW1 > R1 > FW1 > The Internet
- The Internet > R2 > FW2 > SW2 > SRV1 and SRV2
- Attacker > The Internet

All cables use the "Automatically Choose Connection Type" option.
The lab is only about the diagram, so the devices have no IP addresses or configuration.

## Test

The links from the PCs, the servers and FW2 to their switches come up (green), and so do the links from FW1 and from the Attacker to the cloud.
The links to R1 and R2 stay red, because router interfaces are shut down by default.

## Topology

![Topology](LAB2.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 1).
