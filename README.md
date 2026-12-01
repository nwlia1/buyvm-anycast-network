# BuyVM Network: Where the Three Anycast PoPs Sit, Which Upstreams Feed Each Datacenter, and What "Free" Anycast Really Costs (Test IPs and DDoS Pricing)

BuyVM's network runs on one autonomous system, AS53667, and answers from three Anycast points of presence: Las Vegas, Piscataway in New Jersey, and Roost in Luxembourg. Anycast itself costs nothing, but BuyVM requires an instance in every location before it will route your prefix, so the smallest working Anycast setup is three VPS, not one. DDoS filtering is a separate paid add-on, and BuyVM's own pages quote two different prices for it: $3 per protected IPv4 per month on the network wiki, $5 per IP per month on the Anycast page.

Those three facts answer most of what people want to know before signing up. What follows fills in the rest: the upstream blend at each datacenter, the gap between "three Anycast PoPs" and "four datacenters," the private networking limits that trip up people building a cross-site LAN, and four test IPs you can ping before spending anything.

## The two-minute version

- **One server, one region:** pick whichever of the listed locations sits closest to your users. Anycast adds nothing here.
- **Global Anycast:** budget for three VPS, one in each Anycast location. The 128 MB annual plans qualify.
- **DDoS filtering:** $3/month per IPv4 according to the network wiki, $5/month per IP according to the Anycast page, IPv4 only. Confirm the number with support before you order.
- **Private networking:** KVM only, same datacenter only, off by default, no DHCP.
- **Latency questions:** four official test IPs, listed further down, answer them for free.

