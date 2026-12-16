# BGP Lab 04: Dual-Homed Edge, the Transit Leak, and Routing Policy

**LinkedIn post:** BGP Lab 4: Two ISPs, One Network, and the Transit Leak I Almost Missed
**ENCOR domain:** 3.0 Infrastructure
**Topics:** eBGP, iBGP, Local Preference, AS-path prepending, AS-path access-lists, prefix-lists (ge/le), route-maps, transit leak prevention
**Environment:** EVE-NG on Proxmox, Cisco IOL

## Objectives

1. Dual-home one network (AS 65001) to two ISPs (AS 65002 and AS 65004) that both reach the same destination network (AS 65003).
2. Control which ISP outbound traffic uses with Local Preference and confirm every internal router follows it.
3. Detect that the edge router is leaking routes between the two ISPs, and stop it.
4. Influence which ISP inbound traffic uses with AS-path prepending.
5. Filter incoming routes by prefix length with a ge/le prefix-list.

## Findings

> - With no policy, R3 had two equal paths to every INET prefix and chose between them on tiebreakers, not on any decision of mine.
> - Local Preference 200 on routes from ISP2 made ISP2 the preferred exit. R1 and R2 received the same LocPrf 200 over iBGP, and a traceroute from R1 went out through ISP2.
> - R3 was re-advertising INET's routes, learned from one ISP, to the other ISP. That makes AS 65001 an unintentional transit network, and BGP does not prevent it by default.
> - An outbound AS-path filter that permits only locally originated routes (`^$`) stopped the leak.
> - Prepending my AS three extra times toward ISP1 made INET prefer ISP2 for traffic coming back to me.
> - A ge/le prefix-list permitted INET's /16 and denied its more specific /24s.

## Topology

![Topology](screenshots/02-top.png)

AS 65001 (R1, R2, R3) connects through R3 to ISP1 (AS 65002) and ISP2 (AS 65004). Both ISPs also connect to INET (AS 65003), which is the destination network.

## Addressing

| Router | AS | Router ID | Role |
|--------|--------|-----------|------|
| R1 | 65001 | 1.1.1.1 | internal, originates 10.10.1.0/24 |
| R2 | 65001 | 2.2.2.2 | internal |
| R3 | 65001 | 3.3.3.3 | edge router, peers with both ISPs |
| ISP1 | 65002 | 4.4.4.4 | upstream A |
| ISP2 | 65004 | 6.6.6.6 | upstream B |
| INET | 65003 | 5.5.5.5 | destination network |

| Link | Subnet | Addresses |
|------|--------|-----------|
| R1 to R2 | 10.1.1.0/24 | R1 .1, R2 .2 |
| R2 to R3 | 10.1.2.0/24 | R2 .2, R3 .1 |
| R3 to ISP1 | 198.51.100.0/30 | R3 .1, ISP1 .2 |
| R3 to ISP2 | 198.51.100.4/30 | R3 .5, ISP2 .6 |
| ISP1 to INET | 203.0.113.0/30 | ISP1 .1, INET .2 |
| ISP2 to INET | 203.0.113.4/30 | INET .5, ISP2 .6 |

| Prefix | Originated by | Where it lives |
|--------|---------------|----------------|
| 10.10.1.0/24 | R1 (AS 65001) | R1 Loopback10 |
| 172.16.0.0/16 | INET (AS 65003) | static route to Null0 |
| 172.16.10.0/24 | INET | Loopback10 |
| 172.16.20.0/24 | INET | Loopback20 |

## Design plan

| Item | Choice |
|------|--------|
| IGP | OSPF process 1, area 0, on R1, R2, and R3 internal links and loopbacks |
| iBGP | Full mesh between R1, R2, and R3, loopback to loopback with `update-source Loopback0` |
| Next hop | `next-hop-self` on R3 toward R1 and R2, so internal routers never need the ISP link subnets |
| eBGP | R3 to ISP1 (198.51.100.2) and R3 to ISP2 (198.51.100.6), ISPs to INET |
| Outbound preference | Local Preference 200 on routes from ISP2, so ISP2 is the primary exit |
| Leak prevention | Outbound AS-path access-list `permit ^$` on both ISP sessions |
| Inbound influence | AS-path prepend x3 on routes advertised to ISP1, so ISP1 is the backup path |
| Incoming filtering | Prefix-list `permit 172.16.0.0/16 ge 16 le 22` applied inbound on both ISP sessions |

## Config highlights

*Full configs are in [`configs/`](configs/).*

### R3 (final)

![R3 BGP config](screenshots/01-bgp-R3.png)

