# University Campus Network Design

A segmented, hierarchical enterprise-style campus network designed for a university environment using **Cisco IOS**, featuring **802.1Q VLAN segmentation**, **Router-on-a-Stick inter-VLAN routing**, **centralized DHCP**, **dedicated management VLAN hardening**, **Layer-2 port security**, and **role-based extended IPv4 ACLs**.

**Author:** AnilMarneni  
**License:** [MIT](LICENSE)

---

## Topology Diagram

![University Campus Network Topology](Campus-Network-Topology.svg)

```mermaid
flowchart TD
    R1["Campus-Core-R1 (Cisco 2911)<br/>Gi0/0: 802.1Q Subinterfaces + DHCP + ACLs"]
    DSW0["Campus-Dist-SW0 (Cisco 2960-24TT)<br/>Mgmt VLAN 99: 10.20.99.2/24"]

    R1 -- "Gi0/0 &lt;-&gt; Gi0/1 (802.1Q Trunk)" --> DSW0

    DSW0 -- "Fa0/1" --> SW1["ASW-Admin (VLAN 10)<br/>10.20.10.0/24"]
    DSW0 -- "Fa0/2" --> SW2["ASW-Faculty (VLAN 20)<br/>10.20.20.0/24"]
    DSW0 -- "Fa0/3" --> SW3["ASW-Labs (VLAN 30)<br/>10.20.30.0/24"]
    DSW0 -- "Fa0/4" --> SW4["ASW-Library (VLAN 40)<br/>10.20.40.0/24"]
    DSW0 -- "Fa0/5" --> SW5["ASW-Servers (VLAN 50)<br/>10.20.50.0/24"]
    DSW0 -- "Fa0/6" --> SW6["ASW-Guest (VLAN 60)<br/>10.20.60.0/24"]
```

---

## Architecture & Device Inventory

| Device | Model | Role | Management IP |
|---|---|---|---|
| `Campus-Core-R1` | Cisco 2911 ISR | Inter-VLAN routing (Router-on-a-Stick), DHCP server, Extended ACL enforcement | `10.20.99.1/24` |
| `Campus-Dist-SW0` | Cisco 2960-24TT | Central distribution switch aggregating all departmental 802.1Q trunks | `10.20.99.2/24` |
| `ASW-Admin` | Cisco 2960-24TT | Administration access switch (2 PCs, 1 network printer) | `10.20.99.11/24` |
| `ASW-Faculty` | Cisco 2960-24TT | Faculty access switch (2 laptops, 1 network printer) | `10.20.99.12/24` |
| `ASW-Labs` | Cisco 2960-24TT | Student Labs access switch (3 lab workstations) | `10.20.99.13/24` |
| `ASW-Library` | Cisco 2960-24TT | Library access switch (2 research kiosks, 1 wireless AP `Lib-AP1`) | `10.20.99.14/24` |
| `ASW-Servers` | Cisco 2960-24TT | Campus Data Center switch (`LMS-Web`, `DNS-Auth`, `Admin-DB`) | `10.20.99.15/24` |
| `ASW-Guest` | Cisco 2960-24TT | Guest Wi-Fi switch (`Guest-AP1` serving SSID `Campus-Guest`) | `10.20.99.16/24` |

---

## VLAN & IPv4 Addressing Plan

All campus subnets are allocated from the `10.20.0.0/16` address block with `/24` per department/function.

| VLAN | Name | Subnet | Default Gateway | Addressing Method | End Devices |
|---:|---|---|---|---|---|
| **10** | `Admin` | `10.20.10.0/24` | `10.20.10.1` | DHCP (`.11+`) & Static (`.50`) | `Admin-PC1`, `Admin-PC2`, `Admin-Printer` (`10.20.10.50`) |
| **20** | `Faculty` | `10.20.20.0/24` | `10.20.20.1` | DHCP (`.11+`) & Static (`.50`) | `Faculty-Laptop1`, `Faculty-Laptop2`, `Faculty-Printer` (`10.20.20.50`) |
| **30** | `Student-Labs` | `10.20.30.0/24` | `10.20.30.1` | DHCP (`.11+`) | `Lab-PC1`, `Lab-PC2`, `Lab-PC3` |
| **40** | `Library` | `10.20.40.0/24` | `10.20.40.1` | DHCP (`.11+`) | `Lib-Kiosk1`, `Lib-Kiosk2`, `Lib-AP1` → tablet |
| **50** | `Servers` | `10.20.50.0/24` | `10.20.50.1` | Static | `LMS-Web` (`.10`), `DNS-Auth` (`.11`), `Admin-DB` (`.12`) |
| **60** | `Guest-WiFi` | `10.20.60.0/24` | `10.20.60.1` | DHCP (`.11+`) | `Guest-AP1` → `Guest-Phone1`, `Guest-Laptop1` |
| **99** | `Management` | `10.20.99.0/24` | `10.20.99.1` | Static (Native VLAN) | Router & switch management SVIs (`.1`, `.2`, `.11`–`.16`) |

---

## Security & ACL Policy Matrix

