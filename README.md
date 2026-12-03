## Small Office Network Design Using Cisco Packet Tracer

## 📌 Project Overview

This project focuses on designing and implementing a small office computer network using **Cisco Packet Tracer**. The network uses a Star Topology to connect multiple computers through a central Cisco 2960 ' switch ' and a Cisco 1941 ' router '.

The main objective is to understand basic networking concepts, device connectivity, IPv4 addressing, router configuration, and network troubleshooting through practical implementation.

## 🎯 Project Objectives

- Understand basic computer networking concepts.
- Learn how switches and routers work.
- Configure IPv4 addresses and subnet masks.
- Understand default gateway configuration.
- Practice basic Cisco IOS CLI commands.
- Test connectivity between network devices using Ping.

## 🛠️ Tools & Technologies

| Technology / Components | Purpose |
|---|---|
| Cisco Packet Tracer | Used for network simulation and designing the network topology. |
| Cisco 2960 Switch | Connects multiple computers and devices within a LAN. |
| Cisco 1941 Router | Connects different networks and forwards data packets. |
| IPv4 Addressing | Provides logical IP addresses to network devices. |
| Subnet Mask | Identifies the network and host portions of an IP address. |
| Default Gateway | Provides a path for devices to communicate with other networks. |
| Ethernet (Copper Straight-Through Cable) | Connects network devices such as PCs, switches, and routers. |
| Cisco IOS CLI | Used to configure and manage the router through command-line instructions. |
| ICMP / Ping | Tests network connectivity between devices. |

## 🌐 Network Architecture

**Topology:** Star Topology

Network devices:
- 5 PCs
- 1 Cisco 2960 Switch
- 1 Cisco 1941 Router

All PCs are connected to the central switch, which is connected to the router.

## 📋 IP Addressing Table

| Device | IP Address | Subnet Mask |
|---|---|---|
| Router | 192.168.1.1 | 255.255.255.0 |
| PC0 | 192.168.1.2 | 255.255.255.0 |
| PC1 | 192.168.1.3 | 255.255.255.0 |
| PC2 | 192.168.1.4 | 255.255.255.0 |
| PC3 | 192.168.1.5 | 255.255.255.0 |
| PC4 | 192.168.1.6 | 255.255.255.0 |

In this project, the default gateway is:
192.168.2.1

## 🧪 Testing & Verification

Network connectivity is tested using the `ping` command from the PC command prompt.

Example:

```bash
ping 192.168.1.3
```
<br>
Also connectivity is tested by send messages one to another. 

Successful replies indicate that the devices can communicate over the network.

## 📚 Skills Learned

- Basic Computer Networking
- LAN Design and Topology
- IPv4 Address Configuration
- Router and Switch Connectivity
- Cisco IOS CLI Basics
- Network Troubleshooting
- Network Documentation

## 🚀 Future Improvements

- Implement DHCP for automatic IP assignment.
- Configure VLANs for network segmentation.
- Implement inter-VLAN routing.
- Add wireless connectivity.
- Configure basic network security.

## 👨‍💻 Project Status

**Status:** Complete without Future Improvements

This project is part of my practical learning journey in Computer Networking and Cybersecurity.

---
**Learning Focus:** Networking Fundamentals | Cisco Packet Tracer | Hands-on Practice
