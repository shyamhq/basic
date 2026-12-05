# Legal and Compliance Landscape: Collecting Professional Profile Data (esp. LinkedIn) for AI Recruiting and Cold Outreach (as of December 2026)

> Research notes, not legal advice. Searches ran on 2026-12-05. Several items come from law-firm or trade-press summaries rather than primary texts. Those are flagged where it matters.

## 1. Case law on scraping: hiQ, Meta/X v. Bright Data, LinkedIn v. Proxycurl/ProAPIs, and logged-in vs logged-out

### Takeaway
In the US, the case law now splits two ways:
- **Logged-out scraping of truly public pages:** this is hard for platforms to stop. CFAA claims are weak after hiQ. In Meta v. Bright Data, the court held Meta's terms did not reach logged-out scraping. In X v. Bright Data, X's contract claims were held preempted by the Copyright Act.
- **Logged-in scraping and fake accounts:** this is reliably losing territory. hiQ ended with a $500k judgment and a permanent injunction. Proxycurl shut down and accepted a permanent injunction. LinkedIn is actively suing ProAPIs.

For a startup, relying on any LinkedIn scraping vendor that uses accounts is a high-risk choice, both legally and operationally.

### Cited Findings
**hiQ Labs v. LinkedIn (N.D. Cal. / 9th Cir., 2017–2022)**
- In November 2022 the district court held that hiQ breached LinkedIn's User Agreement in two ways: through automated scraping of profiles, and by hiring crowdsourced workers ("turkers") to create fake profiles — [Proskauer](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/); [LinkedIn press release, Nov 2022](https://news.linkedin.com/2022/november/court-order-affirms-linkedin-s-legal-positions-against-hiq-in-da)
- The case ended with a stipulated consent judgment, approved by the court around Dec 8, 2022 (filing reported as Dec 6–7). Its terms:
  - a $500,000 judgment against hiQ;
  - hiQ stipulated that LinkedIn could establish liability under the CFAA and California trespass/misappropriation claims;
  - a permanent injunction barring hiQ from scraping LinkedIn in breach of the User Agreement, from creating or using fake accounts, and from using LinkedIn to build a commercial service without permission;
  - deletion of hiQ's scraping software and of all scraped data.

  Sources: [Proskauer](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/); [Stipulation (DocumentCloud)](https://s3.documentcloud.org/documents/23429042/hiq-stip.pdf); [National Law Review](https://natlawreview.com/article/linkedin-s-data-scraping-battle-hiq-labs-ends-proposed-judgment); [Morgan Lewis](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraping-suit-provides-guidance-to-data-scrapers-and-web-operators)
- Background, which I did not re-verify against the primary opinions: the 9th Circuit's 2019 and April 2022 rulings (the 2022 ruling came after the Supreme Court's remand in light of Van Buren) upheld a preliminary injunction for hiQ. They reasoned that scraping publicly accessible pages likely is not access "without authorization" under the CFAA. That is why the final outcome turned on contract and fake accounts rather than the CFAA — [Morgan Lewis](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraping-suit-provides-guidance-to-data-scrapers-and-web-operators); [ZwillGen](https://www.zwillgen.com/alternative-data/hiq-v-linkedin-wrapped-up-web-scraping-lessons-lea)

**Meta Platforms v. Bright Data (N.D. Cal., Judge Chen, Jan 23, 2024)**
- The court granted Bright Data summary judgment on Meta's breach-of-contract claim. It held that the Facebook and Instagram terms, read under the canons of construction, prohibit only logged-in scraping, not logged-off scraping of public data. Meta also had not shown that Bright Data scraped while logged in or accessed non-public data — [TechCrunch](https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued); [Farella Braun + Martel](https://www.fbm.com/technology/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/); [Eric Goldman blog](https://blog.ericgoldman.org/archives/2024/01/game-on-bright-data-scores-major-victory-in-web-scraping-dispute-with-meta-guest-blog-post.htm)
- Meta then dropped its remaining claims in February 2024, so there was no appeal — [TechCrunch, Feb 2024](https://techcrunch.com/2024/02/26/meta-drops-lawsuit-against-web-scraping-firm-bright-data-that-sold-millions-of-instagram-records/)

**X Corp. v. Bright Data (N.D. Cal., No. 23-03698, Judge Alsup, May 2024)**
- The court dismissed X's state-law claims (contract and others) over scraping and selling public posts as preempted by the Copyright Act. X does not own the copyright in user content, so it cannot use its terms of service to create "copyright-like" control. Leave to amend was allowed — [Skadden](https://skadden.com/insights/publications/2024/05/district-court-adopts-broad-view); [CNBC](https://www.cnbc.com/2024/05/10/elon-musks-x-loses-lawsuit-against-bright-data-over-data-scraping.html); [Davis Polk](https://www.davispolk.com/index%2ephp/insights/client-update/recent-district-court-decision-casts-doubt-terms-use-barring-data-scraping)

**LinkedIn v. Proxycurl (Nubela) — filed January 2025**
- LinkedIn sued Proxycurl in January 2025. It alleged mass scraping of member profiles through fake accounts, plus fraud and trademark misuse — [LinkedIn press release](https://news.linkedin.com/2025/linkedin-takes-legal-action-to-defend-member-privacy)
- Proxycurl shut down on July 4, 2025. Its CEO reportedly said it had built roughly a $10M business — [StartupHub](https://www.startuphub.ai/ai-news/startup-news/2025/the-1-linkedin-scraping-startup-proxycurl-shuts-down)
- LinkedIn announced the case resolved with a court-ordered permanent injunction. Proxycurl must:
  - permanently delete all LinkedIn data obtained by unauthorized means;
  - stop accessing LinkedIn unlawfully;
  - send the injunction to its customers.

  Sources: [LinkedIn press release](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData); [Social Media Today](https://www.socialmediatoday.com/news/linkedin-wins-legal-case-data-scrapers-proxycurl/756101/)
- Bloomberg Law described Proxycurl as the first of LinkedIn's 2025 anti-scraping suits to end — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/linkedin-battles-online-scrapers-in-perpetual-struggle-over-data)

**LinkedIn v. ProAPIs Inc. (N.D. Cal., No. 3:25-cv-8393, filed ~Oct 2, 2025)**
- Defendants: ProAPIs, its CEO Rahmat Alam, and (per Law360) Netswift.
- LinkedIn alleges an "industrial-scale" network of millions of fake accounts used to scrape profiles, posts, reactions, and comments, sold for up to $15,000/month. It says ProAPIs registered hundreds or thousands of new accounts daily even as LinkedIn restricted them.
- LinkedIn seeks destruction of the data, notice to customers, and damages including punitive damages.

  Sources: [SecurityAffairs](https://securityaffairs.com/183001/security/linkedin-sues-proapis-for-15k-month-linkedin-data-scraping-scheme.html); [The Record](https://therecord.media/linkedin-sues-data-scraping-company); [Law360 docket](https://www.law360.com/cases/68de9ea5043f17a5733e2cb8); [iTnews](https://www.itnews.com.au/news/linkedin-sues-alleged-data-scrapers-that-use-millions-of-fake-site-accounts-620843?edate=20251008&eid=1)
- Bloomberg Law reported a Dec. 8 filing in which both parties were exploring early resolution — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/linkedin-battles-online-scrapers-in-perpetual-struggle-over-data)

### Inferences
- **Logged-out, public-page collection:** the US contract and CFAA risk is materially lower, given Meta v. Bright Data and X v. Bright Data. Both are district-court rulings only, not binding appellate precedent. Even so, privacy law (GDPR, CCPA, Delete Act) still applies to whatever you collect.
- **Logged-in collection, fake or rented accounts, and "account farms":** this is where every LinkedIn win has come (hiQ, Proxycurl, and likely ProAPIs). These cases add fraud, trademark, and CFAA-type exposure. Customers of such vendors may receive injunction notices and lose their data overnight. Proxycurl's customers did.
- **Vendor risk:** a startup that buys "LinkedIn data APIs" inherits this risk. Diligence on vendors' collection methods matters as much as your own conduct.
- **Technical-measure circumvention:** working around IP blocks or CAPTCHAs, or continuing after a cease-and-desist, could strengthen a platform's CFAA or trespass theory. This is drawn from the hiQ stipulation's CFAA concession, not from a fresh ruling.

### Gaps
- I did not retrieve the primary 9th Circuit opinions (938 F.3d 985 (2019); 31 F.4th 1180 (2022)) in this session. The CFAA characterization above relies on secondary summaries.
- I found no confirmed final outcome for LinkedIn v. ProAPIs as of Dec 2026.
- I found no comprehensive list of other 2025–2026 LinkedIn suits. Bloomberg refers to multiple "2025 anti-scraping suits" without detail in the snippets.
- I did not research 2026 suits against data brokers beyond the CalPrivacy action in Section 4.

## 2. LinkedIn User Agreement prohibitions and enforcement against tools

### Takeaway
LinkedIn's User Agreement (effective Nov 3, 2025) expressly bans, in Section 8.2:
- scraping by any means, explicitly including browser plugins and add-ons;
- bots and automation;
- fake identities;
- copying or redistributing data, including data obtained via third-party aggregators or brokers;
- monetizing LinkedIn data.

Enforcement runs from account restrictions to lawsuits. It also reached highly visible removals of Apollo.io's and Seamless.AI's company pages in March 2025, though the claim that they were permanently "banned" is not supported.

### Cited Findings
- **Section 8.2 "Don'ts"** (all from [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement)):
  - "Create a false identity on LinkedIn, misrepresent your identity," or use another person's account.
  - "Develop, support or use software, devices, scripts, robots or any other means or processes (such as crawlers, browser plugins and add-ons...) to scrape or copy the Services, including profiles and other data from the Services."
  - "Copy, use, display or distribute any information (including content) obtained from the Services" without consent. This applies even when the data is obtained via third parties such as data aggregators.
  - "Rent, lease, loan, trade, sell/re-sell or otherwise monetize the Services or related data" without LinkedIn's consent.
  - "Use bots or other unauthorized automated methods" to access the Services, add contacts, send messages, and similar actions.
- **Apollo.io and Seamless.AI page removals:** the companies' LinkedIn company pages disappeared around March 6, 2025, with no public reason from LinkedIn. Scraping was the widely suspected cause, and Evaboot and La Growth Machine were also reported as affected — [MarTech](https://martech.org/a-pair-of-lead-gen-providers-have-disappeared-from-linkedin/); [Salesmotion](https://salesmotion.io/blog/linkedin-removed-apollo-brand-page-2025-alternatives)
- **The "permanent ban" framing is not supported:**
  - A July 2026 update from LeadGenius corrected its earlier article. It says the page removals did not mean Apollo or Seamless were permanently banned or shut down, that Apollo has an active company page, and that Apollo still offers its Chrome extension — [LeadGenius (updated 2026)](https://www.leadgenius.com/resources/linkedins-b2b-data-crackdown-what-changed-by-2026)
  - Lower-quality blogs claiming a "late-2025 permanent ban" could not be corroborated.
- **Bloomberg Law** describes LinkedIn's escalating legal campaign against bot scrapers as AI raises the stakes — [Bloomberg Law](https://news.bloomberglaw.com/artificial-intelligence/linkedins-war-against-bot-scrapers-ramps-up-as-ai-gets-smarter)

### Inferences
- **Product risk:** any product feature that has users run an extension on LinkedIn to extract profiles creates two exposures:
  - for your users: User Agreement breach, with a risk of account restriction;
  - for you: inducement or tortious-interference-type theories, plus loss of platform access.
- **Lower-risk routes:**
  - candidate-provided data (resumes, OAuth "Sign in with LinkedIn" basic profile within API terms);
  - official LinkedIn partner programs (Talent Solutions / Recruiter System Connect);
  - licensed data providers with documented provenance;
  - the open web outside LinkedIn.
- **Section 8.2's "third parties such as data aggregators" clause** suggests LinkedIn views data bought from brokers that scraped it as covered too. This is contractually aimed at members. Whether it binds non-member downstream buyers is doubtful after X v. Bright Data.

### Gaps
- I did not retrieve LinkedIn's API/Developer Program terms or partner-program requirements for recruiting tools.
- I found no reliable figures on the scale of LinkedIn account bans for automation tools in 2025–2026.

## 3. GDPR: lawful basis, Art. 14 notice, enforcement (KASPR, Clearview, Bisnode), and EU AI Act high-risk classification for recruiting

### Takeaway
GDPR applies to publicly visible profile data in full.

**KASPR (CNIL, Dec 2024)** is the closest precedent to a LinkedIn-sourced contact-enrichment tool. It was fined €240k for:
- scraping contact details users had restricted;
- a 5-year rolling retention period;
- poor Art. 14 notice (English-only emails);
- vague source disclosures.

KASPR ended up deleting its whole database and stopping LinkedIn collection (order closed March 2026).

**Bisnode (Poland)** shows that Art. 14 notice to individuals is required even for public-register data. A website notice is not enough, and "too expensive" is not a valid Art. 14(5)(b) excuse. Per secondary reports, Poland's Supreme Administrative Court upheld the fine in 2023.

**EU AI Act:** recruitment and candidate-screening AI is Annex III high-risk. The Digital Omnibus pushed the Annex III obligations to **2 December 2027**.

### Cited Findings
**CNIL v. KASPR — decision of 5 Dec 2024, published 19 Dec 2024** (from [CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000) and [EDPB](https://www.edpb.europa.eu/news/data-scraping-french-supervisory-authority-fined-kaspr-eu240-000_en) unless noted):
- Fine: €240,000.
- KASPR's Chrome extension collected LinkedIn users' contact details even when users had limited visibility to 1st/2nd-degree connections or had masked them. The CNIL held this exceeded what legitimate interest could support, since people had expressed a choice not to make the data broadly available. The database held about 160M contacts.
- Further breaches:
  - retaining data for 5 years from each update, with updates triggered by job changes, so retention was effectively indefinite;
  - Art. 14 information sent by English-only email, which was not transparent or comprehensible;
  - answering access requests about the data source with "publicly available sources," which was insufficient.
- The order required KASPR to stop that collection, delete the data, and answer access requests properly within 6 months, with a penalty of €10,000 per day of delay.
- The CNIL closed the order by deliberation of 4 March 2026. KASPR had complied by deleting its database and ceasing all LinkedIn data collection — [CNIL closure notice](https://www.cnil.fr/en/closure-order-issued-against-kaspr)

**Clearview AI (Dutch DPA)**
- Fine: €30.5M, decision dated 16 May 2024 and announced Sept 2024. It came with four orders backed by up to €5.1M in non-compliance penalties, for illegally building a database of scraped faces. Clearview did not object, so the decision is final. The Dutch DPA also said it was considering holding executives personally liable — [EDPB](https://www.edpb.europa.eu/news/dutch-supervisory-authority-imposes-a-fine-on-clearview-because-of-illegal-data-collection-for_de); [TechCrunch](https://techcrunch.com/2024/09/03/clearview-ai-hit-with-its-largest-gdpr-fine-yet-as-dutch-regulator-considers-holding-execs-personally-liable); [Fortune](https://fortune.com/europe/2024/09/03/facial-recognition-clearview-fined-30-5-million-banned-invasive-ai-the-netherlands/)

**Bisnode / Dun & Bradstreet Poland (UODO, 2019)**
- Bisnode compiled data on millions of entrepreneurs from public registers (KRS, CEIDG). It sent individual Art. 14 notices only where it had email addresses and otherwise relied on a website notice.
- The UODO fined it about PLN 943,000 (~€220k) and rejected the argument that mailing notices was a "disproportionate effort" under Art. 14(5)(b) — [Blake Morgan](https://blakemorgan.co.uk/digital-marketing-agency-bisnode-fined-by-the-polish-dpa-for-failing-to-be-transparent-with-data-subjects); [TechCrunch 2019](https://techcrunch.com/2019/03/30/covert-data-scraping-on-watch-as-eu-dpa-lays-down-radical-gdpr-red-line)
- Procedural history conflicts across sources:
  - IAPP reported that the Warsaw administrative court partly overturned the decision in Dec 2019 and remanded — [IAPP](https://iapp.org/news/a/polish-court-overturns-dpas-first-gdpr-fine)
  - The UODO and Digital Policy Alert report that the Supreme Administrative Court upheld the UODO decision on 20 Sept 2023 — [UODO](https://bip.uodo.gov.pl/en/553/1572); [Digital Policy Alert](https://digitalpolicyalert.org/event/15788-issued-supreme-administrative-court-ruling-upholding-personal-data-protection-office-fine-against-bisnode)

**EU AI Act and the Digital Omnibus**
- The Digital Omnibus on AI has been published in the Official Journal (Regulation (EU) 2026/1744, per Orrick, July 29, 2026). Key changes:
  - High-risk obligations for Art. 6(2)/Annex III systems now apply from **2 December 2027** instead of 2 August 2026.
  - Systems placed on the market before that date are caught only if substantially modified afterward.
  - Providers of generative systems already on the market have until 2 Dec 2026 for Art. 50(2) marking.
  - A new "small mid-cap" category (<750 employees) gets SME-style relief.
  - There is an extended legal basis for processing special-category data for bias detection and correction, under a "strict necessity" standard.

  Source: [Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- Earlier commentary (mid-2026) had warned that if the Omnibus was not adopted before 2 Aug 2026, the original dates would apply. Orrick's July 2026 report of publication appears to resolve this, but confirm against the Official Journal — [IAPP](https://iapp.org/news/a/a-view-from-brussels-time-is-of-the-high-risk-essence); [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act); [CMS](https://cms.law/en/gbr/publication/digital-omnibus-on-ai-adjusted-timelines-and-transitional-provisions-explained)
- The Commission's Nov 2025 proposal tied the high-risk start to the availability of standards, with long-stop dates of 2 Dec 2027 (Annex III) and 2 Aug 2028 (product-embedded systems) — [Cooley](https://www.cooley.com/news/insight/2025/2025-11-24-eu-ai-act-proposed-digital-omnibus-on-ai-will-impact-businesses-ai-compliance-roadmaps); [MoFo](https://www.mofo.com/resources/insights/251201-eu-digital-omnibus?activity_id=5024547)
- Employment is one of the Annex III high-risk categories — [OneTrust](https://www.onetrust.com/blog/eu-digital-omnibus-proposes-delay-of-ai-compliance-deadlines/). Background, from the AI Act text and not re-fetched in this session: Annex III point 4 covers AI for recruitment or selection, in particular placing targeted job ads, analysing and filtering applications, and evaluating candidates.

### Inferences
- **Lawful basis:** legitimate interest (Art. 6(1)(f)) is the only realistic basis for sourcing passive candidates. It requires a documented legitimate interests assessment (LIA) covering purpose, necessity, and balancing. KASPR shows regulators weigh users' visibility settings and reasonable expectations heavily. The safest design collects only data people deliberately made public for professional contact, and never restricted or hidden fields.
- **Art. 14 notice:** this must be given within a reasonable period and at the latest within one month, or at first communication if earlier. It must name the specific source. KASPR and Bisnode together make "first outreach email carries full Art. 14 notice in the recipient's language, plus a one-click objection" the practical minimum. Mass data held without ever contacting the person still triggers notice duties, and Bisnode shows website-only notice is risky.
- **Retention:** it must be short and tied to purpose. KASPR's 5-year rolling retention was condemned. Many EU practitioners cite roughly 6–24 months for unengaged candidate data. That range is not sourced here, so treat it as a practitioner norm to verify.
- **Clearview** shows that scraping at scale for an AI product can draw eight-figure fines and personal-liability threats even against non-EU companies.
- **AI Act roles:** a startup selling AI candidate ranking or screening to employers is likely a high-risk AI **provider**. From 2 Dec 2027 it will need:
  - a risk management system;
  - data governance and bias examination;
  - technical documentation and logging;
  - transparency to deployers;
  - human oversight design;
  - accuracy and robustness;
  - a quality management system;
  - conformity assessment, CE marking, and EU database registration.

  Its employer customers become **deployers**, with worker-information and oversight duties. AI literacy (Art. 4) and the prohibited practices (Art. 5, e.g., emotion recognition in the workplace) already applied from Feb 2025. Treat these obligations as background from the AI Act text, not verified against the Omnibus changes.

### Gaps
- I found no Italian Garante decision specifically on LinkedIn or recruiting scrapers. The Italian Garante's 2022 €20M Clearview fine is widely reported but was not verified in this session.
- I did not retrieve EDPB guidance on legitimate interest (Guidelines 1/2024) or any DPA guidance specific to recruiting/sourcing tools.
- The exact current text of Annex III point 4 post-Omnibus was not fetched.
- UK GDPR / ICO position not researched (e.g., the ICO's joint statement on scraping with other regulators).

## 4. US law: CCPA/CPRA and the Delete Act (DROP), other state broker laws, NYC LL144, Illinois, Colorado, CAN-SPAM, TCPA

### Takeaway
A platform that builds profiles of people it has no direct relationship with and sells or licenses access is very likely a "data broker" under California law. The Delete Act's DROP platform has been live for brokers since **August 1, 2026**:
- brokers must pull deletion requests at least every 45 days;
- penalties run $200 per request per day, with no aggregate cap;
- CalPrivacy's first broker enforcement came in August 2026.

AI-in-hiring rules are a patchwork:
- **NYC LL144:** annual bias audits. Enforcement is weak per a Dec 2025 state audit.
- **Illinois HB 3773:** notice and anti-discrimination rules, effective Jan 1, 2026.
- **Colorado:** repealed and replaced its AI Act with SB 26-189, effective Jan 1, 2027, but enforcement is stayed pending xAI litigation.

The TCPA's one-to-one consent rule is dead, but core consent rules for autodialed or prerecorded calls and texts to cell phones remain.

### Cited Findings
**California Delete Act / DROP**
- Registered data brokers must access DROP at least once every 45 days from Aug 1, 2026, process deletion requests, and report status — [CalPrivacy](https://privacy.ca.gov/data-brokers); [CalPrivacy DROP for brokers](https://privacy.ca.gov/drop-for-data-brokers/). TechCrunch describes a 90-day window to process and report, a discrepancy to check against the regulations — [TechCrunch](https://techcrunch.com/?p=3079517)
- Penalty: $200 per deletion request per day of non-compliance — [CalPrivacy](https://privacy.ca.gov/drop-for-data-brokers/)
  - No aggregate cap, per [National Law Review](https://natlawreview.com/article/californias-drop-enforcement-phase-live).
  - FKKS estimates a 30-day failure across 345k signups could exceed $10M — [FKKS](https://technologylaw.fkks.com/post/102ngdl/drop-is-now-live-what-you-need-to-know)
- Consumer sign-ups on DROP: reported as 300k+ in spring 2026, then 345k, then 475k+ — [TrustArc](https://trustarc.com/resource/california-delete-act-drop-platform-data-brokers/); [Paul Weiss](https://www.paulweiss.com/insights/client-memos/california-privacy-protection-agency-s-first-enforcement-action-against-data-broker-signals-industry-scrutiny)
- First enforcement: on Aug 11, 2026, CalPrivacy fined broker LocateSmarter $116,490 under both the CCPA and the Delete Act — [Paul Weiss](https://www.paulweiss.com/insights/client-memos/california-privacy-protection-agency-s-first-enforcement-action-against-data-broker-signals-industry-scrutiny); [CA Governor](https://www.gov.ca.gov/2026/08/13/icymi-california-takes-historic-action-against-data-brokers/)

**NYC Local Law 144 (AEDT)**
- Employers using automated employment decision tools for hiring or promotion must commission annual independent bias audits; background requirements also include publishing audit summaries and giving candidate notice — [Nelson Mullins](https://www.nelsonmullins.com/insights/alerts/privacy_and_data_security_alert/all/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law-privacy)
- NY State Comptroller audit (Report 2024-N-6, Dec 2025, covering July 2023–June 2025) found that DCWP "had not designed or implemented an effective enforcement system" — [Nelson Mullins](https://www.nelsonmullins.com/insights/alerts/privacy_and_data_security_alert/all/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law-privacy)

**Illinois HB 3773** (amends the Illinois Human Rights Act; signed Aug 9, 2024; effective Jan 1, 2026)
- Prohibits employers from using AI that has a discriminatory effect in recruitment, hiring, and other decisions, including using zip code as a proxy.
- Requires notice to employees and applicants when AI is used.
- No formal bias audit or impact assessment is required.
- Enforced by the IDHR and the Human Rights Commission. IDHR rulemaking was reported postponed as of June 2026.

  Sources: [Taft](https://www.taftlaw.com/news-events/law-bulletins/new-illinois-law-restricts-use-of-ai-in-employment-practices/); [Nelson Mullins](https://www.nelsonmullins.com/insights/blogs/ai-task-force/ai/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law); [SHRM](https://shrm.org/topics-tools/tools/express-requests/illinois-amends-the-human-rights-act-to-limit-the-use-of-predict)
- Nelson Mullins also flags a new Connecticut AI law affecting employment decisions (details not retrieved) — [Nelson Mullins](https://www.nelsonmullins.com/insights/blogs/ai-task-force/ai/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law)

**Colorado AI Act**
- SB 24-205's effective date was first delayed from Feb 1, 2026 to June 30, 2026, by SB 25B-004, signed Aug 28, 2025 — [Akin](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/colorado-postpones-implementation-of-colorado-ai-act-sb-24-205)
- It was then repealed and replaced by SB 26-189, signed May 14, 2026. The new law takes a narrower "Automated Decision-Making Technology" (ADMT) approach and is effective Jan 1, 2027, for decisions made on or after that date — [AFS Law](https://www.afslaw.com/perspectives/alerts/colorado-replaces-its-landmark-ai-act-new-framework-what-developers-and); [Baker Botts](https://ourtake.bakerbotts.com/post/102msga/colorado-repeals-and-replaces-ai-act); [Proskauer](https://www.proskauer.com/pub/what-colorado-ai-laws-major-rewrite-means-for-employers)
- xAI sued the Colorado AG on Apr 9, 2026, and a federal magistrate judge blocked enforcement of SB 205 on Apr 27, 2026. The AG agreed to stay enforcement of SB 205 or any replacement, including SB 26-189, pending a ruling on xAI's preliminary-injunction motion — [JD Supra](https://www.jdsupra.com/legalnews/colorado-ai-law-in-flux-comprehensive-2107294/)

**TCPA**
- The 11th Circuit vacated the FCC's one-to-one consent rule on Jan 24, 2025 (*Insurance Marketing Coalition v. FCC*) — [MoFo](https://mofo.com/resources/insights/250130-eleventh-circuit-vacates-fcc-s-tcpa-one-to-one-consent-rule). The FCC formally eliminated it by final rule in Sept 2025 — [Goodwin](https://www.goodwinlaw.com/en/insights/blogs/2025/09/the-fcc-issues-final-rule-formally-eliminating-the-one-to-one-consent-requirement)
- Separately, FCC revocation-of-consent rules were scheduled for Apr 11, 2025. They require honoring revocation made by any reasonable means within 10 business days. Their later status is unverified — [McGuireWoods](https://www.mcguirewoods.com/client-resources/alerts/2025/1/delayed-one-to-one-consent-rule-gives-companies-reprieve-plus-other-tcpa-updates/)

### Inferences
- **Data broker status:** if the platform sells or licenses candidate profiles of people who are not its users, it likely meets California's data broker definition. That means annual registration and DROP integration, a recurring 45-day deletion cycle, and suppression so deleted people are not re-collected. Pure "employer uses its own ATS data" tools likely are not brokers, so the business model drives this classification.
- **CCPA/CPRA:** CCPA applies above the revenue or volume thresholds. Duties include notice at collection, rights to know, delete, and opt-out of sale/sharing, and risk assessments and ADMT rules under the 2025 CPPA regulations. The ADMT/risk-assessment regulations were not retrieved in this session, so verify their dates.
- **NYC LL144 burden:** the bias-audit duty legally sits on the employer, but vendors in practice must supply audit-ready data and often commission audits. Weak enforcement does not reduce private-litigation or EEOC/Title VII disparate-impact exposure.
- **Cold outreach email:** B2B cold email is legal in the US under CAN-SPAM, which is opt-out based. It requires:
  - no deceptive headers or subject lines;
  - a valid physical address;
  - a working unsubscribe honored within 10 business days.

  This is background, not fetched. Note that recruiting emails offering a job may not even be "commercial" under CAN-SPAM, which is uncertain.
- **SMS/calls:** for cold SMS or calls to candidates' mobile numbers, the safest assumption is that autodialed or AI-voice calls and texts require prior express consent. That is high-risk for cold outreach given statutory damages of $500–$1,500 per message (background, not fetched).

### Gaps
- Vermont, Texas, and Oregon data broker registration laws were not researched in this session, beyond knowing they exist. Specific thresholds, fees, and 2025–2026 amendments are unverified.
- The current CAN-SPAM per-violation civil penalty (inflation-adjusted) is not retrieved. Check the FTC.
- The Illinois AI Video Interview Act (820 ILCS 42) was not separately researched. It requires notice, explanation, consent, and deletion when AI analyzes video interviews, but this is background only.
- The CPPA ADMT and risk-assessment regulations (finalized 2025) and their phased dates were not retrieved.
- The current status of the xAI v. Colorado preliminary injunction (as of Dec 2026) is unknown.
- Whether TCPA rules distinguish B2B cell numbers was not confirmed.

## 5. India DPDP Act 2023 / DPDP Rules 2025 implications

### Takeaway
The DPDP Rules were notified on Nov 13/14, 2025, with an 18-month phase-in. Core obligations (notice, consent, rights, security, breach reporting) bite around **May 2027**.

Section 3(c)(ii) excludes personal data "made publicly available" by the data principal or under legal obligation. That could cover self-published LinkedIn profiles, but its scope is contested:
- the government has told Parliament that scrapers must still comply;
- the Rules don't clarify it.

An India-based startup processing EU or US residents' data still faces GDPR (Art. 3(2)) and US state laws regardless.

### Cited Findings
- **Notification and phase-in:** MeitY notified the DPDP Rules, 2025 on 13 Nov 2025 per the gazette (PIB says 14 Nov). Implementation is phased under Section 1(2):
  - Data Protection Board and initial provisions took effect immediately;
  - core obligations for data fiduciaries (consent notices, operational processes) apply after 18 months, around May 2027.

  Sources: [PIB explainer](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf); [YourStory](https://yourstory.com/2025/11/digital-personal-data-protection-dpdp-rules-2025-rollout-over-18-months); [Mondaq](https://www.mondaq.com/india/privacy-protection/1708314/update-indias-digital-personal-data-protection-framework-comes-into-effect)
- **Section 3(c)(ii)** excludes personal data made publicly available by the data principal, or by a person legally obliged to publish it. Commentators note it could cover self-published social media posts — [IAPP](https://iapp.org/news/a/scraping-public-data-in-india-innovation-enabler-or-privacy-threat-); [India Briefing](https://www.india-briefing.com/news/india-dpdp-act-publicly-available-personal-data-46899.html/)
- **Government position:** in parliamentary answers, the government has said organizations scraping or processing publicly available data must still comply with consent and other DPDPA obligations. Critics say this conflicts with the statutory text — [IAPP](https://iapp.org/news/a/scraping-public-data-in-india-innovation-enabler-or-privacy-threat-); [Rajya Sabha answer PQ 267, 7 Feb 2025](https://rsdebate.nic.in/bitstream/123456789/758404/1/PQ_267_07022025_U558_p280_p280.pdf)
- **Commentary on applying the exclusion:**
  - Relying on it requires verifying the data's source, so indiscriminate scraping is not covered — [law.asia](https://law.asia/publicly-available-data-dpdpa/)
  - The Rules do little to clarify 3(c)(ii), and hybrid workflows that mix public and non-public data (e.g., enrichment with emails or phones) are where reliance breaks down — [Law School Policy Review, Jan 2026](https://lawschoolpolicyreview.com/2026/01/13/publicly-available-data-under-the-dpdp-act-the-limits-of-exemptions-in-ai-driven-processing/)
- **AI-specific rules:** the Act has no AI-specific rule — [FPF](https://fpf.org/blog/five-ways-in-which-the-dpdpa-could-shape-the-development-of-ai-in-india/)

### Inferences
- **Where the exclusion may help:** for Indian candidates' self-published LinkedIn profile fields, 3(c)(ii) may help.
- **Where it likely won't:**
  - enriched contact data (personal emails or phones from other sources);
  - data users restricted;
  - inferred or AI-generated scores.

  Those would fall back under the Act, which relies on consent or limited "legitimate uses" (Section 7) and has no general legitimate-interest basis. That makes cold-sourcing Indian candidates' non-public data hard to justify.
- **Rule 6 and retention:** an India-based company acting as a Data Fiduciary from ~May 2027 will need consent notices, security safeguards per Rule 6, breach notification to the Board and individuals, and erasure when the purpose is served. These are background from the Rules and not verified line-by-line here.
- **Extraterritoriality:** the DPDP Act applies to processing outside India only for offering goods or services to people in India. Conversely, GDPR Art. 3(2) catches an Indian company that monitors or profiles EU individuals, so EU candidate data triggers GDPR plus an EU representative (Art. 27).

### Gaps
- I did not fetch the text of the DPDP Rules, so the exact rule numbers for retention schedules, breach timelines (72-hour report to the Board), and Significant Data Fiduciary criteria are unverified.
- I found no Data Protection Board decisions yet.
- I did not check whether any 2026 amendments or FAQs from MeitY clarify 3(c)(ii).

## 6. Practical compliance controls for a startup

### Takeaway
The enforcement record (KASPR, Bisnode, Clearview, DROP penalties, LinkedIn suits) points to a concrete control set:
1. Lawful and documented sourcing: no logged-in or fake-account scraping, and vendor provenance diligence.
2. A documented legitimate interests assessment (LIA) and DPIA.
3. Art. 14 notice at first contact, in the recipient's language.
4. A global suppression and opt-out list wired to DROP and to unsubscribes.
5. Short, purpose-bound retention.
6. Full source disclosure on access requests.
7. Processor or controller role clarity, with DPAs and sub-processor lists.
8. Bias audits and human-in-the-loop for any ranking or screening.

### Cited Findings
- **Respect visibility settings and never collect restricted or hidden fields.** CNIL found that collecting data users had restricted to connections was not supported by legitimate interest — [CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000)
- **Retention must not be open-ended.** A 5-year rolling retention reset on job changes was a breach — [CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000)
- **Art. 14 notices must be intelligible.** An English-only notice to French users was not transparent — [EDPB](https://www.edpb.europa.eu/news/data-scraping-french-supervisory-authority-fined-kaspr-eu240-000_en)
- **Access-request responses must name the specific source,** not "publicly available sources" — [CNIL](https://www.cnil.fr/en/data-scraping-kaspr-fined-eu240000)
- **Individual notice may be required even for public-register data.** A website notice alone was held insufficient, and cost was not accepted as "disproportionate effort" — [Blake Morgan](https://blakemorgan.co.uk/digital-marketing-agency-bisnode-fined-by-the-polish-dpa-for-failing-to-be-transparent-with-data-subjects); [IAPP](https://iapp.org/news/a/polish-court-overturns-dpas-first-gdpr-fine)
- **DROP deletion cadence and penalties** require automated broker-side processing at least every 45 days — [CalPrivacy](https://privacy.ca.gov/drop-for-data-brokers/)
- **Vendor and data-source risk:** LinkedIn's injunctions require scrapers to notify customers and delete data — [LinkedIn](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData); [SecurityAffairs](https://securityaffairs.com/183001/security/linkedin-sues-proapis-for-15k-month-linkedin-data-scraping-scheme.html)
- **Bias testing:** NYC LL144 requires annual independent bias audits for AEDTs — [Nelson Mullins](https://www.nelsonmullins.com/insights/alerts/privacy_and_data_security_alert/all/states-take-aim-at-ai-in-employment-decisions-illinois-s-disclosure-and-anti-discrimination-requirements-enforcement-gaps-under-nyc-s-local-law-144-and-connecticut-s-new-ai-law-privacy). The EU Omnibus expands the legal basis for processing special-category data for bias detection under strict necessity — [Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- **AI notice duties:** Illinois requires notice when AI is used in employment decisions — [Taft](https://www.taftlaw.com/news-events/law-bulletins/new-illinois-law-restricts-use-of-ai-in-employment-practices/)

### Inferences
Suggested control checklist, synthesized from the cases and laws above. These are not sourced as a single standard.

1. **Data sourcing policy**
   - Use only candidate-provided data, official APIs or partner programs, licensed vendors with written provenance warranties and indemnities, or logged-out public web data outside platforms that prohibit it.
   - Ban fake or rented accounts and LinkedIn-scraping browser extensions.
   - Honor robots.txt and rate limits.
   - Stop on a cease-and-desist.
2. **Governance documents**
   - Record of processing (RoPA).
   - LIA for sourcing and outreach.
   - DPIA, since sourcing involves large-scale profiling and AI scoring of candidates.
   - AI Act provider readiness plan targeting 2 Dec 2027.
   - Colorado/Illinois/NYC mapping.
3. **Transparency**
   - Art. 14-compliant notice in the first outreach, in the local language: identity, purposes, legal basis, specific source, retention, rights, and objection link. For records not contacted, notify within one month.
   - Public privacy notice and sub-processor list.
4. **Rights handling**
   - Access requests that disclose the exact source.
   - Erasure and objection that propagate to a permanent hashed suppression list, so data is never re-ingested.
   - California DROP integration (pull at least every 45 days) if broker-registered.
   - CAN-SPAM unsubscribe honored within 10 business days.
5. **Retention**
   - Auto-delete unengaged prospect data after a defined, short period.
   - Purge on objection.
   - Do not reset the retention clock on enrichment updates (the KASPR lesson).
6. **Customer contracting**
   - Clarify roles: you as controller for the sourcing database, and processor for customers' ATS data.
   - Art. 28 DPA, SCCs or DPF for transfers, sub-processor disclosure and change notice.
   - Customer acceptable-use terms: no discriminatory use, human review, LL144 audit cooperation.
7. **AI fairness and oversight**
   - Pre-deployment and periodic adverse-impact testing (four-fifths rule and selection-rate analysis).
   - Exclude protected attributes and proxies such as zip code (an Illinois concern).
   - Human-in-the-loop for any reject or rank decision, plus explanation logs.
   - Make independent bias audits available to NYC customers.
   - No emotion or face analysis.
8. **Outreach channel rules**
   - Email: opt-out based in the US (CAN-SPAM). In the EU, B2B email rules vary by member state under ePrivacy.
   - SMS and calls: avoid cold automated texts or calls without prior express consent (TCPA).

### Gaps
- I did not find an authoritative regulator-endorsed retention period for unengaged candidate data.
- EU ePrivacy national rules for B2B cold email (e.g., France, Germany) were not researched in this session.
- I did not find published DPA guidance specific to "AI recruiting sourcing" platforms (e.g., the ICO's AI-in-recruitment audit outcomes report of Nov 2024 exists but was not retrieved).
