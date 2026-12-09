# Awesome-Software-Defined-WAN-SD-WAN

<p align="center">
  <img src="assets/banner.svg" alt="Awesome SD-WAN Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN?style=flat-square&logo=github&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN?style=flat-square&logo=github&color=red" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN?style=flat-square&color=green" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN?style=flat-square&logo=git&color=orange" alt="Last Commit"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## Sector Overview & Market Dynamics 📊

The **SD-WAN & SASE market** is projected to reach **$30-40B by 2028** (CAGR ~25-30%), driven by cloud adoption, hybrid work, and zero-trust mandates. The sector is **moderately concentrated** — top 5 vendors (Cisco, VMware/Broadcom, Palo Alto, Fortinet, HPE Aruba) control ~60% of enterprise revenue, while pure-play SASE leaders (Zscaler, Cloudflare, Cato) disrupt from the cloud-native side. Open-source mesh (WireGuard-based) and disaggregated white-box routing (VPP, DANOS, VyOS) are eroding the appliance moat, creating a bimodal landscape: integrated SASE stacks vs. best-of-breed programmable WAN fabrics.

---

## 🏢 SaaS/Hosted Platforms

| Rank | Platform | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Key Capabilities |
|------|----------|------------------------|--------------------------|----------------------------------|------------------|
| 1 | **Cisco Meraki SD-WAN** 🥇 | MX67C: ~$150/yr license + hardware (~$500); Advanced Security: +$300/yr | 30-day full-feature trial (hardware loaner available); no perpetual free tier | **$57B+** (Cisco FY2023 revenue) • Meraki ~$1.5B ARR | Auto VPN mesh, App-aware shaping, Cloud dashboard, LTE failover, Umbrella DNS integration |
| 2 | **VMware VeloCloud SD-WAN** (by Broadcom) 🥈 | Edge 510: ~$500/mo/site (3-yr commit); Cloud Gateway: ~$200/mo; Orchestrator included | 30-day trial (virtual Edge + gateway); no free tier | **$35B+** (Broadcom FY2023) • VeloCloud ~$500M+ ARR pre-acquisition | DMPO dynamic path selection, Zero-touch provisioning, Cloud gateways (AWS/Azure/GCP), App-ID |
| 3 | **Palo Alto Networks Prisma SD-WAN** 🥉 | ION 1200: ~$1,200/mo/site (3-yr); Prisma Access: ~$8/user/mo add-on | 30-day trial (virtual ION + Prisma Access); no free tier | **$7.5B+** (PANW FY2024) • Prisma SASE ~$1B+ ARR | ML-driven path selection, Autonomous DEM, Prisma Access SASE, CloudGenix stack |
| 4 | **Fortinet Secure SD-WAN** | FortiGate 60F: ~$800 hardware + $300/yr FortiCare; SD-WAN license included | 30-day FortiGate VM trial (full features); no perpetual free tier | **$5.3B+** (FY2024 revenue) • Market cap ~$40B | ASIC-accelerated (SPU), NGFW unified, ZTNA built-in, FortiManager orchestration |
| 5 | **HPE Aruba EdgeConnect** (Silver Peak) | EC-LIN appliance: ~$1,500/mo/site (subscription); Orchestrator: included | 30-day trial (virtual appliance); no free tier | **$28B+** (HPE FY2023) • Aruba ~$3.5B networking revenue | Path conditioning, WAN optimization (Boost), Dynamic segmentation, SSE integration |
| 6 | **Zscaler Zero Trust SD-WAN** | ZIA + ZPA bundles: ~$12-18/user/mo (100+ users, annual); Branch connector: ~$500/mo | 30-day full trial (ZIA/ZPA); no free tier | **$2.2B+** (FY2024 revenue) • Market cap ~$25B | Identity-driven routing, No hub-and-spoke, Cloud-native, Browser isolation |
| 7 | **Cloudflare Magic WAN & Cloudflare One** | Magic WAN: ~$1,000+/mo per location (custom); Zero Trust: $7/user/mo (50+ users) | **Zero Trust free for ≤50 users** (50 seats, 100 GB logs); Magic WAN: 30-day trial | **$1.3B+** (FY2024 revenue) • Market cap ~$20B | Anycast backbone, Integrated WAF/DDoS, WARP client, Network analytics |
| 8 | **Cato Networks (Cato SASE Cloud)** | ~$600-1,000/site/mo (3-yr, includes backbone + security); per-user for remote | 30-day full-platform trial (PoP access); no free tier | **~$3B+** valuation (2023) • ~$150M+ ARR | Single-pass architecture, Private backbone (60+ PoPs), FWaaS, ZTNA, RBI |
| 9 | **Aryaka Unified SASE** | ~$1,200-2,000/site/mo (managed, L2 core); SmartConnect: ~$800/mo | 30-day trial (managed PoC); no free tier | **~$1B+** valuation • ~$100M+ ARR | L2 private core, Built-in WAN opt, Multi-cloud, Managed service model |
| 10 | **Versa Networks (Versa SASE & SD-WAN)** | VOS subscription: ~$500-1,500/site/mo (multi-tenant); VCO: included | 30-day trial (virtual VOS + VCO); no free tier | **~$1B+** valuation • ~$100M+ ARR | Multi-tenant, Full routing stack (BGP/OSPF), AI ops (VersaAI), Service chaining |

