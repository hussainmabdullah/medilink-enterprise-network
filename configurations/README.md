# Verification command reference

These are illustrative Cisco IOS commands to inspect the lab in Packet Tracer; this is not an export of device configurations. Command availability differs by simulated model and IOS image.

| Area | Commands |
| --- | --- |
| Interfaces | `show ip interface brief`, `show interfaces` |
| OSPF | `show ip ospf neighbor`, `show ip route ospf` |
| WAN path | `ping 172.16.60.6`, `traceroute 172.16.60.6` |
| VLANs | `show vlan brief`, `show interfaces trunk` |
| Access policy | `show access-lists` |
| SSH | `show ip ssh` |
| Port security | `show port-security interface fa0/1` |
| VPN | `show crypto isakmp sa`, `show crypto ipsec sa` |
| IPS | `show ip ips all` |
| Operations | `show ntp status`, `show ntp associations`, `show logging` |
| Voice | `show ephone` on the relevant router |

For DHCP, DNS and HTTP, use the end device Desktop IP Configuration, Command Prompt and Web Browser tools; inspect server Services settings. Do not publish raw `show running-config`, startup configs or server exports without manually reviewing secrets.

No copy-paste deployment configuration is provided; exact binary settings require review.
