# Ticket 04 - The untrusted PC is cut off from everything

| Field | Value |
|---|---|
| Reported by | User of S2 |
| Symptom | "I can't reach anything, not even HR or my own gateway" (policy: block only the servers) |
| Priority | Medium |
| Root cause | Standard ACL 10 applied near the source (G0/1 in) instead of near the destination |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\S2> ping 10.0.0.80       -> Destination host unreachable   (expected)
C:\S2> ping 192.168.20.10   -> Destination host unreachable   (NOT expected)
C:\S2> ping 192.168.10.1    -> Request timed out               (NOT expected)
```

## 2. Find the ACL

```
R1# show ip interface g0/1
  Outgoing access list is not set
  Inbound  access list is 10

R1# show access-lists 10
Standard IP access list 10
    10 deny   192.168.10.50 (12 matches)
    20 permit any (9 matches)
```

ACL 10 is a **standard** ACL, so it matches **only the source address**. Placed inbound on G0/1, it denies every packet from S2 as soon as it enters the router, whatever the destination. That includes HR and the router itself, because an inbound ACL also filters traffic addressed to the router.

There's a second problem: only **one ACL per interface per direction** is allowed, so applying ACL 10 here replaced SALES-IN, and the Sales HTTPS-only policy is gone too.

## 3. Fix: move it next to the destination

```
R1# configure terminal
R1(config)# interface g0/1
R1(config-if)# no ip access-group 10 in
R1(config-if)# ip access-group SALES-IN in
R1(config-if)# interface g0/2
R1(config-if)# ip access-group 10 out
R1(config-if)# end
```

## 4. Verify

```
C:\S2> ping 10.0.0.80       -> Destination host unreachable   (blocked, as intended)
C:\S2> ping 192.168.20.10   -> Reply                          (allowed again)

R1# show ip interface g0/1  -> Inbound access list is SALES-IN
R1# show ip interface g0/2  -> Outgoing access list is 10
```

## Lesson

**Standard ACLs near the destination, extended ACLs near the source.** A standard ACL near the source blocks the host from every network, because it can't look at the destination.
