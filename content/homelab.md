---
title: "Homelab"
description: "A five-node Proxmox cluster where I build Kubernetes from the VMs up: OpenTofu, Ubuntu, kubeadm and GitOps."
# Rack photo hotspots, one per hardware-table row in row order; x/y/w/h are % of the image
hotspots:
  rack.png:
    - { label: Switch, x: 31.7, y: 10.6, w: 25.8, h: 5.6 }
    - { label: prox0, x: 28.7, y: 16.6, w: 28.3, h: 6.9 }
    - { label: prox1, x: 29.7, y: 25.6, w: 6.7, h: 22.9 }
    - { label: prox2, x: 36.3, y: 25.6, w: 10, h: 22.9 }
    - { label: prox3, x: 46.3, y: 25.6, w: 8.7, h: 22.9 }
    - { label: prox4, x: 55, y: 25.6, w: 8, h: 22.9 }
    - { label: Desktop, x: 33.3, y: 48.5, w: 35, h: 13 }
    - { label: NAS, x: 34.7, y: 62.3, w: 34.5, h: 13.4 }
---

![The homelab rack: a Brocade ICX6450 switch at the top, five Dell OptiPlex SFF Proxmox nodes below it, then my desktop and the NAS in 4U cases](/images/homelab/rack.png)

My homelab is where I learn infrastructure by owning every layer of it: the hypervisors, the
network, the VMs, and the Kubernetes cluster on top, all built from code.

## Hardware

A **five-node Proxmox VE cluster** (`lab`) with **52 CPUs, 148 GiB of RAM and 3.9 TiB of
storage** between them. A Brocade switch sits at the top of the rack, with prox0 under it and the
four compute nodes below that. Two 4U cases at the bottom hold my desktop and the NAS.

| Unit | Hardware | CPU | RAM | Role |
|---|---|---|---|---|
| Switch | Brocade ICX6450 | — | — | Lab network switch |
| prox0 | Dell OptiPlex 7050 SFF | Intel Core i7-7700 (4 cores, 8 threads) | 32 GB | Proxmox node running the pfSense router VM |
| prox1 | Dell OptiPlex 7010 SFF | Intel Core i5-13500 (14 cores, 20 threads) | 24 GB | Compute: Kubernetes nodes and other VMs |
| prox2 | Dell OptiPlex 7050 SFF | Intel Core i7-7700 (4 cores, 8 threads) | 32 GB | Compute: Kubernetes nodes and other VMs |
| prox3 | Dell OptiPlex 7050 SFF | Intel Core i7-7700 (4 cores, 8 threads) | 32 GB | Compute: Kubernetes nodes and other VMs |
| prox4 | Dell OptiPlex 7050 SFF | Intel Core i7-7700 (4 cores, 8 threads) | 32 GB | Compute: Kubernetes nodes and other VMs |
| Desktop | 4U case, NVIDIA GeForce RTX 3070, 1 TB SSD | Intel Core i9-12900K (16 cores, 24 threads) | 64 GB | My daily desktop (Gentoo on [reach](/projects/#reach) and river) and local AI models on the RTX 3070 |
| NAS | 4U case, dual-socket X99 board, LSI SAS3008 HBA (IT mode) | 2× Intel Xeon E5-2697A v4 (32 cores, 64 threads) | 64 GB | Storage: 20 TB |

![Proxmox datacenter summary: cluster "lab", 5 nodes online, 14 VMs, 52 CPUs, 148 GiB memory, 3.90 TiB storage](/images/homelab/proxmox-summary.png)

## What runs on it

- **pfSense** as a VM, routing the lab network and serving its DNS
- **Kubernetes:** six VMs — three control-plane nodes (`cp1`–`cp3`) and three workers (`w1`–`w3`), one of each on three different hosts so losing a host doesn't take down the cluster
- A **NixOS** services VM that hosts my self-hosted apps ([below](#self-hosted-services))
- A **NAS** VM that serves the media library over NFS
- A **Windows** VM, a **game** VM, and scratch VMs for testing
- **WireGuard** for getting back into the lab from outside

{{< netmap caption="The lab network: pfSense on prox0 routes everything, and the Kubernetes nodes are spread across three hosts" >}}

![Proxmox server view: hosts prox0–prox4 with the pfSense, Kubernetes, NAS, NixOS, Windows and game VMs](/images/homelab/proxmox-tree.png)

## Self-hosted services

Day-to-day services run on a single **NixOS** VM (8 vCPU, 24 GB RAM), configured declaratively:
each service is its own Nix module, and turning one on or off is a matter of commenting a line
and running `nixos-rebuild switch`.

- **nginx** reverse proxy in front of every app, with a wildcard Let's Encrypt certificate issued through Cloudflare DNS-01 challenges
- **Authelia** single sign-on: forward-auth in front of internal apps, and an **OIDC** provider for Forgejo and Grafana
- **Forgejo** for self-hosted Git
- **Vaultwarden** password manager and **Nextcloud** for files, backed by PostgreSQL and Redis
- **Jellyfin** media server, reading the library from the NAS over NFS, with **Seerr** for requests
- **Prometheus**, **node exporter** and **Grafana** for metrics, **Gatus** for uptime checks, and **Homepage** as the dashboard tying it all together
- **Wazuh** SIEM — indexer (OpenSearch), manager and dashboard — written as its own NixOS module running Podman containers, translated from Kubernetes manifests, behind Authelia and ready to switch on
- Some apps run as **Podman** containers managed by NixOS, alongside native services
- **sops-nix** keeps every secret (API tokens, OIDC keys, app credentials) encrypted with age in the config, decrypted only on the host at activation

![Homepage dashboard: infrastructure, media, monitoring, project and utility services with live status, one column redacted](/images/homelab/homepage-dashboard.png)

## The Kubernetes cluster

I'm building the cluster the long way, so I understand each layer instead of letting a
distribution hide it:

1. **OpenTofu** declares all six VMs in one file through the Proxmox API. Each node is one line in a map (VM ID, host, IP, cores, memory, disk), so adding or removing a node is a one-line change and `tofu apply`
2. **Ubuntu 24.04** cloud images, with **cloud-init** setting each VM's static IP and SSH key on first boot
3. **kubeadm** bootstraps Kubernetes on those VMs: three control-plane nodes for a highly available control plane, three workers for workloads
4. **Rancher** manages the cluster, and **Fleet** handles GitOps: every workload and cluster service is a plain **Kubernetes manifest** in Git, reconciled automatically so Git is the single source of truth

![Rancher cluster dashboard: 6 nodes, Kubernetes v1.36.6, 447 resources, 22 pods, 15 deployments, all components healthy](/images/homelab/rancher-dashboard.png)

![Grafana's Kubernetes compute resources dashboard for the cluster: CPU and memory use, requests and limits, broken down by namespace](/images/homelab/grafana-cluster.png)

## Stack

Proxmox VE · pfSense · WireGuard · NixOS · sops-nix · nginx · Let's Encrypt · Authelia (SSO / OIDC) ·
Podman · PostgreSQL · Prometheus · Grafana · Wazuh · NFS · OpenTofu · cloud-init · Ubuntu · kubeadm · Kubernetes · Rancher · Fleet
