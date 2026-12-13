# IPv4 Access Control Lists Lab with Troubleshooting (Cisco)

A Cisco Packet Tracer lab that puts a security policy on the Bologna branch router of **Northbridge Logistics**, the fictional company from my other network projects. Each department gets only the access it needs, using the three kinds of IPv4 ACL:

- a **standard ACL** that blocks one untrusted PC from the server network
- an **extended named ACL** that lets Sales reach the web server on HTTPS only
- a **VTY access-class** so only the admin subnet can SSH into the router

The repo also has **five troubleshooting tickets** for the ACL mistakes I see most often: wrong line order, the hidden implicit deny, wrong direction, wrong placement, and a subnet mask written where a wildcard belongs.

> Part of my CCNA (200-301) preparation. Related projects:
> [nat-pat-troubleshooting](https://github.com/sahelsadat-bouriabaf/nat-pat-troubleshooting) ·
> [dhcp-dns-troubleshooting](https://github.com/sahelsadat-bouriabaf/dhcp-dns-troubleshooting) ·
> [northbridge-hq-network](https://github.com/sahelsadat-bouriabaf/northbridge-hq-network)

## Topology

```
  SALES 192.168.10.0/24                         SERVERS 10.0.0.0/24
  S1 .10   S2 .50 (untrusted)                   WEB 10.0.0.80 (HTTP/HTTPS)
        |                                              |
     [SW-SALES]                                    [SW-SRV]
        | g0/1 192.168.10.1                            | g0/2 10.0.0.1 (router mgmt IP)
        +------------------------[ R1 ]----------------+
                                   | g0/0 (trunk, router-on-a-stick)
                                   |   g0/0.20  192.168.20.1  VLAN 20 HR
                                   |   g0/0.99  192.168.99.1  VLAN 99 ADMIN
                               [SW-OFFICE]
                               /        \
                     HR1 192.168.20.10   ADM 192.168.99.10
```

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| R1 | G0/1 | 192.168.10.1/24 | Sales gateway |
| R1 | G0/0.20 | 192.168.20.1/24 | HR gateway (VLAN 20) |
| R1 | G0/0.99 | 192.168.99.1/24 | Admin gateway (VLAN 99) |
| R1 | G0/2 | 10.0.0.1/24 | Server gateway, SSH management address |
| S1 | NIC | 192.168.10.10 | Sales PC |
| S2 | NIC | 192.168.10.50 | Sales PC, untrusted (blocked from servers) |
| HR1 | NIC | 192.168.20.10 | HR PC |
| ADM | NIC | 192.168.99.10 | IT admin PC |
| WEB | NIC | 10.0.0.80 | Intranet web server |

## Security policy

| # | Requirement | ACL | Type | Applied |
|---|---|---|---|---|
| 1 | S2 (192.168.10.50) must not reach the server network | `10` | Standard | G0/2 **out** (near destination) |
| 2 | Sales may reach WEB on **HTTPS (443) only**; other Sales traffic stays allowed | `SALES-IN` | Extended named | G0/1 **in** (near source) |
| 3 | HR has full access | none | | |
| 4 | Only the admin subnet may SSH into R1 | `5` | Standard | `line vty 0 15`, `access-class 5 in` |

Full policy matrix and expected results: [docs/security-policy.md](docs/security-policy.md)

## Troubleshooting tickets

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| [01](tickets/ticket-01-implicit-deny.md) | Nobody can reach the servers | ACL 10 has only a deny line, so the implicit deny blocks everyone | Add `permit any` |
| [02](tickets/ticket-02-wrong-order.md) | S2 still reaches the servers | `permit any` sits above the deny line | Re-create the ACL in the right order |
| [03](tickets/ticket-03-wrong-direction.md) | Sales can still ping the web server | SALES-IN applied **out** instead of **in** | Apply it inbound |
| [04](tickets/ticket-04-standard-near-source.md) | S2 is cut off from everything, not just servers | Standard ACL placed near the source | Move it to G0/2 out |
| [05](tickets/ticket-05-wildcard-vs-mask.md) | Admins can't SSH into R1 | Subnet mask used instead of wildcard in ACL 5 | Use `0.0.0.255` |

How I troubleshoot ACLs: [docs/methodology.md](docs/methodology.md)

## Repository structure

```
configs/
  R1-working.txt         final router config: interfaces, SSH, all three ACLs
  switches.txt           VLAN and trunk config for SW-OFFICE
  end-devices.md         IP settings for every PC and server
  broken/                faulty configs that recreate each ticket
tickets/                 one report per ticket: symptom, diagnosis, cause, fix, verification
docs/
  acl-concepts.md        rules, types, placement and wildcard maths
  security-policy.md     who may access what, and the test matrix
  methodology.md         step-by-step ACL troubleshooting order
  build-guide.md         how to rebuild the lab in Packet Tracer
  fault-injection.md     how to break the lab again to practise
  command-cheatsheet.md  ACL configuration and verification commands
screenshots/             Packet Tracer evidence
```

## Key lessons

- ACLs are read **top-down, and the first match wins**. Specific lines go above general ones.
- Every ACL ends with an invisible **`deny any`**. An ACL with only deny lines blocks everything.
- **Standard ACLs go near the destination, extended ACLs near the source.**
- Think about **direction from the router's point of view**: `in` means entering the router, `out` means leaving it.
- **Wildcard = 255.255.255.255 − subnet mask.** Writing the subnet mask by mistake silently matches the wrong hosts.
- Interfaces use `ip access-group`; VTY lines use **`access-class`**.
- `show access-lists` **match counters** prove which line a packet hit.

## What I learned

_To be written after building the lab myself: mistakes I made, what the counters showed me, and what I would do differently._

## Status

- [x] Design, policy, addressing and configurations
- [x] Ticket reports and methodology
- [ ] Built and verified in Packet Tracer
- [ ] Screenshots added

## Tools

Cisco Packet Tracer · Cisco IOS (2911 router, 2960 switches) · Windows command prompt

---
Lab environment only. Passwords in the configs are placeholders for the lab.
