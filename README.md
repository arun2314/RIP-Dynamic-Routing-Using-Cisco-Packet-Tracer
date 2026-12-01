# RIP Dynamic Routing Using Cisco Packet Tracer

## Project Overview

This project demonstrates the implementation of Routing Information Protocol (RIP), a dynamic routing protocol, using Cisco Packet Tracer.

The main objective of this project is to establish communication between multiple networks by enabling routers to automatically exchange routing information without manually configuring static routes for each remote network.

## Network Topology

![Network Topology](Images/RIP_Network_Topology.png)

## Project Objectives

- Design a multi-router network.
- Configure IPv4 addressing.
- Implement RIP dynamic routing.
- Enable communication between different networks.
- Understand automatic route learning.
- Verify routing tables and end-to-end connectivity.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Routing Information Protocol (RIP)
- Dynamic Routing
- IPv4 Addressing
- ICMP

## Routing Protocol

RIP is a distance-vector routing protocol that uses hop count as its routing metric to determine the best available path to a destination network.

### RIP Characteristics

| Parameter | Description |
|---|---|
| Protocol Type | Distance Vector |
| Routing Type | Dynamic Routing |
| Metric | Hop Count |
| Maximum Hop Count | 15 |
| Unreachable Network | 16 Hops |
| Update Interval | 30 Seconds |
| Transport Protocol | UDP |
| Port Number | 520 |
| Default Administrative Distance | 120 |

## Network Implementation

- Configure IP addresses on router interfaces and end devices.
- Enable router interfaces.
- Configure RIP on each router.
- Advertise directly connected networks.
- Allow routers to exchange routing information.
- Verify dynamically learned routes.
- Test communication between different networks.

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip route` | Display routing table |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip rip database` | Display RIP database |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Display device configuration |
| `ping` | Verify network connectivity |
| `traceroute` | Identify packet traversal path |

Routes marked with **R** in the routing table indicate routes learned through RIP.

## Connectivity Testing

Connectivity can be verified by performing ping tests between end devices belonging to different networks and examining the routing tables of each router.

## Expected Outcome

Successful end-to-end communication between different networks through dynamically learned RIP routes, without manually configuring static routes for each remote network.

## Repository Structure

- `Configurations/` – Router configuration files.
- `Image/` – Network topology and connectivity testing screenshots.
- `Network-Design/` – Cisco Packet Tracer project file.
- `README.md` – Project documentation.

## Learning Outcomes

- Understanding dynamic routing protocols.
- Configuring RIP on Cisco routers.
- Understanding distance-vector routing.
- Understanding hop count and administrative distance.
- Analyzing routing tables.
- Verifying end-to-end network connectivity.
- Troubleshooting routing and network configuration issues.

## Conclusion

This project demonstrates how RIP enables routers to dynamically exchange routing information and establish communication between multiple interconnected networks.
