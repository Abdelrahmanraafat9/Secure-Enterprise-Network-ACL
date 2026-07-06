# Secure Enterprise Infrastructure & Traffic Auditing Lab 🛡️

## 📝 Project Overview
This project demonstrates the implementation of a secure 3-tier network architecture designed to enforce network segmentation and access control policies within a corporate environment. Using **Cisco Packet Tracer**, I designed a network isolated into three functional zones (Management, Employees, and DMZ Servers) and secured it using Extended Access Control Lists (ACLs).

---

## 🏢 Network Design & Segmentation
The network is split into 3 distinct Virtual LANs (VLANs) to prevent unauthorized lateral movement:
*   **VLAN 10 (Management):** For administrators and IT staff (Subnet: `192.168.10.0/24`).
*   **VLAN 20 (Employees):** For general staff with restricted access (Subnet: `192.168.20.0/24`).
*   **VLAN 30 (DMZ / Servers):** Hosts the company's production server (Subnet: `192.168.30.0/24`).

### 📌 Topology:
<img width="1788" height="637" alt="Screenshot 2026-07-06 155417" src="https://github.com/user-attachments/assets/3ac01d98-9ab8-4769-9a0c-3e1f275780db" />


---

## 🛡️ Security Policy & Firewall Configuration
To enforce the **Principle of Least Privilege**, a strict security policy was implemented on the main Router (acting as a basic firewall) using an **Extended ACL (101)** applied to the Employee gateway interface:

### 🔒 Core Rules Implemented:
1.  **Permit HTTP Traffic (Port 80):** Allows employees to browse the company website on the server.
2.  **Deny ICMP (Ping):** Blocks employees from pinging or discovering the server infrastructure to mitigate internal reconnaissance threats.
3.  **Permit Any Any:** Restores regular internet/network flow for non-restricted destinations.

### 💻 Cisco IOS Configuration Commands:

interface gigabitEthernet 0/0
 no shutdown

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group 101 in

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

# Building the Extended Access Control List (ACL)
access-list 101 permit tcp host 192.168.20.10 host 192.168.30.10 eq 80
access-list 101 deny icmp host 192.168.20.10 host 192.168.30.10
access-list 101 permit ip any any

---

## 🧪 Verification & Security Auditing
The implemented rules were successfully tested and audited:

### 1. ICMP/Ping Blocked (Deny Rule)
When attempting to ping the server from the Employee-PC, the router immediately drops the packets.

<img width="1193" height="567" alt="Screenshot 2026-07-06 155453" src="https://github.com/user-attachments/assets/13054e70-d96f-4875-95d0-25ce2563a029" />


### 2. HTTP/Web Access Allowed (Permit Rule)
When accessing the server via a web browser from the Employee-PC, the connection is fully functional.

<img width="1027" height="876" alt="Screenshot 2026-07-06 155523" src="https://github.com/user-attachments/assets/a62a87ae-a134-430d-95b0-622bb235b9b7" />

---

## 🔬 Key Takeaways for SOC Roles
*   **Network Visibility:** Practiced mapping enterprise topologies to understand how traffic flows between secure segments.
*   **Access Control Auditing:** Learned how to translate compliance policies into concrete technical access control lists (ACLs).
*   **Incident Investigation Readiness:** Understanding baseline network configurations helps in identifying anomalies during alert triaging.
