# Network architecture

## Problem and design

The scenario requires dependable communication among five healthcare hubs. A segmented LAN at each site separates clinical, administrative and pharmacy traffic. A ring (five WAN links) offers an alternate path after a single WAN link failure without the ten links needed for a five-node full mesh. Multiple failures, router failures and access-switch failures are not covered by that design alone.

```mermaid
flowchart TB
  CAN["Canberra · R1-CAN
70 required endpoints"]
  HOB["Hobart · R2-HOB
35"]
  DAR["Darwin · R3-DAR
25"]
  GC["Gold Coast · R4-GC
15"]
  NEW["Newcastle · R5-NEW
10"]
  CAN ---|172.16.60.0/30| HOB
  HOB ---|172.16.60.4/30| DAR
  DAR ---|172.16.60.8/30| GC
  GC ---|172.16.60.12/30| NEW
  NEW ---|172.16.60.16/30| CAN
  CAN --- SW["Canberra switch · 802.1Q"]
  SW --- CORE["VLAN 40 · 172.16.51.130
Central services"]
  SW --- DEP["VLAN 10 Medical · 20 Admin · 30 Pharmacy
Voice VLAN 50"]
```

Each site is represented by a router and access switch, with departmental PCs, printers and IP phones. The Canberra shared server provides central services. Full production scale would require additional access switching, redundancy and capacity planning.

## Implementation sequence (portfolio summary)

1. Plan nonoverlapping VLSM blocks and default gateways; allocate /30 WAN links.
2. Connect routers and switches, assign WAN interface addresses and enable links.
3. Configure OSPFv2 process 1, area 0; use LAN passive interfaces to avoid unnecessary OSPF hellos on endpoint VLANs.
4. Create departmental VLANs and 802.1Q trunks; route through router subinterfaces; configure shared and voice VLANs where required.
5. Configure DHCP, relay and DNS. Validate each PC's address, gateway and name resolution; reserve printer and infrastructure addresses.
6. Apply access policies, SSH and port security; configure the selected IPsec tunnel and IPS.
7. Validate reachability, alternate routing, services and monitoring. Save a known-good configuration and record the limitations.

## Data flow example

A Canberra medical workstation reaches the central service or an approved remote medical endpoint through its access switch, an 802.1Q trunk, its router subinterface and the routed WAN when needed. The router applies the relevant ACL and, on selected traffic crossing the configured Canberra–Hobart VPN, IPsec. At the destination, routing and switching deliver traffic to the endpoint.

HTTP name resolution is demonstrated in the lab. HTTPS/TLS, robust identity controls and production EHR security are recommendations, not implemented evidence.

## Evidence

- [Initial ring](../screenshots/01_initial_ring_topology.png)
- [Final topology](../screenshots/02_final_topology.png)
- [Failover](../screenshots/03_ospf_failover.png)
- [VLAN trunk](../screenshots/04_vlan_trunks.png)
