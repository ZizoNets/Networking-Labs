# SW2 (Office Layer 3 Switch) Configuration

`SW2` is the main switch of the office. It connects the five Employees PCs, the printer and the IT workstation, routes between the Employees and Admin VLANs, and has a routed link to R1 and a trunk to `SW1`.

![hostname](images/sw2-01-hostname.png)

The hostname was set to `SW2` so the device is easy to recognize.

![console](images/sw2-02-console.png)

`logging synchronous` was enabled on the console, so log messages don't break the line being typed.

![enable secret](images/sw2-03-enable-secret.png)

Privileged EXEC mode was protected with `enable secret`. It was replaced later by a stronger scrypt hash in the [device hardening](#device-hardening) step.

## VLANs and Access Ports

![employees vlan](images/sw2-04-employees-vlan.png)

`G0/0–G0/3`, `G1/0` and `G1/2` were set as access ports in VLAN 20 for the five Employees PCs and the printer. The VLAN did not exist yet, so IOS created it, and it was named `EMPLOYEES`.

![admin and other vlans](images/sw2-05-admin-vlans.png)

`G1/3`, the IT workstation, was set as an access port in VLAN 30 (`ADMIN`). Two more VLANs were created without any ports or IP addresses:

- **VLAN 999 (`NATIVE`):** native VLAN of the trunk. Keeping it empty prevents VLAN hopping through double tagging.
- **VLAN 998 (`GHOST`):** parking VLAN for unused ports, so a port that is enabled by mistake doesn't land in a real VLAN.

## Trunk to SW1

![trunk](images/sw2-06-trunk.png)

`G2/0`, the link to `SW1`, was configured as a static 802.1Q trunk:

- `switchport trunk encapsulation dot1q` comes first, because the switch refuses trunk mode while the encapsulation is still on `auto`.
- Native VLAN 999, matching the other end.
- Only VLAN 30 is allowed. `SW1` only needs this trunk to be managed from the Admin VLAN, and keeping the Guests VLAN off the trunk means guest traffic never reaches `SW2` at Layer 2.
- `switchport nonegotiate` disables DTP, so the trunk is never negotiated.

## Layer 3

![layer 3](images/sw2-07-l3-svis-helper.png)

`ip routing` turns `SW2` into a router for its VLANs, and the default route sends everything else to R1 (`192.168.3.9`). Each VLAN got its SVI, which is the default gateway of that VLAN:

- `Vlan20`: `192.168.2.1/28` for Employees.
- `Vlan30`: `192.168.3.1/29` for Admin. It is also the management address of `SW2`.

`ip helper-address 192.168.3.9` on `Vlan20` relays the DHCP broadcasts of the Employees to R1, the DHCP server. A broadcast never crosses a router, so without the relay the PCs would never reach it.

`G1/1`, the link to R1, is a routed port with `192.168.3.10/30`:

```text
interface GigabitEthernet1/1
 no switchport
 ip address 192.168.3.10 255.255.255.252
```

## Port Security

![employees port security](images/sw2-08-employees-port-security.png)

Port Security was enabled on the five Employees ports with a maximum of one MAC address. They were then completed with:

- `mac-address sticky`, so the switch learns each PC's MAC by itself and writes it into the running configuration.
- `violation shutdown`, so a second device on the port, like a switch under a desk, err-disables it until IT reviews it.
- `switchport nonegotiate`, so the ports never negotiate a trunk with DTP.
- `ip dhcp snooping limit rate 10`, explained in [DHCP Snooping](#dhcp-snooping).

![printer port security](images/sw2-09-printer-port-security.png)

`G0/0`, the printer port, allows a single MAC address, and that MAC was configured by hand. Only the printer can use this port, even after a reload.

![admin port security](images/sw2-10-admin-port-security.png)

`G1/3`, the IT workstation, allows one sticky MAC with `violation shutdown`. Whoever is connected to this port is inside the management network, so it is as strict as the Employees ports. Like the other access ports, it also has DTP disabled:

```text
interface GigabitEthernet1/3
 switchport nonegotiate
```

## DHCP Snooping

![dhcp snooping](images/sw2-11-dhcp-snooping.png)

DHCP Snooping was enabled globally and for VLAN 20. It is not enabled for the Admin VLAN, which only has static addresses.

No port was set as trusted. The DHCP server is R1, which is reached through the routed port, and `SW2` relays the messages itself, so no legitimate DHCP reply ever enters through an access port. Any DHCP server connected to an Employees port is ignored.

Option 82 insertion was disabled with `no ip dhcp snooping information option`. Nothing in this network uses that information.

The Employees PC ports have a limit of 10 DHCP packets per second. A port that exceeds it is err-disabled, which stops a client from exhausting the pool with fake requests.

## Dynamic ARP Inspection

![dai](images/sw2-12-dai.png)

DAI was enabled for VLAN 20. Every ARP packet received on an untrusted port is checked against the DHCP Snooping binding table, so a PC can't claim the IP address of the gateway or of another device.

`ip arp inspection validate ip dst-mac src-mac` adds three checks: the source and destination MAC addresses in the ARP packet must match the Ethernet header, and invalid IP addresses are dropped.

`errdisable recovery cause arp-inspection` brings back a port that was shut down for exceeding the ARP rate limit.

![printer arp acl](images/sw2-13-printer-arp-acl.png)

The printer has a static IP address, so it is not in the binding table and DAI would drop its ARP. Instead of trusting its port, the ARP ACL `PRINTER` only allows its IP–MAC pair (`192.168.2.2`), so any other ARP on that port is still inspected.

## PortFast and BPDU Guard

![portfast and bpdu guard](images/sw2-14-portfast-bpduguard.png)

PortFast and BPDU Guard were enabled on the seven user ports:

- **PortFast:** the port goes straight to forwarding without waiting for Spanning Tree, so the PCs get their DHCP address without delay.
- **BPDU Guard:** if a switch is connected to the port and sends BPDUs, the port is err-disabled before it can create a loop.

`errdisable recovery cause bpduguard` brings the port back automatically after 300 seconds, the default interval. If the switch is still connected, BPDU Guard shuts the port down again.

## Unused Ports

![unused ports](images/sw2-15-unused-ports.png)

The seven unused ports (`G2/1–G2/3` and `G3/0–G3/3`) were set as access ports in VLAN 998 and shut down. A device connected to them gets no connectivity, and even if one is enabled by mistake, it lands in a VLAN with no hosts and no gateway.

![write](images/sw2-16-write.png)

The configuration was saved with `write`.

## Device Hardening

The same security baseline as [R1](R1%20Config.md#device-hardening) was applied:

```text
service password-encryption
security passwords min-length 10
enable algorithm-type scrypt secret ciscowithzizo
username admin privilege 15 algorithm-type scrypt secret ciscowithzizo
username viewer privilege 1 algorithm-type scrypt secret viewwithzizo
ip domain-name lumen.lab
crypto key generate rsa modulus 2048
ip ssh version 2
login block-for 120 attempts 3 within 60
login on-failure log
login on-success log
banner motd # Acceso restringido a personal autorizado. Toda actividad queda registrada. #
no ip http server
no ip http secure-server
ip access-list standard MGMT
 permit 192.168.3.0 0.0.0.7
 deny any log
line con 0
 login local
 exec-timeout 10 0
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 access-class MGMT in
 exec-timeout 10 0
```

The reasoning behind each line is on the [R1 page](R1%20Config.md#device-hardening). The configuration was saved again with `write` after the hardening.

> **Note:** the routed port `G1/1`, `nonegotiate` on `G1/3` and the device hardening were applied without screenshots, so they are shown as configuration blocks. The routed port also appears in the routing table of `SW2` as `192.168.3.8/30`, directly connected on `GigabitEthernet1/1`.
