# Lab 05: Cisco Express Forwarding (CEF)

**Track:** CCNP Enterprise  
**Platform:** Cisco IOS / GNS3  
**Routers:** R1, R2, R3, R4  
**Main Topics:** CEF, RIB, FIB, ARP, Adjacency Table, Packet Switching, Load Balancing

---

## 1. Lab Overview

This lab explores Cisco Express Forwarding (CEF), Cisco's high-performance Layer 3 packet-forwarding mechanism.

The objective is to understand how Cisco IOS uses the Routing Information Base (RIB), Forwarding Information Base (FIB), and adjacency table to make forwarding decisions.

The lab also investigates CPU packet-processing behavior, ARP resolution, Layer 2 rewrite information, and CEF load-balancing mechanisms.

### Lab Objectives

- Identify the IOS process associated with process-level IP packet processing.
- Examine the routing table (RIB) on R1.
- Examine the CEF forwarding table (FIB) and compare it with the RIB.
- Inspect the ARP table.
- Examine the CEF adjacency table and Layer 2 rewrite information.
- Configure and verify per-packet load sharing.
- Understand the default CEF load-balancing behavior and hash algorithm.

---

## 2. Network Topology

Four Cisco routers are connected in a diamond topology.

```text
                       R1
                  _____/ \_____
                 /             \
              Fa1/0           Fa1/1
               /                 \
              /                   \
             R2                   R3
              \                   /
             Fa1/1             Fa1/0
                \               /
                 \_____________/
                       R4
```

### Network Topology Screenshot

![GNS3 Network Topology](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/1%20GNS3%20Network%20Topology.png)

### IP Addressing Table

| Link | Interfaces | IP Network |
|---|---|---|
| R1 - R2 | R1 Fa1/0 - R2 Fa1/0 | 192.168.12.0/24 |
| R1 - R3 | R1 Fa1/1 - R3 Fa1/1 | 192.168.13.0/24 |
| R2 - R4 | R2 Fa1/1 - R4 Fa1/1 | 192.168.24.0/24 |
| R3 - R4 | R3 Fa1/0 - R4 Fa1/0 | 192.168.34.0/24 |

### R1 Interface Addressing

| Interface | IP Address |
|---|---|
| FastEthernet1/0 | 192.168.12.1/24 |
| FastEthernet1/1 | 192.168.13.1/24 |

Neighboring router addresses:

- R2: `192.168.12.2`
- R3: `192.168.13.3`

---

## 3. Lab Tasks and Verification

### Task 1: Identify the IP Switching Process

**Commands:**

```cisco
show processes cpu
show processes cpu | include IP Input
```

**Captured output:**

```text
106          72         123        585  0.00%  0.00%  0.00%   0 IP Input
```

**Result:**

- Process: IP Input
- PID: 106
- Reported CPU utilization: 0.00%

**Explanation:**

IP Input is an IOS process responsible for handling IP packets that require CPU processing through the process-level input path.

It is associated with traditional process switching and packets that are punted to the CPU.

CEF normally forwards eligible packets through its optimized forwarding path rather than requiring the IP Input process to handle every packet.

**Key point:** IP Input is not responsible for all packet forwarding on the router. Its presence in the process list does not mean that every packet is being process-switched.

#### CPU Process Investigation Screenshot

![CPU Process Investigation](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/2%20CPU%20Process%20Investigation.png)

---

### Task 2: Examine the Routing Information Base (RIB)

**Command:**

```cisco
show ip route
```

The Routing Information Base (RIB) contains selected routing information learned from connected interfaces, static routes, and routing protocols.

**Relevant R1 routing entries:**

| Route Type | Network | Next Hop | Interface |
|---|---|---|---|
| Connected (C) | 192.168.12.0/24 | Directly connected | Fa1/0 |
| Local (L) | 192.168.12.1/32 | Local | Fa1/0 |
| Connected (C) | 192.168.13.0/24 | Directly connected | Fa1/1 |
| Local (L) | 192.168.13.1/32 | Local | Fa1/1 |
| OSPF (O) | 192.168.24.0/24 | 192.168.12.2 | Fa1/0 |
| OSPF (O) | 192.168.34.0/24 | 192.168.13.3 | Fa1/1 |

