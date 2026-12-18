# Test matrix and evidence

These observations are from the final report's embedded screenshots, not a fresh run. The screenshots preserve original outputs except topology cropping and the redacted SNMP community command. Results apply only to the selected simulated devices and test paths.

| Test | Captured evidence | Assessment | File |
| --- | --- | --- | --- |
| Initial/topology | 5-router ring and final representative endpoints | Design shown | [01](../screenshots/01_initial_ring_topology.png), [02](../screenshots/02_final_topology.png) |
| OSPF failover | Link shutdown, neighbor down, 5/5 ping afterward, changed traceroute | Alternate route shown; no measured convergence time | [03](../screenshots/03_ospf_failover.png) |
| VLANs/trunk | VLAN 10/20/30/40/50 and active trunk | Configuration visible on Canberra switch | [04](../screenshots/04_vlan_trunks.png) |
| Medical reachability | 4/4 to 172.16.50.130 and 4/4 to central server 172.16.51.130 | Reachability shown; denied-path evidence missing from this figure | [05](../screenshots/05_medical_connectivity.png) |
| DHCP | CAN-MED-PC received IPv4 address, mask, gateway, DNS | Successful client lease | [06](../screenshots/06_dhcp_lease.png) |
| Voice | Five registered phones and 5/5 ping to a voice address | Registration/reachability shown; call quality not verified | [07](../screenshots/07_voice_registration.png) |
| DNS/HTTP | NEW-ADMIN-PC opens http://medilink.test | Internal name and HTTP access shown | [08](../screenshots/08_dns_http.png) |
| SSH | SSH version 2 enabled, CLI prompt | Enabled and admin access indicated; earlier failed attempts visible | [09](../screenshots/09_ssh_v2.png) |
| Port security | Secure-up; sticky MAC count 1, violation count 0 | Learning shown, not a violation test | [10](../screenshots/10_port_security.png) |
| WAN ACL | Four 5/5 WAN pings in screenshot; permitted/denied counters, 5 deny hits | Selected WAN reachability and filtering activity shown | [11](../screenshots/11_wan_acl_counters.png) |
| IPsec | Active ESP SAs; 7 encrypted / 6 decrypted, one send error | Selected tunnel active; not full coverage or error-free | [12](../screenshots/12_ipsec_active_sa.png) |
| IPS | One active signature; inbound rule on G0/0 and G0/1 | Configuration only, no blocked-attack test | [13](../screenshots/13_ips_status.png) |
| NTP/SNMP | Stratum 2 with central server; July 2027 clock; read-only SNMP setting redacted | Synchronization shown, incorrect timestamp; no central polling proof | [14](../screenshots/14_monitoring_ntp_redacted.png) |

The original report mentions 25/25 base pings, blocked department paths, later IPsec counter increases and OSPF FULL recovery; the included screenshots do not independently establish all those results. This portfolio avoids treating them as fully verified.

## Reproduction checklist (run only in your local simulation)

1. Open a working copy of the approved Packet Tracer lab; allow OSPF to converge. Record baseline interface status and neighbor relationships on all routers.
2. From Canberra, ping each WAN peer and remote departmental test PC. Record source, destination, expected policy and reply count. Use traceroute to inspect the baseline route.
3. Simulate the Canberra–Hobart link failure by administratively disabling the relevant interface on a **copy of the lab**. Wait for routing to reconverge, repeat ping/traceroute, then restore the interface and confirm OSPF FULL. Record elapsed time separately if measured.
4. Verify VLAN assignments, trunk membership, subinterfaces and DHCP address/gateway/DNS on each representative endpoint.
5. Test allowed departmental flows and denied cross-department flows separately. Verify shared server and HTTP lookup; capture ACL counters before and after.
6. Verify SSH, sticky MAC behavior, IPsec counters before and after permitted traffic, IPS logs and NTP time. Never capture passwords or secret configuration values in screenshots.
7. Restore all links, confirm reachability, save the test copy and document any failures honestly.

## Evidence to capture next

- All-site departmental allow/deny test matrix.
- OSPF neighbor recovery and measured convergence.
- Wider VPN coverage, IPsec counters across failover, and investigation of the send error.
- Port-security violation behavior and controlled IPS detection/blocking.
- Correct timestamps, authenticated monitoring, remote log receipt and backup/restore proof.

## Source and image handling

Images correspond to figures 1–14 in the final academic report, in the same order. Images 01–02 are cropped to remove the application title bar with personal local paths; image 14 has an opaque redaction over the visible SNMP community command. Other captures are re-encoded as PNG without changes to displayed content. All extracted evidence remains subject to permission review before public distribution.
