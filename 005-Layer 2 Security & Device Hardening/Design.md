# Layer 2 Security & Device Hardening

A Cisco networking lab focused on access-layer security: DHCP Snooping, Dynamic ARP Inspection, Port Security, switchport hardening and secure device management, in a single-office network with inter-VLAN routing on a Layer 3 switch.

<img width="1770" height="981" alt="lab005 topology" src="images/lab005-topology.png" />

## 1. Lab Scenario

Asesoría Lumen is a small tax and employment advisory firm with a single office: four advisors, a receptionist, a network printer, an IT workstation and a waiting room where clients can use the Wi-Fi or plug a laptop into a wall port.

Until now the network was flat, with everything in VLAN 1. Last month the firm had three incidents:

1. A client plugged a home router into the waiting room port. It started handing out IP addresses, several PCs received a fake default gateway and lost connectivity for a whole morning.
2. An advisor connected a small switch under the desk to plug in a second, personal device without telling anyone.
3. An audit found that the switches were managed over Telnet, with the password `cisco`, from any port in the office, including the waiting room.

Management also asked for protection against ARP spoofing, where a device impersonates the default gateway to intercept traffic.

The goal of the lab is to redesign the network so none of this can happen again, and to document the reasoning behind every protection.

The devices in the lab are:

- **R1:** edge router. It is the DHCP server for the whole office and the default gateway of the Guests VLAN.
- **SW2:** Layer 3 switch for the office. It connects the Employees and the IT workstation and routes between their VLANs.
- **SW1:** Layer 2 access switch for the waiting room. It connects the access point and the wired guest port.

End devices:

- **PC1–PC4:** advisors. **PC5:** reception. Both groups belong to the Employees VLAN.
- **Printer:** network printer with a static IP address.
- **Admin:** IT workstation used to manage the network devices.
- **Guest4:** a client laptop on the waiting room wall port.
- **AP:** the waiting room access point. In GNS3 it is a placeholder node.

The three phones (`Guest1`–`Guest3`) in the diagram only represent wireless clients. They are not simulated nodes.

## 2. Topology

| From | To | Link type | Notes |
|---|---|---|---|
| SW2 `Gi1/1` | R1 `Gi1/0` | Routed point-to-point | `192.168.3.8/30` |
| SW1 `Gi0/2` | R1 `Gi4/0` | Access port, VLAN 10 | Guests, no subinterfaces on R1 |
| SW2 `Gi2/0` | SW1 `Gi0/3` | 802.1Q trunk | VLAN 30 only, native VLAN 999 |

End devices:

- **SW2:** `Gi0/0` for the Printer, `Gi0/1–Gi0/3`, `Gi1/0` and `Gi1/2` for the five Employees PCs, and `Gi1/3` for Admin.
- **SW1:** `Gi0/0` for the AP and `Gi0/1` for the wired guest port (`Guest4`).

Unused ports are shut down and parked in an unused VLAN:

- **SW2:** `Gi2/1–Gi2/3` and `Gi3/0–Gi3/3`.
- **SW1:** `Gi1/0–Gi1/3`, `Gi2/0–Gi2/3` and `Gi3/0–Gi3/3`.

The Guests VLAN never reaches `SW2` at Layer 2. Guest traffic goes straight from `SW1` to R1, and the only trunk between the switches carries the management VLAN.

## 3. VLAN Design

| VLAN | Name | Purpose | Switch |
|---|---|---|---|
| 10 | GUESTS | Waiting room: AP and wired guest port | SW1 |
| 20 | EMPLOYEES | Advisors, reception and printer | SW2 |
| 30 | ADMIN | IT workstation and switch management | SW2, SW1 |
| 998 | GHOST | Parking VLAN for unused ports. No hosts, no IP | SW2, SW1 |
| 999 | NATIVE | Native VLAN of the trunk. No hosts, no IP | SW2, SW1 |

VLAN 1 is not used for anything. Reception shares the Employees VLAN with the advisors because both need the same resources.