**OSPF route information:**

- Administrative Distance: 110
- Metric: 2

**Observation:**

R1 has two directly connected networks and learns two remote networks through OSPF.

The RIB identifies the selected routes and their next-hop information. CEF uses this routing information to build its forwarding information.

#### Routing Information Base (RIB) Screenshot

![Routing Information Base](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/3%20Routing%20Information%20Base%20(RIB).png)

---

### Task 3: Examine the Forwarding Information Base (FIB)

**Commands:**

```cisco
show ip cef
show ip cef 192.168.24.0/24
```

CEF maintains the Forwarding Information Base (FIB), which contains forwarding information derived from the routing table.

Unlike the RIB, which maintains routing information, the FIB is optimized for packet-forwarding lookups.

**Important captured entries:**

```text
Prefix               Next Hop             Interface

0.0.0.0/0            no route
0.0.0.0/8            drop
0.0.0.0/32           receive
127.0.0.0/8          drop

192.168.12.0/24      attached             FastEthernet1/0
192.168.12.1/32      receive              FastEthernet1/0
192.168.12.2/32      attached             FastEthernet1/0

192.168.13.0/24      attached             FastEthernet1/1
192.168.13.1/32      receive              FastEthernet1/1
192.168.13.3/32      attached             FastEthernet1/1

192.168.24.0/24      192.168.12.2         FastEthernet1/0
192.168.34.0/24      192.168.13.3         FastEthernet1/1

224.0.0.0/4          drop
224.0.0.0/24         receive
240.0.0.0/4          drop
255.255.255.255/32   receive
```

**Comparison between RIB and FIB:**

The RIB contains selected routing information, while the FIB contains the information required for packet forwarding.

The FIB can include additional forwarding entries that are not displayed as ordinary routes in the RIB, such as:

- Special-purpose prefixes with drop actions.
- Receive entries for packets destined for the router itself.
- Host-specific entries for local and neighboring addresses.
- Multicast and reserved address ranges.
- A default prefix entry showing `no route` when no default route is installed.

**Important observation:**

The remote OSPF routes appear in both the RIB and FIB. In the FIB, their forwarding information is represented by the next-hop address and outgoing interface.

The FIB also contains special entries used for forwarding, receiving, or dropping specific traffic.

#### Forwarding Information Base (FIB) Screenshot

![Forwarding Information Base](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/4%20Forwarding%20Information%20Base%20(FIB).png)

---

### Task 4: Examine the ARP Table

**Command:**

```cisco
show arp
```

**Captured ARP information:**

| Protocol Address | Hardware Address | Interface |
|---|---|---|
| 192.168.12.1 | ca01.3980.001c | Fa1/0 |
| 192.168.12.2 | ca02.144c.001c | Fa1/0 |
| 192.168.13.1 | ca01.3980.001d | Fa1/1 |
| 192.168.13.3 | ca03.229c.001d | Fa1/1 |

**Explanation:**

Address Resolution Protocol (ARP) resolves IPv4 addresses into MAC addresses on a local network.

R1 uses ARP to learn the MAC addresses of its directly connected neighboring routers:

- R2: `192.168.12.2`
- R3: `192.168.13.3`

The local interface addresses also appear as local entries in the ARP table.

**Key point:** ARP provides the Layer 2 address information needed to deliver Ethernet frames to neighboring devices on the local network.

#### ARP Table Screenshot

![ARP Table](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/5%20ARP%20Table.png)

---

### Task 5: Examine the CEF Adjacency Table

**Commands:**

```cisco
show adjacency
show adjacency detail
show run | include cef
```

**Captured configuration:**

```cisco
ip cef
no ipv6 cef
```

CEF is enabled for IPv4, while IPv6 CEF is disabled in this configuration.

**Adjacency information:**

R1 has the following relevant adjacencies:

| Neighbor | Interface | Encapsulation |
|---|---|---|
| 192.168.12.2 | Fa1/0 | ARP |
| 192.168.13.3 | Fa1/1 | ARP |

Both adjacencies show:

```text
Encap length 14
```

The adjacency table contains prebuilt Layer 2 rewrite information.

**Examples of captured rewrite strings:**

```text
CA02144C001CCA013980001C0800
CA03229C001DCA013980001D0800
```

