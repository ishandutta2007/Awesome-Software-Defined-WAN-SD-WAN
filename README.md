# Awesome-Software-Defined-WAN-SD-WAN

# Top Software-Defined WAN (SD-WAN) Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Cloud-Delivered SD-WAN, Overlay Mesh Networking, WireGuard/IPsec Orchestration, Dynamic Path Selection, Zero-Trust SASE & Virtual Routers*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Software-Defined WAN (SD-WAN)**. These solutions decouple wide-area networking control planes from physical hardware—connecting branch offices, data centers, cloud VPCs, and remote workers using encrypted overlays, dynamic multi-path routing, WAN optimization, and Zero-Trust SASE security.

**Examples** include Cloudflare Magic WAN, Cato Networks, Aryaka, VMware VeloCloud, Cisco Meraki, Silver Peak (HPE Aruba), Fortinet Secure SD-WAN, Versa Networks, Palo Alto Prisma SD-WAN, and Zscaler (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for WireGuard-based mesh SD-WANs, zero-trust overlay networks, open-source virtual routers & firewalls, dynamic BGP/OSPF routing suites, and WAN acceleration tools — ideal for network engineers, infrastructure architects, and DevOps teams building programmable wide-area networks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Magic WAN & Cloudflare One](https://cloudflare.com)**  
  Cloud-native SD-WAN and SASE network-as-a-service connecting data centers, offices, and clouds over Cloudflare's global Anycast backbone with integrated Zero Trust security.

- **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)**  
  Single-pass cloud-native SASE and SD-WAN platform converging global private backbone connectivity, dynamic path selection, firewall-as-a-service, and ZTNA.

