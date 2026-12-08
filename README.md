# Bright Data vs IPRoyal: which is cheaper per GB, who gets blocked by KYC, and when does non-expiring traffic beat a $4.00/GB rate? (full price tables)

Bright Data lists residential proxies at $8.00/GB and charges $4.00/GB while its RESIGB50 coupon applies. IPRoyal's pay-as-you-go rate is $7.35/GB, dropping to $5.51/GB if you buy 10 GB in one purchase. Those numbers settle the price question for most people, and they are the easy part. The harder part is access: Bright Data sells residential access to registered companies that pass a human review, while IPRoyal opens an account for anyone with an email address.

Below are current rates for both, the paperwork Bright Data actually asks for, and two places where comparing dollars per gigabyte gives the wrong answer.

> **Quick pick.** Steady scraping volume above roughly 60 GB a month, plus a company entity to sign up with: Bright Data at the coupon rate. 👉 [Check Bright Data's residential plans and apply RESIGB50 at checkout](https://get.brightdata.com/1i6720kvc3fm)
>
> Individual developer, irregular 2–20 GB bursts, no appetite for a compliance review: IPRoyal, even at the higher sticker price.

## Bright Data's proxy plans and what each one costs

Bright Data meters the network four ways: residential by the gigabyte, datacenter by the gigabyte or by the IP, static ISP by the gigabyte or by the IP, and dedicated datacenter per IP. Residential is organised around monthly commitments, and the per-GB rate falls as the commitment rises.

| Plan | Included traffic | Rate | Billing | Start |
| --- | --- | --- | --- | --- |
| Residential, pay as you go | none, prepaid balance | **$8.00/GB** list, **$4.00/GB** with RESIGB50 | prepaid, no minimum | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $499/mo commitment | ~71 GB at list, ~141 GB at the halved rate | $7.00/GB list | monthly minimum | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $999/mo commitment | ~166 GB at list | $6.00/GB list | monthly minimum | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $1,999/mo commitment | ~400 GB at list, ~798 GB at the halved rate | $5.00/GB list, $2.50 with coupon | monthly minimum | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, pay as you go | prepaid | $0.60/GB | prepaid | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, shared | from 10 IPs, 12 tiers | from $14/mo | monthly | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Static ISP, pay as you go | prepaid | $8.00/GB | prepaid | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Static ISP, shared | from 10 IPs, 12 tiers | from $18/mo | monthly | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |
| Dedicated datacenter, per IP | 10 IP minimum, 98 countries | from $1.40/IP/mo | monthly | [Get this plan](https://get.brightdata.com/1i6720kvc3fm) |

Rates are what Bright Data published on its own pages on 14 and 28 November 2026, in USD. The tier labels above describe the commitment level; Bright Data's own plan cards change names and inclusions from time to time, so confirm the current wording on the page before you commit.

The traffic figures are arithmetic from the published rate. $499 at $7.00/GB buys about 71 GB; once the coupon halves the rate to $3.50/GB the same $499 buys about 141 GB, which is the number printed on Bright Data's card. The $1,999 tier runs the same way: roughly 400 GB at $5.00/GB, roughly 798 GB at $2.50/GB.

One detail worth checking at checkout. Bright Data's banner has been read as running RESIGB50 for **3 months**, and a deal tracker that checked the vendor's page on 7 December 2026 quotes the offer as "50% off on residential proxies for 6 months". Whatever the true window, treat the coupon as a discount on your first quarter or two and budget the list rate afterwards.

The $499 commitment only beats pay-as-you-go once you consistently push past about **62 GB a month**, the volume at which $499 stops costing more than the same traffic at $8.00/GB. Under that, you're buying capacity you don't use.

## Who can actually buy Bright Data residential

Bright Data does not sell residential access to walk-up customers. Signup runs through a human review: a registered company name, a corporate email address on that company's domain, and a written description of what you intend to scrape. The review can escalate to a video call and a government-issued ID for the account owner. Bright Data says the process usually takes up to two business days.

Have these ready before you start:

- Company registration details, matching the name on your payment method.
- An email on the company domain, not a free mailbox.
- One short paragraph on target sites, request volume, and why residential IPs are needed rather than datacenter.
- The account owner's ID, and 20 minutes for a call if it's requested.

The review is the reason Bright Data can sell into regulated procurement at all. It advertises 50,000+ customers, points to a 2024 US federal court ruling in its favour in a scraping suit brought by Meta, and states GDPR and CCPA compliance with residential IPs sourced from users who opt in through partner apps and are rewarded for it. None of that helps a solo developer who just wants 5 GB to test a scraper.

IPRoyal's rotating residential pool asks for an email address and nothing more. Its static ISP product runs an automated identity check through iDenfy. If you're an individual, that difference decides the purchase before price gets a vote.

## Where the per-GB math breaks down

**Rollover.** Bright Data's monthly plan commitments don't roll over. Whatever you don't burn in a billing cycle is gone at the end of it. IPRoyal's purchased gigabytes never lapse, which is the single most useful thing about it for irregular work.

Run the numbers on a realistic month. Suppose your scrapers pull 30 GB in a busy month and 8 GB in a quiet one. On the $499 commitment you pay $499 either way: **$16.63/GB** in the busy month and **$62/GB** in the quiet one. The same 30 GB on Bright Data pay-as-you-go at $4.00/GB costs $120, and the 8 GB month costs $32. Commitments reward predictability, and they punish everyone else.

IPRoyal's 10 GB block at $5.51/GB costs $55.10 and sits in your account until you spend it. Compare that with $4.00/GB at Bright Data and Bright Data is cheaper per gigabyte on paper, but only if the gigabytes get used inside the billing window.

Bright Data's page doesn't state an expiry rule for pay-as-you-go balances, so if you plan to prepay a large amount, ask support in writing before you do. 👉 [Start a Bright Data account here](https://get.brightdata.com/1i6720kvc3fm) if you already know your monthly volume and it's above the commitment threshold.

## Pool size, geographic targeting, and session length

|  | Bright Data | IPRoyal |
| --- | --- | --- |
| Claimed pool | 400M+ IPs, 195 countries | 64M IPs |
| Geo targeting | country, state, city, ZIP (US), ASN, carrier | country, state, city |
| Sticky sessions | no fixed cap, released after 5 idle minutes | up to 7 days, unlimited concurrency |
| Traffic expiry | plan traffic doesn't roll over | never expires |
| Signup | registered company, human review | email address |
| Protocols | HTTP, HTTPS, SOCKS5 via Proxy Manager | HTTP, HTTPS, SOCKS5 |
| Payment methods | cards, PayPal, Payoneer, Alipay, Google Pay, wire, AWS Marketplace, Azure | cards, PayPal, Google Pay, Apple Pay, Alipay, crypto |

Pool numbers are vendor claims on both sides and nobody has audited them. Bright Data says 400M+ across 195 countries; one independent tracker reads that figure at 150M. IPRoyal says 64M, another tracker reads 34M. Proxyway's 2026 market research puts the median advertised pool across the industry at 54M, which is a useful yardstick: Bright Data's headline number is several times the median, and you should treat it as a scale signal rather than a guaranteed count of fresh IPs on your target site.

Targeting is the more concrete difference. Bright Data goes down to ZIP code in the US, plus ASN and carrier, which matters for ad verification, local pricing checks, and anything that filters by network rather than by city. IPRoyal stops at city level.

Session behaviour flips the other way. IPRoyal holds a sticky session for up to 7 days with unlimited concurrency, which suits long-lived logged-in workflows and account management. Bright Data offers rotating and sticky sessions with no fixed maximum, released after 5 idle minutes. Five minutes of silence is easy to hit if your job queues between batches.

## Speed and success rate: claims, not benchmarks

Bright Data advertises a 99.95% success rate with about 0.7 s response times, and its pricing FAQ goes as high as 99.99%. IPRoyal advertises 99.4% success with 0.5 s responses and 99.9% uptime. Both are self-reported.

The only third-party comparison in circulation comes from BestProxyFinder, relayed through IPRoyal's own blog: 97–98% for Bright Data residential against 97% for IPRoyal on high-end servers. The sample size and testing method aren't published, so treat it as directional at best. Numbers from 2023 benchmark runs don't describe either network today and shouldn't enter the decision.

## Unblocker and scraping tools

Bright Data's Web Unlocker bills **$1.50 per 1,000 requests**, includes 5,000 free credits a month shared across its scraping APIs, and ships with full browser rendering and CAPTCHA handling. Scale tiers drop the overage rate to $1.30, $1.10, and $1.00 per 1,000. IPRoyal's Web Unblocker runs **$1.00 to $0.70 per 1,000** on a volume ladder.

Per-request pricing and per-GB pricing aren't directly comparable, because the cost depends on average page weight. The practical split: if your targets need JavaScript rendering or sit behind CAPTCHA, Bright Data's included browser does the work inside the request price, and paying $1.50 is reasonable. If you're pulling light HTML at volume and handling rendering yourself, IPRoyal's ladder is cheaper.

## Who should not buy Bright Data

- **Individuals and hobby projects.** The residential review will stop you, and there's no workaround worth chasing.
- **Sporadic low volume.** Under ~60 GB a month, a monthly commitment wastes money, and the coupon only postpones that.
- **Anyone paying in crypto.** It isn't among Bright Data's listed payment methods; IPRoyal accepts it.
- **Workflows that need one IP for days.** IPRoyal's 7-day sticky sessions are the better fit.
- **Buying an unblocker purely on price.** At light page weights, $1.00/1K beats $1.50/1K.

Note on IPRoyal's "$1.75/GB" headline: that rate requires a custom subscription starting at **10 TB**. It is not the rate you'll pay for 20 GB, and any comparison that presents it as the standard price is misleading.

## FAQ

**Can an individual sign up for Bright Data residential?**
No. Residential access requires a registered company, a corporate email, and a human review that can include a video call and government ID. Datacenter and other product lines have their own signup rules; check before assuming the same gate applies.

**Does Bright Data's traffic expire?**
Monthly plan commitments don't roll over, so unused traffic is lost at the end of each billing cycle. The page doesn't state an expiry rule for pay-as-you-go balances.

**Is there a free trial?**
Bright Data gives $2 in proxy trial credit for 7 days, but residential access still requires passing KYC first, and fees are generally non-refundable. IPRoyal advertises a free trial subject to eligibility checks, though at least one comparison tracker lists no free trial for it, so confirm with support before you count on it.

**How long can a sticky session last on each?**
IPRoyal: up to 7 days, unlimited concurrency. Bright Data: no fixed maximum, with the session released after 5 idle minutes.

**Which is cheaper right now?**
At the coupon rate, Bright Data: $4.00/GB against IPRoyal's $7.35/GB pay-as-you-go, or $5.51/GB at the 10 GB tier. At list price, IPRoyal is cheaper at most volumes, since $7.35/GB undercuts Bright Data's $8.00/GB.

## How to decide

Match your situation to one line and stop reading:

- **Company entity, 60 GB+ a month, steady targets** → Bright Data residential on the $499 tier or pay-as-you-go, with RESIGB50 applied while it lasts. 👉 [Open a Bright Data account and start the verification](https://get.brightdata.com/1i6720kvc3fm)
- **Needing ZIP or ASN targeting, or an unblocker with browser rendering** → Bright Data, same entry point.
- **Individual, irregular volume, or crypto payment** → IPRoyal.
- **Long-lived sessions on one IP** → IPRoyal's 7-day sticky sessions.
- **Light-page unblocking at volume** → IPRoyal's per-request ladder.

Two things to confirm before you pay Bright Data: that your company documents and corporate email are ready to submit together, since a mismatch between payment details and company name is a common reason reviews stall, and that RESIGB50 still applies to the plan you've chosen and for how long. Everything else on this page is published pricing you can check against the plan cards in a couple of minutes.
