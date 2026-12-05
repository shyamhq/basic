# treg.to: profile and fitness as the data/search layer for an AI recruiting platform

Research date: 5 December 2026. Pages fetched directly from treg.to on this date (homepage, /llms.txt, /pricing, /terms, /privacy, /catalog, /integrate.md, /skill.md, /people-search, and the unauthenticated catalog search API). www.treg.to returns a 301 to treg.to. app.treg.to, docs.treg.to and api.treg.to did not answer through this environment's proxy (502 on CONNECT), so they may not exist; docs live at treg.to/tutorial, treg.to/docs and the .md files. The GitHub repo (github.com/superdesigndev/treg) could not be read from this session (access blocked), so star counts, commit history and license file text are unverified.

Main finding: treg.to is not a URL shortener and not a people-data company. It is a pay-per-call API gateway ("OpenRouter for agent tools") that resells or relays about 140 third-party data providers, including People Data Labs, Coresignal, Crustdata, Apollo, Forager, Aviato and several LinkedIn scrapers. It owns no dataset of its own.

## 1. What is treg.to, and who runs it?

### Takeaway
treg ("tools-registry") is an early-access, open-source tool catalog and credential gateway for AI agents. One token and one base URL reach 4,300+ endpoints from 140+ providers, billed per call from a prepaid balance. It is run by Superdesign Dev Pty Ltd, a small Sydney startup founded by Jason Zhou, also known for the Superdesign AI design agent. It launched publicly around late August or early September 2026.

