# Candidate/People-Data Vendors for an AI Recruiting Platform (scrapers, B2B data providers, contact enrichment)

Research date: 2026-12-05. All prices are "as listed/reported on the cited page, retrieved 2026-12-05" unless another date is given. Many prices come from third-party review blogs, and many of those blogs are written by competing vendors (Prospeo, ZoomInfo, FullEnrich, Crustdata, SyncGTM, Cognism). They are flagged where they matter. Vendor pricing in this category changes often. For example, Crustdata changed per-endpoint credit costs several times in Oct–Nov 2026, so check live pages before budgeting.

## Q1. Scraping platforms and actors (Apify, Bright Data, ScrapingDog, ScrapIn, RapidAPI, Unipile): how they work, cost, reliability

### Takeaway
Scraped LinkedIn data is now very cheap. "No-cookie" Apify actors list at about $1.2–$5 per 1,000 profiles, and Bright Data lists about $1.5 per 1K via its API and $2.5 per 1K for datasets. The real cost is legal and continuity risk, not price. LinkedIn sued Proxycurl (Jan 2025, which shut down Jul 2025) and ProAPIs (Oct 2025), and it detects fake accounts within hours. Unipile is a different category: a per-connected-account API that drives a recruiter's own LinkedIn session for outreach, billed from €49/mo for 10 accounts. It works by reverse-engineering LinkedIn's private interface.

