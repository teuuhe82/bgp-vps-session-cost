# BGP VPS: Do You Qualify, What Does a Real Session Cost, and Which FranTech Slice Should You Put It On? (Full Plan Table, Add-On Prices, and the Limits That Decide It)

A BGP VPS is only worth buying if you already control an ASN and at least a /24 of IPv4 or a /48 of IPv6; without routable space there is nothing to announce, and Vultr's BGP documentation states plainly that smaller subnets are not routable on the internet. With space in hand, the market splits into two pricing models. Catalyst Host starts at $29/mo with the session included, Servperso starts at €6.00/mo for a small dual-stack VM, and FranTech sits in a third category: the KVM slice starts at $3.00 USD/mo, but the BGP session is a separate add-on from $50.00 USD/mo, and it requires your own IP addresses.

That last requirement decides your real entry price, and it is the first thing this guide works out. Below you get the qualification checklist, all eleven FranTech slices with prices, the difference between a real eBGP session and a marketing label, the failure model of a single session, and a competitor table to calibrate whether any of it is expensive.

> **Quick pick:** if you already hold a /24 and a public ASN, the LV RYZEN KVM 1GB at $5.00 USD/mo paired with the DDoS-protected BGP session (from $50.00 USD/mo) is the smallest FranTech setup that leaves room to run BIRD or FRR without fighting for memory. The 512MB slice at $3.00 also lists BGP sessions as available, so it works for a single session announcing one prefix, but treat it as a lab box. 👉 [Check FranTech's current KVM slice prices and the BGP session add-on](https://my.frantech.ca/aff.php?aff=7343)

## Do you actually qualify for a BGP VPS?

Six things have to be true before price matters, and each one is a hard gate rather than a preference.

1. **A public ASN you control.** Catalyst Host rejects private, reserved and documentation ASNs, and refuses to peer with its own AS393336. Your ASN is checked against IRR records before a session is approved.
2. **A /24 of IPv4 or a /48 of IPv6.** Vultr requires exactly that minimum and says smaller subnets are not routable. Catalyst passes IPv4 announcements from /19 down to /24 and IPv6 from /32 to /48 toward its upstreams; anything shorter aggregates internally and never reaches transit.
3. **A matching ROA.** RPKI validation is not optional at Catalyst: a prefix without a ROA for your ASN is rejected before it is announced, rather than announced and filtered downstream. Servperso likewise validates ROA and IRR records before it lets a session come up.
4. **The instance's main IP as the session source.** On Vultr you cannot source a BGP session from anything other than the main IP of the instance.
5. **TCP 179 open and the MD5 password correct.** Vultr authenticates sessions with TCP MD5, so telnet tells you nothing; use tcpdump or read the daemon's logs.
6. **A control-panel reboot if BGP was enabled after the VM was built.** An SSH reboot does not apply the change on Vultr, and this is the single most common reason a correctly written config never leaves Active.

You know the session is real when the daemon says so. On Vultr that means `birdc show proto all vultr` returning **Established**, with the reference parameters of internal AS 20473, IPv4 neighbor 169.254.1.1, IPv6 neighbor 2001:19f0:ffff::1 and multihop 2.

## FranTech's KVM slices and networking add-ons, in one table

FranTech runs its own billing portal and sells AMD Ryzen KVM slices in four locations: Las Vegas, New York, Miami and Switzerland. Every slice carries one IPv4 address, a /48 of IPv6 and an unmetered 1Gbps port. Prices below are the listed starting prices for the Las Vegas Ryzen KVM line.

| Plan | RAM / vCPU / NVMe | Network | Price (USD) | Order |
| --- | --- | --- | --- | --- |
| LV RYZEN KVM 512MB | 512MB / 1 core / 10GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $3.00/mo | [LV RYZEN KVM 512MB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 1GB | 1GB / 1 core / 20GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $5.00/mo | [LV RYZEN KVM 1GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 2GB | 2GB / 1 core / 40GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $10.00/mo | [LV RYZEN KVM 2GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 4GB | 4GB / 1 core / 80GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $20.00/mo | [LV RYZEN KVM 4GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 8GB | 8GB / 2 cores / 160GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $38.00/mo | [LV RYZEN KVM 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 12GB | 12GB / 3 cores / 240GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $56.00/mo | [LV RYZEN KVM 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 16GB | 16GB / 4 cores / 320GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $75.00/mo | [LV RYZEN KVM 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 20GB | 20GB / 5 cores / 400GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $95.00/mo | [LV RYZEN KVM 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 24GB | 24GB / 6 cores / 480GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $115.00/mo | [LV RYZEN KVM 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 28GB | 28GB / 7 cores / 560GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $130.00/mo | [LV RYZEN KVM 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 32GB | 32GB / 8 cores / 640GB | 1 IPv4 + /48 IPv6, 1Gbps unmetered | $145.00/mo | [LV RYZEN KVM 32GB](https://my.frantech.ca/aff.php?aff=7343) |

BGP sessions are listed as available on every slice in the line, including the $3.00 one, so the tier you pick does not change whether you can peer. DDoS-protected IPs are listed from the 1GB plan upward.

The networking category is where the real numbers live:

| Add-on | What you get | Requirement | Price |
| --- | --- | --- | --- |
| /24 IPv4 lease | 256 addresses, SWIP reallocation, reverse DNS delegation, ARIN region | ARIN organization record | $125.00 USD/mo |
| /48 IPv6 lease | A /48 block with SWIP and reverse DNS delegation | ARIN organization record | $0.00 USD/mo |
| DDoS Protected BGP Session | 100Gbit+ DDoS protection, anycast available | A KVM slice plus your own IP addresses | from $50.00 USD/mo |

Read those two tables together and the arithmetic gets uncomfortable. A working FranTech BGP setup with your own /24 costs $53.00/mo at the bottom end: $3.00 for the slice, $50.00 for the session. Lease the address space from them instead and it becomes $178.00/mo, because a /24 costs more than forty of their cheapest slices. The free /48 only helps if your ASN is already registered with ARIN, and it does not solve IPv4 reachability at all.

👉 [See what the /24 lease and the BGP session actually cost together](https://my.frantech.ca/aff.php?aff=7343)

## The gap between "BGP VPS" and a real eBGP session

LightNode's BGP VPS page shows how far the label stretches. It lists $7.71/mo for 2GB RAM, 1 vCPU, 50GB NVMe and 1TB of traffic, $27.70 for 8GB and 4 vCPUs, and $52.70 for 16GB and 8 vCPUs, with hourly billing and more than 40 locations. The page mentions BGP routing, a BGP network and dedicated IPs. It never mentions ASN verification, BYOIP, session configuration, a max-prefix limit, RPKI or IRR.

That absence is not proof the product is fake. It is proof you cannot tell from the page, and in hosting marketing "BGP network" frequently means the datacenter buys transit from several carriers, which is a property of their uplinks and has nothing to do with your routing table. Six questions separate the two cases, and any provider selling a genuine session can answer all of them in one reply:

- Can I announce my own prefixes from my own ASN, and is that BYOIP or a block you assign?
- How is my ASN verified: IRR object, ROA, or a human reading a whois record?
- What are the neighbor addresses, the remote AS and the multihop setting?
- What is the max-prefix limit? Catalyst caps sessions at 100 IPv4 and 50 IPv6 routes, with bulk adds of up to 100 prefixes per batch.
- Do I receive a full table or a default route? Servperso hands its Starter plan a default route only, because of memory, and reserves full feeds for Basic, Advanced and Ultimate.
- Is there a looking glass I can query before I buy? Servperso publishes one.

One more question worth asking: does the IPv4 address that comes with the VM carry normal traffic, or is it for peering only? On Servperso's BGP VMs the included IPv4 is for peering, and you need your own routable prefix before the box can reach the IPv4 internet.

## What BGP costs after you have the VPS

Address space is the line item that decides whether a cheap slice stays cheap. Three routes exist: bring a prefix you already hold, buy one, or lease one.

Catalyst sells its own /24 or subnet at $1 per additional IP per month and requires a matching ROA before anything is announced, so the paperwork is part of the purchase. FranTech requires your own IP addresses for the $50.00 session and charges $125.00/mo if you lease a /24 from them. Servperso bundles a small allocation with the VM but limits what the included IPv4 can do.

Then there is the memory question, which nobody advertises on the order page. A full BGP table is a memory commitment, not a configuration option. Servperso is unusually explicit about it: its Starter plan gets a default route because of the memory limit, and only Basic, Advanced and Ultimate can hold a full feed. FranTech does not publish equivalent guidance, so if a full table is the point of the exercise, ask before assuming a 512MB slice will hold one.

Billing details change the total too. Servperso's prices exclude VAT: EU residents pay their country's rate at checkout, while businesses with a valid intra-community VAT number and non-EU customers are exempt. Its headline monthly rates are quarterly billing amounts, €6.00/mo means €18.00 charged every three months, and its IPv6-only Starter is €4.00/mo or €12.00 quarterly. Cancel part of a bundle inside the first year and the remaining services revert to standard price, and waived setup fees such as the standard €40 ASN setup can be billed retroactively. FranTech's figures are in USD and labelled as starting prices, which is the phrase to check against your renewal invoice.

## One VPS, one session, one outage

A single BGP session on a single VPS is a single point of failure at the session level. If the box reboots, the daemon dies, or the host goes offline, the routes it was announcing disappear with it, and every prefix you own goes dark until it comes back.

The fix is duplicate announcements: peer the same prefix from two or more nodes, each with its own session, so one failure leaves the other carrying traffic. Catalyst makes this practical with a private VLAN between VPS on the same network, which is what keepalived or VRRP needs to fail an address over cleanly.

Vultr's documentation adds two constraints that catch people planning multi-region setups. Announcing a /32 from a dummy interface on several instances works as failover, but only if you also advertise the covering /24 or /48, and all uses of the smaller announcement must sit within the same location. Its locations are not linked, so you need a /24 or /48 coming out of each location where you want to use addresses. Anycast across locations is possible, but Vultr warns that carrier mix differs per location and even distribution of connections is not guaranteed.

Blackholing is the other operational tool worth having configured before you need it. Announce a /32 or /128 inside your registered space with the BLACKHOLE community 65535:666 from your own ASN, set it in BIRD, FRR or OpenBGPD, and the traffic stops. No ticket, no waiting for approval. Catalyst treats these as router-side configuration that never touches the portal.

👉 [Review FranTech's DDoS-protected BGP session and anycast option](https://my.frantech.ca/aff.php?aff=7343)

## How FranTech compares with Catalyst, Servperso and Vultr

| Provider | Verified entry price | Session model | Limits worth knowing |
| --- | --- | --- | --- |
| FranTech | $3.00 USD/mo slice; BGP session from $50.00 USD/mo; /24 lease $125.00 USD/mo | Session requires a KVM slice and your own IPs; 100Gbit+ DDoS protection, anycast available | Address space is a separate purchase; ARIN organization record needed for leased space |
| Catalyst Host | from $29/mo, backups included, session at no extra fee | eBGP over IPv4 and IPv6, MD5, AS-prepend, traffic-engineering communities on every vDedi plan | 100 IPv4 / 50 IPv6 max-prefix; RPKI mandatory; RPKI revalidation once per 24h per ASN; own /24 at $1 per additional IP per month |
| Servperso | €6.00/mo Starter, billed €18.00 quarterly; IPv6-only €4.00/mo, €12.00 quarterly | Automated BGP in Germany once ROA and IRR validate; BIRD 2 or FRR | Starter gets a default route only; full feed from Basic up; downstream announcements only on Ultimate, up to 5 ASNs; prices exclude VAT |
| Vultr | Not stated in its BGP documentation | BYOIP announcements from any location, FRR and BIRD examples in the console | /24 or /48 minimum; control-panel reboot required; main IP only; smaller announcements confined to one location |
| LightNode | $7.71/mo for 2GB / 1 vCPU / 50GB NVMe / 1TB | Not documented: no ASN, BYOIP, session or RPKI details on the page | Cannot be confirmed as a BYOIP session from published information |

FranTech is the most expensive of these once a session is involved, and the only one where protection and anycast are bundled into the session price rather than the compute price. Catalyst is cheaper for a bare session and far more transparent about limits. Servperso is the cheapest way onto a European transit and IXP mix if a default route is enough.

## Which setup fits your situation

**You want to learn BGP with one prefix and one announcement point.** Take the smallest slice that runs your daemon comfortably and skip anything with an HA story. FranTech's $3.00 slice plus the session is a valid lab, and Servperso's €4.00 IPv6-only plan is cheaper still if IPv6 is enough. Neither is production-grade, and neither needs to be.

**You run one /24 in production.** Two nodes announcing the same prefix, two sessions, one private VLAN if the provider offers it. Budget for the second session explicitly: FranTech's store lists one session product and does not state whether a second session on a second slice is a second $50.00 charge, so ask before you assume the cost doubles or that it doesn't.

**You need a full table.** Skip anything with a memory cap you can't verify. Servperso puts the boundary at Basic and above; Catalyst gives you the table subject to a 100-route export cap on your own announcements.

**You need downstream customers or IXP access.** Servperso's Ultimate plan supports downstream announcements for up to 5 ASNs, and IXP access at LocIX Frankfurt runs €4/mo while LocIX Düsseldorf, LocIX NL and IXFabric are free, with Starter excluded from IXP options entirely.

**You just want a cheap VPS with "BGP" in the title.** LightNode's $7.71 plan is a fine VPS. Whether it does what you need depends on answers its page doesn't give.

## Before you order: seven things to confirm

1. Whether the session is a real eBGP session against the provider's router, or a description of their upstream connectivity.
2. How your ASN is validated, and whether a ROA is mandatory.
3. The max-prefix limit, in both families.
4. Whether a full table is available on the plan you're buying, and how much RAM it needs.
5. Whether the included IPv4 carries traffic or exists for peering only.
6. Whether quoted prices include tax, and what billing cycle the headline rate assumes.
7. What happens to the price at renewal, and what a partial cancellation does to bundle discounts.

The decision rule is short. If you own a /24 and want DDoS filtering plus anycast attached to the session, FranTech's $3.00 slice plus the $50.00 session is $53.00/mo and does one job well. If you want the cheapest real session with clear published limits, Catalyst at $29/mo is hard to beat. If you want a European anycast point and can live with a default route, Servperso's €6.00 Starter is the entry ticket, VAT excluded.

👉 [Start with the FranTech slice that matches your table size and session plan](https://my.frantech.ca/aff.php?aff=7343)