These represent the Ethernet header fields:

- Destination MAC address
- Source MAC address
- EtherType (`0800`, indicating IPv4)

**Explanation:**

The ARP table provides IP-to-MAC address mappings.

The CEF adjacency table uses the resolved Layer 2 information to maintain the rewrite information needed to construct outgoing Ethernet frames.

This allows CEF to use prepared Layer 2 rewrite information during normal forwarding instead of performing a new ARP resolution for every packet.

**Neighbor resolution observation:**

The captured adjacency entries demonstrate that neighbor resolution has already been completed for both next hops and that CEF has the corresponding Layer 2 rewrite information available.

This reduces repeated neighbor-resolution work during normal packet forwarding.

**Technical note:** The output demonstrates resolved ARP adjacencies and prebuilt rewrite information. It does not independently prove that a separate configurable neighbor-resolution optimization feature is enabled.

#### CEF Adjacency Table Screenshot

![CEF Adjacency Table](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/6%20CEF%20Adjacency%20Table.png)

---

### Task 6: Configure Per-Packet CEF Load Balancing

Configure R1 to use per-packet load sharing on both connected interfaces.

**Configuration:**

```cisco
configure terminal

interface range FastEthernet1/0 - 1
 ip load-sharing per-packet
 exit

end
```

**Verification:**

```cisco
show cef interface
```

**Captured verification:**

```text
Per packet load-sharing is enabled
IP CEF switching enabled
```

Both FastEthernet1/0 and FastEthernet1/1 report per-packet load sharing enabled.

**Explanation:**

Per-packet load balancing distributes packets across available forwarding paths rather than keeping all packets from one source-destination flow on the same path.

One important consideration is that packets can arrive out of order because different paths may have different delays.

This can negatively affect applications that depend on packet ordering. For this reason, per-destination load balancing is generally preferred in many production environments.

**Important distinction:** Enabling per-packet load sharing on an interface does not, by itself, prove that traffic is actively using multiple paths. Actual distribution depends on the routing and forwarding topology and should be verified with suitable traffic tests and counters.

#### CEF Load Balancing Verification Screenshot

![CEF Load Balancing Verification](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/7%20CEF%20Load%20Balancing%20Verification.png)

---

### Task 7: Examine the Default CEF Load-Balancing Algorithm

**Command:**

```cisco
show run all | include algorithm
```

**Captured output:**

```cisco
ip cef load-sharing algorithm universal 22486C0A
ipv6 cef load-sharing algorithm universal 22486C0A
```

**Explanation:**

CEF commonly uses per-destination load balancing by default.

It uses a hash calculation based on packet information to select a forwarding path. Under per-destination behavior, packets belonging to the same source-destination flow generally use the same path.

The captured configuration identifies the universal hash algorithm and its seed:

```text
universal 22486C0A
```

Other CEF load-balancing algorithm options, depending on IOS platform and software version, include:

| Algorithm | Description |
|---|---|
| Original | Uses the original CEF hashing behavior. |
| Universal | Uses a universal hash algorithm with a configurable seed. |
| Include-ports | Can include Layer 4 port information in the hash calculation. |
| Tunnel | Uses tunnel-related information in the hashing process. |

**Important distinction:**

The load-sharing algorithm determines how CEF selects a forwarding path.

The interface-level `ip load-sharing per-packet` command changes the packet distribution behavior.

These are related but different configuration concepts. The exact supported algorithms and commands depend on the IOS platform and software version.

---

## 4. Commands and Verification Summary

| Command | Purpose |
|---|---|
| `show processes cpu` | Examine CPU processes |
| `show processes cpu \| include IP Input` | Identify the IP Input process |
| `show ip route` | Examine the RIB |
| `show ip cef` | Examine the FIB |
| `show ip cef 192.168.24.0/24` | Examine forwarding for a specific prefix |
| `show arp` | Examine IP-to-MAC mappings |
| `show adjacency` | Examine CEF adjacencies |
| `show adjacency detail` | Examine Layer 2 rewrite information |
| `show run \| include cef` | Verify CEF configuration |
| `show cef interface` | Verify CEF interface forwarding and load sharing |
| `show run all \| include algorithm` | Examine the CEF load-balancing algorithm |

---

