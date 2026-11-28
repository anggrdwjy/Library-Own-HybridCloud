<p align="center">
  <img src="img/banner.png" alt="Cloud On-Premise Banner" width="100%">
</p>

# Cloud On-Premise — MikroTik CHR on VPS + RB2011 + Proxmox

<p align="center">
  <img src="https://img.shields.io/badge/MikroTik-RouterOS_6.49%2B-E4002B?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik RouterOS">
  <img src="https://img.shields.io/badge/Proxmox-VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox VE">
  <img src="https://img.shields.io/badge/Ubuntu-22.04%2B-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/VPN-SSTP_%7C_L2TP-0078D4?style=flat-square" alt="VPN SSTP L2TP">
  <img src="https://img.shields.io/badge/Routing-OSPF_%7C_BGP-2E7D32?style=flat-square" alt="Routing OSPF BGP">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="License MIT">
</p>

> Documentation for building Cloud On-Premise: MikroTik CHR on VPS as internet gateway, MikroTik RB2011 as local / core router, SSTP and L2TP VPN tunnel, OSPF and BGP routing, hardening, DNS over HTTPS, and Proxmox as virtualization host.

> [!WARNING]
> Replace all placeholders before use in production: `103.xx.yy.zz`, `vv.xx.yy.zz`, `changemenow` / `changeme`, and prefix `xx` / `yy`.

> [!NOTE]
> All screenshots are in the `img/` folder, in the same folder as this README, with `.png` extension and case-sensitive file names. If a screenshot does not appear, check that the `img/` folder is uploaded together with this README and that the file name matches exactly.

---

## Table of Contents

