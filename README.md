# Looking for VPS under $5 that doesn't crash on day one? Evoxt's $2.99 plan and the 40% recurring discount decoded — registration steps, full plan comparison, benchmark reality check and coupon stacking explained (with complete plan table)

If you've been hunting the web for **vps under $5**, you probably already know the drill. The cheap end of the VPS market is a graveyard of broken promises. You sign up for a $4 box, the IOPS look great on the spec sheet, and by week two your SSH session times out more often than it connects. So the question that actually matters isn't "is there a VPS under $5?" — there are dozens. The real question is: **which one stays usable, and which one falls apart the moment you actually put a workload on it?**

This article walks through what the "vps under $5" search really means in 2026, why most cheap plans disappoint, and how Evoxt — a Malaysian KVM provider that's been quietly gaining traction on low-end VPS forums — fits into the picture. I'll cover its full plan lineup (not just the sub-$5 ones), the recurring coupon that pushes a 2 GB plan under the $5 line, the benchmark reality, and the honest trade-offs you should know before checkout.

## **Why "vps under $5" is such a stubborn search**

The $5/month ceiling is a psychological line. Cross it and you're in "real hosting" territory — DigitalOcean's $6 droplet, Vultr's $6 instance, Linode's $5 nanode. Stay under it and you're shopping in the bargain bin, where the deal sites (RackNerd flash sales, Hetzner auction boxes, VPSDime's $5 special) compete with smaller KVM providers for attention.

What people are usually trying to do when they type "vps under $5":

- Run a small personal site, a Telegram bot, or a tunnel endpoint
- Host a lightweight service (WireGuard, Tailscale relay, a tiny Docker container)
- Get a clean overseas IP for automation, scraping, or geo-testing
- Learn Linux without renting a $20 "learning server"
- Bridge a service to a specific region cheaply (Asia routing especially)

Notice none of these need 16 cores. They need **one fast core, decent disk IOPS, and a network that doesn't fall over at 8pm local time**. That's exactly where most sub-$5 plans fail — they oversell the node, the CPU steals are brutal, and the disk is shared with 200 other tenants all running backups at 3am.

## **Evoxt: the brand in one paragraph**

Evoxt (Evoxt Sdn Bhd) is a Malaysia-based KVM VPS provider that's been around long enough to show up on HostAdvice, Trustpilot, VPSBenchmarks, and the lower-end Reddit hosting threads. Their pitch is unusually narrow and unusually honest: **single-core CPU frequency**. They run nodes with cores that turbo up to 6.0 GHz, which is roughly double the base clock you'll see on AWS, Azure, DigitalOcean, or GCP's standard shared-tenant instances. Whether that matters to you depends entirely on whether your workload is single-threaded — for the typical "vps under $5" use case (a bot, a tunnel, a small site), it absolutely does.

## **The plans under $5 — what you can actually buy today**

On Evoxt's standard network (US, UK, Canada, Germany, Poland, Amsterdam, Tokyo, Malaysia, Australia), only **two plans sit under $5 at list price**:

| Plan | CPU | RAM | Storage | Monthly Transfer | Backup | List Price |
| --- | --- | --- | --- | --- | --- | --- |
| **VM-0.5** | 1 core (up to 6.0 GHz) | 512 MB | 5 GB | 500 GB | Weekly offsite | $2.99/month |
| **VM-0.75** | 1 core (up to 6.0 GHz) | 1 GB | 10 GB | 750 GB | Weekly offsite | $4.99/month |

Both include a weekly offsite backup at no extra cost, IPv6, a private IP for inter-VM traffic, KVM virtualization, and deployment in under 2.5 minutes. There's no hidden bandwidth overage on the included transfer — Evoxt explicitly markets "transparent pricing": if you order the $2.99 plan, you pay $2.99, with no CPU burst surcharges.

The trickier — and more interesting — story is the **VM-1 plan**. It lists at $5.99/month, which puts it just over the line. But Evoxt has a long-running **40% recurring discount coupon** that applies to VM-1 and above. Apply it and VM-1 drops to roughly **$3.59/month**, recurring — meaning the discount sticks for the life of the service, not just the first invoice. That suddenly puts a 2 GB RAM / 20 GB NVMe / 1 TB transfer plan firmly inside the "vps under $5" bracket, and it's the configuration most reviewers actually benchmark.

## **Full Evoxt plan table (Standard network)**

