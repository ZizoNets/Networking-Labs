# End Devices and Test Plan

This page has the configuration of the end devices and the plan used to test every protection of the lab.

## End Devices

All end devices are VPCS nodes. The Employees PCs and the wired guest get their address from R1 by DHCP. The printer and the IT workstation use static addresses, which are excluded from the DHCP pools.

| Device | VLAN | Switch port | Configuration (VPCS) |
|---|---|---|---|
| PC1–PC5 | 20 | SW2 `G0/1–G0/3`, `G1/0`, `G1/2` | `ip dhcp` |
| Printer | 20 | SW2 `G0/0` | `ip 192.168.2.2/28 192.168.2.1` |
| Admin | 30 | SW2 `G1/3` | `ip 192.168.3.3/29 192.168.3.1` |
| Guest4 | 10 | SW1 `G0/1` | `ip dhcp` |
| AP | 10 | SW1 `G0/0` | `ip 192.168.1.61/26 192.168.1.62` |

The configuration of every VPCS is saved with `save`.

The AP is only a placeholder for the access point, using the management address reserved for it. If it is given this static address while DAI is active on VLAN 10, it needs its own ARP ACL on `SW1`, like the printer on `SW2`.

## Test Plan

Every test is done with the devices that are already part of the topology, moving a cable or changing a setting temporarily. No extra attacker devices are added. Each temporary change is undone after the test.

### Baseline

| Test | How | Expected result |
|---|---|---|
| DHCP | `ip dhcp` on every PC and on `Guest4` | Employees get an address in `192.168.2.0/28` with gateway `.1`. `Guest4` gets one in `192.168.1.0/26` with gateway `.62` |
| Bindings | `show ip dhcp snooping binding` on `SW2` and `SW1`, `show ip dhcp binding` on R1 | Every DHCP client appears with its MAC, IP, VLAN and port |
| Inter-VLAN | Ping from a PC to the printer, to Admin and to `192.168.3.9` | All succeed |
| Management | Ping from Admin to `192.168.3.1`, `192.168.3.2` and `192.168.3.9` | All succeed |

### DHCP Snooping

| Test | How | Expected result |
|---|---|---|
| DHCP replies on an untrusted port | On `SW1`, remove `ip dhcp snooping trust` from `G0/2` temporarily and renew `Guest4` | `Guest4` gets no address, and `show ip dhcp snooping statistics` shows dropped packets. After restoring the trust, it gets an address again. This is the same mechanism that blocks a rogue DHCP server |
| Rate limit | `show ip dhcp snooping` on both switches | 10 packets/s on the user ports and 20 on the AP port |

### Dynamic ARP Inspection

| Test | How | Expected result |
|---|---|---|
| Static IP without a binding | Give `PC1` a static address in VLAN 20 instead of DHCP | Its ARP packets are dropped by DAI, the drop is logged and `PC1` can't reach its gateway. After going back to DHCP, it works again |
| Gateway impersonation | Give a PC the gateway's address (`192.168.2.1`). VPCS may refuse a duplicate address; in that case the previous test covers the same mechanism | Its ARP packets are dropped and logged, and the ARP table of the other PCs still points the gateway to `SW2` |
| Printer exception | Ping the printer from another VLAN | It responds, thanks to the ARP ACL `PRINTER`, while its port stays untrusted |
| Counters | `show ip arp inspection statistics vlan 20` and `vlan 10` | Forwarded and dropped packets per VLAN |

### Port Security

| Test | How | Expected result |
|---|---|---|
| Foreign device on a desk port | Connect `PC2` to the port of `PC1` | The port goes err-disabled and `show port-security` counts the violation. It stays down until it is recovered by hand with `shutdown` and `no shutdown` |
| Sticky persistence | Save the configuration and reload `SW2` | The sticky MAC addresses are still in `show port-security address` |
| Printer | Connect another device to the printer port | The port is err-disabled, because only the printer's MAC is allowed |
| Waiting room | Connect another device to the `Guest4` port while its MAC is still learned | The violation is logged and counted, but the port stays up. After the aging time, the new device is accepted. The aging time can be lowered temporarily to speed up this test |

### Switchport Hardening

| Test | How | Expected result |
|---|---|---|
| Unused port | Connect a PC to an unused port | No connectivity, because the port is shut down and parked in VLAN 998 |
| DTP | `show interfaces trunk` and `show dtp interface` on both switches | Only `SW2 G2/0` ↔ `SW1 G0/3` is a trunk, with VLAN 30 allowed and native VLAN 999. No port negotiates DTP |
| BPDU Guard | Connect a temporary cable from an unused port of `SW1` (enabled for the test) to a user port of `SW2` | The user port of `SW2` goes err-disabled. Both BPDU Guard and Port Security can trigger it, so `show interfaces status err-disabled` shows which one acted first |

### Device Hardening

| Test | How | Expected result |
|---|---|---|
| No readable passwords | `show running-config` on every device | No password in plain text, and the enable secret is type 9 |
| SSH only | Try Telnet and SSH to `192.168.3.1` from an SSH-capable host in VLAN 30 | Telnet is rejected and SSH works with the `admin` user |
| Management from another VLAN | From R1, `ssh -l admin 192.168.3.2` | Rejected by the `MGMT` ACL, because R1's source address is not in `192.168.3.0/29` |
| Brute force | Three failed SSH logins within 60 seconds | Logins are blocked for 120 seconds and the failures are logged |
| Read-only user | Log in as `viewer` and try `configure terminal` | Rejected, because the user has privilege 1 |

### Guest Isolation

| Test | How | Expected result |
|---|---|---|
| Internal networks | From `Guest4`, ping `192.168.2.1`, a PC, `192.168.3.1` and `192.168.3.10` | All fail |
| Gateway | From `Guest4`, ping `192.168.1.62` | It succeeds |
| ACL counters | `show access-lists Guest_isolation` on R1 | The deny lines count the blocked packets |
