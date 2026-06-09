# 🔀 VLAN Configuration – Cisco Packet Tracer
A hands-on CCNA practice project demonstrating VLAN segmentation on a Cisco 2960 Switch using Cisco Packet Tracer.

# 📌 Project Overview
This project implements VLAN (Virtual Local Area Network) segmentation to divide a single physical network into multiple isolated logical networks. Different departments are separated at Layer 2 even while sharing the same physical switch — improving both **security** and **network efficiency**.

## What I Did in This Project
- Created multiple VLANs on a Cisco switch
- Assigned different switch ports to different VLANs
- Configured PCs under separate VLAN groups
- Tested communication between devices
- Verified that different VLANs are isolated from each other

## Tools & Equipment
- Cisco Packet Tracer
- Cisco 2960 Switch
- End Devices (**2 PCs per VLAN**)

# 🏗️ Network Topology
| VLAN ID | Department| Switch Ports  |
|---------|-----------|---------------|
| VLAN 10 | HR        | Fa0/1 & Fa0/2 |
| VLAN 20 | IT        | Fa0/3 & Fa0/4 |

Each VLAN has dedicated PCs connected to their assigned switch ports.

# ⚙️ Configuration

**Step 1 – Create VLANs**