## 4. Addressing

| Segment | Network | Usable range | Broadcast | Gateway | Addressing |
|---|---|---|---|---|---|
| VLAN 10 Guests | `192.168.1.0/26` | `.1 – .62` | `.63` | `192.168.1.62` (R1) | DHCP |
| VLAN 20 Employees | `192.168.2.0/28` | `.1 – .14` | `.15` | `192.168.2.1` (SW2) | DHCP, static for the printer |
| VLAN 30 Admin | `192.168.3.0/29` | `.1 – .6` | `.7` | `192.168.3.1` (SW2) | Static |
| SW2 ↔ R1 | `192.168.3.8/30` | `.9 – .10` | `.11` | — | Static |

The subnet sizes follow what each segment needs:

- **Guests `/26`:** 62 addresses. Wireless clients come and go, and each visitor can bring more than one device.
- **Employees `/28`:** 14 addresses for six devices, with room to grow.
- **Admin `/29`:** 6 addresses for the gateway, the management IP of `SW1` and the IT workstation.
- **SW2 ↔ R1 `/30`:** a point-to-point link only needs two addresses.

Static addresses:

| Device | Address |
|---|---|
| R1 `Gi4/0` (Guests gateway) | `192.168.1.62` |
| R1 `Gi1/0` | `192.168.3.9` |
| SW2 `Vlan20` (Employees gateway) | `192.168.2.1` |
| SW2 `Vlan30` (Admin gateway and SW2 management) | `192.168.3.1` |
| SW2 `Gi1/1` | `192.168.3.10` |
| SW1 `Vlan30` (management) | `192.168.3.2` |
| Admin | `192.168.3.3` |
| Printer | `192.168.2.2` |

`192.168.1.60` and `192.168.1.61` are reserved for infrastructure in the Guests VLAN. `.61` is set aside for the management address of the access point.

## 5. Layer 3 Design

Routing is split between two devices:

- **SW2** routes between Employees and Admin with one SVI per VLAN (`ip routing`). Its default route points to R1 (`192.168.3.9`).
- **R1** is the gateway of the Guests VLAN on its physical interface `Gi4/0`. It reaches Employees and Admin with two static routes through `SW2` (`192.168.3.10`).

The link between `SW2` and R1 is a routed port, not a trunk. It draws a clear line between the office switch and the edge router, and it keeps Spanning Tree and the internal VLANs away from the router.

## 6. DHCP Design

R1 is the only DHCP server in the network, with one pool per user VLAN:

| Pool | Network | Default router | Excluded |
|---|---|---|---|
| EMPLOYEES | `192.168.2.0/28` | `192.168.2.1` | `.1` (gateway) and `.2` (printer) |
| GUESTS | `192.168.1.0/26` | `192.168.1.62` | `.60` and `.61` (infrastructure) and `.62` (gateway) |

Every address that is configured statically inside a DHCP range is excluded from the pool. Otherwise R1 could lease the printer's address to a PC and cause a duplicate IP.

Employees are not on the same segment as R1, so their DHCP broadcasts can't reach it directly. `SW2` relays them with `ip helper-address 192.168.3.9` on `Vlan20`. R1 answers to the relay address (`192.168.2.1`), which is why it needs the static route back to the Employees network.

The Admin VLAN has no pool. It only holds network infrastructure and the IT workstation, so every address is static.

## 7. DHCP Snooping

DHCP Snooping stops rogue DHCP servers like the one in the first incident. Server messages (OFFER, ACK) are only accepted on trusted ports, and every lease is recorded in a binding table that Dynamic ARP Inspection uses later.

| Switch | VLAN | Trusted ports | Rate limit on user ports |
|---|---|---|---|
| SW2 | 20 | None | 10 packets/s |
| SW1 | 10 | `Gi0/2` (R1) | 10 packets/s, 20 on the AP port |

