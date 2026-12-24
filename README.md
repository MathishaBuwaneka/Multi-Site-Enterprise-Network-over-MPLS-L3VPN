# Multi-Site-Enterprise-Network-over-MPLS-L3VPN

A multi-site enterprise network built in GNS3, connecting a headquarters and two branch offices through a service-provider MPLS Layer 3 VPN. The project integrates dynamic routing, customer route isolation, enterprise LAN segmentation, network security, encrypted communication, and network monitoring.

The design demonstrates the interaction between enterprise and service-provider networks, from local access and security policies to inter-site routing and MPLS forwarding.

## Key features

- Three enterprise sites connected through a five-router service-provider backbone.
- OSPF-based IP underlay with alternate paths in the core.
- MPLS transport with LDP label distribution.
- MPLS Layer 3 VPN using VRFs, route distinguishers, route targets and MP-BGP VPNv4.
- PE–CE eBGP routing for customer network reachability.
- VLAN-based segmentation for user, server and management networks.
- OPNsense stateful firewalls and controlled inter-zone access.
- Site-to-site IPsec for protected inter-site traffic.
- Suricata intrusion detection and centralized logging.
- Packet-level analysis, routing verification and core link-failure testing.
- Configuration backups and repeatable network validation.

## Network architecture

```mermaid
flowchart TB
    HQ["HQ · VLANs / hosts"] --- FWHQ["OPNsense-HQ"] --- CEHQ["CE-HQ"]
    B1["Branch 1 · VLANs / hosts"] --- FWB1["OPNsense-B1"] --- CEB1["CE-B1"]
    B2["Branch 2 · VLANs / hosts"] --- FWB2["OPNsense-B2"] --- CEB2["CE-B2"]

    subgraph SP["Service Provider Core · AS 65000"]
        direction TB
        PE1["PE1"] --- P1["P1"]
        PE1 --- P2["P2"]
        P1 --- P2
        P1 --- PE2["PE2"]
        P2 --- PE3["PE3"]
    end

    CEHQ --- PE1
    CEB1 --- PE2
    CEB2 --- PE3
```

| Layer | Responsibility |
|---|---|
| Provider core (P routers) | OSPF reachability and MPLS label switching |
| Provider edge (PE routers) | Customer VRFs, VPNv4 route exchange and MPLS VPN forwarding |
| Customer edge (CE routers) | eBGP with the provider and routing toward enterprise LANs |
| Enterprise security | Stateful firewalling, IPsec, intrusion detection and access control |
| Enterprise access | Managed switching, VLANs and end-host connectivity |

The PE1–P1–P2 triangle offers alternate core paths. Each branch PE and customer attachment remains single-homed, so redundancy is limited to the core rather than extending across every site.

## Lab environment

| Component | Platform |
|---|---|
| Network simulation | GNS3 |
| Provider routers | 5 Cisco 7200 routers (Dynamips) |
| Customer edge routers | 3 Cisco 3725 routers (Dynamips) |
| Enterprise switching | Managed L2 switching appliances |
| Security | OPNsense, IPsec, Suricata |
| Test clients | VPCS / Linux |
| Packet analysis | Wireshark |
| Monitoring and automation | Centralized logging and Python-based checks |

The provider core can run on the Windows GNS3 local server using Dynamips. Advanced appliances require a compatible GNS3 compute host or isolated virtual machines.

## IP addressing plan

### Provider loopbacks

| Router | Loopback0 | Role |
|---|---|---|
| PE1 | 10.255.0.1/32 | HQ-facing provider edge |
| P1 | 10.255.0.2/32 | Provider transit |
| P2 | 10.255.0.3/32 | Provider transit |
| PE2 | 10.255.0.4/32 | Branch 1 provider edge |
| PE3 | 10.255.0.5/32 | Branch 2 provider edge |

### Provider core links

| Link | Subnet | First endpoint | Second endpoint |
|---|---|---|---|
| PE1 – P1 | 10.0.12.0/30 | PE1 Fa0/0: 10.0.12.1 | P1 Fa0/0: 10.0.12.2 |
| PE1 – P2 | 10.0.13.0/30 | PE1 Fa1/0: 10.0.13.1 | P2 Fa0/0: 10.0.13.2 |
| P1 – P2 | 10.0.23.0/30 | P1 Fa1/0: 10.0.23.1 | P2 Fa1/0: 10.0.23.2 |
| P1 – PE2 | 10.0.24.0/30 | P1 Fa2/0: 10.0.24.1 | PE2 Fa0/0: 10.0.24.2 |
| P2 – PE3 | 10.0.35.0/30 | P2 Fa2/0: 10.0.35.1 | PE3 Fa0/0: 10.0.35.2 |

### Customer attachments

| Site | PE–CE subnet | PE address | CE address | Customer AS |
|---|---|---|---|---|
| HQ | 172.16.1.0/30 | 172.16.1.1 | 172.16.1.2 | 65101 |
| Branch 1 | 172.16.2.0/30 | 172.16.2.1 | 172.16.2.2 | 65102 |
| Branch 2 | 172.16.3.0/30 | 172.16.3.1 | 172.16.3.2 | 65103 |

### Enterprise LAN segmentation

| VLAN | Purpose | HQ | Branch 1 | Branch 2 |
|---|---|---|---|---|
| 10 | Users | 10.10.10.0/24 | 10.20.10.0/24 | 10.30.10.0/24 |
| 20 | Servers | 10.10.20.0/24 | 10.20.20.0/24 | 10.30.20.0/24 |
| 99 | Management | 10.10.99.0/24 | 10.20.99.0/24 | 10.30.99.0/24 |

