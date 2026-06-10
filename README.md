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

#  Network Topology
| VLAN ID | Department| Switch Ports  |
|---------|-----------|---------------|
| VLAN 10 | HR        | Fa0/1 & Fa0/2 |
| VLAN 20 | IT        | Fa0/3 & Fa0/4 |

Each VLAN has dedicated PCs connected to their assigned switch ports.

#  Configuration

**Step 1 – ADD 1 Cisco's 2960 Swich, 4 PCs in Packet Tracer Workspace and connect the PCs with the Switch via Copper Straight-Through Cable**
- Connect PC0's FastEthernet0 Port with Switch's FastEthernet0/1 Port
- Connect PC1's FastEthernet0 Port with Switch's FastEthernet0/2 Port
- Connect PC2's FastEthernet0 Port with Switch's FastEthernet0/3 Port
- Connect PC3's FastEthernet0 Port with Switch's FastEthernet0/4 Port

**Step 2 - Give Static IPv4 Address to all PCs**
- PC0:- 192.168.10.10
- PC1:- 192.168.10.11
- PC2:- 192.168.20.10
- PC3:- 192.168.20.11
- Subnet Mask:- 255.255.255.0 (auto filled) same for all PCs
- **Steps to give IPv4 address**
- Click on PC0
- Go to Desktop Tab
- Click on IP Configuration Application
- In IP Configuration section make sure that **static** is selected
- Give IPv4 Address for PC0
- Subnet Mask will be filled automatically
- Default Gateway will be 0.0.0.0 / blank because there is no router in this project.
- **Same Step for other Pcs**

**Step 3 - Open Switch CLI**
- Click on Switch
- Go to CLI tab
- Press Enter
- **Switch>** Prompt will shown

**Step 4 - Create VLAN 10 and VLAN 20. Give these VLAN a name. Also verify the VLAN status**
- **Switch>** prompt from previous step
- Type these commands in the CLI
- Switch>**enable**
- Switch#**Configure terminal**
- Enter configuration commands, one per line. End with CNTL/Z.
- Switch(config)#**vlan 10**
- Switch(config-vlan)#**name HR**
- Switch(config-vlan)#**exit**
- Switch(config)#**vlan 20**
- Switch(config-vlan)#**name IT**
- Switch(config-vlan)#**end (1 time) OR Control+Z OR exit (2 times) All three works. Ultimate Goal is to come back to Switch# prompt**
- press Enter
- Switch#**show vlan brief**
- **Output looks something like this**
- 10 HR active
- 20 IT active

**Step 5 - Assign the ports of PC0 and PC1 to VLAN 10. Also Verify**
- Switch>**enable**
- Switch#**Configure terminal**
- Switch(config)#**interface range Fa0/1-2**
- Switch(config-if-range)#**switchport mode access**
- Switch(config-if-range)#**switchport access vlan 10**
- Switch(config-if-range)#**end (1 time) OR Control+Z OR exit (2 times) All three works. Ultimate Goal is to come back to Switch# prompt**
- Press Enter
- Switch#**show vlan brief**
- **Output looks something like this**
- 10 HR active Fa0/1, Fa0/2
- 20 IT active

**Step 6 - Assign the ports of PC2 and PC3 to VLAN 20. Also Verify**
- Switch>**enable**
- Switch#**Configure terminal**
- Switch(config)#**interface range Fa0/3-4**
- Switch(config-if-range)#**switchport mode access**
- Switch(config-if-range)#**switchport access vlan 20**
- Switch(config-if-range)#**end (1 time) OR Control+Z OR exit (2 times) All three works. Ultimate Goal is to come back to Switch# prompt**
- Press Enter
- Switch#**show vlan brief**
- **Output looks something like this**
- 10 HR active Fa0/1, Fa0/2
- 20 IT active Fa0/3, Fa0/4

**Step 7 - Do ICMP Ping Test for both the same and different VLAN**
- **VLAN 10**
  - PC0
    - IPv4:- 192.168.10.10
    - Port:- Fa0/1
  - PC1
    - IPv4:- 192.168.10.11
    - Port:- Fa0/2

- **VLAN 20**
  - PC2
    - IPv4:- 192.168.20.10
    - Port:- Fa0/3
  - PC3
    - IPv4:- 192.168.20.11
    - Port:- Fa0/4

- **Ping between the same VLAN**
  - PC0 and PC1
  - Click on PC0
  - Click on Desktop Tab
  - Open Command Prompt Application
  - Type **ping 192.168.10.11**
  - You will get this output - **Reply from 192.168.10.11: bytes=32 time<1ms TTL=128**

- **Ping between the different VLAN**
  - PC2 and PC0
  - Click on PC2
  - Click on Desktop Tab
  - Open Command Prompt Aplication
  - Type **ping 192.168.10.10**
  - You will get this output - **Request timed out.**

**Step 8 - Do Simulation Mode Ping Test for both the same and different VLAN**

The purpose of Simulation mode ping test is to see **how packets travel through the network and where they are forwaded or dropped**.
- On the bottom right side of packet tracer you will see a **simulation** button.
- Click on the button
- A simulation panel window will open.
- Clear the old events (if any)
- Click on PC0
- Go to Desktop Tab
- Open CMD
- **FOR SAME VLAN**
  - ping 192.168.10.11
  - Go to Simulation Panel window again
  - Click on Capture / Forward button
  - As soon as you click, you see that packet / envelope moves one step forward from source **(PC0)**
  - Click again on Capture / Forward button and you see packet / envelope moves again
  - Repeat this step again and again until the packet / envelope successfully reached the destination **(PC1)** and **green** tick appears on packet / envelope
  - **PC0 ---- Switch ---- PC1**

- **FOR DIFFERENT VLAN**
  - ping 192.168.20.10
  - Go to Simulation Panel window again
  - Click on Capture / Forward button
  - As soon as you click, you see that packet / envelope moves one step forward from source **(PC0)**
  - Click again on Capture / Forward button and you see packet / envelope moves again
  - Repeat this step again and again until the packet / envelope reached the destination **(PC2)** but this time **red cross** mark appear on the packet / envelope because this time VLAN is different.
  - **PC0 ---- Switch ---- PC2**

- Check PDU **(Protocol Data Unit)** details
  - In event list click on packet and see the Source IP, Destination IP, ICMP protocol, Packet status (success / failed).
 
## Thank You

Thank you for reviewing this project.

Feedback and suggestions are always welcome.

## Author

Created by Nirmal Chandra Kunal.

This project was developed for hands-on practice of VLAN configuration, network segmentation, and packet analysis using Cisco Packet Tracer.

GitHub: https://github.com/nckunal

LinkedIn: https://linkedin.com/in/nckunal007
