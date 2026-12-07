# IPv4 Addressing & Router Interface Configuration

**Author:** Nihad Baghirov  
**Track:** CCNA / Network Engineering Portfolio  
**Platform:** Cisco Packet Tracer  
**Router:** Cisco 2911

## Overview

In this lab, I configured IPv4 addressing on a Cisco router and three end devices, then verified end-to-end connectivity between three separate LANs.

This exercise builds on Layer 2 switching fundamentals and introduces Layer 3 routing. I assigned IP addresses to router interfaces, configured default gateways on end devices, and tested communication across three LANs.

At the end of the lab, the three networks were able to communicate through one Cisco router, which acted as their gateway.

---

## Network Topology

![Lab screenshot](images/day-08/topology.jpeg)

<p align="center">
Initial topology showing one Cisco 2911 router connecting three separate IPv4 networks.
</p>

---

## Lab Objectives

Throughout this lab I completed the following objectives:

- Configure the router hostname
- Examine router interfaces
- Configure IPv4 addresses on router interfaces
- Bring interfaces online using **no shutdown**
- Configure interface descriptions
- Verify interface status
- Configure IPv4 addresses on end devices
- Configure default gateways
- Save the running configuration
- Test end-to-end connectivity using ICMP Ping

---

# Network Design

This lab consists of three independent LANs connected through a Cisco 2911 Router.

## Network A

```
15.0.0.0/8
```

Devices

- PC1
- SW1
- Router G0/0

Gateway

```
15.255.255.254
```

---

## Network B

```
182.98.0.0/16
```

Devices

- PC2
- SW2
- Router G0/1

Gateway

```
182.98.255.254
```

---

## Network C

```
201.191.20.0/24
```

Devices

- PC3
- SW3
- Router G0/2

Gateway

```
201.191.20.254
```

---

# Step 1 — Configure the Router Hostname

![Router hostname and initial interface status](images/day-08/01-router-hostname-and-interface-baseline.jpeg)

The first task was placing the router into Global Configuration Mode and assigning the hostname.

Commands Used

```Cisco
enable
configure terminal
hostname R1
```

Changing the hostname makes device identification significantly easier during larger network deployments.

---

# Step 2 — Verify Router Interfaces

![Initial router interface status](images/day-08/01-router-hostname-and-interface-baseline.jpeg)

Before configuring interfaces, I verified their current status using:

```Cisco
do show ip interface brief
```

At this point all interfaces were:

- Unassigned
- Administratively Down

This establishes the router's baseline before configuration.

---

# Step 3 — Configure Router Interface IP Addresses

![Router interface IPv4 configuration and verification](images/day-08/02-router-interface-ip-configuration-and-verification.jpeg)

Each GigabitEthernet interface was configured with the correct IPv4 address.

Configured Interfaces

### GigabitEthernet0/0

```Cisco
ip address 15.255.255.254 255.0.0.0
no shutdown
```

---

### GigabitEthernet0/1

```Cisco
ip address 182.98.255.254 255.255.0.0
no shutdown
```

---

### GigabitEthernet0/2

```Cisco
ip address 201.191.20.254 255.255.255.0
no shutdown
```

After enabling each interface the router immediately reported that the interfaces transitioned to an **UP** state.

---

# Step 4 — Verify Interface Status

![Router interface IPv4 configuration and verification](images/day-08/02-router-interface-ip-configuration-and-verification.jpeg)

After configuration I verified all interfaces again.

Command

```Cisco
show ip interface brief
```

Result

All configured interfaces displayed:

```
Status: UP

Protocol: UP
```

confirming proper Layer 1 and Layer 2 connectivity.

---

# Step 5 — Save the Configuration

![Lab screenshot](images/day-08/03-save-router-configuration.jpeg)

After verifying the configuration I saved it to NVRAM.

Command

```Cisco
copy running-config startup-config
```

This ensures the router retains its configuration after a reboot.

---

# Step 6 — Configure End Device IPv4 Addresses

## PC1

![PC1 IPv4 settings and default-gateway ping](images/day-08/04-pc1-ip-configuration-and-gateway-ping.jpeg)

Configured

```
IP Address

15.0.0.1

Subnet Mask

255.0.0.0

Gateway

15.255.255.254
```

Connectivity to its default gateway was successfully verified.

---

## PC2

![PC2 IPv4 settings and default-gateway ping](images/day-08/05-pc2-ip-configuration-and-gateway-ping.jpeg)

Configured

```
IP Address

182.98.0.1

Subnet Mask

255.255.0.0

Gateway

182.98.255.254
```

Gateway connectivity was confirmed using ICMP Ping.

---

## PC3

![PC3 IPv4 settings and default-gateway ping](images/day-08/06-pc3-ip-configuration-and-gateway-ping.jpeg)

Configured

```
IP Address

201.191.20.1

Subnet Mask

255.255.255.0

Gateway

201.191.20.254
```

Connectivity to the router was verified successfully.

---

# Step 7 — End-to-End Connectivity Testing

## PC1 → PC2

![PC1 to PC2 connectivity test](images/day-08/07-pc1-to-pc2-connectivity-test.jpeg)

PC1 successfully communicated with PC2 across different subnets.

---

## PC1 → PC3

![PC1 to PC3 connectivity test](images/day-08/08-pc1-to-pc3-connectivity-test.jpeg)

PC1 successfully communicated with PC3, confirming routing functionality across all three networks.

---

# Commands Practiced

```Cisco
enable

configure terminal

hostname

show ip interface brief

interface g0/x

ip address

no shutdown

copy running-config startup-config

ping
```

---

# Skills Practiced

- IPv4 Address Configuration
- Router Interface Configuration
- Default Gateway Configuration
- Interface Verification
- Cisco IOS Navigation
- Layer 3 Routing Fundamentals
- ICMP Connectivity Testing
- Configuration Saving
- Cisco CLI Navigation

---
