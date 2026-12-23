
# Enterprise DHCP & DHCP Relay

## Project Overview

This project demonstrates the design and implementation of an enterprise network using Cisco Packet Tracer, combining router-based DHCP and centralized DHCP services across multiple VLANs.

The project focuses on network segmentation, efficient IP addressing, automated IP allocation, inter-VLAN communication, DHCP relay, and practical network troubleshooting.

## Network Topology

![Network Topology](screenshots/01-Network-Topology.png)

## Technologies and Skills

- Cisco Packet Tracer
- IPv4 Addressing
- VLSM and Subnetting
- VLAN Configuration
- Access and Trunk Ports
- IEEE 802.1Q Encapsulation
- Router-on-a-Stick
- Inter-VLAN Routing
- Router-Based DHCP
- Centralized DHCP Server
- DHCP Relay (IP Helper Address)
- Network Troubleshooting
- Connectivity Verification

## Network Devices

| Device | Quantity |
|---|---:|
| Cisco 2911 Router | 1 |
| Cisco 2960 Switch | 2 |
| End Devices (PCs) | 9 |
| DHCP Server | 1 |
| Total | 13 |

## VLAN and IP Addressing Plan

Base Network: `192.168.200.0/24`

| VLAN | Department | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | IT | 192.168.200.0/26 | 255.255.255.192 | 192.168.200.1 |
| 20 | Sales | 192.168.200.64/27 | 255.255.255.224 | 192.168.200.65 |
| 30 | HR | 192.168.200.96/28 | 255.255.255.240 | 192.168.200.97 |
| 40 | Servers | 192.168.200.112/29 | 255.255.255.248 | 192.168.200.113 |

## DHCP Architecture

The network implements a hybrid DHCP architecture.

- VLAN 10: Router-based DHCP.
- VLAN 20: Centralized DHCP through DHCP Relay.
- VLAN 30: Centralized DHCP through DHCP Relay.
- VLAN 40: Static IP addressing.

### Planned DHCP Address Allocation

| Department | Start IP | End IP | DHCP Source |
|---|---|---|---|
| IT | 192.168.200.3 | 192.168.200.62 | Router R1 |
| Sales | 192.168.200.66 | 192.168.200.94 | DHCP Server |
| HR | 192.168.200.99 | 192.168.200.110 | DHCP Server |

### DHCP Server Configuration

| Parameter | Value |
|---|---|
| Server Name | SRV1 |
| IP Address | 192.168.200.114 |
| Subnet Mask | 255.255.255.248 |
| Default Gateway | 192.168.200.113 |
| VLAN | 40 |

## Implementation

### 1. VLAN Configuration

VLANs were configured to logically segment departments into separate broadcast domains.

#### Switch S1

![S1 VLAN Configuration](screenshots/02-VLAN-Configuration-S1.png)

#### Switch S2

![S2 VLAN Configuration](screenshots/03-VLAN-Configuration-S2.png)

### 2. Trunk Configuration

IEEE 802.1Q trunk links were configured between the switches and the router.

- S1 trunk: VLANs 10 and 20.
- S2 trunk: VLANs 30 and 40.

![S1 Trunk Configuration](screenshots/04-Trunk-Configuration-S1.png)

![S2 Trunk Configuration](screenshots/05-Trunk-Configuration-S2.png)

### 3. Inter-VLAN Routing

Router-on-a-Stick was implemented using four router subinterfaces to enable communication between VLANs.

![Inter-VLAN Routing](screenshots/06-Inter-VLAN-Routing.png)

### 4. Router-Based DHCP

Router R1 provides dynamic IP addressing for the IT department.

The DHCP binding table confirms successful IP allocation to three IT clients.

![Router DHCP Pool and Bindings](screenshots/07-Router-DHCP-Pool-and-Bindings.png)

### 5. Centralized DHCP Server

A dedicated DHCP server provides dynamic IP addressing for the Sales and HR departments using separate DHCP pools.

![Centralized DHCP Pools](screenshots/08-Centralized-DHCP-Pools.png)

### 6. DHCP Relay

The `ip helper-address` command was configured on the Sales and HR router subinterfaces to forward DHCP requests to the centralized server.

```cisco
interface GigabitEthernet0/0.20
 ip helper-address 192.168.200.114

interface GigabitEthernet0/1.30
 ip helper-address 192.168.200.114
```

![DHCP Relay Configuration](screenshots/09-DHCP-Relay-Configuration.png)

## DHCP Client Verification

### IT Department

![IT DHCP Client](screenshots/10-IT-DHCP-Client.png)

### Sales Department

![Sales DHCP Client](screenshots/11-Sales-DHCP-Client.png)

### HR Department

![HR DHCP Client](screenshots/12-HR-DHCP-Client.png)

## Connectivity Testing

| Test | Result |
|---|---|
| PC4 to Sales Gateway | Passed |
| PC7 to HR Gateway | Passed |
| PC4 to DHCP Server | Passed |
| PC7 to DHCP Server | Passed |
| PC4 to PC7 | Passed |
| PC1 to PC7 | Passed |

All six performed connectivity tests were successful.

### DHCP Server Reachability

![Ping DHCP Server](screenshots/13-Ping-DHCP-Server.png)

### Inter-VLAN Connectivity

![Ping HR Client](screenshots/14-Ping-HR-Client.png)

## Troubleshooting Case Study

### Issue

IT clients initially failed to obtain IP addresses through DHCP.

### Investigation

The following commands were used to investigate the issue:

```cisco
show vlan brief
show interfaces trunk
show interfaces status
show interfaces g0/1 switchport
show ip interface brief
show ip dhcp pool
show ip dhcp binding
```

### Root Cause

- Router physical interfaces were administratively down.
- Required router subinterfaces were missing.
- The switch trunk was configured but operationally down.

![Trunk Down](screenshots/15-Troubleshooting-Trunk-Down.png)

![Router Before Fix](screenshots/16-Troubleshooting-Router-Before-Fix.png)

### Resolution

- Enabled the required router physical interfaces.
- Configured the router subinterfaces.
- Applied IEEE 802.1Q encapsulation.
- Assigned the appropriate gateway IP addresses.
- Verified DHCP address allocation.

### Result

The required router interfaces became operational, and all three IT clients successfully obtained IP addresses.

![Troubleshooting After Fix](screenshots/17-Troubleshooting-After-Fix.png)

## Project Files

- [Download Cisco Packet Tracer Project](Enterprise-DHCP-Relay.pkt)
- [Configuration and Verification Screenshots](screenshots/)

## Key Learning Outcomes

- Designing segmented enterprise networks using VLANs.
- Efficiently allocating IPv4 address space using VLSM.
- Understanding access and trunk port operations.
- Implementing Router-on-a-Stick.
- Configuring router-based and centralized DHCP services.
- Forwarding DHCP requests across different VLANs.
- Diagnosing and resolving network configuration issues.
- Documenting network implementation and verification.

## Author

Mohamed

Cybersecurity Student | Networking & Cybersecurity Enthusiast

## Project Status

Core implementation completed and connectivity tested.

This project was developed as part of a hands-on networking portfolio using Cisco Packet Tracer.
