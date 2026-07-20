# 🎮 Automated Bare-Metal Private Game Server Infrastructure (PPSSPP Ad-Hoc architecture)

## 📌 Project Overview
This repository contains the infrastructure configuration for deploying, building, and maintaining an autonomous, private multiplayer Ad-Hoc server for the PPSSPP emulator. The entire environment is hosted locally on a bare-metal **TerraMaster F2-423 NAS** running **TOS 6 (Linux kernel)** inside isolated Docker containers.

The main goal of this project was to move away from third-party gaming hosting services and create a **zero-cost, high-performance, 24/7 standalone gaming lobby** capable of securely accepting connections from remote clients across different WAN networks without compromising host network integrity.

---

## 🛠 Tech Stack & Environment
* **Host Hardware:** TerraMaster F2-423 (Intel Celeron N5095 x86_64, 4-core CPU).
* **Base OS:** TerraMaster OS 6 (TOS 6 Minimal Linux Environment).
* **Orchestration:** Docker Engine v20+, Docker Compose, Portainer CE management stack.
* **Base Container Layer:** Ubuntu Linux distribution (Optimized routing via regional proxies).
* **Dependencies & Build Tools:** GCC/G++ Compiler Toolchain, GNU Make build automation, SQLite3 development headers (`libsqlite3-dev`).
* **Network Architecture:** OSI Layer 4 Multi-protocol Port Binding (`27312 TCP/UDP`), Manual WAN Edge NAT/Port Forwarding.

---

## 🚀 Architectural Challenges & Production-Level Troubleshooting

### 1. Bypassing Regional Docker Hub Access Blocks
* **The Challenge:** Global registries heavily restricted direct image pulls from local infrastructure, failing deployment automation workflows with `pull access denied` errors.
* **The Solution:** Restructured the configuration dynamically. Shifted the architecture to utilize heavily cached Google registry mirror layers (`mirror.gcr.io/ubuntu`). Handled internal logic via isolated custom scripts inside the operational workspace.

### 2. Microarchitecture Libraries & Shared Object Errors
* **The Challenge:** Compiled custom C++ logic failed to initialize, crashing with `error while loading shared libraries: libsqlite3.so.0: cannot open shared object file` due to database runtime layout mismatches on standard slim images.
* **The Solution:** Orchestrated a precise package layer injection step inside the wrapper execution pipeline. Integrated automated synchronization scripts (`apt-get update && apt-get install -y libsqlite3-dev`) to dynamically populate shared object layouts right before spawning the main socket handler process thread.

### 3. Edge Perimeter Firewall & NAT Traversal (Bypassing Managed VPN Limits)
* **The Challenge:** Managed commercial overlay network engines (Hamachi/ZeroTier) introduced strict membership caps (5 users max for free plans) and suffered from intense regional handshake drops or web-dashboard authorization blocks.
* **The Solution:** Completely eliminated SaaS dependency by achieving edge routing autonomy. Provisioned precise WAN-to-LAN rule bindings via manual **NAT Port Forwarding** on a TP-Link perimeter router device. Mapped ingress external traffic directly to the internal bridgehead container port proxy, while explicitly isolating the host's router administrative interface from global WAN discovery for maximum security.

---

## 💻 Configuration File (`docker-compose.yml`)
The infrastructure layout is completely defined as Code for high portability and rapid recovery:

```yaml
version: '3.8'

services:
  adhoc-server:
    image: mirror.gcr.io/ubuntu:latest
    container_name: naruto_ultimate_server
    restart: always
    ports:
      - "27312:27312/udp"
      - "27312:27312/tcp"
    volumes:
      - /home/LehoscServer/Docker/naruto:/app
    command: >
      bash -c "
      apt-get update &&
      apt-get install -y libsqlite3-dev &&
      cd /app/AdhocServerPro-master &&
      chmod +x AdhocServer &&
      ./AdhocServer
      "
```

---

## 📈 System Metrics & Practical Impact
* **Ultra-Low Memory Footprint:** The execution stack handles multi-user socket loops while utilizing `<45MB RAM` on the host NAS system.
* **Zero SaaS Dependency:** Complete removal of cloud portal overheads, centralized registrations, and connection limit bottlenecks.
* **Production Readiness:** Successfully verified remote game state replication and state syncing loops with remote client machines under real WAN deployment conditions.
