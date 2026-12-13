# End device settings (Desktop > IP Configuration, static)

| Device | IP address | Mask | Default gateway | Connected to |
|---|---|---|---|---|
| S1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | SW-SALES Fa0/1 |
| S2 | 192.168.10.50 | 255.255.255.0 | 192.168.10.1 | SW-SALES Fa0/2 |
| HR1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 | SW-OFFICE Fa0/1 (VLAN 20) |
| ADM | 192.168.99.10 | 255.255.255.0 | 192.168.99.1 | SW-OFFICE Fa0/2 (VLAN 99) |
| WEB | 10.0.0.80 | 255.255.255.0 | 10.0.0.1 | SW-SRV Fa0/1 |

On WEB (Services tab) turn **HTTP and HTTPS on**, so you can test "HTTPS allowed / HTTP denied" from the PC web browsers.
