# SW1 (Waiting Room) Configuration

`SW1` is the Layer 2 access switch of the waiting room. It connects the access point and the wired guest port to the Guests VLAN, sends that traffic straight to R1, and is managed from the Admin VLAN through a trunk to `SW2`.

![hostname and enable secret](images/sw1-01-hostname-enable.png)

The hostname was set to `SW1` and privileged EXEC mode was protected with `enable secret`. It was replaced later by a stronger scrypt hash in the [device hardening](#device-hardening) step.

## VLANs

![vlans](images/sw1-02-vlans.png)

The same VLAN IDs and names as on `SW2` were created, so both switches are consistent:

- **VLAN 10 (`GUESTS`):** the only user VLAN on this switch.
- **VLAN 30 (`ADMIN`):** used only for the management address of `SW1`.
- **VLAN 999 (`NATIVE`)** and **VLAN 998 (`GHOST`):** native VLAN of the trunk and parking VLAN for unused ports, with no hosts.

## Access Ports

![r1 port](images/sw1-03-r1-port.png)

`G0/2`, the link to R1, was set as an access port in VLAN 10. R1 has the Guests gateway directly on its physical interface, so the link only carries one VLAN and no trunk is needed.

![guest port](images/sw1-04-guest-port.png)

`G0/1`, the wired guest port in the waiting room, was set as an access port in VLAN 10.

## Trunk to SW2

![trunk](images/sw1-05-trunk.png)

`G0/3`, the link to `SW2`, was configured as a static trunk that only allows VLAN 30, with native VLAN 999 and DTP disabled with `nonegotiate`. It matches the other end on `SW2`. The Guests VLAN is not allowed, so guest traffic never reaches `SW2` and always goes through R1, where it is filtered.

## Port Security

![port security](images/sw1-06-port-security.png)

Port Security was first enabled on both waiting room ports (`G0/0` and `G0/1`) with a maximum of one MAC address. `errdisable recovery cause psecure-violation` was also enabled, as a safety net for any port that ends up err-disabled by a violation.

The final policy of each port is explained in [Access Point and Guest Ports](#access-point-and-guest-ports).

## DHCP Snooping

![dhcp snooping](images/sw1-07-dhcp-snooping.png)

DHCP Snooping was enabled globally and for VLAN 10.

- `G0/2`, the port towards R1, is the only trusted port, because R1 is the legitimate DHCP server. A DHCP server plugged into the waiting room, like the home router in the first incident, is ignored.
- The waiting room ports were limited to 10 DHCP packets per second, and `errdisable recovery cause dhcp-rate-limit` brings a port back automatically if it is shut down for exceeding that limit. The AP port later got a higher limit.

## Dynamic ARP Inspection

![dai](images/sw1-08-dai.png)

DAI was enabled for VLAN 10, with automatic recovery for ports shut down by DAI and the same extra validation as on `SW2` (`ip dst-mac src-mac`).

`G0/2` and `G0/3` were set as trusted:

- **`G0/2` (R1):** R1 has a static address, so it is not in the DHCP Snooping binding table. If this port were untrusted, DAI would drop the ARP of the guests' default gateway.
- **`G0/3` (trunk to `SW2`):** an infrastructure link between two switches. It is trusted following the usual practice for inter-switch links.

## Unused Ports

![unused ports](images/sw1-09-unused-ports.png)

The twelve unused ports (`G1/0–G1/3`, `G2/0–G2/3` and `G3/0–G3/3`) were set as access ports in VLAN 998 and shut down.

## Access Point and Guest Ports

![ap and guest ports](images/sw1-10-ap-guest-ports.png)

`G0/0`, the access point, was reset with `default interface` and rebuilt with its own policy. Every wireless client appears behind this port with its own MAC address, so the limit of one MAC would break the Wi-Fi:

- Access port in VLAN 10, with `nonegotiate`.
- Port Security with a maximum of 10 MAC addresses, enough for the capacity of the waiting room.
- `violation restrict`: an extra device is dropped and logged, but the port stays up for the other clients.
- `aging time 60` with `aging type inactivity`: the MAC of a client that leaves is freed after 60 minutes without traffic, so new visitors can connect.
- PortFast and BPDU Guard.
- DHCP rate limit of 20 packets per second, higher than a normal port because it aggregates several clients.

`G0/1`, the wired guest port, kept its maximum of one MAC, but got the same restrict mode and aging. A new laptop comes in every day, so the port can't be tied to a fixed MAC, and an extra device should be logged without cutting off the legitimate client. It also got `nonegotiate`, PortFast and BPDU Guard.

## Management

![management svi](images/sw1-11-mgmt-svi.png)

The management address of `SW1` is `192.168.3.2/29` on `Vlan30`, the Admin VLAN, which reaches `SW1` through the trunk. Management is never done from the Guests VLAN, which was the problem found in the audit.

The remaining configuration was applied without screenshots:

```text
ip default-gateway 192.168.3.1
no ip dhcp snooping information option
interface GigabitEthernet0/2
 switchport nonegotiate
```

- **`ip default-gateway`:** `SW1` does not route, so it needs a default gateway to answer the IT workstation, which reaches it from another subnet. The gateway is the `Vlan30` SVI on `SW2`.
- **`no ip dhcp snooping information option`:** with option 82 enabled, `SW1` would add it to the guests' DHCP requests with an empty relay address (`giaddr`), and a Cisco IOS DHCP server like R1 drops those requests. Nothing in this network uses option 82, so it is disabled.
- **`nonegotiate` on `G0/2`:** the link to R1 never negotiates a trunk.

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

The configuration was saved with `write`.

> **Note:** the management default gateway, the option 82 setting, `nonegotiate` on `G0/2` and the device hardening were applied without screenshots, so they are shown as configuration blocks.