### Cited Findings
- The homepage describes treg as an "OpenRouter for agent tools and data, pay per call": one credential reaches 4,300+ endpoints from 140+ providers, with credentials "injected server-side, never on a machine." — [treg.to](https://treg.to)
- llms.txt describes it as "OpenRouter, but for agent tools instead of models", covering SEO/SERP data, backlinks, social profiles, people and company enrichment, ads, web scraping, and media generation. It says treg "holds those accounts and bills a fraction of a cent per call." — [treg.to/llms.txt](https://treg.to/llms.txt)
- Operator: "Treg (also called tools-registry) is operated by Superdesign Dev Pty Ltd." Terms are governed by Delaware law. — [treg.to/terms](https://treg.to/terms)
- The Terms (last updated 20 Nov 2026, effective 22 July 2026) say the hosted service "is in early access with no uptime promise", with "no uptime commitment and no support commitment… nothing here is an SLA." — [treg.to/terms](https://treg.to/terms)
- It is open source. The Terms state the license as the "tools-registry License (Apache 2.0 plus additional terms)", which bars redistributing the code "as a competing hosted, managed, or embedded registry service". The homepage says "100% open source" under Apache 2.0, with code at github.com/superdesigndev/treg. — [treg.to/terms](https://treg.to/terms); [treg.to](https://treg.to)
- Company (aggregator data, not verified against ASIC):
  - Superdesign Dev Pty Ltd was incorporated 4 Sept 2025 and is based in Sydney.
  - Founder & CEO is Jason Zhou (Zilin Zhou), formerly a product designer at PayPal.
  - About 2 employees, and about $250K total funding from the TinyFish Accelerator and Mango Capital (early 2026).
  - The profile lists treg as a Superdesign tool.
  
  Source: [EveryDev.ai Superdesign profile](https://www.everydev.ai/developers/superdesign)
- A launch write-up dated 2 Sept 2026 describes treg as an open-source proxy giving agents "2,600+ paid API endpoints from about 40 providers through a single token", with $1 free credit. It credits the X announcement to Jason Zhou and the repo to superdesigndev. — [AlphaSignal](https://alphasignal.ai/news/treg-gives-ai-agents-access-to-2-600-paid-api-tools-for-pennies.md)
- A directory listing gives the initial release as 31 Aug 2026. — [There's An AI For That](https://theresanaiforthat.com/ai/treg/)
- The catalog has grown quickly. The Sept 2026 coverage cited 2,600+ endpoints and about 40 providers. The site now says 4,300+ endpoints and 140+ providers. — [AlphaSignal](https://alphasignal.ai/news/treg-gives-ai-agents-access-to-2-600-paid-api-tools-for-pennies.md); [treg.to](https://treg.to)
- The X handle is @treg_ai, and there is a Discord. The footer also has comparison pages: "treg vs Clay / Composio / Zapier MCP / Apify / OpenRouter". — [treg.to](https://treg.to)

### Inferences
- treg is a very young product, about 3 months public, from a roughly 2-person company. It changes fast: the Terms were updated 20 Nov and the Privacy Policy on 1 Dec 2026.
- treg positions itself against Clay, Composio, Zapier MCP and Apify, which are gateway and workflow tools. It does not position itself against PDL, Coresignal or Crustdata, which are data owners. It is a broker.

### Gaps
- Funding, headcount and founder details come only from one aggregator (EveryDev.ai). I did not verify them against the ASIC register or LinkedIn.
- I could not read GitHub stars, contributors or the exact LICENSE text (repo access blocked from this session). One search-engine summary claimed an AGPL license, which conflicts with the Terms' "Apache 2.0 plus additional terms". I could not verify the AGPL claim and treat the Terms as authoritative.

## 2. What data does it provide, and where does it come from?

### Takeaway
treg has no proprietary data. It relays calls to upstream vendors and returns their answers verbatim. For recruiting-relevant data it fronts 325 "People & contact" endpoints, 308 "Company data" endpoints, 116 LinkedIn endpoints, and job-board/ATS sources such as Greenhouse, Lever, Ashby, SmartRecruiters, Workable and TheirStack. Data provenance is whatever each upstream vendor uses. That includes licensed or compiled datasets (PDL, Coresignal, Crustdata) and scraper-based LinkedIn sources (Apify, Bright Data, HarvestAPI, AnyAPI and others). treg itself notes that LinkedIn profiles have "no official API".

### Cited Findings
- llms.txt describes the model: when no team key exists, treg serves the call "on a verified free public route if one exists, otherwise on treg's own account, billed per call". The provider's answer "comes back verbatim." — [treg.to/llms.txt](https://treg.to/llms.txt)
- The "People & contact data" category ("role, company, email, phone") has 325 endpoints and 54 capabilities, priced "from $0.0001/success". Providers include:
  - AI Ark, Apollo.io, Aviato, ContactOut, Coresignal, Crunchbase, Crustdata, Datagma, Diffbot
  - Dropcontact, Enrichlayer, Exa, Fiber AI, Findymail, Forager, HarvestAPI, Hunter, Icypeas
  - LeadMagic, Lusha, MillionPhones, Ocean.io, People Data Labs, Prospeo, Sixtyfour AI
  - Surfe, Tomba, Village.ai, Wiza, ZeroBounce, and others
  
  Source: [treg.to/catalog](https://treg.to/catalog)
- The LinkedIn category ("People, companies, posts, comments and engagement data from LinkedIn") has 116 endpoints and 37 capabilities, priced "from $0.00045/success". Providers: Adyntel, AnyAPI, Apify, Bright Data, ContactOut, Crawl4AI, Enrichlayer, Fetchin, Fiber AI, HarvestAPI, Just One API, LeadsForge, LimaData, LinkedIn (official OAuth), MoltSets, ScrapeCreators, TikHub, Village.ai. — [treg.to/catalog](https://treg.to/catalog)
- Job and ATS sources in the catalog include Greenhouse Job Board, Lever, Ashby job boards, SmartRecruiters, Workable, TheirStack, PredictLeads, Hirebase, JobsPipe and MobiusEngine.ai Jobs Data. — [treg.to/catalog](https://treg.to/catalog)
- The unauthenticated catalog search API, queried with "search people by job title skills and location", returned:
  - `treg.people.search`: "routed: best of 26 providers… find people by a free-text description, or by company domain / title / country"
  - `treg.people.enrich`: "routed: best of 35 providers"
  - Direct people-search endpoints for `pdl.people.search`, `forager.people.search` (title, skills, place, employer size/funding/tech), `icypeas.people.search` (title, company, seniority, skills, school, location, years of experience), `oceanio.people.search`, `crawl4ai.people.search` and `anyapi.linkedin.search_profiles_email` (LinkedIn profile search with a work email)
  - Enrichment endpoints `forager.people.enrich` (headline, skills, every role, education, certifications, patents) and `aviato.people.enrich`
  
  Source: [treg.to/catalog/search API](https://treg.to/catalog/search?q=search+people+by+job+title+skills+and+location)
- The People Search landing page claims "1B+ contacts" across "Apollo, Hunter, Tomba, People Data Labs". It lists "LinkedIn profiles" as "no official API". It is marketed for GTM and B2B prospecting, not explicitly for recruiting. — [treg.to/people-search](https://treg.to/people-search)
- An HN post titled "Treg People API powered by TypeSafeAI" (26 Nov 2026) links to treg.to/people-search. It had 4 points and 1 comment. — [HN Algolia](https://hn.algolia.com/api/v1/search?query=treg.to&restrictSearchableAttributes=url); TypeSafe AI also appears as a sub-processor that "ranks search results" — [treg.to/privacy](https://treg.to/privacy)
- treg warns that a found email or phone "is the provider's best match, not a confirmed one". It also warns that "a LinkedIn-only provider often returns a former employer." — [treg.to/llms.txt](https://treg.to/llms.txt)
- Search filters are "best-effort". A strict-filter header drops rows that clearly break location or company filters, and providers may treat some filters only as hints. — [treg.to/llms.txt](https://treg.to/llms.txt); [treg.to/skill.md](https://treg.to/skill.md)
- There is a people opt-out list: "Where the deployment enables its people opt-out list, a people tool answers 451 `opted_out`… another provider will refuse too." — [treg.to/skill.md](https://treg.to/skill.md)

### Inferences
- For candidate sourcing, treg gives one integration across many people-data vendors, with waterfall routing ("cheapest first, fall through on miss"). Result quality, freshness, field schema and legal provenance vary by whichever provider served each row. Routed results are therefore heterogeneous unless you pin a provider.
- Much of the LinkedIn coverage relies on scraping vendors. That carries the LinkedIn enforcement risk discussed in section 5.

### Gaps
- treg does not publish total unique-profile coverage, freshness, or per-country coverage for the routed people search. The "1B+ contacts" claim is an aggregate marketing figure.
- I found no description of exactly what TypeSafe AI contributes to "Treg People API" beyond ranking search results.

## 3. API: endpoints, auth, rate limits, pricing

### Takeaway
treg has a full public API (HTTP, MCP and CLI) with token auth, per-customer tagging, budgets and invoicing endpoints, so it is designed to be embedded in other products. Pricing is prepaid pay-per-call at the "provider's own rate" with "0% markup", $1 free, and no subscription or seats. There is no fixed published rate limit: it relays upstream limits and has team concurrency/rate caps, and there is no SLA.

### Cited Findings
- Call methods and auth:
  - HTTP: `GET/POST https://treg.to/call/<endpoint-id>` with header `X-Treg-Token`.
  - MCP server at `https://treg.to/mcp/` (bearer or OAuth), with tools `catalog_search`, `catalog_get`, `call`, `balance` and others.
  - A CLI (`treg`).
  - Catalog discovery needs no auth: `GET /catalog/search?q=…` and `GET /catalog/endpoints/<id>`.
  
  Sources: [treg.to/integrate.md](https://treg.to/integrate.md); [treg.to/llms.txt](https://treg.to/llms.txt)
- Drop-in proxy paths: `https://treg.to/call/<provider>/<path>` mirrors a provider's own API paths, for example DataForSEO. — [treg.to/llms.txt](https://treg.to/llms.txt)
- Response headers report the cost and call id: `X-Treg-Cost-Micro` and `X-Treg-Call-Id`. Provider responses are relayed unchanged, and "a 4xx/5xx from the provider costs nothing." — [treg.to/integrate.md](https://treg.to/integrate.md)
- Building for resale is supported. `X-Treg-Meta: customer=…` tags calls (up to 5 key=value pairs). `PUT /orgs/<id>/budgets/customer/<id>` sets per-customer daily caps. `GET /orgs/<id>/usage/by-tag` returns invoicing data. Tokens can be pinned to one customer. "Managed Auth" lets end users connect their own OAuth accounts. — [treg.to/integrate.md](https://treg.to/integrate.md)
- Per-customer caps "are advisory, not exact" and can overshoot under concurrency. Audit rows "are shed under load", so billing must come from the ledger. — [treg.to/integrate.md](https://treg.to/integrate.md)
- Rate limits:
  - "treg sets no per-token concurrency limit, and a provider's own rate limits are relayed as they are."
  - When treg's shared account for a provider is saturated, calls get 429 `share_busy` or `provider_rate_limited`.
  - Team-level 429 `org_concurrency_limit` and `org_rate_limit` exist, plus `platform_daily_cap_reached`.
  - The Terms mention "per-member daily call caps and egress restrictions."
  
  Sources: [treg.to/skill.md](https://treg.to/skill.md); [treg.to/integrate.md](https://treg.to/integrate.md); [treg.to/terms](https://treg.to/terms)
- Pricing:
  - "A prepaid balance, metered per call at the provider's own rate, with no markup. The first $1.00 is free."
  - No subscription, seats or monthly minimum.
  - Calls on your own key (BYOK) are never metered.
  - "People & contact data · 325 tools · from $0.0001/success"
  
  Source: [treg.to/pricing](https://treg.to/pricing)
- Example rates:
  - Hunter email lookup "from $0.0005 / call" and Crunchbase "$0.01 / call" — [treg.to](https://treg.to)
  - Apollo "$0.026 / contact" and Tomba "$0.0089 / find" — [treg.to/people-search](https://treg.to/people-search)
- Published receipt: 50 companies became 20 verified leads for "$2.33 total… $0.12 per deliverable lead". — [treg.to/pricing](https://treg.to/pricing)
- Caching: "the team's first call on a question costs full price, later hits 10%, and hits on the team's own key nothing." — [treg.to/skill.md](https://treg.to/skill.md)
- Possible inconsistency in the "0% markup" claim. The integration guide says a cost reservation "is the price at the requested size rounded up to the provider's billing block… plus treg's margin". Cache hits are also billed at 10% of price with no upstream call. — [treg.to/integrate.md](https://treg.to/integrate.md); [treg.to/skill.md](https://treg.to/skill.md); contrast "$0.000 markup" — [treg.to](https://treg.to)
- Routed calls default to `X-Treg-Route-Max-Cost` of $1 per call. A miss can be billed on per-call providers. — [treg.to/skill.md](https://treg.to/skill.md)
- An agent with a stablecoin wallet can pay per call with no account, via an HTTP 402 challenge (x402 / MPP). — [treg.to/llms.txt](https://treg.to/llms.txt)

### Inferences
- treg's own margin seems to come from cache hits, reservation rounding, and possibly volume discounts it gets on shared keys. Its revenue model is not fully transparent.
- At scale, a recruiting platform would pay roughly the upstream list price per call. That is often worse than negotiating a direct annual contract with PDL, Coresignal or Crustdata, which usually carries volume discounts. treg's value is breadth and zero-signup prototyping, not unit cost.

### Gaps
- I found no published numeric rate limits (requests per second, per minute or per day) or throughput guarantees.
- There is no enterprise or volume pricing page. Volume and partnership terms go to dev@treg.to, per [treg.to/llms.txt](https://treg.to/llms.txt).

## 4. Terms of Service and Privacy Policy: permitted use, resale, storage, GDPR/CCPA, sub-processors

### Takeaway
treg explicitly allows calling its hosted API inside your own product and billing your own users. It grants no data rights of its own, though. The Terms push all reselling, redistribution and storage restrictions down to each upstream provider's terms, and you indemnify treg for violations. The Privacy Policy covers treg's account holders, not the people whose data passes through people-search calls. treg does cache provider answers.

### Cited Findings
- Building into a product is allowed: "Using the hosted treg.to API inside your own product — with your own billing layer and the pass-through attribution mechanics — is allowed; that is calling our API, not reselling it. The upstream provider's own limits on reselling its data still apply." — [treg.to/terms §07](https://treg.to/terms)
- "If your product calls treg.to, uses X-Treg-Meta to tag calls by customer, and invoices from usage/by-tag, you are a platform customer of the hosted service — no special agreement is needed." — [treg.to/terms §11](https://treg.to/terms); also [treg.to/llms.txt](https://treg.to/llms.txt): "Building treg into a product that bills its own users is allowed and encouraged."
- On upstream data rights: "Some providers restrict reselling, redistributing, or storing their data. When you build on treg, including inside your own product, you must follow each provider's terms for the data you receive." — [treg.to/terms §05](https://treg.to/terms)
- Acceptable use forbids using treg to "break the terms, rate limits, or anti-abuse measures of any upstream API — including using treg to disguise the origin of automated traffic", and to "send spam or bulk unsolicited email". — [treg.to/terms §07](https://treg.to/terms)
- Indemnity: you indemnify treg against claims "that calls you made violated an upstream provider's terms." — [treg.to/terms §13](https://treg.to/terms)
- Liability is capped at the greater of the fees paid in the prior 12 months or US$100. The service is "AS IS", with no warranty. — [treg.to/terms §10, §12](https://treg.to/terms)
- treg "may change or discontinue the Service". — [treg.to/terms §08](https://treg.to/terms)
- Self-hosting: you may run your own registry for your own organization. You may not offer it to third parties as a "competing hosted, managed, or embedded registry service" without written authorization. — [treg.to/terms §11](https://treg.to/terms)
- White-labeling: the Terms do not mention white-labeling. They permit embedding via the API. They forbid offering the open-source code as a competing hosted registry. — [treg.to/terms](https://treg.to/terms)
- Caching and storage by treg: "We may keep a copy of a provider's answer so the same question can be answered without a new call… A team admin can turn storing answers off." Retention is "Until no longer needed, or earlier on request." — [treg.to/privacy §02, §09](https://treg.to/privacy)
- treg is the data controller for the hosted service. Data is processed mainly in the US under processors' Standard Contractual Clauses. treg states it does not "sell or share personal information as those terms are defined by the CPRA". It honors access, deletion and other rights for everyone. — [treg.to/privacy §01, §10](https://treg.to/privacy)
- Sub-processors:
  - Render (hosting and DB, Oregon), AWS (KMS), Cloudflare, Stripe, PostHog (EU), Intercom, Grafana
  - Vercel AI Gateway (passes requests on to Anthropic or OpenAI)
  - TypeSafe AI (catalog search text, reviews and feedback)
  - OpenRouter, which passes search text to Voyage AI for embeddings
  - WorkOS, Resend, Google Fonts, Dub, Google Ads (hashed emails for Enhanced Conversions)
  - "Upstream APIs you connect"
  
  Source: [treg.to/privacy §06](https://treg.to/privacy)
- The Privacy Policy's collection section covers account email, credentials, call records (caller, tool, method, path, status) and cached answers. It does not set out a legal basis or data-subject process for third-party individuals (for example, candidates) whose data flows through people-data tools. The only related mechanism is the 451 opt-out list "where the deployment enables" it. — [treg.to/privacy](https://treg.to/privacy); [treg.to/skill.md](https://treg.to/skill.md)

### Inferences
- For a recruiting platform the legal burden stays with the startup. You must read and comply with the terms of each underlying vendor that serves your rows: PDL, Coresignal, Crustdata, Apify actors, Bright Data and others. Routed calls can be served by any of 26–35 providers, so you may not control which vendor's terms apply unless you pin providers. That makes storing and displaying candidate profiles in your own database hard to clear legally.
- Under GDPR, a recruiting platform storing EU candidate data would be a controller. treg would sit in the chain as a processor or intermediary, plus the upstream vendors. I found no DPA offered by treg, and no Art. 14 notice mechanism for data subjects.

### Gaps
- I found no Data Processing Agreement, SOC 2 or ISO 27001 report, or security whitepaper beyond the SECURITY.md reference.
- The Terms do not address white-label or OEM rights, exclusivity, or how long you may store data. I found nothing beyond "follow each provider's terms."
- I did not determine whether the people opt-out list is enabled on the hosted treg.to deployment ("where the deployment enables").

## 5. Reviews, community mentions, reliability, legal issues

### Takeaway
Independent coverage is thin and mostly launch write-ups and directory listings. I found no meaningful Reddit, Product Hunt or HN discussion: the HN posts had 2–4 points. There is no track record of reliability, and the vendor makes no uptime promise. I found no legal action against treg itself. Its LinkedIn coverage relies partly on scraping vendors in a category LinkedIn actively enforces against.

### Cited Findings
- Launch coverage (AlphaSignal, 2 Sept 2026) includes no criticism or independent testing. — [AlphaSignal](https://alphasignal.ai/news/treg-gives-ai-agents-access-to-2-600-paid-api-tools-for-pennies.md)
- Explainer and blog coverage exists. — [eesel.ai "What is Treg?"](https://www.eesel.ai/blog/treg); [usecarly.com blog](https://www.usecarly.com/blog/treg/); [essamamdani.com](https://essamamdani.com/blog/treg-openrouter-for-agent-tools-2026)
- Directory listings exist. — [The AI Agent Index](https://theaiagentindex.com/agents/treg-to); [opentools.ai](https://opentools.ai/tools/treg)
- HN posts linking to treg.to: "Treg People API powered by TypeSafeAI" (26 Nov 2026, 4 points, 1 comment) and "Reverse engineer how any company grows" (5 Nov 2026, 2 points). — [HN Algolia API](https://hn.algolia.com/api/v1/search?query=treg.to&restrictSearchableAttributes=url)
- Vendor-published benchmarks include "Claude Code alone at 43% and with treg at 78.2%" across 119 tasks, and an email-finding comparison against Clay. These are self-reported. — [treg.to/people-search](https://treg.to/people-search)
- Reliability: "early access… no uptime commitment and no support commitment." Shared provider accounts can return 429 `share_busy` when saturated. — [treg.to/terms](https://treg.to/terms); [treg.to/skill.md](https://treg.to/skill.md)
- treg itself lists LinkedIn profiles as having "no official API". Its LinkedIn endpoints come from third-party scrapers and data vendors (Apify, Bright Data, HarvestAPI, ScrapeCreators, AnyAPI, etc.). — [treg.to/people-search](https://treg.to/people-search); [treg.to/catalog](https://treg.to/catalog)

### Inferences
- If LinkedIn successfully takes action against an upstream scraping vendor, those treg endpoints would disappear without notice. treg's routing would hide which vendor served a row, which complicates compliance audits.
- Search results for "treg" are dominated by immunology content (regulatory T cells), which makes community signal hard to find. Absence of evidence here is weak evidence.

### Gaps
- I found no Product Hunt page, Reddit threads, G2 or Trustpilot reviews, or status page with uptime history.
- I found no lawsuits or cease-and-desist letters involving treg or Superdesign. I did not research enforcement status for the individual upstream LinkedIn-scraping vendors in this task.

## 6. Bottom line: can a startup use treg directly as its data layer?

### Takeaway
Technically yes, and the Terms explicitly allow embedding the hosted API in a product that bills its own users. It is a poor choice as the primary production data layer for a recruiting platform, but useful for prototyping and long-tail enrichment. treg is a broker with no data of its own, run by an early-stage company of about 2 people, with no SLA and US$100-level liability. Every data-rights question (storing candidate profiles, showing them to customers, GDPR) falls back to dozens of upstream vendor contracts you have not signed directly. Direct contracts with Crustdata, PDL or Coresignal give clear licensing, stable schemas, volume pricing and support. Apify is a similar scraping-based layer with similar LinkedIn risk.

### Cited Findings
- Embedding the hosted API is allowed with no special agreement. Upstream resale and storage limits still apply. — [treg.to/terms §05, §07, §11](https://treg.to/terms)
- There is no SLA. The service may change or be discontinued. — [treg.to/terms §08](https://treg.to/terms)
- People search is routed across 26 providers and enrichment across 35, with best-effort filters and heterogeneous results. — [treg.to/catalog/search API](https://treg.to/catalog/search?q=search+people+by+job+title+skills+and+location); [treg.to/skill.md](https://treg.to/skill.md)
- PDL, Coresignal and Crustdata themselves are in treg's catalog. You can reach them through treg on a pay-per-call basis, or bring your own key (unmetered). — [treg.to/catalog](https://treg.to/catalog); [treg.to/pricing](https://treg.to/pricing)
- The company is about 2 employees with about $250K in funding (aggregator, unverified). — [EveryDev.ai](https://www.everydev.ai/developers/superdesign)

### Inferences
Pros for an AI recruiting startup:
- No signup or contract with each data vendor, and $1 free credit, so prototyping and comparing vendors is fast. treg's per-provider reliability and price data plus its waterfall routing help pick vendors.
- One integration (HTTP or MCP) covers people search, enrichment, email/phone finding and verification, job boards and ATS feeds.
- Built-in per-customer tagging, budgets and usage-by-tag fit a usage-billed SaaS.
- BYOK lets you later plug in your own negotiated PDL, Crustdata or Coresignal keys and keep treg only as a router, unmetered.

Risks:
1. Legal and data-rights opacity. No direct license is granted. Storage and redistribution rights depend on whichever upstream vendor served the row, and you indemnify treg.
2. LinkedIn-scraping exposure through several upstream vendors.
3. Vendor concentration and continuity risk: a tiny early-stage company, no SLA, liability capped around US$100.
4. Inconsistent data schema and quality across routed providers.
5. treg caches answers, and its US sub-processors (including LLM and embedding providers that receive search text) add GDPR surface. There is no DPA found.
6. Unit economics at scale are roughly list price, versus negotiated bulk or dataset deals.

Comparison with alternatives:
- Crustdata, PDL and Coresignal sell people and company data under their own license terms, including bulk dataset licensing. They own the provider relationship and are reachable through treg anyway.
- Apify is a marketplace of scrapers with similar compliance caveats to treg's LinkedIn routes.
- Recommended pattern: use treg for R&D and long-tail enrichment, then sign a direct contract with one or two primary people-data vendors for the core candidate index. Optionally keep treg in front via BYOK.

### Gaps
- I did not verify whether treg offers custom enterprise terms (DPA, SLA, white-label) on request. The only pointer is "For volume or partnership terms, write to dev@treg.to; that is optional." — [treg.to/llms.txt](https://treg.to/llms.txt)
- I did not compare the actual per-profile prices of PDL, Crustdata and Coresignal via treg against their direct list prices. Those vendors' direct pricing is outside this task's scope.
