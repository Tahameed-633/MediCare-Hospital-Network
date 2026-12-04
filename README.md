<div align="center">
✚ MediCare Healthcare Network
Seven-Hospital Network Design & Implementation
A multi-hospital network designed and simulated using Cisco Packet Tracer.
![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue?style=flat-square)
![Topology](https://img.shields.io/badge/Topology-Ring-green?style=flat-square)
![Course](https://img.shields.io/badge/Course-CSE%20405-orange?style=flat-square)
</div>
---
📌 Project Overview
MediCare Healthcare Network is an academic project for Computer Networks (CSE 405). It simulates an interconnected healthcare organization consisting of seven hospitals or medical centers.
Each hospital has its own local area network (LAN) with devices and departments such as Reception, Doctors’ Rooms, Laboratory, Pharmacy, and Administration. The hospitals are connected through a seven-router ring topology to enable communication between their networks.
The network is designed and tested in Cisco Packet Tracer.
🌐 Network Topology & Website
The screenshot below shows the Packet Tracer network environment, the MediCare website opened from a client PC, and connectivity-test output.
![MediCare Network Topology and Website](network-topology-and-website.jpg)
🎯 Project Objectives
Connect seven hospitals through an interconnected network.
Design LANs for different hospital departments.
Build a seven-router ring topology.
Configure IPv4 addressing and subnetting.
Implement Static Routing and RIP.
Configure DHCP, DNS, and HTTP services.
Test communication between different hospital networks.
🏥 Network Architecture
Component	Design
Hospitals / Medical Centers	7
Routers	7
WAN Topology	Ring
LAN Devices	PCs, laptops, switches, access points
Departments	Reception, Doctors, Laboratory, Pharmacy, Administration
Addressing	Private IPv4 subnets
Network Services	DHCP, DNS, HTTP
Hospital Departments
Reception & Patient Registration — patient registration and information.
Doctors’ Rooms — consultation and patient care.
Medical Laboratory — diagnostic and laboratory services.
Pharmacy — pharmacy-related operations.
Administration — hospital administration and coordination.
🧭 IP Addressing & Subnetting
Separate private IPv4 subnets are used for the hospital LANs. The LAN addressing plan includes the following example networks:
Hospital	Example LAN Network
Hospital 01	`192.168.1.0/24`
Hospital 02	`192.168.2.0/24`
Hospital 03	`192.168.3.0/24`
Hospital 04	`192.168.4.0/24`
Hospital 05	`192.168.5.0/24`
Hospital 06	`192.168.6.0/24`
Hospital 07	`192.168.7.0/24`
WAN links use separate point-to-point subnets for router-to-router communication. Refer to the Packet Tracer file for the complete interface addressing.
🔀 Routing
The project includes two routing approaches:
Static Routing — routes are configured manually.
RIP (Routing Information Protocol) — routers exchange routing information dynamically.
Useful router verification commands:
```text
show ip interface brief
show ip route
show ip protocols
```
🖥️ Network Services
DHCP
A DHCP server is configured to provide automatic IP configuration to clients in the relevant network.
DNS
The DNS service is used to resolve the hospital website hostname.
Example hostname:
```text
hospital.com
```
HTTP Web Server
An HTTP server hosts a MediCare Healthcare Network webpage. The page presents hospital-related information and department sections.
The website is accessed from a client PC using its web browser:
```text
http://hospital.com
```
🧪 Connectivity Testing
Connectivity between hospital networks is checked using the `ping` command from Packet Tracer PCs.
Example commands:
```bash
ping 192.168.3.19
ping 192.168.4.20
ping 192.168.5.23
```
The uploaded screenshot includes successful ping replies in the displayed test output. A repeated ping test can help confirm connectivity if an initial packet is lost during address resolution.
Additional testing commands:
```text
ipconfig
tracert <destination-ip>
```
🛠️ Tools & Technologies
Cisco Packet Tracer
IPv4 Addressing and Subnetting
Ring Topology
Static Routing
RIP
DHCP
DNS
HTTP
HTML, CSS, and basic JavaScript for the website interface
📂 Repository Structure
```text
MediCare-Hospital-Network/
│
├── README.md
└── screenshots/
    └── network-topology-and-website.jpg
```
Add your actual Cisco Packet Tracer `.pkt` project file to the repository as well.
🚀 How to Run
Install and open Cisco Packet Tracer.
Download or clone this repository.
Open the `.pkt` project file in Packet Tracer.
Check the router, LAN, and server configurations.
Open a client PC and go to Desktop → Web Browser.
Visit the configured website hostname:
```text
   http://hospital.com
   ```
Use `ping` and `tracert` to test connectivity between hospitals.
🔮 Future Improvements
Configure VLANs to separate hospital departments.
Apply Access Control Lists (ACLs) for traffic control.
Test router and link failures.
Document routing convergence and failover behavior.
Expand network security and monitoring.
👨‍💻 Author
Your Name  Tahameed Karim
Computer Science & Engineering  
East West University  
Course: Computer Networks (CSE 405)
---
<div align="center">
MediCare Healthcare Network  
Connecting Hospitals. Supporting Better Healthcare.
</div>
