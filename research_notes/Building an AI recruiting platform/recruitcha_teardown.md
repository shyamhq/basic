# Recruitcha (recruitcha.ai / "Recruitcha GTM"): product and data-pipeline teardown

Research date: 2026-12-05. All recruitcha.ai pages listed below were fetched directly over HTTP that day, including the raw HTML, which was also checked for tech-stack signals. Exact quotes come from the live pages. Inferences are labeled as such.

**Framing correction (important for the report writer):** recruitcha.ai ("Recruitcha GTM") is **not a candidate-sourcing tool**. It is a business-development and sales-intelligence tool for *agency recruiters*. The non-user people it processes are **hiring managers, meaning B2B prospects**, plus the recruiter's own LinkedIn network. Candidate data appears in only three places:
1. MPC resume uploads used to generate AI pitch points.
2. A "Managed Service" whose candidate side "pull[s] candidates from multiple sources".
3. A sister business at **recruitcha.com**, also operated by Recruitcha, Inc. It is a B2B SaaS recruitment agency, and its own privacy policy covers candidates. Its legal pages name vendors that the .ai pages do not name.

---

## Q1. What does the product do? (Features, workflow, pricing, target customers, company, founders, funding)

### Takeaway
Recruitcha GTM is "signal-based lead generation" for staffing and recruiting agencies. It monitors ATS job postings (claims 200k+ jobs per day from 57+ ATS systems), job changes, funding, and hiring posts from the user's connected LinkedIn network. It maps each signal to a hiring manager, enriches verified emails, writes AI pitch fields, and pushes the leads to sequencers and CRMs. The legal entity is Recruitcha, Inc, a Delaware corporation at a San Francisco address. The only named person is CEO and co-founder Harrison Franke, and that name comes from a vendor case study. No public funding was found.

