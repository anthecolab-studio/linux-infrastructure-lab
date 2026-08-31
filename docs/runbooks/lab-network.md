# Lab network

Last verified: 2026-08-17

## Addressing

| Node | Name | Address | Method |
|---|---|---|---|
| 1 | Phanteks | 192.168.0.43 | DHCP reservation |
| 2 | SER9 | 192.168.0.42 | DHCP reservation, plus static in host config |
| 3 | SER3 | 192.168.0.41 | DHCP reservation |

- Subnet: 192.168.0.0/24
- Gateway: 192.168.0.1
- DNS: 1.1.1.1

## Why reservations rather than a static block

The router DHCP pool covers most of the subnet. Too many existing
devices hold addresses in the range to shrink it safely. Reservations
give the same result without renumbering the household network.

## SER9 has two sources of truth

The Proxmox installer writes a static address to
/etc/network/interfaces on vmbr0. The router also holds a reservation
for the same address. Both must be changed together. Verified on the
host with:

    ip addr show vmbr0
    ip route
    cat /etc/network/interfaces

## Router access

Admin URL: http://192.168.0.1
Model: BE9300 Tri-Band Wi-Fi 7 Router
