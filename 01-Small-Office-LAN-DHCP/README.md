
# Small Office LAN with DHCP Configuration

## Project Overview
Designed and configured a small office Local Area Network
using Cisco Packet Tracer.

## Objectives
- Establish communication between multiple PCs.
- Configure DHCP for automatic IP allocation.
- Understand IPv4 addressing.
- Test network connectivity.

## Technologies Used
- Cisco Packet Tracer
- TCP/IP
- IPv4
- DHCP
- Router and Switch

## Implementation
1. Designed the LAN topology.
2. Connected PCs, switch and router.
3. Configured IP addressing.
4. Configured DHCP.
5. Tested connectivity using ping.

## Testing and Results

Verified successful network communication between connected PCs.

- Successfully obtained IP addresses through DHCP.
- Verified DHCP address allocation using `show ip dhcp binding`.
- Verified router interface status using `show ip interface brief`.
- Tested connectivity between PCs using the ping command.
- Confirmed successful packet transmission with 0% packet loss.

## Challenges Faced and Solutions

**Challenge:** Understanding automatic IP address allocation through DHCP.

**Solution:** Configured a DHCP pool on the router with the correct network address, default gateway and DNS server.

**Verification:** Used `show ip dhcp binding` to verify dynamically assigned IP addresses.

## Project Files
- small-office-lan.pkt
- topology.png
- screenshots/

## Screenshots

### Network Topology
![Network Topology](topology.png)

### Router DHCP Configuration
![DHCP Configuration](screenshots/router-dhcp-config.png)

### PC IP Configuration
![PC IP Configuration](screenshots/pc-ip-configuration.png)

### DHCP Binding and Pool
![DHCP Binding](screenshots/dhcp-binding-and-pool.png)

### Ping Connectivity
![Ping Test](screenshots/ping-connectivity.png)

### Router Interface Status
![Interface Status](screenshots/router-interface-status.png)
