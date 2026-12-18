# IPv4 addressing and VLSM

LAN pool: `172.16.50.0/23` (512 total addresses). WAN pool: `172.16.60.0/27` (32 total addresses).

The 15 departmental requirements total **155 endpoints**. Each subnet reserves its first usable address as the default gateway. A subnet with h host bits has 2^h − 2 usable addresses (for these conventional IPv4 subnets), so Canberra Medical's 30 endpoints plus gateway require a /26 with 62 usable addresses. A /27 would provide only 30 usable addresses.

The 15 listed departmental allocations occupy **304 total addresses** (including network and broadcast addresses); the /27 shared services block adds 32, for 336 before voice allocations. These figures are calculated from the reported final allocations, not the earlier 272-address planning figure in the source report. The /24 pool would be too small. Exact voice subnet masks and remaining address availability should be confirmed from the lab.

## Departmental and core services LANs

| Site | VLAN & Department | Req. Hosts | Network Address | Prefix / Subnet Mask | Default Gateway | Usable Endpoint Range | Broadcast Address |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Canberra | VLAN 10 – Medical | 30 | 172.16.50.0 | /26 (255.255.255.192) | 172.16.50.1 | 172.16.50.2 – 172.16.50.62 | 172.16.50.63 |
| Canberra | VLAN 20 – Admin | 25 | 172.16.50.64 | /27 (255.255.255.224) | 172.16.50.65 | 172.16.50.66 – 172.16.50.94 | 172.16.50.95 |
| Canberra | VLAN 30 – Pharmacy | 15 | 172.16.50.96 | /27 (255.255.255.224) | 172.16.50.97 | 172.16.50.98 – 172.16.50.126 | 172.16.50.127 |
| Hobart | VLAN 10 – Medical | 15 | 172.16.50.128 | /27 (255.255.255.224) | 172.16.50.129 | 172.16.50.130 – 172.16.50.158 | 172.16.50.159 |
| Hobart | VLAN 20 – Admin | 12 | 172.16.50.160 | /28 (255.255.255.240) | 172.16.50.161 | 172.16.50.162 – 172.16.50.174 | 172.16.50.175 |
| Hobart | VLAN 30 – Pharmacy | 8 | 172.16.50.176 | /28 (255.255.255.240) | 172.16.50.177 | 172.16.50.178 – 172.16.50.190 | 172.16.50.191 |
| Darwin | VLAN 10 – Medical | 12 | 172.16.50.192 | /28 (255.255.255.240) | 172.16.50.193 | 172.16.50.194 – 172.16.50.206 | 172.16.50.207 |
| Darwin | VLAN 20 – Admin | 8 | 172.16.50.208 | /28 (255.255.255.240) | 172.16.50.209 | 172.16.50.210 – 172.16.50.222 | 172.16.50.223 |
| Darwin | VLAN 30 – Pharmacy | 5 | 172.16.50.224 | /28 (255.255.255.240) | 172.16.50.225 | 172.16.50.226 – 172.16.50.238 | 172.16.50.239 |
| Gold Coast | VLAN 10 – Medical | 7 | 172.16.51.0 | /28 (255.255.255.240) | 172.16.51.1 | 172.16.51.2 – 172.16.51.14 | 172.16.51.15 |
| Gold Coast | VLAN 20 – Admin | 5 | 172.16.51.16 | /28 (255.255.255.240) | 172.16.51.17 | 172.16.51.18 – 172.16.51.30 | 172.16.51.31 |
| Gold Coast | VLAN 30 – Pharmacy | 3 | 172.16.51.32 | /29 (255.255.255.248) | 172.16.51.33 | 172.16.51.34 – 172.16.51.38 | 172.16.51.39 |
| Newcastle | VLAN 10 – Medical | 4 | 172.16.51.64 | /29 (255.255.255.248) | 172.16.51.65 | 172.16.51.66 – 172.16.51.70 | 172.16.51.71 |
| Newcastle | VLAN 20 – Admin | 3 | 172.16.51.72 | /29 (255.255.255.248) | 172.16.51.73 | 172.16.51.74 – 172.16.51.78 | 172.16.51.79 |
| Newcastle | VLAN 30 – Pharmacy | 3 | 172.16.51.80 | /29 (255.255.255.248) | 172.16.51.81 | 172.16.51.82 – 172.16.51.86 | 172.16.51.87 |
| Canberra (Shared) | VLAN 40 – Core Services (Reserved) | — | 172.16.51.128 | /27 (255.255.255.224) | 172.16.51.129 | 172.16.51.130 (DHCP/DNS Server) | 172.16.51.159 |

## WAN ring addressing

| WAN Link Segment | Subnet (/30) | Mask | Local Router & Interface | Local IP Address | Remote Router & Interface | Remote IP Address | Broadcast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Canberra – Hobart | 172.16.60.0/30 | 255.255.255.252 | R1-CAN (G0/0) | 172.16.60.1 | R2-HOB (G0/0) | 172.16.60.2 | 172.16.60.3 |
| Hobart – Darwin | 172.16.60.4/30 | 255.255.255.252 | R2-HOB (G0/1) | 172.16.60.5 | R3-DAR (G0/0) | 172.16.60.6 | 172.16.60.7 |
| Darwin – Gold Coast | 172.16.60.8/30 | 255.255.255.252 | R3-DAR (G0/1) | 172.16.60.9 | R4-GC (G0/0) | 172.16.60.10 | 172.16.60.11 |
| Gold Coast – Newcastle | 172.16.60.12/30 | 255.255.255.252 | R4-GC (G0/1) | 172.16.60.13 | R5-NEW (G0/0) | 172.16.60.14 | 172.16.60.15 |
| Newcastle – Canberra | 172.16.60.16/30 | 255.255.255.252 | R5-NEW (G0/1) | 172.16.60.17 | R1-CAN (G0/1) | 172.16.60.18 | 172.16.60.19 |

Five /30 networks use 20 total WAN addresses, leaving three /30 blocks in the /27 range for potential future links.

## Verification and notes

The 16 LAN entries (including core services) are within the /23, do not overlap, and the recorded gateway is the first usable address in each subnet. The 15 departmental blocks each accommodate their listed endpoint requirement plus the gateway. These checks validate the table, not actual Packet Tracer running configurations. Additional printers and other devices must be counted during production capacity planning.

Voice service is documented with five registered extensions and addresses 172.16.51.162, .170, .178, .186 and .194. Do not treat the 172.16.51.160–255 range as entirely free; verify voice masks and assignments in the binary. Address lists represent simulated private IPv4 space.
