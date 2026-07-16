# Enterprise Network Lab Simulation

A segmented enterprise network built from scratch in VMware: firewall/router, VLAN-style network isolation, Active Directory Domain Services, and a verified firewall policy enforcing one-way segmentation between a trusted "Admin" network and an untrusted "Guest" network.

📄 **[Full report (PDF)](report/Network_Lab_Report.pdf)** — design rationale, implementation details, and test evidence.
📄 [Full report (DOCX)](report/Network_Lab_Report.docx)

## Summary

| | |
|---|---|
| **Environment** | VMware Workstation (isolated virtual lab) |
| **Firewall/Router** | pfSense CE 2.8.1 |
| **Directory Services** | Windows Server — Active Directory Domain Services + DNS |
| **Result** | Verified network segmentation with domain-joined client authentication |

## Topology

| Segment | Device / Role | Network | Purpose |
|---|---|---|---|
| WAN | pfSense (em0) | 192.168.226.0/24 (NAT) | Internet uplink |
| VLAN Admin | pfSense LAN (em1) / Windows Server DC | 192.168.88.0/24 | Trusted staff network, hosts Domain Controller |
| VLAN Guest | pfSense OPT1 (em2) | 192.168.121.0/24 | Untrusted/visitor network, isolated from Admin |

## What Was Built

1. **Network segmentation** — three isolated VMware host-only networks (WAN / Admin / Guest), routed and filtered exclusively through a central pfSense firewall.
2. **Firewall policy** — a rule blocking all Guest → Admin traffic, placed above a general allow rule, verified with live connectivity tests.
3. **Active Directory** — Windows Server promoted to a new forest root Domain Controller with integrated DNS; an Organizational Unit and domain user account were created.
4. **Domain-joined client** — a Windows client joined the domain and authenticated successfully using the new domain user account, confirming the full client → DC → AD authentication chain.
5. **Verification** — connectivity tests confirmed Guest VLAN traffic is blocked from reaching the Admin VLAN and the firewall's own LAN gateway, while Internet access remains available.

## Test Results

| Test | Expected | Result |
|---|---|---|
| Guest VLAN → Domain Controller | Blocked | ✅ 100% packet loss |
| Guest VLAN → pfSense LAN gateway | Blocked | ✅ 100% packet loss |
| Guest VLAN → Internet (8.8.8.8) | Allowed | ✅ 0% packet loss |
| Admin VLAN → Domain Controller | Allowed | ✅ 0% packet loss |

## Notable Troubleshooting

A stale firewall filter state initially caused all traffic on the newly-assigned Guest interface to silently drop, with no firewall logs generated. This was diagnosed using pfSense's packet capture and state-table tools (rather than firewall logs alone) and resolved with a full appliance reboot. Full write-up in the [report](report/Network_Lab_Report.pdf).

## Tools Used

- **pfSense CE** — firewall, routing, DHCP
- **Windows Server** — Active Directory Domain Services, DNS
- **VMware Workstation** — virtual lab platform and virtual networking
- **Kali Linux** — connectivity/segmentation test client

## Repository Structure

```
.
├── README.md
├── report/
│   ├── Network_Lab_Report.pdf
│   └── Network_Lab_Report.docx
└── screenshots/          # evidence referenced in the report
```

## Disclaimer

This project was built entirely in an isolated virtual lab (VMware Workstation) for educational and professional-portfolio purposes. No production systems or real organizational infrastructure were involved.

---
**Author:** Dương Huỳnh Gia Bảo — Information Security student, network administration & infrastructure enthusiast.
