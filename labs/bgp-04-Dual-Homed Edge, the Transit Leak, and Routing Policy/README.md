# BGP Lab 04: Dual-Homed Edge, the Transit Leak, and Routing Policy

**LinkedIn post:** BGP Lab 4: Two ISPs, One Network, and the Transit Leak I Almost Missed
**ENCOR domain:** 3.0 Infrastructure
**Topics:** eBGP, iBGP, Local Preference, AS-path prepending, AS-path access-lists, prefix-lists (ge/le), route-maps, transit leak prevention
**Environment:** EVE-NG on Proxmox, Cisco IOL

## Objectives

1. Dual-home one network (AS 65001) to two upstream ISPs (AS 65002 and AS 65004) that both reach the same destination network (AS 65003).
2. Control which ISP outbound traffic uses with Local Preference, and confirm it reaches every internal router.
3. Influence which ISP inbound traffic uses with AS-path prepending.
4. Detect and stop accidental transit between the two ISPs.
5. Filter incoming routes by prefix length with ge/le prefix-lists.

## Findings

> - R3, the edge router, was re-advertising routes learned from ISP1 to ISP2 and the reverse, making AS 65001 an unintentional transit network between two unrelated providers. BGP does not prevent this by default.
> - An outbound AS-path filter that permits only self-originated routes (`^$`) on both ISP-facing sessions stopped the leak.
> - Local Preference 200 steered outbound traffic toward one ISP, and it was visible on every internal router.
> - Prepending the AS path on routes advertised to ISP1 made inbound traffic prefer ISP2.
> - A ge/le prefix-list permitted an aggregate-sized block and denied the more specific sub-blocks.

## Topology

![Topology](screenshots/01-topology.png)

## Addressing

| Router | AS | Router ID | Role |
|--------|--------|-----------|------|
| R1 | 65001 | 1.1.1.1 | internal |
| R2 | 65001 | 2.2.2.2 | internal |
| R3 | 65001 | 3.3.3.3 | edge router, peers with both ISPs |
| ISP1 | 65002 | 4.4.4.4 | upstream A |
| ISP2 | 65004 | 6.6.6.6 | upstream B |
| INET | 65003 | 5.5.5.5 | destination network reachable through both ISPs |

| Link | Subnet | Addresses |
|------|--------|-----------|
| R1 to R2 | 10.1.1.0/24 | R1 .1, R2 .2 |
| R2 to R3 | 10.1.2.0/24 | R2 .2, R3 .1 |
| R3 to ISP1 | 198.51.100.0/30 | R3 .1, ISP1 .2 |
| R3 to ISP2 | 198.51.100.4/30 | R3 .5, ISP2 .6 |
| ISP1 to INET | 203.0.113.0/30 | ISP1 .1, INET .2 |
| ISP2 to INET | 203.0.113.4/30 | INET .5, ISP2 .6 |

[ADD: prefixes originated by INET and by AS 65001, and how R1, R2, and R3 peer with each other over iBGP]

## Design plan

| Item | Choice |
|------|--------|
| IGP | [YOUR IGP, e.g. OSPF] inside AS 65001 |
| iBGP | [YOUR DESIGN] |
| eBGP | R3 to ISP1 (198.51.100.2) and R3 to ISP2 (198.51.100.6) |
| Outbound preference | Local Preference 200 on routes from the preferred ISP |
| Inbound influence | AS-path prepending on routes advertised to ISP1 |
| Leak prevention | Outbound AS-path access-list `permit ^$` on both ISP sessions |
| Incoming filtering | ge/le prefix-list on [WHICH SESSION] |

## Config highlights

*Full configs are in [`configs/`](configs/).*

### Transit leak prevention (R3)

![R3 BGP config](screenshots/09-r3-bgp-config.png)

```
ip as-path access-list 1 permit ^$
!
route-map ISP-OUT permit 10
 match as-path 1
!
router bgp 65001
 neighbor 198.51.100.2 route-map ISP-OUT out
 neighbor 198.51.100.6 route-map ISP-OUT out
```

[REPLACE the block above with your real R3 output, and add the Local Preference, prepend, and prefix-list sections from `show run | section bgp`]

## Verification

### 1. The transit leak (before)

![Leak before](screenshots/02-transit-leak-before.png)

[Describe what the screenshot shows: which router, which prefix, and which AS path proves R3 re-advertised an ISP-learned route to the other ISP.]

### 2. The fix (after)

![Leak after](screenshots/03-transit-leak-after.png)

[Same router and command as step 1, with the leaked route gone.]

### 3. Local Preference

![LocPref on R3](screenshots/04-local-preference-r3.png)
![LocPref on R1](screenshots/05-local-preference-r1.png)

[State where the route-map was applied, what R3 shows for the preferred path, and that R1 shows LocPrf 200 as well because iBGP carries the attribute.]

### 4. AS-path prepending

![Prepending proof](screenshots/06-as-path-prepend.png)

[State which router you checked from, and the AS path it now sees through ISP1 compared with ISP2.]

### 5. Range-based prefix filtering (ge/le)

![Prefix-list](screenshots/07-prefix-list-config.png)
![Range filter result](screenshots/08-range-filter-result.png)

[State the prefix-list, which prefixes it permitted, and which it denied.]

## What broke

The edge router was passing routes between the two ISPs without any configuration telling it to. Both eBGP sessions were healthy and the tables looked correct, so nothing signaled a problem until I looked at the AS paths on the ISP side. BGP's default is to advertise every best path to every eBGP neighbor, which is the opposite of what a customer network should do. Fix: an outbound AS-path filter that permits only routes with an empty AS path, meaning routes that originate in AS 65001.

## Design decisions

- **Why filter on the AS path instead of with a prefix-list?**
  `^$` matches whatever AS 65001 originates, so the filter keeps working when prefixes are added, where a prefix-list would need updating each time.

- **Why Local Preference for outbound and prepending for inbound?**
  Local Preference is only seen inside the AS, so it decides where this network sends traffic. Prepending changes what neighbors see, so it is how to influence where traffic returns.

- **Why is the Local Preference visible on R1 and R2?**
  LocPref is carried in iBGP, so setting it once on R3 applies to the whole AS.

- [ADD any decisions of your own, such as route-map ordering or ge/le values]

## Files

| Folder | Contents |
|--------|----------|
| `configs/` | Final running configs, `R1.cfg` to `INET.cfg` |
| `screenshots/` | Topology and `show` output |