- **SW1:** the legitimate server is R1, so only the port facing R1 is trusted.
- **SW2:** no port needs to be trusted. The DHCP server sits behind the routed port, and `SW2` itself relays the messages, so no legitimate reply enters through an access port.
- **Rate limit:** a port that exceeds it goes err-disabled, which stops a client from exhausting the pool with fake requests. The AP port gets a higher limit because it aggregates several wireless clients.
- **Option 82:** insertion is disabled on both switches. Nothing in this network uses that information, and a Cisco IOS DHCP server drops requests that carry option 82 with an empty relay address (`giaddr`), which is exactly what an access switch sends when the server is on the same VLAN.
- **Admin and native VLANs:** not snooped. Admin uses static addresses and the native VLAN has no hosts.

## 8. Dynamic ARP Inspection

Dynamic ARP Inspection (DAI) stops ARP spoofing. On untrusted ports, every ARP packet is checked against the DHCP Snooping binding table, and packets whose IP–MAC pair is not in the table are dropped.

| Switch | VLAN | Trusted ports | Exceptions |
|---|---|---|---|
| SW2 | 20 | None | ARP ACL `PRINTER` |
| SW1 | 10 | `Gi0/2` (R1) and `Gi0/3` (trunk to SW2) | — |

- **R1 on SW1:** R1 has a static address, so it is not in the binding table. Without trusting its port, DAI would drop the gateway's ARP and the guests would lose their default gateway.
- **Uplink between the switches:** `SW1 Gi0/3` only carries VLAN 30, which is not inspected. It is trusted anyway because it connects two pieces of infrastructure, following the usual practice of trusting links between switches.
- **SW2:** the Employees gateway is the switch's own SVI, which does not enter through any port, so no port needs to be trusted.
- **Printer:** it has a static address too, so it is not in the binding table either. Instead of trusting its port, an ARP ACL allows only its IP–MAC pair (`192.168.2.2`), so anything else on that port is still inspected.
- **Extra validation:** `ip arp inspection validate ip dst-mac src-mac` also drops ARP packets whose MAC addresses don't match the Ethernet header, or that carry invalid IP addresses.
- **Admin VLAN:** not inspected. It only has static addresses and no DHCP bindings.

## 9. Port Security

Port Security limits which and how many MAC addresses each port accepts. Every type of port has its own policy:

| Port | Switch | Max MACs | How MACs are learned | Violation | Aging |
|---|---|---|---|---|---|
| Employees PCs (`Gi0/1–Gi0/3`, `Gi1/0`, `Gi1/2`) | SW2 | 1 | Sticky | Shutdown | — |
| Printer (`Gi0/0`) | SW2 | 1 | Static, configured by hand | Shutdown | — |
| Admin (`Gi1/3`) | SW2 | 1 | Sticky | Shutdown | — |
| Wired guest port (`Gi0/1`) | SW1 | 1 | Dynamic | Restrict | 60 min, inactivity |
| Access point (`Gi0/0`) | SW1 | 10 | Dynamic | Restrict | 60 min, inactivity |

- **Employees and Admin:** one device per desk, learned automatically with sticky so the MAC is written into the running configuration and survives a reload once saved. If someone connects another device, like the switch in the second incident, the port shuts down and stays down until IT reviews it. There is no automatic recovery for Port Security on `SW2`.
- **Printer:** its MAC is configured by hand, so no other device can ever take its port.
- **Waiting room:** a different laptop comes in every day, so MACs can't be fixed. Restrict mode drops traffic from extra devices and logs the violation, but keeps the port up for the legitimate one. Aging frees the address after 60 minutes of inactivity so the next client can connect.
- **Access point:** every wireless client appears behind this port with its own MAC, so a limit of one would break the Wi-Fi. Ten covers the waiting room capacity.

## 10. Switchport Hardening

