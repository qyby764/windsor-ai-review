# Is windsor.ai legit? Company checks, the $19-to-$99 plan jump, the "all sales are final" clause, and what 85 Trustpilot reviews actually show

Yes. Windsor.ai is a real, operating software company: registered in Zürich, part of the team.blue group, audited to SOC 2 Type II, and hosting customer data in Germany. The one-star reviews are mostly about billing practices, not about money vanishing.

What follows is the evidence behind that verdict, the full plan table with both billing cycles, where the price quietly jumps from $19 to $99, the refund clause quoted word for word, the one documented case where a refund was paid anyway, and what the AI connector is allowed to do to a live Google Ads account.

> **Most readers land on Basic: $19/month billed yearly ($23 month to month) for 3 data sources, 75 accounts and unlimited users.** The 30-day trial carries 10 sources and 15 accounts and does not ask for a card, but both the trial and the free plan only reach back 30 days of history. The moment you need a fourth data source, you are on Standard at $99/month billed yearly.
>
> 👉 [Start the 30-day trial and check the current Basic price](https://windsor.ai/pricing/?fpr=li-353182)

## The evidence that this is a real company

Six things can be checked independently, and each one costs the company something to fake.

**A registered Swiss entity.** Windsor.ai is operated from Zürich and sits inside team.blue, a European group that buys software companies. It has been around since 2017, which is also when the domain was first registered.

**SOC 2 Type II.** This is the useful one. A Type II report covers how controls performed over a period of months, not a point-in-time checklist, and Windsor publishes the report as a download from its security page. A fly-by-night operation does not pay an auditor for that.

**German hosting.** Customer data sits on Hetzner infrastructure in Germany. The company also states that its data centres are ISO 27001 compliant facilities.

**A data processing agreement inside the terms.** The DPA is Annex 1 of the terms of service rather than a PDF you have to request. International transfers rely on the EU Standard Contractual Clauses or the EU-US Data Privacy Framework. Fifteen sub-processors are listed, including Hetzner in Germany, Google Cloud in the US and Germany, Cloudflare for logs in the US, SendGrid, HotJar and several US ad platforms.

**Domain age and traffic rank.** The domain was registered on 16 December 2017 and is renewed out to 2032. Tranco, which ranks sites by traffic and inbound links, puts it well inside the top tier of the web, not on a throwaway hostname.

**Independent review volume.** Trustpilot shows **3.6 out of 5 across 85 reviews**, and G2 shows **4.4 out of 5 across 88 reviews**. Both counts move over time, so treat them as a snapshot rather than a fixed score.

### The Scamadviser page, and why its negatives don't add up to fraud

Scamadviser's automated report on the site lists four concerns: the WHOIS owner identity is redacted, the administrator email on the domain appears not to work, it found "mainly negative reviews," and the trust score reads 0. The page also flags that it has not been scanned in over 30 days.

Take those in order. Redacted WHOIS is the default at most registrars now, including Cloudflare, which is the registrar here. A bouncing registrar contact address is sloppy administration, not evidence of a scam. "Mainly negative reviews" contradicts the 57% five-star share on Trustpilot itself. And the trust score of 0 sits directly above Scamadviser's own written conclusion: "we think windsor.ai is legit and safe for consumers to access."

That page is a stale automated template, and it should be read as a footnote, not a primary source.

## Every plan, and what each one actually includes

Windsor sells the same product at every tier. All 375+ connectors and every destination, including the Claude and ChatGPT connectors, are available on the free plan as well. There are no premium connectors held back for the expensive tiers. What changes is how many sources and accounts you can connect, how often data refreshes, and how much history you can pull.

| Plan | Who it fits | Sources / accounts | Price (yearly / monthly) | Sign up |
| --- | --- | --- | --- | --- |
| Forever Free | Testing one connection, or asking an AI about a single account | 1 / 1, 30-day history | $0 | [Stay on the free plan after the trial](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | Solo operators and small agencies with a handful of clients | 3 / 75, unlimited users, 5 destination tasks, daily sync | **$19 / $23** | [Start on Basic](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | Anyone who needs a 4th source, or hourly refreshes | 7 / 75, unlimited destination tasks, daily or hourly | **$99 / $118** | [Compare Standard against Basic](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | Multi-client reporting with heavier account counts | 10 / 200, daily or hourly | **$249 / $299** | [See the Plus plan limits](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | Agencies syncing near real time | 14 / 500, down to every 15 minutes | **$499 / $598** | [Check Professional pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Large teams needing invoicing, SSO, white-label | Up to 200 / up to 50,000 | Quote | [Request Enterprise pricing](https://windsor.ai/pricing/?fpr=li-353182) |

The parameters that decide which row you land on:

- **A source is a platform, an account is an ID inside it.** Google Ads is one source. A single ad account, or a single GA4 property, is one account. Accounts are counted across all sources combined, so 20 clients under one Google Ads manager account plus their Facebook Ads and GA4 comes to 3 sources and 60 accounts, which still fits Basic's 75.
- **Facebook Ads, Facebook Pages and Instagram organic are three separate sources.** This is the single most expensive misunderstanding on the pricing page. A social team that thinks it is buying "Meta" is actually buying three of its three Basic slots.
- **AI chats do not count against anything.** Claude, ChatGPT, Copilot, Gemini and Perplexity are destinations, not sources. They are free on every plan.
- **History is capped at 30 days on the free plan and the trial, and up to 10 years on paid plans.** If you want year-on-year comparisons, the free tier cannot do it.
- **Destination tasks differ by tier.** Basic allows 5 active scheduled syncs, each one table refreshed once a day, and a historical backfill counts toward that 5. From Standard up, tasks are unlimited at daily or hourly, and Professional adds 15-minute intervals.
- **API limits are 600 requests a minute and 10,000 a day**, after which the API returns a 429 with your remaining quota in the headers.

## Where the price stays low, and where it jumps

Basic billed yearly is **$228 for the first year**. Billed monthly it is $276, so the yearly discount is $48. That is a genuinely cheap entry point for a tool with unlimited user seats.

The jump is the thing to plan around. Four data sources means Standard at **$1,188 a year**, not a small add-on. Reviewers on G2 name that gap specifically, and it is where most of the "cheaper than Supermetrics until it isn't" complaints come from. Above that, Plus runs **$2,988 a year** and Professional **$5,988 a year**, both on yearly billing.

Three billing mechanics catch people:

- Annual plans are paid in full up front, and cancelling does not return the unused months.
- Upgrades and downgrades are prorated. A downgrade takes effect immediately, and the unused value becomes account credit that pays future invoices. It does not come back as cash.
- There is no pause option. If your client work is seasonal, you cancel and re-buy rather than suspend.

Card payments run through Stripe. Invoicing is Enterprise only.

## The refund clause, quoted

From section 5 of the terms:

> "All sales are final, and Windsor.ai will not issue refunds, including for prepaid monthly fees."

The same document allows fees to change "at any time" after notice inside the service, caps liability at **100 euros**, and puts disputes under Swiss law with arbitration in Zürich. For a solo buyer that last part is theoretical. For an agency piping client ad data through the platform, a €100 ceiling is worth knowing about before you sign anything with your own client.

The clause is not the whole story, though. In one Trustpilot thread a user named Rob bought a $171 annual plan by mistake, tried to cancel within 30 minutes without using it, and was refused under the no-refunds policy. After he posted the review publicly, Windsor replied that an annual plan picked in error and cancelled the same day "should not leave you out of pocket," refunded the full $171, and told him to email support and ask for a manager if it happened again.

Read that carefully. The refund came after a public complaint and an escalation, not from a self-serve process. Budget your expectations accordingly: there is no grace period written into the contract.

How common is this? Of the 20 most recent Trustpilot reviews checked in early November 2026, 9 were one-star, and 7 of those 9 were about billing: auto-renewals, accidental upgrades, and cancellations made within a day that were still refused. Seven of the nine also criticised support responsiveness. The pattern is consistent enough to plan for.

Two habits remove most of the risk. Set a calendar reminder a week before any renewal date, and if you are charged for something you cancelled the same day, email support, ask for it to reach a manager, and expect to escalate before you see money back.

👉 [Check the pricing page and start the 30-day trial before you commit to a year](https://windsor.ai/pricing/?fpr=li-353182)

## What the AI connector can do to your ad accounts

This is the part that gets the least attention and matters most if you are handing over a live account.

As of December 2026, Windsor's documentation lists **278 write actions across 31 connectors**, all reachable through a free MCP server. In Google Ads the assistant can create, pause and enable campaigns, set budgets and bids, and push negative keywords. On TikTok, LinkedIn and Microsoft Ads it can pause, enable and change budgets. It can publish posts to Instagram and Google Business Profile.

Windsor's own server reference instructs the assistant to "confirm intent with the user" before any write action. Its Claude setup guide, meanwhile, still suggests choosing **"Always allow."** Those two instructions pull in opposite directions, and the second one is the one a hurried user clicks.

The data handling has similar edges. Windsor caches rather than stores: up to 24 hours in memory, and on disk until 20 consecutive days without access. It does not back up customer data. If a connection breaks and you need three weeks of history re-pulled, that comes from a backfill, not from their archive.

Practical rules if more than one person touches the account:

1. Pick one owner for the connector. Shared logins plus "Always allow" is how a campaign gets paused on a Friday night.
2. Keep the write-capable connector on a test account until you trust the prompt you are using.
3. Review who still has the connection after a contractor leaves.
4. Note the **100 euro** liability cap before you let anything touch spend.

👉 [See which plan limits apply before you connect a live ad account](https://windsor.ai/pricing/?fpr=li-353182)

## Who should buy it, and who should not

Windsor earns its place when you need several platforms in one place, want unlimited seats, and are comfortable sending data to a BI tool or an AI chat rather than looking at a finished dashboard.

It is the wrong purchase in three situations.

**You only need Google Ads and GA4 data, and you can follow a setup guide.** Google publishes its own MCP servers for both, free and open source. They are read-only, need Python running locally, and Google Ads also requires a developer token. If that sentence does not put you off, you do not need to pay anyone.

**You only run Meta ads.** Meta now operates its own free MCP server in open beta, limited to Meta advertising data. Narrow, but free.

**You want dashboards, not pipelines.** Windsor moves data; it does not build reports. Databox is the closer fit if you want scorecards and alerts out of the box: free tier, then Analyst at $71/month billed yearly ($89 monthly) with a 14-day trial.

The two closest direct alternatives, for reference:

|  | Windsor.ai | Supermetrics | Coupler.io |
| --- | --- | --- | --- |
| Entry price (yearly / monthly) | **$19 / $23** | $44 / $55 | $24 / $32 |
| Entry plan includes | 3 sources, 75 accounts, unlimited users | 3 sources, 3 accounts each, 1 user, 1 destination | 3 accounts, 1 destination, 1 user |
| Free option | 30-day trial, then 1 source and 1 account permanently | 14-day trial | Free plan, 1 account, manual refresh |
| AI chat support | Every plan, including free | Must be the only destination | Documentation points to Professional and above |
| Documented write actions on ad campaigns | Yes, 278 across 31 connectors | Not documented for AI chats | Not documented |

Supermetrics costs more per seat and caps accounts per source at three on the entry tier, which bites agencies. Coupler.io is cheaper per month but sells accounts rather than sources and limits you to one destination, and its own MCP documentation names the Professional tier as the minimum.

## Before you check out

Pick by source count, not by tier name:

- **One account, AI reporting only** → stay on Forever Free after the trial.
- **Up to 3 sources and 75 accounts** → Basic at $19/month yearly.
- **4 to 7 sources, or you need hourly syncs** → Standard at $99/month yearly.
- **8 or more sources, or 15-minute refreshes** → Plus or Professional, and at that point get a quote for Enterprise too.

Then confirm two things. First, count your sources properly, with Facebook Ads, Facebook Pages and Instagram counted as three. Second, put the renewal date in your calendar, because the annual plan is prepaid and the refund clause is as written.

If the arithmetic lands on Basic, the trial is the cheapest way to verify the connectors actually pull what you expect from your own accounts.

👉 [Open the pricing page and start the 30-day trial](https://windsor.ai/pricing/?fpr=li-353182)
