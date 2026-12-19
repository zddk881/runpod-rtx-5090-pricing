# RunPod RTX 5090 pricing: what each tier actually costs, why the $0.69 rate may be unbookable, and how it stacks up against Vast.ai, Salad and other GPU clouds

As of December 13, RunPod lists the RTX 5090 at three rates: **$1.39 per GPU-hour** on-demand in Secure Cloud, **$0.69** in Community Cloud, and **$1.89 per hour** as a serverless Flex worker ($0.000525 per second, billed by the second). But only two of those were actually bookable today: the $0.69 Community tier showed no stock in RunPod's own listing data at our reading, while the Secure tier was in stock at medium levels.

RunPod is an AI developer cloud that rents GPU pods in two tiers: Secure Cloud, hosted in RunPod-run data centers, and Community Cloud, hosted on vetted third-party machines. The RTX 5090 config is 32 GB VRAM on the Blackwell architecture, PCIe.

> **Quick pick:** if you want to rent a 5090 on RunPod today, plan around the **$1.39 Secure Cloud rate**. Billing is per-second, data egress is free, and there is no fixed minimum deposit. The widely-quoted $0.69 Community rate exists on the price list but had no stock at the December 13 reading.
>
> 👉 [Check the current RTX 5090 rates and stock on RunPod](https://www.runpod.io/pricing?ref=9vs4cwnv)

## The three rates side by side

| Tier | What it is | Price | Billing | Book it |
| --- | --- | --- | --- | --- |
| Secure Cloud | RunPod-run data centers | **$1.39/GPU-hr** | On-demand, per second | [Rent the RTX 5090 Secure pod](https://runpod.io?ref=9vs4cwnv) |
| Community Cloud | Vetted third-party hosts | **$0.69/GPU-hr** | On-demand, per second | [See if the Community 5090 is back in stock](https://runpod.io?ref=9vs4cwnv) |
| Serverless (Flex worker) | Autoscaling workers, scales to zero | **$1.89/hr** ($0.000525/sec) | Per second of active work | [View serverless pricing details](https://www.runpod.io/pricing?ref=9vs4cwnv) |

All three figures are list prices read on December 13 from RunPod's public listing data, cross-checked across several independent price trackers that read the same API and agree. Storage and data transfer come on top of the GPU rate, which the next sections cover.

## The $0.69 price everyone quotes, and the catch

Most articles about RunPod RTX 5090 pricing lead with $0.69. It is a real list price, and one 24-provider tracker ranks RunPod #17 of 24 using it. What those articles rarely say: at the December 13 reading, RunPod's own listing reported **no stock on the Community tier**. The Secure tier was marked available, with stock levels described as medium.

Practically, that means the Community rate functions as a floor you can sometimes catch rather than a rate you can count on. If your comparison article says $0.69 and you click through expecting to book it, you may find nothing to deploy. Stock on Secure pods also churns; one availability tracker recorded 763 restock events over 24 days, with individual slots typically staying open around 20 minutes before someone grabs them. If a Secure pod shows up in a European region, book it when you see it.

Also worth knowing: RunPod does not price the RTX 5090 by region, and the Secure configs sit only in **five European regions** (EU-CZ-1, EU-RO-1, EUR-IS-1, EUR-IS-2, EUR-NO-1), each a single 32 GB PCIe card. The bundled CPU and RAM differ between listings; one tracker reads 15 vCPU / 31 GB, another 9 vCPU / 35 GB, so check the pod details at deploy time rather than assuming one spec.

## The serverless rate has been creeping up

The Flex worker rate for the 5090 is **$1.89/hr** today. It was $1.58 before late October, $1.79 from October 30, and $1.89 by November 13. That is roughly a 20% increase in about two months, and it has held at $1.89 through December 13.

This matters if you are building serverless inference on the 5090 specifically. Serverless pricing is not contractual, so budget for it to move again. On the upside, workers scale to zero between requests, so for spiky traffic you pay nothing while idle, which can offset a higher hourly rate compared to a pod left running overnight.

## The rest of the bill: storage, stopped pods, egress

The GPU rate is only part of the invoice. RunPod's terms, checked against its own documentation:

- **Per-second billing** on running pods. A 40-minute job costs 40 minutes.
- **No fixed minimum deposit.** Your balance just needs to cover at least one hour of the pod you pick. A minimum purchase amount is not published.
- **Data egress is free**, which is unusual for cloud GPU providers and worth a lot if you pull trained models or large outputs off the pod.
- **Container disk: $0.10/GB/month.** **Volume disk: $0.10/GB/month while running, $0.20/GB/month while stopped.** **Network volumes: $0.07/GB/month under 1 TB, $0.05 over 1 TB, $0.14 for the high-performance tier.**
- **When you stop a pod, you pay storage only.** The container disk is erased and stops billing. The volume disk bills at double the running rate, and network volumes continue at their usual rate.

That last row is where people get surprised. A 500 GB network volume holding model weights and a dataset runs about $35/month, and it is the one cost that continues while nothing is running. Volume disk on a stopped pod billing at $0.20/GB/month is the other trap; move anything long-term to network storage and stop pods you are not using.

## How $1.39 compares to other providers

Tracking pools differ, so take any single "market lowest" claim with care. A 24-provider tracker's lowest figure is Salad Cloud at $0.22; a marketplace-focused tracker puts Vast.ai's floor at $0.40 across 199 verified offers; a five-provider datacenter-focused comparison finds HyperAI cheapest at $0.35 and a market median of $1.29, which puts RunPod 7.8% above that median.

| Provider | Lowest listed RTX 5090 rate | Notes |
| --- | --- | --- |
| Salad Cloud | $0.22 | Lowest in the widest tracker; other trackers read it between $0.10 and $0.60 |
| HyperAI | $0.35 | Cheapest in a five-provider datacenter-focused comparison |
| Vast.ai | $0.40 | Marketplace lowest across 199 verified offers; $0.49 on a second tracker |
| Lium | $0.50 | Marketplace lowest, 15 secure nodes |
| Spheron | $0.50 (spot) | On-demand is $1.79, up 129.5% in 30 days |
| OpenRelay / SwissGPU | $0.58 | Single-card listings |
| Runcrate | $0.72 | Billed per second |
| Daytona | $1.29 | GPU rate only; CPU, memory and disk billed separately |
| RunPod | $0.69–$1.39 | Community tier unbookable on Dec 13; Secure tier in stock |

Two things explain the spread. Marketplace-style providers (Vast.ai, Salad, Lium) aggregate individual hosts, so their floor prices are often one specific machine somewhere, without a guarantee the same rate or even the same hardware is available when you search. Datacenter-run offerings like RunPod's Secure tier trade a higher rate for consistent supply: RunPod reported the 5090 in stock on **26 of the last 30 daily checks** since November 14, with four out-of-stock days. Cheaper rivals have their own volatility; Spheron's on-demand rate rose 129.5% in 30 days.

If your priority is the lowest possible number and you're willing to hunt, the marketplace providers are cheaper on paper. If you need the card to be there when your pipeline runs, the premium buys reliability.

## Is the 5090 worth the premium within RunPod?

RunPod's own Secure tier rates for nearby cards: **RTX 3090 24 GB at $0.50**, **RTX 4090 24 GB at $0.89**, **L40S 48 GB at $1.09**, **A100 PCIe 80 GB at $2.09**, and RTX PRO 6000 96 GB at $2.69. The 5090 at $1.39 sits between the L40S and the A100.

Measured inference numbers from RunPod's September benchmark (Qwen2.5-7B on vLLM, one request per second) put the trade-off in concrete terms: the RTX 5090 decoded at 101 tokens per second per user at $2.24 per million output tokens, the RTX 4090 did 61 tok/s at $1.72, and the RTX 3090 did 50 tok/s at $1.18. So the 4090 is cheaper per token, while the 5090 is about 65% faster per user and gives you 32 GB instead of 24 GB of VRAM. If you're optimizing cost per million tokens at low concurrency, the 4090 is the better deal. If you're iterating interactively and want the headroom, the 5090's premium buys real time back.

## Who RunPod's 5090 suits, and who should look elsewhere

RunPod fits you if you want a datacenter-hosted card with predictable availability, per-second billing so short jobs aren't rounded up, free egress for pulling large artifacts, and serverless deployment when you're ready to serve. Those terms are verified, and they're the practical reasons to pay $1.39 over a $0.40 marketplace listing.

Look elsewhere if you're price-first and batch-tolerant: marketplace providers undercut RunPod by 50% or more when you can find a verified offer that fits, and you accept the variability that comes with it. Also reconsider if you need the GPU outside Europe; the Secure 5090 configs only exist in five European regions.

**Final rules before you book:**

1. Need a 5090 today? Book Secure Cloud at $1.39/hr, and grab a pod when stock appears; slots move fast.
2. Batch or spiky inference? Serverless at $1.89/hr scales to zero, but budget for the rate to change; it's risen 20% in two months.
3. List prices move and stock is day-to-day, so confirm the rate and region on the checkout page before deploying.

👉 [Rent an RTX 5090 on RunPod](https://runpod.io?ref=9vs4cwnv)
