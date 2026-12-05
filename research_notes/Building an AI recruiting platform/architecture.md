# Technical Architecture of AI Candidate-Sourcing / AI Recruiter Platforms

Research notes, compiled 2026-12-05. Primary sources are preferred. Most commercial vendors (Juicebox, Gem, Findem, SeekOut, hireEZ) publish only marketing-level detail, so the deepest public technical material comes from LinkedIn: its Feb 2026 "Semantic Search at LinkedIn" paper and its Hiring Assistant engineering posts. The reference architecture below leans on those, with vendor claims labeled as such.

## How do platforms turn a JD / natural-language query into structured search (LLM query parsing → filters + boolean + semantic)?

### Takeaway
The dominant pattern has two steps. (1) An LLM turns the request into structured hard filters (title, location, seniority, company, skills) and/or boolean queries. (2) The LLM or ranker then scores the filtered set against free-text criteria and writes per-candidate rationales. Mature systems generate many query variants, run them, and refine them in a closed loop driven by the evaluation stage's results.

### Cited Findings
- Juicebox describes PeopleGPT 2.0 as a "two-step search engine": first, AI selects filters; second, the user asks questions across the entire set of matching profiles (up to hundreds of millions), and PeopleGPT ranks the best matches while writing out a description of their matching criteria. 2.0 claimed a 4x speedup from infrastructure and model upgrades — [Juicebox blog, "Announcing PeopleGPT 2.0"](https://juicebox.ai/blog/announcing-peoplegpt-2-0) (fetched via search snippet; the direct /blog/peoplegpt-2-0 URL returned 404)
- TechCrunch reports that Juicebox's engine uses natural language to analyze professional profiles, personal websites and other public information. It "infers" fit the way a human would rather than matching keywords, which surfaces candidates whose profiles lack the expected keywords — [TechCrunch, Sep 25 2025](https://techcrunch.com/2025/09/25/juicebox-raises-30m-from-sequoia-to-revolutionize-hiring-with-llm-powered-search)
- In LinkedIn Hiring Assistant, the sourcing sub-agent builds a repertoire of strategies, "from classic Boolean queries to LLM-driven query generation based on hiring requirements." It uses historical recruiter search queries as priors, generates *multiple* queries, runs them at scale, stores candidates, and refines the queries based on performance. Paired with evaluation, this forms a closed feedback loop that balances "precision and liquidity" — [LinkedIn Engineering, "How we engineered LinkedIn's Hiring Assistant"](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant)
- LinkedIn's intake sub-agent confirms title, location and seniority, fills gaps using Economic Graph data, and generates qualifications from past hires and industry knowledge. Recruiters review the qualifications before evaluation starts, and each one passes a Responsible-AI safety check — [ByteByteGo summary of LinkedIn posts](https://blog.bytebytego.com/p/how-linkedin-built-an-ai-powered); [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant)
- LinkedIn's semantic search stack has a Query Understanding layer that turns short, ambiguous queries into routing decisions, normalized attributes and query reformulations. These serve as a "shared contract" for downstream retrieval and ranking — [Semantic Search at LinkedIn, arXiv 2602.07309 (Feb 2026)](https://arxiv.org/html/2602.07309v1)
- Gem's AI Sourcing agent converts plain-language criteria into a targeted search, with no boolean strings needed. It can read the job posting from a connected ATS to propose starting criteria, and it supports calibration by example: it takes "ideal candidate" profiles and finds similar ones. 2025 updates added AI-suggested criteria from JDs and warnings about biased or subjective criteria — [Gem blog, AI agent updates](https://app.gem.com/blog/updates-to-gems-ai-agents-ai-rediscovery-ai-talent-insights-and-more); [Gem help: getting started](https://help.gem.com/external/gem-ai-sourcing-getting-started-guide); [Gem: What is an AI sourcing agent](https://www.gem.com/blog/what-is-an-ai-sourcing-agent)
- Gem's criteria guidance: qualifications must be assessable from a LinkedIn-style profile or resume, so avoid soft skills. They must not contradict hard filters, or they "will never be met." Similar criteria should be grouped, because duplicates get over-weighted in the score. Qualifications are inserted into a prompt template that already contains instructions — [Gem help: AI scoring criteria best practices](https://help.gem.com/external/ai-scoring-criteria-best-practices)
- Findem says its architecture "intentionally separates the activities of interpreting intent and queries from the generation of data, which is verifiable and factual." In other words, the LLM interprets the query, but the attributes it searches are precomputed facts — [Findem blog](https://findem.ai/blog/ai-first-talent-transformation)

### Inferences
- A practical query-parsing design has the LLM, using structured output or a JSON schema, emit: `hard_filters` (normalized to taxonomy IDs for title, location, years of experience, company sets), `soft_criteria[]` (each tagged must-have or nice-to-have, used later by the judge), `keyword/boolean` expansions (synonyms, adjacent titles), and a `semantic_query` string for embedding retrieval. The user edits these as "chips" before execution. This matches the UX converged on by Juicebox, Gem and LinkedIn, where criteria are reviewed before evaluation.
- Generate several query variants and track which ones yield high-scoring candidates, as LinkedIn does. This handles the precision-versus-liquidity trade-off: widen the query when too few candidates pass the judge, narrow it when too many do.

### Gaps
- No vendor publishes its actual query-parsing prompt or schema, or which LLM it uses. Third-party claims that Juicebox uses GPT-4 are unverified.
- I found no public technical detail on SeekOut, hireEZ, Moonhub, Pin, Tezi or Alex query parsing.

## Indexing: own profile DB vs. live vendor APIs; hybrid search; entity resolution; taxonomies

### Takeaway
The leaders own a large pre-indexed, multi-source profile graph: Juicebox claims 800M+ profiles from 30+ sources, Findem claims 100k+ sources resolved into a person/company/time graph, and LinkedIn indexes 1.2–1.3B members. Retrieval in these systems pairs hard attribute pre-filters with embedding retrieval. Live scraping of LinkedIn is legally hazardous after LinkedIn's 2025 action against Proxycurl, which pushes builders toward licensed data (e.g., People Data Labs) plus user-authorized account access (e.g., Unipile).

### Cited Findings
- Juicebox: "AI people search across 800M+ profiles from 30+ data sources" (company claim) — [Juicebox llms.txt](https://juicebox.ai/llms.txt)
- LinkedIn People Search retrieval uses an LLM-based bi-encoder (4B-parameter baseline for People Search) trained with contrastive InfoNCE plus a pairwise margin loss. The index holds up to 1.3B documents, served by **GPU-accelerated exhaustive retrieval with attribute pre-filtering**, which bypasses ANN indices entirely. Top-K is 1,000. Embedding dimensionality was reduced for throughput — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- LinkedIn retrieval gains (NDCG@10 0.71 → 0.79; P@10 0.33 → 0.47) came from a chat template, hard-negative mining, and quality-based upsampling. "Retrieval-as-ranking" adds social-proximity and engagement features and replaced several production retrieval paths with a single call — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- VentureBeat, quoting LinkedIn's Erran Berger: people search over "a billion records" is "a different beast." The previous retrieval stack ran on CPUs, and a stated principle is that retrieval should use the same multi-objective optimization as ranking — [VentureBeat](https://venturebeat.com/technology/inside-linkedins-generative-ai-cookbook-how-it-scaled-people-search-to-1-3)
- Findem's "3D data" models career history as three intersecting dimensions: person × company × time. It claims >1 trillion time-ordered data points, turned into >1M attributes (with a "300,000+ proprietary searchable attributes" library called "Findem Magics"). It says it resolves information from 100,000+ sources (GitHub, Stack Overflow, Crunchbase, patents, publications, funding events), joined with ATS/CRM data. A data-labeling engine converts experience into "evidence-backed signals." All figures are company claims and vary across its pages — [Findem 3D data](https://www.findem.ai/platform/3d-data); [Findem FAQ](https://www.findem.ai/faq); [Findem glossary](https://findem.ai/glossary); [Findem blog](https://findem.ai/blog/ai-first-talent-transformation)
- Gem differentiates by combining public profiles with the customer's own ATS, CRM and recruiting history ("AI Rediscovery") — [Gem blog](https://app.gem.com/blog/updates-to-gems-ai-agents-ai-rediscovery-ai-talent-insights-and-more)
- LinkedIn sued Proxycurl (Nubela) in January 2025. Proxycurl shut down in July 2025, describing the shutdown as compliance with a legal settlement. LinkedIn said it had resolved the suit over "unauthorized data scraping, fraud, and trademark misuse." A separate suit against ProAPIs was still pending as of Dec 2025 — [LinkedIn News](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData); [Nubela "Goodbye Proxycurl"](https://nubela.co/blog/goodbye-proxycurl/); [Bloomberg Law](https://news.bloomberglaw.com/ip-law/linkedin-battles-online-scrapers-in-perpetual-struggle-over-data)
- A vendor-side comparison lists People Data Labs as licensed or public-records data with low ToS risk, at roughly ~$1K/month for API access, suited to bulk enrichment. The source has a vendor bias, so verify pricing — [dev.to comparison](https://dev.to/zackrag/linkedin-scraping-is-dead-5-legal-tos-safe-alternatives-that-actually-work-in-2026-3f36)
- Unipile, which accesses LinkedIn through the user's own connected account, markets itself as a Proxycurl replacement — [Unipile](https://www.unipile.com/proxycurl-alternative/)

### Inferences
- For a startup, the realistic options are: (a) license a bulk people dataset (PDL, Coresignal or similar) and index it yourself, or (b) federate live queries to licensed APIs and enrich on demand. Owning the index (option a) is what enables "ask questions across hundreds of millions of profiles," cheap re-ranking and dedup. Federation (option b) is faster to an MVP but is limited by vendor search semantics and per-call costs.
- A reasonable self-built index: OpenSearch/Elasticsearch or Vespa for BM25 plus structured filters (normalized title, seniority, location geo, company IDs, skill IDs, date ranges), and a vector index for profile and experience embeddings, using pgvector at small scale or Qdrant/Vespa/Pinecone at 100M+. Run hybrid retrieval with filter-first, then fuse lexical and vector results (e.g., RRF), keeping a top-K of about 1,000 as LinkedIn does. Vespa or OpenSearch can host both in one engine. These are design suggestions; none of the vendors here disclose their engine choice.
- Entity resolution across sources requires keys such as LinkedIn URL/slug, GitHub handle, email hash, and name + company + tenure fuzzy matching. Findem's person × company × time model is a useful schema: store experiences as time-bounded edges to company entities, so you can derive attributes like "joined at Series A, stayed through IPO."
- Title and skill normalization: map raw strings to a taxonomy, such as O*NET/ESCO or an internal one, using embeddings plus an LLM fallback. Findem's "attributes" and LinkedIn's "normalized attributes" in Query Understanding both indicate this layer is central.

### Gaps
- Juicebox, SeekOut and hireEZ do not publicly disclose their search engine or vector DB choices. I found no engineering blog naming Elasticsearch, Vespa, Qdrant or similar for these companies.
- No primary source covered Coresignal pricing or data provenance in this search pass.
- No public detail on entity-resolution algorithms at any of these vendors.

## Ranking/scoring: LLM-as-judge, rerankers, explainability, calibration, cost control

### Takeaway
State-of-the-art practice is a cascade: cheap retrieval returns ~1,000 candidates, a small distilled ranker or reranker scores the top ~250, and an expensive LLM judge produces criterion-by-criterion evidence and rationales for the shortlist. Frontier-LLM judges are distilled into small in-house models for scale. Score calibration and bias testing are required, because embedding models show strong name-based demographic bias.

### Cited Findings
- **LinkedIn cascade:** The GPU retriever produces candidates, and a 0.6B small language model (SLM) reranks the top 250 in production. The SLM is distilled from multiple teachers: an 8B oracle relevance judge, a larger relevance teacher, and a 1.7B engagement teacher covering dwell, connect, follow and message. It jointly predicts relevance and engagement — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- **LLM judge:** LinkedIn distills a frontier LLM into an in-house 8B decoder-only judge that outputs graded 0–4 relevance with rationales. It reaches linear kappa 0.77 against human precedent, versus 0.81 for the frontier teacher, and runs "tens of millions of evaluations per day." Its SAGE framework combines product policy, human-labeled precedent, LLM surrogate judges and simulation to govern launches — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- **Cost and latency tricks** at a 500 ms budget on a single H100: full text gives 290 items/s (NDCG@10 0.943). Summarized plus pruned text gives 2,200 items/s (0.922). MixLM, which replaces item text with cached embedding tokens, gives 22,000 items/s (0.924), about 76× raw text. Profiles are compressed by a 1.7B RL-trained summarizer, cutting p95 prompts from ~1,500 to ~500 tokens with no measurable quality loss. The model is pruned from 600M to 375M parameters with no quality loss. A PID controller cuts scoring depth from 250 to 130 at peak (48% less GPU), and more than 50% of scoring requests hit cache — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- **Calibration:** LinkedIn uses a multi-head isotonic-style calibration layer with position-conditioned outputs for ranks 1–25 — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- **Hiring Assistant evaluation:** Custom fine-tuned LLMs for "qualification evaluation" search profiles and resumes for evidence of each recruiter-approved qualification and surface that evidence. Speculative decoding in custom serving brings evaluation to "seconds rather than minutes" per candidate. Quality benchmarks across scenarios gate new versions. No accuracy numbers are published — [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant)
- **Gem:** shows match scores plus reasoning per candidate, ranked against editable criteria — [Gem AI sourcing](https://app.gem.com/product/ai-powered-sourcing); [Gem help](https://help.gem.com/external/maximizing-gem-ai-sourcing-leveraging-gem-ai-sourcing-agents-for-top-results)
- **Off-the-shelf reranker pricing:** Cohere Rerank 3.5 costs about $2 per 1,000 searches via Pinecone, Vercel and AWS Marketplace ($0.002 per search unit), and $0.001 per search on OpenRouter. Pinecone notes rerank-3.5 was deprecated July 1 2026 and routes to `cohere-rerank-4-fast` from Aug 1 2026, which returns different scores, so thresholds must be re-tuned — [Pinecone docs](https://docs.pinecone.io/models/cohere-rerank-3.5); [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-nhyphjamrbx36); [OpenRouter](https://openrouter.ai/cohere/rerank-v3.5/pricing); [Cohere pricing doc](https://docs.cohere.com/docs/how-does-cohere-pricing-work)
- **Listwise LLM ranking:** A 2026 arXiv paper (aiXplain) has an LLM rank small candidate subsets ("mini-tournaments") and aggregates the listwise permutations, avoiding O(n²) pairwise comparisons. It is not tied to any recruiting vendor — [arXiv 2603.26710](https://arxiv.org/pdf/2603.26710)
- **Bias risk:** A UW study (Wilson & Caliskan) of Massive Text Embedding models used for resume retrieval tested 120 names. White-associated names were preferred in 85.1% of tests and Black-associated names in 8.6%. Black male names fared worst. Resume length and name frequency also affected the bias measurements — [UW News, Oct 2024](https://www.washington.edu/news/2024-10-31/ai-bias-resume-screening-race-gender); [arXiv 2407.20371](https://arxiv.org/html/2407.20371v1); [Brookings](https://www.brookings.edu/articles/gender-race-and-intersectional-bias-in-ai-resume-screening-via-language-model-retrieval). Later work found that LLM resume-evaluation mitigations reduce gender bias more than racial bias, and that educational-background bias persists — [PMC/PNAS Nexus](https://pmc.ncbi.nlm.nih.gov/articles/PMC11937954/); [arXiv 2503.19182](https://arxiv.org/pdf/2503.19182v1)

### Inferences
- A practical MVP cascade:
  1. Filters plus hybrid retrieval to about 1,000 candidates.
  2. A cross-encoder or hosted reranker (Cohere/Voyage/bge-reranker) against the semantic query to keep about 100–200.
  3. A cheap LLM, given a compressed profile and structured output, scores each must-have criterion as met / partially met / not met / unknown with an evidence quote.
  4. A stronger LLM re-judges only the top about 25–50 and writes the recruiter-facing rationale.

  Aggregate per-criterion verdicts deterministically (must-haves gate the score, nice-to-haves add weight) rather than asking the LLM for a single 1–100 number. Discrete verdicts are easier to calibrate and audit.
- Strip names, photos and other demographic proxies from what the ranker and judge see, and run counterfactual name-swap tests in CI. The UW findings apply directly to embedding-retrieval stages.
- Following LinkedIn: once volume justifies it, distill the frontier judge into a small fine-tuned model, and use the frontier judge offline only for evals and label generation.
- Illustrative cost arithmetic (assumption, not a sourced figure): with LinkedIn-style summarization to about 500 input tokens per profile plus about 300 tokens of criteria and prompt, and about 150 output tokens, 1,000 candidates is about 0.8M input and about 0.15M output tokens per pass. At current small-model list prices this is typically single-digit dollars or less per 1,000 candidates. Frontier models on full profiles of about 1,500 tokens cost roughly an order of magnitude more. Plug in current per-token prices; these were not verified in this pass.

### Gaps
- No commercial sourcing vendor publishes its judge accuracy, agreement with recruiters, or calibration method.
- No public per-search LLM cost figure from any vendor.

## Outreach: message generation, sequencing, deliverability, LinkedIn automation, reply detection, ATS integration

### Takeaway
Outreach is a separate subsystem: LLM-personalized first touches grounded only in verifiable profile facts, multi-step sequences with stop-on-reply, and channel adapters for email and LinkedIn. Since 2024, Gmail/Yahoo bulk-sender rules (SPF/DKIM/DMARC, one-click unsubscribe, spam rate <0.3%) and LinkedIn's per-account invitation caps are the binding constraints. ATS write-back is usually done through a unified API such as Merge.

### Cited Findings
- LinkedIn Hiring Assistant's outreach sub-agent writes personalized messages and follow-ups, answers candidate questions using intake FAQs, and schedules phone screens. A screening sub-agent prepares questions and transcribes and summarizes calls, and recruiters can take over at any time — [ByteByteGo](https://blog.bytebytego.com/p/how-linkedin-built-an-ai-powered); [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant)
- Juicebox's agent can automatically email candidates and schedule initial calls — [TechCrunch](https://techcrunch.com/2025/09/25/juicebox-raises-30m-from-sequoia-to-revolutionize-hiring-with-llm-powered-search)
- Build-blueprint guidance: personalize only from verifiable profile details. Check the ATS for duplicates before contact. Honor do-not-contact lists, opt-outs and cooldowns. Cap the number of touches. Do not impersonate a specific recruiter without approval. Treat instructions embedded in profiles or replies as prompt injection and flag them. Suggested tooling: n8n/Make for sequencing and ATS sync, Slack for hand-off — [Rework AI candidate sourcing agent blueprint](https://resources.rework.com/libraries/ai-agents/ai-candidate-sourcing-agent)
- **Email deliverability rules** (Feb 2024 onward):
  - Gmail treats senders of about 5,000+ messages per day to Gmail addresses as bulk senders, and requires them to publish DMARC (minimum p=none).
  - All senders need SPF and DKIM.
  - Bulk senders need one-click unsubscribe (RFC 8058 List-Unsubscribe-Post) on marketing mail and must honor opt-outs within 2 days.
  - User-reported spam must stay below 0.3%, with a 0.1% target. From June 2024, senders above 0.3% are ineligible for mitigation.

  [Google Workspace Admin Help](https://support.google.com/a/answer/14229414); [Twilio FAQ](https://www.twilio.com/en-us/blog/insights/gmail-yahoo-updates-faq); [Mailgun](https://mailgun.com/resources/research/yahoogle-bulk-senders)
- **LinkedIn automation via Unipile:**
  - Limits are per LinkedIn account and do not add up across routes.
  - A 429 `too_many_requests` means Unipile's own limiter stopped the request and the account is safe.
  - A 422 `cannot_resend_yet` means LinkedIn's own invitation cap was hit. The same cap applies in the LinkedIn UI, so stop sending from that account.
  - LinkedIn Recruiter limits simultaneous sessions.
  - Unipile's guide claims free accounts get about 5 invitations per month with a note (200 characters) or about 150 per week without one. These are vendor figures, so verify them.

  [Unipile developer docs](https://developer.unipile.com/docs/provider-limits-and-restrictions); [Unipile rate-limit guide](https://www.unipile.com/linkedin-api-rate-limits/); [Unipile invitations API](https://developer.unipile.com/v2.0/docs/linkedin-manage-invitations)
- **ATS integration via Merge:**
  - Merge's ATS unified API supports `POST /applications`, which creates a candidate and application in one call (or just the application if the candidate exists), for Greenhouse, Lever and Ashby among others.
  - Greenhouse custom fields are reachable via Field Mapping, Remote Data and Authenticated Passthrough.
  - Lever's model differs: one contact has multiple "opportunities."
  - Some Merge Ashby pages label the integration beta.

  [Merge blog: POST applications](https://merge.dev/blog/post-applications-endpoint); [Merge Greenhouse](https://www.merge.dev/integrations/greenhouse); [Merge Lever](https://merge.dev/integrations/lever); [Merge Ashby](https://www.merge.dev/integrations/ashby); [Merge ATS docs](https://docs.merge.dev/integrations/ats/overview/)
- Juicebox claims 50+ ATS and CRM integrations. A directory listing cites 41 ATS and 21 CRMs, so the counts conflict — [Juicebox llms.txt](https://juicebox.ai/llms.txt)

### Inferences
- Recommended outreach architecture: a sequence state machine stored per (candidate, campaign) with steps, delays, channel and stop conditions. An LLM drafts each message from a fact sheet (specific verified profile facts plus the role pitch) and a style template. A "groundedness" check verifies every claim about the candidate appears in the profile. Email goes out from warmed secondary domains through a sending platform (Instantly, Smartlead, or Gmail/Outlook APIs from recruiters' own mailboxes). LinkedIn goes through Unipile using the recruiter's own account, with conservative per-account pacing.
- Reply detection: ingest replies via Gmail/Graph webhooks or IMAP and Unipile webhooks. Classify intent with a cheap LLM (interested / not now / not interested / OOO / unsubscribe / referral / question). Auto-stop the sequence and route interested replies to a human or a scheduling link. Write every touch and status back to the ATS via Merge so the ATS duplicate check stays accurate.
- Since a recruiting send is 1:1 outreach, keeping per-mailbox volume low (well under the 5,000/day bulk threshold) and spam complaints under 0.1% matters more than raw throughput.

### Gaps
- I found no primary source detailing Instantly or Smartlead internals or warmup efficacy, and none showing which sending infrastructure Juicebox, Gem or others use.
- No public data on reply rates for AI-personalized versus template recruiting outreach.

## Agentic workflows: AI recruiter agents, frameworks, eval methodology

### Takeaway
LinkedIn's Hiring Assistant is the best-documented production recruiting agent. It uses a supervisor plus specialized sub-agents (intake, sourcing, evaluation, outreach, screening, learning, memory) under a plan-and-execute design, runs asynchronously ("source while you sleep"), and gates key decisions with human approval. Evaluation combines policy "rails," human-aligned datasets and LLM judges.

### Cited Findings
- **Pattern:** LinkedIn chose Plan-and-Execute over ReAct. A Planner decomposes the request and an Executor runs tool-using reasoning loops, because single-loop ReAct was unreliable on complex tasks. The team rebuilt the control logic twice, starting from a static workflow with hard-coded branches — [ByteByteGo](https://blog.bytebytego.com/p/how-linkedin-built-an-ai-powered); [ZenML LLMOps DB](https://zenml.io/llmops-database/building-linkedin-s-first-production-agent-hiring-assistant-platform-and-architecture); [Taskade summary of QCon talk](https://www.taskade.com/wiki/ai-agent-examples/linkedin-hiring-assistant-agent-platform)
- **Runtime:**
  - Each recruiter gets a dedicated assistant instance with its own identity and mailbox.
  - Work is message-driven and asynchronous, with push-based pub/sub updates to the UI.
  - A GraphQL API serves "view models," making the UI agent-driven.
  - Centralized prompt management, an LLM inference abstraction, a skill registry, and two-tier observability for non-deterministic agents round out the platform.
  - LinkedIn is incrementally moving from a proprietary skill registry to open protocols (e.g., MCP/A2A).

  [ByteByteGo](https://blog.bytebytego.com/p/how-linkedin-built-an-ai-powered); [InfoQ](https://infoq.com/news/2025/09/linkedin-multi-agent); [LinkedIn GenAI tech stack](https://www.linkedin.com/blog/engineering/generative-ai/the-linkedin-generative-ai-application-tech-stack-extending-to-build-ai-agents)
- **Supervisor** routes all communication, sequences workflows, monitors events (e.g., new applicants) and decides which actions need human approval. The **learning** agent uses explicit feedback and implicit signals (InMails sent, pipeline additions), and learned changes to qualifications apply only after recruiter approval. **Memory** is scoped per recruiter and never used to train models — [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/ai/how-we-engineered-linkedins-hiring-assistant)
- **Quality framework:** "Rails" covers product policy, safety and legal boundaries, with AI judges checking coherence and factual accuracy. "Compass" covers human alignment through annotated datasets and recruiter actions; messaging or pipelining a candidate counts as a strong positive label. Scenario benchmarks gate releases — [ByteByteGo](https://blog.bytebytego.com/p/how-linkedin-built-an-ai-powered)
- **Gem** offers AI sourcing agents plus "AI Rediscovery" over the customer's own ATS/CRM. Findem states that agent output is a recommendation subject to human review — [Gem blog](https://app.gem.com/blog/updates-to-gems-ai-agents-ai-rediscovery-ai-talent-insights-and-more); [Findem FAQ](https://www.findem.ai/faq)
- **Mercor** runs an AI voice interviewer, "Monty," as a fully streaming STT → LLM → TTS pipeline on the open-source Pipecat framework. Each stage mixes commercial APIs and open-source models with automatic failover, median response time is about 700 ms, and the candidate's resume is pre-processed to steer which questions are asked — [Mercor engineering blog, Mar 2026](https://www.mercor.com/blog/monty-engineering-deep-dive/)
- **Open source:** I found no maintained end-to-end open-source repo covering sourcing → LLM ranking → outreach. The closest are luillyfe/sourcing-agent (MIT, Go, GitHub-based developer sourcing using Vertex AI; no outreach) and assorted marketplace or workflow agents — [ecosyste.ms: luillyfe/sourcing-agent](https://awesome.ecosyste.ms/projects/github.com%2Fluillyfe%2Fsourcing-agent); [21st.dev Candidate Sourcer](https://21st.dev/community/agents/serafimcloud/candidate-sourcer)

### Inferences
- For an MVP, a deterministic pipeline (workflow engine such as Temporal or Inngest, or LangGraph with fixed nodes) with LLM steps inside works better than an open-ended ReAct agent. This mirrors LinkedIn moving away from a single loop toward plan-and-execute with explicit approval points: criteria approval, shortlist approval, first-message approval.
- Recommended eval stack:
  - A golden set of (JD, candidate, human verdict per criterion) labeled by recruiters.
  - Judge-vs-human agreement tracked with kappa (LinkedIn's 0.77 is a useful benchmark).
  - NDCG@10 and precision@10 for search.
  - Implicit labels from recruiter actions (shortlisted, messaged, replied).
  - Counterfactual bias tests.
  - Groundedness and hallucination checks on generated outreach.

### Gaps
- No public architecture details for Moonhub (reported acqui-hired by Salesforce in 2025; not verified in this pass), Pin, Tezi, Alex, Paraform, or recruitcha-style tools.
- Which agent frameworks (LangGraph, CrewAI, etc.) commercial recruiting startups use is not publicly documented in the sources found.

## Typical stack, costs per search / per 1,000 candidates, team size, MVP timeline

### Takeaway
Hard public numbers are scarce. The best data point on team size is Juicebox reaching about 2,000 customers with four people and >$10M ARR with roughly a dozen. Infrastructure costs are dominated by data licensing and LLM judging; reranking costs about $1–2 per 1,000 rerank calls. No vendor publishes per-search LLM cost.

### Cited Findings
- **Juicebox:** founded by David Paffenholz and Ishan Gupta (YC S22). PeopleGPT launched late 2023. Four people served about 2,000 customers, after which eight more were hired. More than 2,500 customers including Cognition, Ramp and Perplexity, >$10M ARR, no sales team, and $36M raised in total, including a $30M Sequoia-led Series A in Sep 2025 — [TechCrunch](https://techcrunch.com/2025/09/25/juicebox-raises-30m-from-sequoia-to-revolutionize-hiring-with-llm-powered-search)
- The Juicebox founders spent about two years after YC refining the product before PeopleGPT took off. This is a timeline signal: the search-quality iteration was long even though the first build was fast — [TechCrunch](https://techcrunch.com/2025/09/25/juicebox-raises-30m-from-sequoia-to-revolutionize-hiring-with-llm-powered-search)
- **Reranking:** about $2 per 1,000 searches for Cohere Rerank 3.5 on most marketplaces — [Pinecone](https://docs.pinecone.io/models/cohere-rerank-3.5)
- **Data:** People Data Labs at roughly ~$1K/month (vendor-side comparison, unverified) — [dev.to](https://dev.to/zackrag/linkedin-scraping-is-dead-5-legal-tos-safe-alternatives-that-actually-work-in-2026-3f36)
- **LinkedIn's in-house economics:** a 0.6B ranker at about 22,000 items/s/GPU (H100), scoring depth cut 48% at peak, more than 50% cache hits. This shows that at scale, a distilled SLM rather than frontier-API calls is what makes per-candidate scoring cheap — [arXiv 2602.07309](https://arxiv.org/html/2602.07309v1)
- The Rework blueprint names Relevance AI or LangChain for matching, n8n or Make for sequencing and ATS sync, and Slack for alerts, but gives no costs or timelines — [Rework](https://resources.rework.com/libraries/ai-agents/ai-candidate-sourcing-agent)

### Inferences
- **Suggested MVP stack** (synthesis, not sourced as any vendor's actual stack):
  - Next.js/TypeScript front end; Python/FastAPI services.
  - Postgres with pgvector for up to tens of millions of profiles, or OpenSearch/Vespa/Qdrant beyond that.
  - A licensed people-data provider plus on-demand enrichment for emails and phones.
  - An LLM gateway with structured outputs for query parsing and judging (small model for the first pass, frontier model for the top-k).
  - A hosted reranker.
  - Temporal or Inngest for long-running sourcing and sequence jobs.
  - Unipile for LinkedIn, and Gmail/Outlook APIs or Instantly/Smartlead for email.
  - Merge for ATS write-back.
  - Langfuse/Braintrust-style tracing and evals.
- **Rough per-1,000-candidate variable cost** (illustrative, assumption-driven):
  - Retrieval: negligible.
  - Reranking: about $0.002 per call regardless of candidates per call (up to the per-call doc limit).
  - Cheap-LLM criterion judging on compressed profiles: low single-digit dollars.
  - Frontier judging of the top 50: a few dollars.
  - Contact enrichment: often the largest line item, since it is priced per record by data vendors.

  Validate against current price sheets.
- **Team and timeline** (inference from the Juicebox data point): a 2–4 engineer team can ship a usable NL-search plus LLM-ranking plus email-outreach MVP on licensed data in about 2–4 months. Reaching Juicebox/LinkedIn-level ranking quality takes much longer, about 1–2 years of iteration, and depends on accumulating recruiter feedback labels.

### Gaps
- No primary source gives per-search or per-1,000-candidate LLM costs for any commercial sourcing platform.
- No sourced MVP timelines or team-size benchmarks beyond Juicebox's.
- SeekOut, hireEZ and Findem engineering blogs or talks with stack details were not found in this pass. Findem's material is marketing-level.
