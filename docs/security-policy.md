# Security policy and test matrix

## Policy

| # | Source | Destination | Allowed | Enforced by |
|---|---|---|---|---|
| 1 | S2 192.168.10.50 | Server LAN 10.0.0.0/24 | Nothing | ACL 10, G0/2 out |
| 2 | Sales 192.168.10.0/24 | WEB 10.0.0.80 | HTTPS (TCP 443) only | SALES-IN line 10/20, G0/1 in |
| 3 | Sales 192.168.10.0/24 | Any other destination | Everything | SALES-IN line 30 |
| 4 | HR 192.168.20.0/24 | Anywhere | Everything | no ACL |
| 5 | Admin 192.168.99.0/24 | R1 VTY (SSH) | SSH | ACL 5, access-class |
| 6 | Any other subnet | R1 VTY (SSH) | Nothing | ACL 5 implicit deny |

S2 is in Sales, so both rules apply to it: SALES-IN line 10 permits S2's HTTPS packets as they enter G0/1, then ACL 10 drops them as they leave G0/2. Two ACLs on different interfaces work together.

## Test matrix (expected results with R1-working.txt)

| # | From | Test | Expected | Matching line |
|---|---|---|---|---|
| 1 | S1 | browser `https://10.0.0.80` | Opens | SALES-IN 10, ACL 10 line 20 |
| 2 | S1 | browser `http://10.0.0.80` | Fails | SALES-IN 20 |
| 3 | S1 | `ping 10.0.0.80` | Unreachable | SALES-IN 20 |
| 4 | S1 | `ping 192.168.20.10` (HR1) | Reply | SALES-IN 30 |
| 5 | S2 | browser `https://10.0.0.80` | Fails | ACL 10 line 10 |
| 6 | S2 | `ping 192.168.20.10` (HR1) | Reply | SALES-IN 30 |
| 7 | HR1 | `ping 10.0.0.80` and `http://10.0.0.80` | Work | ACL 10 line 20 |
| 8 | ADM | `ssh -l admin 10.0.0.1` | Password prompt | ACL 5 line 10 |
| 9 | S1 | `ssh -l admin 10.0.0.1` | Connection refused | ACL 5 implicit deny |

After the tests, `show access-lists` should show matches on every line used above.
