# Switching and Routing Lab

## Overview

This practical networking lab was conducted as part of the IT Networks module at HTW Berlin using EVE-NG.

The objective was to configure two separate IPv4 networks, establish routing between them and investigate the impact of network interface failures.

## Tools and Technologies

- EVE-NG
- Linux
- Virtual switches and router
- IPv4
- VLANs

## Network Topology

Linux1 --- SW1 --- R1 --- SW2 --- Linux2

| Device | IP Address | Subnet Mask |
|---|---|---|
| Linux1 | 192.168.13.1 | 255.255.255.0 |
| R1 Gi0/0 | 192.168.13.254 | 255.255.255.0 |
| R1 Gi0/1 | 192.168.14.254 | 255.255.255.0 |
| Linux2 | 192.168.14.2 | 255.255.255.0 |
![Network Topology](screenshots/network-topology.png)
## Lab Objectives

- Configure two separate IPv4 networks.
- Configure switch access ports using VLAN 20.
- Configure router interfaces and host default gateways.
- Verify directly connected routes.
- Simulate a network interface failure.
- Restore network routing.

## Implementation and Verification

### 1. Router Configuration

The router interfaces were assigned IPv4 addresses belonging to two different /24 networks.

The interface status and routing table were verified using:

```bash
show ip interface brief
show ip route connected
```

### 2. Network Failure Simulation

The GigabitEthernet0/1 interface was manually disabled using:

```bash
configure terminal
interface GigabitEthernet0/1
shutdown
end
```

As a result, the network 192.168.14.0/24 was removed from the routing table.

![Interface Failure](screenshots/interface-failure.png)

### 3. Network Recovery

The disabled interface was reactivated, restoring both directly connected networks in the routing table.

![Routing Restored](screenshots/routing-restored.png)

## Results

- Verified router interface status.
- Observed the removal of a connected route during an interface failure.
- Verified the restoration of both connected routes after interface recovery.

## Key Takeaways

- Routers connect separate IP networks.
- Connected routes depend on operational interfaces.
- Routing tables are essential for diagnosing network failures.
- Interface failures can interrupt communication between networks.

## Academic Context

This lab was completed as part of the B.Sc. Cyber Security and Business programme at HTW Berlin.