Each VLAN uses the first usable IP address (.1) as its gateway. CE-to-firewall links use 172.17.1.0/30, 172.17.2.0/30 and 172.17.3.0/30 respectively, with the CE using .1 and firewall using .2.

## Routing and MPLS implementation

### OSPF underlay

OSPF area 0 provides connectivity between the provider routers and advertises their loopback prefixes. Each router uses a unique loopback address as its router ID. Only provider-facing interfaces participate in the provider OSPF domain.

### MPLS transport

MPLS operates on the provider-to-provider interfaces. LDP distributes transport labels and Cisco Express Forwarding supports forwarding. Transit P routers switch labels without maintaining customer-specific routing tables.

### MPLS Layer 3 VPN

The customer VPN uses the CORP VRF on each PE. Route distinguishers identify VPNv4 prefixes, while the shared route target controls the import and export of routes between enterprise sites.

| Parameter | PE1 | PE2 | PE3 |
|---|---|---|---|
| Provider AS | 65000 | 65000 | 65000 |
| VRF | CORP | CORP | CORP |
| Route distinguisher | 65000:1 | 65000:2 | 65000:3 |
| Import / export route target | 65000:100 | 65000:100 | 65000:100 |
| Customer AS | 65101 | 65102 | 65103 |

The PE routers establish full-mesh MP-iBGP VPNv4 sessions using their loopback interfaces. PE–CE eBGP sessions exchange customer IPv4 routes. The CE routers advertise their site LAN prefixes via BGP; provider transit routers maintain the transport underlay rather than customer VPN routes.

A typical inter-site packet crosses the provider core using a transport label and a VPN label. Penultimate-hop popping may remove the outer transport label before the egress PE.

## Enterprise network security

| Feature | Purpose |
|---|---|
| VLAN segmentation | Separate users, servers and management traffic |
| OPNsense firewall | Enforce least-privilege policies between security zones |
| Site-to-site IPsec | Encrypt selected sensitive inter-site traffic |
| Suricata IDS | Detect suspicious network activity |
| Management access | Restrict administrative services and use secure access |
| Centralized logging | Collect firewall and intrusion-detection events |

MPLS L3VPN provides logical customer routing isolation; it does not encrypt traffic. IPsec supplies a separate encryption layer where required. Inter-site routing, firewall policies and IPsec selectors must work together without unintended NAT or routing asymmetry.

For the separate two-site security lab that provides the foundation for this architecture, see [Secure Multi-Site Network Lab](https://github.com/MathishaBuwaneka/secure-multi-site-network-lab).

## Testing and validation

The following acceptance tests define the completed lab. Retain actual console outputs, packet captures and configuration files as evidence; no performance measurements or pass results are assumed.

| Test | Verification command or method | Acceptance criterion |
|---|---|---|
| Core interface state | `show ip interface brief` | Required links are up/up |
| OSPF convergence | `show ip ospf neighbor`, `show ip route ospf` | All required adjacencies and provider loopbacks are reachable |
| LDP sessions | `show mpls ldp neighbor` | LDP sessions established on provider links |
| MPLS forwarding | `show mpls ip binding`, `show mpls forwarding-table` | Valid bindings and forwarding entries |
| VPNv4 MP-BGP | `show ip bgp vpnv4 all summary` | Two established VPNv4 peers per PE |
| VRF routing | `show ip route vrf CORP` | Required enterprise prefixes imported |
| PE–CE eBGP | `show ip bgp summary` | Required customer sessions established |
| Inter-site connectivity | Ping / traceroute between permitted endpoints | HQ and branches communicate as intended |
| MPLS forwarding | Wireshark capture on provider link | MPLS labels visible |
| Core link failure | Disable one PE1 core link and retest | Traffic recovers over alternate core path after reconvergence |
| Security policy | Permitted and denied traffic tests | Firewall enforces the documented policy |
| IPsec | Tunnel status and protected-path capture | Selected traffic protected by ESP |
| Intrusion detection | Controlled test traffic and alert inspection | Suricata generates and logs expected alerts |

## Repository organization


```text
multi-site-enterprise-network/
├── README.md
├── topology/
│   └── network-topology.png
├── gns3-project/
├── configurations/
│   ├── provider/
│   ├── customer-edge/
│   ├── switching/
│   └── security/
├── verification/
│   ├── routing/
│   ├── mpls/
│   ├── security/
│   └── packet-captures/
├── automation/
└── docs/
```

## Reproducing the lab

1. Install GNS3 and configure suitable compute resources.
2. Import legally obtained Cisco IOS images and the required switching and security appliances.
3. Build the topology and apply the documented IP addressing.
4. Establish OSPF reachability and MPLS/LDP label distribution.
5. Configure the CORP VRFs, VPNv4 MP-BGP and PE–CE eBGP.
6. Configure the enterprise VLANs, firewall policies and IPsec.
7. Enable intrusion detection and logging, then execute the acceptance tests.


## Technologies

**Networking:** IPv4 · OSPF · BGP · MP-BGP · MPLS · LDP · VRF · VLANs · 802.1Q

**Security:** OPNsense · IPsec · Suricata · stateful firewalling · network monitoring

**Tools:** GNS3 · Cisco IOS · Dynamips · VPCS · Linux · Wireshark · Python · Git