- **[Aryaka Unified SASE as a Service](https://aryaka.com)**  
  Managed global SD-WAN and SASE platform built on a dedicated Layer-2 private core network with built-in WAN optimization and multi-cloud connectivity.

- **[VMware VeloCloud SD-WAN (by Broadcom)](https://broadcom.com)**  
  Enterprise cloud-delivered SD-WAN featuring Dynamic Multi-Path Optimization (DMPO), zero-touch branch provisioning, and cloud gateway orchestration.

- **[Cisco Meraki SD-WAN](https://cisco.com)**  
  Cloud-managed SD-WAN and security appliance ecosystem offering Auto VPN site-to-site meshes, application-aware traffic shaping, and centralized dashboard control.

- **[HPE Aruba Networking EdgeConnect (Silver Peak)](https://arubanetworks.com)**  
  Business-driven SD-WAN platform combining path conditioning, WAN optimization, dynamic segmentation, and SSE integration.

- **[Fortinet Secure SD-WAN](https://fortinet.com)**  
  ASIC-accelerated SD-WAN solution unifying next-generation firewall (NGFW), dynamic application steering, and ZTNA on FortiOS.

- **[Versa Networks (Versa SASE & SD-WAN)](https://versa-networks.com)**  
  Multi-tenant, software-defined WAN and SASE platform delivering full-featured routing, security, and AI-assisted network operations.

- **[Palo Alto Networks Prisma SD-WAN](https://paloaltonetworks.com)**  
  Next-generation, application-defined SD-WAN platform using machine learning for automated path selection, autonomous remediation, and Prisma Access SASE integration.

- **[Zscaler Zero Trust SD-WAN](https://zscaler.com)**  
  Cloud-native Zero Trust branch connectivity and SASE platform eliminating legacy hub-and-spoke VPNs with identity- and context-driven routing.

## Open-Source GitHub Projects

- **[NetBird](https://github.com)**  
  Open-source zero-trust peer-to-peer overlay network and SD-WAN platform combining WireGuard encryption with centralized access control, SSO, and NAT traversal.

- **[Headscale (Self-Hosted Tailscale Control Server)](https://github.com)**  
  Open-source, self-hosted implementation of the Tailscale coordination server enabling private WireGuard mesh SD-WANs across branches, clouds, and devices.

- **[Netmaker](https://github.com)**  
  High-speed open-source WireGuard automation and virtual networking platform built for connecting multi-cloud VPCs, data centers, and edge sites into flat SD-WAN meshes.

- **[Nebula (Defined Networking / Slack)](https://github.com)**  
  Scalable, open-source overlay networking tool with a focus on performance, mutual cryptographic certificate authentication, and decentralized peer discovery.

- **[OpenZiti](https://github.com)**  
  Modern open-source zero-trust programmable overlay network and smart-routing fabric providing dark-service connectivity without open inbound firewall ports.

- **[ZeroTier](https://github.com)**  
  Open-source virtual Ethernet switch and global SD-WAN engine combining software-defined networking with P2P encrypted tunneling and multipath support.

- **[WireGuard (`wireguard-linux` / `wireguard-go`)](https://github.com)**  
  Foundational, high-speed, cryptographically modern VPN tunnel protocol built into the Linux kernel that underpins modern open-source SD-WAN overlays.

- **[VyOS](https://github.com)**  
  Enterprise-grade open-source network operating system and virtual router supporting BGP, OSPF, WireGuard, IPsec, VXLAN, QoS, and policy-based routing for branch SD-WANs.

- **[FRRouting (FRR)](https://github.com)**  
  Industry-standard open-source Internet routing protocol suite for Linux/Unix implementing BGP, OSPF, IS-IS, BFD, and Segment Routing for dynamic WAN path control.

- **[OPNsense](https://github.com)**  
  Hardened, FreeBSD-based open-source firewall and routing platform featuring multi-WAN failover, load balancing, WireGuard/IPsec VPNs, and traffic shaping.

- **[pfSense Community Edition](https://github.com)**  
  Widely deployed open-source firewall and router distribution offering multi-WAN policy routing, FRR dynamic routing packages, and site-to-site VPN orchestration.

- **[OpenWrt](https://github.com)**  
  Extensible open-source Linux operating system for embedded routers and branch CPE hardware supporting `mwan3` multi-WAN failover, SQM QoS, and WireGuard.

- **[flexiWAN (Open Source Core)](https://gitlab.com)**  
  Modular open-source SD-WAN software architecture designed for vRouters and white-box CPEs with centralized management, dynamic routing, and application identification.

- **[Vector Packet Processing (FD.io VPP)](https://github.com)**  
  High-performance open-source user-space packet processing stack delivering multi-terabit software routing, IPsec, and SD-WAN data-plane acceleration on commodity x86/ARM.

- **[DANOS (Disaggregated Network Operating System)](https://github.com)**  
  Linux Foundation open-source network operating system built for disaggregated white-box routing and service-provider WAN edge deployments.

- **[strongSwan](https://github.com)**  
  Leading open-source IPsec-based VPN solution supporting IKEv2, MOBIKE, and dynamic route-based VTI tunnels for standards-compliant enterprise WANs.

- **[SoftEther VPN](https://github.com)**  
  Cross-platform open-source multi-protocol VPN server supporting SSL-VPN, L2TP/IPsec, OpenVPN, and resilient NAT traversal across restrictive networks.

- **[Submariner](https://github.com)**  
  CNCF open-source tool enabling direct Layer-3 encrypted networking and service discovery across multiple Kubernetes clusters in different clouds or on-premise sites.

- **[Cilium Cluster Mesh](https://github.com)**  
  eBPF-powered open-source networking and security fabric connecting multiple Kubernetes clusters into a unified, encrypted, policy-enforced WAN mesh.

- **[nTopng (with nDPI)](https://github.com)**  
  Open-source high-speed network traffic probe and deep packet inspection (nDPI) engine providing application-layer visibility and QoS analytics for SD-WAN links.

### Additional Strong Open-Source Options

- **[Firezone](https://github.com)** for an open-source, WireGuard-based zero-trust remote access and site-to-site gateway platform with identity provider integration.
- **[Innernet](https://github.com)** for a private network system built on WireGuard using CIDR-based access control lists inspired by classic IP networking.
- **[Pomerium](https://github.com)** for an identity-aware access proxy complementing SD-WAN overlays with Layer-7 zero-trust application routing.
- **[BIRD Internet Routing Daemon](https://nic.cz)** for a lightweight, high-performance dynamic IP routing daemon (BGP, OSPF, BFD) deployed across IXPs and WAN edges.
- **[LibreNMS](https://github.com)** for auto-discovering open-source SNMP network monitoring tracking WAN link latency, packet loss, jitter, and BGP peer states.

**Frameworks for building custom systems**: Combine **VyOS** or **OPNsense + FRRouting** (branch edge routing, BGP & multi-WAN failover), **NetBird** or **Headscale + WireGuard** (encrypted zero-trust mesh overlay), **nTopng + nDPI** (application-aware traffic visibility), and **LibreNMS + Grafana** (WAN SLA, jitter & packet-loss monitoring) for a complete open-source Software-Defined WAN (SD-WAN) stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
