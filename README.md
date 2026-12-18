# MediLink | Enterprise Network Design & Security

**Five-site healthcare infrastructure simulation · Cisco Packet Tracer · Cisco IOS**

A practical networking portfolio case study by **Hussain Muhammad Abdullah**. This academic lab models connectivity, network segmentation, shared services and fault recovery across five Australian healthcare locations. It is not a live healthcare network.

> Portfolio scope: this case study documents my individual technical contributions within an academic project. The original shared submission and configuration file are not included in the public repository until sharing rights and credential review are complete.

## Project at a glance

| 5 sites | 15 departmental subnets | 155 required endpoints | 5 WAN links |
| :---: | :---: | :---: | :---: |
| Canberra, Hobart, Darwin, Gold Coast, Newcastle | Medical, Administration, Pharmacy | Design requirement, not simulated device count | Redundant OSPF ring |

![Final Packet Tracer topology](screenshots/02_final_topology.png)

*Extracted from the project report; cropped to remove local file paths and interface clutter. Representative devices are shown, not every planned endpoint.*

## My technical contributions

- Designed the IPv4 LAN/WAN addressing plan with VLSM and implemented the five-router WAN topology.
- Configured OSPF area 0 routing, verified inter-site reachability and tested alternate-path routing after a simulated link failure.
- Integrated VLANs, trunks, router subinterfaces, DHCP, DNS, voice services and departmental access controls in the final simulation.
- Implemented and checked SSH, switch port security, WAN ACL filtering, a site-to-site IPsec tunnel and IPS configuration.
- Troubleshot connectivity issues, checked central services and reviewed NTP/SNMP management settings.

My focus was network implementation, integration and validation; this description does not claim exclusive authorship of all source material.

## Architecture & stack

- **Network:** Cisco 2911 routers, 2960 switches, Gigabit Ethernet WAN, IPv4, VLSM, OSPFv2, 802.1Q and router-on-a-stick.
- **Services:** central DHCP/DNS and HTTP demonstration; DHCP relay, voice VLAN and registered IP phones.
- **Security:** extended ACLs, SSHv2, sticky MAC, IPsec ESP and simulator IPS.
- **Operations:** ping, traceroute, route/neighbor inspection, NTP and read-only SNMP configuration.

## Validation highlights

| Test | Observed result | Evidence |
| --- | --- | --- |
| WAN failover | 5/5 pings after a simulated direct-link failure; alternate route shown | [OSPF failover](screenshots/03_ospf_failover.png) |
| VLAN trunk | 802.1Q carries VLANs 10–50 on the Canberra switch | [Trunk verification](screenshots/04_vlan_trunks.png) |
| Medical PC | 4/4 replies to central server | [Connectivity](screenshots/05_medical_connectivity.png) |
| DHCP | Successful lease, subnet mask, gateway and DNS populated | [DHCP lease](screenshots/06_dhcp_lease.png) |
| IPsec | Active inbound/outbound SAs on Canberra–Hobart; 7 encrypted, 6 decrypted packets and 1 send error | [IPsec evidence](screenshots/12_ipsec_active_sa.png) |

See the [full evidence index and test matrix](testing/README.md) for scope and limitations. Results are historical captures from the supplied report; the binary lab was not independently rerun for this portfolio.

## Explore the documentation

- [Network architecture and implementation](docs/architecture.md)
- [LAN and WAN addressing plan](docs/addressing.md) ([LAN CSV](docs/lan-addressing.csv), [WAN CSV](docs/wan-addressing.csv))
- [Security and operational considerations](docs/security-and-operations.md)
- [Verification commands](configurations/README.md)
- [Testing evidence and reproduction steps](testing/README.md)
- [Packet Tracer lab access](packet-tracer/README.md)

## Current limitations

The lab demonstrates selected paths only. Full departmental policy validation, end-to-end VPN coverage during failover, IPS blocking, secure central monitoring and correct NTP timestamps remain improvement opportunities. The HTTP demonstration is not a production EHR implementation.

## Contact

**Hussain Muhammad Abdullah** · Master of Information Technology student  
[LinkedIn](https://www.linkedin.com/in/hussain-muhammad-abdullah-0989a8289/) · [GitHub](https://github.com/hussainmabdullah)

## Usage and attribution

Educational portfolio summary of an academic simulation. Evidence images were extracted from the project report. No real patient data is used or represented by the scenario. No third-party or shared source materials are licensed for reuse by this README; obtain appropriate permission before republishing.