```
ip prefix-list RANGE-FILTER seq 5 permit 172.16.0.0/16 ge 16 le 22
!
ip as-path access-list 1 permit ^$
!
route-map ISP1-IN permit 10
 match ip address prefix-list RANGE-FILTER
!
route-map ISP2-IN permit 10
 match ip address prefix-list RANGE-FILTER
 set local-preference 200
!
route-map ISP1-OUT permit 10
 match as-path 1
 set as-path prepend 65001 65001 65001
!
route-map ISP2-OUT permit 10
 match as-path 1
!
router bgp 65001
 bgp router-id 3.3.3.3
 bgp log-neighbor-changes
 neighbor 1.1.1.1 remote-as 65001
 neighbor 1.1.1.1 update-source Loopback0
 neighbor 1.1.1.1 next-hop-self
 neighbor 2.2.2.2 remote-as 65001
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 2.2.2.2 next-hop-self
 neighbor 198.51.100.2 remote-as 65002
 neighbor 198.51.100.2 route-map ISP1-IN in
 neighbor 198.51.100.2 route-map ISP1-OUT out
 neighbor 198.51.100.6 remote-as 65004
 neighbor 198.51.100.6 route-map ISP2-IN in
 neighbor 198.51.100.6 route-map ISP2-OUT out
```

### Baseline (the other routers)

```
! R1
router ospf 1
 network 1.1.1.1 0.0.0.0 area 0
 network 10.1.1.0 0.0.0.255 area 0
router bgp 65001
 bgp router-id 1.1.1.1
 network 10.10.1.0 mask 255.255.255.0
 neighbor 2.2.2.2 remote-as 65001
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 3.3.3.3 remote-as 65001
 neighbor 3.3.3.3 update-source Loopback0

! R2 (same pattern: OSPF on 2.2.2.2, 10.1.1.0/24, 10.1.2.0/24; iBGP to 1.1.1.1 and 3.3.3.3)

! ISP1 (ISP2 is the same with AS 65004, neighbors 198.51.100.5 and 203.0.113.5)
router bgp 65002
 bgp router-id 4.4.4.4
 neighbor 198.51.100.1 remote-as 65001
 neighbor 203.0.113.2 remote-as 65003

! INET
ip route 172.16.0.0 255.255.0.0 Null0
router bgp 65003
 bgp router-id 5.5.5.5
 network 172.16.0.0 mask 255.255.0.0
 network 172.16.10.0 mask 255.255.255.0
 network 172.16.20.0 mask 255.255.255.0
 neighbor 203.0.113.1 remote-as 65002
 neighbor 203.0.113.6 remote-as 65004
```

## Verification

### 1. Baseline: two equal paths

On R3: `show ip bgp`

![R3 baseline table](screenshots/03-sh-bgp-r3.png)

Each INET prefix has two paths: through ISP1 (AS path 65002 65003, next hop 198.51.100.2) and through ISP2 (65004 65003, next hop 198.51.100.6). Both have LocPrf 100, weight 0, and the same AS-path length, so R3 picks between them on a tiebreaker instead of on policy.

### 2. Local Preference

On R3:

```
route-map RM-SET-LOCALPREF permit 10
 set local-preference 200
router bgp 65001
 address-family ipv4
  neighbor 198.51.100.6 route-map RM-SET-LOCALPREF in
end
clear ip bgp 198.51.100.6 soft in
```

Then `clear ip bgp 198.51.100.6 soft in`, and `show ip bgp` on R3:

![LocPref on R3](screenshots/04-sh-bgp-r3-localpref.png)

The ISP2 paths now show LocPrf 200 and are marked best (`>`). The ISP1 paths stay at 100.

On R1: `show ip bgp`

![LocPref on R1](screenshots/05-sh-ip-bgp-R1.png)

R1 shows the same 172.16.x.x routes with LocPrf 200, AS path 65004 65003, and next hop 3.3.3.3. LocPref travels in iBGP, so setting it once on R3 applies to the whole AS. The next hop is R3's loopback because of `next-hop-self`.

On R1: `traceroute 172.20.1.1 source loopback 0`

![Traceroute via ISP2](screenshots/06-R1-traceroute.png)

Traffic goes R2, R3, then 198.51.100.6 (ISP2), then on to 172.16.10.1. It uses ISP2, as the policy says.

### 3. The transit leak (before)

On R3: `show ip bgp neighbors 198.51.100.2 advertised-routes`

![R3 advertising to ISP1](screenshots/07-sh-ip-bgp-leak.png)

R3 is advertising to ISP1 more than my own loopbacks (1.1.1.1/32, 2.2.2.2/32, 3.3.3.3/32). It is also sending routes it learned from ISP2 (AS 65004): 5.5.5.5/32, 6.6.6.6/32, and INET's 172.20.1.0/24, 172.20.2.0/25, and 172.20.3.0/26.

