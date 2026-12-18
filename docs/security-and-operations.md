# Security and network operations

| Control | Intended use | Observed scope |
| --- | --- | --- |
| Departmental ACLs | Allow approved intra-department traffic and shared services | Medical PC reachability captured; denied interdepartmental traffic is reported but not visible in the supplied figure |
| SSHv2 | Encrypted device administration | Canberra router shows version 2 enabled and an admin CLI prompt; earlier unsuccessful login attempts also appear |
| Sticky MAC | Limit devices on access ports | Canberra Fa0/1 secure-up; 1 sticky MAC; 0 recorded violations |
| WAN-FILTER ACL | Filter WAN traffic | Permit/deny counters shown; five denied matches in final capture |
| IPsec | Protect selected Canberra–Hobart traffic | ESP tunnel mode active inbound/outbound, AES-256 and SHA-HMAC shown; one send error |
| IPS | Signature-based inspection | Inbound rule on Canberra WAN interfaces; 1 active signature; no demonstrated blocking |
| SNMP/NTP | Visibility and synchronized logs | Read-only SNMP setting (community redacted); NTP stratum 2 at Canberra, but date incorrect |

The WAN ACL is stateless packet filtering, not a production stateful firewall. IPsec evidence does not demonstrate full five-site coverage, replay protection or equivalent encryption during ring failover.

## Operational playbook

- Establish normal values for interface utilisation, errors, latency and loss.
- Inspect OSPF neighbor changes, route tables, DHCP capacity, ACL counters and VPN SA counters after configuration changes.
- For a connectivity issue: confirm physical link/interface status, endpoint addressing and gateway; test local then remote connectivity; inspect VLAN/trunk state, route selection, ACLs and service availability; retest and document the result.
- Save and verify configuration backups; keep sensitive backups access-controlled and encrypted.
- Validate correct time source and central logging. Prefer authenticated SNMPv3 rather than a shared community string; implement real polling and alerting.
- Production priorities: stateful firewall, modern VPN configuration and wider coverage, updated IDS/IPS signatures, least-privilege management, HTTPS, redundancy, validated backups and full policy tests.

No passwords, pre-shared keys or community strings are published in this documentation.
