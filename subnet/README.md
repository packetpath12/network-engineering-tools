# Subnet / CIDR Calculator

Enter an IP and prefix length — get the network address, broadcast,
usable host range, host count, wildcard mask, and a binary breakdown, plus
CIDR-to-range tables and a same-subnet checker for two addresses, plus a VLSM splitter (carve one block into unequal subnets, biggest first, with waste shown per subnet) and an IPv6 mode (expanded/compressed forms, how many /64s fit in your prefix — 65,536 in a /48).

**Live version:**
[allaboutitinfrastructure.com/tools/subnet/](https://allaboutitinfrastructure.com/tools/subnet/)

**Run it:** open `index.html` in any browser. Single file, no dependencies,
works offline. Everything is computed locally — nothing leaves the page.

## How to use

1. Type an address like `10.20.30.40/22` (CIDR or dotted-mask notation both work).
2. Read the network/broadcast, first/last usable host, total and usable host counts.
3. Flip to the binary view to see exactly which bits are network vs host.
4. Use the same-subnet checker to test whether two addresses share a subnet.
5. Use the VLSM split tab to carve e.g. 192.168.5.0/24 into LAN A 100 hosts, LAN B 50, LAN C 25 and a /30 WAN link — biggest first, waste shown per subnet.
6. Use the IPv6 tab to expand a prefix like 2001:db8:abcd::/48 and see it holds 65,536 /64 subnets.
