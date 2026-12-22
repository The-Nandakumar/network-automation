# 📘 Module 0: Routing Fundamentals

> **Status:** All concepts 0.1 to 0.8 completed (2026-12-22). Module 0 assessment in progress; these notes will be updated after it.
> Remaining: Module 0 assessment.

---

## 📑 Contents

1. [Concept 0.1: How a Router Forwards a Packet](#-concept-01-how-a-router-forwards-a-packet)
2. [Concept 0.2: The Routing Table](#-concept-02-the-routing-table)
3. [Concept 0.3: Longest-Prefix Match](#-concept-03-longest-prefix-match-lpm)
4. [Concept 0.4: Administrative Distance](#-concept-04-administrative-distance-ad)
5. [Concept 0.5: Metrics](#-concept-05-metrics)
6. [Concept 0.6: RIB vs FIB](#-concept-06-rib-vs-fib)
7. [Concept 0.7: Recursive Routes and Next-Hop Resolution](#-concept-07-recursive-routes-and-next-hop-resolution)
8. [Concept 0.8: Redistribution Basics](#-concept-08-redistribution-basics)
9. [How the Concepts Fit Together](#-how-the-concepts-fit-together)

---

## 🔹 Concept 0.1: How a Router Forwards a Packet

### The one rule to remember 🔑

> **The IP address stays the same from start to end.**
> **The MAC address changes at every router.**

📦 Analogy: a courier parcel. The address on the box (IP) never changes. Each van (MAC) only drives between two depots, so every depot puts the box in a new van.

### Topology

```
[PC-A] -------- [R1] -------- [R2] -------- [Server]
10.1.1.10                                   172.16.5.20
```

### What the host does first 🖥️

- PC-A compares the destination with its own subnet.
- The Server is **not on its network**, so PC-A sends the packet to its **default gateway** (R1).
- PC-A uses **ARP for the gateway's IP** (10.1.1.1), not for the Server, so the destination MAC is **R1's MAC**.

### What every router does 🔄

| Step | What the router does |
|------|---------------------|
| 1️⃣ Receive | Takes the frame and removes the MAC header, leaving the IP packet |
| 2️⃣ Lower TTL | Reduces TTL by 1. At 0, it drops the packet and sends **ICMP Time Exceeded** to the source |
| 3️⃣ Look up | Checks the **destination IP** in the routing table to find the next hop and exit interface |
| 4️⃣ Find the MAC | Uses **ARP** to get the **next hop's** MAC (or the destination's, if it's directly connected) |
| 5️⃣ Send | Builds a **new frame** (Src MAC = own exit interface, Dst MAC = next hop) and sends it |

❌ **No route and no default route:** the router drops the packet and sends **ICMP Destination Unreachable** back to the source.

### What changes on each link 📊

| | PC-A → R1 | R1 → R2 | R2 → Server |
|---|---|---|---|
| Src MAC | PC-A | R1 | R2 |
| Dst MAC | R1 | R2 | Server |
| Src IP | 10.1.1.10 | 10.1.1.10 | 10.1.1.10 |
| Dst IP | 172.16.5.20 | 172.16.5.20 | 172.16.5.20 |
| TTL | 128 | 127 | 126 |

### TTL ⏱️

- The **sender** sets the starting value (e.g. 128).
- **Every router** lowers it by 1. ("Per hop" means per router.)
- **Switches don't change TTL.** The **destination** doesn't lower it either.
- TTL **does not prevent** routing loops. It only makes sure a looping packet **eventually dies**. The loop stays until the wrong routes are fixed.
- A routing loop also **wastes bandwidth**: each looping packet crosses the same link many times before it dies.

### Key facts

- **NAT changes IP addresses**, not MACs. A MAC change between hops is normal routing, not NAT or spoofing.
- Routers forward based on the **destination IP only**.

### Reading ping results 🏓

| Message | Meaning | What it tells you |
|---|---|---|
| `Reply from 10.1.1.1: Destination net unreachable.` | A router (10.1.1.1) has **no route** | **Which router** is missing the route |
| `Reply from <router>: TTL expired in transit.` | TTL reached 0 | Strong sign of a **routing loop** |
| `Request timed out.` | **No reply** came back | The failure could be **anywhere**: gateway, a router dropping silently, Server down, firewall, or the **return path** |

🧠 **Remember:** traffic has two directions. The destination needs a route **back** to the source too.

---

## 🔹 Concept 0.2: The Routing Table

### What it is 🗂️

The routing table is the router's list of **destination networks it knows about**, and how to reach each one.

### What one route entry contains

| Question | Field | Example |
|----------|-------|---------|
| 📍 Where to? | Destination network (prefix) | 172.16.5.0/24 |
| ➡️ Hand it to whom? | Next hop | 192.168.12.2 |
| 🚪 Out of which port? | Exit interface | Gi0/1 |
| 🏷️ How was it learned? | Route source (code letter) | O = OSPF |

### Where routes come from 🌱

| Code (Cisco) | Source | How it gets there |
|------|--------|-------------------|
| **C** | Connected | Automatic, when an interface has an IP and is **up/up** |
| **L** | Local | Automatic: the router's **own interface IP** as a /32 |
| **S** | Static | Manually configured by an engineer |
| **O / D / B** | OSPF / EIGRP / BGP | Learned from other routers |
| **S\*** | Default route (0.0.0.0/0) | Catch-all: *"if nothing else matches, send it here"* |

### Sample output 💻

```
R1# show ip route

Gateway of last resort is 192.168.12.2 to network 0.0.0.0

S*   0.0.0.0/0 [1/0] via 192.168.12.2
C    10.1.1.0/24 is directly connected, GigabitEthernet0/0
L    10.1.1.1/32 is directly connected, GigabitEthernet0/0
C    192.168.12.0/24 is directly connected, GigabitEthernet0/1
L    192.168.12.1/32 is directly connected, GigabitEthernet0/1
O    172.16.5.0/24 [110/2] via 192.168.12.2, 00:15:32, GigabitEthernet0/1
```

Reading the OSPF line:

```
O    172.16.5.0/24   [110/2]   via 192.168.12.2   00:15:32   GigabitEthernet0/1
│         │             │              │              │              │
Source  Destination  AD/Metric      Next hop     Age            Exit interface
```

- **Gateway of last resort** = Cisco's name for the default route's next hop.
- Juniper (`show route`) calls connected routes **Direct**.

### C vs L 🏘️🏠

Configuring `ip address 10.1.1.1 255.255.255.0` on Gi0/0 adds two lines:

| | **C (Connected)** | **L (Local)** |
|---|---|---|
| Example | 10.1.1.0/24 | 10.1.1.1/32 |
| Meaning | "This whole network is connected to me" (the street) | "This one address is ME" (my house) |
| Prefix | The interface mask | Always /32 |
| Used for | Forwarding to **other devices** on that link | Traffic **for the router itself** (ping, SSH) |
| What the router does | **ARP for the destination itself** (no next-hop router needed), then forwards out that interface | **Keeps it**, processes it, and replies. Not forwarded. |

- 10.1.1.1 matches both lines. **L wins** because /32 is more specific (see LPM).
- Older Cisco IOS (before 15) didn't display L routes. Junos shows the pair as **Direct** and **Local**.

### Interface state controls C and L ⚠️

A router keeps C and L routes **only while the interface is up/up and has an IP address**. If the interface goes down, both are **removed** immediately, because the router can no longer reach that network.

When they're gone, traffic for that network **falls to the default route** and goes the **wrong way** (dropped further on, or looping).

When the interface comes back **up/up**, C and L **return automatically**. No manual work is needed.

### `show ip interface brief` states

| Status / Protocol | Meaning |
|---|---|
| up / up | ✅ Working |
| down / down | 🔌 Physical problem: cable, switch port, or far end down |
| administratively down / down | 🛑 Someone ran `shutdown`. Fix with `no shutdown`. |

### Real-world troubleshooting method 🔍

1. Get the user's **IP and gateway**, so you know which network R1 **must** have as connected.
2. Run `show ip route <user IP>`. If it answers with the **default route** for a network that should be connected, the C route is missing.
3. Run `show ip interface brief` to check the interface state.
4. **Before fixing, find out why.** Check change tickets, the maintenance calendar, `show logging`, and command accounting (TACACS+). A shutdown may be deliberate.
5. Use **baselines**: design docs, config backups, monitoring alerts (an interface-down alert often comes before user complaints).

---

## 🔹 Concept 0.3: Longest-Prefix Match (LPM)

### Prerequisite: prefix length

The **/number** tells you how much of the address is **fixed** (the network part).

| Prefix | Mask | Fixed part | Example | Range | Addresses |
|---|---|---|---|---|---|
| /0 | 0.0.0.0 | Nothing | 0.0.0.0/0 | Every IP | ~4.3 billion |
| /8 | 255.0.0.0 | 1st number | 10.0.0.0/8 | 10.x.x.x | ~16.7 million |
| /16 | 255.255.0.0 | 1st and 2nd | 10.1.0.0/16 | 10.1.0.0 to 10.1.255.255 | 65,536 |
| /24 | 255.255.255.0 | First three | 10.1.1.0/24 | 10.1.1.0 to 10.1.1.255 | 256 |
| /32 | 255.255.255.255 | All four | 10.1.1.20/32 | Only 10.1.1.20 | 1 |

> **Bigger prefix number = smaller range = more specific.**

```
/0 🌍 world  ➡️  /8 🏙️ city  ➡️  /16 🏘️ area  ➡️  /24 🛣️ street  ➡️  /32 🏠 house
```

**How to check a match:** compare **only the fixed part** of the network with the IP.
- 10.0.0.0/8 vs 10.1.1.20 ➡️ fixed part **10**, IP starts with **10** ➡️ ✅ match
- 10.1.2.0/24 vs 10.1.1.20 ➡️ fixed part **10.1.2**, IP starts with **10.1.1** ➡️ ❌ no match

One IP can match **many** routes at once.

(Prefixes such as /26 and /30 split a number partway. These are covered later.)

### The LPM rule 🔑

> **When several routes match, the router uses the one with the longest prefix.**

Always **two steps**:

```
STEP 1 🔍  Which routes MATCH the destination?   (throw away the rest)
               ⬇️
STEP 2 📏  Among those, which has the LONGEST prefix?   ➡️ use it
```

A route that **doesn't match** is never used, however long its prefix is.

### Example

```
S*   0.0.0.0/0      via Internet
O    10.0.0.0/8     via R2
S    10.1.1.0/24    via R3
```

| Packet to | Step 1: routes that match | Step 2: winner | Goes to |
|---|---|---|---|
| 10.1.1.20 | /0, /8, /24 | /24 | R3 |
| 10.1.2.5 | /0, /8 | /8 | R2 |
| 10.200.0.1 | /0, /8 | /8 | R2 |
| 172.16.1.1 | /0 | /0 | Internet |

### Production notes 🏭

- A new, more specific route **pulls traffic** away from a broader route, but **only for its own range**. Adding 10.1.1.0/24 does not affect 10.1.5.5.
- Don't read the whole table. Ask the router which route it uses:

| Vendor | Command |
|---|---|
| Cisco IOS-XE / NX-OS, Arista EOS | `show ip route 10.1.1.20` |
| Juniper Junos | `show route 10.1.1.20` |

---

## 🔹 Concept 0.4: Administrative Distance (AD)

### The problem

The router learns the **same prefix** from **different sources**:

```
OSPF:    10.1.1.0/24 ➡️ via R2
Static:  10.1.1.0/24 ➡️ via R3
```

The prefixes are equal, so LPM can't decide.

### What AD is 🔑

> **AD is a trust score for each route source. Lower AD = more trusted.**

The route from the most trusted source is installed in the routing table.

📦 Analogy: a stranger and a traffic police officer give you different directions. You trust the officer.

### Default AD values (Cisco)

| Route source | AD |
|---|---|
| Connected | **0** |
| Static | **1** |
| eBGP | 20 |
| EIGRP | 90 |
| OSPF | **110** |
| RIP | 120 |
| iBGP | 200 |
| Unusable | 255 (never installed) |

### On the CLI

```
O    172.16.5.0/24 [110/2] via 192.168.12.2
S*   0.0.0.0/0     [1/0]   via 192.168.12.2
                    │  │
                   AD  Metric
```

### The losing route 🔄

- It is **not installed** in the routing table, but it **isn't deleted**. It stays in the protocol's own database.
- If the winner disappears (for example, the static route is removed), the next-best route is **installed automatically and immediately**. No manual work is needed.

### LPM vs AD ⚠️

AD **only** compares routes for the **exact same prefix**. Routes with different prefixes don't compete; both are installed.

```
S  10.0.0.0/8     [1/0]    ✅ installed
O  10.1.1.0/24    [110/2]  ✅ installed
```

A packet for 10.1.1.20 uses the **/24 via OSPF**, because LPM picks the longest match. The static route's lower AD is irrelevant.

- **AD** decides which source's route **gets into** the table (same prefix only).
- **LPM** decides which installed route a **packet uses**.

### Multi-vendor 🔀

Same idea, different numbers. Juniper calls it **preference**.

| Source | Cisco IOS / NX-OS | Juniper Junos | Arista EOS |
|---|---|---|---|
| Connected | 0 | 0 | 0 |
| Static | 1 | 5 | 1 |
| OSPF (internal) | 110 | 10 | 110 |
| eBGP | 20 | 170 | 200 |

🏭 In a mixed-vendor network, routers can choose **different winners** for the same routes. That's a classic cause of asymmetric routing.

---

## 🔹 Concept 0.5: Metrics

### The problem

One protocol finds **two paths** to the same prefix. Same prefix and same AD, so neither LPM nor AD can decide.

### What a metric is 🔑

> **A metric is the cost a routing protocol calculates for a path. Lower metric = better path.**

📦 Analogy: a maps app picks the route with the lowest travel time, not the fewest turns.

### Each protocol measures differently

| Protocol | Metric based on |
|---|---|
| RIP | Hop count (number of routers) |
| OSPF | Cost, mainly from link bandwidth (faster = lower) |
| EIGRP | Bandwidth + delay combined |
| BGP | No single metric; a list of attributes |

Fewer routers does **not** always mean a better path.

### Example

```
Path A:  R1 ──(100)── R2 ──(100)── 10.5.5.0/24              Total cost = 200
Path B:  R1 ──(1)── R3 ──(1)── R4 ──(1)── 10.5.5.0/24        Total cost = 3
```

- OSPF picks **Path B** (cost 3), even though it has more routers.
- RIP would pick **Path A** (fewer hops).

### On the CLI

```
O    10.5.5.0/24 [110/3] via <R3>, GigabitEthernet0/2
                  │   │
                 AD  Metric
```

The losing path isn't in the routing table, but the protocol keeps it in its own database and installs it **automatically** if the best path fails.

### Equal metrics: ECMP ⚖️

When paths have the **same metric**, the router installs **all of them** and shares traffic. This is **ECMP (Equal-Cost Multi-Path)**.

```
O    10.5.5.0/24 [110/20] via <R2>, GigabitEthernet0/1
                 [110/20] via <R3>, GigabitEthernet0/2
```

Two "via" lines for one prefix = ECMP. Routers normally share traffic **per flow**: all packets of one conversation take the same path, so they arrive in order.

### Metrics only compare within one protocol ⚠️

An OSPF cost and an EIGRP metric are like kilometres and minutes: they can't be compared.

| Situation | Decided by |
|---|---|
| Different prefix lengths | LPM |
| Same prefix, different protocols | AD |
| Same prefix, same protocol, different paths | Metric |

Example: OSPF 10.5.5.0/24 cost 20 (AD 110) vs EIGRP 10.5.5.0/24 metric 3072 (AD 90) ➡️ **EIGRP wins** on AD. The metrics are never compared.

🏭 With ECMP, one user may take one path and another user the other. If only one path is broken, **some users fail and others work**. That pattern often points to an ECMP path problem.

---

## 🔹 Concept 0.6: RIB vs FIB

### Control plane and data plane 🧠💪

| | 🧠 Control plane | 💪 Data plane |
|---|---|---|
| Job | **Decides** where traffic should go | **Moves** the packets |
| Examples | OSPF/BGP, choosing best routes (LPM, AD, metric) | Lookup, MAC rewrite, sending out the interface |
| Runs on | Router CPU (slower) | Often dedicated hardware chips (very fast) |

📦 Analogy: the airport control tower (plans) vs the ground crew (moves the planes).

### The two tables

| | RIB (Routing Information Base) | FIB (Forwarding Information Base) |
|---|---|---|
| What it is | The routing table | A fast copy of the best routes, ready for forwarding |
| Built by | Control plane | Built from the RIB (+ next-hop MAC from ARP) |
| Used by | Humans and protocols | Data plane, for every packet |
| Cisco command | `show ip route` | `show ip cef` |

> 🔑 **Packets are forwarded using the FIB, not the RIB.**

📦 Analogy: the RIB is the full textbook; the FIB is the one-page cheat sheet used during the exam.

```
OSPF / BGP / Static / Connected
            ⬇️   (LPM, AD, metric)
        🧠 RIB
            ⬇️
        💪 FIB (+ ARP)
            ⬇️
   Hardware chips ➡️ forward packets
```

### When RIB ≠ FIB ⚠️

`show ip route` looks fine, but traffic fails.

| Cause | What's happening |
|---|---|
| Hardware table full | The chip can hold only so many routes; new routes stay in the RIB but can't be programmed |
| Next-hop MAC unknown | ARP for the next hop fails, so the frame can't be built |
| Software bug or delay | The RIB-to-FIB copy failed or lags |

Don't stop at `show ip route`. When the route looks right but traffic fails, check the FIB.

### Commands by vendor

| Vendor | RIB | FIB |
|---|---|---|
| Cisco IOS-XE | `show ip route <ip>` | `show ip cef <ip>` |
| Cisco NX-OS | `show ip route <ip>` | `show forwarding route <ip>` |
| Juniper Junos | `show route <ip>` | `show route forwarding-table destination <ip>` |
| Arista EOS | `show ip route <ip>` | Platform-specific; table usage with `show hardware capacity` |

CEF (Cisco Express Forwarding) is Cisco's FIB system.

### Which plane is the problem? 🔑

Ask one question: **is the RIB correct?**

```
❌ No: route missing or wrong        ➡️  🧠 CONTROL PLANE
✅ Yes, but packets still don't move  ➡️  💪 DATA PLANE
```

- Who caused it (human error, etc.) does **not** decide the plane.
- When the control plane fails, the FIB also loses the route, but only as a **consequence**. The root cause is still the control plane, and that's where troubleshooting starts.

| Example | Plane |
|---|---|
| OSPF/BGP neighbour down, route gone from RIB | Control |
| Wrong next hop typed in a static route | Control |
| Route never learned because of wrong OSPF config | Control |
| RIB correct, FIB missing (hardware table full) | Data |
| RIB and FIB correct, ARP for next hop fails | Data |
| RIB and FIB correct, CRC errors on the link | Data |
| RIB and FIB correct, link 100% full, packets dropped | Data |

### CRC errors and congestion

- **CRC errors:** each Ethernet frame carries a check value. If it doesn't match on arrival, the frame was corrupted on the wire and is thrown away. Causes: bad cable, faulty optics, dirty fibre, duplex mismatch. Seen in `show interfaces` as input errors / CRC.
- **Congestion:** the link is full, so the router can't send packets fast enough and drops them. Seen in `show interfaces` as **output drops**. Fixes include more capacity, spreading load (ECMP), or QoS.

---

## 🔹 Concept 0.7: Recursive Routes and Next-Hop Resolution

### The idea 🔑

> If a route's next hop is **not directly connected**, the router looks up the **next hop's IP** in its routing table to find a next-door router. This second lookup is a **recursive lookup**.

📦 Analogy: a parcel for **Delhi**. Notebook line 1: *"Delhi ➡️ send to the Mumbai hub"* (far away). Notebook line 2: *"Mumbai hub ➡️ Gate 1 truck driver"* (right next to you). You hand the parcel to the Gate 1 driver.

### Example

```
[R1] ──Gi0/1── [R2 192.168.12.2] ────── [R5 5.5.5.5] ────── 172.20.0.0/16
```

```
S    172.20.0.0/16 [1/0] via 5.5.5.5
O    5.5.5.5/32 [110/20] via 192.168.12.2, GigabitEthernet0/1
```

Packet for **172.20.9.9**:

```
Lookup 1 🔍  Where is 172.20.9.9?  ➡️  172.20.0.0/16 says: via 5.5.5.5 (far away, look again)
Lookup 2 🔍  Where is 5.5.5.5?     ➡️  5.5.5.5/32 says: via 192.168.12.2, Gi0/1 (next door ✅)
Hand over 🚚 ARP for 192.168.12.2, send out Gi0/1
```

- The router always starts with the **packet's destination**, then looks up the next hop.
- The packet is always handed to a **directly connected** router.
- **ARP is for an IP address** (192.168.12.2), sent out of the interface (Gi0/1). ARP is never "for an interface".
- The far-away next hop (5.5.5.5) only tells the router **which direction** to go.

### How does R1 know which neighbour can reach the far-away next hop?

It doesn't guess or ask at packet time. The answer is **already in the routing table**, filled in **beforehand**:
- **Routing protocols:** neighbours advertise the networks they can reach (covered in the OSPF/EIGRP/BGP modules).
- **Static routes:** an engineer configures it.
- No neighbour advertises it ➡️ no route (default route used if present). Several do ➡️ metric decides (equal = ECMP).

### Connection to the FIB

The recursion is done **once**, when the FIB is built. The FIB stores the final answer:

```
R1# show ip cef 172.20.9.9
172.20.0.0/16
  nexthop 192.168.12.2 GigabitEthernet0/1
```

### When it breaks ⚠️

```
Route to 5.5.5.5 disappears  ➡️  "via 5.5.5.5" can't be resolved  ➡️  172.20.0.0/16 removed from the RIB
```

- The static route **stays in the config** but is **removed from the RIB**. It returns automatically when 5.5.5.5 is reachable again.
- One missing next-hop route can remove **many** routes at once (with BGP, possibly thousands).
- This is a **control-plane** problem (the RIB is wrong). Investigate why the next-hop route disappeared (e.g. OSPF neighbour down).

### Where it's used 🏭

- **BGP:** next hops are often routers several hops away, reached through the IGP (e.g. OSPF).
- **Static routes** pointing to a remote IP.

### Multi-vendor 🔀

| Vendor | Static route with a far-away next hop |
|---|---|
| Cisco IOS-XE / NX-OS, Arista EOS | Recursive lookup happens automatically |
| Juniper Junos | Next hop must be directly connected by default; add the `resolve` option to allow recursion |

---

## 🔹 Concept 0.8: Redistribution Basics

### The problem

```
 [HQ-RTR] ──── OSPF ──── [R1] ──── EIGRP ──── [BR-RTR]
 (OSPF only)          (OSPF + EIGRP)         (EIGRP only)
 10.10.0.0/16                                172.30.0.0/16
```

- **Each protocol only advertises its own routes, to its own neighbours.**
- R1's routing table has both `O 10.10.0.0/16` and `D 172.30.0.0/16`, but R1's OSPF doesn't advertise EIGRP routes, and R1's EIGRP doesn't advertise OSPF routes.
- Result: HQ-RTR has no route to the branch, and BR-RTR has no route to HQ.

📡 Analogy: two monitoring systems. NMS-A receives branch SNMP traps, NMS-B receives HQ traps. They don't share alerts unless you configure forwarding between them.

### What redistribution is 🔑

> **Redistribution: a router takes routes it learned from one source and advertises them into another routing protocol.**

- Configured on the **boundary router**: the router that runs **both** protocols (here, **R1**).
- A router can only redistribute routes that are **in its own routing table**, from a protocol it **runs**. Configuring it on HQ-RTR does nothing: HQ-RTR doesn't run EIGRP and doesn't have the branch route.
- Never automatic; it must be configured.
- **One direction at a time**, and the direction is **protocol ➡️ protocol** (e.g. EIGRP ➡️ OSPF), not router to router.

| From | Into | Typical reason |
|---|---|---|
| Static | OSPF | Share a manually configured route with the whole network |
| Connected | OSPF / EIGRP | Advertise a network without running the protocol on that interface |
| EIGRP | OSPF (and back) | Mergers, migrations |
| OSPF | BGP | Advertise internal networks to an ISP (always with filters; in practice often done with BGP `network` statements instead) |

### Both directions ↔️

| Config on R1 | Result |
|---|---|
| EIGRP ➡️ OSPF | HQ-RTR learns `O E2 172.30.0.0/16 [110/20] via R1` |
| OSPF ➡️ EIGRP | BR-RTR learns `D EX 10.10.0.0/16 via R1` |

Traffic needs routes in **both directions** (the return path).

### Metrics 📏

Metrics don't translate between protocols, so the boundary router assigns a new one:
- Into **OSPF** on Cisco: default metric **20**, so setting one is optional.
- Into **EIGRP** (and RIP) on Cisco: usually **must set a metric**, or the routes aren't used.

```
router eigrp 100
 redistribute ospf 1 metric <values>
```

### External route codes

| Code | Meaning |
|---|---|
| O E1 / O E2 | OSPF route redistributed from another source |
| D EX | EIGRP route redistributed from another source |

🔀 Juniper: no `redistribute` command. Write a **policy** that matches the routes and **export** it into the protocol.

### Risks ⚠️

**1. Routes coming back (two boundary routers, both directions):**

```
                ┌──── [R1] ────┐
 [HQ: OSPF] ────┤              ├──── [Branch: EIGRP]
                └──── [R2] ────┘

172.30.0.0/16 (EIGRP) ➡️ R1: into OSPF ➡️ R2: back into EIGRP
Branch routers learn their own network from the wrong direction ➡️ routing loop
```

📡 Analogy: NMS-A forwards to NMS-B and NMS-B forwards back to NMS-A, so alerts bounce forever (an alert storm).

**2. Redistributing too much:** e.g. a full Internet BGP table (900,000+ routes) into OSPF can overload routers and fill hardware tables.

### Fixes 🏷️

| Fix | What it is | Purpose |
|---|---|---|
| **Route tag** | A number attached to a route during redistribution (e.g. tag 100) | The other boundary router is told *"don't redistribute tag 100 back"*. Stops routes returning. |
| **Filter** | A list of allowed or blocked routes | Redistribute **only what's needed**, block everything else |

Configuration of tags and filters is covered in Module 5.

---

## 🧩 How the Concepts Fit Together

```
Routes learned from several sources (C, L, S, OSPF, BGP…)
   (redistribution can copy routes from one protocol into another on a boundary router)
        ⬇️
Same prefix from more than one source?  ➡️  AD picks one (lowest wins)
        ⬇️
Same prefix, same protocol, several paths?  ➡️  Metric picks (lowest wins; equal = ECMP)
        ⬇️
Routing table (many prefixes installed)
        ⬇️
Packet arrives  ➡️  LPM: find all matches, use the longest
        ⬇️
Next hop far away?  ➡️  Recursive lookup until a directly connected next hop is found
        ⬇️
(Control plane above: RIB. Data plane below: FIB.)
        ⬇️
Next hop + exit interface  ➡️  ARP  ➡️  new frame  ➡️  send (TTL − 1)
```

---

## ✅ Key Takeaways

1. IPs are end-to-end. MACs are rewritten at every router.
2. Remote traffic goes to the default gateway.
3. TTL limits loops but does not fix them.
4. "Unreachable" names the router with the problem. "Timed out" doesn't, and the problem may be on the return path.
5. C and L routes exist only while the interface is up/up with an IP.
6. A missing route plus a default route means traffic quietly goes the wrong way.
7. LPM: find every match first, then pick the longest.
8. AD only compares the same prefix. Lower wins.
9. Metric picks between paths of the **same protocol**. Lower wins; equal metrics give ECMP.
10. Packets use the FIB. A route in `show ip route` can still fail to forward.
11. RIB wrong or missing = control plane. RIB right but packets don't move = data plane.
12. Recursive lookup: destination first, then the next hop, until a directly connected router is found. If the next hop becomes unreachable, every route that depends on it is removed.
13. Protocols don't share routes by default. Redistribution is configured on the boundary router (runs both protocols), one protocol-to-protocol direction at a time. Use tags and filters to prevent loops and leaks.
14. Always find out **why** something changed before fixing it.