Here is the complete lineup as currently listed on the Evoxt pricing page — every plan, not just the cheap ones, so you can see the upgrade path before you commit. Prices below are list price (before any coupon).

| Plan | vCPU (up to 6.0 GHz) | RAM | Storage | Monthly Transfer | Backup | Price (monthly) | Deploy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 core | 512 MB | 5 GB | 500 GB | Weekly | $2.99 |  [Deploy VM-0.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-0.75 | 1 core | 1 GB | 10 GB | 750 GB | Weekly | $4.99 |  [Deploy VM-0.75](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1 | 1 core | 2 GB | 20 GB | 1000 GB | Weekly | $5.99 |  [Deploy VM-1](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-1.5 | 2 cores | 2 GB | 20 GB | 1500 GB | Weekly | $6.95 |  [Deploy VM-1.5](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-2 | 2 cores | 4 GB | 30 GB | 2000 GB | Weekly | $11.99 |  [Deploy VM-2](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-3 | 4 cores | 4 GB | 30 GB | 3000 GB | Weekly | $14.99 |  [Deploy VM-3](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-4 | 4 cores | 8 GB | 60 GB | 4000 GB | Weekly | $23.99 |  [Deploy VM-4](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-6 | 8 cores | 8 GB | 60 GB | 5000 GB | Weekly | $29.99 |  [Deploy VM-6](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-8 | 8 cores | 16 GB | 80 GB | 6000 GB | Weekly | $47.99 |  [Deploy VM-8](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-12 | 16 cores | 16 GB | 80 GB | 8000 GB | Weekly | $60.95 |  [Deploy VM-12](https://console.evoxt.com/deploy.php?aff=1168) |
| VM-16 | 16 cores | 32 GB | 100 GB | 10 TB | Weekly | $95.99 |  [Deploy VM-16](https://console.evoxt.com/deploy.php?aff=1168) |

A few things worth noting from the table that the marketing copy won't tell you:

- **The CPU tier is identical across all plans.** A VM-0.5 gets the same 6.0 GHz turbo ceiling as a VM-16. The difference is core count, RAM, storage, and transfer — not clock speed. For single-threaded workloads (which is most of what people run on a sub-$5 box), the cheap plan is genuinely the same silicon.
- **RAM is the real bottleneck on the cheap plans.** 512 MB on VM-0.5 is fine for Alpine, a static site, or a tiny Go binary. It's painful for anything that pulls in Node, Python with pandas, or a full LAMP stack. If you're unsure, VM-0.75 at 1 GB is the safer sub-$5 choice.
- **Backups are included free** — weekly, offsite. This is genuinely uncommon at this price point; most sub-$5 providers either charge extra or don't offer backups at all.

👉 If you want to grab a sub-$5 box and the table is enough for you, head straight to 👉 [the Evoxt deploy page](https://bit.ly/EvoXt) and pick a region.

## **Premium and Premium Plus networks — same plans, different routing**

Evoxt runs three network tiers. The plan names and prices above are for the **Standard** tier. There are two paid-network variants worth knowing about if your "vps under $5" use case is Asia-sensitive:

**Premium Network** (Hong Kong, Osaka) — same plan names, same RAM/storage/CPU, but lower monthly transfer allowances (e.g. VM-0.5 drops from 500 GB to 250 GB, VM-1 from 1000 GB to 500 GB). Prices stay the same. This is the one to pick if you specifically need low latency into China via CN2, or into Japan via Softbank/BBIX/JPIX peering.

**Premium Plus Network** (Malaysia Premium) — VM-0.5 lists at $3.49 instead of $2.99, with 150 GB transfer. Everything else is the same. Pick this only if you specifically need MyIX peering into Malaysian ISPs.

For the vast majority of "vps under $5" shoppers, the Standard tier in a US or German region is the right call — cheapest, most transfer, and good peering into NYIX, DE-CIX, AMS-IX.

## **The 40% recurring coupon — how VM-1 actually becomes a sub-$5 plan**

The most useful piece of the Evoxt discount stack is the **40% recurring discount** that applies to VM-1 and above. Recurring is the key word — it's not a first-month teaser. Apply it once and it stays on every invoice for the life of the service.

At list price, the math looks like this:

- **VM-1 at $5.99** with 40% recurring = **≈ $3.59/month**, every month
- **VM-1.5 at $6.95** with 40% recurring = **≈ $4.17/month**
- **VM-2 at $11.99** with 40% recurring = **≈ $7.19/month**

So with one coupon, you go from "only two plans under $5" to "three plans under $5, including a proper 2 GB / 20 GB / 1 TB plan." That changes the value calculation a lot — VM-1 at $3.59/mo is competitive with RackNerd's flash deals and beats Hetzner's CX11 equivalent on transfer, while giving you a clean APAC routing option Hetzner doesn't have.

There's also a smaller **5% discount coupon** that applies to Cloud VMs and dedicated servers, stackable in some checkout flows. Between the two, the 40% recurring is the one worth hunting for.

👉 Want the recurring discount applied automatically? Use 👉 [this Evoxt affiliate link](https://bit.ly/EvoXt) to land on the deploy page with the affiliate parameter pre-attached, then paste the coupon at checkout.

## **Performance: what the benchmarks actually say**

Evoxt publishes its own VM-1 benchmark suite (CPU, memory, disk) on the homepage, with the disclaimer that scores vary by configuration. The more useful independent data comes from VPSBenchmarks, which ran a full performance trial on VM-1 in February 2026. The short version from the trial and from community gist reviews:

- **CPU single-thread**: comfortably above what you'd expect at this price. The 6.0 GHz turbo isn't marketing — under sustained single-thread load, the core holds a high clock in a way that AWS t-series and DigitalOcean basic droplets (capped around 2.2–2.4 GHz base) simply can't match.
- **Memory**: standard DDR4/DDR5 territory for the tier, no surprises.
- **Disk**: NVMe-backed, IOPS in the range you'd want for a small database or a container workload. Not the fastest in the low-end market, but consistent — no wild swings during the trial.
- **Deployment**: under 2.5 minutes from checkout to SSH-able, in line with the SLA claim.

The honest caveat: VPSBenchmarks also flags that Evoxt does **not** include DDoS protection on the base plans, and paid backups are a separate upsell (the free tier is weekly offsite only — fine for most people, not fine if you need daily snapshots).

## **What real users say — the good and the bad**

Aggregating Trustpilot (4-star average across a small sample), HostAdvice reviews, VPSBenchmarks' writeup, and the lower-end hosting subreddits, the picture is consistent:

**The good:**
- Server performance genuinely punches above the price class — this is the most repeated point across reviews.
- Support response in the 4–8 hour range, generally described as helpful when it does arrive.
- 99.99% uptime guarantee, and most long-term users report it being met.
- Crypto-friendly (Bitcoin, Litecoin, Ethereum, USDt Tron) and privacy-light on signup — they ask for very little personal info, which matters if you're the kind of person shopping for a $4 VPS to begin with.

**The bad:**
- One widely-discussed Reddit thread describes a poor refund-handling experience. It's a single data point, but it's the kind of thing worth knowing before you prepay for a year.
- DDoS protection is not included on base plans.
- No daily backup option on the free tier — weekly only.
- The 1 GB transfer "monthly transfer" is generous for the price, but it's measured, and overages on the Standard network are billed at $3/TB.

If you're coming from RackNerd, Hetzner, or VPSDime, Evoxt's trade-off is: **better single-thread CPU and included weekly backups, in exchange for a smaller community and no included DDoS mitigation.**

## **Who should actually buy a sub-$5 Evoxt plan**

After running through the specs and the reviews, here's where Evoxt's under-$5 lineup makes sense and where it doesn't:

**It's a good fit if:**
- Your workload is single-threaded (a bot, a tunnel, a relay, a small API, a static site behind Cloudflare).
- You want a clean APAC exit IP without paying Hong Kong premium prices — the Tokyo and Malaysia Standard regions are surprisingly cheap.
- You value included weekly backups and don't want to bolt on a third-party backup solution.
- You want to pay with crypto and not hand over a pile of KYC docs.

**It's a poor fit if:**
- You need DDoS protection out of the box (look at a provider that includes it, or budget for a fronting proxy).
- You need daily snapshots.
- Your workload is heavily multi-threaded and benefits from many slow cores rather than one fast one — at the sub-$5 tier Evoxt only gives you 1 core anyway, so this is more of a "don't upgrade within Evoxt expecting parallelism" note.
- You need a US/EU provider with a long established track record and a huge community. Evoxt is competent but smaller.

## **How to actually sign up and deploy**

The flow is short. No surprises, no KYC obstacle course:

1. Click 👉 [the Evoxt deploy link](https://bit.ly/EvoXt) — this lands you on the console with the affiliate parameter attached.
2. Create an account with an email and a password. That's basically all they ask for.
3. Pick a plan (VM-0.5 if you just want to poke at it, VM-0.75 for 1 GB, or VM-1 + the 40% recurring coupon if you want the 2 GB sweet spot).
4. Pick a region. For most "vps under $5" use cases, US or Germany on the Standard network is the safe default.
5. Pick an OS — there's a wide selection of Linux distros and Windows templates.
6. Paste the coupon code at checkout if you're on VM-1 or above.
7. Pay by card, PayPal, Bitcoin, Litecoin, Ethereum, or USDt Tron.
8. Wait under 2.5 minutes. You'll get an IP and root credentials in the dashboard.

If you top up account credits, Evoxt will auto-apply them to future invoices — useful if you want to prepay a chunk and forget about it.

## **Payment, billing, and the upgrade path**

Evoxt bills monthly by default, with prepay options up to 3 years. The pricing is **transparent** — no bandwidth overage fees on the included transfer, no CPU burst surcharges. If you outgrow a plan, you don't have to migrate: the VM Control Panel has an Upgrade tab where you can add individual resources:

- Extra IP address: $3/month
- Extra vCore: $3/month
- Extra 1 GB RAM: $2/month
- Extra transfer (Standard): $3/TB, Premium $12/TB, Premium Plus $24/TB
- Paid backup plan: variable, based on VM storage size

This à la carte model is the reason the cheap plans are safe to start on — you can deploy VM-0.5 today and add a second core or a gig of RAM later without redeploying. For a "vps under $5" shopper who isn't sure how much they'll actually need, that's a meaningful de-risking.

## **FAQ — the questions people actually ask**

**Is the 40% recurring coupon still active?**
As of the most recent coupon aggregators (VectorTemplates, HostingCouponSpot, ProxyCoupons, all updated July 2026), the 40% recurring discount on VM-1 and above is still listed as active, alongside a 5% general discount. Coupon lifecycles vary, so paste and verify at checkout before paying.

**Can I really run something useful on 512 MB?**
Yes, but choose your stack carefully. Alpine, Debian minimal, a Go or Rust binary, a static site, a WireGuard tunnel, a small Postgres — all fine. Node, a full LAMP stack, anything Java — no. If you're unsure, take VM-0.75 (1 GB) for an extra $2.

**Does Evoxt offer Windows VPS?**
Yes — Windows templates are available alongside Linux distros. RAM requirements for Windows are higher in practice, so plan for at least VM-1 (2 GB) if you want a usable Windows desktop.

**Is the 99.99% uptime real?**
Most long-term reviews report it being met or close to met. The SLA is a guarantee, not a credit-back policy you should plan around — read the TOS for the actual remedy if it's missed.

**What's the catch with the cheap plans?**
No DDoS protection, weekly-only backups, and a smaller support team than the big US/EU brands. None of those are deal-breakers for the typical "vps under $5" use case, but they're the real trade-offs behind the low sticker.

## **The bottom line**

If you searched "vps under $5" and you've read this far, here's the honest summary. Evoxt is not the cheapest provider in the segment — RackNerd's flash deals sometimes undercut it on absolute price. It is, however, one of the few providers under $5 that combines **a genuinely fast single core, included weekly offsite backups, IPv6, KVM, transparent pricing with no overage surprises, and clean APAC routing**. With the 40% recurring coupon, the VM-1 plan (2 GB / 20 GB NVMe / 1 TB transfer) drops to roughly $3.59/month recurring, which makes it one of the best value configurations in the entire sub-$5 bracket — not just on Evoxt's own lineup, but across the market.

If your workload is single-threaded and Asia-sensitive, deploy in Tokyo or Malaysia on the Standard network. If it's just a generic Linux box, US or Germany is fine. Start on VM-0.5 to test the waters, or jump straight to VM-1 with the coupon if you already know you need 2 GB. Either way, you're getting a server that won't fall over on day one — which is, at the end of the day, the entire point of the search.

👉 [Start here to deploy your sub-$5 Evoxt VPS](https://bit.ly/EvoXt) and remember to paste the recurring coupon at checkout if you pick VM-1 or above.
