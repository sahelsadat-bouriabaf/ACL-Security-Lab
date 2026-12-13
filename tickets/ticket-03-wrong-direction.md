# Ticket 03 - Sales can still ping the web server

| Field | Value |
|---|---|
| Reported by | Security audit |
| Symptom | "Policy says Sales may use only HTTPS to WEB, but ping and HTTP work" |
| Priority | Medium |
| Root cause | ACL SALES-IN applied **outbound** on G0/1 instead of **inbound** |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\S1> ping 10.0.0.80
Reply from 10.0.0.80: bytes=32 time=1ms TTL=127
```

ICMP should be denied by line 20 of SALES-IN.

## 2. Check the counters

```
R1# show access-lists SALES-IN
Extended IP access list SALES-IN
    10 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.80 eq 443
    20 deny ip 192.168.10.0 0.0.0.255 host 10.0.0.80
    30 permit ip any any (8 matches)
```

Lines 10 and 20 have **no matches**, and only line 30 is being hit. The ACL is seeing traffic, but not traffic **from** Sales.

## 3. Check where and in which direction it's applied

```
R1# show ip interface g0/1
  Outgoing access list is SALES-IN
  Inbound  access list is not set
```

Applied **out** on G0/1, the ACL only sees packets **leaving** the router towards Sales, such as the replies from 10.0.0.80. Their source is 10.0.0.80, not 192.168.10.0/24, so they skip lines 10 and 20 and match line 30. Requests from Sales enter G0/1 and are never checked.

## 4. Fix

```
R1# configure terminal
R1(config)# interface g0/1
R1(config-if)# no ip access-group SALES-IN out
R1(config-if)# ip access-group SALES-IN in
R1(config-if)# end
```

## 5. Verify

```
C:\S1> ping 10.0.0.80                 -> Destination host unreachable (line 20)
S1 web browser https://10.0.0.80      -> page opens (line 10)
S1 web browser http://10.0.0.80       -> fails (line 20)

R1# show access-lists SALES-IN
    10 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.80 eq 443 (6 matches)
    20 deny ip 192.168.10.0 0.0.0.255 host 10.0.0.80 (8 matches)
    30 permit ip any any
```

## Lesson

Direction is judged **from the router's point of view**: `in` = entering the router through that interface, `out` = leaving through it. If the expected lines show 0 matches, check the direction with `show ip interface`.
