<div align="center">

# NileTrust Secure Data Center

**A bank data center that keeps its website open, keeps its database locked away, and survives losing a core switch.**

Designed, built and tested in Cisco Packet Tracer.

![Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Devices](https://img.shields.io/badge/devices-28-6E56CF?style=flat-square)
![Zones](https://img.shields.io/badge/security_zones-7-E5484D?style=flat-square)
![Failover tests](https://img.shields.io/badge/failover_tests-4%2F4_passed-30A46C?style=flat-square)

[Video](#video) · [Topology](#topology) · [Security](#security-policy) · [Failover](#failover-tests) · [Run it](#run-it) · [Full report](docs/NileTrust_Project_Report.pdf)

</div>

## Video

https://github.com/user-attachments/assets/76d76e1b-5254-4ae4-b7b8-eca62f9901c8

The video is in Egyptian Arabic. [English version](media/niletrust-promo-en.mp4) · [Full HD Arabic file](media/niletrust-promo-ar.mp4)

## The problem

NileTrust Financial is a fictional Egyptian bank with one flat network: every server shares a broadcast domain, so one hacked web server can reach every database, and one broken uplink takes the bank offline.

We rebuilt it around four requirements:

| Requirement | How it is met |
|---|---|
| The website stays public | Web and DNS servers sit in a DMZ, published with static NAT |
| The database stays private | Extended ACLs allow only `Internet → Web → App → DB`; the DB tier cannot start a connection |
| It survives failures | HSRP gateways, OSPF rerouting, an LACP EtherChannel and dual-homed access switches |
| It reports what breaks | Central Syslog and NTP, NetFlow, SNMP and a Network Controller dashboard |

## Topology

![NileTrust topology: 28 devices in 7 security zones](docs/images/topology.png)

| Zone | VLAN | Subnet | Gateway (HSRP) | What lives there |
|---|:-:|---|---|---|
| Internet | – | `198.51.100.0/24` | – | ISP router, customers, external web server |
| Edge | – | `203.0.113.0/28` | – | R-EDGE: NAT, PAT, inbound filtering |
| Core | 99 | `10.26.3.128/30` | – | CORE1 and CORE2 (layer 3) |
| DMZ | 10 | `10.26.3.96/28` | `10.26.3.97` | WEB01, WEB02, DNS01 |
| App | 20 | `10.26.3.64/27` | `10.26.3.65` | Core banking, payments, authentication |
| Database | 30 | `10.26.3.112/29` | `10.26.3.113` | Primary, replica, backup |
| Management | 40 | `10.26.3.0/26` | `10.26.3.1` | Monitoring, admin PCs, config backups |

Public addresses come from the RFC 5737 documentation ranges.

## Security policy

Everything not listed is denied.

| From ↓ / To → | Internet | DMZ | App | DB | Management |
|---|:-:|:-:|:-:|:-:|:-:|
| **Internet** | – | HTTP/S, DNS | ❌ | ❌ | ❌ |
| **DMZ** | replies | – | HTTP | ❌ | ❌ |
| **App** | ❌ | replies | – | MySQL 3306 | ❌ |
| **DB** | ❌ | ❌ | replies | – | ❌ |
| **Management** | PAT | ✅ | ✅ | ✅ | – |

Pings needed for testing and monitoring are also allowed along these paths.

We tested it from the attacker's side, starting on the web server itself. It reaches the App tier, but the database and management networks refuse it:

<img src="docs/evidence/E11_WEB01_DMZ_to_APP_OK_DB_MGMT_Blocked.png" width="620" alt="WEB01 pings APP01 successfully but is blocked from DB01 and NMS01">

**Hardening:** SSH only from the management VLAN, port security, PortFast with BPDU Guard, an unused native VLAN, and unused ports shut down.

## Failover tests

Each failure was injected while traffic was running.

| Test | Result | Evidence |
|---|---|---|
| Cut the R-EDGE ↔ CORE1 link | OSPF rerouted through CORE2 | [E17](docs/evidence/E17_Failover_Link_Cut_Tracert_Reroute.png) |
| Cut one EtherChannel member | Po1 stayed up | [E18](docs/evidence/E18_Failover_LACP_Member_Down_Po1_Up.png) |
| Take down CORE1 completely | CORE2 became the active gateway in about 7 s | [E19](docs/evidence/E19_Failover_CORE1_Down_CORE2_Active_7s.png) |
| Bring CORE1 back | It took the active role again | [E20](docs/evidence/E20_Failover_CORE1_Back_Preempt.png) |

With CORE1 down, a customer pinging the website lost 10 of 60 pings, then service came back on its own:

<img src="docs/evidence/E21_Failover_Customer_60_Pings_50_OK.png" width="620" alt="Customer ping during the core failure: 60 sent, 50 received">

## Monitoring

<img src="dashboard/preview.png" width="620" alt="One-page NOC summary built from the test results">

- **Network Controller** tracks host reachability and the server inventory.
- **NetFlow** from R-EDGE shows who is talking to what.
- **Syslog and NTP** put every device's events on one timeline.
- **Split DNS** hides internal names from the Internet.
- **TFTP** holds configuration backups for 7 devices.

The page above is a static summary of the recorded results. Download [`dashboard/index.html`](dashboard/index.html) to open it locally.

## What went wrong

- **Two switches, both convinced they were in charge.** Both cores showed HSRP Active and OSPF would not form. We had created one by copying the other, so they shared a MAC address and each ignored the other's hellos as its own. Unique MAC addresses fixed it.
- **ACLs can break redundancy.** The implicit deny also drops HSRP hellos, so every zone ACL permits UDP 1985 first.
- **An EtherChannel that kept dropping.** The member ports disagreed on speed and duplex. Setting both explicitly on each core kept the bundle up.

## Run it

1. Install **Cisco Packet Tracer 9.0**. The file does not open in 8.x.
2. Open [`packet-tracer/NileTrust_DataCenter.pkt`](packet-tracer/NileTrust_DataCenter.pkt). If asked about Network Controller external access, choose **No**.
3. Wait about a minute for the network to converge, then try:

| From | Do this | Expect |
|---|---|---|
| CUSTOMER-1 | Browse to `http://www.niletrust.com` | The bank's website |
| CUSTOMER-1 | `ping 10.26.3.116` | Blocked |
| WEB01 | `ping 10.26.3.70` | App server replies |
| WEB01 | `ping 10.26.3.116` | Blocked |

> [!WARNING]
> Work on a copy and avoid saving over the original. Packet Tracer can drop the ACLs from the VLAN interfaces when it saves. If that happens, paste [`configs/reapply-svi-acls.cfg`](configs/reapply-svi-acls.cfg) into CORE1 and CORE2.

Secrets are redacted from the configs and the report. The `.pkt` still contains the lab-only credentials.

## Repository

```
packet-tracer/   The complete lab file
configs/         Running configs of the 9 network devices, secrets redacted
docs/            Full report and 36 numbered test screenshots
dashboard/       One-page NOC summary
media/           Project video in English and Arabic
```

## Team

Built for **CET261 Advanced Computer Networks** at **Elsewedy University of Technology (SUTech)**, Fall 2026.

| Member | Focus |
|---|---|
| Amr Mohamed Mashhout | Client problem and topology overview |
| [Omar Ahmed Gooda](https://github.com/omarahmedgooda-arch) | Architecture, DMZ, VLANs, switching, VLSM |
| Mazen Mohamed Abdelsalam | Routing and NAT |
| Yasseen Mohamed Abdelsalam | Security and failover testing |
| Mahmoud Mustafa Gaballah | Monitoring and dashboards |

Thanks to Eng. Manal Amr, Dr. Ayman Taha and Dr. Mariam Labib.

## License

**© 2026 the NileTrust team. All rights reserved.** You are welcome to view the project and run the lab privately to learn from it. Copying, republishing or submitting it as your own work is not allowed without written permission. See [LICENSE](LICENSE).
