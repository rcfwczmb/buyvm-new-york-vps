# BuyVM New York VPS: What $105/mo Actually Buys, Why It Sells Out, and How It Compares to NYC and New Jersey Hosts (Verified Plans and Hidden Fees)

BuyVM does run a New York location. The plan I could verify with a current price and a full spec sheet is the Dedicated KVM Slice 28GB High Volume at **$105.00/mo**: 28GB RAM, 560GB SSD, 7 cores on Intel 3.5GHz+, a 1Gbps port with no traffic limit, one IPv4 plus IPv6, full root on KVM. That $105.00 is the renewal price as well as the signup price, and the tracked price history shows it unchanged since September 23, 2026.

The harder question is whether you can get one. BuyVM's slices sell out regularly, and the New York node pulls from the same per-tier stock as the rest of the lineup. Below are the verified numbers, the add-ons that quietly raise the real monthly bill, the cancellation and support rules that surprise first-time buyers, and an honest comparison with hosts that put hardware in Manhattan and across the Hudson in New Jersey.

> **Quick pick:** if you want unmetered 1Gbps and as much RAM per dollar as possible, and you can live without 24/7 support, the 28GB High Volume slice at $105.00/mo is the tier to watch. Budget $118.50/mo if you also want a DDoS-protected IP and automatic backups. 👉 [Check BuyVM's current plan list and stock](https://my.frantech.ca/aff.php?aff=7343)

## The BuyVM New York plan, verified

BuyVM's slice page lists data center locations as Las Vegas, New York and Roost in Luxembourg, so New York is a first-class location for the product line, not a marketing alias for New Jersey. Whether the 28GB tier has New York capacity at the moment you order is a stock question only the order page can answer.

| Plan | RAM / Storage | CPU | Network | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Dedicated KVM Slice 28GB High Volume | 28GB / 560GB SSD | 7 cores, Intel 3.5GHz+ | 1Gbps unmetered, 1 IPv4 + IPv6 | **$105.00/mo**, 1-month term, no setup fee | [Order the 28GB High Volume slice](https://my.frantech.ca/aff.php?aff=7343) |

Everything is unmanaged: full root, KVM virtualisation, self-service OS reinstall, and the Stallion control panel with start/stop/reboot, live CPU, RAM, bandwidth and disk graphs, floating and failover IPs, IPv6 and Anycast assignment, reverse DNS and more than 100 OS templates (Linux, FreeBSD/OpenBSD/NetBSD, the whole TurnKey library, cPanel, DirectAdmin, OpenVPN-AS). A DirectAdmin licence comes free but only works on BuyVM IPs, and a Blesta billing licence is thrown in too.

BuyVM's slice ladder goes well below 28GB. BuyVM's own backup pricing references 512MB and 1GB instances, and the page is organised by slice size starting at the small end. I could not verify current prices or full specs for the smaller tiers, so I am not printing them here. Check the order page for the tier you actually want rather than assuming the 28GB configuration is the entry point.

## The add-ons that change the monthly bill

The $105.00 sticker is not the cost of a production-ready server. Three items are extras, and one of them is close to mandatory if you host anything public.

| Add-on | Cost | What you get |
| --- | --- | --- |
| DDoS-protected IP | $3.00/mo per IP | Layer 4–7 filtering (ICMP, SYN, spoofed SYN, UDP, reflection), all locations, published capacity 3,500+ Gbps and 700M+ packets per second |
| Automatic nightly backups | 10% of the instance base price, so $10.50/mo on the 28GB slice ($0.50/mo on 512MB and 1GB instances) | 7-day retention |
| Block Storage Slab | $1.25/mo per 256GB | Attach, detach and migrate between services in the same facility with no reboot |
| Snapshots | Free, 5 per location | Self-service rollback points, usable as templates for new instances |
| Full disk encryption | Free | KVM-level, no extra charge |

So a 28GB slice with a protected IP and backups runs **$118.50/mo**, not $105.00. Snapshots are the free safety net, and they are not a substitute for backups since they live on the same storage and disappear with the service.

## New York: what BuyVM publishes and what it doesn't

BuyVM confirms New York as a location and nothing more specific that I could verify. There is no published street address, no upstream carrier list, no looking glass and no test IP for the New York node in the material I reviewed, so any latency figure you see for this location in someone else's write-up is their measurement, not BuyVM's claim.

Practically, that means you test before you migrate anything. Deploy the smallest slice you can get, run pings from your actual users' networks and your own monitoring, and treat the first month as an evaluation. If BuyVM support can give you a test address before you buy, ask through the ticket system during business hours, since that is the only channel with coverage.

## Five rules that catch new buyers

**DDoS protection isn't included.** The base price assumes a clean IP. Public-facing services should assume the $3.00/mo per IP charge. When you buy it, the filtering covers layers 4 through 7, which is broader than the volumetric-only protection some budget hosts sell.

**Backups cost 10% and retention is short.** Seven days is enough to recover from a bad deploy or a corrupted database. It will not save you from a problem you notice three weeks later.

**You can upgrade but never downgrade.** BuyVM does not allow shrinking a Slice, because reducing the drive risks data loss, and Block Storage Slabs follow the same rule. Pick the tier you will need in six months, not the one that fits this week.

**Cancelling destroys everything, permanently.** Cancellation is self-service and takes effect either immediately (processed at 01:00 GMT-7 the next morning) or at the end of the cycle. Once it runs, all data and backups are destroyed and the IPs are released, with no recovery path. Cancelling before the due date converts the remaining time into account credit rather than money back. The terms also reserve the right to cancel or suspend access at any time, for any reason, without notice.

**Support is business hours, not 24/7.** Coverage is Monday to Friday 07:00–16:00 GMT-7 and Saturday 08:00–12:00, closed Sundays and US holidays, with no guaranteed response outside those windows. The service is explicitly unmanaged and the support-scope notes answer "available 24/7" with no.

Two threads on r/VPS are worth reading before you commit to a public-facing workload. One from January 2026 describes packet loss and slow throughput on the New York node toward networks reached over NYIIX, including Cloudflare and Fastly traffic, with no ticket reply for several days. Another from October 2026 describes a ticket that sat unanswered for 17 days and was eventually resolved with a full refund and a complimentary VPS through December 1, 2026. Two reports do not establish a pattern, and the second shows escalation does eventually work. They do line up with the published hours: nights, weekends and holidays have no coverage.

## Refunds and payment methods: the public records disagree

This is the section where you should not trust any blog, including this one, over the checkout page.

One directory of VPS providers records a 3-day refund window on first PayPal or credit card orders, with account credit that cannot be withdrawn. A separate plan-tracking page that cites BuyVM's terms says no money-back guarantee is published at all, and that the only refund described is pro-rata and only when BuyVM itself cancels a service without cause; a customer who cancels early gets account credit. Those two accounts cannot both be right, and neither is the official text. Confirm the current terms yourself before paying, especially if you are buying a year of anything.

Payment methods have the same problem. One source lists card and PayPal and says Alipay is not accepted. The other, checked October 20, 2026, lists credit and debit card, PayPal, cryptocurrency through CoinPayments and Alipay, with two caveats: PayPal accounts must be verified, and crypto and Alipay payments are non-refundable. Assume nothing about Alipay until you see it at checkout.

👉 [Open BuyVM's order page and check the terms at checkout](https://my.frantech.ca/aff.php?aff=7343)

## Stock is the real bottleneck

BuyVM's reputation for selling out is earned. Storage-heavy plans are the ones most often unavailable, and New York availability comes and goes with the rest of the lineup. There is no published reservation or backorder system I could find, so the practical approach is boring: check the order page when you actually need capacity, buy when your tier shows up, and keep a fallback provider in mind so a stock outage doesn't turn into a launch delay. If you are planning a migration, do it in the opposite order from what feels natural: secure the new server first, then schedule the cutover.

## How it compares to other New York and New Jersey VPS

Two names come up constantly in this bracket, and one of them is easy to confuse with BuyVM.

**ExtraVM** runs its "NYC" VPS out of Evocative EWR1 in Secaucus, New Jersey, across the Hudson from Manhattan. Plans start at $4.50/mo for 1GB RAM, 1 core, 15GB NVMe and 3TB on a 1Gbps port, and climb to $192/mo for 64GB, 10 cores, 960GB NVMe and 40TB on a 10Gbps port. Anti-DDoS is included across the range, support is in-house and 24/7, there is a 5-day money-back guarantee on fiat payments, and the company has operated since 2014 as a Delaware-registered US business. Published latency expectations are 5–30ms across the US East and 70–90ms to London and Amsterdam.

**BuyVPS** (not BuyVM) hosts in the Hudson Street carrier-hotel cluster in Manhattan proper, on AMD EPYC nodes with NVMe RAID10 and ECC memory. Its standard line starts at $7.99/mo for 1 vCPU, 2GB RAM, 30GB NVMe and unlimited traffic, with a $1 first month for new customers and the provider stating it does not use introductory rates. DDoS scrubbing at the network edge is included at no charge, layer 7 attacks are the customer's responsibility, and it publishes a looking glass and test IPs for the New York region. The contracting entity is a Dutch BV.

|  | BuyVM (New York) | ExtraVM (Secaucus, NJ) | BuyVPS (Manhattan, NYC) |
| --- | --- | --- | --- |
| Location | New York, NY (BuyVM-listed) | Secaucus, NJ, across the Hudson | Hudson Street carrier hotel, Manhattan |
| Verified entry price | $105.00/mo (28GB slice) | $4.50/mo (1GB, 1 core, 15GB NVMe, 3TB) | $7.99/mo (2GB, 1 vCPU, 30GB NVMe, unlimited) |
| Bandwidth | 1Gbps unmetered | 3TB–40TB, up to 10Gbps on high tiers | Unmetered |
| DDoS protection | $3.00/mo per IP | Included | Included (edge scrubbing) |
| Support | Business hours only | 24/7, in-house | Not verified in what I reviewed |
| Refund | Conflicting public records; confirm terms | 5 days, fiat payments | Not verified in what I reviewed |

The comparison is not flattering to BuyVM at the low end, and it shouldn't be. A $4.50 plan with protection and round-the-clock support beats a $105 plan with neither at that scale. BuyVM's case is bandwidth volume and RAM per dollar at the high end, which is a different purchase.

## FAQ

**Does BuyVM have a New York data center?** Yes. New York is listed as a location for the KVM Slice line alongside Las Vegas and Roost, Luxembourg.

**Can I downgrade later if I overbuy?** No. Slices and Block Storage Slabs are upgrade-only, because shrinking the drive risks data loss. Size for your expected peak.

**Are backups included?** No. Automatic nightly backups cost 10% of the instance base price with 7-day retention. Five snapshots per location are free.

**Is support 24/7?** No. Tickets are covered Monday to Friday 07:00–16:00 GMT-7 and Saturday 08:00–12:00, closed Sundays and US holidays.

**What happens if the New York tier I want is out of stock?** Check the order page again later; stock rotates. Keep a second provider lined up so a restock delay doesn't block your launch.

**Is BuyVPS the same company as BuyVM?** No. Different businesses, similar names. BuyVM is the Frantech-operated brand with slices in Las Vegas, New York and Luxembourg; BuyVPS is a Dutch BV hosting in Manhattan and Amsterdam.

## Which one to buy

Buy the 28GB High Volume slice if you need unmetered 1Gbps and a large RAM allocation on one box, you are comfortable on the command line, and downtime outside Arizona business hours is survivable. It is a good fit for bulk transfer nodes, backup targets, game or application servers with steady bandwidth needs, and anything where a traffic cap would cost more than the server.

Go elsewhere if any of these is true: you want a server in Manhattan specifically, you need a reply at 2am, you need DDoS protection without a line item, or your budget is under $50/mo. ExtraVM and BuyVPS both cover those cases better, and neither is more than a few kilometres from the BuyVM New York footprint.

Three things to confirm before you pay: the tier is actually in stock in New York, the current refund clause in the terms says what you expect, and you have decided whether the $3.00/mo protected IP and the 10% backup add-on belong in your budget. That last one turns a $105 server into a $118.50 commitment, and it is better to know now than after the invoice.

👉 [Start with BuyVM's KVM Slice lineup and current pricing](https://my.frantech.ca/aff.php?aff=7343)
