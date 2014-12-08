# VPN
*08.12.14*

---

## Test
1. `sho ip route`
2. `sho ip int bri`
3. Yes
4. `sho run int f0/0`
5. `write` or `copy run start`
6. `sho conf | sec interface FastEthernet 0/0`
7. SYN, ACK
8. Nagle's algorithm
9. AD
10. `0.0.0.0/0` or `0.0.0.0 0.0.0.0`
11. split horizon
12. 30 sec

---

## Types
* IPIP
* GRE
* PPTP
* PPPoE
* L2TP
* IPSec

---

## IPIP
    (config)# int tunnel 1
    (config-if)# tunnel source <ip>
    (config-if)# tunnel destination <ip>
    (config-if)# tunnel mode ipip
## GRE
    -/-
    (config-if)# tunnel mode gre ip