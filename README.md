# Craftsman Tech Hub Bissau 🇬🇼

> Structure created on $(date)
> Repository setup in progress...

## 🚧 Under Construction
This repository is being set up to document:
- My homelab journey in Bissau, Guinea-Bissau
- The Craftsman Tech Hub project
- Technical documentation and scripts
- Hardware donation needs

**Full documentation coming soon.**

---
*Last updated: $(date)*

# 🛠️ Craftsman Tech Hub Bissau 🇬🇼

> *Transforming decommissioned hardware into digital opportunities for Guinea-Bissau's youth*
> *"In Africa, the internet might be 2Mbps, but the will is pure optical fiber."*

![GitHub Last Commit](https://img.shields.io/github/last-commit/Sergio0505-95/craftsman-tech-hub-bissau)
![GitHub Repo Size](https://img.shields.io/github/repo-size/Sergio0505-95/craftsman-tech-hub-bissau)
![GitHub License](https://img.shields.io/github/license/Sergio0505-95/craftsman-tech-hub-bissau)

## 🌍 Our Mission

To establish Guinea-Bissau's first community-driven **hands-on tech laboratory** where:
- **Young Africans** gain practical experience with enterprise infrastructure
- **IT students** bridge the gap between theoretical knowledge and real-world skills
- **Local solutions** are developed for local challenges using appropriate technology
- **A new generation** of sysadmins, network engineers, and developers emerges

## 🎯 Proof of Concept: My Current Homelab

### 🖥️ Hardware Constraints & Triumphs
**Location:** Bissau, Guinea-Bissau (West Africa)
**Primary Server:** HP 290 G3 Business PC (recycled/refurbished)
**Specifications:** Intel i3-9100 (4C/4T) | 16GB DDR4 | 1.6TB混合 Storage
**Challenges:**
- Internet: 2-5 Mbps, unstable, high latency
- Power: Frequent outages, no UPS (yet)
- Climate: High humidity, dust, 25-35°C ambient
- Access: Limited availability of enterprise hardware

### 🚀 Services Stack (All Self-Hosted)
| Category | Services | Purpose |
|----------|----------|---------|
| **Media & Entertainment** | Jellyfin, Radarr, Sonarr, qBittorrent, Kavita, Airsonic-Advanced, Audiobookshelf | Local media distribution, eBook management |
| **Productivity & Business** | Odoo (ERP/CRM), Alexandrie (Docs), Home Assistant | Internet reselling business, documentation, home automation |
| **Monitoring & Management** | Grafana, Portainer, Uptime Kuma, Healthchecks | System monitoring, container management |
| **Networking & Security** | OpenWRT, ZeroTier, Pi-hole, CrowdSec | Secure remote access, network optimization, security |
| **Development & Testing** | Docker-OSX, Gitea, various databases | Development environment, testing, version control |

### 📊 Current Stats (Live from Bissau)
```yaml
system:
  uptime: "3 days, 14 hours"  # Updated automatically
  os: "Debian 12 (Bookworm)"
  kernel: "6.12.57-deb12-amd64"
  load_average: [0.16, 0.12, 0.08]
  memory: "5.77/15.5 GB used"
  storage: "1.42/1.62 TB used (88%)"

services:
  docker_containers: 24
  running_services: 20+
  average_response_time: "~120ms (local)"

network:
  external_ip: "Dynamic (CG-NAT)"
  internal_network: "192.168.8.0/24"
  vpn_tunnels: 2 (ZeroTier, WireGuard)

education:
  google_it_support: "65% complete"
  active_students: 3
  tutorials_produced: 15
