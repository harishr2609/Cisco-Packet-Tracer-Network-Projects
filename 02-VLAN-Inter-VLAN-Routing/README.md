# VLAN and Inter-VLAN Routing Using Cisco Packet Tracer

## Project Overview

Designed and implemented a VLAN-based network using Cisco Packet Tracer to logically segment a network into separate departments (HR and SALES).

Configured VLANs, switch access ports, 802.1Q trunking, Router-on-a-Stick, and DHCP to enable automatic IP address allocation and communication between different VLANs.

## Objectives

- Create and configure multiple VLANs.
- Assign switch ports to appropriate VLANs.
- Configure trunk links using IEEE 802.1Q.
- Implement Inter-VLAN Routing using Router-on-a-Stick.
- Configure DHCP pools for automatic IP allocation.
- Verify same-VLAN and inter-VLAN connectivity.

## Technologies and Concepts Used

- Cisco Packet Tracer
- VLAN 10 (HR) and VLAN 20 (SALES)
- Cisco 2960 Switch
- Cisco 2911 Router
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- DHCP Configuration
- IPv4 Addressing
- ICMP / Ping Testing

## Network Topology

The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 4 End Devices (PCs)
- 2 VLANs (HR and SALES)

![Network Topology](topology.png)

### VLAN and IP Addressing Plan

| VLAN | Department | Network Address | Default Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SALES | 192.168.20.0/24 | 192.168.20.1 |

### Switch Port Assignment

| Switch Port | VLAN | Department |
|---|---|---|
| Fa0/1 | 10 | HR |
| Fa0/2 | 10 | HR |
| Fa0/3 | 20 | SALES |
| Fa0/4 | 20 | SALES |
| Gi0/1 | Trunk | Router Connection |

## Implementation Steps

### 1. VLAN Creation

Created two VLANs on the Cisco 2960 switch.

- VLAN 10 – HR
- VLAN 20 – SALES

### 2. Access Port Configuration

Assigned switch ports to their respective VLANs.

- Fa0/1 and Fa0/2 → VLAN 10
- Fa0/3 and Fa0/4 → VLAN 20

### 3. Trunk Configuration

Configured GigabitEthernet0/1 as a trunk port to carry traffic from multiple VLANs between the switch and router.

Used IEEE 802.1Q encapsulation.

### 4. Router-on-a-Stick Configuration

Created router subinterfaces on GigabitEthernet0/0.

| Router Interface | VLAN | IP Address |
|---|---|---|
| G0/0.10 | 10 | 192.168.10.1 |
| G0/0.20 | 20 | 192.168.20.1 |

Configured 802.1Q encapsulation on both subinterfaces.

### 5. DHCP Configuration

Configured separate DHCP pools for HR and SALES to assign IP addresses automatically.

- HR DHCP Pool: 192.168.10.0/24
- SALES DHCP Pool: 192.168.20.0/24
- DNS Server: 8.8.8.8
- Excluded IP addresses: 192.168.x.1 – 192.168.x.10

### 6. Connectivity Testing

Used the ping command to verify network communication.

Tested:
- Communication between PCs in the same VLAN.
- Communication between PCs in different VLANs.
- Connectivity between PCs and their default gateways.

## Testing and Results

Successfully verified:

- VLAN creation and port assignments.
- Trunk connectivity between the switch and router.
- Router subinterface configuration.
- Automatic IP address allocation through DHCP.
- Same-VLAN communication.
- Inter-VLAN communication through Router-on-a-Stick.

All four PCs successfully obtained DHCP addresses, and cross-VLAN ping tests were successful.

## Challenges Faced and Solutions

**Challenge:** DHCP requests initially failed because the trunk configuration was applied to the wrong switch interface.

**Solution:** Identified the actual physical connection between the router and switch and configured trunking on the correct GigabitEthernet interface (Gi0/1).

This resolved the connectivity issue and allowed DHCP requests to reach the router.

## Project Screenshots

### 1. VLAN and Trunk Configuration

![VLAN and Trunk Configuration](screenshots/vlan-and-trunk-configuration.png)

### 2. Router Configuration

![Router Configuration](screenshots/router-configuration.png)

### 3. DHCP Binding and Pool

![DHCP Binding and Pool](screenshots/dhcp-binding-and-pool.png)

### 4. PC IP Configuration

![PC IP Configuration](screenshots/pc-ip-configuration.png)

### 5. Same-VLAN Connectivity

![Same VLAN Connectivity](screenshots/same-vlan-connectivity.png)

### 6. Inter-VLAN Connectivity

![Inter-VLAN Connectivity](screenshots/inter-vlan-connectivity.png)

## Project Files

- `Vlan-and-Inter-Vlan.pkt` – Cisco Packet Tracer project file.
- `topology.png` – Network topology diagram.
- `screenshots/` – Configuration and connectivity verification screenshots.

## Key Learnings

- Understanding VLAN-based network segmentation.
- Configuring access and trunk ports.
- Understanding IEEE 802.1Q tagging.
- Implementing Router-on-a-Stick.
- Configuring DHCP services on a router.
- Troubleshooting network connectivity issues.
- Verifying network communication using ping and Cisco IOS commands.

---

**Project Status:** Completed

**Developed using:** Cisco Packet Tracer