- [A. Overview Cloud On-Premise](#a-overview-cloud-on-premise)
- [B. Network Configuration](#b-network-configuration)
- [C. Build Router on Virtual Private Server](#c-build-router-on-virtual-private-server)
- [D. Router Configuration](#d-router-configuration)
  - [Step 1. Basic Configuration](#step-1-basic-configuration)
  - [Step 2. Firewall NAT](#step-2-firewall-nat)
  - [Step 3. VPN Tunnel SSTP and L2TP](#step-3-vpn-tunnel-sstp-and-l2tp)
  - [Step 4. Routing OSPF](#step-4-routing-ospf)
  - [Step 5. Routing BGP](#step-5-routing-bgp)
  - [Step 6. Hardening MikroTik](#step-6-hardening-mikrotik)
  - [Step 7. DNS over HTTPS](#step-7-dns-over-https)
- [E. Proxmox Configuration](#e-proxmox-configuration)
- [Support](#support)
- [Bug Report](#bug-report)
- [License](#license)

---

## A. Overview Cloud On-Premise

| Device | Hostname | Role | Key Function |
| --- | --- | --- | --- |
| MikroTik CHR on VPS | `INETGW-xxx-yy` | Internet Gateway | NAT, Firewall, VPN Server, OSPF, BGP |
| MikroTik RB2011 | `ROUTECORE-RB2011-CPE` | Local / Core Router | DHCP Server, VLAN, VPN Client, OSPF, BGP |
| Proxmox Host | `awc-east-01` / `pve` | Virtualization Host | VLAN-aware Bridge `vmbr0`, LXC, KVM |
| VPN Tunnel | SSTP + L2TP | Secure Tunnel | SSTP for Proxmox / Local Router, L2TP for VPN Access |
| Routing | OSPF + BGP AS `65000` | Dynamic Routing | OSPF via Loopback, iBGP for Internal Prefixes |
| Security | Hardening + DoH | Protection | Brute Force Protection, Custom Port, DNS over HTTPS |

---

## B. Network Configuration

### 1. Router MikroTik Configuration

- Basic Configuration — Username and Password Management, VLAN, Static Route, DNS, DHCP Server, DHCP Client
- Firewall NAT and Address-List — Whitelist IP, Blocklist IP
- VPN Tunnel Server L2TP, SSTP and VPN Client
- Routing OSPF and Routing Filter (Accept and Discard)
- Routing BGP and Routing Filter (Accept and Discard)
- Hardening — Drop Brute Force SSH, Privilege Login Access-List, Disable Bandwidth Server, Disable Mac-Server, Delete Default Admin, Disable Neighbor Discovery, Disable SMB, Disable and Custom Port Service
- DNS over HTTPS (Cloudflare)

### 2. Proxmox Configuration

- VLAN Management
- VLAN Host Virtualization
- Hardening — Disable Root Login, Fail2ban, SSH Custom Port

### Environment (Software, Hardware, Vendor Technology)

| Component | Specification |
| --- | --- |
| Virtual Private Server | AWS / GCP / DigitalOcean / Hostinger / Local Provider VPS |
| Specification VPS | 1 vCPU, 1 GB RAM, 30 GB Storage, Includes Public IP |
| OS Virtual Private Server | MikroTik RouterOS 6.49.xx or Newer |
| RouterBoard | MikroTik RB750 / RB951 / RB2011 or MikroTik CHR x86 (Includes License P1) |
| Build PC / Homelab | Intel i5 Gen 10, RAM 32 GB, HDD 1 TB and SSD 500 GB |
| Virtualization | Proxmox Virtualization Environment (For Virtualization Host) |
| Electrical System | Support 24/7 |
| Internet | Broadband FTTH (Minimal Bandwidth 10 Mbps or Higher) |

---

## C. Build Router on Virtual Private Server

### 1. Setup Virtual Private Server

- Order VPS (AWS / GCP / DigitalOcean / Hostinger / Local Provider VPS)
- Change OS Type: MikroTik CHR x86 or Ubuntu Newer (Special Case VPS)
- Access VPS via SSH from Public IP or Console from platform

### 2. Install MikroTik on Ubuntu VPS (Special Case VPS)

- Access VPS via SSH from Public IP
- Update Ubuntu:

```bash
apt update && apt upgrade -y
```

- Install Git:

```bash
apt install git -y
```

- Clone Script Install MikroTik on Ubuntu VPS. Detail Documentation: [mikrotik-ubuntukvm](https://github.com/anggrdwjy/mikrotik-ubuntukvm.git)
- First Step, Access MikroTik via Winbox from Public IP
- Step Two, Change New Password (Please Harden Username and Password First)
- Check and Validate License, Install License P1 or Upgrade License
- Ping `1.1.1.1` or `8.8.8.8` from MikroTik Router
- Request Time Out (RTO) Ping, Check DNS from MikroTik Router until Reply Response

---

## D. Router Configuration

### Step 1. Basic Configuration

#### A. MikroTik CHR on VPS

##### 1. Username and Password

- Add New User:

```routeros
/user add name=user.mikrotik password=changemenow group=full
```

- Check List User:

```routeros
/user print
```

<details>
<summary>Show Verification Screenshot — User</summary>
<p align="center">
  <img src="img/usrinetgw.png" alt="User Verification CHR" width="800">
  <br>
  <em>User Verification — CHR on VPS</em>
</p>
</details>

##### 2. System Identity and System Clock

- System Identity:

```routeros
/system identity
set name=INETGW-xxx-yy
```

- System Clock:

```routeros
/system clock
set time-zone-name=Asia/Jakarta
```

<details>
<summary>Show Verification Screenshot — Clock</summary>
<p align="center">
  <img src="img/clockinetgw.png" alt="Clock Verification CHR" width="800">
  <br>
  <em>Clock Verification — CHR on VPS</em>
</p>
</details>

##### 3. Static IP

```routeros
/ip address
add address=103.xx.yy.zz/xx interface=ether1 network=103.xx.yy.zz
```

##### 4. Routing Static

```routeros
/ip route
add distance=1 gateway=103.xx.yy.zz
```

<details>
<summary>Show Verification Screenshot — Route</summary>
<p align="center">
  <img src="img/routeinetgw.png" alt="Route Static Verification CHR" width="800">
  <br>
  <em>Route Static Verification — CHR on VPS</em>
</p>
</details>

##### 5. DNS Static

```routeros
/ip dns
set allow-remote-requests=yes servers=1.1.1.1,1.0.0.1,8.8.8.8,8.8.4.4
```

<details>
<summary>Show Verification Screenshot — DNS</summary>
<p align="center">
  <img src="img/dnsinetgw.png" alt="DNS Verification CHR" width="800">
  <br>
  <em>DNS Verification — CHR on VPS</em>
</p>
</details>

#### B. MikroTik RB2011 (Router Local)

##### 1. Username and Password

- Add New User:

```routeros
/user add name=user.mikrotikrb password=changemenow group=full
```

- Check List User:

```routeros
/user print
```

##### 2. System Identity and System Clock

- System Identity:

```routeros
/system identity
set name=ROUTECORE-RB2011-CPE
```

- System Clock:

```routeros
/system clock
set time-zone-name=Asia/Jakarta
```

##### 3. DHCP Client

```routeros
/ip dhcp-client
add default-route-distance=2 disabled=no interface=ether1
```

<details>
<summary>Show Verification Screenshot — DHCP Client</summary>
<p align="center">
  <img src="img/dhcpclientcore.png" alt="DHCP Client Verification RB2011" width="800">
  <br>
  <em>DHCP Client Verification — RB2011</em>
</p>
</details>

##### 4. VLAN Management

```routeros
/interface vlan
add interface=ether2 name=vlan12 vlan-id=12
add interface=ether2 name=vlan13 vlan-id=13
add interface=ether2 name=vlan2374 vlan-id=2374
```

##### 5. Static IP

```routeros
/ip address
add address=172.23.74.65/26 interface=vlan2374 network=172.23.74.64
add address=192.168.1.2/24 interface=ether1 network=192.168.1.0
add address=10.13.3.49/28 interface=vlan13 network=10.13.3.48
add address=10.12.2.49/29 interface=vlan12 network=10.12.2.48
```

##### 6. DNS Static

```routeros
/ip dns
set allow-remote-requests=yes servers=1.1.1.1,1.0.0.1,8.8.8.8,8.8.4.4
```

<details>
<summary>Show Verification Screenshot — DNS</summary>
<p align="center">
  <img src="img/dnscore.png" alt="DNS Verification RB2011" width="800">
  <br>
  <em>DNS Verification — RB2011</em>
</p>
</details>

##### 7. DHCP Server

- Set IP Pool:

```routeros
/ip pool
add name=dhcp_pool1 ranges=172.23.74.66-172.23.74.126
```

- Set DHCP Server:

```routeros
/ip dhcp-server
add address-pool=dhcp_pool1 disabled=no interface=vlan2374 name=dhcp1
```

- Set DHCP Server Network:

```routeros
/ip dhcp-server network
add address=172.23.74.64/26 dns-server=1.1.1.1,1.0.0.1 gateway=172.23.74.65
```

---

### Step 2. Firewall NAT

#### A. MikroTik CHR on VPS

##### 1. Firewall NAT

```routeros
/ip firewall nat
add action=src-nat chain=srcnat out-interface=ether1 src-address-list=access-list \
    to-addresses=103.xx.yy.zz
```

##### 2. Firewall Address-List

```routeros
/ip firewall address-list
add address=10.13.3.0/31 list=access-list
add address=10.13.3.2/31 list=access-list
add address=10.13.3.48/28 list=access-list
add address=10.12.2.48/29 list=access-list
add address=172.23.74.64/26 list=access-list
```

<details>
<summary>Show Verification Screenshot — Access-List CHR</summary>
<p align="center">
  <img src="img/aclinetgw.png" alt="Access-List Verification CHR" width="800">
  <br>
  <em>Access-List Verification — CHR on VPS</em>
</p>
</details>

#### B. MikroTik RB2011 (Router Local)

##### 1. Firewall NAT

```routeros
/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether1 src-address-list=access-list
```

##### 2. Firewall Address-List

```routeros
/ip firewall address-list
add address=10.13.3.48/28 list=access-list
add address=10.12.2.48/29 list=access-list
add address=172.23.74.64/26 list=access-list
add address=10.15.0.0/24 list=access-list
```

<details>
<summary>Show Verification Screenshot — Access-List RB2011</summary>
<p align="center">
  <img src="img/aclcore.png" alt="Access-List Verification RB2011" width="800">
  <br>
  <em>Access-List Verification — RB2011</em>
</p>
</details>

---

### Step 3. VPN Tunnel SSTP and L2TP

#### A. MikroTik CHR on VPS

##### 1. VPN Server SSTP

- Setup Profile SSTP:

```routeros
/ppp secret
add local-address=10.13.3.4 name=sstp.proxmox password=changeme profile=default-encryption \
    remote-address=10.13.3.5 service=sstp
```

- Setup VPN SSTP:

```routeros
/interface sstp-server server
set default-profile=default-encryption enabled=yes port=49431
```

##### 2. VPN Server L2TP

- Setup Profile L2TP:

```routeros
/ppp secret
add local-address=10.13.3.0 name=vpn.l2tp1 password=changeme profile=default-encryption \
    remote-address=10.13.3.1 service=l2tp
add local-address=10.13.3.2 name=vpn.l2tp2 password=changeme profile=default-encryption \
    remote-address=10.13.3.3 service=l2tp
```

- Setup VPN L2TP:

```routeros
/interface l2tp-server server
set enabled=yes ipsec-secret=changemenow use-ipsec=yes
```

<details>
<summary>Show Verification Screenshot — VPN Server</summary>
<p align="center">
  <img src="img/pppserver.png" alt="VPN Server Verification" width="800">
  <br>
  <em>VPN Server Verification — CHR on VPS</em>
</p>
</details>

#### B. MikroTik RB2011 (Router Local)

##### 1. VPN Client SSTP

```routeros
/interface sstp-client
add add-default-route=yes connect-to=103.xx.yy.zz:49341 disabled=no http-proxy=vv.xx.yy.zz:49341 \
    name=sstp-out1 password=changemenow profile=default-encryption user=sstp.proxmox
```

<details>
<summary>Show Verification Screenshot — SSTP Client</summary>
<p align="center">
  <img src="img/sstpclient.png" alt="SSTP Client Verification" width="800">
  <br>
  <em>SSTP Client Verification — RB2011</em>
</p>
</details>

#### C. Windows L2TP Client (VPN Access)

<details>
<summary>Show Verification Screenshot — L2TP Client</summary>
<p align="center">
  <img src="img/l2tpclient.png" alt="L2TP Client Verification Windows" width="800">
  <br>
  <em>L2TP Client Verification — Windows</em>
</p>
</details>

---

### Step 4. Routing OSPF

#### A. MikroTik CHR on VPS

##### 1. Set Loopback

```routeros
/interface bridge
add name=Lo0
```

##### 2. Set IP Loopback

```routeros
/ip address
add address=192.168.150.1 interface=Lo0 network=192.168.150.1
```

##### 3. Set OSPF Instance

```routeros
/routing ospf instance
set [ find default=yes ] router-id=192.168.150.1
```

##### 4. Set OSPF Network Advertise

```routeros
/routing ospf network
add area=backbone network=10.13.3.4/31
add area=backbone network=192.168.150.1/32
```

##### 5. Set OSPF Routing Filter

```routeros
/routing filter
add action=accept chain=ospf-in prefix-length=31-32
add action=discard chain=ospf-in
```

<details>
<summary>Show Verification Screenshot — OSPF CHR</summary>
<p align="center">
  <img src="img/ospfinetgw.png" alt="OSPF Verification CHR" width="800">
  <br>
  <em>OSPF Verification — CHR on VPS</em>
</p>
</details>

#### B. MikroTik RB2011 (Router Local)

##### 1. Set Loopback

```routeros
/interface bridge
add name=Lo0
```

##### 2. Set IP Loopback

```routeros
/ip address
add address=192.168.150.2 interface=Lo0 network=192.168.150.2
```

##### 3. Set OSPF Instance

```routeros
/routing ospf instance
set [ find default=yes ] router-id=192.168.150.2
```

##### 4. Set OSPF Network Advertise

```routeros
/routing ospf network
add area=backbone network=10.13.3.4/31
add area=backbone network=192.168.150.2/32
```

##### 5. Set OSPF Routing Filter

```routeros
/routing filter
add action=accept chain=ospf-in prefix-length=31-32
add action=discard chain=ospf-in
```

<details>
<summary>Show Verification Screenshot — OSPF RB2011</summary>
<p align="center">
  <img src="img/ospfcore.png" alt="OSPF Verification RB2011" width="800">
  <br>
  <em>OSPF Verification — RB2011</em>
</p>
</details>

---

### Step 5. Routing BGP

#### A. MikroTik CHR on VPS

##### 1. Set BGP Routing Filter

```routeros
/routing filter
add action=accept chain=bgp-out prefix=10.13.3.0/31 prefix-length=31
add action=accept chain=bgp-out prefix=10.13.3.2/31 prefix-length=31
add action=discard chain=bgp-out
```

##### 2. Set BGP Instance

```routeros
/routing bgp instance
set default as=65000 client-to-client-reflection=no router-id=192.168.150.1
```

##### 3. Set BGP Peer

```routeros
/routing bgp peer
add name=peer-ROUTECORE out-filter=bgp-out remote-address=192.168.150.2 remote-as=65000 \
    tcp-md5-key=changemenow update-source=Lo0
```

##### 4. Set BGP Network Advertise

```routeros
/routing bgp network
add network=10.13.3.0/31 synchronize=no
add network=10.13.3.2/31 synchronize=no
```

<details>
<summary>Show Verification Screenshot — BGP CHR</summary>
<p align="center">
  <img src="img/bgpinetgw.png" alt="BGP Verification CHR" width="800">
  <br>
  <em>BGP Verification — CHR on VPS</em>
</p>
</details>

#### B. MikroTik RB2011 (Router Local)

##### 1. Set BGP Routing Filter

```routeros
/routing filter
add action=accept chain=bgp-out prefix=10.13.3.0/31 prefix-length=31
add action=accept chain=bgp-out prefix=10.13.3.2/31 prefix-length=31
add action=discard chain=bgp-out
```

##### 2. Set BGP Instance

```routeros
/routing bgp instance
set default as=65000 client-to-client-reflection=no router-id=192.168.150.2
```

##### 3. Set BGP Peer

```routeros
/routing bgp peer
add name=peer-INETGW out-filter=bgp-out remote-address=192.168.150.1 remote-as=65000 \
    tcp-md5-key=changemenow update-source=Lo0
```

##### 4. Set BGP Network Advertise

```routeros
/routing bgp network
add network=10.13.3.48/28 synchronize=no
add network=10.12.2.48/29 synchronize=no
add network=172.23.74.64/26 synchronize=no
add network=10.15.0.0/24 synchronize=no
```

<details>
<summary>Show Verification Screenshot — BGP RB2011</summary>
<p align="center">
  <img src="img/bgpcore.png" alt="BGP Verification RB2011" width="800">
  <br>
  <em>BGP Verification — RB2011</em>
</p>
</details>

---

### Step 6. Hardening MikroTik

#### A. MikroTik CHR on VPS and MikroTik RB2011

##### 1. Drop Brute Force SSH

- Firewall Filter:

```routeros
/ip firewall filter
add action=drop chain=input dst-port=21112 protocol=tcp src-address-list=black-list
add action=accept chain=input connection-state=new dst-limit=1/1m,2,src-and-dst-addresses/1m40s dst-port=21112 protocol=tcp
add action=add-src-to-address-list address-list=black-list address-list-timeout=1w chain=input connection-state=new dst-port=21112 protocol=tcp
```

<details>
<summary>Show Verification Screenshot — Brute Force Test</summary>
<p align="center">
  <img src="img/hydrassh.png" alt="Testing Brute Force with Hydra" width="800">
  <br>
  <em>Testing Brute Force with Hydra</em>
</p>
<p align="center">
  <img src="img/hydrasshtest.png" alt="Verification Testing Brute Force" width="800">
  <br>
  <em>Verification Testing — Brute Force</em>
</p>
<p align="center">
  <img src="img/hydrasshblacklist.png" alt="Blacklist Verification" width="800">
  <br>
  <em>Blacklist Verification</em>
</p>
</details>

##### 2. Privilege Login Access-List

<details>
<summary>Show Verification Screenshot — Access-List</summary>
<p align="center">
  <img src="img/useracclist.png" alt="Privilege Login Access-List" width="800">
  <br>
  <em>Privilege Login Access-List</em>
</p>
</details>

##### 3. Custom Port IP Services

- Custom Port and Disable Services:

```routeros
/ip service
set telnet disabled=yes
set ftp disabled=yes
set www disabled=yes
set ssh port=23452 # Custom Port SSH
set api disabled=yes
set winbox port=58291 # Custom Port Winbox
set api-ssl disabled=yes
```

<details>
<summary>Show Verification Screenshot — Port Scan</summary>
<p align="center">
  <img src="img/portscan.png" alt="Port Scanning via NMAP" width="800">
  <br>
  <em>Port Scanning via NMAP</em>
</p>
</details>

##### 4. Disable Bandwidth Server

```routeros
/tool bandwidth-server
set authenticate=no enabled=no
```

##### 5. Disable Mac-Server

```routeros
/tool mac-server
set allowed-interface-list=none
/tool mac-server mac-winbox
set allowed-interface-list=none
/tool mac-server ping
set enabled=no
```

##### 6. Delete Default Admin

- Disable or Delete Default Login:

```routeros
/user remove admin
```

<details>
<summary>Show Verification Screenshot — SSH Test</summary>
<p align="center">
  <img src="img/sshtest.png" alt="SSH Testing Default User" width="800">
  <br>
  <em>SSH Testing — Default User MikroTik</em>
</p>
</details>

##### 7. Disable Neighbor Discovery

```routeros
/ip neighbor discovery-settings
set discover-interface-list=none protocol=""
```

##### 8. Disable SMB Default

```routeros
/ip smb
set allow-guests=no
```

---

### Step 7. DNS over HTTPS

##### 1. Import Cert

```routeros
/tool fetch url=https://curl.se/ca/cacert.pem
/certificate import file-name=cacert.pem passphrase=""
/file remove cacert.pem
```

##### 2. DNS Configuration

```routeros
/ip dns
set use-doh-server=https://cloudflare-dns.com/dns-query verify-doh-cert=yes
/ip dns static
add address=104.16.248.249 name=cloudflare-dns.com
add address=104.16.249.249 name=cloudflare-dns.com
```

##### 3. Firewall Forwarding to Cloudflare

```routeros
/ip firewall nat
add action=dst-nat chain=dstnat dst-port=53 protocol=tcp to-addresses=1.1.1.1 to-ports=53
add action=dst-nat chain=dstnat dst-port=53 protocol=udp to-addresses=1.1.1.1 to-ports=53
```

<details>
<summary>Show Verification Screenshot — DNS over HTTPS</summary>
<p align="center">
  <img src="img/dnsleak.png" alt="Check DNS Leak" width="800">
  <br>
  <em>Check DNS Leak</em>
</p>
<p align="center">
  <img src="img/dnschecklin.png" alt="Check DNS Linux" width="800">
  <br>
  <em>Check DNS — Linux</em>
</p>
<p align="center">
  <img src="img/dnscheckwin.png" alt="Check DNS Windows" width="800">
  <br>
  <em>Check DNS — Windows</em>
</p>
</details>

---

## E. Proxmox Configuration

### A. Static IP and VLAN Configuration Proxmox

#### 1. IP Configuration Proxmox, Directory `/etc/network/interfaces`

```bash
auto lo
iface lo inet loopback

auto enp3s0
iface enp3s0 inet manual

auto vmbr0
iface vmbr0 inet manual
        bridge-ports enp3s0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

auto vlan13
iface vlan13 inet static
        address 10.13.3.50/28
        gateway 10.13.3.49
        vlan-raw-device vmbr0
```

<details>
<summary>Show Verification Screenshot — Proxmox Network</summary>
<p align="center">
  <img src="img/proxinetverf.png" alt="Proxmox Network Verification" width="800">
  <br>
  <em>Proxmox Network Verification</em>
</p>
</details>

### B. VLAN Virtual-Machine Testing

| Test | Type | Configuration | Verification |
| --- | --- | --- | --- |
| Test 1 | LXC Container | Static IP | Static IP Test |
| Test 2 | LXC Container | DHCP | DHCP Test |
| Test 3 | KVM Linux + Windows | Static IP | Static IP Test |
| Test 4 | KVM Linux + Windows | DHCP | DHCP Test |

<details>
<summary>Show Screenshots — Test 1 and Test 2 (LXC)</summary>
<p align="center">
  <img src="img/proxlxcstatic.png" alt="Static IP LXC Container" width="800">
  <br>
  <em>Test 1 — Static IP LXC Container</em>
</p>
<p align="center">
  <img src="img/proxlxcstatictest.png" alt="Verification LXC Container Static" width="800">
  <br>
  <em>Test 1 — Verification LXC Container Static</em>
</p>
<p align="center">
  <img src="img/proxlxcdhcp.png" alt="DHCP LXC Container" width="800">
  <br>
  <em>Test 2 — DHCP LXC Container</em>
</p>
<p align="center">
  <img src="img/proxlxcdhcptest.png" alt="Verification LXC Container DHCP" width="800">
  <br>
  <em>Test 2 — Verification LXC Container DHCP</em>
</p>
</details>

<details>
<summary>Show Screenshots — Test 3 and Test 4 (KVM)</summary>
<p align="center">
  <img src="img/proxkvmstatic.png" alt="Configuration KVM Linux Static" width="800">
  <br>
  <em>Test 3 — Configuration KVM Linux Static</em>
</p>
<p align="center">
  <img src="img/proxkvmstaticwin.png" alt="Configuration KVM Windows Static" width="800">
  <br>
  <em>Test 3 — Configuration KVM Windows Static</em>
</p>
<p align="center">
  <img src="img/proxkvmstatictest.png" alt="Verification KVM Linux Static" width="800">
  <br>
  <em>Test 3 — Verification KVM Linux Static</em>
</p>
<p align="center">
  <img src="img/proxkvmstatictestwin.png" alt="Verification KVM Windows Static" width="800">
  <br>
  <em>Test 3 — Verification KVM Windows Static</em>
</p>
<p align="center">
  <img src="img/proxkvmdhcp.png" alt="Configuration KVM Linux DHCP" width="800">
  <br>
  <em>Test 4 — Configuration KVM Linux DHCP</em>
</p>
<p align="center">
  <img src="img/proxkvmdhcpwin.png" alt="Configuration KVM Windows DHCP" width="800">
  <br>
  <em>Test 4 — Configuration KVM Windows DHCP</em>
</p>
<p align="center">
  <img src="img/proxkvmdhcptest.png" alt="Verification KVM Linux DHCP" width="800">
  <br>
  <em>Test 4 — Verification KVM Linux DHCP</em>
</p>
<p align="center">
  <img src="img/proxkvmdhcptestwin.png" alt="Verification KVM Windows DHCP" width="800">
  <br>
  <em>Test 4 — Verification KVM Windows DHCP</em>
</p>
</details>

### C. Hardening Proxmox

#### 1. Username and Password Management

- Create New Username and Password with Full Privilege
- Disable Root Login (Default Login)

#### 2. Custom Port SSH (Default 22)

- Edit Port SSH, `/etc/ssh/sshd_config`:

```bash
Include /etc/ssh/sshd_config.d/*.conf

Port 21112
#AddressFamily any
#ListenAddress 0.0.0.0
#ListenAddress ::
```

- Restart SSH:

```bash
systemctl restart sshd
```

- SSH Status:

```bash
root@awc-east-01:~# systemctl status sshd
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Fri 2024-10-11 00:42:32 WIB; 1 year 4 months ago
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 815 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 830 (sshd)
      Tasks: 1 (limit: 28551)
     Memory: 2.7M
        CPU: 16ms
     CGroup: /system.slice/ssh.service
             └─830 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Oct 11 00:42:32 awc-east-01.local systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Oct 11 00:42:32 awc-east-01.local sshd[830]: Server listening on 0.0.0.0 port 21112.
Oct 11 00:42:32 awc-east-01.local sshd[830]: Server listening on :: port 21112.
Oct 11 00:42:32 awc-east-01.local systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
root@awc-east-01:~#
```

#### 3. Install Fail2ban

- Installing Fail2ban:

```bash
root@pve:~# git clone https://github.com/anggrdwjy/proxmox-fail2ban.git
Cloning into 'proxmox-fail2ban'...
remote: Enumerating objects: 43, done.
remote: Counting objects: 100% (43/43), done.
remote: Compressing objects: 100% (40/40), done.
remote: Total 43 (delta 7), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (43/43), 503.65 KiB | 1.36 MiB/s, done.
Resolving deltas: 100% (7/7), done.
root@pve:~# cd proxmox-fail2ban
root@pve:~/proxmox-fail2ban# chmod -R 777 *
root@pve:~/proxmox-fail2ban# ls -l
total 20
drwxrwxrwx 2 root root 4096 Feb 28 16:45 img
-rwxrwxrwx 1 root root  223 Feb 28 16:45 jail.local
-rwxrwxrwx 1 root root  108 Feb 28 16:45 proxmox.conf
-rwxrwxrwx 1 root root 1894 Feb 28 16:45 README.md
-rwxrwxrwx 1 root root  341 Feb 28 16:45 setup-fail2ban.sh
root@pve:~/proxmox-fail2ban#
```

- Running Program:

```bash
root@pve:~/proxmox-fail2ban# ./setup-fail2ban.sh
Get:1 http://security.debian.org bookworm-security InRelease [48.0 kB]
Hit:2 http://ftp.debian.org/debian bookworm InRelease
Get:3 http://ftp.debian.org/debian bookworm-updates InRelease [55.4 kB]
Hit:4 http://download.proxmox.com/debian/ceph-quincy bookworm InRelease
Hit:5 http://download.proxmox.com/debian/pve bookworm InRelease
Fetched 103 kB in 2s (64.0 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
230 packages can be upgraded. Run 'apt list --upgradable' to see them.
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  python3-pyinotify whois
Suggested packages:
  system-log-daemon monit python-pyinotify-doc
The following NEW packages will be installed:
  fail2ban python3-pyinotify whois
0 upgraded, 3 newly installed, 0 to remove and 230 not upgraded.
Need to get 549 kB of archives.
```

Detail Documentation: [proxmox-fail2ban](https://github.com/anggrdwjy/proxmox-fail2ban)

---

## Support

- [:octocat: Follow me on GitHub](https://github.com/anggrdwjy)
- [🔔 Subscribe me on Youtube](https://www.youtube.com/@anggarda.wijaya)

## Bug Report

Please open an issue on GitHub with as much information as possible if you found a bug.

- Your Virtual Private Server, MikroTik, Proxmox and Fail2ban Version
- All the logs and message outputted
- etc

## License

This project is licensed under the **MIT License** — it is free to use, modify, and distribute, including for commercial purposes, as long as you include the copyright notice and this license.

See the full file at [`LICENSE`](LICENSE).
