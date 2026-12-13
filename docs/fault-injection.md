# Fault injection: break the lab to practise

Start from the working lab (`configs/R1-working.txt`) each time. Apply **one** file to R1, run the tests in `security-policy.md`, and solve it without reading the ticket.

| Ticket | Apply this file | Expected symptom |
|---|---|---|
| 01 | `configs/broken/ticket-01-R1-no-permit.txt` | Nobody reaches the server LAN |
| 02 | `configs/broken/ticket-02-R1-wrong-order.txt` | S2 still reaches WEB |
| 03 | `configs/broken/ticket-03-R1-wrong-direction.txt` | S1 can ping WEB and open HTTP |
| 04 | `configs/broken/ticket-04-R1-near-source.txt` | S2 cut off from everything; Sales HTTPS-only rule gone |
| 05 | `configs/broken/ticket-05-R1-mask-not-wildcard.txt` | ADM SSH refused |

## Extra challenges (write your own ticket report)

- HR should reach WEB on HTTP and HTTPS only. Write an extended named ACL `HR-IN` and decide where to apply it.
- Block S1 from pinging the router's own interfaces, but allow S1 to ping anything else.
- Apply SALES-IN to G0/2 out instead. Does the policy still work? What changes for HR?
- Write ACL 5 with a single `deny` line for one admin PC. What happens to SSH from every other admin PC?

Save your answers as `tickets/ticket-06-<name>.md` in the same format.
