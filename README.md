# Firecrawl Review: Is $19/Month Enough? What 1 Credit Buys, Which Sites Fail, and Which Plan You Actually Need (Full Pricing Table)

Firecrawl turns a URL into clean Markdown or schema-shaped JSON for AI pipelines, and a basic page costs 1 credit. That makes the free tier's 1,000 monthly credits and Hobby's 5,000 credits ($19/month, or $16/month billed annually) genuinely useful for ordinary public pages: GitHub, YouTube, docs sites and product pages come back at the base rate. Two things complicate that picture. Instagram, LinkedIn and Reddit are refused by policy on every plan, google.com fails on every plan, and on the smaller tiers a 100-requests-per-minute ceiling turns a 30-page batch into a partial failure that still bills.

What follows is the full six-tier price table, what each credit actually buys (including the JSON surcharge most comparisons skip), an independent 20-domain benchmark, and the four places where the bill runs away from you.

> **Short version:** individuals and small teams want Hobby. It's 5,000 credits, 5 concurrent browsers, 100 requests/minute, $19 monthly or $16 annual. Teams pulling 100,000 pages a month, or needing 500 requests/minute, start at Standard ($99 monthly, $83 annual). 👉 [Check current Firecrawl plans and pricing](https://firecrawl.link/frvps)

## All six Firecrawl plans, side by side

The pricing page carries an effective date of September 4, 2026, and the plan cards, the pricing table and the billing docs list the same six tiers at the same numbers. The annual column is the same plan billed yearly, displayed per month.