👉 [Check current slice pricing and stock in the BuyVM client portal](https://my.frantech.ca/aff.php?aff=7343)

## What you'd actually be putting on the network

BuyVM sells unmanaged KVM slices, plus storage VPS and block storage products that sit outside the scope of a network discussion. The slice lineup is numbered by RAM. Prices come from two places that do not agree, and that disagreement matters more than any single number.

| Plan | RAM | Plan-page price | Store (checkout) price | Order |
| --- | --- | --- | --- | --- |
| SLICE 512 | 512 MB | $24.00/year | $3.00/month | [Order the 512 MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 GB RAM, 20 GB SSD | $3.50/month | $5.00/month | [Order the 1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 2 GB | $7.00/month | $10.00/month | [Order the 2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 4 GB | $15.00/month | Not shown in the monthly list we could verify | [Order the 4 GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Two things to take from that table. First, the KVM slice page and the ordering portal have displayed different numbers for the same plan, with the portal higher and monthly-only for the 512 MB, 1 GB and 2 GB sizes. Check the cart total at checkout rather than trusting either page in isolation. Second, the plan pages describe bandwidth as unmetered without stating a figure, so the acceptable use policy is where any real ceiling would live.

## Where BuyVM's network actually reaches

BuyVM publishes two location lists that answer different questions, and merging them produces wrong answers.

The Anycast page names three points of presence: **Las Vegas, Nevada** (US West Coast), **Piscataway, New Jersey** (US East Coast), and **Roost, Luxembourg** (Europe). Those are the endpoints your Anycast prefix can be announced from.

The network wiki lists four datacenters with upstream detail: **Las Vegas, New York, Luxembourg, and Miami**. That is an infrastructure inventory, not an Anycast map. Miami appears in the network documentation without appearing anywhere in the Anycast list, and BuyVM has not published whether Miami can serve as an Anycast node.

New York and Piscataway sit in the same state, and BuyVM's pages never state whether they refer to one facility or two. Treat "New York" as the East Coast region rather than a street address.

Geography matters most for readers in Asia. BuyVM's own routing example sends European visitors to Luxembourg, US visitors to Las Vegas or New Jersey depending on where they are, and **Asian visitors to Las Vegas**. The Las Vegas datacenter page leans into that, advertising "West Coast & Asia Pacific connectivity" and listing China Telecom's CN2 among its carriers. The network wiki does not list CN2, so treat it as that page's own claim about that facility rather than a network-wide fact.

## What's upstream at each location

The wiki lists Cogent and Hurricane Electric at 100 Gbps in three of four locations, a 10 Gbps Cogent port in Miami, and Path.net filtering everywhere.

| Location | Cogent (AS174) | Hurricane Electric (AS6939) | Exchange peering | DDoS filtering |
| --- | --- | --- | --- | --- |
| Las Vegas | 100 Gbps, IPv4 + IPv6 | 100 Gbps, IPv4 + IPv6 | Not listed | Path.net, 10+ Tbps, $3/mo/IP, IPv4 only |
| New York | 100 Gbps, IPv4 + IPv6 | 100 Gbps, IPv4 + IPv6 | NYIIX, 10 Gbps | Same |
| Luxembourg | 100 Gbps, IPv4 + IPv6 | 100 Gbps, IPv4 + IPv6 | Not listed | Same |
| Miami | 10 Gbps, IPv4 + IPv6 | Peering over FL-IX | FL-IX, 10 Gbps | Same |

Miami is the thin one. Cogent drops to 10 Gbps and Hurricane Electric arrives through FL-IX peering rather than a dedicated port, which is fine for a secondary location and worth knowing if you plan to push volume there.

## Free Anycast, three VPS bill

Anycast is a routing feature BuyVM gives away to every customer. Your cost is the servers you need to make it work.

The rule is explicit: you must hold VPS instances, KVM or OpenVZ, in **all** BuyVM locations. BuyVM's own wording puts the bill at "three VPS purchases," and notes that the popular 128 MB annual plans qualify. A DNS resolver, a game backend, or a VOIP gateway spread across Las Vegas, New Jersey and Luxembourg is a legitimate three-machine deployment. A single $24/year box is not.

Setup runs through the Stallion control panel, following BuyVM's Anycast walkthrough. For redundancy, you can add a second service in each location and enable **IP failover**, so the Anycast address moves automatically during maintenance.

The use cases BuyVM names are DNS, game servers and VOIP, with CDN and HTTP as the obvious fourth. DNS is the cleanest fit: three tiny resolvers, one address, and queries answered from whichever PoP is nearest. If you were hoping to run a global CDN on one $3.50 slice, the architecture does not allow it.

## DDoS protection: two official prices, one of them IPv4-only

Filtering is provided by Path.net (AS396998) at 10+ Tbps of capacity, available in all four datacenters. What it costs depends on which BuyVM page you read.

- **Network wiki:** $3/month per IP, IPv4 only.
- **Anycast page:** $5.00/month per IP address, enabled by contacting support.

Both pages are official and neither is dated, so there is no basis for picking one and calling it the price. The plausible reading is that $5 covers a protected Anycast address and $3 covers a standard IPv4, but BuyVM has not said so. Ask support what your specific configuration will cost before you commit, and budget somewhere between $3 and $5 per protected IP.

Two limits apply regardless. Filtering is documented for **IPv4 only**; IPv6 filtering is not described anywhere in BuyVM's network documentation. And filtering is an add-on, never bundled with a slice.

👉 [Pick a location and order a slice from the client portal](https://my.frantech.ca/aff.php?aff=7343)

## Test the network before you pay

BuyVM publishes four addresses for the Las Vegas facility, and they are the cheapest research you will do all week.

- IPv4 test address: **209.141.56.135**
- IPv4 DDoS-protected address: **198.251.80.221**
- IPv4 Anycast address: **198.251.86.22**
- IPv6 test address: **2605:6400:20:78::1**

There are also 100 MB and 1000 MB test files on BuyVM's Las Vegas speedtest host, linked from the datacenter page, plus a looking glass on the same host.

Run a few minutes of ping and traceroute against the plain test IP and compare it with the Anycast address. The Anycast IP will answer from whichever PoP is closest to you, which tells you what a real Anycast deployment would feel like from your location. Then pull the 100 MB file to see throughput at the busiest time of day for your audience, not for you. Readers in Asia should watch whether traffic lands in Las Vegas and what the round trip looks like before assuming CN2 is doing them any favours.

👉 [See which locations have stock before you commit](https://my.frantech.ca/aff.php?aff=7343)

## Private networking stops at the datacenter door

BuyVM's isolated private LANs solve a specific problem and refuse a common one. Four limits come from the original announcement and still describe how the feature behaves.

1. **KVM slices only.** OpenVZ instances were not included when the feature launched, even though OpenVZ can participate in Anycast.
2. **Same location only.** A private LAN does not span datacenters, so you cannot build one flat network across Las Vegas and Luxembourg.
3. **Off by default.** Enable it under the instance's Networking tab, save, then power the server off and back on.
4. **No DHCP.** You configure the subnet yourself; BuyVM recommends pulling from 192.168.0.0/16, 172.16.0.0/12, or 10.0.0.0/8.

What it does well: multicast for keepalived, your own DHCP server for a VPN, and using one KVM slice as a router that NATs traffic to the rest of your LAN. If your design needs a private link between regions, this feature will not deliver it and you should plan around that before ordering.

## What the network looks like from the outside

Independent network data confirms the ASN picture. AS53667 is the only ASN associated with BuyVM, registered to FranTech Solutions and categorised as hosting, with buyvm.net and frantech.ca as the primary domains. Third-party counters put the address space at 96 ranges, split evenly between 49 IPv4 and 49 IPv6, of which three are Anycast ranges. Sample IPv4 blocks include 23.183.81.0/24 through 23.183.83.0/24; IPv6 examples include 2a0f:7d05::/32 and 2a09:7500::/29.

The same data shows 116 Tor relay IPs and 85 Tor exit IPs hosted on the network. That reflects BuyVM's tolerance for Tor traffic under its rules, and nothing more.

## FAQ

**Does BuyVM have a New York location?**
The network wiki lists New York with Cogent, Hurricane Electric and a 10 Gbps NYIIX port. The Anycast page names Piscataway, New Jersey as the East Coast PoP. BuyVM does not state whether these are the same facility, so plan around the region rather than an address.

**Is Anycast really free?**
The routing feature is. The servers are not. You need an instance in every BuyVM location, which means three VPS at minimum, plus optional IP failover services for redundancy.

**Can I use Anycast with one VPS?**
No. BuyVM's requirement is an instance in all locations before Anycast is configured.

**Is DDoS protection included?**
No. It is a Path.net add-on priced at $3/month per IPv4 on the network wiki and $5/month per IP on the Anycast page. IPv6 filtering is not documented.

**How fast can I get a server?**
Setup typically takes one to three hours during business hours, and new accounts can take up to 24 hours because of fraud checks. Stock is replenished daily between 8 and 10 AM PST, with the largest drops on the 1st and 7th of the month when cancellations are processed.

## Which setup fits

- **Single site, single region:** one slice in the nearest location. Anycast adds nothing to your bill or your performance.
- **DNS, game backend or VOIP with global users:** three slices, one per Anycast location, 128 MB annual plans included. Set up IP failover if downtime during maintenance matters.
- **Heavy filtering requirement:** add Path.net per IPv4, and get the price confirmed in writing, since BuyVM publishes both $3 and $5.
- **Cross-datacenter private network:** BuyVM's private LANs do not span locations, so this design needs a different approach.
- **Miami as an Anycast node:** unconfirmed. Miami appears in the network documentation but not in the Anycast PoP list.

Before checkout, confirm three things: the cart total against the plan-page price, since the two lists have disagreed; the DDoS price for your exact configuration; and your refund window, which covers card and PayPal payments for three days while crypto and Alipay payments are non-refundable. Signup also requires a real name, matching payment details, and a residential connection rather than a VPN.

👉 [Start with the smallest slice that fits your workload and scale from there](https://my.frantech.ca/aff.php?aff=7343)
