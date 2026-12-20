# Pnetlab-Basics
 pnet-labs-from- scratch
# PNETLab Basics: Networking & Security Labs

A collection of 10 hands-on networking lab topologies built from scratch in **PNETLab**. These labs cover foundational switching, routing, IP address management, and NAT concepts.

---

## Lab Index

| # | Lab File | Topic & Core Concepts |
| :--- | :--- | :--- |
| 01 | `firstlab.unl` | **Basic LAN Topology** — Initial device connectivity, basic switch/router setup, and IP addressing. |
| 02 | `lab 2 Creating Vlan.unl` | **VLAN Configuration** — Segmenting broadcast domains using Virtual LANs on Layer 2 switches. |
| 03 | `Lab 3 Switch connect trunk cmd.unl` | **802.1Q Trunking** — Configuring trunk links between switches to carry multiple VLANs. |
| 04 | `Lap 4 router intervlan.unl` | **Inter-VLAN Routing (Physical Interfaces)** — Routing traffic between separate VLANs using dedicated router interfaces. |
| 05 | `Lab 5 router on stick.unl` | **Router-on-a-Stick** — Configuring subinterfaces and 802.1Q encapsulation on a single physical router link. |
| 06 | `Lab 6_StaticRouting.unl` | **Static Routing** — Manually configuring static routes and default gateways across multi-router networks. |
| 07 | `Lab7_Dyanmic Routing.unl` | **Dynamic Routing** — Automated route discovery and convergence using dynamic routing protocols. |
| 08 | `lab 8 dhcp serveR.unl` | **DHCP Server Configuration** — Automating IP address, subnet mask, gateway, and DNS assignment. |
| 09 | `lab 9 static nat.unl` | **Static NAT** — One-to-one private-to-public IP address translation for internal servers. |
| 10 | `lab 10 dyanmic nat.unl` | **Dynamic NAT** — Pool-based private-to-public IP address translation for outbound client traffic. |

---

## How to Use These Labs

1. **Download:** Download `PnetNetworklab.zip` from this repository and extract the `.unl` files on your computer.
2. **Import into PNETLab:**
   - Open your PNETLab web interface and go to the **Main / Workspace** view.
   - Click the **Import (`↧`)** icon in the workspace toolbar and select the extracted `.unl` lab file(s).
3. **Run:** Open any imported lab, start the nodes, and test connectivity or inspect device configurations.

---

## Disclaimer
All lab topologies were created strictly for educational purposes in an isolated virtual environment.
