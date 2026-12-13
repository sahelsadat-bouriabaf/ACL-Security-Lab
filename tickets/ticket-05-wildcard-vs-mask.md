# Ticket 05 - Network admins can't SSH into the router

| Field | Value |
|---|---|
| Reported by | IT admin (ADM, 192.168.99.10) |
| Symptom | "SSH to 10.0.0.1 is refused from the admin VLAN" |
| Priority | High (no remote management) |
| Root cause | ACL 5 written with a subnet mask (255.255.255.0) instead of a wildcard mask (0.0.0.255) |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\ADM> ssh -l admin 10.0.0.1
% Connection refused by remote host
```

```
C:\ADM> ping 10.0.0.1  -> Reply from 10.0.0.1
```

The network path works, so the refusal comes from the router's **VTY access control**.

## 2. Check the VTY configuration

```
R1# show running-config | section line vty
line vty 0 4
 access-class 5 in
 login local
 transport input ssh
line vty 5 15
 access-class 5 in
 login local
 transport input ssh
```

## 3. Read ACL 5 as the router stores it

```
R1# show access-lists 5
Standard IP access list 5
    10 permit 0.0.0.0, wildcard bits 255.255.255.0
```

The line was typed as `access-list 5 permit 192.168.99.0 255.255.255.0`, with a **subnet mask**. In a wildcard, `255` means "ignore", so the router ignored the first three octets and stored the address as 0.0.0.0. The rule now means "any address whose **last octet is 0**". ADM (192.168.99.10) doesn't match, and the implicit deny refuses it.

## 4. Fix

Add the correct line first and then remove the wrong one, so management access is never left open:

```
R1# configure terminal
R1(config)# ip access-list standard 5
R1(config-std-nacl)# 20 permit 192.168.99.0 0.0.0.255
R1(config-std-nacl)# no 10
R1(config-std-nacl)# end
```

## 5. Verify

```
R1# show access-lists 5
Standard IP access list 5
    20 permit 192.168.99.0, wildcard bits 0.0.0.255 (2 matches)

C:\ADM> ssh -l admin 10.0.0.1  -> Password:  (login works)
C:\S1>  ssh -l admin 10.0.0.1  -> % Connection refused   (still blocked, as intended)
```

## Lesson

**Wildcard = 255.255.255.255 − subnet mask.** For a /24 the wildcard is `0.0.0.255`, not `255.255.255.0`. Always read the ACL back with `show access-lists`: the way IOS rewrites the address reveals the mistake.
