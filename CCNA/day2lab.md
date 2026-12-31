# Day 02 Lab: Interfaces and Cabling (Connecting Devices)

## Lab Topology Screenshot
![Day 02 Packet Tracer Topology](images_lab/day2.png)

## Overview
Connected a multi-site network topology in Cisco Packet Tracer by selecting the appropriate copper and fiber-optic cables based on device pinout groups (Transmit/Receive) and physical link distances, assuming Auto MDI-X is disabled.

## Cabling Breakdown
* *Copper Straight-Through (Different Pinout Groups, $\le$ 100m):*
  * *Routers $\leftrightarrow$ Switches:* R2–SW1, R2–SW2, R4–SW5, R4–SW6
  * *Switches $\leftrightarrow$ End Devices:* SW3–PC1, SW4–PC2, SW7–PC3, SW8–SRV1
* *Copper Cross-Over (Same Pinout Group, $\le$ 100m):*
  * *Router $\leftrightarrow$ Router:* R1–R2 (50m)
  * *Switch $\leftrightarrow$ Switch:* SW1–SW2, SW1–SW3, SW2–SW4, SW5–SW6, SW5–SW7, SW6–SW8
* *Fiber-Optic Links (> 100m Distance):*
  * *R1–R3 (3 km):* Requires *Single-Mode Fiber* (1000BASE-LX / 10GBASE-LR) in production due to the 3 km distance. (Note: Connected using Multimode Fiber in Packet Tracer because the pre-installed router modules in the .pkt file only accept multimode transceivers).
  * *R3–R4 (250 m):* Uses *Multimode Fiber* (1000BASE-SX / 10GBASE-SR), which supports distances beyond copper's 100m limit at lower cost than single-mode.

## Key Skills Practiced
* Applying RJ45 Tx/Rx pinout rules (Pins 1 & 2 vs. Pins 3 & 6) for straight-through and crossover UTP cabling.
* Selecting copper vs. fiber-optic media based on Ethernet distance limits (100m UTP ceiling) and Single-Mode vs. Multimode standards.