### Cited Findings
**Positioning and scale claims**
- Homepage tagline: "The Sales Engine for Recruiters." It claims to monitor "200,000+ jobs daily across 57+ ATS systems", "580M+" hiring manager profiles, and "1M+" ATS jobs monitored — [recruitcha.ai](https://www.recruitcha.ai/)
- llms.txt describes the product: "Recruitcha GTM turns live hiring signals into hiring managers a recruiter can contact — then hands them into the outreach and CRM stack the agency already uses." Category: "signal-based lead generation / sales intelligence for agency recruiters" — [llms.txt](https://www.recruitcha.ai/llms.txt)
- Named ATS sources on the homepage: Greenhouse, Lever, Workday, Ashby, BambooHR, Bullhorn "+51 more" — [recruitcha.ai](https://www.recruitcha.ai/)

**Workflow (llms.txt)**
1. "Set a Signal". The user defines title, seniority, company size, industry, and location.
2. "Listen for hiring activity". Covers Monitor Jobs, Monitor Companies, Monitor Job Changes, and Monitor Hiring Managers ("listens for hiring keywords in the recruiter's network").
3. "Matching activity is mapped to likely hiring managers, enriched, and surfaced in Intelligence with a reason attached."
4. Push to Instantly, Aimfox, HeyReach, Snov.io, Outreach, Salesforge, Sourcewhale, Dripify, Atlas, HubSpot, Loxo, Recruit CRM, Recruiterflow, Zoho, Recruitly, Google Sheets, or a webhook.

Source: [llms.txt](https://www.recruitcha.ai/llms.txt)

**Features**
- **Monitor Job Changes:** "surfaces people as they move into those seats — new role, company, and start date on the lead, previous role on the preview". The checks run daily. — [Monitor Job Changes](https://www.recruitcha.ai/product/monitor-job-changes)
- **Monitor Hiring Managers:** "listens for hiring keywords in posts from your Social connections and saved profiles". "Connect Social and choose which 1st-degree connections, or other hiring-manager profiles you add, to watch." The page also says "nothing auto-sends to your network". The marketing site uses "Social" as a euphemism. The docs say LinkedIn explicitly (see Q3). — [Monitor Hiring Managers](https://www.recruitcha.ai/product/monitor-hiring-managers)
- **Pooled Network:** "Share Social graphs so Intelligence can show who already knows the hiring manager". "Each teammate connects their Social." "Intelligence checks every pooled connection against each opportunity." Available on Pro and Pro+ only. — [Pooled Network](https://www.recruitcha.ai/product/pooled-network)
- **Intelligence:** "Each opportunity is scored from 0 to 100." It stacks signals such as funding, open roles, hiring posts, and warm intros, and shows a "Drafted outreach" example. — [Intelligence](https://www.recruitcha.ai/product/intelligence)
- **MPC List Builder:** filters on "current title, seniority, function, company size, company type, and geography". "Optionally attach up to five MPC resumes to generate AI pitch points for your outreach." This is the main candidate-data touchpoint in the SaaS product. — [MPC List Builder](https://www.recruitcha.ai/product/mpc-list-builder)
- **Signal types in the docs:** "Job Listening, Market Mapping, and Monitor Connections. Monitor Funding Events is coming soon." Also: "Recruitcha sources and exports hiring manager data. You run outreach in Instantly, HeyReach, Aimfox, or your ATS." — [Docs FAQ](https://docs.recruitcha.ai/help/faq)
- **Stale-job logic:** roles still open at "35+ / 65+ days" — [llms.txt](https://www.recruitcha.ai/llms.txt). Recruiterflow describes the windows as "35 to 50 days and 65 to 100 days" — [Recruiterflow blog](https://recruiterflow.com/blog/recruitcha-gtm-integration/)

**Export fields**
- Free standard fields: "Name, company, title, LinkedIn URL", the job title, and the apply URL. Paid fields: "Verified email" at 1 credit and "AI pitch fields" at 0.5 credits per job or per hiring manager — [Docs: Export Enrichment](https://docs.recruitcha.ai/export/enrichment)
- The Recruiterflow sync sends name, title, LinkedIn URL, and company, with "Email and phone are included when available". It dedupes on email or LinkedIn URL — [Recruiterflow blog](https://recruiterflow.com/blog/recruitcha-gtm-integration/)

**Pricing**
The public pricing page and the docs disagree. Treat both as "as published".

| Source | Solo | Pro | Pro+ |
| --- | --- | --- | --- |
| [Pricing page](https://www.recruitcha.ai/pricing) | Free: "150 credits on a 14-day free trial" | $159/month per seat, "1,500 credits per month" | $299/month per seat, "3,000 credits per month" |
| [Docs: Credits](https://docs.recruitcha.ai/billing/credits) | 1,000 credits, one-time | 5,000 credits per 30 days | 20,000 credits per 30 days |
| [Docs: Account Setup](https://docs.recruitcha.ai/account-setup) | (not checked) | 7,500 credits | (not checked) |

- Credit costs: Job Listening is "1 credit per hiring manager returned" plus "+1 credit when a work email is returned". Monitor Connections is "1 credit per 10 hiring managers monitored per run" — [Docs: Credits](https://docs.recruitcha.ai/billing/credits)
- The Terms set a trial period of "fourteen (14) days" — [Terms](https://www.recruitcha.ai/legal/terms)

**Managed Service**
- Pricing: "$1,000 One-time setup", "$500 Per client meeting", "$100 Per candidate meeting" — [Managed Service](https://www.recruitcha.ai/managed-service)
- Candidate side: "Our system automates the entire top of funnel — pulling candidates from multiple sources, qualifying them against your own custom qualification criteria and booking screening calls straight onto your recruiters' calendars." Client side: "monitors funding events, hiring spikes, leadership changes, and tech stack shifts" — [Managed Service](https://www.recruitcha.ai/managed-service)

**Target customers and integrations**
- Targets agency recruiters and staffing agencies. The docs say: "built specifically for agency recruiters doing their own BD" — [Docs intro](https://docs.recruitcha.ai/introduction)
- Shows big-staffing-firm logos (Robert Half, Randstad, Adecco, and others) under "Loved by Recruiters at". The page does not claim these firms are corporate customers — [recruitcha.ai](https://www.recruitcha.ai/)
- Integration partners publish co-marketing pages: [Recruiterflow blog](https://recruiterflow.com/blog/recruitcha-gtm-integration/) and [Snov.io case study](https://snov.io/testimonials/snovio-recruitcha-gtm-case-study). The Snov.io page says the product operates in the US, UK, and Europe.

**Company and people**
- Legal entity: "Recruitcha, Inc, a Delaware corporation". Address: 3637 Fillmore Street, San Francisco, CA 94123. Contact: legal@recruitcha.ai. Governed by Delaware law, with venue in San Francisco County courts — [Terms](https://www.recruitcha.ai/legal/terms); [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- Founder: "Harrison Franke, CEO & Co-Founder" is the only named person. The name appears in a vendor testimonial — [Snov.io case study](https://snov.io/testimonials/snovio-recruitcha-gtm-case-study)
- Sister business recruitcha.com is a "B2B SaaS Recruitment Agency" offering contingent and embedded recruiting. Its legal pages name the same "Recruitcha, Inc." Its footer links to linkedin.com/company/recruitcha and x.com/anitarecruitcha — [recruitcha.com](https://www.recruitcha.com/)
- The app login page loads its logo from www.recruitcha.com. The OG image is served from recruitcha-gtm-saas.vercel.app — [app login HTML](https://app.recruitcha.ai/login)
- In G2 search snippets, a "Recruitcha" entry appears as an RPO supplying vetted engineers, GTM specialists, and data annotators, mainly from Latin America. The G2 page itself returned HTTP 403 and could not be verified — [G2](https://www.g2.com/products/recruitcha/reviews)

### Inferences
- The SaaS product ("GTM") appears to be a pivot or spin-out of a recruiting-agency business, recruitcha.com. Evidence: the shared entity, shared logo assets, and the agency's own use of signal-based BD and AI candidate outreach.
- The docs still carry remnants of an earlier LinkedIn-outreach product. The FAQ title is "LinkedIn Outreach, Avatars, and Campaigns", with the description "LinkedIn safety and sending limits". The troubleshooting page mentions "campaigns not sending, inbox problems". Account setup mentions an "Avatar add-on". The current docs, however, say "Recruitcha does **not** send LinkedIn sequences from the product." This suggests the product once automated LinkedIn sending and later moved to a "data and signals platform" posture, likely to reduce LinkedIn-ToS and anti-spam exposure. Sources: [Docs FAQ](https://docs.recruitcha.ai/help/faq), [Troubleshooting](https://docs.recruitcha.ai/help/troubleshooting), [Account Setup](https://docs.recruitcha.ai/account-setup).

### Gaps
- No founding year, headcount, investors, or funding round found. A web search for "Recruitcha founder CEO funding" returned no relevant results.
- "Harrison Franke" could not be corroborated beyond the Snov.io page. A web search for the name with Recruitcha returned nothing.
- Who "Anita" is (x.com/anitarecruitcha) is unknown. It may be an AI-recruiter persona, but that is unconfirmed.
- No Product Hunt, YC, or Crunchbase profile was found.

---

## Q2. Which legal pages exist, and what do they say? (Privacy, Terms, cookies, DPA, sub-processors, security)

### Takeaway
recruitcha.ai publishes only two legal pages: a Privacy Policy and Terms of Service, both "Effective as of July 1, 2026." The site has no cookie policy, no DPA text (the Terms reference "Exhibit A" but it is not published), no sub-processor list, and no security or trust page. Every probed path returned 404. The Privacy Policy is a generic website-visitor template with an enrichment paragraph bolted on. It names **no vendors** and never mentions LinkedIn, scraping, AI/LLMs, or non-user data subjects.

### Cited Findings
**Which pages exist**
- Footer "Legal" links only to /privacy-policy and /legal/terms. The sitemap lists no other legal URLs — [recruitcha.ai](https://www.recruitcha.ai/); [sitemap.xml](https://www.recruitcha.ai/sitemap.xml)
- Probed paths that returned HTTP 404 (fetched directly 2026-12-05): /legal, /legal/privacy, /legal/dpa, /dpa, /subprocessors, /legal/subprocessors, /cookie-policy, /legal/cookies, /security, /trust, /terms, /privacy.
- The Wayback Machine availability API returned no snapshots for recruitcha.ai/privacy-policy.

**Privacy Policy scope**
- The policy describes "information we may collect from you or that you may provide when you visit the website recruitcha.ai". Collection is "from and about users of our Website" — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- User data collected: "name, address, email address, telephone number, business title, financial information", plus usage data, IP addresses, cookies, and web beacons — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)

**Privacy Policy: enrichment language (exact quotes)**
- Purposes: "To provide data enrichment and contact discovery features, which may involve transmitting your query inputs to third-party providers to return publicly available business contact information."
- Disclosure: "To transmit limited query inputs (such as a name or company domain) to third-party data enrichment providers in order to return publicly available business contact information as part of our contact-finding features."
- "We do not maintain our own database of enriched contact information, and we retain enriched results only as necessary to provide the feature or meet legal obligations. Enrichment results are provided “as-is,” may be incomplete or inaccurate, and are not independently verified by Recruitcha, Inc. You are responsible for ensuring that any use of enriched contact information complies with applicable data protection, anti-spam, and direct marketing laws."
- Transfers: "Recruitcha, Inc is a US-based company and we provide our Services globally." Listed categories:
  - "Cloud hosting and storage providers"
  - "Payment processing partners"
  - "Analytics, communication, and support tools"
  - "Third-party data enrichment providers that process limited query inputs to return publicly available business contact information as part of our contact-finding features."

All four bullets above: [Privacy Policy](https://www.recruitcha.ai/privacy-policy)

**Privacy Policy: ad tech, security, and deletion**
- Third-party ad tracking: "Some content or applications, including advertisements, on the Website are served by third-parties, including advertisers, ad networks and servers..." The opt-out offered is via the NAI.
- Security claim: "All information you provide to us is stored on our secure servers behind firewalls. All data is encrypted using SSL technology."
- Deletion: "We cannot delete your personal information except by also deleting your user account."

All three bullets above: [Privacy Policy](https://www.recruitcha.ai/privacy-policy)

**Terms of Service: data processing and security**
- "All data processing activities by the Services will be governed by the DPA."
- "DPA" is defined as "the data processing addendum attached hereto as Exhibit A". Security is "described in the Provider’s Technical and Organizational Measures set forth as Schedule B to the DPA". Neither Exhibit A nor Schedule B appears on the page.

Both bullets: [Terms](https://www.recruitcha.ai/legal/terms)

**Terms of Service: other notable clauses**
- §1 definition: "Code" means "JavaScript code, software development kits (SDKs) or other code provided by the Provider for deployment on Customer Properties". This is boilerplate suggesting a tracking-pixel or SDK provision, but no such product is advertised.
- §3.7 Anonymized Data: the Provider may use "non-personally identifiable" usage data "for any business purpose during and after the term".
- §15 Publicity: the Provider may name the Customer as a customer on its website.

All three bullets: [Terms](https://www.recruitcha.ai/legal/terms)

### Inferences
- The Terms appear adapted from a standard SaaS template (Order Form, Beta Offerings, Code/SDK definitions). The Privacy Policy appears to be a common website-privacy template, with enrichment paragraphs and EEA/UK/CH and US-state-rights sections added for the July 2026 revision.
- Since the DPA is incorporated by reference but not published, EU customers cannot review sub-processors without asking. This is a notable compliance gap for a product that processes EU and UK prospect data. The Snov.io page says the product operates in the US, UK, and Europe.

### Gaps
- The DPA (Exhibit A), the security measures (Schedule B), and the sub-processor list are not publicly available.
- No historical versions of the policies were retrievable. Wayback returned no snapshots, so changes over time cannot be assessed.

---

## Q3. Named third parties and data categories: users vs non-users (hiring managers and candidates)

### Takeaway
The recruitcha.ai legal pages name **zero** vendors. Vendor evidence comes from four places:
1. **Product docs:** a LinkedIn account connection for Monitor Connections and Opportunities.
2. **Integrations:** outbound destinations only.
3. **Page source:** Vercel, Next.js, Sanity CMS, Google Tag Manager/GA4, PostHog, Ahrefs Analytics, Cal.com, and Mintlify.
4. **The sister site recruitcha.com:** Twilio, Retell AI, RB2B, and Retention.com.

No source names Apify, Crustdata, People Data Labs, Proxycurl, Coresignal, Bright Data, Apollo-as-provider, ContactOut, Hunter, OpenAI, Anthropic, Google-as-LLM, AWS, Supabase, Stripe, or SendGrid.

### Cited Findings
**LinkedIn connection (stated in the docs, not in the legal pages)**
- "If you use **Monitor Connections**, connect your LinkedIn account so Recruitcha can scan posts from your 1st-degree connections for hiring keywords. Fresh Jobs, Stale Jobs, and Market Mapping do not require LinkedIn for sourcing." — [Docs: Account Setup](https://docs.recruitcha.ai/account-setup)
- "Securely sync your LinkedIn connections, and business development opportunities will automatically be surfaced against our database of jobs from ATS systems and hiring posts from your network." — [Docs intro](https://docs.recruitcha.ai/introduction)
- "Opportunities requires a connected LinkedIn account." Opportunity types include "Already connected", described as "The hiring manager for a role is already a 1st-degree LinkedIn connection". Scoring uses "likely hiring manager, prior dialogue, and network match" — [Docs: Opportunities](https://docs.recruitcha.ai/opportunities/overview)
- Terms §5: "the Customer may be required to input its credentials for such Third-Party Platform. By enabling use of the Services with any Third-Party Platform, the Customer authorizes Recruitcha, Inc to access Customer’s accounts with such Third-Party Platform" — [Terms](https://www.recruitcha.ai/legal/terms)

**Non-user data categories (hiring managers)**
- Fields: name, title, company, and LinkedIn URL, plus verified work email and sometimes phone.
- Job-change context: previous role, new role, and start date.
- Network context: whether the person is a 1st-degree connection, their hiring posts, and "prior dialogue".

Sources: [Docs: Export Enrichment](https://docs.recruitcha.ai/export/enrichment); [Monitor Job Changes](https://www.recruitcha.ai/product/monitor-job-changes); [Docs: Opportunities](https://docs.recruitcha.ai/opportunities/overview); [Recruiterflow blog](https://recruiterflow.com/blog/recruitcha-gtm-integration/)

**Candidate data**
- In the SaaS product, MPC List Builder lets users "attach up to five MPC resumes to generate AI pitch points". The privacy policy does not mention resumes or AI processing — [MPC List Builder](https://www.recruitcha.ai/product/mpc-list-builder)
- The Managed Service "pull[s] candidates from multiple sources". The sources are not named — [Managed Service](https://www.recruitcha.ai/managed-service)

**AI**
- Credits "create AI outbound fields" — [llms.txt](https://www.recruitcha.ai/llms.txt)
- "AI pitch fields help personalize outbound … using job context Recruitcha already mapped" — [Docs: Export Enrichment](https://docs.recruitcha.ai/export/enrichment)
- No LLM provider is named anywhere on recruitcha.ai, in the docs, or in the legal pages.

**Integrations (outbound destinations only, not data sources)**
- Instantly, Aimfox, HeyReach, Snov.io, Outreach, Salesforge, SourceWhale, Dripify, Atlas, HubSpot, Loxo, Recruit CRM, Recruiterflow, Zoho, Recruitly, Google Sheets, and Webhook ("POST … to Clay, Make") — [llms.txt](https://www.recruitcha.ai/llms.txt)

**Tech-stack signals from raw page source (fetched 2026-12-05)**
- Marketing site:
  - Next.js (`/_next/` assets)
  - Sanity CMS (images from `cdn.sanity.io/images/m822snt3/production/...`)
  - Google Analytics 4 (`G-MHCD1HM5XC`) via googletagmanager.com
  - Ahrefs Analytics (`analytics.ahrefs.com`)
  - Cal.com demo booking

  Source: [recruitcha.ai](https://www.recruitcha.ai/)
- Web app (app.recruitcha.ai):
  - Next.js hosted on Vercel (OG image at `recruitcha-gtm-saas.vercel.app`; `dpl_` deployment IDs)
  - Google Tag Manager `GTM-TP7R9B2L`
  - A `PostHogProvider` component in the JS bundle, which indicates PostHog product analytics

  Source: [app login](https://app.recruitcha.ai/login)
- Docs: hosted on Mintlify (docs.recruitcha.ai; images on mintcdn.com/recruitchagtm) — [Docs](https://docs.recruitcha.ai/introduction)
- robots.txt explicitly allows GPTBot, ClaudeBot, PerplexityBot, Google-Extended, and others. It disallows /api/, /studio (Sanity Studio), /proposals, /intake, and /dev/ — [robots.txt](https://www.recruitcha.ai/robots.txt)

**Sister site recruitcha.com: candidate-facing Privacy Policy (last updated February 20, 2026)**
- Data collected: "Contact information (name, email, phone number)", "Professional information (work history, skills, education)". Uses include "Improve our AI matching algorithms" and contacting candidates via "Email / Voice calls / SMS text messages / iMessage".
- Named vendors: "trusted third-party service providers (such as Twilio for SMS/Retell AI for voice communications)".
- Visitor de-anonymization: "cookies and similar technologies may be used by our online data partners or vendors to associate these activities with other personal information they or others have about you, including by association with your email. We (or service providers on our behalf) may then send communications and marketing to these email addresses." Opt-outs are listed at app.retention.com/optout and rb2b.com/rb2b-gdpr-opt-out.

Source for all three bullets: [recruitcha.com Privacy](https://www.recruitcha.com/legal/privacy)
- Page source of recruitcha.com contains `reb2b` script references (4 occurrences), Google Tag Manager `GTM-PNGMK5ZK`, GA4 `G-9YLBY5QB3B`, and Cal.com. This confirms an RB2B website-visitor identification pixel is deployed — [recruitcha.com](https://www.recruitcha.com/)
- recruitcha.com AI Fairness Policy (last updated June 16, 2025): "Our AI systems are designed to match candidates with opportunities based solely on relevant skills, experience, and qualifications". It also promises "Human Oversight" and "Candidate Control". The contact address is misspelled as "contact@recuitcha.com" — [recruitcha.com AI Fairness](https://www.recruitcha.com/legal/ai_fairness)
- recruitcha.com Terms §1.1: providing a phone number gives "express consent to receive communications … emails, voice calls, SMS text messages, and iMessages". Referral program: partner agencies earn "$500 USD payout for every ten (10) qualified candidates" — [recruitcha.com Terms](https://www.recruitcha.com/legal/terms)

### Inferences
**Where the job data likely comes from**
- The "200k+ jobs daily across 57+ ATS systems" is almost certainly harvested from public ATS job-board endpoints (Greenhouse, Lever, Ashby, Workday, and others), either directly or through a job-data vendor. This is an inference: no source or vendor is named.

**Where the profile data likely comes from**
- There is a tension between "580M+ hiring manager profiles" (marketing) and "We do not maintain our own database of enriched contact information" (privacy policy).
- Likely resolution: the profile and person search layer (MPC List Builder, job-change tracking, title/seniority filters) is licensed or queried from a third-party people-data provider. The policy's "query inputs (such as a name or company domain)" language matches a name-plus-domain email-finder or verification waterfall at export time.
- The 580M figure is in the range of LinkedIn-derived B2B people datasets, such as the ones sold by PDL, Coresignal, or Crustdata-type vendors. Which vendor is used is **not stated**.

**How the LinkedIn connection likely works**
- Connecting LinkedIn by entering credentials (Terms §5), then scanning 1st-degree connections' posts daily ("24-hour scan window"), and reading "prior dialogue" (message history), is consistent with an unofficial LinkedIn session-automation layer. That could be a Unipile-style API or cookie/session-based automation, not LinkedIn's official APIs. This is an inference: no vendor or method is named.
- The Terms shift LinkedIn-ToS risk to the customer (see Q5).

**Other inferences**
- The AI pitch fields imply an LLM API call per job or per hiring manager. The provider is undisclosed and not listed as a processor category in the privacy policy.
- Processing of uploaded MPC resumes (candidate PII) by AI is not described in any privacy document.
- The RB2B/Retention.com disclosure on recruitcha.com shows the company is comfortable with identity-resolution vendors. The recruitcha.ai policy's generic "advertisers, ad networks" language could cover similar tools, but no such pixel was observed in the recruitcha.ai HTML.

### Gaps
- The enrichment provider(s), job-data source, people-database source, LinkedIn connection mechanism, LLM provider, email-verification vendor, database and hosting (beyond Vercel for the front end), payment processor, and transactional email provider are all unnamed.
- Job postings that might reveal the stack were not found.
- The app's JS bundles were not fully decompiled. Only the login page HTML was inspected.

---

## Q4. Legal basis, retention, opt-out and removal for non-users, data broker status

### Takeaway
The only legal basis stated is generic: "legitimate interests … including data enrichment features". It is framed around *users*. The policy has no notice to non-user data subjects (hiring managers whose LinkedIn posts, job changes, and emails are processed), no candidate or prospect removal channel beyond emailing legal@recruitcha.ai, no do-not-contact or suppression list, and no mention of data-broker registration. Instead, the Terms make the **customer** the controller for outreach.

### Cited Findings
- Legal bases for EEA/UK/Switzerland residents: "Performance of a contract", "Legitimate interests— to operate, improve, and secure our Services, including data enrichment features, where these interests are not overridden by your rights", "Legal obligations", and "Consent" — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- Retention: "We retain personal information only for as long as necessary to fulfill the purposes for which it was collected…" and "We retain enriched contact information only as necessary to provide the feature or comply with legal obligations". No specific periods are given — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- Rights: the policy lists 13 US states plus EEA/UK/CH rights, including "Restrict or object to our processing of your personal information, including processing based on legitimate interests". It says "To exercise any of these rights please email us at legal@recruitcha.ai." — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- The policy says nothing about selling personal information, data-broker registration (California/Vermont/Texas/Oregon), or the source of personal data not collected from the data subject (GDPR Art. 14). Verified by full-text review of the policy on 2026-12-05 — [Privacy Policy](https://www.recruitcha.ai/privacy-policy)
- Terms §3.5(b): "The Customer acts as the data controller for all outreach or processing involving enriched data and must ensure a lawful basis for such processing, including honoring opt-out and unsubscribe obligations." — [Terms](https://www.recruitcha.ai/legal/terms)
- On recruitcha.com, candidate rights include access, correction or deletion, and export, plus "replying 'STOP'" for SMS. Requests go to "contact@recuitcha.com" (sic) — [recruitcha.com Privacy](https://www.recruitcha.com/legal/privacy)

### Inferences
- Recruitcha's posture is "we are a pass-through, not a database". The pieces are: no own enriched-contact database, enrichment results that are not retained, and the customer as controller. This likely aims to avoid data-broker classification and Art. 14 obligations.
- The posture is undercut by marketing claims ("580M+ hiring manager profiles", "1M+ ATS jobs monitored", Pooled Network graphs, and background job listening even when signals are paused: "Recruitcha can still listen for jobs in the background so network matches stay current" — [Docs: Opportunities](https://docs.recruitcha.ai/opportunities/overview)).
- Under GDPR, Recruitcha would likely still be a controller for its own monitoring and graph-matching activities.
- Pooled Network means one user's LinkedIn connections (third parties) are shared with teammates. No privacy notice addresses this.

### Gaps
- No public evidence of data-broker registry entries for Recruitcha, Inc. The state registries were not checked directly in this pass.
- No DSAR or opt-out form for non-users exists, and no stated response timelines.

---

## Q5. Customer responsibilities and restrictions in the Terms

### Takeaway
The Terms put almost all compliance risk on the customer. The customer warrants lawful rights to all data, compliance with third-party platform ToS (implicitly LinkedIn), anti-spam and data-protection compliance, and controller status for outreach. The customer also indemnifies Recruitcha. LinkedIn, CAN-SPAM, and GDPR are not named explicitly, except GDPR within the definition of "Sensitive Personal Information".

### Cited Findings
- §3.4(a): "The Customer is solely responsible for the accuracy, content, and legality of all Customer Data." The customer warrants that no Customer Data will violate "(iii) any terms of service, privacy policies or other agreements governing Customer’s accounts with any Third-Party Platforms." — [Terms](https://www.recruitcha.ai/legal/terms)
- "Third-Party Platform" is defined as "any software, software-as-a-service, data sources or other products or services not provided by the Provider that are integrated with or otherwise accessible through the Services." "Customer Data" includes data "imported to the Services by the Customer (including from Third-Party Platforms)". — [Terms](https://www.recruitcha.ai/legal/terms)
- §3.4(b): no Sensitive Personal Information. This covers PCI card data, HIPAA PHI, and "any other personal data of an EU citizen deemed to be in a 'special category' (as identified in the EU General Data Protection Regulation…)". — [Terms](https://www.recruitcha.ai/legal/terms)
- §3.4(c): "the Customer will not engage in any unsolicited advertising, marketing, or other activities using the Services, including without limitation any activities that violate the applicable Laws." Note that this sits in tension with a product built for cold outbound BD. — [Terms](https://www.recruitcha.ai/legal/terms)
- §3.5(a): enrichment data is retrieved "through third-party data enrichment providers, which the Provider may change or replace at any time. Enriched data is provided 'as-is' and may be incomplete, inaccurate, outdated, or derived from public sources." Recruitcha "is not liable for any damages, penalties, or claims arising from its use or from the practices of enrichment providers." — [Terms](https://www.recruitcha.ai/legal/terms)
- §3.5(b): the customer is "solely responsible" for compliance with "data protection, privacy, and anti-spam regulations" and "acts as the data controller". — [Terms](https://www.recruitcha.ai/legal/terms)
- §3.6: the customer indemnifies Recruitcha against claims relating to "any Customer Data, Customer’s use of a Third Party Platform, or Customer’s use of the Services in violation of Laws". — [Terms](https://www.recruitcha.ai/legal/terms)
- §2.4 restrictions:
  - no reselling or sublicensing
  - no reverse engineering or access to "non-public APIs"
  - no derivative works
  - no publicly disseminating "information regarding the performance of the Services"

  Source: [Terms](https://www.recruitcha.ai/legal/terms)
- §2.x API limits: Recruitcha "may monitor the Customer’s usage of such APIs and limit the number of calls". §8 allows suspension for breach of §§2.4 and 3.4. — [Terms](https://www.recruitcha.ai/legal/terms)
- Liability is capped at fees paid in the prior 12 months. Excluded damages include "FAILURE OF SECURITY MECHANISMS". — [Terms](https://www.recruitcha.ai/legal/terms)

### Inferences
- The §3.4(a)(iii) warranty plus the §3.6 indemnity together mean that if LinkedIn objects to automated post scanning through a connected account, the risk sits contractually with the recruiter who connected the account. The same applies to account restriction.
- The "no unsolicited marketing" clause is boilerplate that conflicts with the core use case of cold emailing hiring managers. It likely exists as a liability shield rather than an operative restriction.

### Gaps
- The full DPA terms (processor vs. controller roles, SCCs, sub-processor notice) are unavailable, so Recruitcha's own role allocation for EU data cannot be assessed.
