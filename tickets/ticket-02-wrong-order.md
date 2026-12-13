# Ticket 02 - The blocked PC can still reach the servers

| Field | Value |
|---|---|
| Reported by | Security officer |
| Symptom | "S2 (192.168.10.50) was supposed to be blocked, but it still opens the intranet" |
| Priority | High (policy not enforced) |
| Root cause | `permit any` is above `deny host 192.168.10.50` |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\S2> ping 10.0.0.80
Reply from 10.0.0.80: bytes=32 time=1ms TTL=127
```

## 2. Check the ACL order and counters

```
R1# show access-lists 10
Standard IP access list 10
    10 permit any (12 matches)
    20 deny   192.168.10.50
```

ACLs are processed **top-down, and the first match wins**. S2's packets match line 10 (`permit any`) and are allowed. Line 20 is never reached, which its **zero match counter** shows.

## 3. Fix using sequence numbers

There's no need to delete and retype the whole ACL. I insert the deny line above the permit, using a lower sequence number, and remove the old misplaced line:

```
R1# configure terminal
R1(config)# ip access-list standard 10
R1(config-std-nacl)# 5 deny host 192.168.10.50
R1(config-std-nacl)# no 20
R1(config-std-nacl)# end
```

## 4. Verify

```
R1# show access-lists 10
Standard IP access list 10
    5 deny   192.168.10.50 (4 matches)
    10 permit any (16 matches)

C:\S2> ping 10.0.0.80  -> Destination host unreachable
C:\S1> ping 10.0.0.80  -> Reply from 10.0.0.80
```

If many lines need inserting later, `ip access-list resequence 10 10 10` renumbers the list as 10, 20, 30… to leave gaps.

## Lesson

Specific lines first, general lines last. A line with **0 matches** under a broader permit is a classic sign that it's "shadowed" by an earlier line.
