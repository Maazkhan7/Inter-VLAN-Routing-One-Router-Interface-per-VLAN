<div align="center">

# 🔀 Inter-VLAN Routing: One Router Interface per VLAN

### Switching Series · Lab 2 · Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-049fd9?style=for-the-badge)
![VLAN](https://img.shields.io/badge/VLANs-10%20%26%2020-red?style=for-the-badge)
![Routing](https://img.shields.io/badge/Inter--VLAN-Routing-orange?style=for-the-badge)
![Ports](https://img.shields.io/badge/Access-Ports-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

*VLANs keep traffic apart. A router brings it back together.*

</div>

---

## 📑 Table of Contents
1. [Overview](#-overview)
2. [Topology](#-topology)
3. [Addressing and Port Tables](#-addressing-and-port-tables)
4. [Theory](#-theory)
5. [Configuration](#-configuration)
6. [Verification: Stage by Stage](#-verification-stage-by-stage)
7. [Packet Path Walkthrough](#-packet-path-walkthrough)
8. [Test Matrix](#-test-matrix)
9. [Limits of This Method](#-limits-of-this-method)
10. [Key Takeaways](#-key-takeaways)
11. [Troubleshooting Notes](#-troubleshooting-notes)
12. [Next Labs](#-next-labs-in-the-switching-series)
13. [Author](#-author)

---

## 🎯 Overview

Each VLAN is its own **broadcast domain**. A PC in VLAN 10 cannot reach a PC in VLAN 20 on its own, even though they plug into the same switch. A **Layer 3 device** must route between them.

In this lab, a **router with one interface in each VLAN** does that job. Each router interface is the **default gateway** of its VLAN.

| Item | Detail |
|---|---|
| Switch | Cisco 3560-24PS Multilayer Switch0 (hostname `SW-1`), used as a **Layer 2** switch |
| Router | Cisco 2901 Router0 (hostname `R1`) |
| VLAN 10 | `HR`: 192.168.1.0/24 |
| VLAN 20 | `Sale`: 200.100.100.0/24 |
| Routing | **Connected routes only**: no static or dynamic routing |
| Method | **One router interface per VLAN** |

---

## 🗺 Topology

```
                      ┌────────────────┐
                      │   Router0 (R1) │
                      │      2901      │
                      └──┬──────────┬──┘
        Gi0/0 192.168.1.1│          │Gi0/1 200.100.100.1
                         │          │
                  Gig0/1 │          │ Gig0/2
                (VLAN 10)│          │(VLAN 20)
                      ┌──┴──────────┴──┐
                      │ Multilayer     │
                      │ Switch0 (SW-1) │
                      │   3560-24PS    │
                      └─┬───┬────┬───┬─┘
                   Fa0/1│   │Fa0/2│   │Fa0/11   Fa0/12
        ┌───────────────┘   │     └───┼──────────┐
   ┌────┴───┐          ┌────┴───┐ ┌───┴────┐ ┌───┴────┐
   │  PC0   │          │  PC1   │ │  PC2   │ │  PC3   │
   │192.168.│          │192.168.│ │200.100.│ │200.100.│
   │  1.2   │          │  1.3   │ │ 100.2  │ │ 100.3  │
   └────────┘          └────────┘ └────────┘ └────────┘
   ┌─────── VLAN 10 (HR) ───────┐ ┌────── VLAN 20 (Sale) ──────┐
```

---

## 📋 Addressing and Port Tables

### IP addressing

| Device | Interface | IP Address | Role |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | 192.168.1.1/24 | **Gateway for VLAN 10** |
| R1 | GigabitEthernet0/1 | 200.100.100.1/24 | **Gateway for VLAN 20** |
| PC0 | NIC | 192.168.1.2/24 | VLAN 10 |
| PC1 | NIC | 192.168.1.3/24 | VLAN 10 |
| PC2 | NIC | 200.100.100.2/24 | VLAN 20 |
| PC3 | NIC | 200.100.100.3/24 | VLAN 20 |

> Each PC's default gateway is its VLAN's router interface: 192.168.1.1 for PC0 and PC1, and 200.100.100.1 for PC2 and PC3. Set these in each PC's IP configuration.

### Switch ports

| VLAN | Name | Ports | Connected to |
|---|---|---|---|
| 10 | HR | Fa0/1 to Fa0/10 | PC0 and PC1 on Fa0/1 and Fa0/2 |
| 10 | HR | **Gig0/1** | **Router Gi0/0** |
| 20 | Sale | Fa0/11 to Fa0/20 | PC2 and PC3 on Fa0/11 and Fa0/12 |
| 20 | Sale | **Gig0/2** | **Router Gi0/1** |
| 1 | default | Fa0/21 to Fa0/24 | Unused |

---

## 📚 Theory

### Why VLANs need routing

| Concept | Meaning |
|---|---|
| VLAN | A logical **broadcast domain** on a switch |
| Same VLAN | Hosts talk directly at Layer 2 |
| **Different VLANs** | A **router** (Layer 3) is required |
| Default gateway | The router interface in the host's own VLAN |

### Three ways to route between VLANs

| Method | How it works | Scales? |
|---|---|---|
| **Router interface per VLAN (this lab)** | One router port + one switch port per VLAN | ❌ No: ports run out |
| Router-on-a-stick | **One trunk** to the router, with **subinterfaces** per VLAN | ✅ Better |
| SVIs on a multilayer switch | The switch routes between VLANs itself (`ip routing`) | ✅ Best |

---

## ⚙️ Configuration

### 1. Create the VLANs (two methods)

**Method A: config mode (recommended)**

```
SW-1(config)# vlan 10
SW-1(config-vlan)# name HR
```

**Method B: legacy `vlan database` mode**

```
SW-1# vlan database
SW-1(vlan)# vlan 20 name Sale
VLAN 20 added:
    Name: Sale
```

> `vlan database` is a legacy method that Packet Tracer still supports. On current IOS use the config-mode method.

### 2. Access ports for the PCs

```
SW-1(config)# interface range fastEthernet 0/1-10
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 10

SW-1(config)# interface range fastEthernet 0/11-20
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 20
```

### 3. The switch ports facing the router (same VLANs as the router interfaces)

```
SW-1(config)# interface gigabitEthernet 0/1
SW-1(config-if)# switchport mode access
SW-1(config-if)# switchport access vlan 10

SW-1(config)# interface gigabitEthernet 0/2
SW-1(config-if)# switchport mode access
SW-1(config-if)# switchport access vlan 20
```

### 4. IP addresses on the router

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown

R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 200.100.100.1 255.255.255.0
R1(config-if)# no shutdown
```

### Config breakdown

| Command | Purpose |
|---|---|
| `vlan 10` + `name HR` | Create VLAN 10 and name it |
| `interface range fastEthernet 0/1-10` | Configure a block of ports at once |
| `switchport mode access` | Make the port a single-VLAN access port |
| `switchport access vlan 10` | Put the port in VLAN 10 |
| Switch Gig0/1 in VLAN 10, Gig0/2 in VLAN 20 | Places each router interface **inside** its VLAN |
| `ip address ...` on R1 | Makes each router interface the gateway of its VLAN |

---

## ✅ Verification: Stage by Stage

### 📋 Stage 1: VLANs and port membership

```
SW-1# show vlan

VLAN Name      Status    Ports
---- --------- --------- -------------------------------
1    default   active    Fa0/21, Fa0/22, Fa0/23, Fa0/24
10   HR        active    Fa0/1, Fa0/2, Fa0/3, Fa0/4,
                         Fa0/5, Fa0/6, Fa0/7, Fa0/8,
                         Fa0/9, Fa0/10, Gig0/1
20   Sale      active    Fa0/11, Fa0/12, Fa0/13, Fa0/14,
                         Fa0/15, Fa0/16, Fa0/17, Fa0/18,
                         Fa0/19, Fa0/20, Gig0/2
1002 fddi-default       active
1003 token-ring-default active
1004 fddinet-default    active
1005 trnet-default      active
```

**Annotations**
- **VLAN 10 (HR)**: Fa0/1 to Fa0/10 **plus Gig0/1**. Gig0/1 is the port to the router.
- **VLAN 20 (Sale)**: Fa0/11 to Fa0/20 **plus Gig0/2**, the second router port.
- VLAN 1 keeps only the unused ports Fa0/21 to Fa0/24.
- 1002 to 1005 are default VLANs that always exist.

---

### 🔌 Stage 2: Switch interface status

```
SW-1# show ip interface brief

Interface            IP-Address   OK? Method Status                Protocol
FastEthernet0/1      unassigned   YES unset  up                    up
FastEthernet0/2      unassigned   YES unset  up                    up
FastEthernet0/3 ... 0/10          ...        down                  down
FastEthernet0/11     unassigned   YES unset  up                    up
FastEthernet0/12     unassigned   YES unset  up                    up
FastEthernet0/13 ... 0/24         ...        down                  down
GigabitEthernet0/1   unassigned   YES unset  up                    up
GigabitEthernet0/2   unassigned   YES unset  up                    up
Vlan1                unassigned   YES unset  administratively down down
```

**Annotations**
- **Up/up** ports: Fa0/1 and Fa0/2 (PC0, PC1), Fa0/11 and Fa0/12 (PC2, PC3), and Gig0/1 and Gig0/2 (the router links).
- **No switch interface has an IP address.** The multilayer switch works as a plain **Layer 2** switch here, and the router does all the routing.
- `Vlan1` is administratively down, as it is by default.

---

### 🔌 Stage 3: Router interface status

```
R1# show ip interface brief

Interface            IP-Address     OK? Method Status                Protocol
GigabitEthernet0/0   192.168.1.1    YES manual up                    up
GigabitEthernet0/1   200.100.100.1  YES manual up                    up
Vlan1                unassigned     YES unset  administratively down down
```

**Annotation:** Both router interfaces are **up/up** with their gateway addresses. Method `manual` means the addresses were typed in.

---

### 🗺 Stage 4: The routing table

```
R1# show ip route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
     200.100.100.0/24 is variably subnetted, 2 subnets, 2 masks
C       200.100.100.0/24 is directly connected, GigabitEthernet0/1
L       200.100.100.1/32 is directly connected, GigabitEthernet0/1
```

| Code | Route | Meaning |
|---|---|---|
| **C** | 192.168.1.0/24 via Gi0/0 | VLAN 10's network, directly connected |
| **C** | 200.100.100.0/24 via Gi0/1 | VLAN 20's network, directly connected |
| **L** | /32 addresses | The router's own interface addresses |

**Annotation:** The router already knows **both VLAN networks** because it has an interface in each. **No static or dynamic routing is needed.** This is the biggest advantage of the "one interface per VLAN" design.

---

### 🟢 Stage 5: PC0 → its gateway

```
PC0> ping 192.168.1.1

Reply from 192.168.1.1: bytes=32 time<1ms TTL=255  (x4)

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

**Annotation:** **TTL 255** is a router replying directly. The VLAN 10 path to the gateway works.

---

### 🟢 Stage 6: PC0 (VLAN 10) → PC2 (VLAN 20)

```
PC0> ping 200.100.100.2

Request timed out.
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

**Annotations**
- **The routing works across VLANs.** PC0 and PC2 are in different VLANs and different subnets, yet 3 of 4 packets get through.
- **TTL 127** is 128 minus **1 router hop**.
- The **first packet is lost**. R1 did not yet know PC2's MAC address, so it had to ask with ARP and dropped the first packet while waiting. After that, everything works.

---

### 🟢 Stage 7: PC3 (VLAN 20) → its gateway and across to VLAN 10

```
PC3> ping 200.100.100.1
Reply from 200.100.100.1: bytes=32 time<1ms TTL=255  (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

PC3> ping 192.168.1.2
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127  (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Annotations**
- The same design works in the **opposite direction**: VLAN 20 reaches VLAN 10.
- **No packet is lost** this time. R1 already learned PC0's MAC from the earlier test, so no ARP delay was needed.

---

## 🛣 Packet Path Walkthrough

```
 PC0 (VLAN 10)                                            PC2 (VLAN 20)
    │                                                          ▲
    │ ① frame to gateway (192.168.1.1)                         │ ⑥ delivered
    ▼                                                          │
 SW-1 Fa0/1 [VLAN 10] ──► SW-1 Gig0/1 [VLAN 10]     SW-1 Fa0/11 [VLAN 20]
                              │                                ▲
                              ▼ ②                              │ ⑤
                        R1 Gi0/0 192.168.1.1                   │
                              │ ③ route lookup: 200.100.100.0/24 → Gi0/1
                              ▼ ④
                        R1 Gi0/1 200.100.100.1 ──► SW-1 Gig0/2 [VLAN 20]
```

| Step | What happens |
|---|---|
| ① | PC0 sees PC2 is in another subnet, so it sends the frame to its **default gateway** |
| ② | The frame crosses VLAN 10 on the switch and enters R1 on Gi0/0 |
| ③ | R1 looks up 200.100.100.0/24 and finds it connected on Gi0/1 |
| ④ | R1 sends the packet out Gi0/1 into **VLAN 20** (TTL goes from 128 to 127) |
| ⑤ | SW-1 forwards it within VLAN 20 to PC2's port |
| ⑥ | PC2 replies by the same path in reverse |

---

## 🧪 Test Matrix

| # | Source | Destination | Result | Notes |
|---|---|---|---|---|
| 1 | PC0 (VLAN 10) | R1 Gi0/0 (gateway) | ✅ 4/4, TTL 255 | Same VLAN as the gateway |
| 2 | PC0 (VLAN 10) | PC2 (VLAN 20) | ✅ 3/4, TTL 127 | First packet lost to ARP |
| 3 | PC3 (VLAN 20) | R1 Gi0/1 (gateway) | ✅ 4/4, TTL 255 | Same VLAN as the gateway |
| 4 | PC3 (VLAN 20) | PC0 (VLAN 10) | ✅ 4/4, TTL 127 | Opposite direction, ARP already learned |

---

## ⚠️ Limits of This Method

| Limit | Why it matters |
|---|---|
| **One router port per VLAN** | 10 VLANs would need 10 router interfaces |
| **One switch port per VLAN** | Each router link uses up a switch port |
| Hard to scale | Adding a VLAN means adding **cabling** |

These limits are exactly why the next labs use a **trunk** (router-on-a-stick) and **SVIs** on the multilayer switch.

---

## 💡 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | Each VLAN is a separate **broadcast domain**, and traffic between VLANs needs **routing** |
| 2 | Here the router has **one interface in each VLAN**, so it knows both networks as **connected routes** |
| 3 | Each router interface is the **default gateway** of its VLAN |
| 4 | The switch ports facing the router must be in the **same VLAN** as the router interface |
| 5 | **TTL 127** means one router hop, and TTL 255 means the router itself |
| 6 | The first cross-VLAN ping can be lost while the router resolves **ARP** |
| 7 | `show vlan`, `show ip interface brief` and `show ip route` prove the design |
| 8 | This method does not scale, so use router-on-a-stick or SVIs for larger networks |

---

## 🛠 Troubleshooting Notes

| Symptom | Check |
|---|---|
| Cross-VLAN ping fails | Is each PC's **default gateway** set to its router interface? |
| Can't reach the gateway | Is the switch port to the router in the **same VLAN** as the PC? |
| Router interface down | Is `no shutdown` applied? Is the cable on the right switch port? |
| Wrong VLAN for a PC | Check `show vlan` for the port's VLAN |
| VLAN missing in `show vlan` | Create it before assigning ports to it |
| First ping lost | Normal: ARP. Ping again |
| Routing table has no route | Is the router interface up/up with an IP address? |

---

## 🚀 Next Labs in the Switching Series

- [x] Lab 1: 802.1Q trunk and native VLAN mismatch ✅
- [x] Lab 2: VLANs, access ports and inter-VLAN routing (router interface per VLAN) ✅
- [ ] Router-on-a-stick: one trunk with subinterfaces
- [ ] Inter-VLAN routing with SVIs on the multilayer switch (`ip routing`)
- [ ] DTP modes compared
- [ ] VTP and spanning tree basics

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-certified Network & NOC Engineer · Lower Dir, KPK, Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!
