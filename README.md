Enterprise High Availability & Dynamic Routing Lab (EIGRP + HSRP)

  

📌 Project Overview

This repository documents the design, configuration, and verification of a physical three-router enterprise network lab deployed on real Cisco hardware rack equipment. The architecture integrates EIGRP (Enhanced Interior Gateway Routing Protocol) for fast-converging dynamic routing and HSRP (Hot Standby Router Protocol) for First-Hop Redundancy (FHRP), ensuring seamless default-gateway failover for LAN end hosts.

🏗️ Network Topology & Architecture

The topology consists of three interconnected routers (R1, R2, and R3) arranged in a triangular core/distribution mesh with loopback interfaces simulating upstream/core networks and a shared LAN segment (192.168.20.0/24) protected by HSRP.

                  [ R1 (Loopback1: 1.1.1.1/32) ]
                     /                      \
       192.168.12.0/24                      192.168.13.0/24
      (Gi1/0/1 - Gi6/0/1)                  (Gi1/0/3 - Gi5/0/1)
                   /                          \
     [ R2 (Lo1: 2.2.2.2/32) ] -------- [ R3 (Lo1: 3.3.3.3/32) ]
               |          192.168.23.0/24          |
           Gi6/0/7       (Gi6/0/11 - Gi5/0/7)   Gi5/0/11
       (.20.10 / Pri 50)                    (.20.20 / Pri 100)
               \                                   /
                +---- [ HSRP VIP: 192.168.20.1 ] -+
                                 |
                        [ LAN Segment / PC ]
                         (192.168.20.0/24)

📋 IP Addressing & Interface Table

Device

Interface

IP Address / Mask

Role / Description

R1

Loopback1

1.1.1.1 /32

Simulated Core / Upstream Network

R1

GigabitEthernet1/0/1

192.168.12.1 /24

Point-to-Point Link to R2

R1

GigabitEthernet1/0/3

192.168.13.1 /24

Point-to-Point Link to R3

R2

Loopback1

2.2.2.2 /32

Simulated Core / Upstream Network

R2

GigabitEthernet6/0/1

192.168.12.2 /24

Point-to-Point Link to R1

R2

GigabitEthernet6/0/11

192.168.23.2 /24

Point-to-Point Link to R3

R2

GigabitEthernet6/0/7

192.168.20.10 /24

HSRP Group 10 Gateway Interface (Standby)

R3

Loopback1

3.3.3.3 /32

Simulated Core / Upstream Network

R3

GigabitEthernet5/0/1

192.168.13.3 /24

Point-to-Point Link to R1

R3

GigabitEthernet5/0/7

192.168.23.3 /24

Point-to-Point Link to R2

R3

GigabitEthernet5/0/11

192.168.20.20 /24

HSRP Group 10 Gateway Interface (Active)

Virtual IP

HSRP Group 10

192.168.20.1 /24

Shared Default Gateway for LAN Hosts

⚙️ Key Protocol Configurations

1. Dynamic Routing — EIGRP (AS 100)

Configured EIGRP Autonomous System 100 across R1, R2, and R3 with no auto-summary.

Advertised all transit links (192.168.12.0/24, 192.168.13.0/24, 192.168.23.0/24), the HSRP LAN subnet (192.168.20.0/24), and router Loopback interfaces (1.1.1.1, 2.2.2.2, 3.3.3.3).

Achieved Equal-Cost Multi-Path (ECMP) load balancing across redundant core links (e.g., R1 reaching 192.168.20.0/24 via both 192.168.12.2 and 192.168.13.3 with metric 28416).

! Example EIGRP Configuration (R2)
router eigrp 100
 network 2.2.2.2 0.0.0.0
 network 192.168.12.0 0.0.0.255
 network 192.168.20.0 0.0.0.255
 network 192.168.23.0 0.0.0.255
 no auto-summary

2. First-Hop Redundancy — HSRP (Group 10)

Configured HSRP Group 10 with Virtual IP 192.168.20.1 on the LAN-facing interfaces of R2 (Gi6/0/7) and R3 (Gi5/0/11).

Tuned HSRP priorities (100 on R3 vs. 50 on R2) to control active gateway election and verify seamless failover during link/node failure testing.

! R3 LAN Interface (Primary / Higher Priority)
interface GigabitEthernet5/0/11
 ip address 192.168.20.20 255.255.255.0
 standby 10 ip 192.168.20.1
 standby 10 priority 100
 standby 10 preempt

! R2 LAN Interface (Secondary / Lower Priority)
interface GigabitEthernet6/0/7
 ip address 192.168.20.10 255.255.255.0
 standby 10 ip 192.168.20.1
 standby 10 priority 50

✅ Verification & Testing Results

Verification Check

Command Used

Observed Result

EIGRP Adjacencies

show ip eigrp neighbors

R2 formed full adjacencies with R1 (192.168.12.1), R3 (192.168.23.3), and 192.168.20.20 with 0 Q-Count.

Routing Table & ECMP

show ip route

All remote loopbacks (1.1.1.1, 2.2.2.2, 3.3.3.3) learned with Administrative Distance 90; ECMP active across redundant paths.

HSRP Gateway Status

show running-config | section standby

Virtual IP 192.168.20.1 active on Group 10; priority failover validated between R3 (100) and R2 (50).

End-to-End Host Ping

ping 1.1.1.1 & ping 2.2.2.2 (Windows CMD)

End-user PC reached 1.1.1.1 (TTL=252/253, 1ms) and 2.2.2.2 (TTL=254, 1ms, 0% loss) via HSRP VIP 192.168.20.1.

📸 Lab Evidence & Screenshots

images/rack-setup.jpeg — Physical Cisco rack hardware and console/client workstation setup.

images/r1-routing-trace.png — R1 EIGRP routing table (show ip route) and traceroute to 192.168.20.20.

images/r2-eigrp-hsrp.png — R2 EIGRP neighbor table (show ip eigrp neighbors) and HSRP priority configuration.

images/r3-routing-hsrp.png — R3 EIGRP routing table, loopback pings, and HSRP standby configuration.

images/pc-ping-verification.png — Windows client ICMP reachability verification to 1.1.1.1 and 2.2.2.2.

📂 Suggested Repository Structure

├── README.md
├── configs/
│   ├── R1-running-config.txt
│   ├── R2-running-config.txt
│   └── R3-running-config.txt
└── images/
    ├── EIGRP AND HSRP configuration.jpeg
    ├── r1-routing-trace.png
    ├── r2-eigrp-hsrp.png
    ├── r3-routing-hsrp.png
    └── pc-ping-verification.png

👤 Author

Alla Pavan Durga PrasadEntry-Level Network Engineer | B.Tech CSE (AIML)LinkedIn • GitHub
