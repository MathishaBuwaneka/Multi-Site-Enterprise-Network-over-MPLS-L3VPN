# Current GNS3 snapshot

## Configuration inventory

The supplied GNS3 archive contains 14 devices (eight routers, three Ethernet switches, three VPCS hosts), and 14 links.

- **Provider core:** PE1, P1, P2, PE2, PE3 have OSPF area 0 and MPLS/LDP configured on provider links.
- **Customer edge:** CE-HQ, CE-B1, CE-B2 have PE-facing addresses, LAN gateways and loopbacks configured.
- **Pilot hosts:** PC-HQ, PC-B1 and PC-B2 have saved IPv4 addresses and local default gateways.

The snapshot does not contain VRF, VPNv4 MP-BGP, PE-CE eBGP, enterprise VLAN segmentation, OPNsense, IPsec or IDS configuration. Add those in future stages. No runtime testing was performed while organizing this archive.

## Opening the project

Keep the GNS3 topology file and the corresponding project-files directory together. The router image references were changed from computer-specific paths to their existing image filenames; import the legally obtained matching IOS images and remap them in GNS3 if required.

The labeled router and VPCS configurations under configurations/ are copies for easy review. Update them alongside the actual GNS3 project when making future changes.

## Repository notes

Runtime logs and empty/private configuration files were excluded from this copy. Cisco IOS images are not included. Review future configuration exports for passwords, pre-shared keys, private keys, community strings, and other secrets before committing.
