# DataForSEO SERP API Pricing: What $0.60 per 1K Actually Buys, How `depth` and Search Operators Multiply Your Bill, and How It Compares to Monthly Plans

DataForSEO's Google Organic SERP API costs **$0.0006 to $0.002 per SERP**, which is **$0.60 to $2.00 per 1,000 SERPs**. One SERP is a page of up to 10 organic results, and that page — not the request, not the keyword — is what you pay for. Three execution modes set the rate: Standard queue at $0.0006, Priority queue at $0.0012, Live mode at $0.002.

That headline number holds only if you leave the optional parameters alone. A single `site:` operator multiplies the base price by five, `depth` bills in blocks of ten results, and pixel-level ranking data doubles the task. Below is what each mode delivers, what the add-ons cost, and where a pay-as-you-go API beats a $75/month subscription — and where it doesn't.

> **Quick pick:** For batch crawls, rank tracking and scheduled jobs, take the **Standard queue at $0.60 per 1K SERPs**. It averages about 5 minutes per task with a 45-minute target, and it is the cheapest verified rate for Google organic data here. If a human is waiting on the screen, Live at $2.00 per 1K is the only mode that answers in seconds.
>
> 👉 [Start with the Standard queue and check the current per-SERP rate](https://try.dataforseo.com/cash20)

## There are no monthly tiers — the "plans" are three execution modes

DataForSEO doesn't sell packages with included quotas. You top up a balance and every task draws from it, so the choice you make is per task, not per month. The three modes below all hit the same endpoint (`/serp/google/organic/*`) and all return JSON or HTML; the only thing that changes is speed and price. You can mix them freely inside one project.

| Mode | Average turnaround | Billing unit | Price | Purchase |
| --- | --- | --- | --- | --- |
| Standard queue (POST + GET) | ~5 min average, 45 min target | Per SERP (10 results) | **$0.0006 / SERP** — $0.60 per 1K, $600 per 1M | [Set up Standard queue tasks](https://try.dataforseo.com/cash20) |
| Priority queue (POST + GET) | Up to 1 min average | Per SERP (10 results) | **$0.0012 / SERP** — $1.20 per 1K, $1,200 per 1M | [Use the Priority queue](https://try.dataforseo.com/cash20) |
| Live mode (single POST) | Up to 6 sec average | Per SERP (10 results) | **$0.002 / SERP** — $2.00 per 1K, $2,000 per 1M | [Run Live mode requests](https://try.dataforseo.com/cash20) |

Priority is priced at exactly 60% of Live, and DataForSEO says so directly: about a minute of latency for $0.0012 instead of $0.002. That gap is the most useful lever in the whole price sheet. A dashboard that refreshes on demand does not need six-second responses; it needs one-minute ones, and Priority cuts the bill by 40% against Live.

Note the two different numbers attached to Standard. The ~5 minutes is an average; the 45 minutes is the target ceiling, and the documentation says extended processing can occur under load. If you are promising a client that a report lands by a certain hour, plan against 45 minutes, not 5.

## Per SERP is not per request, and not per keyword

A SERP is one results page containing up to 10 organic results, and one default request returns exactly one SERP. Query 10,000 keywords once each and you owe for 10,000 SERPs — $6.00 in Standard. That much is straightforward. The billing gets interesting when a task asks for more than the first page.

- **`depth` bills in blocks of ten.** Every additional 10 results costs one more base price, and the value rounds **up** to the next ten. A `depth` of 15 is billed as 20 results, i.e. two SERPs. A `depth` of 11 also bills as two SERPs. There is no partial page.
- **You are refunded for pages you don't get.** If Google returns fewer results than your `depth` asked for, the difference goes back to your balance automatically. The documentation's wording: "You never pay for pages you don't receive."
- **Fetching a finished queued task is free.** In Standard and Priority, you pay when the task is set, not when you collect the result.

That last point matters for architecture. A common pattern with per-request APIs is to poll for results and eat a charge on every poll. Here the polling loop costs nothing, so you can check every 30 seconds without watching the meter.

The rounding rule is also the reason `depth` deserves a second look in code review. If a loop sets `depth` from a variable that occasionally lands on 11 or 21, you are silently paying for a whole extra page. Set it to multiples of 10 and the arithmetic stays predictable.

## The add-ons that actually move the bill

Nine parameters change the price; everything else is included. The multipliers are published, and one of them is an order of magnitude larger than the rest.

| Parameter | What it does | Cost impact |
| --- | --- | --- |
| `site:`, `inurl:`, `intitle:`, `intext:`, `filetype:`, `link:`, `define:`, `id:`, `info:`, `inanchor:`, `allinurl:`, `allintitle:`, `allintext:`, `allinanchor:` | Advanced Google search operator inside the keyword | **×5 base price per operator** |
| `depth` | Results beyond the first page | +1 base price per additional 10 results, rounded up |
| `calculate_rectangles` | Pixel coordinates for every SERP element | +1 base price (total 2×) |
| `load_async_ai_overview` | Fetches the asynchronous AI Overview block | +1 base price (total 2×) |
| `people_also_ask_click_depth` | Expands People Also Ask by simulated clicks | +$0.00015 per click |
| `max_crawl_pages` | Crawls consecutive SERP pages | Charged per returned SERP page |
| `resolve_poisoned_results` | Resolves poisoned SERP results | +1 base price (total 2×) |

**Search operators are the expensive one.** Every operator in that list multiplies the base price by five. Two operators in one keyword is not 5× plus 5×; read the published formula carefully and model your own case before you ship a feature that builds operator strings from user input.

The two worked examples DataForSEO publishes show the swing better than any explanation. Both start from a Priority-queue task with pixel rankings and `depth` 15:

- `depth` 15 rounds to 20 results, so two SERPs: **2 × $0.0012 + $0.0012 = $0.0036**
- Add one search operator: **2 × $0.0012 × 5 + $0.0012 = $0.0132**

One operator took that task from $0.0036 to $0.0132, roughly 3.7×. In Standard the same pair would run $0.0018 and $0.0066. Neither number is scary on its own. Multiply by a few hundred thousand keywords a month and the operator line item becomes the budget.

If you are building a tool where users type their own queries, validate operator input before it reaches the API. A power user pasting `site:example.com intitle:"pricing"` has just made that task five times more expensive, and at 100,000 tasks a month that is the difference between $60 and $300 in Standard.

## What doesn't cost extra

This is the part that saves the most money in practice, and it is not obvious from the pricing table.

- **Location, language and device are free.** Querying `google.com` in Japanese from a Tokyo desktop and querying `google.co.uk` in English from a London mobile cost the same $0.0006 per SERP. The documentation states it plainly: "The location, language, and device you request do not affect the price."
- **Search engine domain is free**, and the base price covers the regular, advanced and HTML result types alike. Pulling raw HTML instead of parsed JSON won't add a cent.
- **Retrieving queued results is free**, as covered above.
- **Other Google SERP types are priced separately.** Maps, News, Images, Jobs, AI Mode and the rest sit on their own endpoints with their own rates. This article verifies Google Organic only — check the official page for the rest rather than assuming the $0.0006 carries over.

So a multi-country rank tracker is not more expensive per keyword than a single-country one. The bill scales with keywords × pages requested, not with how many markets you cover. If your architecture was built to batch by country to "save calls," that assumption costs you engineering time and buys nothing.

## How the per-SERP price compares with monthly subscriptions

The table below comes from DataForSEO's own comparison page, dated September 2, 2026. It is the vendor's framing of its competitors, so treat the selection of columns as theirs. The prices and trial terms are what that page states; the per-search conversions in the right-hand column are my arithmetic, and a "search" from another vendor is not guaranteed to mean the same thing as a SERP.

| Service | Entry price | Free allowance | Per-search equivalent (converted) |
| --- | --- | --- | --- |
| DataForSEO | Pay-as-you-go from $0.0006 per SERP | — | $0.0006 per SERP |
| SerpApi | $75/month for 5,000 searches | 100 searches/month | ~$0.015 per search |
| Traject Data | $19/month for 1,000 searches, +$0.038 per extra | 125 searches/month | ~$0.019 per search |
| ScraperAPI | $49/month for 100,000 API credits | 7-day trial, 5,000 credits | Credit-based, not directly comparable |
| Oxylabs SERP Scraper API | $49/month for 24,500 results | 7-day trial, 5,000 credits | Result-based, not directly comparable |

Read the conversions with care. At list price, SerpApi's entry plan works out to roughly 25× the Standard per-SERP rate, and Traject Data's to roughly 32×. Part of that gap is real unit economics and part of it is that those plans bundle things a raw API doesn't — SerpApi's entry tier includes CAPTCHA handling, geo-targeting and a search inspector, and it covers a longer list of engines including DuckDuckGo, Yandex, eBay and Walmart. ScraperAPI and Oxylabs meter credits or results rather than SERPs, so a credit-to-SERP ratio has to be established before any comparison means anything.

The structural difference is what you should actually weigh. A subscription gives you a fixed number of searches for a fixed monthly fee and keeps charging whether you use them or not. A balance gives you nothing until you fund it and never expires. If your volume swings — heavy during a launch, quiet for six weeks — the second model costs less by construction. If your volume is flat and predictable, the subscription's predictability has real value and the per-unit premium buys support and packaged features.

One number on that comparison page needs a warning: the free-trial column reads "Yes, unlimited free trial ($1)" for DataForSEO. That phrasing is ambiguous and I would not build a launch plan around it. Assume you need to fund the account before running production volume.

## Who should not buy this

The price is low enough that it's tempting to recommend to everyone. It isn't the right tool in four situations.

**You want a screen, not an endpoint.** There is no dashboard for browsing rankings, no visual report builder, no white-label client portal. You get JSON or HTML and you build the rest. If your team has nobody who wants to write the polling, storage and retry logic, a subscription tool with a UI is cheaper than the engineer time.

**You need a queue-free request model.** Standard and Priority are asynchronous: POST a task, get a task ID, collect results later. That means storing IDs, handling failures, and writing a scheduler. Live mode removes the queue at $0.002 per SERP, which is still cheap, but the surrounding plumbing is yours either way.

**Your monthly volume is in the dozens.** At $0.0006 per SERP, 50 queries a month costs three cents. The friction isn't the money, it's the minimum funding threshold and the fact that you're operating an API account to answer a question a browser could answer.

**You need sub-minute data on a Standard budget.** The 45-minute target is a real constraint. Anything user-facing — a live rank checker, a chat agent that answers "where do I rank right now" — needs Priority at $0.0012 or Live at $0.002. Budget 2× to 3.3× the Standard rate for those features, and don't discover it after launch.

## Questions that come up before signing up

**How many results are in one SERP?**
Up to 10 organic results. That's the billing unit, and a default request returns one of them.

**Why is `depth` 15 charged as 20 results?**
Because `depth` values round up to the next ten, and each block of 10 is one SERP. Fifteen results requires fetching two pages, so you pay for two. Set `depth` to 10, 20, 30 and the rounding never surprises you.

**What's the real difference between Standard and Priority?**
Price doubles from $0.0006 to $0.0012, and turnaround drops from a ~5-minute average with a 45-minute target to about a minute. Per 1,000 SERPs that's $0.60 versus $1.20 — an extra sixty cents to stop waiting three quarters of an hour.

**Am I charged when a keyword returns nothing?**
You're charged when the task is set, but if the requested `depth` exceeds what Google actually returned, the difference is refunded to your balance. You don't pay for pages that came back empty.

**Does querying another country cost more?**
No. Location, language, device and search engine domain are all inside the base price.

## The decision rule

Match the mode to who is waiting for the answer, and the rest follows:

- **Batch jobs, scheduled rank tracking, dataset builds → Standard queue.** $0.60 per 1K SERPs, plan against the 45-minute target, set `depth` in multiples of 10.
- **Near-real-time dashboards and internal tools → Priority queue.** $1.20 per 1K, about a minute, 40% cheaper than Live for latency most people can't perceive.
- **Anything a user is watching → Live mode.** $2.00 per 1K, seconds, no task IDs to manage.

Two things to confirm before you fund the account. First, this is prepaid: money sits in a balance and drains as tasks run, with no recurring fee and no expiry on deposited funds. Second, you're billed at task creation, not at collection — so a bug that fires off a million tasks bills you immediately, even if you never read the results. Put a spend cap or a staging key in front of your first deployment.

Everything above covers Google Organic only. If your use case leans on Maps, News or AI Mode, price those endpoints separately before you commit to a volume estimate.

👉 [Open a DataForSEO account and run your first Standard-queue task at $0.60 per 1K SERPs](https://try.dataforseo.com/cash20)