On ISP1: `show ip bgp 5.5.5.5`

![ISP1 sees the leaked path](screenshots/07-leak-before-isp1.png)

ISP1 has two paths to 5.5.5.5/32. The best is the direct one from INET (AS path 65003). The other has AS path 65001 65004 65003, so ISP1 could reach INET through my network and ISP2. That path should not exist.

### 4. The fix: outbound AS-path filter

On R3:

```
ip as-path access-list 1 permit ^$
route-map ISP1-OUT permit 10
 match as-path 1
route-map ISP2-OUT permit 10
 match as-path 1
router bgp 65001
 neighbor 198.51.100.2 route-map ISP1-OUT out
 neighbor 198.51.100.6 route-map ISP2-OUT out
```

![Fix config](screenshots/08-leak-fix-config.png)

Then `clear ip bgp 198.51.100.2 soft out` and `clear ip bgp 198.51.100.6 soft out`.

On R3: `show ip bgp neighbors 198.51.100.2 advertised-routes`

![R3 advertising after fix](screenshots/09-leak-after-r3-advertised.png)

R3 now advertises only 10.10.1.0/24, the one prefix that starts in AS 65001. `^$` matches an empty AS path, which belongs only to routes my AS originates.

On ISP1: `show ip bgp 172.16.0.0`

![ISP1 after fix](screenshots/10-leak-after-isp1.png)

The leaked path is gone and ISP1 has only the direct path from INET.

### 5. AS-path prepending

On R3, add to the ISP1 outbound route-map:

```
route-map ISP1-OUT permit 10
 set as-path prepend 65001 65001 65001
```

Then `clear ip bgp 198.51.100.2 soft out`, and on INET: `show ip bgp 10.10.1.0`

![Prepending seen from INET](screenshots/11-prepend-inet.png)

INET has two paths to 10.10.1.0/24. Through ISP2 the AS path is 65004 65001. Through ISP1 it is 65002 65001 65001 65001 65001, which is longer, so INET prefers ISP2 for traffic coming back to me.

### 6. Range-based prefix filtering (ge/le)

On R3:

```
ip prefix-list RANGE-FILTER seq 5 permit 172.16.0.0/16 ge 16 le 22
route-map ISP1-IN permit 10
 match ip address prefix-list RANGE-FILTER
route-map ISP2-IN permit 10
 match ip address prefix-list RANGE-FILTER
router bgp 65001
 neighbor 198.51.100.2 route-map ISP1-IN in
```

![Prefix-list and route-maps](screenshots/12-prefix-list-config.png)

Then `clear ip bgp * soft in`, and on R3: `show ip bgp`

![Range filter result](screenshots/13-range-filter-r3.png)

Only 172.16.0.0/16 remains, with a path through each ISP. The /24s (172.16.10.0 and 172.16.20.0) are gone. `ge 16 le 22` permits lengths from /16 to /22 inside 172.16.0.0/16, so the aggregate passes and the more specific /24s are denied. LocPrf 200 on the ISP2 path still applies, because the same route-map sets it.

## What broke

R3 was passing routes between two ISPs without any configuration asking it to. Both eBGP sessions were up and every table looked correct, so nothing signaled a problem until I looked at what R3 was advertising and at the AS paths on the ISP side. BGP's default is to advertise the best path to every eBGP neighbor, which is the opposite of what a customer network should do. Fix: an outbound filter on each ISP session that permits only routes with an empty AS path, meaning routes that originate in AS 65001.

## Design decisions

- **Why filter on the AS path instead of with a prefix-list?**
  `^$` matches whatever AS 65001 originates, so the filter keeps working when I add prefixes. A prefix-list would need an update each time.

- **Why Local Preference for outbound and prepending for inbound?**
  Local Preference stays inside the AS, so it decides where my traffic goes. Prepending changes what neighbors see, so it is the only tool here that influences where traffic comes back.

- **Why does LocPref 200 show on R1 and R2 as well?**
  LocPref is carried across iBGP sessions, so one setting on the edge router applies to the whole AS.

- **Why `next-hop-self` on R3?**
  Without it, R1 and R2 would receive next hops on the ISP link subnets (198.51.100.x), which are not in OSPF, so the routes would be unusable.

- **Why filter inbound on both sessions in one route-map?**
  It shows a route-map doing two jobs at once: ISP2-IN matches the prefix-list and sets LocPref in the same sequence.

- **Why `le 22` instead of an exact `/16` match?**
  It allows room for a provider to send an aggregate of different sizes while still blocking the /24 and longer prefixes.

## Files

| Folder | Contents |
|--------|----------|
| `configs/` | Final running configs, `R1.cfg` to `INET.cfg` |
| `screenshots/` | Topology and `show` output |
