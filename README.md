# Cheap EU VPS: What $3 a Month Buys, Which Slice You Actually Need, and the Add-Ons That Show Up on the Second Invoice (BuyVM Luxembourg Plans Compared)

A usable European VPS starts at $3 a month right now, IPv4 address included: BuyVM's KVM Slice 512, with 512 MB of RAM and 10 GB of disk in Luxembourg. Two close alternatives are Wolkra's Frankfurt s0 at €3.49 and NODED.CLOUD at €4.00 in Bucharest, so the three headline numbers sit within about a dollar of each other.

The headline is where the similarity ends. One of those hosts bills IPv4 separately, another throws it in free, and the cheapest BuyVM slice is out of stock often enough that stock, not price, decides whether you can order it today. This guide covers all eleven BuyVM slices at current prices for new orders, the optional extras that change the monthly total, and the workloads where a different provider is the better buy.

> For a WireGuard endpoint, an uptime monitor, a DNS node, a Discord bot or a CI runner, the $3 slice is enough and there is little reason to pay more. For a public site with a database, start at Slice 1024 and move up when MySQL starts swapping.

- **Cheapest that works:** Slice 512, $3/mo, 512 MB RAM, 10 GB disk. 👉 [Check current BuyVM slice pricing and stock](https://my.frantech.ca/aff.php?aff=7343)
- **The safe default for a small site:** Slice 1024, $5/mo, 1 GB RAM, 20 GB disk.
- **When a control panel or Docker stack is involved:** Slice 2048, $10/mo, 2 GB RAM, 40 GB disk.

## All eleven BuyVM slices, with prices for new orders

BuyVM raised prices in a notice to existing customers and published separate figures for new signups. The numbers below are the new-order prices from that notice, and they line up with an independent listing from 23 October 2026 that records $3.00 as the cheapest plan and a median of $5.00 per GB of RAM.

| Plan | RAM | Disk | CPU | Price/month | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB | 10 GB | shared | **$3** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB | 20 GB | shared | **$5** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB | 40 GB | shared | **$10** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4 GB | not listed | 1 dedicated core | **$20** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8 GB | not listed | 2 dedicated cores | **$38** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12 GB | not listed | 3 dedicated cores | **$56** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB | not listed | 4 dedicated cores | **$75** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB | not listed | 5 dedicated cores | **$95** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB | not listed | 6 dedicated cores | **$115** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28 GB | not listed | 7 dedicated cores | **$130** | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32 GB | not listed | 8 dedicated cores | **$145** | [Order](https://my.frantech.ca/aff.php?aff=7343) |

Four things sit outside the table and matter more than the specs do.

Billing is monthly, not hourly. BuyVM's published plans are monthly, which is fine for a permanent box but the wrong shape for a two-hour test.

Every slice includes one IPv4 address and a /48 IPv6 block, on an unmetered 1 Gbps port. That is unusual at $3, because a growing number of European hosts now bill IPv4 as an add-on or hand out IPv6 only.

Storage is sold separately in 256 GB slabs at $1.25/mo each, stackable. A $3 slice plus two slabs gives you a 512 GB backup target for $5.50/mo, which is the cheapest large-disk arrangement in this price bracket.

Snapshots are free, five per location. Nightly backups are not: they are priced at roughly 10% of the plan price.

Disk type is the one detail to confirm at checkout. The price notice lists SSD for the small slices, while reviews of the Luxembourg line describe NVMe.

## The real monthly bill, on three hosts

A $3 or €3.49 sticker is honest as far as it goes. It just does not include the things most VPS buyers add within a week.

**BuyVM.** The $3 slice already has an IPv4 address. Add a DDoS-filtered IP at $3/mo and nightly backups at about $0.30, and the invoice lands near **$6.30**. Skip both and you pay $3.

**Wolkra.** The €3.49 s0 is IPv6-only. The vendor publishes its own three-step arithmetic: €3.49 for the bare box, **€4.38** once you add the optional primary IPv4 at €0.89/mo, and about **€5.08** with daily backups at 20% of the server price. That is an unusually candid piece of pricing, and it is the right way to compare them.

**NODED.CLOUD.** €4.00 includes one dedicated static IPv4 at no extra cost, so the entry price and the usable price are the same number. Hourly billing runs on prepaid credit, rounds a started hour up to a full hour, and stops at 720 hours a month. A VPS II at €0.0083/hr left running all month bills about **€5.98** rather than all 730 hours.

The pattern across all three: a public IPv4 address is the single biggest variable in a sub-$5 bill, and backups are the second.

Watch how each host defines "stopped". LightNode states plainly in its FAQ that shutting a VPS down leaves the resources occupied and billing continues, and that you have to free up the VPS to stop the meter. BuyVM, Wolkra and NODED bill by the month or the started hour and stop when the server is deleted. If you plan to spin boxes up and down, that difference decides more of your bill than the plan price does.

👉 [See which BuyVM slices are in stock before you plan around one](https://my.frantech.ca/aff.php?aff=7343)

## What "unmetered" and "1 Gbps" actually mean

Unmetered means no monthly transfer quota and no overage line on the invoice. It does not mean reserved bandwidth.

NODED says this outright: its 100 Mbps to 300 Mbps figures are symmetric burst ceilings on a 1 Gbps node port shared between the VPS running on that node, not a guaranteed lane. Wolkra describes ports up to 10 Gbit/s shared across its Frankfurt hosts. BuyVM sells unmetered traffic on a 1 Gbps port with the same shared-uplink logic.

For a personal site, a bot or a VPN with a handful of users, the shared ceiling never comes into play. For a video relay, a busy game server or a seedbox, it does, and none of the three will sell you a dedicated port at this price.

## Luxembourg is the only EU location

BuyVM's European footprint is one datacentre in Luxembourg, alongside US locations in Las Vegas, the New York area and Miami. If your users are in Frankfurt, Amsterdam or Paris you will add a few milliseconds compared with a host sitting in those cities, and Luxembourg has fewer transit options than the big carrier hotels. A review of the Luxembourg NVMe tier measured reasonable latency into Frankfurt and reported odd routing whenever Cogent was in the path, with a London-to-Luxembourg test detouring through Bilbao. The same review recorded CPU steal of 8% to 12% during the 04:00 to 06:00 UTC backup window, which is worth knowing if you run latency-sensitive work overnight.

Jurisdiction is a separate question from datacentre location. Hetzner makes the point well on its own site: a provider headquartered in the US stays subject to the US Cloud Act even when the data sits in Europe, and US authorities can still request access. Hetzner's suggested check is to look at where the company is headquartered and who owns it. Public listings for BuyVM disagree on that point, with one recording Dubai and another Las Vegas under parent Frantech Solutions. If you are putting regulated personal data on a $5 box, get the entity and data-processing terms confirmed in writing before you order, not after.

Two contrasting approaches from the same price bracket: NODED offers six EU countries with its data-processing agreement written into the terms, so data stays inside the EU with nothing extra to sign. LightNode runs seven European locations including Germany, France and the UK, and supports Windows images, which the other budget hosts in this comparison largely do not.

## Stock decides more purchases than price does

BuyVM's cheapest slices sell out regularly. Two independent listings from October 2026 note that the small plans are frequently unavailable, and the $24/year legacy Intel slice shows as out of stock rather than discontinued. Check availability before you build a plan around the $3 tier.

NODED has the same problem in a different shape. As of early November 2026, Bucharest, Sofia and Ashburn provision instantly, while Amsterdam, Frankfurt and Vienna were on pre-order with roughly a 14-day lead time. Warsaw was sold out.

Wolkra's answer is to keep one location, Frankfurt, and sell every plan from it. Fewer choices, fewer stock surprises.

## How the budget EU options compare

| Provider | EU location | Entry price | Included / watch for |
| --- | --- | --- | --- |
| BuyVM | Luxembourg | $3/mo | 1 IPv4 + /48 IPv6, unmetered 1 Gbps, free snapshots; DDoS-filtered IP $3/mo, backups ~10%, monthly billing only |
| Wolkra | Frankfurt | €3.49/mo | IPv6 free, full KVM; IPv4 +€0.89/mo, backups +20%, single location |
| NODED.CLOUD | Bucharest, Sofia; Amsterdam, Frankfurt, Vienna on pre-order | €4.00/mo or €0.0056/hr | Free dedicated IPv4, 720-hour monthly cap, DPA in the terms; Linux and FreeBSD only |
| LightNode | 7 countries incl. Germany, France, UK | $7.71/mo | Hourly billing, Windows and Linux images, 50 GB NVMe; shutting down does not stop billing |

Wolkra is the pick when you want one cheap box in Frankfurt and nothing else. NODED suits anyone who needs a Romanian or Bulgarian location, a free IPv4 or an EU data-processing agreement. LightNode is the only one of the four with Windows images and Asian payment rails, and it charges accordingly. Hetzner's Cloud is the reference point for compliant European hosting with hourly billing capped at the monthly price and no minimum term; its published plan range runs from 1 vCPU and 1 GB to 16 vCPU and 32 GB across German, Finnish, US and Singapore locations.

## Which one to order

- **VPN endpoint, monitoring, DNS, a bot:** BuyVM Slice 512 at $3. Nothing else on this list beats it on price with an IPv4 included.
- **A small WordPress or Django site:** BuyVM Slice 1024 at $5, or Slice 2048 at $10 if a control panel and a database share the box.
- **Cheap bulk storage:** the 256 GB slab at $1.25/mo on top of any slice. No competitor here matches that ratio.
- **Windows:** BuyVM includes sysprepped Windows templates at no licence charge on slices of 1 GB and up, so $5 is the entry point. Its site still advertises Server 2008 R2 and 2012 R2, so confirm which versions you actually get.
- **IPv6-only is acceptable and you want the lowest euro price:** Wolkra s0 at €3.49.
- **You need the server in Romania or Bulgaria, or need a signed DPA:** NODED.
- **You need Frankfurt specifically:** Wolkra, or NODED once its pre-order window clears.

Before you pay, confirm six things: whether IPv4 is included and how many, whether the hourly meter caps at the monthly price, whether deleting the server stops billing, which country the hardware sits in versus where the company is registered, whether the plan is in stock or on pre-order, and whether a Windows licence is included or bring-your-own. Those six questions separate a $3 bill from a $9 one more reliably than any spec sheet.

One more note on risk: an independent listing records a 3-day money-back window for BuyVM, and support runs on tickets through weekdays with a community Discord alongside. Treat both as things to confirm on the order page rather than guarantees.

👉 [Compare the BuyVM slices and place an order](https://my.frantech.ca/aff.php?aff=7343)
