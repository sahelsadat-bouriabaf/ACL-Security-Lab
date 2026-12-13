# Build guide (Cisco Packet Tracer)

Estimated time: 60 minutes.

## 1. Place the devices

| Device | Packet Tracer model |
|---|---|
| R1 | 2911 router |
| SW-SALES, SW-OFFICE, SW-SRV | 2960 switch |
| S1, S2, HR1, ADM | PC-PT |
| WEB | Server-PT |

## 2. Cable them (copper straight-through)

| From | To |
|---|---|
| R1 G0/1 | SW-SALES G0/1 |
| R1 G0/0 | SW-OFFICE G0/1 (trunk) |
| R1 G0/2 | SW-SRV G0/1 |
| S1, S2 | SW-SALES Fa0/1, Fa0/2 |
| HR1, ADM | SW-OFFICE Fa0/1, Fa0/2 |
| WEB | SW-SRV Fa0/1 |

## 3. Configure

1. SW-OFFICE: paste `configs/switches.txt`.
2. R1: paste `configs/R1-working.txt`. If Packet Tracer asks for the RSA key size, enter `2048`.
3. End devices: `configs/end-devices.md`. On WEB, turn HTTP and HTTPS on.

## 4. Test

Run the 9 tests in [security-policy.md](security-policy.md). Then take these screenshots:

| Screenshot | What it shows |
|---|---|
| `01-s1-https-ok.png` | S1 browser opens https://10.0.0.80 |
| `02-s1-ping-denied.png` | S1 ping to WEB fails |
| `03-s2-blocked.png` | S2 cannot reach WEB |
| `04-hr-full-access.png` | HR1 reaches WEB |
| `05-adm-ssh-ok.png` | ADM logs in with SSH |
| `06-s1-ssh-refused.png` | S1 SSH refused |
| `07-show-access-lists.png` | All ACLs with match counters |
| `08-show-ip-interface.png` | ACL placement and direction on G0/1 and G0/2 |

Save them in `/screenshots`.

## 5. Then break it

Follow [fault-injection.md](fault-injection.md) and solve each ticket before reading its report.