> **Notes:** All pricing is indicative starting-tier (USD, annual commit where applicable) — actual quotes vary by region, volume, contract term, and bundled services. "Free Tier" column reflects perpetual free plans only; all vendors offer 30-day trials unless noted. Company size reflects parent/group revenue or latest private valuation (2023-2024).

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [![Headscale](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers) **[Headscale](https://github.com/juanfont/headscale)** | 46,671 ⭐ | Self-hosted Tailscale control server enabling private WireGuard mesh SD-WANs across branches, clouds, and devices. |
| [![NetBird](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers) **[NetBird](https://github.com/netbirdio/netbird)** | 31,637 ⭐ | Zero-trust peer-to-peer overlay network and SD-WAN platform combining WireGuard encryption with centralized access control, SSO, and NAT traversal. |
| [![OpenWrt](https://img.shields.io/github/stars/openwrt/openwrt?style=social&color=white)](https://github.com/openwrt/openwrt/stargazers) **[OpenWrt](https://github.com/openwrt/openwrt)** | 29,556 ⭐ | Extensible Linux OS for embedded routers/CPE supporting `mwan3` multi-WAN failover, SQM QoS, and WireGuard. |
| [![Cilium Cluster Mesh](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) **[Cilium Cluster Mesh](https://github.com/cilium/cilium)** | 25,974 ⭐ | eBPF-powered networking and security fabric connecting multiple Kubernetes clusters into a unified, encrypted, policy-enforced WAN mesh. |
| [![Nebula](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers) **[Nebula](https://github.com/slackhq/nebula)** | 18,609 ⭐ | Scalable overlay networking tool with mutual certificate authentication, decentralized peer discovery, and high performance. |
| [![ZeroTier](https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white)](https://github.com/zerotier/ZeroTierOne/stargazers) **[ZeroTier](https://github.com/zerotier/ZeroTierOne)** | 17,322 ⭐ | Virtual Ethernet switch and global SD-WAN engine combining SDN with P2P encrypted tunneling and multipath support. |
| [![SoftEther VPN](https://img.shields.io/github/stars/SoftEtherVPN/SoftEtherVPN?style=social&color=white)](https://github.com/SoftEtherVPN/SoftEtherVPN/stargazers) **[SoftEther VPN](https://github.com/SoftEtherVPN/SoftEtherVPN)** | 13,848 ⭐ | Cross-platform multi-protocol VPN server (SSL-VPN, L2TP/IPsec, OpenVPN) with resilient NAT traversal. |
| [![Netmaker](https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white)](https://github.com/gravitl/netmaker/stargazers) **[Netmaker](https://github.com/gravitl/netmaker)** | 11,897 ⭐ | High-speed WireGuard automation and virtual networking platform for connecting multi-cloud VPCs, data centers, and edge sites into flat SD-WAN meshes. |
| [![Firezone](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers) **[Firezone](https://github.com/firezone/firezone)** | 9,221 ⭐ | WireGuard-based zero-trust remote access and site-to-site gateway with identity provider integration (OIDC/SAML). |
| [![OPNsense](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers) **[OPNsense](https://github.com/opnsense/core)** | 4,870 ⭐ | Hardened FreeBSD-based firewall and routing platform with multi-WAN failover, load balancing, WireGuard/IPsec VPNs, and traffic shaping. |
| [![FRRouting (FRR)](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) **[FRRouting (FRR)](https://github.com/FRRouting/frr)** | 4,418 ⭐ | Industry-standard Internet routing protocol suite for Linux/Unix implementing BGP, OSPF, IS-IS, BFD, and Segment Routing. |
| [![LibreNMS](https://img.shields.io/github/stars/librenms/librenms?style=social&color=white)](https://github.com/librenms/librenms/stargazers) **[LibreNMS](https://github.com/librenms/librenms)** | 5,055 ⭐ | Auto-discovering SNMP network monitoring tracking WAN link latency, packet loss, jitter, and BGP peer states. |
| [![Pomerium](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers) **[Pomerium](https://github.com/pomerium/pomerium)** | 5,133 ⭐ | Identity-aware access proxy complementing SD-WAN overlays with Layer-7 zero-trust application routing. |
| [![nDPI / nTopng](https://img.shields.io/github/stars/ntop/nDPI?style=social&color=white)](https://github.com/ntop/nDPI/stargazers) **[nDPI / nTopng](https://github.com/ntop/nDPI)** | 4,685 ⭐ | High-speed network traffic probe and deep packet inspection engine providing application-layer visibility and QoS analytics for SD-WAN links. |
| [![OpenZiti](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers) **[OpenZiti](https://github.com/openziti/ziti)** | 4,531 ⭐ | Modern zero-trust programmable overlay network and smart-routing fabric providing dark-service connectivity without open inbound ports. |
| [![strongSwan](https://img.shields.io/github/stars/strongswan/strongswan?style=social&color=white)](https://github.com/strongswan/strongswan/stargazers) **[strongSwan](https://github.com/strongswan/strongswan)** | 3,079 ⭐ | Leading IPsec-based VPN solution supporting IKEv2, MOBIKE, and dynamic route-based VTI tunnels for standards-compliant enterprise WANs. |
| [![Submariner](https://img.shields.io/github/stars/submariner-io/submariner?style=social&color=white)](https://github.com/submariner-io/submariner/stargazers) **[Submariner](https://github.com/submariner-io/submariner)** | 2,715 ⭐ | CNCF tool enabling direct Layer-3 encrypted networking and service discovery across multiple Kubernetes clusters. |
| [![VPP (FD.io)](https://img.shields.io/github/stars/FDio/vpp?style=social&color=white)](https://github.com/FDio/vpp/stargazers) **[Vector Packet Processing (VPP)](https://github.com/FDio/vpp)** | 1,602 ⭐ | High-performance user-space packet processing stack delivering multi-terabit software routing, IPsec, and SD-WAN data-plane acceleration. |
| [![pfSense CE](https://img.shields.io/github/stars/pfsense/pfsense?style=social&color=white)](https://github.com/pfsense/pfsense/stargazers) **[pfSense Community Edition](https://github.com/pfsense/pfsense)** | 5,815 ⭐ | Widely deployed firewall and router distribution offering multi-WAN policy routing, FRR dynamic routing packages, and site-to-site VPN orchestration. |
| [![VyOS](https://img.shields.io/github/stars/vyos/vyos?style=social&color=white)](https://github.com/vyos/vyos/stargazers) **[VyOS](https://github.com/vyos/vyos)** | 41 ⭐* | Enterprise-grade network OS and virtual router supporting BGP, OSPF, WireGuard, IPsec, VXLAN, QoS, and policy-based routing. |
| [![flexiWAN](https://img.shields.io/github/stars/flexiwan/flexiwan?style=social&color=white)](https://github.com/flexiwan/flexiwan/stargazers) **[flexiWAN](https://github.com/flexiwan/flexiwan)** | 50 ⭐* | Modular open-source SD-WAN software architecture for vRouters and white-box CPEs with centralized management and dynamic routing. |

> **Note:** Stars_Counts fetched Dec 2026. VyOS and flexiWAN counts reflect GitHub mirrors; primary development may be on GitLab/self-hosted. *Indicates mirror/secondary repo.

### Additional Strong Open-Source Options

- **[WireGuard](https://github.com/WireGuard/wireguard-linux)** (Linux kernel) / **[wireguard-go](https://github.com/WireGuard/wireguard-go)** — Foundational high-speed VPN protocol underpinning modern SD-WAN overlays.
- **[Innernet](https://github.com/tonarino/innernet)** — Private network system built on WireGuard using CIDR-based ACLs inspired by classic IP networking.
- **[BIRD Internet Routing Daemon](https://gitlab.labs.nic.cz/bird/bird)** — Lightweight, high-performance dynamic IP routing daemon (BGP, OSPF, BFD) deployed across IXPs and WAN edges.
- **[DANOS](https://github.com/danos/danos)** — Linux Foundation disaggregated network OS for white-box routing and service-provider WAN edge.

---

## 🏗️ Frameworks for Building Custom Systems

Combine these building blocks for a complete open-source SD-WAN stack:

| Layer | Recommended Components |
|-------|------------------------|
| **Branch Edge Routing** | VyOS / OPNsense + FRRouting (BGP, OSPF, multi-WAN failover) |
| **Encrypted Mesh Overlay** | NetBird / Headscale + WireGuard (zero-trust, SSO, NAT traversal) |
| **Application Visibility** | nTopng + nDPI (DPI, QoS analytics, traffic classification) |
| **Monitoring & SLA** | LibreNMS + Grafana (latency, jitter, packet loss, BGP peer state) |
| **Data Plane Acceleration** | VPP / DANOS (user-space forwarding, IPsec offload, multi-terabit) |
| **Kubernetes Interconnect** | Cilium Cluster Mesh / Submariner (multi-cluster L3 encryption, service discovery) |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing format: table rows for SaaS, badge + link for open-source)
3. **Keep descriptions factual** — link to official sites, avoid marketing fluff
4. **Update Stars_Counts** for open-source projects when making changes
5. **Open a PR** with a clear title and description

---

## ⚖️ Disclaimer

This list is curated for informational purposes. Inclusion does not imply endorsement. Pricing, features, and company metrics change rapidly — verify with vendors before procurement decisions. Open-source project maturity varies; evaluate security, support, and community health for production use.

---

## 💖 Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing. Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Software-Defined-WAN-SD-WAN&type=date&legend=top-left)
