# IceWiFi

![IceWiFi](docs/social/titel.png)

**Enterprise-grade home network with UniFi, VLAN segmentation, Tor transparent proxy, and Home Assistant integration.**

## Overview

IceWiFi is a documented home network project featuring:
- **UniFi** managed WiFi with multiple SSIDs for different purposes
- **VLAN segmentation** for security isolation
- **Tor transparent proxy** for anonymous browsing
- **MikroTik SwOS** switches with 10G SFP+ backbone
- **pfSense** (virtualisiert) als zweite Firewall und Site-to-Site-VPN
- **Home Assistant** monitoring and dashboards
- **MQTT** for IoT device communication

## Network Architecture

Stand 2026-12-30. Die Sophos XG wurde durch pfSense ersetzt, der USG 3P durch einen USG-Pro-4.

```mermaid
flowchart TB
  NET[Internet] --> FB[Fritz!Box 6591 Cable]
  FB -->|Transit-VLAN| USG[UniFi USG-Pro-4]
  USG --> SW[MikroTik Switches, 10G Backbone]
  SW --> AP[3x UniFi U6+]
  SW --> PF[pfSense VM]
  SW --> NUC[Intel NUC: Home Assistant, MQTT, Tor]
  PF --> MGMT[Management-Netz]
  PF --> ALEXA[Alexa-VLAN, Default Deny]
  PF --> VPN[Site-to-Site IPsec]
  AP --> IOT[IoT-VLAN, isoliert]
  AP --> TOR[Tor-VLAN]
```

## VLAN Design

| VLAN | Purpose | Description |
|------|---------|-------------|
| 11 | Management | Verwaltung von Servern und Netzgeräten |
| 12 | IoT | Per Firewall von den internen Netzen getrennt, nur ausgewählte Dienste (MQTT, Syslog) und Internet |
| 13 | Tor | Transparenter Tor-Proxy |
| 14 | Alexa | Sprachassistenten, Default Deny mit Allowlist |
| 15 | Security-Management | Eigenes Netz für die Sicherheitsverwaltung |
| 666 | Home | Netz an der Fritz!Box |

## WiFi Networks (SSIDs)

| SSID | Purpose | Features |
|------|---------|----------|
| **Bad:INet** | Standard Internet | Full speed, unrestricted access |
| **Bad!IoT** | IoT Devices | Dedicated for Tasmota/smart home devices, MQTT |
| **Bad!Bad** | Anonymous (Tor) | All traffic routed through Tor network |

### Bad:INet - Standard Internet Access
- Primary WiFi for all devices (phones, laptops, tablets)
- Full internet speed via cable modem
- Standard WPA2 security
- DHCP via UniFi Gateway
- Available on all access points

### Bad!IoT - IoT / Smart Home
- Dedicated SSID for IoT devices
- Tasmota-based energy monitors communicate via MQTT
- Connected to Home Assistant's Mosquitto broker
- Logically separated from regular client traffic

### Bad!Bad - Tor Transparent Proxy
- **All traffic automatically routed through Tor**
- No special software needed - works with any device/browser
- DNS queries also routed through Tor
- No access to local network resources (by design)
- Slower speeds (Tor limitation)
- Components:
  - `tor` daemon with TransPort and DNSPort
  - `dnsmasq` for DHCP in the Tor VLAN
  - `iptables` rules for transparent redirection

## Hardware

### Network Equipment
| Device | Model | Role |
|--------|-------|------|
| Modem/Router | Fritz!Box 6591 Cable | Internet uplink |
| Gateway | UniFi USG-Pro-4 | Security Gateway, DHCP, Firewall |
| Controller | UniFi Cloud Key Plus | Network management |
| AP (1F) | UniFi U6+ | WiFi access point |
| AP (Basement) | UniFi U6+ | WiFi access point |
| AP (Living room) | UniFi U6+ | WiFi access point |
| Switch (1F) | MikroTik CSS326-24G-2S+ | 24-port GbE + 2x SFP+ |
| Switch (Basement) | MikroTik CSS326-24G-2S+ | 24-port GbE + 2x SFP+ |
| Backbone | MikroTik CRS305-1G-4S+ | 4x SFP+ aggregation |
| Firewall | pfSense (VM) | Management- und Alexa-Netz, IPsec |

### Servers
| Device | Role |
|--------|------|
| Intel NUC | Home Assistant, MQTT, Tor Proxy, Monitoring |
| VMware ESXi | Virtualization host |

## Home Assistant Integration

### Monitoring
- UniFi controller API polling (clients per SSID, AP health, gateway status)
- SNMP switch monitoring (port status, traffic, temperature)
- Network health dashboard with status indicators
- Automated alerts for network issues

### MQTT IoT
- Mosquitto broker accessible from IoT VLAN
- Tasmota energy monitoring sensors (PV, appliances)
- Switches for remote power control

