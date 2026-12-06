# R1 (Edge Router) Configuration

`R1` is the edge router of the office. It is the default gateway of the Guests VLAN, the DHCP server for Guests and Employees, and the point where guest traffic is filtered before it can reach the internal networks.

## Interfaces

![interfaces](images/r1-01-interfaces.png)

- `G1/0` was configured with `192.168.3.9/30`. It is the routed point-to-point link to `SW2`, so a `/30` with two usable addresses is enough.
- `G4/0` was configured with `192.168.1.62/26`. It connects to `SW1` through an access port in VLAN 10 and is the default gateway of the Guests VLAN. The link carries a single VLAN, so no subinterfaces are needed.

## Static Routes

![static routes](images/r1-02-static-routes.png)

R1 is directly connected to Guests, but it needs to know where Employees and Admin are. Both networks are behind `SW2`, so two static routes point to it (`192.168.3.10`):

- `192.168.2.0/28` for Employees.
- `192.168.3.0/29` for Admin.

These routes are also needed for DHCP: R1 sends its replies to the relay address of `SW2` in the Employees VLAN (`192.168.2.1`), and without a route it could not reach it.

## DHCP

![dhcp](images/r1-03-dhcp.png)

R1 is the only DHCP server in the network. It has two pools:

- **EMPLOYEES:** `192.168.2.0/28` with `192.168.2.1` (the `Vlan20` SVI on `SW2`) as default router. The requests arrive relayed by `SW2`.
- **GUESTS:** `192.168.1.0/26` with `192.168.1.62` (R1 itself) as default router.

Every address configured statically inside those ranges was excluded, so it is never leased to a client:

- `192.168.2.1` and `192.168.2.2`: the Employees gateway and the printer.
- `192.168.1.60` and `192.168.1.61`: reserved for infrastructure in the Guests VLAN.
- `192.168.1.62`: the Guests gateway.

The Admin VLAN has no pool, because every device in it has a static address.

## Guest Isolation ACL

![guest acl](images/r1-04-guest-acl.png)

The extended ACL `Guest_isolation` keeps the guests out of the internal networks:

- The first line denies traffic from Guests (`192.168.1.0/26`) to Employees (`192.168.2.0/28`).
- The second line uses a `/28` wildcard (`0.0.0.15`) on purpose. It covers both the Admin VLAN (`192.168.3.0/29`) and the link between `SW2` and R1 (`192.168.3.8/30`), so guests can't reach the management addresses of R1 or `SW2` on that link.
- `permit ip any any` allows everything else, so guests still reach their gateway and, with a WAN, the Internet.

An extended ACL is placed as close as possible to the source, so it was applied inbound on `G4/0`, the guest interface. The traffic is dropped as soon as it enters R1, before it is routed.

## Device Hardening

![hardening](images/r1-05-hardening.png)

The audit found Telnet with the password `cisco` and management allowed from any port. This block replaces that with a security baseline that is applied in the same way to R1, `SW1` and `SW2`. In some lines IOS scrolled long commands to the left (`$`), so the start of the line is hidden.

**Passwords**

- `service password-encryption` hides any password that would otherwise appear in plain text in the configuration. It is a weak, reversible encoding (type 7), so it is only a protection against someone reading the screen, not a real hash.
- `security passwords min-length 10` rejects any new password shorter than 10 characters.
- `enable algorithm-type scrypt secret` protects privileged EXEC mode with scrypt (type 9), the strongest hash available on this image. It replaces the plain `enable secret` configured at the start, which uses MD5 (type 5) by default.

**Users**

- `admin`, with privilege 15, for full administration.
- `viewer`, with privilege 1, for read-only access. It has its own password, different from the enable secret, so it can't simply run `enable` with its own credentials.

**SSH**

- SSH needs RSA keys, and the keys need a hostname and a domain name, so `ip domain-name lumen.lab` was set first. The keys are named `R1.lumen.lab`.
- The keys use a 2048-bit modulus.
- `ip ssh version 2` disables the older and insecure version 1. The log message `SSH 1.99 has been enabled` is generated when the keys are created and means that both versions would be accepted, but the `ip ssh version 2` command limits the server to version 2.

**Login protection**

- `login block-for 120 attempts 3 within 60`: after three failed logins in 60 seconds, the device rejects all login attempts for 120 seconds, which slows down brute-force attacks.
- `login on-failure log` and `login on-success log` record every login attempt.
- `banner motd` shows a legal warning before the login prompt.

**Management services**

- `no ip http server` and `no ip http secure-server` disable the web management interface, which is not used.
- The standard ACL `MGMT` only permits the Admin VLAN (`192.168.3.0/29`) and logs everything else with `deny any log`.

**Lines**

- **Console:** `login local` asks for a local user, `exec-timeout 10 0` closes the session after 10 minutes of inactivity, and `logging synchronous` keeps log messages from breaking the line being typed.
- **VTY 0–15:** `login local`, `transport input ssh` to accept SSH only, so Telnet is rejected, `access-class MGMT in` so only the Admin VLAN can open a session, and the same 10-minute timeout.

The configuration was saved with `write`.