- **Unused ports:** shut down and assigned to VLAN 998 (`GHOST`), which has no hosts, no IP and is not allowed on any trunk.
- **Access ports:** fixed in access mode with `switchport nonegotiate`, so they never negotiate a trunk with DTP.
- **Trunk `SW2 Gi2/0` ↔ `SW1 Gi0/3`:** static trunk with `nonegotiate`, native VLAN 999 and only VLAN 30 allowed. A native VLAN without hosts prevents VLAN hopping through double tagging, and allowing only VLAN 30 keeps the guests off `SW2`.
- **PortFast and BPDU Guard:** enabled on every user port. PortFast brings the port up without waiting for Spanning Tree, and BPDU Guard shuts it down if a switch is connected to it. On `SW2`, ports shut down by BPDU Guard recover automatically after the default 300 seconds.
- **Automatic recovery on SW1:** enabled for DHCP rate limiting and DAI, so a waiting room port shut down by either of them comes back on its own. Recovery for Port Security violations is also enabled as a safety net, although both waiting room ports use restrict mode and are not shut down by a violation.

## 11. Device Hardening

The same security baseline is applied to R1, SW1 and SW2:

| Measure | Configuration |
|---|---|
| No readable passwords | `service password-encryption` |
| Minimum password length | `security passwords min-length 10` |
| Strong hash for privileged mode | `enable algorithm-type scrypt secret` (type 9) |
| Local users | `admin` (privilege 15) and `viewer` (privilege 1, read only) |
| SSH only | RSA 2048 keys, `ip ssh version 2`, `transport input ssh` on the VTY lines |
| Management restricted to the Admin VLAN | Standard ACL `MGMT` (`192.168.3.0/29`) with `access-class` on the VTY lines |
| Console protected | `login local` on the console line |
| Idle sessions closed | `exec-timeout 10 0` on console and VTY |
| Brute-force protection | `login block-for 120 attempts 3 within 60`, with logging of failed and successful logins |
| Legal warning | `banner motd` |
| No unused management services | `no ip http server`, `no ip http secure-server` |

`viewer` has its own password, different from the enable secret, so it can't simply type `enable` and get privilege 15 with its own credentials.

## 12. Guest Isolation

Guests should only reach their gateway and the Internet. R1 filters them with the extended ACL `Guest_isolation`, applied inbound on `Gi4/0`:

```text
deny   ip 192.168.1.0 0.0.0.63 192.168.2.0 0.0.0.15
deny   ip 192.168.1.0 0.0.0.63 192.168.3.0 0.0.0.15
permit ip any any
```

- The first line blocks the Employees VLAN.
- The second line uses a `/28` wildcard on purpose: it covers both the Admin VLAN (`192.168.3.0/29`) and the `SW2`–R1 link (`192.168.3.8/30`), so guests can't reach the management addresses of R1 or `SW2` on that link.
- The ACL is applied inbound on the guest interface, as close as possible to the source, so the traffic is dropped before it is routed.
- DHCP and traffic to the gateway itself are not affected. Management access to R1 from the guest side is still blocked by the `MGMT` ACL on its VTY lines.

## 13. Notes

- **Access point:** the AP is a VPCS placeholder, because GNS3 does not simulate wireless. Its port policy is designed for real wireless clients, but the limit of ten MACs can't be tested with a single node.
- **IT workstation:** `Admin` is also a VPCS node, which has no SSH client. SSH access tests need an SSH-capable host in VLAN 30.
- **Passwords:** the passwords shown in the screenshots and configuration blocks are only used in this lab.
- **Internet access:** there is no WAN in this lab. The ACL already allows guest traffic to any other destination, so connecting the office to a provider would only need a WAN interface, a default route and NAT on R1.
- **Lines starting with `$`:** in some screenshots IOS scrolled long commands to the left, so the start of the line is hidden.

## 14. Configuration Pages

- [R1](R1%20Config.md)
- [SW1](SW1%20Config.md)
- [SW2](SW2%20Config.md)
- [End devices and test plan](Endhosts%20Config%20%26%20Test%20Plan.md)

## 15. Environment

**GNS3 2.2 · GNS3 VM · Cisco IOS (R1) · Cisco IOSvL2 (SW1, SW2) · VPCS**