### Cited Findings
**Apify actors (marketplace of third-party scrapers, pay-per-result)**
- harvestapi "LinkedIn Profile Search Scraper (No Cookies)" is listed at $4.00 per 1,000 profiles — [Apify pricing page](https://apify.com/harvestapi/linkedin-profile-search/pricing)
- harvestapi "LinkedIn Profile Bulk Scraper (No Cookies)" is listed at $4 per 1k and says "No cookies or account required" — [Apify](https://apify.com/harvestapi/linkedin-profile-scraper/issues/open)
- harvestapi's companion actors: Profile Posts at $2 per 1k posts, and Profile Reactions at $2 per 1k reactions — [Apify posts](https://apify.com/harvestapi/linkedin-profile-posts/pricing); [Apify reactions](https://apify.com/harvestapi/linkedin-profile-reactions/pricing)
- Cheaper community actors: LinkedIntel "LinkedIn Profile Scraper · No Cookies" at $2/1k ([Apify](https://apify.com/linkedintel/linkedin-profile-scraper-no-cookies)); apivault_labs at "$1.2/1K | No Login" ([Apify](https://apify.com/apivault_labs/linkedin-profile-scraper)); marketlabs "Bulk Scraper+Email – No Cookies" at $3.5/$9 per 1k, without and with email ([Apify](https://apify.com/marketlabs/linkedin-profile-scraper)).
- Mechanism: the apivault_labs listing says the actor "reads public profile pages — no login, no cookies, no account-ban risk." In other words, it scrapes logged-out public profile pages and puts no customer LinkedIn account at risk — [Apify](https://apify.com/apivault_labs/linkedin-profile-scraper) (as summarized by search)
- I did not retrieve listings for dev_fusion or curious_coder. Their prices and current status are unverified (see Gaps).

**Bright Data**
- The LinkedIn Profiles dataset is listed "Starting from $250/100K records" ($2.50 per 1K), and the marketplace floor is "up to $0.0025 per record" with a $250 minimum order — [Bright Data LinkedIn Profiles dataset](https://brightdata.com/products/datasets/linkedin/profiles); [Bright Data docs, purchase options](https://docs.brightdata.com/datasets/marketplace/purchase-options)
- The LinkedIn scraper API (Employees page) is $1.50 per 1K records pay-as-you-go. The Scale plan is $499/mo with 384K records included and $1.3/1K overage. Another Bright Data page says "from $0.75 per 1K," so the figures conflict across Bright Data's own pages — [Bright Data LinkedIn Employee scraper](https://brightdata.com/products/web-scraper/linkedin/company/employees); [Bright Data LinkedIn solutions](https://brightdata.com/solutions/data-collection/linkedin)
- A third-party blog reports $1.00/1K on a $1,999/mo tier — [apiserpent](https://apiserpent.com/blog/brightdata-linkedin-pricing-explained)
- Free data samples are available for every marketplace dataset — [Bright Data docs](https://docs.brightdata.com/datasets/marketplace/purchase-options)
- Context: Bright Data won its own scraping case against Meta in 2024 and markets itself as public-data-only. I did not re-verify this in this session (see Gaps).

**ScrapingDog**
- The Lite plan is $40/mo for 200,000 credits. The $90/mo plan includes 1,000,000 credits. A free trial gives 200 credits — [socialcrawl.dev comparison](https://www.socialcrawl.dev/blog/best-linkedin-data-apis-2026)
- Per-profile credit cost conflicts. A third party says a LinkedIn profile costs 50 credits, or 100 if the profile is "protected" (about 4,000 profiles/mo on Lite, so about $10 per 1K). ScrapingDog docs say 10–100 credits per request depending on endpoint — [socialcrawl.dev](https://www.socialcrawl.dev/blog/best-linkedin-data-apis-2026); [ScrapingDog docs](https://docs.scrapingdog.com/profile-scraper-api)

**ScrapIn (scrapin.io)**
- G2 lists Developer at $29 for 1,000 credits, Production at $299 for 20,000 credits/mo, and Business at $999 for 100,000 credits/mo (about $10–$30 per 1K) — [G2](https://www.g2.com/products/scrapin/reviews)
- Prospeo (a competitor) says the official page differs: no free plan, a "$30 trial, then $500+." This conflicts with G2 — [Prospeo](https://prospeo.io/s/scrapin-pricing-reviews-pros-and-cons)

**RapidAPI LinkedIn APIs**
- I found no retrievable pricing for specific RapidAPI LinkedIn listings such as "Fresh LinkedIn Profile Data." A search returned only unrelated RapidAPI pricing pages (see Gaps).

**Unipile (LinkedIn account API, for outreach rather than bulk data)**
- Billing is per connected account, not per call. The minimum is €49/month, which includes up to 10 accounts. Above that, the per-account rate falls with volume, from €5.00 to €3.00 — [Unipile pricing](https://www.unipile.com/pricing-api/); [Unipile: How LinkedIn API pricing works](https://www.unipile.com/how-linkedin-api-pricing-works/)
- Billing is based on peak simultaneous linked accounts in the period. Each LinkedIn profile or email inbox counts as one account — [Unipile developer docs, billing](https://developer.unipile.com/v2.0/docs/billing)
- A competitor's (Linked API) comparison says Unipile's LinkedIn access works "through reverse engineering of LinkedIn's private interface" and is not an official LinkedIn product — [linkedapi.io](https://linkedapi.io/vs/unipile)

**Legal and enforcement environment (affects reliability of every scraper)**
- LinkedIn v. ProAPIs Inc. (N.D. Cal. No. 3:25-cv-8393), filed Oct 2025, alleges that ProAPIs created "hundreds if not thousands" of fake accounts daily and sold scraped data for up to $15,000/month. LinkedIn says its defenses "regularly detect and restrict Defendants' fake accounts within hours of their creation." It seeks destruction of the data, notice to customers, and damages — [The Record](https://therecord.media/linkedin-sues-data-scraping-company); [Security Affairs](https://securityaffairs.com/183001/security/linkedin-sues-proapis-for-15k-month-linkedin-data-scraping-scheme.html); [Law360 docket](https://www.law360.com/cases/68de9ea5043f17a5733e2cb8)
- Bloomberg Law reports that the parties were "exploring an early resolution" per a Dec. 8 filing. It also notes that hiQ v. LinkedIn ran from 2017 to 2022 and ended in a confidential settlement — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/linkedin-battles-online-scrapers-in-perpetual-struggle-over-data)
- LinkedIn's own announcement of its legal action — [LinkedIn newsroom](https://news.linkedin.com/2025/linkedin-takes-legal-action-to-defend-member-privacy)

### Inferences
- There are three technical approaches. (a) Logged-out public-page scrapers: Apify "no cookies" actors and Bright Data. These put no customer account at risk but return thinner data, may miss some profiles, and are fragile when LinkedIn changes its walls. (b) Cookie or fake-account sessions: the ProAPIs/Proxycurl model. This returns richer data but is exactly what LinkedIn litigates over. (c) A recruiter's own session via Unipile, used for messaging and InMail automation. That puts the customer's own LinkedIn account at risk of restriction. Google-SERP discovery (searching `site:linkedin.com/in`) is a common way to find profile URLs before scraping public pages, but I did not find a source in this session that documents it (see Gaps).
- At $2–$4 per 1K profiles, refreshing 1M profiles a month on Apify costs only $2K–$4K. Data cost is not the constraint. Vendor disappearance and legal exposure are.
- A platform should treat any LinkedIn-scraped source as replaceable. Abstract it behind an internal profile schema and keep at least two vendors.

### Gaps
- No pricing or reliability data was retrieved for the Apify actors from dev_fusion or curious_coder, or for specific RapidAPI LinkedIn APIs.
- No independent success-rate or uptime benchmarks were found for any scraper. Reliability claims are vendor self-reports.
- No source was found that documents the Google-SERP discovery mechanism, or Bright Data's legal posture (the Meta/X cases), in this session.
- The current status of LinkedIn v. ProAPIs (settled or not) is unconfirmed, and the year of the "Dec. 8 filing" was not visible.

## Q2. Licensed/aggregated people-data providers: pricing, minimums, coverage, freshness (and Proxycurl's shutdown)

### Takeaway
For a startup, the realistic data-backbone APIs are the developer-first options. People Data Labs costs about $0.20–$0.28 per matched record self-serve. Coresignal costs 10–20 credits per employee record, with plans from $49/mo. Crustdata offers search from 0.03 credits per result and enrichment at 1–14 credits per record. Prospect tools like Apollo, Lusha, ContactOut, RocketReach and SignalHire are seat-based UIs with per-reveal credits, and phone numbers cost 5–10 times as much as emails. Proxycurl, formerly the default LinkedIn-profile API, shut down on 4 July 2025 after LinkedIn sued it. Its team pivoted to NinjaPear.

### Cited Findings
**Proxycurl / Nubela (confirmed shut down)**
- CEO Steven Goh's post dated 4 July 2025 says Proxycurl is shutting down "today." LinkedIn sued Proxycurl in January 2025, and the post attributes the shutdown to a "legal settlement with LinkedIn." Goh's reasons: under the American Rule, a winner can't recover legal fees, and Microsoft/LinkedIn has deep resources ("there is no winning in fighting this"). Proxycurl had reached about $10M in revenue. Customers were helped to "deboard" over weeks or months. The team now runs NinjaPear, a "Competitive Intelligence Data company" with Customer, Company, Employee, Monitor and Competitor APIs — [Nubela blog, "Goodbye Proxycurl"](https://nubela.co/blog/goodbye-proxycurl/)
- LinkedIn's complaint alleged "the unauthorized creation of hundreds of thousands of fake accounts and the scraping of millions of LinkedIn member profiles." LinkedIn announced that it had won or resolved the case — [Social Media Today](https://www.socialmediatoday.com/news/linkedin-wins-legal-case-data-scrapers-proxycurl/756101/); [LinkedIn newsroom](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData)
- Note: at least one third-party page misdates the shutdown to July 2026. The primary source gives 4 July 2025 — [startuphub.ai](https://www.startuphub.ai/ai-news/startup-news/2025/the-1-linkedin-scraping-startup-proxycurl-shuts-down)

**People Data Labs (PDL)**
- A credit is consumed per successful match (1 credit = 1 record returned). Bulk requests can use up to 100 credits per request. Misses are not charged — [PDL docs, create an account](https://docs.peopledatalabs.com/docs/create-an-account)
- Third-party figures: self-serve from $98/mo for 350 records ($0.28 per record). Annual plans run 12,000 person credits for $2,688 ($0.224 each) and 30,000 for $6,000 ($0.20). The free tier is 100 credits/mo — [cleanlist.ai guide, Sept 2026](https://www.cleanlist.ai/blog/2026-09-01-people-data-labs-pricing-guide); [apiserpent](https://apiserpent.com/blog/people-data-labs-pricing-alternatives). Conflict: ZoomInfo and PricingSaaS say enterprise pricing is not disclosed — [ZoomInfo](https://pipeline.zoominfo.com/sales/people-data-labs-pricing); [PricingSaaS](https://pricingsaas.com/companies/peopledatalabs). PDL's own pricing-detail doc page returned 404 on 2026-12-05.

**Coresignal (official docs, retrieved 2026-12-05)**
- Plans per month: Mini $49 for 2,500 credits; Starter $199 for 12K; Pro $499 for 35K; Growth $1,000 for 150K; Premium $1,500 for 1M; Scale $3,000 for 4M; Elite $5,000 for 10M. Annual billing is 10% off. The free trial is 7 days with 2,000 credits — [Coresignal docs, pricing](https://docs.coresignal.com/pricing)
- Credits per employee record: Core 10; Core plus 1 bundle 14; plus 2 bundles 17; full record 20; Multi-source Employee API 20; Real-time Employee API 12; Contact Enrichment API 10. Search via `/search/filter` and es_dsl is free. Agentic search costs 20–100 credits — [Coresignal docs](https://docs.coresignal.com/pricing)
- Worked cost: on Growth ($1,000 for 150K credits), a full 20-credit record costs about $0.13. On Premium ($1,500 for 1M) it costs about $0.03. This is my arithmetic from the listed figures.
- Bulk datasets are quote-based, reportedly starting at $1,000 — [ZoomInfo review](https://pipeline.zoominfo.com/sales/coresignal-pricing)

**Crustdata (official docs, retrieved 2026-12-05)**
- Person search costs 0.03 credits per result base. Premium field groups add 0.1–0.8 each: experience, education and skills 0.1; certifications and professional network 0.2; dev-platform profiles 0.8 (repos 2.5); research profiles 0.2. A fully loaded result costs about 1.83 credits — [Crustdata docs, pricing](https://docs.crustdata.com/general/pricing)
- Person enrich by LinkedIn URL costs 1 credit base. Add-ons: personal email +2, phone +2, business email +1, dev platform +1, research profiles +2, social posts +5. The range is 1–14 per record, and "recruiting with personal contact" is about 5 credits. Contact enrich has a 5.5 maximum per person. Purchased credits expire in 12 months — [Crustdata docs](https://docs.crustdata.com/general/pricing)
- The docs give no dollar price per credit. A tracker reports that the rate table was removed from the pricing page on 2026-11-24 — [usagepricing.com](https://www.usagepricing.com/blueprint/activity/crustdata-2026-11-24-pricing-page-rate-table-removed)
- Coverage and freshness claim on Crustdata's pricing page: "1B+ people and 60M+ companies, refreshed every 1 to 30 days." Watchers offer refresh SLAs down to 1 day — [Crustdata pricing](https://crustdata.com/pricing); [Crustdata docs](https://docs.crustdata.com/general/pricing)

**Apollo**
- There are four tiers. Basic, Professional and Organization cost about $49, $79 and $119 per seat/mo billed annually, or $59, $99 and $149 billed monthly — [Prospeo](https://prospeo.io/s/apolloio-pricing). A phone number costs 8 credits and an email 1 credit, per Apollo's pricing page as of Sept 2026 cited by FullEnrich — [FullEnrich](https://fullenrich.com/content/apollo-pricing)

**Lusha**
- Free: 40 credits/mo. Pro: about $69.90/mo for 600 credits. Premium: about $399.90/mo for 3,400 credits (Sept 2026 captures). An email costs 1 credit. A phone costs 5 credits ([Cognism](https://www.cognism.com/blog/lusha-pricing)) or 10 credits ([CASRAI, Aug 2026](https://www.casrai.org/guides/lusha-pricing); [Salesgear](https://www.salesgear.io/blog/lusha-pricing/)). The sources conflict. Credit mechanics — [Lusha docs](https://docs.lusha.com/user-guide/getting-started/how-credits-work-in-lusha)

**ContactOut / RocketReach / SignalHire (recruiter-oriented contact finders)**
- ContactOut: estimates conflict. One source has $49/mo with a 300-export cap; another has an Email + Phone plan at $99/mo for 600 exports — [Prospeo](https://prospeo.io/s/contactout-pricing); [rework](https://resources.rework.com/tools/sales-intelligence/best-contactout-alternatives)
- RocketReach: Essentials costs about $69 for 100 lookups/mo, and phone data costs extra. The free tier is 5 lookups/mo — [rework](https://resources.rework.com/tools/sales-intelligence/best-rocketreach-alternatives); [ZoomInfo](https://pipeline.zoominfo.com/sales/rocketreach-pricing)
- SignalHire: credits are charged per successful lookup. Pricing is reported as $49/mo ($39/mo annual) or $2,500/yr for the entry plan, which conflicts. The free tier is 5 credits/mo — [100hires](https://100hires.com/signalhire-alternatives.html); [rework](https://resources.rework.com/tools/sales-intelligence/best-signalhire-alternatives)
- "Recruiters who live on LinkedIn profiles usually land on ContactOut or RocketReach" — [rework](https://resources.rework.com/tools/sales-intelligence/best-contactout-alternatives)

**Email finders (Hunter, Findymail, Prospeo, Nymeria)**
- Hunter Starter: $49/mo for 2,000 credits ($34/mo billed annually). One test found an email returned on about 32.5% of lookups — [Prospeo, Hunter pricing](https://prospeo.io/s/hunter-pricing)
- Findymail: from $49/mo for 1,000 credits. Charges only for verified emails. A phone lookup costs 10 credits. Unused credits roll over up to 2x the plan — [LeadMagic](https://leadmagic.io/blog/findymail-pricing); [Prospeo](https://prospeo.io/s/findymail-pricing)
- Prospeo: free (75 emails/mo), then $49, $99 or $249 per user per month — [FullEnrich](https://fullenrich.com/content/prospeo-pricing)
- Nymeria: tiers reported at $39, $79 and $159/mo (credit counts conflict). No charge on misses. Returns phones as well. About $0.016–$0.039 per contact — [Prospeo, Nymeria pricing](https://prospeo.io/s/nymeria-pricing)

**Clay (orchestrator, not a data owner)**
- A March 11, 2026 pricing overhaul split billing into Data Credits and Actions. Free: 100 Data Credits and 500 Actions/mo, with no phone enrichment. Launch: $185/mo ($167 annual) for 2,500 Data Credits and 15,000 Actions, including phone enrichment. Growth: $495/mo for 6,000 Data Credits and 40,000 Actions, adding CRM sync and HTTP API — [Prospeo, Clay pricing](https://prospeo.io/s/clay-pricing); [Clay pricing page](https://clay.com/pricing)
- Clay has access to 150+ data providers. Its waterfall falls through to the next provider when one has no result — [Metronome pricing index](https://metronome.com/pricing-index/clay)

### Inferences
- **Indicative per-record cost ranking for a full LinkedIn-style profile (no contact data):** Apify/Bright Data scraped ($0.001–$0.005) < Coresignal at high tier (~$0.03) < Coresignal at mid tier (~$0.13) ≈ Crustdata (1 credit; $ value not published) < PDL self-serve ($0.20–$0.28). Contact reveals cost far more. A phone costs roughly $0.4–$0.9 on Lusha by one estimate ([Salesgear](https://www.salesgear.io/blog/lusha-pricing/)) and 8 credits on Apollo.
- **API fit:** PDL, Coresignal and Crustdata are API-first. They offer filter or ES-DSL search plus enrichment, and Coresignal and Bright Data also sell bulk datasets. A startup can build a searchable candidate index on them. Apollo, Lusha, ContactOut, RocketReach and SignalHire are seat-licensed prospecting tools. They suit per-candidate contact reveal, but their terms typically restrict building a competing database. I did not verify the terms (see Gaps).
- **Freshness:** Only Crustdata publishes explicit refresh claims (1–30 days, with 1-day watchers). Others' freshness is unstated in what I retrieved. Freshness should be tested empirically on a sample of known job changers.
- **Risk:** Aggregators that ultimately source from LinkedIn carry inherited risk of the Proxycurl kind. Proxycurl was a $10M business that was gone within about 6 months of being sued.

### Gaps
- PDL's official pricing page (404) and current enterprise rates were not verified. Coverage claims (record counts) for PDL and Coresignal were not retrieved.
- Crustdata's dollar price per credit is not published as of 2026-12-05.
- No verified pricing for Nubela/NinjaPear. Its products are listed, but not prices.
- Minimum annual contracts for enterprise tiers (PDL, Coresignal datasets, Bright Data custom) are largely undisclosed.
- Vendor terms of service on reuse and resale of contact data in a SaaS product were not reviewed.

## Q3. Non-LinkedIn sources useful for tech recruiting (GitHub, Stack Overflow, Scholar, personal sites, X, Kaggle, Dribbble, ORCID, patents)

### Takeaway
GitHub has the best official, free and legal API for technical signal. It allows 5,000 requests/hour authenticated, with a separate and much tighter search bucket. X moved to pay-per-use in Feb 2026: about $0.005 per post read, capped at 3M reads/month. Commercial aggregators already package dev-platform and research profiles as add-ons (Crustdata charges +1 to +2 credits per record), and AI recruiting tools cite GitHub, Stack Overflow, Google Scholar and ResearchGate as sources.

### Cited Findings
- GitHub REST API: 5,000 requests/hour per authenticated user. Search endpoints have a separate, more restrictive `search` bucket (sample limit 30). Secondary limits cap REST at 900 points/minute and 100 concurrent requests. Checking the rate-limit status is free — [GitHub docs, REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
- X API: pay-per-use with no subscriptions, using credits bought upfront. Pay-per-use is capped at 3 million post reads per monthly cycle, and more needs Enterprise — [X docs, pricing](https://docs.x.com/x-api/getting-started/pricing). Post reads are reported at about $0.005 each by a third party, not confirmed on X's rate card — [postproxy.dev](https://www.postproxy.dev/blog/x-api-pricing-2026/). Basic ($200/mo) was retired for new users. Launch dates are reported as Feb 6 or Feb 9, 2026 — [Open Terms Archive](https://opentermsarchive.org/en/memos/x-replaces-its-dollar200-entry-level-api-plan-with-a-pay-per-use-model/); [Gigazine](https://gigazine.net/gsc_news/en/20260209-x-api-pay-per-use)
- Crustdata prices "dev platform profiles" (search 0.8 credits; repos 2.5; enrich +1) and "research profiles" (search 0.2; enrich +2) as person-data add-ons — [Crustdata docs](https://docs.crustdata.com/general/pricing)
- Findem says it ingests 1.6T data points from 100,000+ sources "such as GitHub, Research Gate, and LinkedIn" — [Findem blog](https://www.findem.ai/blog/hireez-vs-seekout-vs-findem)
- hireEZ is described as aggregating from 40+ open-web platforms (GitHub, Stack Overflow, job boards) — [ZoomInfo comparison](https://pipeline.zoominfo.com/sales/hireez-vs-seekout)
- Juicebox (PeopleGPT) is described as including GitHub, Google Scholar, Stack Overflow and Medium, plus "conference presentations and published papers." Its Trust Center says it collects from "public resumes, profiles, or CVs" — [Juicebox data sources](https://peoplegpt.super.site/data-sources); [Juicebox PeopleGPT](https://juicebox.ai/peoplegpt); [Juicebox Trust Center](https://trust.juicebox.ai/controls)

### Inferences
- A tech-recruiting platform can differentiate on signal LinkedIn doesn't have. Examples: commit history, languages and stars from GitHub; papers and citations from Scholar, ORCID or Semantic Scholar; Kaggle rankings; Dribbble portfolios; and patents. The main cost is entity resolution, meaning matching these profiles to the same person, rather than data fees.
- GitHub's per-user rate limit (5,000/hr, about 3.6M/month per token) is enough for incremental enrichment but not for a full-network crawl. GH Archive or BigQuery public datasets are the usual bulk alternative (not verified in this session).

### Gaps
- I did not retrieve official API terms or limits for Stack Exchange, ORCID, Kaggle, Dribbble, Semantic Scholar/OpenAlex, or patent databases (USPTO/PatentsView). Google Scholar has no official API, and that was not verified with a source here.
- No sources were found on the legal status of scraping personal websites or Google Scholar for recruiting, or on the GDPR implications of combining sources.

## Q4. Contact enrichment waterfall and verification (ZeroBounce, NeverBounce, MillionVerifier)

### Takeaway
Platforms find contact details by querying several finders in sequence: try provider A, and if there's no result fall through to B, then C, as Clay does with 150+ providers. They then run found emails through an SMTP verifier before sending. Verification is cheap. MillionVerifier costs about $0.45–$1.8 per 1K at volume, compared with about $6–$9 per 1K for ZeroBounce and $8 per 1K for NeverBounce. Personal emails and mobile phones (what recruiters need) cost 2–10 times as much as business emails at every vendor.

### Cited Findings
- How the waterfall works: "if one provider doesn't have an email, Clay automatically finds it through another source." Each provider queried may consume credits regardless of result, though Clay's refund rules are disputed between sources — [Prospeo, Clay enrichment](https://prospeo.io/s/clay-enrichment); [Metronome](https://metronome.com/pricing-index/clay)
- Crustdata's contact pricing makes the gap explicit: business email 1 credit, personal email 2, phone 2, and `verified: true` +0.5. Unmatched identifiers are free — [Crustdata docs](https://docs.crustdata.com/general/pricing)
- Coresignal Contact Enrichment API: 10 credits per record — [Coresignal docs](https://docs.coresignal.com/pricing)
- Pay-only-on-success models: Nymeria and Findymail (verified-only) — [Prospeo, Nymeria](https://prospeo.io/s/nymeria-pricing); [LeadMagic](https://leadmagic.io/blog/findymail-pricing)
- Verifier pricing at 10K verifications: NeverBounce $80 ($0.008 each), ZeroBounce $64 pay-as-you-go, MillionVerifier $37 — [ZoomInfo comparison](https://pipeline.zoominfo.com/sales/millionverifier-vs-zerobounce)
- MillionVerifier at volume: $89 for 50K ($0.00178 each) and $449 for 1M ($0.000449 each). Credits never expire, versus 12 months at NeverBounce — [SyncGTM review](https://syncgtm.com/blog/millionverifier-review-2026); [hackceleration](https://hackceleration.com/labs/switch/neverbounce)
- ZeroBounce at 100K is reported as $350 by one source and $640 by another, which conflicts — [BounceZero](https://bouncezero.io/compare/); [ZoomInfo](https://pipeline.zoominfo.com/sales/millionverifier-vs-zerobounce)

### Inferences
- A typical startup waterfall would be: (1) a cheap aggregator (Crustdata, PDL or Coresignal) for business email; (2) a recruiter-focused finder (ContactOut, SignalHire, Nymeria) for personal email and mobile; (3) Findymail or Prospeo as a fallback; (4) MillionVerifier (cheap) or ZeroBounce (catch-all detection) before sending. Using "pay-only-on-match" vendors early in the chain lowers blended cost.
- Catch-all domains and personal Gmail addresses can't be fully SMTP-verified, so bounce rate on candidate outreach should be monitored rather than assumed.

### Gaps
- No independent benchmark of find rate or accuracy per vendor for candidate (non-sales) personas was found. Accuracy figures are vendor claims, and the Hunter 32.5% figure comes from a competitor.
- Phone verification and HLR lookup vendors were not researched.

## Q5. Which data vendors do known AI recruiting tools reportedly use?

### Takeaway
Almost none publicly name their vendors. They all claim pools of 750M–1B+ profiles assembled from "dozens" or "30+" providers and public web sources, plus ATS data. No primary source in this session ties Juicebox, Gem, SeekOut, hireEZ, Findem, Fetcher, Moonhub, Pin, Tezi or Paraform to a specific vendor such as PDL or Coresignal. One notable event: LinkedIn temporarily took down Pin's company page in September 2026 and restored it in November 2026.

### Cited Findings
- **Juicebox/PeopleGPT:** "800+ million" profiles. It "collaborates with various partners to compile profile data from a variety of compliant sources" — [Juicebox PeopleGPT](https://juicebox.ai/peoplegpt); [Juicebox privacy](https://www.juicebox.ai/privacy). A Sacra analysis says it relies on 30+ third-party data providers and is vulnerable if key sources restrict access or raise prices — [Sacra](https://sacra.com/chat/h/d7fbf519-c899-47fc-b501-ae69cce40ec9/). Enriched GitHub, research and compensation data is refreshed on its own schedule, and profiles are refreshed when an agent sources them — [Juicebox data sources](https://peoplegpt.super.site/data-sources)
- **Pin:** "searches 850M+ profiles across dozens of data sources" with "North America & Europe coverage." Contact lookup uses "contact lookup credits." Its FAQ says: "LinkedIn temporarily took down Pin's company page in September 2026 … restored it in November 2026 after reviewing how Pin works … Pin doesn't depend on LinkedIn" — [pin.com](https://www.pin.com/?via=li)
- **hireEZ:** claims 800M+ profiles from open-web platforms "(i.e. Twitter, Facebook, LinkedIn)" — [hireEZ](https://explore.hireez.com/hireez-vs-our-competitors). Others describe 40+ platforms and 1B+ profiles ([ZoomInfo](https://pipeline.zoominfo.com/sales/hireez-vs-seekout)) or 750M from 30+ sources ([FullEnrich](https://fullenrich.com/content/candidate-sourcing-software)).
- **SeekOut:** 800M+ profiles (40M technical) per a Findem comparison, or "1B+ across public sources and ATS data" — [Findem vs SeekOut](https://www.findem.ai/vs/seekout); [Findem blog](https://www.findem.ai/blog/seekout-vs-hireez-vs-eightfold-vs-beamery-vs-findem)
- **Findem:** 800M+ people, 100K+ sources, 1.6T data points (GitHub, ResearchGate, LinkedIn) — [Findem blog](https://www.findem.ai/blog/hireez-vs-seekout-vs-findem)
- A ZoomInfo comparison (a competitor source) says the most common complaint about both hireEZ and SeekOut is contact-data accuracy — [ZoomInfo](https://pipeline.zoominfo.com/sales/hireez-vs-seekout)

### Inferences
- The consistent "800M–1B profiles" figure across tools closely matches the size of LinkedIn's member base plus aggregator datasets such as PDL, Coresignal and Crustdata ("1B+ people"). This suggests these tools license overlapping aggregator data rather than holding proprietary crawls. This is an inference, not confirmed by any vendor.
- The Pin–LinkedIn episode shows that even platforms not scraping LinkedIn directly face platform enforcement risk. Saying publicly that you "don't depend on LinkedIn" is becoming a selling point.

### Gaps
- No primary-source confirmation of specific vendor relationships for any listed tool. No information was retrieved on Gem, Fetcher, Moonhub (reported in 2025 to have joined Salesforce, not verified here), Tezi, or Paraform data sourcing.
- Pin's own post explaining the LinkedIn takedown (/blog/pin-linkedin-update/) was linked but not retrieved. The reason for the takedown is unknown.
- Profile counts are vendor marketing claims with no independent audit.