### Dashboards
- **Network Overview**: VLAN status, switch ports, AP health
- **UniFi Monitor**: Per-SSID clients, AP details, gateway throughput, WiFi quality
- **Kiosk Mode**: Tablet-optimized view for Galaxy Tab with network status

## Tor Transparent Proxy

The Tor VLAN provides completely transparent anonymization:

```
Client --> WiFi (Bad!Bad) --> VLAN 13 --> iptables REDIRECT --> Tor --> Internet
                                       --> DNS REDIRECT --> Tor DNSPort
```

**Key features:**
- Zero client configuration needed
- Works with any device (phones, laptops, IoT)
- DNS leak protection (all DNS through Tor)
- No access to local LAN (isolation)

**Systemd services:**
- `tor@default` - Tor daemon
- `dnsmasq-tor` - DHCP server for Tor VLAN
- `iptables-tor` - NAT redirect rules

## Switch Management

MikroTik switches are managed via SwOS web interface and REST API:
- VLAN trunk configuration across all switch ports
- SFP+ 10Gbit backbone between floors
- SNMP monitoring integrated into Home Assistant

## Backup Strategy

| Component | Method | Schedule |
|-----------|--------|----------|
| Home Assistant | HA Backup (encrypted) | Daily |
| UniFi Controller | API backup script | Daily |
| Network Config | Config file backup | Daily |
| Switch Configs | SwOS backup export | Manual |

## Documentation

> Die HTML-Seiten unter `public/` und der Generator `generate.py` beschreiben noch den Aufbau mit Sophos XG und USG 3P (Stand 07/2026). Aktuell ist diese README.

- [Online Documentation](https://www.mpauli.de/icewifi/)
- `public/` - Public HTML documentation (admin guide, user guide, troubleshooting)
- `generate.py` - Documentation generator (single-command update)

### Usage

```bash
# Generate documentation
cd /root/IceWiFi && python3 generate.py

# Generate and deploy everywhere
python3 generate.py --deploy

# Generate with fresh screenshots
python3 generate.py --deploy --screenshots
```

## Project Structure

```
IceWiFi/
├── README.md                    # This file
├── generate.py                  # Documentation generator & deployer
├── .gitignore                   # Excludes private data, screenshots
├── public/                      # Public documentation (HTML)
│   ├── index.html               # Landing page
│   ├── admin-guide.html         # Administration guide (sanitized)
│   ├── user-guide.html          # End-user WiFi guide
│   ├── network-topology.html    # Interactive network topology
│   ├── backup-restore.html      # Backup & restore procedures
│   ├── troubleshooting.html     # Troubleshooting guide
│   ├── css/style.css            # Dark theme stylesheet
│   └── diagrams/
│       ├── topology.svg         # Network topology diagram
│       └── vlan-map.svg         # VLAN mapping diagram
├── ha-config/                   # Home Assistant config examples
│   ├── packages/
│   │   └── unifi.yaml           # UniFi monitoring sensors (sanitized)
│   └── dashboards/
│       └── network.yaml         # Network dashboard (sanitized)
├── private/                     # Private docs (gitignored)
├── scripts/                     # Utility scripts
└── templates/                   # Documentation templates
```

## Lessons Learned

- **2026-07-26 - Credential leak in `generate.py`:** the doc generator held real SSH/UI
  passwords, an SNMP community string, MAC addresses and an admin email as literal
  strings in source (used both for the private-doc templates and the public-sanitize
  redact-list) - which meant they were committed to this public repo since the very
  first commit. All of these values already existed properly in the gitignored
  `icewifi-config.json`; `generate.py` now reads them from there at runtime instead of
  duplicating them as literals. Git history was rewritten (`git filter-repo
  --replace-text` + force-push) to remove the exposed values from all prior commits.
- **2026-07-26 - `icewifi-admin` UniFi account had been deleted:** `backup-network.service`
  and the screenshot capture were failing (`401`) because the dedicated local account no
  longer existed on the controller - recreated via the UniFi UI (Network-admin role, not
  Super Admin).
- **2026-07-26 - Legacy port 8443 API path deprecated:** `backup-unifi.sh` talked to the
  Cloud Key via the classic `127.0.0.1:8443` (socat-proxied) `/api/login` +
  `/api/s/default/cmd/backup` endpoints, which now reject sessions from this controller
  generation. Fixed to use the modern Unified-OS API directly (`/api/auth/login` +
  `/proxy/network/api/s/default/cmd/backup`, with `X-CSRF-Token`).
- **Screenshot target IP was stale:** the "unifi-dashboard" screenshot target pointed at
  an unreachable `10.10.10.10`; corrected to the controller's real address.

## License

This project documents a personal home network setup. Feel free to use the architecture and configuration concepts for your own network.

## Author

Marcus Pauli - [mpauli.de](https://www.mpauli.de/icewifi/)

---

*Built with UniFi, MikroTik SwOS, pfSense, Home Assistant, and Tor.*
