# Lab Report – Installation and Discovery of the Proxmox Hypervisor

**Course:** Network Administration (lab courses)
**Group no.:** `[GID]`
**Date:** `[DD/MM/YYYY]`
**Members:** `[Last name First name]`, `[Last name First name]`, `[Last name First name]`

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Addressing Plan and Network Diagram](#2-addressing-plan-and-network-diagram)
3. [pfSense Installation and Configuration](#3-pfsense-installation-and-configuration)
4. [Proxmox VE Installation and Configuration](#4-proxmox-ve-installation-and-configuration)
5. [First Virtual Machine Deployment](#5-first-virtual-machine-deployment)
6. [Problems Encountered and Solutions](#6-problems-encountered-and-solutions)
7. [Conclusion](#7-conclusion)
8. [Appendices](#appendices)

---

## 1. Introduction

> Write 3 to 5 lines: context of the lab (virtualizing a small enterprise network with Proxmox VE), what was done (pfSense firewall, first hypervisor, first VM) and the scope of this report.

`[To be completed]`

---

## 2. Addressing Plan and Network Diagram

### 2.1 Network diagram

> Insert your network diagram: firewall `fwnsXX01`, hypervisor `hypsXX01`, L2 zones `stuWan`, `stuMgm`, `stuVmNet`, and VMs. Show all IP addresses.

```
![Network diagram](images/network-diagram.png)
```

### 2.2 Addressing table

| Device | Interface | L2 zone | MAC address | IP / mask | Gateway | DNS |
|---|---|---|---|---|---|---|
| fwnsXX01 (pfSense) | WAN (`vtnet0`) | stuWan | `[MAC]` | 172.31.90.`[GID]`/24 | 172.31.90.254 | 172.31.90.254 |
| fwnsXX01 (pfSense) | LAN / MGM (`vtnet1`) | stuMgm | `[MAC]` | 172.31.80.2`[GID]`/24 | – | – |
| fwnsXX01 (pfSense) | OPT1 / VMNet (`vtnet2`) | stuVmNet | `[MAC]` | – (VLAN parent) | – | – |
| fwnsXX01 (pfSense) | VLAN `[GID0]` on OPT1 | stuVmNet (VLAN `[GID0]`) | – | 10.`[GID]`.0.254/24 | – | – |
| hypsXX01 (Proxmox) | net0 (`vmbr0`) | stuMgm | `[MAC]` | 172.31.80.`[GID]`/24 | 172.31.80.254 | 172.31.80.254 |
| hypsXX01 (Proxmox) | net1 | stuVmNet | `[MAC]` | – | – | – |
| hypsXX01 (Proxmox) | net2 | stuMig | `[MAC]` | – (next lab) | – | – |
| hypsXX01 (Proxmox) | net3 | stuSan | `[MAC]` | – (next lab) | – | – |
| Debian VM | net0 | VLAN `[GID0]` | `[MAC]` | 10.`[GID]`.0.`[x]` (DHCP: .50 – .100) | 10.`[GID]`.0.254 | `[DNS]` |

> Example: group 5 uses VLAN ID 50, subnet 10.5.0.0/24, WAN IP 172.31.90.5 and management IP 172.31.80.205 on the firewall.

### 2.3 Design choices

> Explain the logic: why one VLAN per group (L2 zones are shared among all groups), why the 10.`[GID]`.0.0/24 plan, why this DHCP range, etc.

`[To be completed]`

---

## 3. pfSense Installation and Configuration

### 3.1 Interface identification (preparation)

> Screenshot of the **Hardware** tab of VM `fwnsXX01` showing the MAC addresses of the interfaces attached to `stuWan`, `stuMgm` and `stuVmNet`.

`[Screenshot]`

### 3.2 Installation

> Describe the steps (Proxmox console, pfSense CE installation, static IP on the WAN interface). Add screenshots.

`[To be completed]`

### 3.3 Interface assignment and addressing (console)

| pfSense interface | Network device | Zone | IP address |
|---|---|---|---|
| WAN | `vtnet0` | stuWan | `[IP]` |
| LAN (renamed MGM) | `vtnet1` | stuMgm | `[IP]` |
| OPT1 (renamed VMNet) | `vtnet2` | stuVmNet | – |

> Screenshot of the pfSense console menu. Mention that DHCP was **not** enabled on these interfaces.

`[Screenshot]`

### 3.4 Web GUI access from the jump server

> Screenshot of the RDP connection to the jump server, then the pfSense login page.

`[Screenshot]`

### 3.5 Group VLAN configuration

- [ ] VLAN `[GID0]` created on OPT1 — `[screenshot]`
- [ ] New interface OPT2 added and enabled with IP 10.`[GID]`.0.254/24 — `[screenshot]`
- [ ] Firewall rule "allow any/any" on OPT2 — `[screenshot]`
- [ ] DHCP server on OPT2 (range 10.`[GID]`.0.50 – 10.`[GID]`.0.100) — `[screenshot]`

> Comment each step: chosen parameters and reasons.

`[To be completed]`

### 3.6 pfSense validation

| Test | Command / method | Expected result | Actual result |
|---|---|---|---|
| Reach firewall management IP from the jump server | `ping 172.31.80.2[GID]` / GUI access | Reply | `[To be completed]` |
| Internet access from pfSense | `ping www.google.com` (SSH or shell) | Reply | `[To be completed]` |

`[Screenshots of the tests]`

---

## 4. Proxmox VE Installation and Configuration

### 4.1 Networking concepts in Proxmox

> In your own words: what is a Linux bridge, what does the "VLAN aware" option do, and what is the role of the bridge port (physical interface).

`[To be completed]`

### 4.2 Hypervisor installation (`hypsXX01`)

- Installation mode (GUI): `[To be completed]`
- Install disk (8 GB): `[To be completed]`
- Management interface chosen (stuMgm) and its MAC address: `[To be completed]`
- IP settings: 172.31.80.`[GID]`/24, gateway 172.31.80.254, DNS 172.31.80.254
- FQDN: `hyps[GID]01.lab.ephec-ti.be`

`[Screenshots of the key steps]`

### 4.3 Web GUI access (port 8006)

> Screenshot of the Proxmox GUI accessed from the jump server.

`[Screenshot]`

### 4.4 Linux bridge `vmnets`

> Screenshot of the bridge creation: no IP address, VLAN aware enabled, bridge port = interface attached to `stuVmNet`. Mention that the configuration was applied.

`[Screenshot]`

### 4.5 ZFS volume for VM disks

> Screenshot of the ZFS volume creation in RAID 1 (mirror) with the two available disks. Briefly explain why RAID 1.

`[Screenshot]`

### 4.6 ISO image upload

> Screenshot of the Debian netinst ISO download in the `local` storage. State the version and why netinst was chosen (limited storage).

`[Screenshot]`

### 4.7 VLAN validation from Proxmox

- [ ] VLAN interface `vmnets.[GID0]` created with IP 10.`[GID]`.0.253/24 — `[screenshot]`
- [ ] Ping to 10.`[GID]`.0.254 from the Proxmox shell — `[screenshot]`
- [ ] IP removed after validation (best practice: no IP on non-technical networks) — `[confirmation]`

> Explain what this test proves.

`[To be completed]`

---

## 5. First Virtual Machine Deployment

### 5.1 VM parameters

| Parameter | Value |
|---|---|
| Name / VMID | `[To be completed]` |
| OS (ISO) | `debian-13.x.x-amd64-netinst.iso` |
| Disk | 8 GB, VirtIO Block, ZFS storage |
| CPU / RAM | `[To be completed]` |
| Network | Bridge `vmnets`, VLAN tag `[GID0]`, firewall disabled |

`[Screenshot of the "Confirm" tab of the VM creation wizard]`

### 5.2 Debian installation

> Briefly describe the installation and the choices made (language, partitioning, packages).

`[To be completed]`

### 5.3 Connectivity validation

| Test | Command | Result |
|---|---|---|
| IP received via DHCP | `ip a` | `[IP in range 10.[GID].0.50 – .100]` |
| Gateway reachable | `ping 10.[GID].0.254` | `[To be completed]` |
| Internet access (IP) | `ping 8.8.8.8` | `[To be completed]` |
| DNS resolution + Internet | `ping www.google.com` | `[To be completed]` |

`[Screenshots of the results]`

---

## 6. Problems Encountered and Solutions

| Problem | Identified cause | Solution applied |
|---|---|---|
| `[e.g. VM cannot ping the gateway]` | `[e.g. wrong VLAN tag]` | `[e.g. fixed the tag on the VM network device]` |
| `[To be completed]` | `[To be completed]` | `[To be completed]` |

---

## 7. Conclusion

> Summary of the work, confirmation that the goal was reached (Debian VM with full Internet access), main difficulties, lessons learned, and next steps (two-hypervisor cluster, SAN, Active Directory, monitoring).

`[To be completed]`

---

## Appendices

- **Appendix A:** Complete network diagram
- **Appendix B:** Additional screenshots
- **Appendix C:** pfSense configuration backup (if requested)

