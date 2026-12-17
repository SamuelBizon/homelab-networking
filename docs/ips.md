# Network IP & VLAN Inventory


## Contents
- [Proxmox VMs & LXCs (Auto-generated)](#proxmox-vms--lxcs-auto-generated)
- [VLANs & Subnets](#vlans--subnets)
- [Network Gear & Management](#network-gear--management)


## Proxmox VMs & LXCs (Auto-generated)
<!-- BEGIN PROXMOX_VMS -->
| VMID | Name | Node | VLAN | IP |
| :--- | :--- | :--- | :--- | :--- |
| 100 | `sb-dc2-ai-edits` | pve3 | vlan3 | `10.102.3.115` |
| 101 | `sb-dc2-technitium-dns` | pve2 | vlan3 | `10.102.3.130` |
| 108 | `sb-dc2-prometheus-grafana` | pve3 | vlan3<br>vlan4 | `10.102.3.116`<br>`10.102.4.116` |
| 121 | `sb-dc2-k8s-m1` | pve1 | vlan3 | `10.102.3.121` |
| 122 | `sb-dc2-k8s-m2` | pve2 | vlan3 | `10.102.3.122` |
| 123 | `sb-dc2-k8s-m3` | pve3 | vlan3 | `10.102.3.123` |
| 124 | `sb-dc2-k8s-w1` | pve1 | vlan3 | `10.102.3.124` |
| 125 | `sb-dc2-k8s-w2` | pve2 | vlan3 | `10.102.3.125` |
| 126 | `sb-dc2-k8s-w3` | pve3 | vlan3 | `10.102.3.126` |
| 310 | `sb-dc2-truenas` | pve1 | br_intel (vlan2) | `10.102.2.110` |
<!-- END PROXMOX_VMS -->


## VLANs & Subnets
| VLAN | Name | Subnet | Gateway | DHCP Range | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | LAN | `10.102.0.0/24` | `10.102.0.1` | `10.102.0.5–99` | Wired LAN |
| 2 | Mgmt / Infra | `10.102.2.0/24` | `10.102.2.1` | Static | Switches, Proxmox, OPNSense etc. |
| 3 | VMs | `10.102.3.0/24` | `10.102.3.1` | Static | Proxmox Virtual Machines |
| 4 | Ceph | `10.102.4.0/24` | `10.102.4.1` | Static | Ceph Network |
| 5 | Storage | `10.102.5.0/24` | `10.102.5.1` | Static | Storage Network |
| 10 | Wi-Fi | `10.102.10.0/24` | `10.102.10.1` | `10.102.10.5–99` | Wireless clients & AP |
| 99 | Intel AMT | `10.102.99.0/24` | `10.102.99.1` | Static | Proxmox Node MGMT |


## Network Gear & Management
| Device | VLAN | IP | URL / Access | Notes |
| :--- | :--- | :--- | :--- | :--- |
| OPNsense | 2 | `10.102.2.1` | `https://opnsense.dc2.sbhomelab.org` | Gateway / HAProxy |
| MikroTik Switch | 2 | `10.102.2.21` | `https://mikrotik.dc2.sbhomelab.org` | Core switch |
| TP-Link Switch | 2 | `10.102.2.25` | `https://tplink.dc2.sbhomelab.org` |  |
| Meraki Go AP | 10 | `10.102.10.2` | `https://web.meraki-go.com` | Managed via Meraki Go app |
| Proxmox VIP | 2 | `10.102.2.100` | `https://pve.dc2.sbhomelab.org` | 3-node cluster |
| Intel AMT | 99 | `10.102.99.11-13` | `10.102.99.11:16992` | Proxmox Node MGMT |
