# BGP Lab 03: eBGP Multihop and Route Aggregation

**LinkedIn post:** What Actually Happens on the Wire During eBGP Multihop
**ENCOR domain:** 3.0 Infrastructure
**Topics:** eBGP, ebgp-multihop, aggregate-address summary-only, Null0 discard route, static routing
**Environment:** EVE-NG on Proxmox, Cisco IOL

## Objectives

1. Peer two eBGP routers that have a non-BGP router between them, using `ebgp-multihop`.
2. Watch the session form in Wireshark and confirm the TTL on the BGP packets.
3. Advertise three /24s as one /22 with `aggregate-address ... summary-only` and see the Null0 route it creates.
4. Show that a route in R3's BGP table is not usable until the transit router also has a path to it, then fix it.

## Findings

> - Before R3 had a neighbor statement for R1, R1's TCP SYN to port 179 was answered with RST, ACK. The IP path worked fine, but BGP needs both ends configured before the session can form.
> - With `ebgp-multihop 255` on both routers, the session came up across R2, and R3's BGP packets carry TTL 255.
> - `summary-only` left the three /24s suppressed (`s>`) on R1 and advertised only 10.10.0.0/22. R1 also installed a Null0 route for the aggregate.
> - R3 had the /22 in its BGP table but could not ping 10.10.1.1. R2 had no route to it and returned unreachable. A static route on R2 fixed it.

## Topology

![ Topology ](screenshots/19-toplogy.png)

R1 (AS 65001) and R3 (AS 65004) are separated by R2, which runs no BGP and has no AS of its own.

## Addressing

| Router | AS | Interface | Address |
|--------|-------|-----------|---------|
| R1 | 65001 | link to R2 | 192.168.12.4/24 |
| R1 | 65001 | loopbacks | 10.10.1.1/24, 10.10.2.1/24, 10.10.3.1/24 |
| R2 | none | e0/1 (to R1) | 192.168.12.2/24 |
| R2 | none | e0/2 (to R3) | 192.168.21.3/24 |
| R3 | 65004 | link to R2 | 192.168.21.5/24 |

R1's router ID is 10.10.3.1 (highest loopback). R3 has no loopback, so its router ID is 192.168.21.5.

## Design plan

| Item | Choice |
|------|--------|
| eBGP peering | R1 to R3 over their physical addresses, `ebgp-multihop 255` on both sides |
| R2 | No BGP. Connected routes only until the final fix |
| Session reachability | Each edge router has a static route to the other's subnet via R2 |
| Advertised prefixes | 10.10.1.0/24, 10.10.2.0/24, 10.10.3.0/24 summarized as 10.10.0.0/22 with `summary-only` |
| Transit path for traffic | Static route on R2: 10.10.0.0/22 via 192.168.12.4 |

## Config highlights

*Full configs are in [`configs/`](configs/).*

### R1

![R1 BGP config](screenshots/04-r1-bgp-config.png)

```
router bgp 65001
 bgp log-neighbor-changes
 network 10.10.1.0 mask 255.255.255.0
 network 10.10.2.0 mask 255.255.255.0
 network 10.10.3.0 mask 255.255.255.0
 aggregate-address 10.10.0.0 255.255.252.0 summary-only
 neighbor 192.168.21.5 remote-as 65004
 neighbor 192.168.21.5 ebgp-multihop 255
```

### R3

![R3 BGP config](screenshots/05-r3-bgp-config.png)

```
router bgp 65004
 bgp log-neighbor-changes
 neighbor 192.168.12.4 remote-as 65001
 neighbor 192.168.12.4 ebgp-multihop 255
```

### R2 (the fix)

```
ip route 10.10.0.0 255.255.252.0 192.168.12.4
```

- eBGP packets default to TTL 1, so a neighbor that is more than one hop away needs `ebgp-multihop`. R2 is the extra hop here.
- R3 is configured as a plain eBGP neighbor of R1. It advertises nothing, so R1 receives 0 prefixes from it.

## Verification

### 1. R3 refuses the connection before it is configured

![SYN and RST](screenshots/02-r3-refuses-syn.png)

R1 (192.168.12.4) sends a SYN to 192.168.21.5 on port 179. R3 has no neighbor statement for R1, so it answers RST, ACK.

