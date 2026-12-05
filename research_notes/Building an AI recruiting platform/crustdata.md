# Crustdata (crustdata.com): what its blog, docs and product teach about building AI recruiting / people-search / sourcing products

Research date: 2026-12-05. Crustdata is YC F24. Founders: Abhilash Chowdhary (CEO), Chris Pisarski, Manmohit Grewal. It raised a $6M seed led by YC and A Capital, and per press reports grew revenue from $770K to $4M+ in seven months ([YC company page](https://www.ycombinator.com/companies/crustdata); [Crustdata seed post](https://crustdata.com/blog/crustdata-closes-6m-seed-round); [JustAINews](https://justainews.com/companies/funding-news/yc-backed-crustdata-raises-6m-to-power-ai-agents-with-live-data/)).

**Date caveat:** On almost every Crustdata blog and case-study page I fetched, the page metadata says "Dec 4, 2026", which looks like a site-wide re-publish or rebuild, while the byline gives an earlier date. Below I list the byline date and flag the conflict. All vendor claims are Crustdata's own marketing unless noted otherwise.

## 1. Relevant Crustdata blog posts and their key takeaways

### Takeaway
Crustdata's blog is a large SEO-driven library of "how to build" and "X alternatives" posts. The recruiting-relevant posts share one blueprint: search an indexed people DB with structured filters, enrich only the people you shortlist, pay for contact data last, use watchers/webhooks for job changes, and use an LLM (increasingly Claude via MCP) for judgment-based ranking. Concrete technical depth (filter syntax, normalization, credit math) appears mostly in the 2026 posts. The 2025 posts are high-level and contain unsourced statistics.

### Cited Findings

**"Recruiting Enrichment APIs Compared: 10 Candidate Enrichment APIs for Platform Builders (2026)"**, byline May 24, 2026, by Manmohit Grewal, reviewed by Abhilash Chowdhary ([link](https://crustdata.com/blog/best-candidate-enrichment-apis))
- It compares 10 vendors: Apollo, Cognism, ContactOut, Coresignal, Crustdata, Enrich Layer, Exa, People Data Labs, RocketReach and SignalHire. Details are in section 4 ([source](https://crustdata.com/blog/best-candidate-enrichment-apis)).
- **Architecture advice** ([source](https://crustdata.com/blog/best-candidate-enrichment-apis)):
  - Separate the layers. Enrich employers once and reuse that data across candidates. Search for people, read profiles, and pay for contact details only for people you will actually contact.
  - Search your own database first and use vendors only to fill gaps.
  - Run a waterfall: pass unfilled records to the next provider, and add providers only where they find people the others miss.
  - Refresh by risk. Prioritise people likely to move, such as those in their first two years in a role, and refresh before scoring.
  - Track provenance: store the source and date for every field.
  - Benchmark on 100 to 500 known candidates, including recent job changers, and count wrong matches separately from blank records.
  - Confirm caching rules and keep exclusion lists so you never pay twice for the same person.
- **Sample-job cost comparison** (1,000 search results, 100 profiles read, 20 personal emails) ([source](https://crustdata.com/blog/best-candidate-enrichment-apis)):

  | Vendor | Cost for the sample job |
  |---|---|
  | Apollo | ~$2 |
  | SignalHire | ~$7 |
  | Crustdata | $17–$51 (170 credits) |
  | Coresignal | ~$43 (work email only) |
  | Enrich Layer | ~$85 |
  | People Data Labs | ~$280 at the Pro rate |
  | Cognism, ContactOut, Exa, RocketReach | no public price |

- It notes that Explorium's AgentSource API ends on December 2, 2026 ([source](https://crustdata.com/blog/best-candidate-enrichment-apis)).

**"Best People Search and Lookup APIs in 2026"**, byline Nov 24, 2026, by Chris Pisarski, reviewed by Nithish A. ([link](https://crustdata.com/blog/best-people-search-apis-2026))
- It compares People Data Labs, Apollo, Coresignal, Crustdata, ZoomInfo, Cognism, Lusha, RocketReach and Exa, plus the US consumer-identity tools Trestle and Searchbug ([source](https://crustdata.com/blog/best-people-search-apis-2026)).
- It says Proxycurl is "no longer in service": it shut down in July 2025 and its team now works on NinjaPear. Clearbit's free tools were sunset in April 2025 and its Logo API in December 2025 after the HubSpot acquisition ([source](https://crustdata.com/blog/best-people-search-apis-2026)).
- It advises testing with a representative sample and computing **cost per usable record** ([source](https://crustdata.com/blog/best-people-search-apis-2026)).
- An older version of this list exists at "8 Top People Data Search APIs in 2026" ([link](https://crustdata.com/blog/the-best-people-search-apis-in-2025)). I did not fetch it.

**"How to Build Recruiting Search That Normalizes Skills, Languages, Universities, and Company Entities"**, byline May 3, 2026, by Chris Pisarski ([link](https://crustdata.com/blog/how-to-build-recruiting-search-normalization))
- **Skills:** build OR-blocks of variants with the fuzzy `(.)` operator, use substring matching and a client-side synonym map, and extract skills from experience text when the skills array is empty ([source](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).
- **Languages:** handle native-script and regional variants (e.g. "Portuguese" vs "Português") with substring filters or OR-blocks, backed by a prefetched canonical map ([source](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).
- **Universities:** call the school autocomplete endpoint (`GET /screener/linkedin_filter/autocomplete?filter_type=school`) and OR every returned variant ([source](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).
- **Companies:** use a two-step flow. Resolve the name to a canonical company ID or URL with `POST /screener/identify`, which the post says is free and returns ranked matches with domain, headcount and revenue. Optionally have the user confirm, then filter people by `current_company_url` instead of the raw name ([source](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).
- **Endpoint version:** these are the older `/screener/...` endpoints. The current docs use `/person/search`, `/company/identify` and so on under API version 2025-11-01 (see section 2).
- **Two build paths:** (a) a direct API path, where engineers build OR-filters, synonym maps and disambiguation themselves; (b) a Claude + MCP path, where a "normalization skill" pasted into project instructions makes the agent expand variants and confirm companies. It also recommends mapping internal ATS taxonomies onto the vendor's canonical value lists as a one-time integration ([source](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).

**"How to Automate Candidate Sourcing with Claude Code"**, byline Apr 25, 2026, by Chris Pisarski, reviewed by Manmohit Grewal ([link](https://crustdata.com/blog/automate-candidate-sourcing-claude-code))
- **Agentic workflow** ([source](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)):
  1. Install the Crustdata plugin, which bundles an MCP server and a `/crustdata:candidate-sourcing` skill.
  2. Store firm, client and role rules in layered CLAUDE.md files.
  3. Write a rubric with three parts: must-haves enforced as search filters, must-haves judged by the LLM, and weighted signals that sum to 100. Add a recall list of about 10 known-good candidates.
  4. Size the pool, then pull and score batches of 25. Stop after 3 rounds, or when two rounds add no new high scores.
  5. Dedupe with `post_processing.exclude_profiles` against people already reviewed or already in the ATS.
  6. Batch roles with `claude -p` loops.
  7. Write outputs to `shortlist.csv`, `notes.md` and `run-log.txt`.
- **Key design principles** ([source](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)):
  - Put objective criteria in search filters, since you pay only for matches. Leave judgment-based criteria to the LLM, which returns a score plus a one-line reason for each person.
  - Use a live people DB because the LLM has a knowledge cutoff.
  - CLAUDE.md rules are context, not enforcement, so repeat hard rules in the filter and re-check them at export.
  - Score only on job-related criteria, exclude proxies for age, gender or ethnicity, and keep a human as the final decision-maker.
  - If the search misses 8 or more of your 10 known candidates, the coverage or query is inadequate.
- **Cost estimate:** about 31.5 credits per role ([source](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)).

**"Real-Time People Data for AI Recruiting Platforms 2025"**, byline Sep 5, 2025, by Chris P. ([link](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025))
- Pipeline: Company/People Discovery to build pools, the Watcher API for job changes, profile and "availability" updates via webhooks, People Enrichment from URLs, names or emails, social posts for outreach personalization, and webhooks that trigger enrichment and outreach ([source](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025)).
- It contains unsourced statistics: "85-95% accuracy" for real-time platforms, a "67% of HR leaders" figure, and a Columbia Business School claim that AI-sourced candidates are 14% more likely to pass interviews and 18% more likely to accept offers. It names no customers. It claims to have helped "dozens of AI recruiting platforms" ([source](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025)). **Treat this post as low-quality and possibly outdated.**

**"How To Build a Real-Time Candidate Search Engine with APIs"**, byline Aug 25, 2025, by Chris P. ([link](https://crustdata.com/blog/how-to-build-a-custom-candidate-search-engine-with-real-time-apis))
- A four-step pipeline ([source](https://crustdata.com/blog/how-to-build-a-custom-candidate-search-engine-with-real-time-apis)):
  1. Define filters and logic as JSON.
  2. Query the People Search API (350+ filters, nested and/or).
  3. Enrich each result (business email, social links, job history, portfolio, resume text, firmographics, confidence scores, activity signals), with webhooks for job changes.
  4. Score, rank and push to the ATS or CRM.
- Suggested starter ranking formula: `score = role_match×0.4 + experience_score×0.3 + activity_signal×0.2 + recency_boost×0.1`, with the advice "You don't need to overengineer it." It also suggests using geo-scoped data to avoid paying for global coverage you don't need ([source](https://crustdata.com/blog/how-to-build-a-custom-candidate-search-engine-with-real-time-apis)).

**Other related posts found but not fetched:**
- "People Search API Guide with Implementation Examples" ([link](https://crustdata.com/blog/people-search-api))
- "Web Search API to Enrich Candidates With Papers, Talks, Posts", which frames the split as: the people API covers who someone is, and the web search API covers what they have done publicly ([link](https://crustdata.com/blog/web-search-api-enrich-candidates))
- "How to Build a Recruiting App: Step-by-Step 2026 Guide" ([link](https://crustdata.com/learn/how-to-build-a-recruiting-app))
- "Hiring Signals and How to Track Them in Real Time" (Oct 28, 2026) ([link](https://crustdata.com/blog/hiring-signals))
- "Why your B2B data decays…" (Jul 27, 2026) ([link](https://crustdata.com/blog/data-decay))
- "What data enrichment actually costs" (Jul 30, 2026) ([link](https://crustdata.com/blog/data-enrichment-cost))
- "Juicebox Alternatives and Competitors in 2026" ([link](https://crustdata.com/blog/juicebox-alternatives))

All of these are listed in the blog index or search results ([blog index](https://crustdata.com/blog); [search results incl. these URLs](https://crustdata.com/blog/people-search-api)).

### Inferences
- The most reusable lessons for a recruiting-platform builder are:
  - **Tiered spend:** cheap search, then selective enrichment, then contact data last.
  - **Entity resolution before filtering:** resolve companies and schools to canonical IDs or variants first.
  - **Split between hard filters and LLM judgment:** objective criteria go in the query, subjective criteria go to the LLM.
  - **Evaluation against a recall set** of known-good candidates.
  - **Risk-based refresh** of profiles.
- Crustdata's 2026 strategy is clearly to be the data layer under Claude/MCP agents ("Claude for Recruiting", plugin, skills). It positions itself less as an end-user sourcing tool.

### Gaps
- The blog lists 11 pages of posts. I reviewed the most recruiting-relevant ones but not every post.
- I could not find a post titled exactly "how to build an AI recruiter".
- The Proxycurl-alternatives post at `/blog/best-proxycurl-alternatives-ai-platforms-2025` returned 404. It may have been removed or renamed.

## 2. People Search / Enrichment APIs: returns, filters, latency, cost; realtime vs cached

### Takeaway
The current API (base `https://api.crustdata.com`, header `x-api-version: 2025-11-01`, Bearer auth) separates indexed endpoints from live endpoints:
- **Indexed (cached DB):** `/person/search` and `/person/enrich`. These are cheap, available on self-serve plans, and refreshed every 1 to 30 days.
- **Live:** `/person/professional_network/search/live` and `.../enrich/live`. These are enterprise-only, 10 RPM, and cost 2 or 7 credits per profile.

Search costs 0.03 credits per result plus premium field groups. Enrichment costs 1 credit base. Contact data is separate and enterprise-only. Credits cost $0.10 to $0.30. Crustdata publishes no latency numbers anywhere.

### Cited Findings

**Docs overview and access**
- Base URL `https://api.crustdata.com`. The `x-api-version: 2025-11-01` header is required on every endpoint, with `Authorization: Bearer` ([docs](https://docs.crustdata.com/)).
- Product areas ([docs](https://docs.crustdata.com/)):
  - **Company:** search, enrich, identify, autocomplete.
  - **Person:** search, enrich, developer-profile discovery, autocomplete.
  - **Job:** indexed search with cursor pagination and aggregations, plus real-time openings for a single company.
  - **Web:** search across news, web, scholar, social and deep-research sources, plus URL fetch.
  - **Social Post:** indexed and live.
- Live retrieval is "enterprise-only and plan-specific" ([docs](https://docs.crustdata.com/)).

**Person Search (`POST /person/search`)**
- **Pricing:** 0.03 credits per result base. Add-ons per result ([docs: person search](https://docs.crustdata.com/person-docs/search/introduction.md)):
  - experience, education or skills: +0.1
  - certifications, honors or network signals: +0.2
  - dev-platform profile: +0.8
  - repositories: +2.5
  - research profiles: +0.2

  Filtering on a premium group and returning it are billed separately. A request with no `fields` returns experience and education at **0.23 credits per result**. Filtering on languages or `recently_changed_jobs`, and sorting, are free.
- **Filterable fields** ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)):
  - **Identity:** name, headline, location (raw, country, continent, full).
  - **Experience:** current, past and all-roles titles, company names, company profile URLs and domains; seniority; company headcount and type; start dates; `company_status`; `business_email_verified`; `years_of_experience_raw`; HQ country.
  - **Education:** school, degree, end year, school location.
  - **Other:** skills, certifications, languages, `recently_changed_jobs`, follower and connection counts.
  - **Research:** h-index and citation counts.
  - **Filter-only (not sortable):** `normalized_title`, school location, continent.
- **Operators:** `=`, `in`, `(.)` (all words in any order, with some misspelling tolerance), `[.]` (exact word), `(!)` (substring exclude), `not_in`, `!=`, `>`, `<`, `=>`, `=<`, and the geo operators `geo_distance`, `geo_exclude`, `geo_polygon` (radius in km by default). Conditions nest in `and`/`or` groups ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)).
- **Semantic and hybrid search** ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)):
  - `search.query` takes natural language, with `search.mode` set to `hybrid` (default), `lexical` or `semantic`.
  - Top results get a `fit` tier of strong, possible or weak.
  - Top-level `mode: managed` (the default) may add matches beyond your filters; `exact` enforces the filters strictly.
  - `query_syntax: "boolean"` works only with lexical search in exact mode.
- **Other options** ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)):
  - `preview: true` returns small results and `total_count`. It is premium; without access the API returns 403.
  - Pagination uses `next_cursor`. Send `sorts` on every page to keep a stable order.
  - `post_processing.exclude_names` and `exclude_profiles` drop people you have already seen or contacted.
  - The response includes `profiles`, `total_count`, `next_cursor`, and sometimes `total_count_relation` and `remarks`.
- **Documented pitfalls** ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)):
  - `=` and `in` need the full title string. Use `(.)` for partial matches.
  - A `|` inside a `(.)` value is not an OR. Use separate conditions in an `or` group.
  - Two `=` conditions on the all-roles company path return zero results. Use the `current.` and `past.` paths instead.
  - A profile matches if any one role meets a condition, so check that role's own fields before assuming.
  - Employer URL filters accept company page URLs only.
- **Freshness:** `recently_changed_jobs` flags a past role that ended within 90 days of the last index rebuild, which shows search runs on an index ([docs](https://docs.crustdata.com/person-docs/search/introduction.md)).

**Person Enrich (`POST /person/enrich`)**
- **Inputs:** up to 25 `professional_network_profile_urls` or `crustdata_person_ids` per request ([docs: person enrich](https://docs.crustdata.com/person-docs/enrichment/reference.md)).
- **Returned sections** ([docs](https://docs.crustdata.com/person-docs/enrichment/reference.md)):
  - Default: `basic_profile` and `social_handles`.
  - Optional: experience, education, skills, dev_platform_profiles, professional_network metadata.
  - Gated: certifications, honors, assessment.
  - Paid add-ons: `social_posts` (up to 10 posts, +5 credits) and `research_profiles` (+2).
  - Contact data is not included here; it comes from Contact Enrich.
- **Freshness:** data comes from the cached dataset. Check `updated_at` and `basic_profile.last_updated`. For fresh data, use `POST /person/professional_network/enrich/live` ([docs](https://docs.crustdata.com/person-docs/enrichment/reference.md)).
- **Statuses** ([docs](https://docs.crustdata.com/person-docs/enrichment/reference.md)):
  - `not_found`: not yet in the dataset.
  - Unmatched identifiers return 200 with an empty `matches` array.
  - `redacted`: the person asked for removal. It is not billed, and live enrich will not change it.
- **Errors:** 400, 401, 402 (out of credits), 403 (locked field), 500 ([docs](https://docs.crustdata.com/person-docs/enrichment/reference.md)).

**Credit pricing** ([docs: pricing](https://docs.crustdata.com/general/pricing.md); the docs warn that pricing can change, so check `GET /account/endpoints`)

| Area | Item | Credits |
|---|---|---|
| Person | Search | 0.03 per result + premium groups |
| Person | Autocomplete | free |
| Person | Enrich | 1 base; business email +1, personal email +2, phone +2, dev platform +1, research +2, social posts +5; max 14 |
| Person | Identify | 1 per match |
| Person | Contact enrich | business email 1, personal email 2, phone 2, `verified` +0.5; max 5.5 |
| Live (enterprise) | Person live search | 2 per profile |
| Live (enterprise) | Person live enrich | 7 per profile |
| Live (enterprise) | Company live search | 2 per company |
| Live (enterprise) | Job live search | 2 per result |
| Company | Search | 0.03 per result + premium groups (0.1–0.2; technographics filter 1) |
| Company | Enrich | 2–9 per record |
| Company | Identify | 0.2 per match |
| Job | Search | 0.03 per result |
| Web | Live search | 1 per started block of 10 results (empty results free) |
| Web | Live enrich | 1 per page |
| Social posts | Search | 0.5 per post |
| Batch | Person verify | 10 per result |
| Agent Search (beta) | Per search | sum of agent work + data searched + records enriched + contacts; failed or empty searches are free; requires an 8-credit balance reserve |

- Purchased credits expire after 12 months ([docs: pricing](https://docs.crustdata.com/general/pricing.md)).

**Watchers (job-change and new-match monitoring)**

| Watcher | 30-day SLA | 14-day | 7-day | 3-day | 1-day SLA |
|---|---|---|---|---|---|
| Person discovery (new person matching a saved search) | 0.5 per new person | | | | 150 |
| Job discovery | 0.5 per new job | | | | 150 |
| Company discovery | 2 per new company | | | | 150 |
| Social post discovery | 2 per new post | | | | 150 |
| Person entity (changes to a tracked person, e.g. job change) | 5 per changed person | 10 | 20 | 50 | 150 |
| Company entity | 5 per changed company | | | | not available |

- The first discovery run is free (up to 5 matches), and runs that find nothing new cost nothing ([docs: pricing](https://docs.crustdata.com/general/pricing.md)).
- Alerts go out by webhook, Slack or email, for people, companies or saved searches ([blog: best people search APIs 2026](https://crustdata.com/blog/best-people-search-apis-2026)).

**Dollar per credit**
- "$0.30 to $0.10 per credit" ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis); [people search comparison](https://crustdata.com/blog/best-people-search-apis-2026)).
- Contradicted by "$0.30 to $0.01 each" in [the Claude Code post](https://crustdata.com/blog/automate-candidate-sourcing-claude-code). This is probably a typo, but unverified.
- The public pricing page shows no tiers or prices, only "Credit-based usage tiers", monthly or annual plans, and enterprise contact. Flat-file datasets are refreshed monthly and delivered as CSV or JSON ([pricing page](https://crustdata.com/pricing)).
- New self-serve accounts get free credits ([docs: person search](https://docs.crustdata.com/person-docs/search/introduction.md)).

**Rate limits** ([docs: rate limits](https://docs.crustdata.com/general/rate-limits.md))
- Self-serve tiers are unlocked by lifetime spend:

  | Tier | Unlocks at | Per-endpoint RPM |
  |---|---|---|
  | Starter | $0 | 5 |
  | Standard | $5 | 15 |
  | Plus | $95 | 30 |

- Overall caps are 100 to 200 RPM.
- Custom-plan defaults:

  | Endpoint | RPM |
  |---|---|
  | `/person/search` | 30 |
  | `/person/enrich` | 15 |
  | Live endpoints | 10 |
  | `POST /agent/searches` | 6 |
  | Batch live endpoints | 5 |

- Live endpoints share capacity across all customers. When it is full they return 429 with `Retry-After`, uncharged. A slow realtime source returns 503 with `Retry-After`.
- **No latency figures or timeouts are published.**

**Freshness claims**
- The index is refreshed at least every 30 days, with the most active profiles as often as daily, and every record carries a last-updated timestamp ([people search comparison](https://crustdata.com/blog/best-people-search-apis-2026)).
- Over one billion profiles ([people search comparison](https://crustdata.com/blog/best-people-search-apis-2026)).
- 90+ person datapoints, 250+ company datapoints, 350+ filters, and 15+ merged sources ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)).
- Batch jobs return up to 10,000 people in one file ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)).
- Filter counts vary across Crustdata pages: "60+", "20+ real-time filters" and "350+" ([search result summary](https://crustdata.com/apis/people-search); [real-time AI recruiting post](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025)).

**Customer-observed freshness**
- CoffeeSpace reports that about 95% of data requests were fulfilled within 7 days, most within 24 hours ([CoffeeSpace case study](https://crustdata.com/casestudies/coffeespace)). This implies on-demand fulfilment of profiles not in the index is measured in hours to days, not seconds.

**Worked cost examples**
- About 0.13 credits per people-search result in a typical query ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)).
- About 31.5 credits per sourced role in the Claude Code workflow ([Claude Code post](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)).

### Inferences
- **Volume-search economics:** 1,000 results with work history cost about 230 credits, roughly $23 to $69 at $0.10 to $0.30 per credit. Live enrichment at 7 credits ($0.70 to $2.10 per profile) is meant for a small set of priority profiles, not bulk refresh.
- **Self-serve throughput:** the 5 to 30 RPM limits are low for a production recruiting SaaS. Plan for a custom contract, batch endpoints, and caching.
- **Job-change detection:** the person-entity watcher at a 30-day SLA (5 credits per changed person) is the economical option. A 1-day SLA (150 credits) is about 30 times more expensive.

### Gaps
- No published latency (p50/p95) for indexed or live endpoints.
- No public dollar price per plan tier.
- No documented coverage breakdown by country or industry.
- I did not fetch the watcher API reference (endpoint shapes, webhook payloads) or the job-search reference.
- The older `/screener/...` endpoints cited in the blog posts may be deprecated in favour of the 2025-11-01 API. Not confirmed.

## 3. Data sourcing, compliance, and legal posture

### Takeaway
Crustdata says very little in public about its legal basis or sourcing. Its docs use euphemisms ("professional network", "dev platform") instead of naming LinkedIn or GitHub. Its privacy policy and data-export terms provide opt-out and 30-day downstream deletion mechanics. SOC 2, GDPR and CCPA claims appear only on third-party or competitor pages, not in Crustdata material I could verify.

### Cited Findings
- **YC launch post (2024):** Crustdata "indexes and pipes in live data" from public social media, SEC filings, funding announcements, employee ratings, product reviews and web traffic. It offers enrich, search and "watch" with monthly to "instant" cadence ([YC Launch](https://www.ycombinator.com/launches/M6F-crustdata-live-company-and-people-data-via-apis)).
- **Endpoint naming:** endpoint paths use "professional_network" and "dev_platform", e.g. `/person/professional_network/enrich/live` ([docs: rate limits](https://docs.crustdata.com/general/rate-limits.md)). Older endpoints were literally named `/screener/linkedin_filter/autocomplete` ([normalization post](https://crustdata.com/blog/how-to-build-recruiting-search-normalization)).
- **Third-party sourcing claim:** Explorium's comparison page says Crustdata aggregates from LinkedIn, SEC filings, funding databases, Glassdoor, G2, web-traffic services and news, and claims SOC 2 Type II, ISO 27001, GDPR and CCPA compliance. This is a competitor page and unverified ([Explorium compare](https://www.explorium.ai/compare/crustdata/)).
- **Second third-party compliance claim:** ZoomInfo's comparison content also lists Crustdata as SOC 2, GDPR and CCPA compliant, per the search snippet ([ZoomInfo Pipeline](https://pipeline.zoominfo.com/sales/proxycurl-vs-crustdata)).
- **Privacy policy:** includes rights to opt out of the sale of personal information and to object to processing, with contact info@crustdata.com ([Crustdata Privacy Policy](https://www.crustdata.com/privacy)).
- **Data-export terms:** licensees must delete an opted-out person's record from all copies within 30 days of notice, and Crustdata drops the record from future exports ([Crustdata data-export terms](https://app.crustdata.com/terms/data-export)).
- **API-level redaction:** the enrich API returns `redacted` for people who requested removal. It is not billed, and live enrich cannot override it ([docs: person enrich](https://docs.crustdata.com/person-docs/enrichment/reference.md)).
- **Usage guidance:** Crustdata's own guidance says its APIs are designed for marketing and recruiting, not legal identity verification or fraud prevention ([search result summary of Crustdata people-search page](https://crustdata.com/apis/people-search)).
- **Licensing cautions in its own comparison posts** ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)):
  - Vendor terms often restrict display, caching or redistribution.
  - Apollo and RocketReach limit passing data on, and Exa needs permission to display.
  - Apollo restricts personal email in GDPR regions; Coresignal restricts EEA and UK records.
  - Merged resume data is hard to defend without traceable sources.
- **Bias guidance:** score candidates only on job-related criteria, exclude age, gender and ethnicity proxies, and keep a human as the final decision-maker ([Claude Code post](https://crustdata.com/blog/automate-candidate-sourcing-claude-code)).
- **Industry context:** in its compliance statement, Coresignal (a competitor) notes that "publicly available" data is exempt under most US state privacy laws but may still be personal data under EU law ([Coresignal statement](https://coresignal.com/statement-on-compliance/)).

### Inferences
- Crustdata's euphemistic naming ("professional_network") and its silence on lawful basis suggest it is managing LinkedIn legal risk, the same risk that ended Proxycurl.
- A recruiting platform built on Crustdata should:
  - get contractual reps and warranties on sourcing,
  - get indemnity,
  - check the display and caching rights in its plan,
  - implement opt-out and redaction propagation (the 30-day deletion requirement) in its own DB.

### Gaps
- No Crustdata-published SOC 2 report, trust center, GDPR lawful-basis statement or DPA found.
- No public statement on how live "professional network" retrieval is performed (scraping vs licensed).
- No legal action against Crustdata found in this research.

## 4. Competitor comparisons (as Crustdata frames them)

### Takeaway
Crustdata positions itself as more expensive per job than Apollo or SignalHire but cheaper than PDL and Enrich Layer. Its claimed differentiators:
- broader merged fields (90+ person, 250+ company),
- 350+ filters,
- a 1 to 30 day refresh with live endpoints on top,
- watchers,
- MCP/Claude integration.

It treats Proxycurl's July 2025 shutdown as a migration opportunity. Its case studies explicitly cite Bright Data, Proxycurl, PDL and MixedRank as vendors it beat.

### Cited Findings

**Vendor claims from Crustdata's enrichment comparison** ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis))

| Vendor | Pricing / access | Notes and limitations |
|---|---|---|
| Apollo | Basic $49/user/mo (billed yearly), ~$0.02 per profile | No skills field; external display needs a custom contract |
| Cognism | Quote only | Strong EU phone and DNC data; job-change webhooks in beta; refresh 30 days for directors and above; 500 matches/min |
| ContactOut | API at Enterprise level only | Bulk jobs up to 1,000 profiles with callbacks; API can miss matches the Chrome extension finds |
| Coresignal | Mini $49/mo for 2,500 credits; full record 20 credits (~$0.39); live API on Growth plan ($1,000/mo); live call 12 credits | Work email only; EEA/UK limits; datasets daily to monthly; JSONL, Parquet or CSV files |
| Enrich Layer | $10 per 100 credits; profile 2 credits; person search 3 credits per URL | Default data ≤29 days old; forced live fetch +9 credits; weak skills coverage |
| Exa | Search from $4 per 1,000; Websets $0.02/email, $0.07/phone | Empty searches billed; display needs permission; continuous index |
| People Data Labs | Pro from $98/mo for 350 records, ~$0.28 per profile | Monthly updates; webhooks enterprise-only and send IDs only; broad licence within its AUP |
| RocketReach | 170 credits; no public dollar price | Free re-lookups; passing data on needs written consent |
| SignalHire | $69/mo for 1,000 email credits | Refreshed every 7 to 10 days; credit charged even if callback fails |

- **Bright Data and Apify** are not evaluated in this post. Bright Data appears only as a `/vs/` comparison page link ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)).

**People Search comparison additions** ([people search comparison](https://crustdata.com/blog/best-people-search-apis-2026))
- **Apollo:** search costs 0 credits, enrichment 1 to 9 credits per person, with a 50,000-record display limit per query.
- **Coresignal:** 7-day trial with 2,000 credits.
- **PDL:** free tier of 100 credits per month, without contact data.
- **ZoomInfo:** quote-based, "continually refreshed", real-time APIs and webhooks.
- **Lusha:** Starter $37.45/mo yearly; email reveal 1 credit, phone 5.
- **RocketReach:** team plans from $6,000/yr; refunds when nothing is found.
- **Exa:** people index of 300M+ profiles; $10 in free credits per month.

**Proxycurl**
- "Shut down in July 2025 after a professional network sued it". The founder called it a "~$10M revenue business" and said the closure followed a settlement ([enrichment comparison](https://crustdata.com/blog/best-candidate-enrichment-apis)).
- The other post says Proxycurl's team now works on NinjaPear and does not mention the lawsuit ([people search comparison](https://crustdata.com/blog/best-people-search-apis-2026)).
- Date conflicts across sources: one third-party comparison gives July 4, 2025 for the shutdown, while a Crustdata blog snippet reportedly said January 2025, per a search summary I could not verify because the page 404s ([ZoomInfo Pipeline review](https://pipeline.zoominfo.com/sales/proxycurl-review)).

**Competitors named in case studies** ([case studies index](https://crustdata.com/casestudies))
- **CoffeeSpace:** Bright Data had volume but was "unstructured, poorly cleaned" with "much weaker coverage". Proxycurl shut down. Other vendors returned pre-matched data that conflicted with CoffeeSpace owning its own model ([CoffeeSpace](https://crustdata.com/casestudies/coffeespace)).
- **Scend:** tested People Data Labs, Bright Data, Mixed Rank and others before choosing Crustdata ([case studies index](https://crustdata.com/casestudies)).

**Comparison pages**
- Crustdata maintains `/vs/` pages for PeopleDataLabs, Coresignal, Exa, Juicebox, Clay, Bright Data, ZoomInfo and Enrich Layer ([real-time AI recruiting post nav](https://crustdata.com/blog/real-time-people-data-ai-recruiting-platforms-2025)).
- Its Juicebox alternatives post says Juicebox Starter costs from $99 per seat per month (billed yearly), with Agents as a paid add-on ([search summary of Juicebox alternatives post](https://crustdata.com/blog/juicebox-alternatives)).

### Inferences
- Crustdata treats Juicebox/PeopleGPT as a **competitor** at the end-user sourcing-tool layer, not as a customer. It is moving up the stack with Agent Search and Claude plugins.
- **ContactOut and Apify** get little or no coverage in Crustdata's content. Apify is not mentioned in the posts I reviewed.

### Gaps
- I did not fetch the individual `/vs/` pages, so detailed claims against Bright Data, Coresignal, PDL and Exa there are not captured.
- I could not find Crustdata's explicit commentary naming the LinkedIn v. Proxycurl lawsuit. Crustdata's posts say only "a professional network".

## 5. Case studies of recruiting startups built on Crustdata

### Takeaway
I found no evidence that Juicebox/PeopleGPT is a Crustdata customer; Crustdata markets against Juicebox. The documented recruiting customers are HeyGen (in-house recruiting agent), CoffeeSpace (talent-matching marketplace), The Firm (two-person agency using Claude skills), Scalis (recruiting platform), and Scend (agentic search, finance). Search snippets also referenced unnamed recruiting firms.

### Cited Findings

The case-study index lists 6 studies, each with metadata dated 2026 ([case studies index](https://crustdata.com/casestudies)).

**HeyGen** (Sep 8, 2026) ([HeyGen case study](https://crustdata.com/casestudies/how-heygen-automated-recruiting-workflows))
- **Origin:** the recruiting lead had a GitHub-crawling agent on Browserbase that found relevant code but couldn't link contributors to career profiles.
- **Architecture:**
  - Crustdata is the people data layer and Claude is the reasoning layer.
  - HeyGen's hiring rules (e.g. screening out frequent job-changers) are encoded in the agent, which learns from team feedback.
  - Outreach is personalised from the full profile.
  - **Inbound fraud screening:** applicants are matched against Crustdata and labeled verified, unverifiable or highly suspicious.
- **Metrics:**
  - 3 to 4 candidate calls booked per day, fully automated
  - replaces 70 to 100 manual reach-outs per day
  - about 1 in 10 applicants is fake or spam
  - about 90 minutes saved per fake applicant caught
  - 3 candidates in offer or executive review within six weeks
  - avoids hiring a full-time sourcer

**CoffeeSpace** (Sep 18, 2026) ([CoffeeSpace](https://crustdata.com/casestudies/coffeespace))
- Talent matching that connects people with startup or former-founder backgrounds to Series A to C companies.
- Crustdata is its sole data partner for person and company data (funding, traction, headcount). CoffeeSpace owns its own categorization and fit-scoring model. GitHub, social and LinkedIn signals are pulled automatically, so candidates provide only visa and compensation details.
- **Metrics:**
  - 99 to 100% candidate coverage
  - about 95% of requests fulfilled within 7 days, most within 24 hours
  - about one offer and one placement per week
- The match rate is inconsistent within the page: "~90%" vs "~70%" of qualified candidates reaching a first interview.

**The Firm** (Aug 26, 2026)
- A two-person agency that encoded 25 years of recruiting judgment into a Claude skill on Crustdata APIs. It cut 700+ noisy results down to 50 to 60 real fits ([case studies index](https://crustdata.com/casestudies)).

**Scalis** (Mar 17, 2026)
- A recruiting platform aiming to be the "single source of truth for recruiting", powered by Crustdata live people data. No metrics given ([case studies index](https://crustdata.com/casestudies)).

**Scend** (Mar 20, 2026)
- An agentic search platform in finance. It tested PDL, Bright Data and MixedRank before choosing Crustdata ([case studies index](https://crustdata.com/casestudies)).

**Unverified recruiting customers**
- Search snippets mentioned a global executive research firm that built an internal platform for 200 recruiters with real-time monitoring, and a tech recruiting agency that replaced 3 enterprise data vendors. These URLs exist (e.g. [grow-sourcing-capacity](https://crustdata.com/casestudies/grow-sourcing-capacity)), but they did not appear on the current index page, so I could not verify their contents.

**Non-recruiting case studies**
- Appsmith shipped a live-data feature in half a day ([case studies index](https://crustdata.com/casestudies)).
- An AI SDR reported 4x reply rates and revenue ([case study URL](https://crustdata.com/case-studies/how-an-ai-sdr-increased-reply-rates-and-revenue-4x-after-integrating-with-crustdata)). Not fetched.

**Juicebox**
- Juicebox's own customer stories (Anyscale, Tavrn, V3 Talent Partners, Vapi) did not mention Crustdata in search snippets ([Juicebox customers](https://juicebox.ai/customers-lp)).

### Inferences
- The recurring recruiting-product pattern in Crustdata's case studies has four parts:
  - a structured people and company data layer (Crustdata),
  - an LLM reasoning layer (Claude) with the customer's own encoded hiring rubric,
  - automated personalised outreach,
  - identity verification and fraud screening of inbound applicants against the data layer.

  Fraud screening is an emerging use case worth noting, given that roughly 10% of HeyGen applicants were fake.
- Strong products own their matching and scoring logic and want raw, structured data rather than vendor-pre-ranked results (CoffeeSpace).

### Gaps
- No evidence on whether Juicebox, PeopleGPT or other well-known AI-recruiting startups (e.g. Moonhub, Findem, Gem) use Crustdata. Crustdata does not list them.
- Case study metrics are self-reported and unaudited.
- I found no Hacker News launch thread for Crustdata, only YC Launch posts.
