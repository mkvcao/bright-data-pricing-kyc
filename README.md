# Bright Data pros and cons: is $8/GB worth it, does the half-price promo last, and who actually clears KYC? (plans, real per-page costs, alternatives)

Bright Data is the strongest proxy and unblocking platform in independent testing, and it prices and gates itself accordingly. Residential traffic runs about $8/GB pay-as-you-go, the 50% discounts you see on the pricing page last three months and then your effective rate roughly doubles, and since 7 July 2026 residential access has been open only to registered companies that pass a human-reviewed KYC check.

Three things decide whether the rest of this article matters to you: your targets, your entity type, and your volume. What follows is what you're buying, what the invoice looks like after the promo window closes, and which of the eight products you can safely ignore.

> **Most readers take one of two paths.** A registered company scraping defended targets at volume, able to wait a day or three for approval, should look at a residential monthly plan ($499 for 141GB is the usual first step) or Web Unlocker at $1.50 per 1,000 successful requests if you'd rather not manage proxies at all. Individuals, hobby projects, and teams that need residential IPs today are the wrong customer, and the KYC wall will stop them regardless. 👉 [check current Bright Data plans and pricing](https://get.brightdata.com/1i6720kvc3fm)

## Product lines and verified entry pricing

Each proxy network follows the same shape: pay-as-you-go, then three monthly commitments at $499, $999 and $1,999 with lower unit rates, then custom enterprise pricing above that. Managed products bill on their own units, which is why the numbers below can't be compared to each other directly.

