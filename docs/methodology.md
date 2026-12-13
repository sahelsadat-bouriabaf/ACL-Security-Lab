# How I troubleshoot ACLs

| Step | Command | What I look for | Ticket |
|---|---|---|---|
| 1 | `ping` / browser from the affected host **and** an unaffected host | Who is affected: one host, one subnet, everyone? | all |
| 2 | `show ip interface <int>` | Which ACL is applied, and in which direction? | 03, 04 |
| 3 | `show access-lists` | Line order, and which lines have matches (0 = never hit) | 01, 02, 03 |
| 4 | Read each ACE | Wildcard correct? Protocol and port correct? | 05 |
| 5 | Check placement | Standard near destination? Extended near source? | 04 |
| 6 | `show running-config \| section line vty` | `access-class` on VTY, transport, login | 05 |

## Reading the symptoms

| Symptom | Most likely cause |
|---|---|
| Everyone is blocked after adding a deny | Missing `permit any`: implicit deny (01) |
| The blocked host still gets through | Permit line above the deny line (02) |
| Expected lines show 0 matches | Wrong direction or wrong interface (03) |
| Host blocked from more than it should be | Standard ACL placed near the source (04) |
| Allowed subnet is refused | Subnet mask used instead of wildcard (05) |
| An older ACL suddenly stops working | A new ACL replaced it on the same interface/direction |

## Good habits

- Test from **both** a host that should be blocked and one that should be allowed.
- `clear access-list counters` before a test makes the counters easy to read.
- Change ACLs on remote devices carefully: a wrong ACL on the management path can lock you out. Add the new line **before** removing the old one (ticket 05).
- Use `remark` lines to document why each rule exists.
