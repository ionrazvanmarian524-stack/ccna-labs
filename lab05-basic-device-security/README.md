# LAB 5: Basic device security

Hostnames and enable passwords on a router (R1) and a switch (SW1).

- `enable password CCNA`: shown in clear text in the running config
- `service password-encryption`: the same password is shown as type 7
- `enable secret Cisco`: stored as an MD5 hash, type 5

The passwords are the ones given in the lab, only for practice.

## Test

With both passwords configured, `enable` rejects CCNA and accepts Cisco. The enable secret is used instead of the enable password.
The configuration is saved with `write memory` on both devices.

## Topology

![Topology](LAB5.png)

Lab from Jeremy's IT Lab, CCNA 200-301 course (Day 4).
