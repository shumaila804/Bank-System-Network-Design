# 🏦 Bank System Network Design

## 📌 Project Overview

A four-floor enterprise banking network designed and implemented using
Cisco Packet Tracer.

The network provides departmental segmentation, inter-VLAN communication,
dynamic routing, centralized services, wireless connectivity, and secure
network management.

---

## 🎯 2. Project Objectives

The main objectives of this project are:

- Design a reliable network for a four-floor bank.
- Divide departments using VLANs.
- Provide communication between different VLANs.
- Implement dynamic routing using OSPF.
- Provide automatic IP addressing using DHCP.
- Provide DNS name resolution.
- Provide HTTP and Email services.
- Provide wireless connectivity.
- Configure dedicated management networks.
- Provide secure remote management using SSH.
- Prevent network loops using STP.
- Create a scalable and manageable enterprise network.

---

## 🏢 3. Network Topology

The bank network consists of four floors.

### Floor 1
- Management
- Research
- HR

### Floor 2
- Marketing
- Accounting
- Guest

### Floor 3
- Management
- Research
- HR

### Floor 4
- Administration
- ICT
- Server Room

### Network Devices

| Device | Quantity |
|---|---:|
| Routers | 4 |
| Multilayer Switches | 4 |
| Access Switches | 12 |
| Servers | 3 |
| Smartphones | 4 |
| Access Points | Multiple |
| Laptops/PCs | Multiple |
| Printers | Multiple |

---

## 🌐 4. VLAN and IP Addressing

### Floor 1

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 10 | Management | 192.168.10.0/26 | 192.168.10.1 |
| 20 | Research | 192.168.10.64/26 | 192.168.10.65 |
| 30 | HR | 192.168.10.128/26 | 192.168.10.129 |

### Floor 2

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 40 | Marketing | 192.168.10.192/26 | 192.168.10.193 |
| 50 | Accounting | 192.168.11.0/26 | 192.168.11.1 |
| 60 | Guest | 192.168.11.64/26 | 192.168.11.65 |

### Floor 3

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 70 | Management | 192.168.11.128/26 | 192.168.11.129 |
| 80 | Research | 192.168.11.192/26 | 192.168.11.193 |
| 90 | HR | 192.168.12.0/26 | 192.168.12.1 |

### Floor 4

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 100 | Administration | 192.168.12.64/26 | 192.168.12.65 |
| 110 | ICT | 192.168.12.128/26 | 192.168.12.129 |
| 120 | Server Room | 192.168.12.192/26 | 192.168.12.193 |

---
## 🏢 Network Structure

```text
Bank System Network
│
├── Floor 1
│   ├── Management
│   ├── Research
│   └── HR
│
├── Floor 2
│   ├── Marketing
│   ├── Accounting
│   └── Guest
│
├── Floor 3
│   ├── Management
│   ├── Research
│   └── HR
│
└── Floor 4
    ├── Administration
    ├── ICT
    └── Server Room
