# ACL concepts, explained with this lab

An **access control list (ACL)** is an ordered list of permit/deny rules, called access control entries (ACEs), applied to an interface to filter traffic. Think of a bouncer reading a guest list from top to bottom.

## Golden rules

1. **Top-down, first match wins.** Once a line matches, the remaining lines are ignored.
2. **Implicit deny.** Every ACL ends with an invisible `deny any`. An ACL with only deny lines blocks everything.
3. **One ACL per interface, per direction, per protocol.** Applying a second one replaces the first (see ticket 04).
4. **Specific before general.** A broad permit above a specific deny makes the deny useless (see ticket 02).

## Types

| Type | Numbers | Matches | Placement | In this lab |
|---|---|---|---|---|
| Standard | 1–99, 1300–1999 | Source IP only | Near the **destination** | ACL 10 (block S2), ACL 5 (VTY) |
| Extended | 100–199, 2000–2699 | Protocol, source, destination, ports | Near the **source** | SALES-IN |
| Named | A name instead of a number | Standard or extended; lines editable by sequence number | Same as its type | SALES-IN |

**Why standard ACLs go near the destination:** they can't see where a packet is going. Near the source, they block the host from every network (ticket 04).

**Why extended ACLs go near the source:** they're precise, so unwanted traffic can be dropped before it crosses the network.

## Direction

Direction is judged from the **router's** point of view:

- `in`: the packet enters the router through that interface
- `out`: the packet leaves the router through that interface

In this lab, Sales traffic **enters** G0/1 (so SALES-IN is `in`), and traffic to the servers **leaves** G0/2 (so ACL 10 is `out`).

## Wildcard masks

`0` = must match, `1` = ignore. Quick maths: **wildcard = 255.255.255.255 − subnet mask**.

| Wildcard | Matches | Shortcut |
|---|---|---|
| 0.0.0.0 | One exact host | `host 10.0.0.80` |
| 0.0.0.255 | A /24 network | |
| 0.0.0.3 | A /30 network | |
| 0.0.255.255 | A /16 network (e.g. 172.16.0.0/16) | |
| 255.255.255.255 | Any address | `any` |

Common mistake (ticket 05): typing the subnet mask `255.255.255.0` as the wildcard. IOS stores it as `0.0.0.0 255.255.255.0`, which means "any address ending in .0".

## Reading an extended ACE

```
permit  tcp       192.168.10.0 0.0.0.255   host 10.0.0.80   eq 443
action  protocol  source + wildcard        destination      port
```

Port operators: `eq` (equal), `neq`, `lt`, `gt`, `range`. Protocol `ip` means all IP traffic.

## Where ACLs are applied

| Target | Command |
|---|---|
| Interface | `ip access-group <acl> in|out` |
| VTY lines (SSH/Telnet) | `access-class <acl> in` |
