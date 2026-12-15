# VLANs and Routing

## Overview

In this lab, I configured a segmented network using Cisco IOS
in EVE-NG. The main objective was to understand how VLANs
separate network traffic and how inter-VLAN routing allows
devices in different VLANs to communicate.

## Tools and Technologies

- EVE-NG
- Cisco IOS
- Virtual PC Simulator (VPCS)
- IEEE 802.1Q
- VLANs and Router-on-a-Stick
- ARP and ICMP

## Network Configuration

| Device | VLAN | IP Address | Default Gateway |
|--------|------|------------|-----------------|
| C1 | 10 (USERS) | 192.0.2.10/24 | 192.0.2.1 |
| C2 | 20 (SERVICES) | 198.51.100.20/24 | 198.51.100.1 |

## Tasks Completed

- Configured and verified VLAN 10 and VLAN 20.
- Assigned access ports to their respective VLANs.
- Configured 802.1Q trunking.
- Tested Layer 2 network isolation.
- Reassigned switch ports between VLANs.
- Implemented Router-on-a-Stick using router subinterfaces.
- Verified inter-VLAN connectivity using ping.
- Analyzed ARP and MAC address tables.
- Investigated network connectivity failures.

## Screenshots and Verification

### 1. VLAN and Trunk Verification

![VLAN Verification](screenshots/01-vlan-trunk-verification.png)

### 2. Client IP Configuration

![Client Configuration](screenshots/02-c2-ip-configuration.png)

### 3. VLAN Isolation Test

![VLAN Isolation](screenshots/03-vlan-isolation-test.png)

### 4. VLAN Port Reassignment

![Port Reassignment](screenshots/04-vlan-port-reassignment.png)

### 5. Router-on-a-Stick Configuration

![Router Configuration](screenshots/05-router-on-a-stick.png)

### 6. 802.1Q Trunk Configuration

![Trunk Configuration](screenshots/06-dot1q-trunk-configuration.png)

### 7. Successful Inter-VLAN Routing

![Routing Success](screenshots/07-inter-vlan-routing-success.png)

### 8. Router ARP Table

![ARP Table](screenshots/08-router-arp-table.png)

### 9. Switch MAC Address Table

![MAC Table](screenshots/09-switch-mac-address-table.png)

## Troubleshooting

During connectivity testing, I observed gateway reachability
issues and inter-VLAN communication failures.

### 10. C2 Gateway Failure

![Gateway Failure](screenshots/10-c2-gateway-failure.png)

### 11. Inter-VLAN Connectivity Failure

![Connectivity Failure](screenshots/11-inter-vlan-connectivity-failure.png)

## Key Takeaways

- VLANs logically separate broadcast domains.
- Trunk ports carry traffic from multiple VLANs.
- Inter-VLAN communication requires Layer 3 routing.
- ARP and MAC address tables help trace network traffic.
- Gateway reachability is an important step in troubleshooting.
- Network segmentation provides a foundation for implementing
  security policies.
