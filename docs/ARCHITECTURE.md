# PrintMate - System Architecture Document

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Network Architecture](#2-network-architecture)
3. [Hardware Specifications](#3-hardware-specifications)
4. [Technology Stack](#4-technology-stack)
5. [Database Schema](#5-database-schema)
6. [API Design](#6-api-design)
7. [Security Architecture](#7-security-architecture)
8. [Project Structure](#8-project-structure)
9. [Implementation Phases](#9-implementation-phases)

---

## 1. System Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                   CLOUD LAYER                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Web App   │  │   API       │  │   Payment   │  │   Admin Dashboard       │ │
│  │   (Next.js) │  │   Gateway   │  │   Service   │  │   (Support/Monitoring)  │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
│         │                │                │                     │               │
│         └────────────────┴────────────────┴─────────────────────┘               │
│                                    │                                             │
│                          ┌─────────▼─────────┐                                  │
│                          │   Message Queue   │                                  │
│                          │   (Redis/BullMQ)  │                                  │
│                          └─────────┬─────────┘                                  │
│                                    │                                             │
│  ┌─────────────┐  ┌───────────────┴───────────────┐  ┌───────────────────────┐ │
│  │  PostgreSQL │  │      Print Job Processor      │  │   File Storage (S3)   │ │
│  │  (Primary)  │  │      (Document Queue)         │  │   (Encrypted)         │ │
│  └─────────────┘  └───────────────────────────────┘  └───────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         │ WireGuard VPN
                                         │
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                VPN GATEWAY                                       │
│                          ┌─────────────────────┐                                │
│                          │   VPN Concentrator  │                                │
│                          │   (WireGuard)       │                                │
│                          └──────────┬──────────┘                                │
└─────────────────────────────────────┼───────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │                             │                             │
        ▼                             ▼                             ▼
┌───────────────┐           ┌───────────────┐           ┌───────────────┐
│   KIOSK 001   │           │   KIOSK 002   │           │   KIOSK 00N   │
│  ┌─────────┐  │           │  ┌─────────┐  │           │  ┌─────────┐  │
│  │ Tablet  │  │           │  │ Tablet  │  │           │  │ Tablet  │  │
│  │ (ARM)   │  │           │  │ (ARM)   │  │           │  │ (ARM)   │  │
│  └────┬────┘  │           │  └────┬────┘  │           │  └────┬────┘  │
│       │       │           │       │       │           │       │       │
│  ┌────▼────┐  │           │  ┌────▼────┐  │           │  ┌────▼────┐  │
│  │ Printer │  │           │  │ Printer │  │           │  │ Printer │  │
│  └─────────┘  │           │  └─────────┘  │           │  └─────────┘  │
└───────────────┘           └───────────────┘           └───────────────┘
```

### 1.2 User Flow Diagram

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  ARRIVE  │────▶│   SCAN   │────▶│  UPLOAD  │────▶│   PAY    │────▶│  PRINT   │
└──────────┘     └──────────┘     └──────────┘     └──────────┘     └──────────┘
     │                │                │                │                │
     ▼                ▼                ▼                ▼                ▼
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│ User     │     │ QR opens │     │ Select   │     │ Payment  │     │ Document │
│ walks to │     │ web app  │     │ files    │     │ gateway  │     │ prints   │
│ kiosk    │     │ with     │     │ from     │     │ processes│     │ user     │
│          │     │ kiosk ID │     │ device   │     │ payment  │     │ collects │
└──────────┘     └──────────┘     └──────────┘     └──────────┘     └──────────┘
                      │                │                │                │
                      │                ▼                │                ▼
                      │          ┌──────────┐          │          ┌──────────┐
                      │          │ Compress │          │          │ Delete   │
                      │          │ & Upload │          │          │ files    │
                      │          │ to cloud │          │          │ securely │
                      │          └──────────┘          │          └──────────┘
                      │                                │
                      ▼                                ▼
                 ┌─────────────────────────────────────────┐
                 │         OR: LOCAL MODE (Wi-Fi Direct)   │
                 │  ┌──────────┐     ┌──────────┐         │
                 │  │ Connect  │────▶│ Transfer │         │
                 │  │ to Kiosk │     │ directly │         │
                 │  │ AP       │     │ to kiosk │         │
                 │  └──────────┘     └──────────┘         │
                 └─────────────────────────────────────────┘
```

### 1.3 Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Web App** | User interface for file upload, print options, payment |
| **API Gateway** | Request routing, rate limiting, authentication |
| **Print Job Service** | Queue management, job orchestration |
| **Payment Service** | Payment processing, refund handling |
| **Kiosk Agent** | Local print execution, status reporting, file handling |
| **Admin Dashboard** | Monitoring, support access, analytics |
| **VPN Gateway** | Secure tunnel management, kiosk authentication |

---

## 2. Network Architecture

### 2.1 Complete Network Topology

```
                            ┌─────────────────────────────────────┐
                            │           INTERNET                  │
                            └──────────────────┬──────────────────┘
                                               │
                    ┌──────────────────────────┼──────────────────────────┐
                    │                          │                          │
                    ▼                          ▼                          ▼
           ┌───────────────┐          ┌───────────────┐          ┌───────────────┐
           │   CDN/WAF     │          │  User Mobile  │          │   5G/LTE      │
           │  (CloudFlare) │          │   Devices     │          │   Carriers    │
           └───────┬───────┘          └───────┬───────┘          └───────┬───────┘
                   │                          │                          │
                   │    ┌─────────────────────┘                          │
                   │    │                                                │
                   ▼    ▼                                                │
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              CLOUD INFRASTRUCTURE                                 │
│                                  (AWS / GCP)                                     │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                           VPC: 10.0.0.0/16                                 │ │
│  │                                                                            │ │
│  │   PUBLIC SUBNET: 10.0.1.0/24                                              │ │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                       │ │
│  │   │   ALB       │  │   API       │  │   Web App   │                       │ │
│  │   │   (HTTPS)   │  │   Gateway   │  │   (Next.js) │                       │ │
│  │   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                       │ │
│  │          │                │                │                               │ │
│  │   ───────┴────────────────┴────────────────┴───────────────────────────   │ │
│  │                                                                            │ │
│  │   PRIVATE SUBNET: 10.0.10.0/24                                            │ │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │ │
│  │   │  Print Job  │  │   Payment   │  │   Queue     │  │   File      │     │ │
│  │   │  Service    │  │   Service   │  │   (Redis)   │  │   Processor │     │ │
│  │   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘     │ │
│  │                                                                            │ │
│  │   DATA SUBNET: 10.0.20.0/24                                               │ │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                       │ │
│  │   │  PostgreSQL │  │   S3        │  │   Secrets   │                       │ │
│  │   │  (RDS)      │  │   (Files)   │  │   Manager   │                       │ │
│  │   └─────────────┘  └─────────────┘  └─────────────┘                       │ │
│  │                                                                            │ │
│  │   VPN SUBNET: 10.0.100.0/24                                               │ │
│  │   ┌───────────────────────────────────────────────────────────────┐       │ │
│  │   │                   WireGuard VPN Gateway                       │       │ │
│  │   │                   (EC2 + Elastic IP)                          │       │ │
│  │   │                   Port: 51820/UDP                             │       │ │
│  │   └───────────────────────────────┬───────────────────────────────┘       │ │
│  │                                   │                                        │ │
│  └───────────────────────────────────┼────────────────────────────────────────┘ │
│                                      │                                          │
└──────────────────────────────────────┼──────────────────────────────────────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    │        WireGuard VPN Tunnel         │
                    │        (Encrypted, UDP 51820)       │
                    └──────────────────┬──────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         │                             │                             │
         ▼                             ▼                             ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│  REGION: NORTH  │           │  REGION: SOUTH  │           │  REGION: EAST   │
│  10.100.0.0/20  │           │  10.100.16.0/20 │           │  10.100.32.0/20 │
├─────────────────┤           ├─────────────────┤           ├─────────────────┤
│ Kiosk-N001      │           │ Kiosk-S001      │           │ Kiosk-E001      │
│ 10.100.1.1      │           │ 10.100.17.1     │           │ 10.100.33.1     │
├─────────────────┤           ├─────────────────┤           ├─────────────────┤
│ Kiosk-N002      │           │ Kiosk-S002      │           │ Kiosk-E002      │
│ 10.100.1.2      │           │ 10.100.17.2     │           │ 10.100.33.2     │
├─────────────────┤           ├─────────────────┤           ├─────────────────┤
│ ...             │           │ ...             │           │ ...             │
└─────────────────┘           └─────────────────┘           └─────────────────┘
```

### 2.2 Kiosk Internal Network Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              KIOSK INTERNAL NETWORK                              │
│                                                                                  │
│   ┌────────────────────────────────────────────────────────────────────────┐    │
│   │                        ARM TABLET / COMPUTE UNIT                        │    │
│   │                                                                         │    │
│   │   ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐  │    │
│   │   │   wlan0         │     │   wwan0         │     │   eth0          │  │    │
│   │   │   (Guest AP)    │     │   (5G Modem)    │     │   (Backup ETH)  │  │    │
│   │   │   192.168.50.1  │     │   DHCP          │     │   DHCP          │  │    │
│   │   └────────┬────────┘     └────────┬────────┘     └────────┬────────┘  │    │
│   │            │                       │                       │           │    │
│   │   ┌────────▼────────────────────────────────────────────────────────┐  │    │
│   │   │                         FIREWALL (nftables)                     │  │    │
│   │   │                                                                 │  │    │
│   │   │   ZONE: guest (wlan0)     ZONE: wan (wwan0/eth0)               │  │    │
│   │   │   - Isolated              - VPN only                            │  │    │
│   │   │   - Port 8443 only        - No direct access                    │  │    │
│   │   │   - No internet           - Outbound UDP 51820                  │  │    │
│   │   │   - No LAN routing        - DNS (53)                            │  │    │
│   │   └─────────────────────────────────┬───────────────────────────────┘  │    │
│   │                                     │                                   │    │
│   │   ┌─────────────────────────────────▼───────────────────────────────┐  │    │
│   │   │                         wg0 (WireGuard VPN)                     │  │    │
│   │   │                         10.100.X.X/32                           │  │    │
│   │   │                         Peer: VPN Gateway                       │  │    │
│   │   └─────────────────────────────────────────────────────────────────┘  │    │
│   │                                                                         │    │
│   │   ┌─────────────────────────────────────────────────────────────────┐  │    │
│   │   │                      APPLICATION LAYER                          │  │    │
│   │   │                                                                 │  │    │
│   │   │   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐      │  │    │
│   │   │   │ Kiosk Agent   │  │ Print Spooler │  │ File Handler  │      │  │    │
│   │   │   │ (Node.js)     │  │ (CUPS)        │  │ (Sandboxed)   │      │  │    │
│   │   │   └───────────────┘  └───────────────┘  └───────────────┘      │  │    │
│   │   │                                                                 │  │    │
│   │   │   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐      │  │    │
│   │   │   │ Health        │  │ Upload        │  │ Display       │      │  │    │
│   │   │   │ Monitor       │  │ Service       │  │ Manager       │      │  │    │
│   │   │   └───────────────┘  └───────────────┘  └───────────────┘      │  │    │
│   │   └─────────────────────────────────────────────────────────────────┘  │    │
│   │                                                                         │    │
│   └─────────────────────────────────────────────────────────────────────────┘    │
│                                          │                                        │
│                                          │ USB                                    │
│                                          ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────────────┐    │
│   │                              PRINTER                                     │    │
│   │                         (USB Connection Only)                            │    │
│   │                         Network Disabled                                 │    │
│   └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Data Flow - Cloud Mode

```
┌────────┐                    ┌─────────────────────────────────────────────────────────────┐
│ USER   │                    │                         CLOUD                               │
│ PHONE  │                    │                                                             │
└───┬────┘                    │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │
    │                         │  │ Web App │  │   API   │  │  Queue  │  │   S3    │       │
    │                         │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘       │
    │                         └───────┼────────────┼────────────┼────────────┼─────────────┘
    │                                 │            │            │            │
    │  1. Scan QR                     │            │            │            │
    │─────────────────────────────────▶            │            │            │
    │                                 │            │            │            │
    │  2. Load web app with kiosk ID  │            │            │            │
    │◀─────────────────────────────────            │            │            │
    │                                 │            │            │            │
    │  3. Upload file (multipart)     │            │            │            │
    │─────────────────────────────────────────────▶│            │            │
    │                                 │            │            │            │
    │                                 │  4. Generate presigned URL           │
    │                                 │            │────────────────────────▶│
    │                                 │            │                         │
    │  5. Direct upload to S3         │            │                         │
    │────────────────────────────────────────────────────────────────────────▶
    │                                 │            │                         │
    │                                 │  6. Create print job                 │
    │                                 │            │───────────▶│            │
    │                                 │            │            │            │
    │  7. Redirect to payment         │            │            │            │
    │◀─────────────────────────────────            │            │            │
    │                                 │            │            │            │
    │  8. Payment complete webhook    │            │            │            │
    │                                 │            │◀───────────│            │
    │                                 │            │            │            │
    │                                 │ 9. Queue job for kiosk  │            │
    │                                 │            │───────────▶│            │
    │                                 │            │            │            │
    │                                 │            │            │            │
    ▼                                 ▼            ▼            ▼            ▼

                              ════════════════════════════════════════════════
                                                 VPN TUNNEL
                              ════════════════════════════════════════════════

    ┌─────────┐                       │            │            │            │
    │  KIOSK  │                       │            │            │            │
    └────┬────┘                       │            │            │            │
         │                            │            │            │            │
         │  10. Poll for jobs         │            │            │            │
         │────────────────────────────────────────▶│            │            │
         │                            │            │            │            │
         │  11. Receive job details   │            │            │            │
         │◀────────────────────────────────────────│            │            │
         │                            │            │            │            │
         │  12. Download file from S3 │            │            │            │
         │────────────────────────────────────────────────────────────────────▶
         │                            │            │            │            │
         │  13. Print document        │            │            │            │
         │  ─────────────────         │            │            │            │
         │                            │            │            │            │
         │  14. Report completion     │            │            │            │
         │────────────────────────────────────────▶│            │            │
         │                            │            │            │            │
         │                            │ 15. Delete file from S3 │            │
         │                            │            │────────────────────────▶│
         │                            │            │            │            │
         ▼                            ▼            ▼            ▼            ▼
```

### 2.4 Data Flow - Local/Offline Mode

```
┌────────┐                              ┌────────────────────────────────────────┐
│ USER   │                              │              KIOSK                     │
│ PHONE  │                              │                                        │
└───┬────┘                              │  ┌─────────┐  ┌─────────┐  ┌────────┐ │
    │                                   │  │ Upload  │  │  Agent  │  │ Printer│ │
    │                                   │  │ Service │  │         │  │        │ │
    │                                   │  └────┬────┘  └────┬────┘  └────┬───┘ │
    │                                   └───────┼────────────┼────────────┼─────┘
    │                                           │            │            │
    │  1. Scan QR (shows WiFi credentials)      │            │            │
    │───────────────────────────────────────────▶            │            │
    │                                           │            │            │
    │  2. Connect to Kiosk AP                   │            │            │
    │   SSID: PrintMate-K001                    │            │            │
    │   Pass: <dynamic-8char>                   │            │            │
    │───────────────────────────────────────────▶            │            │
    │                                           │            │            │
    │  3. Captive portal / local web UI         │            │            │
    │◀───────────────────────────────────────────            │            │
    │                                           │            │            │
    │  4. Upload file directly to kiosk         │            │            │
    │───────────────────────────────────────────▶            │            │
    │                                           │            │            │
    │                                  5. Validate & store   │            │
    │                                           │───────────▶│            │
    │                                           │            │            │
    │  6. Payment via kiosk (card reader)       │            │            │
    │   OR cached mobile payment                │            │            │
    │───────────────────────────────────────────────────────▶│            │
    │                                           │            │            │
    │                                           │  7. Print  │            │
    │                                           │            │───────────▶│
    │                                           │            │            │
    │  8. Print complete notification           │            │            │
    │◀───────────────────────────────────────────────────────│            │
    │                                           │            │            │
    │                                  9. Sync when online   │            │
    │                                           │ ─ ─ ─ ─ ─ ▶│            │
    │                                           │  (to cloud)│            │
    ▼                                           ▼            ▼            ▼
```

### 2.5 VPN Configuration

```yaml
# /etc/wireguard/wg0.conf (Kiosk)

[Interface]
PrivateKey = <KIOSK_PRIVATE_KEY>
Address = 10.100.1.5/32
DNS = 10.0.100.2

# Persistent keepalive for NAT traversal
[Peer]
PublicKey = <VPN_GATEWAY_PUBLIC_KEY>
AllowedIPs = 10.0.0.0/16, 10.100.0.0/16
Endpoint = vpn.printmate.io:51820
PersistentKeepalive = 25
```

```yaml
# /etc/wireguard/wg0.conf (VPN Gateway)

[Interface]
PrivateKey = <GATEWAY_PRIVATE_KEY>
Address = 10.0.100.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT

# Kiosk North-001
[Peer]
PublicKey = <KIOSK_N001_PUBLIC_KEY>
AllowedIPs = 10.100.1.1/32

# Kiosk North-002
[Peer]
PublicKey = <KIOSK_N002_PUBLIC_KEY>
AllowedIPs = 10.100.1.2/32

# ... more kiosks
```

---

## 3. Hardware Specifications

### 3.1 POC Hardware Stack

#### Option A: Budget POC (~$800/kiosk)

| Component | Model | Price | Specs |
|-----------|-------|-------|-------|
| **Compute** | Raspberry Pi 5 (8GB) | $80 | ARM Cortex-A76, WiFi 5, BT 5.0 |
| **Display** | Official 7" Touch | $70 | 800x480, capacitive touch |
| **5G Modem** | Quectel RM500Q-GL | $150 | 5G NR, LTE Cat 20 |
| **Printer** | Brother HL-L2350DW | $150 | 32ppm, duplex, USB |
| **Enclosure** | Custom 3D Print | $50 | Lockable, wall-mount |
| **UPS** | Mini UPS 12V | $40 | 30min backup |
| **Card Reader** | SumUp Air | $50 | NFC, Chip, Contactless |
| **Misc** | Cables, mounts | $50 | - |
| **Total** | | **~$640** | |

#### Option B: Production POC (~$1,500/kiosk)

| Component | Model | Price | Specs |
|-----------|-------|-------|-------|
| **Compute** | NVIDIA Jetson Orin Nano | $500 | ARM A78AE, 8GB, AI capable |
| **Display** | 10.1" Industrial Touch | $200 | 1280x800, sunlight readable |
| **5G Modem** | Sierra Wireless EM9191 | $200 | 5G Sub-6, carrier certified |
| **Printer** | HP LaserJet Pro M404dn | $350 | 40ppm, duplex, 80k duty |
| **Enclosure** | Industrial steel | $150 | Tamper-proof, VESA |
| **UPS** | CyberPower CP1500 | $150 | 1hr backup, surge |
| **Card Reader** | Stripe Terminal | $300 | EMV, NFC, PCI compliant |
| **Total** | | **~$1,850** | |

### 3.2 Recommended: Balanced POC (~$1,100/kiosk)

```
┌─────────────────────────────────────────────────────────────────┐
│                     KIOSK HARDWARE STACK                        │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              PINE64 RockPro64 / Rock 5B                 │  │
│   │                                                         │  │
│   │   CPU: RK3588 (4x A76 + 4x A55)                        │  │
│   │   RAM: 8GB LPDDR4                                       │  │
│   │   Storage: 128GB eMMC                                   │  │
│   │   WiFi: Intel AX200 (WiFi 6 + BT 5.2)                  │  │
│   │   Price: ~$150                                          │  │
│   └─────────────────────────────────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────┴──────────────────────────────┐  │
│   │                     PERIPHERALS                          │  │
│   │                                                          │  │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │  │
│   │   │ 10" Touch   │  │ Quectel 5G  │  │ Card Reader │     │  │
│   │   │ Display     │  │ Module      │  │ (Stripe)    │     │  │
│   │   │ $150        │  │ $150        │  │ $250        │     │  │
│   │   └─────────────┘  └─────────────┘  └─────────────┘     │  │
│   └─────────────────────────────────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────┴──────────────────────────────┐  │
│   │              Brother HL-L2370DW Printer                  │  │
│   │                                                          │  │
│   │   Speed: 36ppm                                           │  │
│   │   Duplex: Yes                                            │  │
│   │   Duty Cycle: 15,000 pages/month                        │  │
│   │   Connection: USB (network disabled)                     │  │
│   │   Price: $200                                            │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   Enclosure + UPS + Cables: ~$200                              │
│                                                                 │
│   TOTAL: ~$1,100                                               │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Printer Comparison Matrix

| Feature | Brother HL-L2370DW | HP M404dn | Xerox B310 |
|---------|-------------------|-----------|------------|
| **Price** | $200 | $350 | $280 |
| **Speed** | 36 ppm | 40 ppm | 42 ppm |
| **Duplex** | ✅ | ✅ | ✅ |
| **Duty Cycle** | 15K/mo | 80K/mo | 80K/mo |
| **Toner Cost** | $45 (3K pages) | $90 (3K pages) | $70 (3K pages) |
| **Cost/Page** | $0.015 | $0.030 | $0.023 |
| **Error Codes** | Basic | Detailed | Detailed |
| **Linux Driver** | ✅ | ✅ | ✅ |
| **Recommendation** | POC | Production | Production |

### 3.4 Connectivity Options

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONNECTIVITY MATRIX                          │
│                                                                 │
│   PRIMARY CONNECTION: 5G/LTE                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │  Carrier: Depends on region                              │  │
│   │  Modem: Quectel RM500Q-GL                               │  │
│   │  SIM: Data-only IoT SIM (10GB/month estimated)          │  │
│   │  Failover: Automatic                                     │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   BACKUP CONNECTION: Ethernet (where available)                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │  Connection: Venue's network                             │  │
│   │  VLAN: Isolated                                          │  │
│   │  Usage: Failover only                                    │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   LOCAL AP (for user file transfer):                            │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │  WiFi: 2.4GHz (better range) + 5GHz (speed)             │  │
│   │  SSID: PrintMate-<KIOSK_ID>                             │  │
│   │  Security: WPA3-Personal, rotating password              │  │
│   │  Max Clients: 5                                          │  │
│   │  Isolation: Full (no inter-client, no internet)          │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Technology Stack

### 4.1 Stack Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              TECHNOLOGY STACK                                    │
│                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │                            FRONTEND                                        │ │
│  │                                                                           │ │
│  │   Next.js 14          React 18           TypeScript         TailwindCSS  │ │
│  │   (App Router)        (UI Library)       (Type Safety)      (Styling)    │ │
│  │                                                                           │ │
│  │   Zustand             React Query        Zod                Socket.io    │ │
│  │   (State Mgmt)        (Server State)     (Validation)       (Real-time)  │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │                            BACKEND                                         │ │
│  │                                                                           │ │
│  │   Node.js 20          Fastify            TypeScript         Prisma       │ │
│  │   (Runtime)           (HTTP Framework)   (Type Safety)      (ORM)        │ │
│  │                                                                           │ │
│  │   BullMQ              Socket.io          Sharp              pdf-lib      │ │
│  │   (Job Queue)         (WebSocket)        (Image Proc)       (PDF Proc)   │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │                           KIOSK AGENT                                      │ │
│  │                                                                           │ │
│  │   Node.js 20          Fastify            CUPS               WireGuard    │ │
│  │   (Runtime)           (Local Server)     (Print Spooler)    (VPN Client) │ │
│  │                                                                           │ │
│  │   Electron            hostapd            SQLite             node-usb     │ │
│  │   (Display UI)        (WiFi AP)          (Local DB)         (Printer)    │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │                          INFRASTRUCTURE                                    │ │
│  │                                                                           │ │
│  │   PostgreSQL          Redis              AWS S3             CloudFlare   │ │
│  │   (Primary DB)        (Cache/Queue)      (File Storage)     (CDN/WAF)    │ │
│  │                                                                           │ │
│  │   Docker              Terraform          GitHub Actions     Grafana      │ │
│  │   (Containers)        (IaC)              (CI/CD)            (Monitoring) │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Technology Justification

| Layer | Choice | Why |
|-------|--------|-----|
| **Frontend** | Next.js 14 | SSR for SEO, App Router for modern patterns, great DX |
| **State** | Zustand | Lightweight, TypeScript-first, simpler than Redux |
| **Backend** | Fastify | Fastest Node.js framework, built-in validation, TypeScript |
| **Queue** | BullMQ | Redis-backed, reliable, supports delayed jobs and retries |
| **Database** | PostgreSQL | ACID, JSON support, excellent for complex queries |
| **ORM** | Prisma | Type-safe queries, migrations, great DX |
| **Real-time** | Socket.io | Fallback support, rooms for per-kiosk channels |
| **File Storage** | AWS S3 | Presigned URLs, encryption at rest, lifecycle policies |
| **Kiosk OS** | Debian 12 ARM | Stable, long support, good driver support |
| **VPN** | WireGuard | Modern, fast, simple config, low overhead |

### 4.3 Payment Integration

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           PAYMENT ARCHITECTURE                                   │
│                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                         STRIPE INTEGRATION                               │  │
│   │                                                                          │  │
│   │   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐           │  │
│   │   │   Stripe      │    │   Stripe      │    │   Stripe      │           │  │
│   │   │   Checkout    │    │   Terminal    │    │   Webhooks    │           │  │
│   │   │   (Web Pay)   │    │   (Card @     │    │   (Events)    │           │  │
│   │   │               │    │    Kiosk)     │    │               │           │  │
│   │   └───────┬───────┘    └───────┬───────┘    └───────┬───────┘           │  │
│   │           │                    │                    │                    │  │
│   │           └────────────────────┴────────────────────┘                    │  │
│   │                                │                                         │  │
│   │                                ▼                                         │  │
│   │                    ┌───────────────────────┐                            │  │
│   │                    │   Payment Service     │                            │  │
│   │                    │                       │                            │  │
│   │                    │   - Create session    │                            │  │
│   │                    │   - Handle webhook    │                            │  │
│   │                    │   - Process refund    │                            │  │
│   │                    │   - Generate receipt  │                            │  │
│   │                    └───────────────────────┘                            │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   PRICING CALCULATION:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   Base Price Per Page:                                                   │  │
│   │   - B&W Single-sided:  $0.10                                            │  │
│   │   - B&W Duplex:        $0.15                                            │  │
│   │   - Color Single:      $0.50                                            │  │
│   │   - Color Duplex:      $0.75                                            │  │
│   │                                                                          │  │
│   │   Formula:                                                               │  │
│   │   total = (pages * pricePerPage * copies) + serviceFee                  │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 4.4 File Processing Pipeline

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          FILE PROCESSING PIPELINE                                │
│                                                                                 │
│   INPUT                    VALIDATION              PROCESSING           OUTPUT  │
│                                                                                 │
│   ┌─────────┐    ┌─────────────────────┐    ┌─────────────────┐    ┌────────┐ │
│   │  PDF    │───▶│ - Magic bytes check │───▶│ - Page count    │───▶│  PDF   │ │
│   │         │    │ - Max 100 pages     │    │ - Flatten forms │    │(print) │ │
│   │         │    │ - Max 50MB          │    │ - Optimize      │    │        │ │
│   └─────────┘    │ - No JavaScript     │    └─────────────────┘    └────────┘ │
│                  │ - No encryption     │                                       │
│   ┌─────────┐    │                     │    ┌─────────────────┐    ┌────────┐ │
│   │  PNG    │───▶│                     │───▶│ - Resize if     │───▶│  PDF   │ │
│   │  JPG    │    │                     │    │   >300 DPI      │    │(print) │ │
│   │  WEBP   │    │                     │    │ - Convert to    │    │        │ │
│   └─────────┘    │                     │    │   print PDF     │    └────────┘ │
│                  │                     │    └─────────────────┘               │
│   ┌─────────┐    │                     │    ┌─────────────────┐    ┌────────┐ │
│   │  DOCX   │───▶│                     │───▶│ - LibreOffice   │───▶│  PDF   │ │
│   │  XLSX   │    │                     │    │   headless      │    │(print) │ │
│   │  PPTX   │    │                     │    │   conversion    │    │        │ │
│   └─────────┘    └─────────────────────┘    └─────────────────┘    └────────┘ │
│                                                                                 │
│   VIRUS SCANNING (ClamAV):                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │  All files scanned before processing                                     │  │
│   │  Quarantine and alert on detection                                       │  │
│   │  Daily signature updates                                                 │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Database Schema

### 5.1 Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           DATABASE SCHEMA (ERD)                                  │
│                                                                                 │
│   ┌───────────────┐       ┌───────────────┐       ┌───────────────┐            │
│   │   regions     │       │   locations   │       │    kiosks     │            │
│   ├───────────────┤       ├───────────────┤       ├───────────────┤            │
│   │ id        PK  │──┐    │ id        PK  │──┐    │ id        PK  │            │
│   │ name          │  │    │ region_id FK  │◀─┘    │ location_id   │◀───────────┤
│   │ code          │  │    │ name          │  │    │ code          │            │
│   │ vpn_subnet    │  └───▶│ address       │  └───▶│ vpn_ip        │            │
│   └───────────────┘       │ city          │       │ status        │            │
│                           └───────────────┘       │ printer_status│            │
│                                                   │ paper_level   │            │
│                                                   │ toner_level   │            │
│   ┌───────────────┐       ┌───────────────┐       └───────┬───────┘            │
│   │   sessions    │       │  print_jobs   │               │                    │
│   ├───────────────┤       ├───────────────┤               │                    │
│   │ id        PK  │◀──────│ session_id FK │◀──────────────┘                    │
│   │ kiosk_id  FK  │       │ kiosk_id   FK │                                    │
│   │ token         │       │ status        │       ┌───────────────┐            │
│   │ wifi_password │       │ file_url      │       │   payments    │            │
│   │ status        │       │ page_count    │       ├───────────────┤            │
│   │ expires_at    │       │ copies        │       │ id        PK  │            │
│   └───────────────┘       │ price         │◀──────│ job_id    FK  │            │
│                           │ queue_position│       │ stripe_id     │            │
│                           │ error_code    │       │ amount        │            │
│                           └───────┬───────┘       │ status        │            │
│                                   │               └───────────────┘            │
│                           ┌───────▼───────┐                                    │
│                           │  job_events   │       ┌───────────────┐            │
│                           ├───────────────┤       │ kiosk_alerts  │            │
│                           │ id        PK  │       ├───────────────┤            │
│                           │ job_id    FK  │       │ id        PK  │            │
│                           │ event_type    │       │ kiosk_id  FK  │            │
│                           │ message       │       │ alert_type    │            │
│                           │ metadata      │       │ severity      │            │
│                           └───────────────┘       │ resolved_at   │            │
│                                                   └───────────────┘            │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Core Tables

| Table | Purpose |
|-------|---------|
| `regions` | Geographic regions for kiosk grouping |
| `locations` | Physical venues (malls, offices, etc.) |
| `kiosks` | Individual kiosk devices with status |
| `sessions` | User sessions with tokens and WiFi credentials |
| `print_jobs` | Print job details, status, pricing |
| `payments` | Stripe payment records |
| `job_events` | Audit trail for job state changes |
| `kiosk_alerts` | Hardware alerts (paper jam, low toner) |
| `audit_logs` | System-wide audit trail |

---

## 6. API Design

### 6.1 API Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              API ARCHITECTURE                                    │
│                                                                                 │
│   PUBLIC API (api.printmate.io)                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   /sessions      Create/manage user sessions                            │  │
│   │   /upload        File upload (presigned URLs)                           │  │
│   │   /jobs          Print job CRUD                                         │  │
│   │   /payments      Payment intents, webhooks                              │  │
│   │   /kiosks        Public kiosk info (status, queue)                      │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   KIOSK API (internal, VPN only)                                               │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   /agent/heartbeat     Kiosk health reporting                           │  │
│   │   /agent/jobs          Poll for pending jobs                            │  │
│   │   /agent/jobs/:id      Update job status                                │  │
│   │   /agent/status        Report printer/consumables status                │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   ADMIN API (admin.printmate.io)                                               │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   /admin/kiosks        Kiosk management                                  │  │
│   │   /admin/regions       Region/location management                        │  │
│   │   /admin/jobs          Job oversight, manual refunds                    │  │
│   │   /admin/analytics     Usage stats, revenue                             │  │
│   │   /admin/support       Remote access sessions                           │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Public API Endpoints

```yaml
# Session Management
POST   /api/v1/sessions
  Description: Create new session when user scans QR
  Body: { kioskCode: "K-NORTH-001" }
  Response: { sessionId, token, kioskStatus, wifiCredentials?, expiresAt }

GET    /api/v1/sessions/:id
  Description: Get session status
  Headers: Authorization: Bearer <token>
  Response: { session, jobs[], queuePosition }

# File Upload
POST   /api/v1/upload/presign
  Description: Get presigned URL for S3 upload
  Headers: Authorization: Bearer <token>
  Body: { fileName, fileSize, mimeType }
  Response: { uploadUrl, fileKey, expiresAt }

POST   /api/v1/upload/complete
  Description: Confirm upload complete, trigger processing
  Headers: Authorization: Bearer <token>
  Body: { fileKey }
  Response: { fileId, pageCount, previewUrl }

# Print Jobs
POST   /api/v1/jobs
  Description: Create print job
  Headers: Authorization: Bearer <token>
  Body: { fileId, copies, duplex, color }
  Response: { jobId, price, queuePosition }

GET    /api/v1/jobs/:id
  Description: Get job status
  Headers: Authorization: Bearer <token>
  Response: { job, events[], estimatedWait }

DELETE /api/v1/jobs/:id
  Description: Cancel pending job
  Headers: Authorization: Bearer <token>

# Payments
POST   /api/v1/payments/intent
  Description: Create Stripe payment intent
  Headers: Authorization: Bearer <token>
  Body: { jobId }
  Response: { clientSecret, amount }

POST   /api/v1/payments/webhook
  Description: Stripe webhook handler
  Headers: Stripe-Signature
  Body: <stripe event>

# Kiosk Public Info
GET    /api/v1/kiosks/:code
  Description: Get kiosk status (public)
  Response: { code, status, queueLength, estimatedWait }

GET    /api/v1/kiosks/:code/queue
  Description: Get queue positions (WebSocket upgrade available)
  Response: { queue: [{ position, status }] }
```

### 6.3 Kiosk Agent API (Internal)

```yaml
# Heartbeat
POST   /internal/v1/agent/heartbeat
  Description: Report kiosk health (every 30s)
  Headers: X-Kiosk-Auth: <signed-token>
  Body: {
    kioskId,
    printerStatus: "READY" | "PRINTING" | "ERROR",
    paperLevel: 85,
    tonerLevel: 72,
    queueLength: 3,
    errorCodes: []
  }
  Response: { acknowledged, serverTime, pendingCommands[] }

# Job Polling
GET    /internal/v1/agent/jobs
  Description: Get pending jobs for this kiosk
  Headers: X-Kiosk-Auth: <signed-token>
  Response: { jobs: [{ id, fileUrl, copies, duplex, priority }] }

# Job Updates
PATCH  /internal/v1/agent/jobs/:id
  Description: Update job status
  Headers: X-Kiosk-Auth: <signed-token>
  Body: { status, errorCode?, message? }
  Response: { acknowledged }

POST   /internal/v1/agent/jobs/:id/complete
  Description: Mark job complete
  Headers: X-Kiosk-Auth: <signed-token>
  Body: { pagesActuallyPrinted, completedAt }

POST   /internal/v1/agent/jobs/:id/fail
  Description: Report job failure
  Headers: X-Kiosk-Auth: <signed-token>
  Body: { errorCode, errorMessage, shouldRefund }
```

### 6.4 WebSocket Events

```yaml
# Client -> Server
join_session:
  payload: { sessionId, token }

subscribe_queue:
  payload: { kioskCode }

# Server -> Client
session_update:
  payload: { sessionId, status, jobs[] }

queue_update:
  payload: { kioskCode, queue[], estimatedWait }

job_status_change:
  payload: { jobId, previousStatus, newStatus, message? }

print_complete:
  payload: { jobId, completedAt }

print_failed:
  payload: { jobId, errorCode, errorMessage, refundInitiated }

kiosk_status_change:
  payload: { kioskCode, status, message? }
```

---

## 7. Real-Time Queue System

### 7.1 Queue Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         PRINT QUEUE ARCHITECTURE                                 │
│                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                           REDIS (BullMQ)                                 │  │
│   │                                                                          │  │
│   │   Queue: print-jobs:{kioskId}                                           │  │
│   │   ┌─────────────────────────────────────────────────────────────────┐   │  │
│   │   │                                                                  │   │  │
│   │   │   Job 1 ──▶ Job 2 ──▶ Job 3 ──▶ Job 4 ──▶ Job 5                │   │  │
│   │   │   (printing) (waiting) (waiting) (waiting) (waiting)            │   │  │
│   │   │                                                                  │   │  │
│   │   └─────────────────────────────────────────────────────────────────┘   │  │
│   │                                                                          │  │
│   │   Queue: file-processing (global)                                       │  │
│   │   ┌─────────────────────────────────────────────────────────────────┐   │  │
│   │   │   Virus scan ──▶ Convert ──▶ Optimize ──▶ Ready                 │   │  │
│   │   └─────────────────────────────────────────────────────────────────┘   │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                      QUEUE WORKERS                                       │  │
│   │                                                                          │  │
│   │   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐              │  │
│   │   │ File Processor│  │ Print Dispatcher│ │ Refund Handler│              │  │
│   │   │               │  │               │  │               │              │  │
│   │   │ - Virus scan  │  │ - Assign to   │  │ - Process     │              │  │
│   │   │ - Convert     │  │   kiosk queue │  │   refunds     │              │  │
│   │   │ - Optimize    │  │ - Priority    │  │ - Notify      │              │  │
│   │   │ - Thumbnail   │  │   handling    │  │   users       │              │  │
│   │   └───────────────┘  └───────────────┘  └───────────────┘              │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Queue Flow

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  UPLOAD  │───▶│ PROCESS  │───▶│  QUEUE   │───▶│  PRINT   │───▶│ COMPLETE │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │               │               │               │
     ▼               ▼               ▼               ▼               ▼
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ User     │    │ File     │    │ Payment  │    │ Kiosk    │    │ File     │
│ uploads  │    │ scanned  │    │ confirmed│    │ prints   │    │ deleted  │
│ file     │    │ optimized│    │ queued   │    │ document │    │ securely │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
                                     │
                          ┌──────────┴──────────┐
                          │   VIRTUAL QUEUE     │
                          │                     │
                          │ Position: 3 of 5    │
                          │ Est. wait: 4 min    │
                          │                     │
                          │ ← Real-time updates │
                          │   via WebSocket     │
                          └─────────────────────┘
```

### 7.3 Queue Position Calculation

```typescript
// Estimate wait time based on queue position and historical data
function estimateWaitTime(kioskId: string, position: number): number {
  const avgPrintTime = getAveragePrintTime(kioskId); // ~45 seconds
  const avgPagesPerJob = getAveragePagesPerJob(kioskId); // ~5 pages

  // Factor in current job progress
  const currentJobProgress = getCurrentJobProgress(kioskId);
  const currentJobRemaining = avgPrintTime * (1 - currentJobProgress);

  // Calculate total wait
  const waitForOthers = (position - 1) * avgPrintTime;
  return currentJobRemaining + waitForOthers;
}
```

### 7.4 Error Handling & Refunds

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        ERROR HANDLING FLOW                                       │
│                                                                                 │
│   PRINTER ERROR DETECTED                                                        │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   Error Code        Action                  Refund?                      │  │
│   │   ─────────────────────────────────────────────────────────────────────  │  │
│   │   PAPER_JAM         Pause queue, alert      Yes (if job affected)       │  │
│   │   NO_PAPER          Pause queue, alert      Yes (if job affected)       │  │
│   │   LOW_TONER         Continue, warn          No                          │  │
│   │   NO_TONER          Pause queue, alert      Yes (if job affected)       │  │
│   │   PRINTER_OFFLINE   Pause queue, alert      Yes (auto after 5 min)      │  │
│   │   PRINT_FAILED      Retry once, then fail   Yes                         │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   REFUND FLOW                                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   1. Error detected by kiosk agent                                      │  │
│   │   2. Agent reports to cloud with error code                             │  │
│   │   3. Cloud marks job as FAILED, triggers refund                         │  │
│   │   4. Stripe refund processed automatically                              │  │
│   │   5. User notified via WebSocket + email                                │  │
│   │   6. Alert created for support team                                     │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Security Architecture

### 8.1 Security Layers

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         SECURITY ARCHITECTURE                                    │
│                                                                                 │
│   LAYER 1: NETWORK SECURITY                                                     │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │   • CloudFlare WAF (DDoS, bot protection)                               │  │
│   │   • WireGuard VPN (kiosk ↔ cloud)                                       │  │
│   │   • Network segmentation (guest AP isolated)                            │  │
│   │   • Firewall (only required ports)                                      │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   LAYER 2: TRANSPORT SECURITY                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │   • TLS 1.3 everywhere                                                  │  │
│   │   • Certificate pinning (mobile app)                                    │  │
│   │   • HSTS headers                                                        │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   LAYER 3: APPLICATION SECURITY                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │   • Session tokens (short-lived, single-use WiFi passwords)             │  │
│   │   • Rate limiting (per IP, per session)                                 │  │
│   │   • Input validation (Zod schemas)                                      │  │
│   │   • File validation (magic bytes, ClamAV)                               │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   LAYER 4: DATA SECURITY                                                        │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │   • Encryption at rest (S3 SSE-S3, RDS encryption)                     │  │
│   │   • Automatic file deletion (after print + 15 min)                     │  │
│   │   • No PII stored (anonymous sessions)                                  │  │
│   │   • Secrets in AWS Secrets Manager                                      │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   LAYER 5: PHYSICAL SECURITY                                                    │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │   • Tamper-evident enclosures                                           │  │
│   │   • GPS tracking                                                        │  │
│   │   • Remote wipe capability                                              │  │
│   │   • USB ports disabled                                                  │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         AUTHENTICATION FLOWS                                     │
│                                                                                 │
│   USER SESSION (Anonymous, Token-based)                                         │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   1. User scans QR → Contains kiosk code                                │  │
│   │   2. Client calls POST /sessions with kiosk code                        │  │
│   │   3. Server generates:                                                   │  │
│   │      - Session ID (cuid)                                                │  │
│   │      - Auth token (JWT, 15 min expiry)                                  │  │
│   │      - WiFi password (8 random chars, single-use)                       │  │
│   │   4. Token sent in Authorization header for all requests                │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   KIOSK AUTHENTICATION (Certificate-based)                                      │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   1. Each kiosk has unique WireGuard keypair                            │  │
│   │   2. Public key registered in server config                             │  │
│   │   3. API calls signed with kiosk private key                            │  │
│   │   4. Server verifies signature + VPN source IP                          │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│   ADMIN AUTHENTICATION (OAuth + MFA)                                            │
│   ┌─────────────────────────────────────────────────────────────────────────┐  │
│   │                                                                          │  │
│   │   1. SSO via Google Workspace / Okta                                    │  │
│   │   2. MFA required (TOTP)                                                │  │
│   │   3. Role-based access (admin, support, viewer)                         │  │
│   │   4. All actions audit logged                                           │  │
│   │                                                                          │  │
│   └─────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Project Structure

### 9.1 Monorepo Layout

```
printmate/
├── apps/
│   ├── web/                          # Next.js web application
│   │   ├── src/
│   │   │   ├── app/                  # App router pages
│   │   │   │   ├── k/[code]/         # /k/K-NORTH-001 (kiosk landing)
│   │   │   │   ├── upload/           # File upload flow
│   │   │   │   ├── print/            # Print options
│   │   │   │   ├── payment/          # Payment flow
│   │   │   │   ├── queue/            # Queue status
│   │   │   │   └── layout.tsx
│   │   │   ├── components/           # React components
│   │   │   ├── hooks/                # Custom hooks
│   │   │   ├── lib/                  # Utilities
│   │   │   └── stores/               # Zustand stores
│   │   └── package.json
│   │
│   ├── api/                          # Fastify API server
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── sessions/
│   │   │   │   ├── upload/
│   │   │   │   ├── jobs/
│   │   │   │   ├── payments/
│   │   │   │   └── kiosks/
│   │   │   ├── services/
│   │   │   ├── workers/
│   │   │   ├── websocket/
│   │   │   └── middleware/
│   │   └── package.json
│   │
│   ├── internal-api/                 # VPN-only API for kiosks
│   │   ├── src/
│   │   │   ├── routes/agent/
│   │   │   └── middleware/
│   │   └── package.json
│   │
│   ├── admin/                        # Admin dashboard
│   │   ├── src/app/
│   │   │   ├── dashboard/
│   │   │   ├── kiosks/
│   │   │   └── analytics/
│   │   └── package.json
│   │
│   └── kiosk-agent/                  # Kiosk software
│       ├── src/
│       │   ├── services/
│       │   ├── printer/
│       │   ├── network/
│       │   └── display/
│       └── package.json
│
├── packages/
│   ├── database/                     # Prisma schema
│   │   ├── prisma/schema.prisma
│   │   └── src/client.ts
│   │
│   ├── shared/                       # Shared types
│   │   └── src/
│   │       ├── types/
│   │       ├── schemas/
│   │       └── utils/
│   │
│   └── config/                       # Shared configs
│
├── infra/
│   ├── terraform/                    # AWS IaC
│   ├── docker/                       # Dockerfiles
│   └── scripts/                      # Setup scripts
│
├── docs/
├── .github/workflows/
├── pnpm-workspace.yaml
├── turbo.json
└── package.json
```

### 9.2 Key Dependencies

```json
{
  "apps/web": {
    "next": "14.x",
    "react": "18.x",
    "zustand": "4.x",
    "@tanstack/react-query": "5.x",
    "socket.io-client": "4.x",
    "zod": "3.x"
  },
  "apps/api": {
    "fastify": "4.x",
    "@fastify/websocket": "8.x",
    "bullmq": "5.x",
    "prisma": "5.x",
    "@aws-sdk/client-s3": "3.x",
    "stripe": "14.x"
  },
  "apps/kiosk-agent": {
    "fastify": "4.x",
    "electron": "28.x",
    "better-sqlite3": "9.x",
    "node-fetch": "3.x"
  }
}
```

---

## 10. Implementation Phases

### 10.1 Phase Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         IMPLEMENTATION ROADMAP                                   │
│                                                                                 │
│   PHASE 1: Foundation                                                           │
│   ══════════════════                                                            │
│   • Set up monorepo structure                                                   │
│   • Database schema & migrations                                                │
│   • Basic API scaffolding                                                       │
│   • Development environment                                                     │
│                                                                                 │
│   PHASE 2: Core Flow (Cloud Mode)                                               │
│   ═══════════════════════════════                                               │
│   • File upload to S3                                                           │
│   • Print job creation                                                          │
│   • Payment integration (Stripe)                                                │
│   • Basic queue management                                                      │
│                                                                                 │
│   PHASE 3: Kiosk Agent                                                          │
│   ════════════════════                                                          │
│   • Basic kiosk software                                                        │
│   • CUPS integration                                                            │
│   • VPN connectivity                                                            │
│   • Heartbeat & status reporting                                                │
│                                                                                 │
│   PHASE 4: Real-Time & Polish                                                   │
│   ═══════════════════════════                                                   │
│   • WebSocket queue updates                                                     │
│   • Error handling & refunds                                                    │
│   • Admin dashboard                                                             │
│   • Monitoring & alerting                                                       │
│                                                                                 │
│   PHASE 5: Security & Scale                                                     │
│   ═════════════════════════                                                     │
│   • Security hardening                                                          │
│   • Load testing                                                                │
│   • Local/offline mode                                                          │
│   • Production deployment                                                       │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Phase 1: Foundation

**Goal:** Set up development infrastructure and base architecture

| Task | Description |
|------|-------------|
| 1.1 | Initialize pnpm monorepo with Turborepo |
| 1.2 | Set up shared TypeScript config |
| 1.3 | Create Prisma schema with all entities |
| 1.4 | Run initial migrations (dev DB) |
| 1.5 | Scaffold Next.js web app |
| 1.6 | Scaffold Fastify API server |
| 1.7 | Set up Docker Compose for local dev |
| 1.8 | Configure ESLint, Prettier |
| 1.9 | Set up GitHub Actions CI |

**Deliverable:** Working dev environment with all apps running locally

### 10.3 Phase 2: Core Flow

**Goal:** Complete user flow from upload to print (cloud mode)

| Task | Description |
|------|-------------|
| 2.1 | Implement session creation (QR scan) |
| 2.2 | Build file upload UI (drag & drop) |
| 2.3 | S3 presigned URL generation |
| 2.4 | File processing worker (validation, conversion) |
| 2.5 | Print job creation API |
| 2.6 | Print options UI (copies, duplex) |
| 2.7 | Price calculation service |
| 2.8 | Stripe Checkout integration |
| 2.9 | Payment webhook handler |
| 2.10 | Basic queue display |

**Deliverable:** User can upload → configure → pay → job queued

### 10.4 Phase 3: Kiosk Agent

**Goal:** Kiosk can receive and print jobs

| Task | Description |
|------|-------------|
| 3.1 | Set up WireGuard VPN server |
| 3.2 | Create kiosk agent base |
| 3.3 | Implement heartbeat service |
| 3.4 | CUPS printer integration |
| 3.5 | Job polling from internal API |
| 3.6 | File download & print execution |
| 3.7 | Status reporting (paper, toner) |
| 3.8 | Kiosk display UI (Electron) |
| 3.9 | Kiosk provisioning scripts |
| 3.10 | First POC hardware test |

**Deliverable:** End-to-end print from phone to physical paper

### 10.5 Phase 4: Real-Time & Polish

**Goal:** Real-time updates and admin tools

| Task | Description |
|------|-------------|
| 4.1 | WebSocket server setup |
| 4.2 | Real-time queue position updates |
| 4.3 | Job status change notifications |
| 4.4 | Error detection & auto-refund |
| 4.5 | Admin dashboard scaffold |
| 4.6 | Kiosk monitoring view |
| 4.7 | Job management (view, refund) |
| 4.8 | Basic analytics (jobs/day, revenue) |
| 4.9 | Alert system (email, Slack) |
| 4.10 | Support remote access setup |

**Deliverable:** Real-time user experience, admin visibility

### 10.6 Phase 5: Security & Scale

**Goal:** Production-ready system

| Task | Description |
|------|-------------|
| 5.1 | Security audit (penetration testing) |
| 5.2 | Rate limiting & DDoS protection |
| 5.3 | Kiosk firewall hardening |
| 5.4 | File validation hardening (ClamAV) |
| 5.5 | Load testing (locust) |
| 5.6 | Performance optimization |
| 5.7 | Local WiFi mode (optional) |
| 5.8 | Terraform production infra |
| 5.9 | Production deployment |
| 5.10 | Monitoring & runbooks |

**Deliverable:** Production launch with 5 kiosks

---

## 11. POC Success Criteria

### 11.1 Technical Milestones

| Milestone | Criteria |
|-----------|----------|
| **Upload works** | User can upload PDF/image from phone |
| **Payment works** | Stripe payment completes successfully |
| **Print works** | Document prints on kiosk printer |
| **Queue works** | Multiple jobs queue and print in order |
| **Real-time works** | Queue position updates without refresh |
| **Refund works** | Paper jam triggers automatic refund |
| **VPN works** | Kiosk communicates securely over VPN |
| **Monitoring works** | Admin can see kiosk status in dashboard |

### 11.2 Performance Targets (POC)

| Metric | Target |
|--------|--------|
| Upload latency | < 5 seconds (10MB file) |
| Payment latency | < 3 seconds |
| Print start latency | < 10 seconds from payment |
| Queue update latency | < 500ms |
| Kiosk uptime | > 99% |
| Concurrent sessions | 10 per kiosk |

---

## 12. Next Steps

1. **Confirm hardware selection** - Order POC hardware
2. **Set up cloud accounts** - AWS, Stripe, CloudFlare
3. **Initialize repository** - Create monorepo structure
4. **Begin Phase 1** - Foundation development
5. **Weekly sync** - Review progress, adjust plan

---

*Document Version: 1.0*
*Last Updated: January 2026*

