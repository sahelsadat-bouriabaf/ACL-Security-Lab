# ACL command cheat sheet (Cisco IOS)

## Standard ACL (numbered)

| Command | Purpose |
|---|---|
| `access-list 10 deny host 192.168.10.50` | Deny one host |
| `access-list 10 permit 192.168.99.0 0.0.0.255` | Permit a /24 |
| `access-list 10 permit any` | Permit everything else |
| `access-list 10 remark <text>` | Document the ACL |
| `no access-list 10` | Delete the whole ACL |

## Extended ACL (named)

| Command | Purpose |
|---|---|
| `ip access-list extended SALES-IN` | Create/enter a named extended ACL |
| `10 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.80 eq 443` | Permit HTTPS from a subnet to a host |
| `20 deny ip 192.168.10.0 0.0.0.255 host 10.0.0.80` | Deny all other IP traffic to that host |
| `30 permit ip any any` | Permit everything else |
| `no 20` | Delete line 20 |
| `15 deny icmp any host 10.0.0.80` | Insert a line between 10 and 20 |

## Edit a numbered ACL by sequence

| Command | Purpose |
|---|---|
| `ip access-list standard 10` | Enter numbered ACL 10 in named mode |
| `5 deny host 192.168.10.50` | Insert at sequence 5 |
| `ip access-list resequence 10 10 10` | Renumber lines 10, 20, 30… |

## Apply

| Command | Where |
|---|---|
| `ip access-group 10 out` | Interface, outbound |
| `ip access-group SALES-IN in` | Interface, inbound |
| `access-class 5 in` | `line vty 0 15` |

## Verify

| Command | Shows |
|---|---|
| `show access-lists` | All ACLs, lines, match counters |
| `show access-lists SALES-IN` | One ACL |
| `show ip interface g0/1` | Inbound/outbound ACL on an interface |
| `show running-config \| section access-list` | Numbered ACL lines |
| `show running-config \| section line vty` | VTY access-class |
| `clear access-list counters` | Reset match counters |

## Common ports

| Service | Protocol / port |
|---|---|
| HTTP | TCP 80 (`www`) |
| HTTPS | TCP 443 |
| SSH | TCP 22 |
| Telnet | TCP 23 |
| DNS | UDP/TCP 53 |
| DHCP | UDP 67/68 |
| SMTP | TCP 25 |
