# Integrated Campus Network Design & Implementation

A complete, realistic enterprise campus network built and documented for **Cisco Packet Tracer**: a multi-tier campus topology featuring VLAN segmentation, IEEE 802.1Q trunking, LACP EtherChannel link aggregation, Router-on-a-Stick inter-VLAN routing, and basic device security. Every device's full configuration is included below and as a ready-to-paste file in `configs/`.

![Network Topology](screenshots/topology.png)

> *Topology diagram of the final design. Interface, VLAN, and subnet labels match the configurations in this repository exactly.*

---

## What this project demonstrates

| Topic | Where it lives |
| :--- | :--- |
| **VLANs + 802.1Q trunks** | 3 departmental VLANs (`10`, `20`, `30`) across 3 switches, native VLAN `1` |
| **Link Aggregation (LACP)** | Two active-mode EtherChannels (`Po1` between SW1–SW2, `Po2` between SW1–SW3) |
| **Inter-VLAN routing** | Router-on-a-Stick on `R1` (`G0/0.10`, `G0/0.20`, `G0/0.30`) |
| **IP Addressing Scheme** | Custom subnetting derived from assigned parameter `K = 56` (`10.56.X.0/24`) |
| **Device hardening** | Encrypted `enable secret`, `service password-encryption`, local user, MOTD banners, secured Console & VTY lines |

---

## Device inventory

| Device | Model | Role |
| :--- | :--- | :--- |
| **R1** | Cisco 2911 | Campus edge & inter-VLAN router (Router-on-a-Stick) |
| **SW1** | Cisco 2960 | Core/Distribution switch: aggregates EtherChannels and trunks to `R1` |
| **SW2** | Cisco 2960 | Access switch 1 (`PC1` Admin, `PC2` Engineering, `PC3` Students) |
| **SW3** | Cisco 2960 | Access switch 2 (`PC4` Admin, `PC5` Engineering, `PC6` Students) |
| **PC1 – PC6** | End devices | Six static-IP departmental hosts across the three VLANs |

---

## IP addressing plan (Assigned K = 56)

### Infrastructure & Gateways

| Device | Interface / VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0.10` (VLAN 10) | `10.56.10.1` | `255.255.255.0` | N/A |
| **R1** | `G0/0.20` (VLAN 20) | `10.56.20.1` | `255.255.255.0` | N/A |
| **R1** | `G0/0.30` (VLAN 30) | `10.56.30.1` | `255.255.255.0` | N/A |
| **SW1** | `VLAN 10` (Management) | `10.56.10.2` | `255.255.255.0` | `10.56.10.1` |
| **SW2** | `VLAN 10` (Management) | `10.56.10.3` | `255.255.255.0` | `10.56.10.1` |
| **SW3** | `VLAN 10` (Management) | `10.56.10.4` | `255.255.255.0` | `10.56.10.1` |

### VLANs and End-Host Subnets

| VLAN | Name | Subnet | Gateway | Host Assignments (Static) |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `ADMIN` | `10.56.10.0/24` | `10.56.10.1` (`R1`) | `PC1` = `10.56.10.11`, `PC4` = `10.56.10.12` |
| **20** | `ENGINEERING` | `10.56.20.0/24` | `10.56.20.1` (`R1`) | `PC2` = `10.56.20.11`, `PC5` = `10.56.20.12` |
| **30** | `STUDENTS` | `10.56.30.0/24` | `10.56.30.1` (`R1`) | `PC3` = `10.56.30.11`, `PC6` = `10.56.30.12` |

---

## Repository layout

```text
configs/                           one ready-to-paste file per device (identical to configs below)
screenshots/                       CLI verification & ping test captures
Network_Documentation_Report.pdf   complete academic report with CLI outputs & verification captures
topology.png                       topology architecture diagram
*.pkt                              Cisco Packet Tracer simulation file
README.md                          this file
```

---

## Rebuild it in Cisco Packet Tracer

Everything below uses only standard devices and features available in Cisco Packet Tracer.

1. **Place the devices:** 1x `2911` router (`R1`), 3x `2960` switches (`SW1`, `SW2`, `SW3`), and 6x `PCs` (`PC1`–`PC6`).
2. **Cable the topology exactly as shown:**
   * `R1 G0/0` <-> `SW1 G0/1` (Copper Straight-Through)
   * `SW1 F0/1` <-> `SW2 F0/1` and `SW1 F0/2` <-> `SW2 F0/2` (EtherChannel `Po1`)
   * `SW1 F0/3` <-> `SW3 F0/1` and `SW1 F0/4` <-> `SW3 F0/2` (EtherChannel `Po2`)
   * `PC1` -> `SW2 F0/10`, `PC2` -> `SW2 F0/11`, `PC3` -> `SW2 F0/12`
   * `PC4` -> `SW3 F0/10`, `PC5` -> `SW3 F0/11`, `PC6` -> `SW3 F0/12`
3. **Configure the switches first:** Paste `SW1.cfg`, `SW2.cfg`, and `SW3.cfg` into each switch's CLI from privileged EXEC mode.
4. **Configure the router:** Paste `R1.cfg` into `R1`'s CLI to bring up the subinterfaces and enable inter-VLAN routing.
5. **Set static IPs on all 6 PCs:** Open each PC (`Desktop` -> `IP Configuration`) and assign its IPv4 address, subnet mask (`255.255.255.0`), and default gateway according to the IP addressing table above.
6. **Verify connectivity:** Follow the verification checklist below.

---

## Verification checklist

| Test | Command / Action | Expected Result |
| :--- | :--- | :--- |
| **VLAN segmentation** | `show vlan brief` on `SW1`, `SW2`, `SW3` | VLANs `10`, `20`, `30` active; `Fa0/10–12` assigned on `SW2`/`SW3` |
| **802.1Q Trunks** | `show interfaces trunk` on `SW1` | `Gig0/1`, `Po1`, and `Po2` in `trunking` mode allowing VLANs `10,20,30` |
| **EtherChannel** | `show etherchannel summary` on `SW1` | `Po1(SU)` and `Po2(SU)` using `LACP` with member ports in `(P)` state |
| **Subinterfaces** | `show ip interface brief` on `R1` | `G0/0.10`, `G0/0.20`, and `G0/0.30` up/up with `.1` gateway IPs |
| **Routing table** | `show ip route` on `R1` | Three directly connected (`C`) subnets for `10.56.10.0/24`, `.20.0/24`, `.30.0/24` |
| **Intra-VLAN Ping** | `ping 10.56.10.12` from `PC1` (`PC4`) | Successful ICMP replies switched across `SW2` -> `Po1` -> `SW1` -> `Po2` -> `SW3` |
| **Inter-VLAN Ping** | `ping 10.56.20.11` from `PC1` (`PC2`) | Successful ICMP replies routed via `R1` (`G0/0.10` -> `G0/0.20`) |

---



## Notes
* All credentials (`1234`) are lab-only values used for academic simulation and verification.
* Addressing space (`10.56.0.0/16` subnetted into `/24` networks) is derived from the assigned student parameter `K = 56`.