Extended IPv4 ACLs are applied **inbound** on `Campus-Core-R1` subinterfaces to enforce least-privilege segmentation:

| Source VLAN | ACL Name | Allowed Targets | Blocked Targets |
|---|---|---|---|
| **VLAN 10 (Admin)** | *Unrestricted* | All internal VLANs, `Admin-DB` (`10.20.50.12`), Management VLAN 99 | None |
| **VLAN 20 (Faculty)** | `ACL-FACULTY-IN` | `LMS-Web`, `DNS-Auth`, Faculty/Library/Labs/Admin printers & hosts | `Admin-DB` (`10.20.50.12`), Management VLAN 99 |
| **VLAN 30 (Student-Labs)** | `ACL-LABS-IN` | `LMS-Web` (`10.20.50.10`), `DNS-Auth` (`10.20.50.11`), Library, Faculty | Administration VLAN 10, `Admin-DB` (`10.20.50.12`), Management VLAN 99 |
| **VLAN 40 (Library)** | `ACL-LIBRARY-IN` | `LMS-Web`, `DNS-Auth`, Faculty, Labs | Administration VLAN 10, `Admin-DB` (`10.20.50.12`), Management VLAN 99 |
| **VLAN 60 (Guest-WiFi)** | `ACL-GUEST-IN` | DNS (`UDP/TCP 53` to `10.20.50.11`), Campus LMS (`HTTP/HTTPS` to `10.20.50.10`), External traffic | All other internal `10.20.0.0/16` campus subnets |

### Layer-2 Hardening Features

- **Dedicated Native & Management VLAN (`VLAN 99`)**: Separates control-plane switch management from user traffic and avoids leaving Native VLAN 1 on trunks.
- **Explicit Trunk Allowed VLAN Lists**: Each distribution-to-access trunk only carries the specific department VLAN plus Management VLAN 99.
- **PortFast & BPDU Guard**: Enabled on all wired access ports to speed up DHCP acquisition and protect against rogue switch loops.
- **Port Security**: Configured with sticky MAC learning (`maximum 2` on user ports, `maximum 1` with `violation shutdown` on server ports).
- **Unused Port Shutdown**: All unused switch interfaces are administratively shut down.

---

## Configuration Files

Ready-to-apply Cisco IOS configurations are organized under [`configs/`](configs):

- [`configs/Core-Router-R1.cfg`](configs/Core-Router-R1.cfg) — Core router subinterfaces, DHCP pools/exclusions, extended ACLs, and SSH baseline.
- [`configs/Distribution-Switch-DSW0.cfg`](configs/Distribution-Switch-DSW0.cfg) — Central distribution switch VLANs, trunk links, and management SVI.
- [`configs/Access-Switches.cfg`](configs/Access-Switches.cfg) — Configurations for all six departmental Cisco 2960-24TT access switches.

---

## Building & Testing in Cisco Packet Tracer

1. Place **1× Cisco 2911 router** (`Campus-Core-R1`), **7× Cisco 2960-24TT switches** (`Campus-Dist-SW0` and six `ASW-*` switches), **2× AccessPoint-PT** (`Lib-AP1`, `Guest-AP1`), **3× Servers**, **2× Printers**, and client PCs/laptops/tablets as shown in the topology diagram.
2. Cable `Campus-Core-R1 Gi0/0` to `Campus-Dist-SW0 Gi0/1`, and `Campus-Dist-SW0 Fa0/1`–`Fa0/6` to `Gi0/1` on each respective access switch.
3. Paste the CLI configurations from [`configs/`](configs) into each device. On `Campus-Core-R1`, run `crypto key generate rsa` (modulus `2048`) to enable SSHv2.
4. Set static IPs on `LMS-Web` (`10.20.50.10`), `DNS-Auth` (`10.20.50.11`), `Admin-DB` (`10.20.50.12`), `Admin-Printer` (`10.20.10.50`), and `Faculty-Printer` (`10.20.20.50`), and enable **DHCP** on all remaining PCs, laptops, kiosks, and wireless clients.

### Verification Commands

- **Router:** `show ip interface brief`, `show ip route`, `show ip dhcp binding`, `show access-lists`
- **Switches:** `show vlan brief`, `show interfaces trunk`, `show port-security`, `show spanning-tree`

### ACL Test Cases

1. From **Guest-Laptop1** (`VLAN 60`), open HTTP/HTTPS to `10.20.50.10` (`LMS-Web`) → **Succeeds**.
2. From **Guest-Laptop1** (`VLAN 60`), `ping 10.20.10.11` (`Admin-PC1`) or `ping 10.20.50.12` (`Admin-DB`) → **Blocked** by `ACL-GUEST-IN`.
3. From **Lab-PC1** (`VLAN 30`), `ping 10.20.50.10` (`LMS-Web`) → **Succeeds**; `ping 10.20.50.12` (`Admin-DB`) → **Blocked** by `ACL-LABS-IN`.
4. From **Admin-PC1** (`VLAN 10`), `ping 10.20.50.12` (`Admin-DB`) and `ping 10.20.99.2` (`DSW0`) → **Succeeds**.
