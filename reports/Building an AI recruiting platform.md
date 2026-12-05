# Building Recruitcha Means Selling Signals, Not Candidates

Recruitcha.ai is a business-development tool for recruiting agencies. **It is not a candidate-sourcing tool.** It watches job postings (it claims 200,000+ a day from 57+ ATS systems), plus funding events, job changes and hiring posts. It maps each signal to a likely hiring manager, adds a verified work email, writes AI pitch fields and exports the lead to sequencers and recruiting CRMs. It charges $159–$299 per seat per month.

Its privacy policy and terms **name no data vendor at all**: not Apify, not Crustdata, not any LLM provider. They do reveal two things. Enrichment is a pass-through: "query inputs (such as a name or company domain)" go to unnamed "third-party data enrichment providers". And the LinkedIn feature runs on credentials the customer enters. The terms also make the customer the data controller and push LinkedIn terms-of-service risk onto them.

Crustdata's blog gives the clearest build lessons for this kind of product:

- resolve company entities first;
- search an indexed people database cheaply;
- enrich only the people you will contact;
- buy contact data last;
- run watchers for job changes and company events;
- let an LLM handle only judgment calls.

treg.to can legally serve as the data layer, but it is a two-person broker that routes calls to 26–35 upstream vendors with no SLA. Use it to benchmark vendors, not as the production backbone.

My recommended pipeline has six steps:

1. Self-crawl public ATS boards.
2. Resolve each posting to a company and attach funding and change watchers.
3. Map hiring managers on a licensed people API (Crustdata for the MVP, Coresignal at scale).
4. Find and verify emails through a pay-on-success finder waterfall.
5. Score deterministically and write grounded LLM pitch lines.
6. Export to the outreach tool, with a global suppression list.

My estimate is about **$0.07–$0.11 per delivered lead** at list prices. That compares with roughly **$0.21 per lead** implied by Recruitcha's published Pro tier. Most of the legal risk sits in two choices: whether you touch LinkedIn sessions, and whether you build a hiring-manager database that makes you a California data broker.

## Recruitcha sells hiring-manager leads to agencies, not candidates to employers

Recruitcha's homepage calls it "The Sales Engine for Recruiters". It claims to monitor **"200,000+ jobs daily across 57+ ATS systems"**, including Greenhouse, Lever, Workday, Ashby, BambooHR and Bullhorn, and to hold **"580M+" hiring-manager profiles** ([recruitcha.ai](https://www.recruitcha.ai/)). Its llms.txt file puts it in the "signal-based lead generation / sales intelligence for agency recruiters" category. The product "turns live hiring signals into hiring managers a recruiter can contact" and hands them to the outreach stack the agency already uses ([llms.txt](https://www.recruitcha.ai/llms.txt)). The docs are blunter: "Recruitcha sources and exports hiring manager data. You run outreach in Instantly, HeyReach, Aimfox, or your ATS" ([Docs FAQ](https://docs.recruitcha.ai/help/faq)).

The workflow has four stages:

1. **Set a signal.** The user picks title, seniority, company size, industry and location.
2. **Listen.** The system watches for job postings, company events, job changes and hiring-keyword posts.
3. **Map and score.** Each match is mapped to a likely hiring manager, enriched, and scored from 0 to 100. The score stacks funding, open roles, hiring posts and warm intros, and shows a reason.
4. **Push.** The lead goes to one of about 17 destinations, including Instantly, HeyReach, Outreach, HubSpot, Loxo, Recruiterflow, Google Sheets or a webhook.