![R1 neighbor idle](screenshots/03-r1-neighbor-idle.png)

R1's view of the neighbor: Idle, 0 connections established, no active TCP connection.

### 2. Multihop configured on both sides

See the R1 and R3 configs above. Each side has `ebgp-multihop 255` on its neighbor.

### 3. The session comes up

![Handshake capture](screenshots/06-handshake-capture.png)

R1's connection attempt at 71.89s is refused with RST, ACK. At 79.54s R3 opens its own connection to port 179 and the exchange completes: SYN, SYN-ACK, ACK, then OPEN in both directions, KEEPALIVEs, and UPDATE messages.

![TTL 255](screenshots/07-ttl-255.png)

The IP header on a BGP packet from R3 shows Time to Live: 255, which is what `ebgp-multihop 255` sets on outgoing packets.

![R1 summary](screenshots/08-r1-bgp-summary.png)
![R3 summary](screenshots/09-r3-bgp-summary.png)

Both sides show the neighbor Established. R1 received 0 prefixes from R3, and R3 received 1 prefix from R1.

### 4. Aggregation on R1

![R1 BGP table](screenshots/10-r1-bgp-table-suppressed.png)

`*>` marks the /22 as valid and best, and it is the only prefix advertised. The three /24s are `s>`: suppressed, so they stay in R1's table but are not sent to R3.

![R1 Null0 route](screenshots/11-r1-null0-route.png)

R1 installs the aggregate as a locally generated route pointing to Null0. Traffic to addresses inside the /22 that no specific route covers is dropped there.

### 5. R3 receives the /22

![R3 next hop resolution](screenshots/12-r3-next-hop-resolution.png)

R3's route to 10.10.0.0/22 is learned over eBGP with next hop 192.168.12.4. Multihop does not change the next hop, so it is R1's own address. R3 can resolve it only because it has a static route to 192.168.12.0/24 via R2 (192.168.21.3).

### 6. The failure: the route is in the table but the ping fails

![R3 table and failed ping](screenshots/13-r3-has-route-ping-fails.png)

R3's BGP table has the /22, but `ping 10.10.1.1` returns `U.U.U` and the traceroute ends with `!H` at 192.168.21.3 (R2).

![R2 no route](screenshots/14-r2-no-route.png)

R2 has no route to the 10.10 networks. BGP never told it about them because R2 does not run BGP.

### 7. The fix

![R2 static route](screenshots/15-r2-static-route.png)

After adding the static route on R2, the routing table shows 10.10.0.0/22 via 192.168.12.4.

![Ping success](screenshots/16-r3-ping-success.png)

The ping from R3 to 10.10.1.1 succeeds, and the traceroute goes through R2 (192.168.21.3) to R1 (192.168.12.4).

## What broke

R3 had the 10.10.0.0/22 route in its BGP table, but pings to 10.10.1.1 failed. The route had been advertised, and the session was healthy, but R2 sits in the forwarding path and had no route to the destination, so it returned unreachable. The BGP session only needed R1 and R3 to reach each other. Moving traffic needs every router in the middle to have a path as well. Fix: a static route on R2.

## Design decisions

- **Why does the session need a route to the neighbor's address?**
  BGP runs over TCP, so each edge router needs a route to the other's address. R3 has a static route for the R1 subnet via R2, and R1 has the equivalent toward R3.

- **Why `summary-only`?**
  Without it, R1 would advertise the /22 and the three /24s. With it, R3 gets one route, and R1 holds the specifics as suppressed. The aggregate's Null0 route also stops R1 from sending unmatched traffic in the /22 back out.

- **Why a static route on R2 instead of an IGP?**
  R2 is meant to be a plain IP router with no BGP, and a static route keeps it that way. A real network would use an IGP so R2 reacts to link failures and learns new prefixes on its own.

- **Is 255 the right multihop value?**
  Only one router sits between R1 and R3, so a value of 2 would be enough. 255 is the maximum and works, but it lets the neighbor be up to 255 hops away.

## Files

| Folder | Contents |
|--------|----------|
| `configs/` | Final running configs, `R1.cfg` to `R3.cfg` |
| `screenshots/` | Topology, Wireshark captures, and `show` output |
