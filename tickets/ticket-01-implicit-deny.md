# Ticket 01 - Nobody can reach the servers after a "small" ACL change

| Field | Value |
|---|---|
| Reported by | Sales and HR users |
| Symptom | "The intranet is down for everyone" (requested change: block only S2) |
| Priority | High |
| Root cause | ACL 10 contains only `deny host 192.168.10.50`; the implicit `deny any` blocks everyone else |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\S1>  ping 10.0.0.80   -> Destination host unreachable
C:\HR1> ping 10.0.0.80   -> Destination host unreachable
```

Every user is blocked, not just S2. The fault is between all users and the servers, so I check the server-side interface.

## 2. Find which ACL is applied

```
R1# show ip interface g0/2
GigabitEthernet0/2 is up, line protocol is up
  Internet address is 10.0.0.1/24
  Outgoing access list is 10
  Inbound  access list is not set
```

## 3. Read the ACL and its counters

```
R1# show access-lists 10
Standard IP access list 10
    10 deny   192.168.10.50 (4 matches)
```

There's only one line. Every ACL ends with an invisible **`deny any`**, so all traffic that isn't from 192.168.10.50 also gets denied. It just doesn't show up as a line or a counter.

## 4. Fix

```
R1# configure terminal
R1(config)# access-list 10 permit any
R1(config)# end
```

New lines in a numbered ACL are added at the **end**, which is the right place here.

## 5. Verify

```
C:\S1>  ping 10.0.0.80   -> Reply from 10.0.0.80
C:\HR1> ping 10.0.0.80   -> Reply from 10.0.0.80
C:\S2>  ping 10.0.0.80   -> Destination host unreachable   (still blocked, as intended)

R1# show access-lists 10
Standard IP access list 10
    10 deny   192.168.10.50 (8 matches)
    20 permit any (8 matches)
```

## Lesson

An ACL made only of deny lines blocks **everything**. When the goal is "block X, allow the rest", the last line must be an explicit `permit any`.