Sources: [llms.txt](https://www.recruitcha.ai/llms.txt); [Intelligence](https://www.recruitcha.ai/product/intelligence).

Two features show where the value lies. **Monitor Job Changes** surfaces people "as they move into those seats" ([Monitor Job Changes](https://www.recruitcha.ai/product/monitor-job-changes)). **Stale-job logic** flags roles still open after 35+ or 65+ days, which is the moment a company is most open to agency help ([llms.txt](https://www.recruitcha.ai/llms.txt)). Name, company, title, LinkedIn URL, job title and apply URL export free. A verified email costs one credit and AI pitch fields cost half a credit ([Docs: Export Enrichment](https://docs.recruitcha.ai/export/enrichment)).

The pricing pages disagree with each other, which matters for unit economics:

| Source | Pro tier credits | Price |
|---|---|---|
| Pricing page | **1,500 credits** per seat per month | **$159** |
| Docs | 5,000 credits per 30 days | — |

Pro+ is $299 for 3,000 credits on the pricing page ([Pricing](https://www.recruitcha.ai/pricing); [Docs: Credits](https://docs.recruitcha.ai/billing/credits)). Job Listening charges one credit per hiring manager and one more for a work email. At the pricing-page figure, a seat buys about 750 emailed hiring managers, so **about $0.21 per lead**. At the docs figure it is about $0.064. Both numbers are my arithmetic.

Candidates appear only at the margins:

- MPC List Builder accepts "up to five MPC resumes to generate AI pitch points" ([MPC List Builder](https://www.recruitcha.ai/product/mpc-list-builder)).
- A done-for-you Managed Service "pull[s] candidates from multiple sources". It costs $1,000 setup, $500 per client meeting and $100 per candidate meeting ([Managed Service](https://www.recruitcha.ai/managed-service)).
- A sister agency business at recruitcha.com runs under the same Recruitcha, Inc. ([recruitcha.com](https://www.recruitcha.com/)).

The only named person is "Harrison Franke, CEO & Co-Founder", and only in a vendor case study ([Snov.io](https://snov.io/testimonials/snovio-recruitcha-gtm-case-study)). **Inference:** Recruitcha probably began as a LinkedIn-automation tool and later moved to a "data and signals" posture to cut its exposure under LinkedIn's terms. The docs still carry FAQ titles about "LinkedIn Outreach, Avatars, and Campaigns", yet they now state that Recruitcha "does **not** send LinkedIn sequences from the product" ([Docs FAQ](https://docs.recruitcha.ai/help/faq); [Account Setup](https://docs.recruitcha.ai/account-setup)).

## Recruitcha's legal pages name zero vendors but still expose the architecture

Recruitcha publishes only two legal pages: a Privacy Policy and Terms of Service, both "Effective as of July 1, 2026". It has no cookie policy and no sub-processor list. There is no published DPA, even though the Terms incorporate an "Exhibit A". There is no security page, and twelve likely paths, including /dpa and /subprocessors, return 404 ([Privacy Policy](https://www.recruitcha.ai/privacy-policy); [Terms](https://www.recruitcha.ai/legal/terms)). The Privacy Policy is a website-visitor template with an enrichment paragraph added. It never mentions LinkedIn, scraping, AI, or the hiring managers whose data the product processes.

**On Apify specifically, there is no evidence either way.** No vendor appears anywhere: not in the policy, terms, docs or page source. That includes Apify, Bright Data, Crustdata, People Data Labs, Coresignal, Proxycurl, OpenAI and Anthropic. The one concrete disclosure is that the product may send "limited query inputs (such as a name or company domain) to third-party data enrichment providers in order to return publicly available business contact information". The policy adds: "We do not maintain our own database of enriched contact information" ([Privacy Policy](https://www.recruitcha.ai/privacy-policy)). A name plus a domain is what an email finder like Hunter, Findymail or Prospeo takes as input. A profile scraper takes something else.

**Inference:**
- Export-time enrichment is most likely an email-finder and verifier waterfall.
- The "580M+ hiring manager profiles" claim most likely refers to a licensed people-data API in the PDL, Coresignal or Crustdata class. 580M is in their size range, and a proprietary crawl would contradict the "no database" statement.
- Apify-style scrapers are a plausible supplement for hiring-post monitoring, but nothing supports that.

The LinkedIn layer is clearer:
- The docs say: "connect your LinkedIn account so Recruitcha can scan posts from your 1st-degree connections for hiring keywords".
- Opportunity scoring uses "prior dialogue".
- Fresh Jobs, Stale Jobs and Market Mapping "do not require LinkedIn".

Sources: [Account Setup](https://docs.recruitcha.ai/account-setup); [Opportunities](https://docs.recruitcha.ai/opportunities/overview). Terms §5 has the customer "input its credentials" and authorizes Recruitcha to access its third-party accounts ([Terms](https://www.recruitcha.ai/legal/terms)).

**Inference:** credential entry, daily scans of connections' posts, and reading message history all point to unofficial session automation rather than LinkedIn's official APIs. A Unipile-style API fits: it bills per connected account, and a competitor describes it as working "through reverse engineering of LinkedIn's private interface" ([Unipile pricing](https://www.unipile.com/pricing-api/); [linkedapi.io](https://linkedapi.io/vs/unipile)). It matters that the core job features were built to work without LinkedIn.

Page source and the sister site fill in the rest. recruitcha.ai runs on:
- Next.js on Vercel
- Sanity CMS
- GA4 and Google Tag Manager
- PostHog
- Ahrefs Analytics
- Cal.com
- Mintlify docs

Sources: [recruitcha.ai](https://www.recruitcha.ai/); [app login](https://app.recruitcha.ai/login). The recruitcha.com policy names Twilio for SMS and Retell AI for voice. It also discloses website-visitor de-anonymization through RB2B and Retention.com ([recruitcha.com Privacy](https://www.recruitcha.com/legal/privacy)).

The legal posture is "pass-through, not database":
- **Terms §3.5(b):** the customer is "the data controller for all outreach or processing involving enriched data".
- **§3.4(a)(iii):** the customer warrants it complies with every third-party platform's terms.
- **§3.6:** the customer indemnifies Recruitcha.

Source: [Terms](https://www.recruitcha.ai/legal/terms). The policy is silent on GDPR Art. 14 notice to non-users, on data sources, and on data-broker registration. **Inference:** the company's own marketing undercuts this posture. It advertises 580M profiles, background job listening, and a "Pooled Network" that shares teammates' LinkedIn graphs. A regulator would probably treat Recruitcha as a controller of its monitoring activity.

| Layer | What Recruitcha states | Most likely source (inference) |
|---|---|---|
| Job postings | 200k+/day from 57+ ATS systems | Public ATS job-board endpoints, crawled directly or bought from a job-data vendor |
| Hiring-manager search | 580M+ profiles; "no own database" | Licensed people-data API |
| Funding / company events | Listed as signals ("Monitor Funding Events is coming soon") | Company-data API or news feed |
| Email at export | Name/domain sent to "third-party enrichment providers" | Email-finder plus verifier waterfall |
| Network and hiring posts | User connects LinkedIn credentials | Session-based automation (Unipile-style) |
| AI pitch fields | "AI outbound fields" | Undisclosed LLM API |
| Apify | Not mentioned anywhere | No evidence; possible but unsupported |

## Crustdata's playbook maps directly onto a signal product

Crustdata (YC F24, $6M seed) writes mostly about candidate search ([YC](https://www.ycombinator.com/companies/crustdata)). Its rules carry over to hiring-manager leads almost unchanged. Its enrichment-API comparison says to:

- **Separate the layers.** Enrich each employer once and reuse it. Pay for contact details only for people you will actually contact.
- **Search your own data first,** then fill gaps through a vendor waterfall.
- **Refresh by risk.** People in their first two years in a role move most.
- **Store the source and date for every field.**
- **Benchmark vendors on 100–500 known people,** counting wrong matches separately from blanks.
- **Keep exclusion lists** so you never pay twice for the same person.

Source: [Crustdata](https://crustdata.com/blog/best-candidate-enrichment-apis). Its normalization post adds entity resolution. Resolve a raw company name to a canonical ID with the identify endpoint, then filter people by `current_company_url` rather than by a name string ([Crustdata](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)). That is exactly the hiring-manager mapping step: posting → company ID → people in that company with matching function and seniority. The agentic post makes a split that applies to lead scoring. Objective criteria go into search filters, "since you pay only for matches". Only judgment calls go to an LLM, which returns a score plus a one-line reason ([Crustdata](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)).

The API economics shape the pipeline.

**Search and enrichment:**
- Indexed person search costs **0.03 credits per result**, or 0.23 with experience and education fields.
- Filtering on `recently_changed_jobs` is free ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)).
- Company identify costs 0.2 credits per match. Company enrich costs 2–9.
- Job search costs 0.03 per result.
- A verified business email costs 1.5 credits ([pricing docs](https://docs.crustdata.com/general/pricing.md)).
- Credits cost **$0.10–$0.30** and expire after 12 months. A tracker reports that the rate table was removed from the public pricing page on 24 November 2026 ([Crustdata](https://crustdata.com/blog/best-candidate-enrichment-apis); [usagepricing.com](https://www.usagepricing.com/blueprint/activity/crustdata-2026-11-24-pricing-page-rate-table-removed)).

**Watchers (credits):**

| Watcher type | 30-day SLA | 1-day SLA |
|---|---|---|
| New person matching a saved search | 0.5 per new person | 150 |
| Tracked person who changes jobs | 5 per changed person | 150 |
| New company | 2 per new company | 150 |
| Tracked company that changes, e.g. raises funding | 5 per changed company | not available |

Empty runs are free ([pricing docs](https://docs.crustdata.com/general/pricing.md)). These map onto Recruitcha's "Monitor Job Changes" and funding signals. Crustdata's YC launch says it ingests funding announcements, SEC filings and web traffic ([YC Launch](https://www.ycombinator.com/launches/M6F-crustdata-live-company-and-people-data-via-apis)).

**Rate limits:** self-serve tiers allow only **5–30 requests per minute per endpoint**, and no latency figures are published anywhere ([rate limits](https://docs.crustdata.com/general/rate-limits.md)). **Inference:** a production lead tool needs a negotiated contract, batch endpoints and a local cache of resolved companies and hiring managers.

Two parts of the case studies carry over:
- **HeyGen:** Crustdata is the data layer and Claude the reasoning layer, with outreach personalized from the full profile ([HeyGen case study](https://crustdata.com/casestudies/how-heygen-automated-recruiting-workflows)).
- **CoffeeSpace:** it wanted raw structured data so it could own its own scoring, rather than vendor-ranked matches ([CoffeeSpace](https://crustdata.com/casestudies/coffeespace)). A signal product should own its opportunity score for the same reason.

Read Crustdata critically. Its endpoints say "professional_network" instead of LinkedIn. I could not verify any published lawful-basis statement, DPA or SOC 2 report. Its 2025 posts contain unsourced statistics ([docs](https://docs.crustdata.com/general/rate-limits.md); [Crustdata](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025)). One mechanism is worth wiring in on day one. People who asked to be removed come back as `redacted` and are not billed, and data-export licensees must delete opted-out people within 30 days ([enrich docs](https://docs.crustdata.com/person-docs/enrichment/reference.md); [data-export terms](https://app.crustdata.com/terms/data-export)).

## treg.to works as a prototyping router, not a production data layer

treg.to is not a data company. It is "OpenRouter for agent tools": one token reaches **4,300+ endpoints from 140+ providers**, billed per call from a prepaid balance, and the first $1 is free ([treg.to](https://treg.to); [pricing](https://treg.to/pricing)). Superdesign Dev Pty Ltd operates it. An aggregator lists that company as a Sydney startup of about two people with about $250K in funding; I could not verify this ([EveryDev.ai](https://www.everydev.ai/developers/superdesign)). It launched around 31 August 2026 ([There's An AI For That](https://theresanaiforthat.com/ai/treg/)).

The catalog covers almost every stage of a signal pipeline ([catalog](https://treg.to/catalog)):
- **Job sources:** Greenhouse, Lever and Ashby job boards, SmartRecruiters, Workable, TheirStack and PredictLeads.
- **People and contact data:** 325 endpoints, including PDL, Coresignal, Crustdata, Apollo, Forager, Hunter, Findymail and ZeroBounce.
- **Company and funding data:** Crunchbase at "$0.01 / call" ([treg.to](https://treg.to)).

The terms allow "using the hosted treg.to API inside your own product — with your own billing layer". treg also supports per-customer tagging and budgets ([terms](https://treg.to/terms); [integrate.md](https://treg.to/integrate.md)).

The reasons not to run production on it are just as explicit:
- The service "is in early access with no uptime promise… nothing here is an SLA" ([terms](https://treg.to/terms)).
- Liability is capped at the greater of 12 months' fees or US$100 ([terms](https://treg.to/terms)).
- You indemnify treg for any violation of an upstream provider's terms, and "you must follow each provider's terms for the data you receive" ([terms](https://treg.to/terms)).
- Routed people search can be served by any of 26 providers. **Unless you pin the provider, you cannot tell whose license governs a hiring-manager record you store** ([catalog search](https://treg.to/catalog/search?q=search+people+by+job+title+skills+and+location)).
- treg itself warns that "a LinkedIn-only provider often returns a former employer" ([llms.txt](https://treg.to/llms.txt)). That is a serious flaw for a product whose whole value is reaching the *current* hiring manager.

**Verdict (inference):** use treg in the first two weeks to benchmark people-data vendors, email finders and job feeds on your own known-answer set. The cost is cents. Then sign direct contracts with one or two primary vendors. Keep treg only as an optional bring-your-own-key router, since calls on your own keys are not metered ([pricing](https://treg.to/pricing)).

## A working lead pipeline: six stages at seven to eleven cents per lead

The pipeline uses each vendor only for what it does best and leaves contact spend until the end. Prices are list prices from the cited pages. Per-lead figures are my arithmetic.

| Stage | What it does | Recommended vendor(s) | Listed price |
|---|---|---|---|
| 1. Job ingestion | Crawl new postings daily; flag roles still open at 35+ and 65+ days | Self-built crawler on public ATS boards (Greenhouse, Lever, Ashby, Workable, SmartRecruiters first). TheirStack or PredictLeads for long-tail coverage ([treg catalog](https://treg.to/catalog)) | Crawler: compute only (assumption). Crustdata job search at 0.03 credits/result as fallback ([pricing docs](https://docs.crustdata.com/general/pricing.md)) |
| 2. Company resolution and company signals | Map each posting to a canonical company; watch for funding and headcount changes | Crustdata Company Identify plus company entity watcher. Crunchbase via treg for funding checks | 0.2 credits per identify; 5 credits per changed company (30-day SLA); Crunchbase $0.01/call ([pricing docs](https://docs.crustdata.com/general/pricing.md); [treg.to](https://treg.to)) |
| 3. Hiring-manager mapping | Search current employees by function and seniority; an LLM picks the most likely manager for the role | Crustdata Person Search (MVP); Coresignal at scale | Crustdata 0.03 credits/result base (0.23 with experience fields). Coresignal search free; full record 20 credits ≈ $0.03 on Premium ($1,500 for 1M credits) ([Coresignal docs](https://docs.coresignal.com/pricing)) |
| 4. People signals | New people entering target seats; tracked managers who change jobs | Crustdata person discovery and person entity watchers | 0.5 credits per new person; 5 per changed person (30-day SLA) ([pricing docs](https://docs.crustdata.com/general/pricing.md)) |
| 5. Contact waterfall | Find the work email, then verify it | Findymail (charges only for verified emails), then Hunter or Prospeo as fallback, then MillionVerifier | Findymail $49 per 1,000; Hunter $49 per 2,000 credits; MillionVerifier $89 per 50K ([LeadMagic](https://leadmagic.io/blog/findymail-pricing); [Prospeo](https://prospeo.io/s/hunter-pricing); [SyncGTM](https://syncgtm.com/blog/millionverifier-review-2026)) |
| 6. Score, pitch, export | Weighted 0–100 score (open roles, stale age, funding, recent hire, headcount growth) with reasons; grounded pitch lines; push to Instantly, HeyReach, HubSpot, Loxo, Recruiterflow or a webhook | Deterministic scorer plus a small LLM with structured output; native connectors | LLM: low single-digit dollars per 1,000 leads (assumption; prices not verified) |

Two design choices drive the economics.

**First, do not buy the job feed at Recruitcha's scale.** Pulling 200,000 job results a day through Crustdata's job search at 0.03 credits each is 6,000 credits a day, or about **$18,000–$54,000 a month**. Crawling public ATS boards costs only compute, so buy coverage only for the long tail. This rests on my arithmetic and on an inference that ATS board endpoints are freely crawlable. treg lists Greenhouse, Lever and Ashby among routes it serves on "a verified free public route if one exists" ([llms.txt](https://treg.to/llms.txt)).

**Second, do not buy emails from your people-data vendor at list price.** Crustdata's 1.5 credits for a verified business email comes to $0.15–$0.45. That alone can exceed Recruitcha's effective $0.21 per lead. Findymail's pay-on-verified pricing is about $0.05.

Adding up the cost per lead:
- Hiring-manager lookup: $0.015–$0.045 (five base search results), or about $0.03 per full Coresignal record
- Verified email: about $0.05
- Verification: under $0.002
- LLM pitch: about $0.01

That gives **roughly $0.07–$0.11 per delivered lead**, a 50–65% gross margin at Recruitcha's prices before infrastructure. If hiring-manager mapping needs premium experience fields on every result, the lookup alone can reach $0.35, so filter on cheap fields and enrich only the chosen manager.

Recruitcha's most distinctive feature is scanning the user's own LinkedIn network. Copying it would need a session API like Unipile: €49 a month for up to 10 accounts, then €3–€5 per account ([Unipile](https://www.unipile.com/pricing-api/)). Leave it out of the MVP, the same way Recruitcha's own job features work without LinkedIn. You can offer warm-intro matching later from a CSV of connections the user exports themselves.

### Phased MVP plan

| Phase | Timing (inference) | Build | Exit criterion |
|---|---|---|---|
| 0. Vendor bake-off | Weeks 0–2 | Run 100–500 known hiring managers and recent job changers through PDL, Coresignal, Crustdata, Forager and three email finders via treg. Test two job-data feeds against your crawler | Cost per *usable* lead and current-employer accuracy per vendor ([Crustdata](https://crustdata.com/blog/best-people-search-apis-2026)) |
| 1. Fresh and stale jobs | Months 1–3 | Crawler for the top 5–10 ATS boards, stale-job flags, company identify, hiring-manager mapping, Findymail→MillionVerifier, LLM pitch, CSV/webhook/Instantly/HeyReach export, suppression list, provenance columns | 5–10 paying design-partner agencies; hard bounce under 3% |
| 2. Signal depth | Months 3–6 | Funding and company-change watchers, job-change watchers, a 0–100 stacked score, CRM connectors (HubSpot, Loxo, Recruiterflow), credit billing, retention jobs | Gross margin above 60% per lead; weekly active seats |
| 3. Scale and trust | Months 6–12 | Direct annual vendor contracts, a cached hiring-manager graph with a refresh-by-risk policy, published DPA and sub-processor list, Art. 14 notice tooling for EU leads, DROP integration if broker-registered | Ready for enterprise staffing-firm procurement |

The 2–4 month timeline for 2–4 engineers is an inference. It comes from Juicebox's record of four people serving about 2,000 customers ([TechCrunch](https://techcrunch.com/2025/09/25/juicebox-raises-30m-from-sequoia-to-revolutionize-hiring-with-llm-powered-search)). A signal product needs less ranking research than a search product, so the estimate is if anything conservative.

### Monthly costs scale with leads and watched accounts, not seats

| Line item | Pilot: 10 seats, 5,000 leads/mo, 2,000 watched accounts | Growth: 100 seats, 50,000 leads/mo, 20,000 watched accounts |
|---|---|---|
| Company identify, hiring-manager search, job-change and funding watchers | About 3,400–8,400 Crustdata credits ≈ **$340–$2,500** | Coresignal Premium **$1,500** for mapping, plus about 26,000 Crustdata credits for identify and watchers ≈ **$2,600–$7,800** at list |
| Email finding | Findymail ≈ **$245** | **Up to ≈ $2,450** at entry rates (volume tiers not published) |
| Verification | **≈ $20–$40** | **$89** (MillionVerifier 50K pack) |
| LinkedIn network feature (optional, high risk) | €49 | ≈ €300–€500 |
| LLM scoring and pitch (assumption) | Under $100 | A few hundred dollars |
| Hosting, crawler, database, observability (assumption) | A few hundred dollars | ≈ $1,000–$2,000 |
| **Approximate total** | **≈ $0.9K–$3.4K** | **≈ $8K–$15K** |
| Revenue at Recruitcha prices ($159–$299/seat) | $1,590–$2,990 | $15,900–$29,900 |

At list prices, watchers become the largest cost line at scale. There are two ways to control them. Watch only the target accounts customers actually select. And use the free crawled job feed as the primary trigger, with paid watchers confirming or enriching what it finds. If you pay Crustdata's top credit rate, the pilot can lose money, which is why the bake-off and a negotiated contract come before growth. Coresignal limits EEA and UK records, so check coverage before selling into European agencies ([Crustdata](https://crustdata.com/blog/best-candidate-enrichment-apis)).

## Legal risk concentrates in LinkedIn access and broker status

**LinkedIn access is the risk that can end the company.** US courts now draw the line at logging in.

Logged-out scraping of public pages has won twice in district court:
- In *Meta v. Bright Data*, the court held Meta's terms did not reach logged-out scraping ([TechCrunch](https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued)).
- In *X v. Bright Data*, X's contract claims were held preempted by copyright law ([Skadden](https://skadden.com/insights/publications/2024/05/district-court-adopts-broad-view)).

Logged-in and fake-account collection keeps losing:
- **hiQ** ended with a **$500,000 judgment** and a permanent injunction ([Proskauer](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/)).
- **Proxycurl**, a business of about $10M, shut down on 4 July 2025, about six months after being sued. Its injunction required it to notify its customers ([Nubela](https://nubela.co/blog/goodbye-proxycurl/); [LinkedIn](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData)).
- **ProAPIs** is being sued for an alleged fake-account network that sold data for up to $15,000 a month ([The Record](https://therecord.media/linkedin-sues-data-scraping-company)).

LinkedIn's User Agreement §8.2 bans bots, scraping by browser plugin, and monetizing its data, including data "obtained via third parties such as data aggregators" ([LinkedIn](https://www.linkedin.com/legal/user-agreement)).

For a signal product, the hiring-post and network-scan features carry the most exposure. Recruitcha's credential-based scan puts its customers' accounts at risk of restriction. Scraped post feeds such as Apify's $2-per-1,000-posts actors can disappear overnight if LinkedIn enforces against them ([Apify](https://apify.com/harvestapi/linkedin-profile-posts/pricing)).

**Europe punishes opaque contact enrichment.** KASPR is the closest precedent to a hiring-manager email tool. The CNIL fined it **€240,000** for collecting LinkedIn contacts users had restricted, for a five-year retention period that reset on every job change, for English-only Art. 14 notices, and for answering access requests by citing only "publicly available sources" ([CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000)). KASPR then deleted its entire database ([CNIL](https://www.cnil.fr/en/closure-order-issued-against-kaspr)). Poland's Bisnode decision held that a notice on a website does not satisfy Art. 14 ([Blake Morgan](https://blakemorgan.co.uk/digital-marketing-agency-bisnode-fined-by-the-polish-dpa-for-failing-to-be-transparent-with-data-subjects)).

Recruitcha sells into the UK and Europe ([Snov.io](https://snov.io/testimonials/snovio-recruitcha-gtm-case-study)). It also tracks job changes, which is exactly the trigger that reset KASPR's retention clock. Yet it publishes none of the Art. 14 machinery.

**In the US, owning the hiring-manager database makes you a broker.** Since **1 August 2026**, California's DROP platform has required registered data brokers to process deletion requests at least every 45 days. The penalty is **$200 per request per day**, and the first broker fine was $116,490 ([CalPrivacy](https://privacy.ca.gov/drop-for-data-brokers/); [Paul Weiss](https://www.paulweiss.com/insights/client-memos/california-privacy-protection-agency-s-first-enforcement-action-against-data-broker-signals-industry-scrutiny)). **Inference:** Recruitcha's "we do not maintain our own database" wording looks designed to avoid broker classification. A builder that caches hiring managers to save money should assume it needs to register and integrate with DROP.

Outreach channel rules:
- **Email:** cold B2B email to hiring managers is opt-out-based under CAN-SPAM. Sending at volume also triggers Gmail's bulk-sender rules: SPF, DKIM and DMARC, one-click unsubscribe, and a spam rate under 0.3% ([Google](https://support.google.com/a/answer/14229414)).
- **SMS and calls:** autodialed or AI-voice calls and texts to mobiles still need prior consent under the TCPA ([MoFo](https://mofo.com/resources/insights/250130-eleventh-circuit-vacates-fcc-s-tcpa-one-to-one-consent-rule)). Phone and SMS should not be default export channels.

The controls to build in from day one:

| Control | Implementation for the lead tool | Grounding |
|---|---|---|
| Sourcing policy | Licensed vendors with provenance warranties and indemnity; no fake or rented accounts; no LinkedIn-scraping extensions; LinkedIn network features opt-in or omitted; stop on any cease-and-desist | hiQ, Proxycurl and ProAPIs outcomes ([Proskauer](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/)) |
| Field-level provenance | Store vendor, endpoint and date for every hiring-manager field; answer access requests with the specific source | KASPR ([CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000)); Crustdata guidance ([Crustdata](https://crustdata.com/blog/best-candidate-enrichment-apis)) |
| Art. 14 notice for EU/UK leads | Export a notice snippet in the recipient's language (source, purpose, retention, objection link) that the first email must carry; block EU exports to sequencers that drop it | KASPR; Bisnode |
| Global suppression list | Hashed and permanent; fed by unsubscribes synced back from sequencers, objections, DROP pulls every 45 days, and vendor `redacted` flags; checked before every enrichment so you never pay to re-find an opted-out person | [CalPrivacy](https://privacy.ca.gov/drop-for-data-brokers/); [Crustdata docs](https://docs.crustdata.com/person-docs/enrichment/reference.md) |
| Retention | Delete unexported leads after a short fixed window; do not reset the clock when a job-change watcher fires | KASPR |
| Governance and contracts | Legitimate-interests assessment for prospecting; published DPA, sub-processor list and controller/processor split (all missing at Recruitcha) | [Recruitcha Terms](https://www.recruitcha.ai/legal/terms) |
| Deliverability guardrails | Per-seat export caps, verified-only email export, bounce monitoring, unsubscribe sync from Instantly and HeyReach | [Google](https://support.google.com/a/answer/14229414) |
| Channel limits | Email by default; phone exported only for manual dialing; no automated SMS or voice without consent capture | [MoFo](https://mofo.com/resources/insights/250130-eleventh-circuit-vacates-fcc-s-tcpa-one-to-one-consent-rule) |

## Candidate sourcing differs in four places, all of them harder

If you later add a candidate-sourcing module, the company resolution, people search, watchers, contact waterfall, provenance and suppression layers carry over unchanged. Four things change:

1. **Search becomes the product.** An LLM turns a job description into hard filters plus must-have and nice-to-have criteria, which the recruiter approves. Retrieval runs filter-first to about 1,000 people. A reranker cuts that to 100–200, then an LLM judge gives a verdict per criterion. LinkedIn uses this pattern, and Cohere reranking costs about $2 per 1,000 searches ([LinkedIn Engineering](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant); [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1); [Pinecone](https://docs.pinecone.io/models/cohere-rerank-3.5)).
2. **Contact data shifts to personal emails and phones.** Crustdata charges 2 credits each; ContactOut, SignalHire and Nymeria are alternatives. The data cost runs **$17–$51** for Crustdata's sample job of 1,000 results, 100 profiles and 20 emails ([Crustdata](https://crustdata.com/blog/best-candidate-enrichment-apis)).
3. **Bias becomes a product risk.** Embedding models preferred white-associated names in 85.1% of resume-retrieval tests ([UW News](https://www.washington.edu/news/2024-10-31/ai-bias-resume-screening-race-gender)).
4. **The ranking AI becomes regulated.** It is EU AI Act Annex III high-risk from **2 December 2027**, falls under NYC LL144 bias audits, and triggers Illinois notice rules ([Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes); [Nelson Mullins](https://www.nelsonmullins.com/insights/alerts/privacy_and_data_security_alert/all/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law-privacy)).

**Inference:** scoring hiring managers as sales prospects is not "recruitment or selection". That is why the lead tool is the lower-regulation way to build the shared data layer first.

## Conclusion

Recruitcha's moat is workflow, not data, and its own privacy policy says it holds no contact database. What it sells is the timing of stale jobs, the mapping to the right hiring manager, and one-click export into tools agencies already use. All of that can be rebuilt from public ATS boards and a licensed people API for about a dime per lead. A builder who crawls jobs directly and keeps email-finding off the people-data vendor's invoice comes out ahead on economics. A builder who treats paid watchers and LinkedIn-derived feeds as optional, replaceable layers comes out ahead on continuity.

The clearest way to differentiate is to invert Recruitcha's legal posture: publish the DPA, name the sources, ship Art. 14 notices and a synced suppression list, and stay out of LinkedIn sessions. Enterprise staffing firms, the ones whose logos Recruitcha displays, can sign that product without their legal teams flinching. Being acceptable to those firms is worth more than a warm-intro feature built on borrowed LinkedIn credentials.
