# Multi-Site Hub-and-Spoke WireGuard VPN in Containerlab

## Overview
This repository contains a Containerlab implementation of a multi-site Hub-and-Spoke WireGuard VPN connecting two remote branch offices (`Branch East` and `Branch West`) to a central headquarters gateway (`hq-gw`) across an untrusted public transit router (`isp`).

## Network Architecture

| Node | Role | LAN Interface | WAN Interface | WireGuard (`wg0`) |
| :--- | :--- | :--- | :--- | :--- |
| `hq-gw` | Central Hub | `eth1`: `10.10.0.1/24` | `eth2`: `192.0.2.2/24` | `172.31.0.1/24` (UDP `:51820`) |
| `branch-east` | Spoke 1 Gateway | `eth1`: `10.20.0.1/24` | `eth2`: `198.51.100.2/24` | `172.31.0.2/24` (UDP `:51820`) |
| `branch-west` | Spoke 2 Gateway | `eth1`: `10.30.0.1/24` | `eth2`: `203.0.113.2/24` | `172.31.0.3/24` (UDP `:51820`) |
| `isp` | Public Transit | N/A | `eth1`: `192.0.2.1/24`, `eth2`: `198.51.100.1/24`, `eth3`: `203.0.113.1/24` | N/A |
| `hq-server` | HQ Intranet Host | `eth1`: `10.10.0.100/24` | N/A | N/A |
| `host-east` | East LAN Host | `eth1`: `10.20.0.10/24` | N/A | N/A |
| `host-west` | West LAN Host | `eth1`: `10.30.0.10/24` | N/A | N/A |

## Deployment Instructions

1. Load the wireguard kernel module on the host:

       sudo modprobe wireguard

2. Ensure the keys directory exists and deploy the topology:

       mkdir -p keys
       sudo containerlab deploy -t lab.clab.yml --reconfigure

## Verification Summary
- **Multi-Peer Hub Handshakes:** Confirmed active handshakes and non-zero RX/TX counters for both branch-east and branch-west on hq-gw (wg show).
- **Spoke-to-Hub HTTP Access:** Verified host-east retrieves http://10.10.0 (200 OK) over the encrypted tunnel.
- **Inter-Branch Routing:** Verified 0% packet loss between host-east (10.20.0.10) and host-west (10.30.0.10) routed via hq-gw.
- **Overlay Path Isolation:** Confirmed via traceroute that traffic traverses 172.31.0.1 without exposing public ISP hops.
- **Cryptokey Routing (AllowedIPs):** Verified packets sourced from an unauthorized subnet (10.99.0.10/24) are dropped (100% packet loss).