| Product line | Entry price | Billing unit | Best for | Link |
| --- | --- | --- | --- | --- |
| Residential, pay-as-you-go | ~$8/GB | per GB | Testing, spiky volume, no commitment | [Start residential pay-as-you-go](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $499/mo | 141GB (~$3.54/GB) | monthly minimum | Steady mid-volume collection | [Check the $499 residential tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $999/mo | 332GB (~$3.01/GB) | monthly minimum | Multi-market work with heavy rotation | [Check the $999 residential tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $1,999/mo | 798GB (~$2.51/GB) | monthly minimum | High volume; sales quotes above this | [Check the $1,999 residential tier](https://get.brightdata.com/1i6720kvc3fm) |
| ISP (static residential) | from $1.3/IP | per IP, monthly | Long sessions, ad verification, QA; no KYC needed | [Compare the ISP proxy tiers](https://get.brightdata.com/1i6720kvc3fm) |
| Data center, dedicated | 10 IPs $22/mo; 1,000 IPs $1,300/mo | per IP, monthly | Sites without heavy anti-bot, whitelisting | [See dedicated data center pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Data center, shared | 10 IPs $14/mo; 1,000 IPs $900/mo | per IP, monthly | Cheapest entry for plain high-volume requests | [See shared data center pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker | $1.50/1K successful requests | per successful request | Cloudflare and DataDome-hardened pages | [Check Web Unlocker pricing](https://get.brightdata.com/1i6720kvc3fm) |
| SERP API | from $1/1K requests | per request | Search results, where residential is blocked | [Check SERP API pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Scraper APIs | from $0.75/1K records (list $1) | per record | Ready-made structured data from major domains | [Check Scraper API pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Browser API | from $5/GB | per GB | Full browser automation on protected sites | [Check Browser API pricing](https://get.brightdata.com/1i6720kvc3fm) |

One allowance applies across the data center network: the fair-use policy caps each IP at 100GB per month, for shared and dedicated IPs alike, and anything above that is billed as overage. The residential network carries more than 400 million IPs across 195 countries, and that figure is Bright Data's own published number rather than an independently audited one. ISP and data center each hold 1.3 million-plus IPs. All three proxy types support HTTP, HTTPS and SOCKS5.

## The pros that actually hold up under testing

**Scale and geo precision are real.** Residential targeting goes down to country, state, city, ZIP code and ASN, which is the difference between "US traffic" and "the three metro areas where our retail partner operates." Proxyway's 21-day benchmark sent 1.2 million requests through the residential pool and got back 885,512 unique IPs, 98.59% of them classified as residential, so the pool rotates widely rather than cycling a small set of overused addresses.

**Web Unlocker is the best-measured unblocking product among the majors.** In an 11-provider benchmark it posted 98.44% success against protected targets, and independent measurements put it around 95–98% against Cloudflare Turnstile and DataDome. Nobody tracked has measured higher.

Raw residential proxies are a different picture, and the gap matters. Proxyway's March 2024 test is the most recent citable real-target benchmark: Amazon returned 96.75% success, Instagram 72.50%, and Google wasn't tested because Bright Data blocks Google traffic on the residential network and routes it to SERP API instead. The headline 98.96% global and 99.14% US success rates from that test measure connections to a global CDN, not to protected pages. Averaged across Amazon and Instagram, the real-target figure was 84.63%.

**Latency is the weak spot in recent data.** ProxyPerf's October 2026 measurement ranked residential reliability at 98.3%, fifth of 13 providers, and latency at 3.0 seconds, last of 13. Stability is fine; speed isn't a selling point.

**The breadth is worth something.** Proxies, Web Unlocker, Browser API, SERP API, Scraper APIs, Scraper Studio, Datasets and Data Firehose sit under one contract, one KYC review and one invoice. If your pipeline needs a proxy layer plus a managed unblocker plus a couple of ready-made scrapers, consolidating beats stitching three vendors together and reconciling three billing systems.

**Compliance and support carry the enterprise case.** Mandatory KYC and business-use vetting are stricter than any rival's, which is the point: it's the paperwork that lets a regulated buyer sign off. Support runs 24/7, and on G2 the responsive-support theme appears in 69 reviews while API and workflow integration appears in 25. Reviewers also report the team is generous with billing credits when a charge is disputed, which partly offsets the success-based billing quirks below.

## The cons: money, gates, and terms

### The invoice after the promo ends

At list price, residential is about $8/GB. For context, Proxyway's 2026 market research puts the median for a 5GB residential package at $3.75/GB. A 50% code drops you to roughly $4/GB, and that's the number most reviews quote.

The code lasts three months. On the $999 plan the promo rate is $3/GB, which buys 332GB. After the promo the rate doubles to $6/GB, so the same $999 covers roughly 166GB, and holding 332GB means moving up to the $1,999 plan. Budget on the post-promo figure, not the promo one, or your second quarter will look nothing like your first. 👉 [compare the residential tiers and current per-GB rates](https://get.brightdata.com/1i6720kvc3fm)

Volume matters more than the discount at the low end. The $499 plan is a monthly minimum, so at list rates you need roughly 60GB a month before it beats paying $8/GB as you go.

**Web Unlocker isn't automatically the expensive option.** At $1.50 per 1,000 successful requests, raw residential at $8/GB is cheaper for 1,000 pages as long as those pages average under about 190KB. Small, simple pages belong on raw proxies; the unlocker earns its fee when targets fight back.

**Failed requests can bill.** Web Unlocker charges only for successful requests by default. Enable custom headers or cookies and Bright Data's documentation says you're billed for failures too.

**Per-record products have no ceiling.** In December 2025 a single uncapped dataset scrape returned 682,000 records and a $1,023 bill for StationX's Nathan House. Bright Data refunded it, though by his account nothing in the terms required that. Separately, a user burned a 900,000-request allocation in 23 days and absorbed roughly $300 in surprise overage. Set spend limits before your first large job, not after.

G2 reviewers echo the pattern: six reviews call the platform expensive for smaller customers, five call the pricing structure hard to predict.

### The KYC gate costs days, not minutes

Residential access has required KYC since 7 July 2026, and it's limited to registered companies. You sign up on behalf of the company with a corporate email domain; Gmail and Outlook addresses aren't eligible. Every request is reviewed by Bright Data's compliance team, and approval is never automatic or instant.

Timelines differ by source. PCMag reports 1–2 business days, webscraping.cc reports up to three, and freelancers may be asked to join a video call. Plan for 1–3 business days and start before you schedule a launch.

There's no test-account loophole. When PCMag hit a certificate error trying the Chrome extension, the company's response was that trial accounts need KYC as well, no exceptions. One G2 reviewer sums up the sentiment: "KYC threshold needs to be relaxed."

Zones created on or before 7 July 2026 were retired in two waves during November 2026, with ISP proxies offered as the migration path for customers who didn't complete verification. If you're inheriting an older residential setup, check its status before you build on it. 👉 [start the signup and KYC review before you plan a launch](https://get.brightdata.com/1i6720kvc3fm)

### Restrictions that live in the terms and docs

**Login-gated scraping is forbidden outright.** For a lot of teams this is a hard dealbreaker at any price, and one user described it as "impossible" in practice.

**Google is off-limits on the proxy networks.** Residential traffic to Google gets bypassed, and targeting Google through data center or ISP proxies returns an error. SERP API is the sanctioned route, billed from $1 per 1,000 requests.

**Mobile proxies no longer appear on the product or pricing pages.** PCMag listed their discontinuation as one reason it dropped a star. Whether any legacy access survives is a question for sales, not something to count on.

**The uptime claim is looser than it sounds.** Bright Data advertises 99.99% network uptime; its own SLA from May 2026 promises "commercially reasonable efforts" toward 99.9%.

**IP quality varies by geography.** Across 20,000 IPQualityScore checks, addresses averaged a fraud score of 44.52 globally and 71.76 in the US, with 47.52% detected as proxies. Test your own URLs, locations and IP types before scaling a plan.

**PCMag cut a star over data practices.** Its November 2026 review cites revised user-data logging and the sale of publicly available personally identifiable information, which contradicted an earlier statement that the company doesn't sell personal information. Bright Data's response: the clause covers information already public on the web, affected individuals are notified and can request removal, and the company complies with GDPR and CCPA. Procurement and legal teams should read that section themselves.

**The console takes learning.** Eight products with eight billing models is a real onboarding cost. G2 reviewers mention recurring bugs (8), difficulty customizing scrapers and datasets for uncovered domains (7), and login friction including deactivation after long inactivity (7).

## Who should buy, and who should walk away

Buy it if you're a registered company scraping genuinely defended targets at commercial volume, you can absorb a premium of roughly double the market median per GB, and a 1–3 day onboarding delay doesn't break a deadline. It also fits teams that need proxies, unblocking and ready-made datasets under a single compliance review.

Walk away if you're an individual or freelancer without a registered company, since residential is closed to you. Skip it for hobby projects and one-off jobs where $8/GB buys capability you'll never use. Skip it if you need residential IPs this afternoon. Skip it if your use case depends on logged-in sessions. And skip it if your targets are plain public pages, where a budget provider at a quarter of the per-GB price delivers the same result.

## How it compares on verified numbers

| Provider | Advertised residential pool | Entry residential rate | Where it fits |
| --- | --- | --- | --- |
| Oxylabs | 175M+ IPs | $6/GB (up to 5GB) | Closest peer on capability; PCMag's enterprise Editors' Choice on stronger privacy protections and better value; dedicated data center 1,000 IPs at $1,200/mo, shared 1,000 at $750/mo |
| Decodo | 115M+ IPs | $4/GB pay-as-you-go | Cheaper entry with a 14-day money-back window; residential, ISP, data center and mobile |
| Proxy-Seller | 47M+ IPs across 220+ locations | $3.5/GB | Mid-market pricing with human support |
| Scrapfly | Not disclosed in benchmark | Free tier, no card | One clean API for hard targets without an enterprise console or KYC wall; around 99% and first overall in Scrapeway's July 2026 benchmark |
| Webshare, Evomi | Varies | 2–4x below Bright Data per GB | Undefended targets, where the per-GB saving is real |

The comparison that matters isn't cost per gigabyte. It's cost per delivered page, which folds in retries, failures and the engineering time spent nursing a cheaper network through a defended site.

## FAQ

**How long does Bright Data's KYC take?**
PCMag reports 1–2 business days; webscraping.cc reports up to three. Freelancers may be asked for a video call, and approval is never automatic. Apply with a corporate email domain on behalf of a registered company.

**How much does the price rise when the promo ends?**
The 50% code runs three months. On the $999 plan, $3/GB for 332GB becomes roughly $6/GB, so the same $999 buys about 166GB. Pay-as-you-go returns to about $8/GB.

**Can it scrape Instagram or Google?**
Instagram returned 72.50% success in Proxyway's March 2024 test, so expect retries and budget for them. Google is blocked on residential and denied on data center and ISP; use SERP API instead, from $1 per 1,000 requests.

**Is the $499 plan enough?**
It covers 141GB at roughly $3.54/GB, which suits steady mid-volume collection. Below about 60GB a month, pay-as-you-go at list rates is cheaper than the $499 minimum.

**Is there a free trial or refund?**
There's a $2 credit, plus $5 once you add a payment method, and Bright Data matches your first deposit up to $500. That's a trial credit, not unlimited free usage. Don't count on a standing money-back guarantee; disputes are handled case by case, and users report support being generous with billing credits. Crypto and anonymous payment aren't accepted, but cards, PayPal, wire, AWS Marketplace, Alipay, Google Pay and Payoneer are.

## Picking a plan without overpaying

Match the product to the target, not to the biggest number on the pricing page. Undefended public pages at modest volume: data center shared IPs at $14 for 10, or a cheaper vendor entirely. Hardened pages behind Cloudflare or DataDome: Web Unlocker at $1.50 per 1,000 successes, where failure costs you nothing by default. Multi-market residential work at steady volume with a registered company behind you: the $499 or $999 residential tier, chosen on your post-promo budget rather than the promo rate. Google results: SERP API. Sessions that must hold an IP for hours: ISP proxies, which skip KYC altogether.

Two things to do before you pay. Start KYC first, because 1–3 business days sits between you and any residential zone. Then set a spend limit and billing alerts in the account, since the two most expensive stories here, $1,023 for an uncapped dataset job and $300 in overage after 23 days, both came from meters nobody capped in advance.

👉 [check current Bright Data pricing and start with the tier that matches your volume](https://get.brightdata.com/1i6720kvc3fm)
