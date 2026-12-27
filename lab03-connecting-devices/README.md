# LAB 3: Connecting devices

Choosing the right cable for each connection, with Auto MDI-X considered disabled.

| Connection | Cable | Why |
|------------|-------|-----|
| R1-R2 (50 m) | copper crossover | same type of device, under 100 m |
| R1-R3 (3 km) | single-mode fiber | too far for copper and multimode |
| R3-R4 (250 m) | multimode fiber | too far for copper, multimode is enough |
| Router - switch | copper straight-through | different types of devices |
| Switch - switch | copper crossover | same type of device |
| Switch - PC / server | copper straight-through | different types of devices |

The fiber ports on these routers accept only the multimode cable in Packet Tracer 9, so R1-R3 is drawn with multimode there. In a real network it would be single-mode.

## Test

All switch, PC and server links come up (green).
The router links stay red, because router interfaces are shut down by default and this lab is only about cabling.

## Topology

![Topology](LAB3.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 2).