| Plan | Monthly | Annual (per month) | Credits / month | Concurrency and rate limit | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 1,000, refreshed monthly, no card | 2 concurrent browsers, 10 requests/min | [Start on the free tier](https://firecrawl.link/frvps) |
| Hobby | $19 | $16 | 5,000 | 5 browsers, 100 requests/min | [Get Hobby](https://firecrawl.link/frvps) |
| Standard | $99 | $83 | 100,000 | 25 browsers, 500 requests/min | [Get Standard](https://firecrawl.link/frvps) |
| Growth | $399 | $333 | 500,000 | 50 browsers, 5,000 requests/min | [Get Growth](https://firecrawl.link/frvps) |
| Scale | $749 | $599 | 1,000,000 | 100 browsers, 10,000 requests/min | [Get Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Custom | Custom concurrency, SSO, zero data retention, SLA | [Ask for an Enterprise quote](https://firecrawl.link/frvps) |

Standard is the tier Firecrawl marks as recommended on its own pricing page.

Unit economics, since credits are just pages on a basic scrape. Hobby billed monthly is $3.80 per 1,000 pages. Scale billed annually is about $0.60 per 1,000 pages. Annual billing cuts roughly 16% off Hobby through Growth, and about 20% off Scale.

Running dry mid-month doesn't force an upgrade. Extra credits are sold in $5 packs, and the pack size scales with the plan: 1,000 credits on Hobby, 2,000 on Standard, 2,500 on Growth, 5,000 on Scale. You set a monthly cap as a multiple of $5, and entering 0 turns top-ups off entirely.

Two billing details matter before you size anything. A scrape that returns no result isn't charged, but a page that answers with a 403 or 404 is still delivered to you and costs 1 credit. And a crawl submitted with an explicit `limit` gets a pre-flight credit check against your balance, so a large crawl can be refused with a 402 before it starts instead of dying halfway.

## What one credit actually buys

The base rate of 1 credit per page applies only to plain scraping and crawling. Everything else adds on top.

| Action | Credits |
| --- | --- |
| Scrape or crawl, basic page | 1 per page |
| Map | 1 per call |
| Search | 2 per 10 results, rounded up, plus 1 per page scraped |
| JSON, question or highlights format | +4 per page (5 total) |
| PDF parsing | +1 per PDF page |
| Zero Data Retention | +1 per page |
| Enhanced proxy | +0 |
| Audio, video, prompt-injection check, PII redaction | +4 each |
| Interact | 2 per browser minute (code), 7 (prompt), one-minute minimum |
| Monitor | 1 per page per check; 7 flat on the deterministic engine |
| Agent | Dynamic; 5 free runs a day; `maxCredits` defaults to 2,500 |

Three line items account for most billing surprises.

**Structured output costs 5 credits per page, not 1.** Requesting JSON, a question format or highlights adds 4 credits to every page. One endpoint-comparison page in Firecrawl's own docs still describes JSON mode as "1 credit per page" and "fixed, predictable," which contradicts the pricing page and the billing docs. Budget at 5. G2 reviewers who use the feature describe it at 5 as well.

**Search bills twice.** You pay 2 credits per 10 results, rounded up, so 11 results cost 4. Then you pay 1 credit for each result page you actually scrape. A 20-result search with every page scraped is 24 credits.

**Interact bills by the minute, not by the action.** Playwright code sessions cost 2 credits per browser minute. Prompt-driven sessions cost 7. There's a one-minute minimum, so the cheapest possible Interact call is 2 credits and the cheapest prompt call is 7. Prompt mode is 3.5× the code price for the same wall-clock session.

Firecrawl's own pages disagree in four more places, and it's worth knowing which document is the more specific one:

- **Map:** the pricing page header says 1 credit per call, a table on that same page says 1 per page, and the billing docs say 1 per call. Treat it as 1 per call; the billing docs are the operational reference.
- **Rollover:** the pricing page says credits roll over on Scale and Enterprise. The billing docs narrow it to annual Scale (one month) and annual Enterprise (two months), and state that unused plan credits don't roll over by default. Assume no rollover unless you're on an annual Scale or Enterprise contract.
- **Concurrency label:** the plan table says concurrent browsers, the plan cards say concurrent requests. Same number either way.
- **Local business data:** a lead-enrichment FAQ prices a "Maps" call at 5 credits; that item doesn't appear on the pricing page at all.

## The independent benchmark: 66.5% success, 14th of 15

ScrapingTest published a multi-domain audit on October 28, 2026 that is the most useful public data point on Firecrawl's real-world hit rate. The method: the `/v1/scrape` endpoint with Markdown output on the Hobby plan billed annually ($16/month at the time, $0.00533 per credit), 30 trials per domain with up to 5 requests in flight, then 40-trial re-runs on six domains at 2 concurrent after the lab switched its content check from HTML markers to text markers.

Across 20 domains, average success was **66.5%**, ranking **14th of the 15 APIs** in the comparison. Nine domains returned 100%. Nine came in below 90%, and four returned nothing at all.

Speed looks excellent until you take the cache out. Average response time was 4.0 seconds, the fastest of the 15 APIs. Six of those rows were re-runs that Firecrawl's two-day default cache could answer in under half a second; on Tripadvisor, 39 of 40 calls were cache hits. Strip the cache rows and the average is 6.1 seconds, third fastest.

Cost per 1,000 requests averaged **$16.70** across the 15 domains with a recorded price, the highest in the group.

The domains that worked, worked at the base rate. GitHub, YouTube, Bing, Capterra and Booking.com returned 90 to 100% on the 1-credit tier with basic proxies; GitHub, YouTube, Bing and Capterra sat between 96.7% and 100%. That's the profile of a documentation, video and product-page workload, which is what most RAG pipelines actually need.

## Which failures a bigger plan fixes, and which it doesn't

This distinction is the one that decides whether an upgrade is worth anything.

**Rate limits, fixable with money.** Amazon came in at 53.3%, but 14 of 30 calls never reached Amazon: they were rejected by Hobby's 100 requests/minute ceiling. The 16 calls that did get through all returned verified product pages, averaging 6.3 seconds with a p90 of 22.7 seconds. Indeed landed at 40.0% with 17 of 30 calls rate-limited. Standard raises the ceiling to 500 requests/minute and concurrency from 5 browsers to 25, which is precisely the fix for this failure mode.

**Engine failures, not fixable with money.** Best Buy scored 33.3%, with 20 of 30 attempts returning `SCRAPE_SITE_ERROR` on the stealth engine. Zillow scored 33.3% with 19 of 30 returning `SCRAPE_ALL_ENGINES_FAILED`. G2 managed 83.3% but averaged 11.6 seconds. These are the sites where Firecrawl's rendering stack loses the fight regardless of tier, and a bigger plan just buys you more attempts at the same wall.

**Policy refusals, not fixable at all.** Instagram, LinkedIn and Reddit returned `UNSUPPORTED_SITE` on every tier tested, a documented block rather than a failure. Company and profile pages are available through third-party data providers at 5 to 40 credits per record, which is a different product from scraping.

Firecrawl also advertises that it can scrape "96% of the entire web." That's a company figure with no published methodology behind it, and it measures something different from a 20-domain success rate on hard commercial sites. Treat the two numbers as unrelated.

## What Firecrawl won't scrape at any price

Google is the clearest case. `google.com` returned **0%** on every tier, stopped by CAPTCHA and HTTP 429 each time; 9 of the other 14 APIs in the same test hit 100% on that domain. If your pipeline needs SERP data, this isn't the tool for it.

X/Twitter is the stranger case. Five trials "passed," but the response body was a 1.9 KB Grok-written profile summary rather than the page itself, billed at **30 credits per call**. That's a summarization product wearing a scraper's clothes, and it will quietly poison any dataset where you expect the source text.

Social platforms are refused by design, and reviewers who use Firecrawl daily report the same thing: LinkedIn and Instagram block this class of tool outright. If social data is the requirement, a dedicated social scraper such as Apify covers it.

If your targets are ordinary public pages, docs, blogs, product listings, GitHub repos, the calculus flips back in Firecrawl's favour. 👉 [Run your own URLs against the free 1,000 credits first](https://firecrawl.link/frvps)

## How it plugs into an AI stack

The integration surface is why a lot of teams end up here rather than at a cheaper scraper. There's a hosted MCP server (MIT-licensed, keyless for search, scrape and parse), native ChatGPT and Claude connectors, and Claude specifically can be added as an OAuth connector with no API key to manage. SDKs and a CLI cover the code path, and automation runs through Zapier (actions only, no triggers), Make, and an n8n community node that Firecrawl builds and n8n verifies. `scrape`, `crawl`, `map` and `search` all bill from one shared credit balance.

## Three ways the bill gets away from you

G2 reviews collected on November 28, 2026 describe the failure modes better than any marketing page.

**The free tier goes faster than the number suggests.** One reviewer burned the 1,000 monthly credits in "roughly 15 days of normal research work." That's a research workload mixing search and structured extraction, not 1,000 plain page fetches.

**There is no soft landing.** When credits hit zero, every scrape returns HTTP 402 "Insufficient credits." No grace period, no throttled mode, no cheaper fallback format. A pipeline that was working at 11pm is failing at 11:01pm, and the same reviewer asked for multi-key rotation as a workaround.

**The dashboard has been wrong.** The same reviewer's "Credits used – last 7 days" tile showed 0 while the Usage page listed 883 credits consumed over two days. If you build alerting on the overview tile, you may be watching a number that isn't wired to anything.

A second reviewer flagged the structural version of the problem: crawls of large sites, or a search-plus-scrape-plus-extraction combo, are hard to estimate before you run them, and adding filters pushes consumption up sharply.

What actually helps:

- **Set a spend cap per API key.** Daily, weekly and monthly caps exist, and a reviewer cites them as the feature that makes the API safe to hand to an agent. This is the single highest-value setting on the account.
- **Lower the Agent ceiling.** Agent is dynamically priced with `maxCredits` defaulting to 2,500 per run. Five runs a day are free; beyond that, a default you never touched can spend a quarter of Hobby's monthly allowance in one task.
- **Keep JSON for the pages that need it.** Basic Markdown is 1 credit. A schema on the same page is 5. Applying a schema to a whole crawl multiplies your bill by five for fields you may not read.
- **Pass an explicit `limit` and path filters on crawls.** A limit triggers the pre-flight balance check, and path include/exclude rules keep the crawler out of tag pages and pagination you don't want.

## Self-hosting: an 11-minute build and a 20-minute outage

The core engine is open source under AGPL-3.0 (roughly 200,000 GitHub stars as of late November 2026, with SDKs and some UI components under MIT), so self-hosting looks like the obvious way to cut the bill. Geekflare tested it on October 18, 2026 against version v2.11.538 on a 2 CPU / 4 GB server, and the numbers are worth reading before you clone anything.

Building from source took **11 minutes**, most of it compiling a Rust component. Then the API refused to start, because the Compose file allocates 4 CPUs to the api service and the machine had 2. With that patched, the default five queue workers plus the browser pool exhausted 4 GB of RAM, the kernel killed the API process, and the server stopped answering SSH for about **20 minutes**.

After dropping to one queue worker and lower concurrency, the stack came up in 34 seconds and scraped its first page. Idle memory: 1.7 GB for the API alone, 2.4 GB for the whole stack.

Output quality was fine. A JavaScript-rendered test page came back correctly, and a product page returned clean Markdown with price, stock and description intact. What you don't get is the rest of the product. Screenshots, page actions, the Fire-engine anti-bot service, Agent, Browser and the dashboard are all cloud-only. Proxy support is a single fixed proxy via environment variables; rotation is cloud-exclusive. There's no SSO, no roles and permissions, no audit logs. The quickstart leaves authentication **off**, so anything you expose needs auth added by hand first. JSON extraction requires wiring in your own OpenAI-compatible model or Ollama.

The endpoints that do exist (`scrape`, `crawl`, `map`, `search`) match the cloud API, so code written against Firecrawl Cloud can point at your own server by changing the base URL. That makes self-hosting reasonable for one specific team: already on the SDK, with a compliance requirement that page data never leaves their infrastructure. Everyone else is trading a $19 line item for a server, an afternoon and an on-call rotation. 👉 [Compare that against the hosted plan prices](https://firecrawl.link/frvps)

## Who should buy, who should walk

**Buy if:**

- You're feeding public documentation, blogs, GitHub repos or product pages into a RAG pipeline or an agent. This is the workload the benchmark shows at 96.7 to 100% on the cheapest tier.
- You need structured extraction from a known URL with a schema or a prompt, and 5 credits a page fits the budget.
- You want MCP into Claude or ChatGPT without building a connector. The OAuth route takes minutes and removes API key handling entirely.
- You're automating through n8n, Make or Zapier and want one vendor covering search, scrape, crawl and monitoring.

**Walk if:**

- You need social platform data. Policy refusal, every tier.
- You need Google SERP results. 0% across the board while competitors hit 100%.
- You want to click on a page and save a table. A no-code tool such as Browse AI fits that better.
- You need a verified contact database. Firecrawl reads web pages; email data still comes from a provider such as Apollo or Findymail.

## Before you pay

Match the plan to volume, not to ambition. A few dozen pages a day fits inside the free 1,000 credits with room to spare. A few thousand pages a month is Hobby at $19 ($16 annual). A hundred thousand pages, or a workload that needs 500 requests per minute, is Standard. Nothing in the free or Hobby tier is designed for batch jobs against rate-limited commercial sites, and that's where most "Firecrawl is unreliable" complaints originate.

Two checks before you enter a card. Run your five actual target URLs on the free tier, because a 20-domain average tells you nothing about your specific five, and a site that returns `SCRAPE_SITE_ERROR` at 33% won't improve with a bigger plan. Then confirm the format cost for your real workload: a JSON crawl is 5 credits a page, and a plan sized on 1 credit a page will run out five times faster than you budgeted.

One gap worth closing yourself: nothing on the pricing page, the billing docs, or the terms page we reviewed states a refund window. If you're paying annually, get that answer from support in writing before checkout.

👉 [Start with the free 1,000 credits, then pick Hobby or Standard](https://firecrawl.link/frvps)