## 5. Lab Questions and Answers

**Q1. Which process is associated with process-level IP packet processing on R1?**

IP Input (PID 106) is the IOS process associated with process-level IP packet processing. CEF-forwarded packets normally use the optimized forwarding path rather than being processed individually by IP Input.

**Q2. What does the RIB contain?**

The RIB contains selected routing information, including connected, local, and OSPF-learned routes. R1 has two directly connected networks and two remote OSPF networks.

**Q3. What is the difference between the RIB and FIB?**

The RIB maintains routing information and selected routes. The FIB contains optimized forwarding information used by CEF to make packet-forwarding decisions.

The FIB can also contain special entries such as drop and receive entries.

**Q4. What does the ARP table show?**

The ARP table maps IPv4 addresses to MAC addresses. R1 has resolved the MAC addresses of its directly connected neighbors R2 and R3.

**Q5. What is the relationship between the ARP and adjacency tables?**

ARP provides the IP-to-MAC mapping, while the CEF adjacency table maintains the corresponding Layer 2 rewrite information.

CEF can use this prepared rewrite information during forwarding without repeating ARP resolution for every packet.

**Q6. How do you enable per-packet load sharing?**

Configure:

```cisco
interface range FastEthernet1/0 - 1
 ip load-sharing per-packet
```

Verify with:

```cisco
show cef interface
```

**Q7. What is the default CEF load-balancing behavior?**

CEF commonly uses per-destination load balancing by default. It uses a hash calculation to select a forwarding path.

The available hash algorithms depend on the IOS platform and software version. Examples include original, universal, include-ports, and tunnel.

---

## 6. Key Technical Takeaways

Through this lab, I explored the relationship between the RIB, FIB, ARP table, and CEF adjacency table.

Key concepts learned:

1. The RIB maintains routing information learned from connected interfaces and routing protocols.
2. CEF uses the FIB to make efficient Layer 3 forwarding decisions.
3. The adjacency table stores Layer 2 rewrite information for neighboring devices.
4. ARP resolves IPv4 addresses into MAC addresses on the local network.
5. CEF uses prepared forwarding and rewrite information to reduce repeated processing during packet forwarding.
6. Per-packet and per-destination load balancing have different forwarding behaviors.
7. CEF load-balancing algorithms influence how forwarding paths are selected.
8. The IP Input process is associated with CPU-based packet processing, but it does not handle every packet forwarded by a CEF-enabled router.

**Lab Status:** Completed  
**Platform:** GNS3  
**Focus:** CCNP Enterprise – Cisco Express Forwarding (CEF)

---

## 7. References

- [Cisco CEF Configuration and Troubleshooting Documentation](https://www.cisco.com/c/en/us/support/docs/ip/express-forwarding-cef/116376-technote-cef-00.html)
- [Cisco IOS IP Routing Documentation](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-software-releases-12-4-mainline/products-installation-and-configuration-guides-list.html)
- [Cisco IOS Switching and Forwarding Documentation](https://www.cisco.com/)
- CCNP Enterprise Routing and Switching Study Materials

---

## 8. Lab Screenshots

All screenshots below are stored in the `Screenshots` folder of this lab repository.

### 8.1 GNS3 Network Topology

![GNS3 Network Topology](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/1%20GNS3%20Network%20Topology.png)

### 8.2 CPU Process Investigation

![CPU Process Investigation](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/2%20CPU%20Process%20Investigation.png)

### 8.3 Routing Information Base (RIB)

![Routing Information Base](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/3%20Routing%20Information%20Base%20(RIB).png)

### 8.4 Forwarding Information Base (FIB)

![Forwarding Information Base](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/4%20Forwarding%20Information%20Base%20(FIB).png)

### 8.5 ARP Table

![ARP Table](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/5%20ARP%20Table.png)

### 8.6 CEF Adjacency Table

![CEF Adjacency Table](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/6%20CEF%20Adjacency%20Table.png)

### 8.7 CEF Load Balancing Verification

![CEF Load Balancing Verification](https://raw.githubusercontent.com/babiker-alnour/CCNP-Enterprise-Labs/main/05-Cisco-Express-Forwarding-CEF/Screenshots/7%20CEF%20Load%20Balancing%20Verification.png)
