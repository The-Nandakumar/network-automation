# 🌐 Routing Protocols Notes

Structured notes from a CCNA-to-CCNP routing protocols learning path, focused on production engineering and troubleshooting. Examples cover Cisco IOS-XE / NX-OS, Juniper Junos and Arista EOS.

## 📚 Modules

| # | Module | File | Status |
|---|--------|------|--------|
| 0 | Routing Fundamentals | [routing-fundamentals.md](routing-fundamentals.md) | ✅ Concepts done, assessment in progress |
| 1 | Static Routing | — | ⬜ Not started |
| 2 | RIP (distance-vector concepts) | — | ⬜ Not started |
| 3 | OSPF | — | ⬜ Not started |
| 4 | EIGRP | — | ⬜ Not started |
| 5 | Redistribution & Route Policy | — | ⬜ Not started |
| 6 | BGP | — | ⬜ Not started |
| 7 | IS-IS (optional) | — | ⬜ Not started |

## 🧭 Module 0 at a glance

| Concept | Key idea |
|---|---|
| 0.1 Packet forwarding | IPs are end-to-end; MACs are rewritten at every router; TTL limits loops but doesn't fix them |
| 0.2 Routing table | Prefix + next hop + exit interface + source; C/L routes depend on interface state |
| 0.3 Longest-prefix match | Find every matching route, then use the longest prefix |
| 0.4 Administrative distance | Trust score between sources for the same prefix; lower wins |
| 0.5 Metrics | Path cost within one protocol; lower wins; equal = ECMP |
| 0.6 RIB vs FIB | Control plane builds the RIB; the data plane forwards with the FIB |
| 0.7 Recursive routes | Far-away next hops are looked up again until a connected next hop is found |
| 0.8 Redistribution | Configured on the boundary router; one protocol-to-protocol direction at a time; tags and filters prevent loops |
