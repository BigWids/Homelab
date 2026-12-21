# homelab

A self-hosted home platform I design and run like a production system: one Linux server, local-first services, monitoring, and a custom voice assistant, with no cloud dependency for the things that matter.

**Status:** active build. The server and network are in place, and services are coming online one at a time. The roadmap below is the live plan.

---

## Goals

- **Local first:** cameras record to my own server, and lights, locks and sensors keep working if the internet goes down.
- **One control plane:** replace a mix of vendor apps (Govee, Kasa, BRmesh, Aladdin Connect, Alexa) with a single system I own.
- **Run it like production:** infrastructure in code, monitoring and alerts, backups, and a written runbook for every service.
- **Safety:** water-leak detection with automatic shutoff, and smoke/CO monitoring on every level.

## Architecture

```mermaid
flowchart TB
    subgraph Devices
        L[Lights and plugs<br/>Govee, Kasa, BRmesh, Aidot]
        C[Cameras]
        G[Garage doors and lock]
        S[Leak, smoke and CO sensors]
        V[Voice satellites]
    end

    subgraph Server["Ubuntu Server (home server)"]
        HA[Home Assistant]
        NVR[Local camera recording]
        VA[Voice assistant pipeline]
        MON[Prometheus + Grafana]
    end

    BR[ESP32 BRmesh bridge] --> HA
    L --> HA
    G --> HA
    S --> HA
    C --> NVR
    V --> VA --> HA
    HA --> D[Kitchen TV dashboard<br/>and iPad control]
    MON -.-> HA
    MON -.-> NVR
```

## Hardware

| Part | Role |
| --- | --- |
| Dell OptiPlex 990, 16 GB RAM | Home server running Ubuntu Server 26.04 LTS (replacement under evaluation for more headroom) |
| Wired access points + extender | Single Wi-Fi network covering the house, garage and outdoor cameras |
| ESP32 microcontroller | Custom bridge to bring BRmesh Bluetooth lights into Home Assistant |
| Kitchen TV + iPad | Ambient dashboard and touch control |

## Build log

**Network consolidation.** The far garage camera kept dropping. The garage access point was broadcasting its own separate network, so devices roamed badly between the two. I retired the second network, put the wired garage AP on the main network, and moved the garage devices over: one network, consistent coverage, fewer moving parts. The house has plaster on metal lath, so I verified coverage room by room rather than assuming it.

**Server setup.** Reimaged the OptiPlex with Ubuntu Server 26.04 LTS and upgraded it to 16 GB RAM. When it moved to the server room, a router reboot changed its address and broke access. Lesson learned: give the server a DHCP reservation and refer to it by hostname, never by a hard-coded IP.

*More entries are added as each service comes online.*

## Roadmap

**Platform**
- [x] Ubuntu Server 26.04 LTS installed, 16 GB RAM
- [ ] Hardened: SSH keys only, firewall, automatic security updates
- [x] Network consolidated onto one Wi-Fi network
- [ ] DHCP reservation and local DNS names
- [ ] Docker Compose stack for all services, stored in this repo
- [ ] Nightly config backups with a tested restore
- [ ] Prometheus + Grafana with alerts for disk, uptime and service health
- [ ] k3s + ArgoCD so the cluster syncs from this repo (GitOps)

**Home**
- [ ] Home Assistant with lights, plugs, garage doors and lock
- [ ] Local camera recording with retention limits
- [ ] ESP32 bridge for BRmesh lights
- [ ] Leak sensors at the water heater, sump pump and main level, with an automatic water shutoff valve
- [ ] Smoke and CO monitoring on both levels
- [ ] Ambient kitchen dashboard that wakes on approach, with a floor-plan view
- [ ] Custom local voice assistant with its own name and personality, replacing Alexa room by room
- [ ] Energy monitoring

## Design principles

| Principle | How |
| --- | --- |
| Fail safe | Water shutoff and alarms work locally even if the server or internet is down |
| No secrets in Git | `secrets.yaml`, tokens and network details stay out of the repo |
| Everything reproducible | Rebuild the server from this repo plus a backup |
| Observe before automating | Monitor a device's behavior before building automations on it |
| Replace, don't pile on | Each new piece retires a vendor app or cloud dependency |

---

**Michael Widdoes** · [LinkedIn URL]
