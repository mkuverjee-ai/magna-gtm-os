# Vocabulary File: MagnaVERSE

**Status: draft, waiting for Minal's review**

- **Built:** 2 Dec 2026, following `skills/schwartz-copywriter/SKILL.md` (sections 1, 2, 8, 9).
- **Rules applied:** `company/context.md` (proof list, NEVER rules, offers, "Internal only").
- **Sources read in full, front to back:**

| Id | File | Version / date | Notes |
|---|---|---|---|
| **MV** | MagnaVERSE-Product-Overview-v1.8.pptx (SharePoint) | v1.8, "Product overview · November 2026", 22 slides + 2 slides marked "Magna internal, hide this slide before sharing" (A9, A10) | Slide numbers are the deck's own ("02 / 22"). Unnumbered slides are counted by position: s.1 cover, s.13 closing, s.14 appendix divider |
| **OV** | Magna AI_Overview_261120.pptx (company overview deck) | Nov 2026 (20 Nov), 62 slides | Slide numbers are the numbers printed on each slide (they run one ahead of the text extract in places) |
| **EO** | Magna AI_Executive Overview_A4.pdf | 13 Oct 2026, 8 pages | Read for the MagnaFORGE search; page 5 also defines MagnaVERSE |
| **CTX** | company/context.md | synced 12 Nov, rulings 13 Nov, subjects 2 Dec 2026 | The rules file |

**Marks:** `approved` = on the context.md proof list, or a plain capability Magna can state · `capability only` = true capability, phrase it as one, never as a result or a customer story · `internal, never in outreach` = deal values, customer, partner, vendor or project names, pipeline figures, prices, anything on a NEVER list.

**Editing notes:** quotes are exact or very close; the source's em dashes are replaced with commas or colons, and its spaced-out headings are closed up. Source spelling is kept inside quotes (American "organization", "center"); my own text is British English.

---

## 1. Mechanisms (how it works)

| Id | Line | Source | Mark |
|---|---|---|---|
| V-M01 | "MagnaVERSE Answers All Three Questions With One Command Center That Both Runs and Governs All Your AI" | MV s.5 | capability only |
| V-M02 | "Decides what AI may know: Which data each user, application, and agent can reach" | MV s.5 | capability only |
| V-M03 | "Decides where each request runs: On which machines, with which model and provider" | MV s.5 | capability only |
| V-M04 | "Decides what agents may do: Which tools each agent can use, within the limits you set" | MV s.5 | capability only |
| V-M05 | "Six modules under one control center: every model, document, agent, and GPU governed in one place." | OV s.18 | capability only |
| V-M06 | "Command Center: The policy engine and one console over every module" | MV s.6 | capability only |
| V-M07 | "Five Checkpoints on Every Request, So You Know Who Used What, at What Cost": WHO, WHICH BUDGET, WHICH DATA, WHICH MODEL, WHICH ACTION | MV s.7 | capability only |
| V-M08 | "Knowledge is searched only within the user's permissions" | MV s.7 (checkpoint 3) | capability only |
| V-M09 | "Agents use only the tools you grant" | MV s.7 (checkpoint 5) | capability only |
| V-M10 | "Personal and sensitive data is masked before it reaches a model, and restored in the answer where your policy allows." | MV s.9 | capability only |
| V-M11 | "Requests and answers are checked against your policies, for example to stop attempts to manipulate the AI." | MV s.9 | capability only |
| V-M12 | [confidential: not copied here; see the source slide] | MV s.9 (also s.1, s.13 tagline "secured by TrendAI") | internal, never in outreach (TrendAI is on the NEVER list) |
| V-M13 | [confidential: not copied here; see the source slide] | MV s.9; "Vision One integration" OV s.18 | internal, never in outreach (security vendor product name; see Conflicts) |
| V-M14 | Seven steps before an answer: "Identity · Policy and Budget · Knowledge · Masking and Guardrails In · Routing · Guardrails Out · Answer and Record" | MV s.10, s.15 | capability only |
| V-M15 | "She notices none of this; the organization keeps full control and a complete record." | MV s.10 | capability only |
| V-M16 | "The same functions and the same rules, wherever it runs" | MV s.8 | capability only |
| V-M17 | Six positions: "On Premises · Private Cloud · Sovereign Cloud · AI Factory · Hybrid · Air-Gapped" | MV s.8, s.16; OV s.18 | capability only |
| V-M18 | "What changes when air-gapped: models run locally only; connectors reach systems inside the network; updates arrive on signed media; nothing is sent out." | MV s.16 | capability only |
| V-M19 | [confidential: not copied here; see the source slide] | MV s.15, s.18 | internal, never in outreach as worded (names a company); "one compatible access point" is the safe form |
| V-M20 | "For agents, each tool call is also checked against the tools granted before it runs." | MV s.15 | capability only |
| V-M21 | "Agents Work Only With the Tools You Grant, and Every Step Is Recorded" | MV s.20 | capability only |
| V-M22 | "Built and tested in a test workspace, then published" | MV s.20 | capability only |
| V-M23 | "The record shows each step: which tool, which data, which model, and what it cost." | MV s.20 | capability only |
| V-M24 | "One evidence record: The Ledger reconstructs what every agent did and on what evidence; one signed agent file carries identity, memory, skills, and authority." | OV s.19 | capability only |
| V-M25 | "Sovereign models, any model: Arabic and English sovereign models by default, any frontier or open model behind the same gateway." | OV s.19 | capability only |
| V-M26 | [confidential: not copied here; see the source slide] | MV s.8 | internal, never in outreach (model and vendor names) |
| V-M27 | [confidential: not copied here; see the source slide] | MV s.8 | internal, never in outreach (vendor names). Safe form: "outside model providers used only if your policy permits" (MV s.15) |
| V-M28 | "Arabic and English knowledge, cited answers · MCP and A2A connectors · Agent runtime, and a test workspace for agents" | MV s.15 | capability only |
| V-M29 | "Every GPU and cluster tracked · Work admitted against service levels; cost and energy per request" | MV s.15 | capability only |
| V-M30 | "Inference engines: vLLM; NVIDIA Dynamo with TensorRT-LLM" | MV s.15 | capability only (technical replies only; NVIDIA is the named partner) |
| V-M31 | "IT decides which models and data the AI may use, where each request runs, and what agents are allowed to do." | OV s.61 | capability only |
| V-M32 | "MagnaGALAXY Is Where People Work; MagnaVERSE Governs Everything Underneath" | MV s.17 | capability only (MagnaGALAXY is not one of context.md's six lines; see Conflicts) |
| V-M33 | "AI-Software Vendor: Runs in-country under the customer's governance" | OV s.19 | capability only |
| V-M34 | "Agentic Factory: MagnaVERSE, One factory for every agentic capability" | OV s.15 | capability only |

## 2. Outcomes (the bundle of do's)

| Id | Line | Source | Mark |
|---|---|---|---|
| V-O01 | "Run All Your AI. Govern All of It. In the environment you choose" (the source continues "secured by TrendAI": drop that part) | MV s.1, s.13 | capability only |
| V-O02 | "So You Know Who Used What, at What Cost" | MV s.7 | capability only |
| V-O03 | "Spending and usage limits you set, down to each user" | MV s.7 (checkpoint 2) | capability only |
| V-O04 | "Runs Where Your Data Already Is, With the AI You Already Have" | MV s.8 | capability only |
| V-O05 | "Replaces or consolidates: Separate AI gateways · Model-serving stacks · Knowledge search and RAG tools · Agent builders · GPU and cluster consoles · AI usage and cost trackers · Point AI security tools" | MV s.6 | capability only |
| V-O06 | "Ask Company Knowledge: Answers from policies, contracts, and procedures in Arabic and English, with every source named." (For HR and legal) | MV s.11 | capability only |
| V-O07 | "Agents for Back-Office Work: Agents read business systems through approved connectors and prepare the work, within the tools you grant." (For procurement teams) | MV s.11 | capability only |
| V-O08 | "Govern the AI You Already Run: Chatbots and business applications reach models through one access point, with masking and cost per application." (For IT and digital teams) | MV s.11 | capability only |
| V-O09 | "The AI Workplace for Every Employee: Documents, slides, mail, and company knowledge, with an AI assistant that uses only what MagnaVERSE grants." | MV s.11 | capability only (this is MagnaGALAXY on MagnaVERSE) |
| V-O10 | Example: "A summary of each contract, its end date, and what renewal needs, with the source of every point" | MV s.10 (labelled "Example") | capability only (scenario, never a customer story) |
| V-O11 | "Decide which models, data, and agents each department may use, with every action on record" | OV s.30 | capability only |
| V-O12 | "Requests are never charged: No Magna meter on tokens or calls" | MV s.18; "No meter on tokens or requests" MV s.21 | capability only (commercial term: confirm with Minal before use; never pair with a price) |
| V-O13 | "Governed AI you run yourself · Governed models on your own GPUs · Air-gapped operation · Masking before any model" | MV s.21 | capability only (the same list also says "non-Microsoft": drop that item) |
| V-O14 | Government scenario: "One governed AI workspace for every civil servant · Faster answers to citizen requests in Arabic and English · Every action logged for audit · All data and models run in country" | OV s.33 | capability only (slide says "scope, modules, and targets are set with each customer") |
| V-O15 | Defence scenario: "Faster analysis with every answer traced to its source · Runs fully air-gapped on sovereign hardware · Access follows clearance level automatically · No dependency on a foreign provider" | OV s.34 | capability only |
| V-O16 | Smart cities scenario: "One live view across city operations · Faster incident response with agent-led triage" | OV s.35 | capability only |
| V-O17 | Insurance scenario: "Faster claims decisions with full audit trail · Fraud signals flagged for review · Underwriters see similar past cases instantly" | OV s.42 | capability only |
| V-O18 | Telecom scenario: "Alarms grouped and triaged by agents" | OV s.43 | capability only |
| V-O19 | Manufacturing scenario: "Daily plans drafted by agents in minutes · Plant know-how kept in a shared knowledge base" | OV s.39 | capability only ("in minutes" is a performance claim: avoid the number) |
| V-O20 | Transport scenario: "Daily routes planned by agents · Documents drafted and checked by agents" | OV s.47 | capability only |
| V-O21 | Pharma scenario: "Faster first drafts of regulatory documents · Sensitive data stays in country and governed" | OV s.41 | capability only |
| V-O22 | Construction scenario: "One search across all project documents · Faster tender and bid preparation" | OV s.49 | capability only |

### Outcomes: regulation mapping (MV s.22, "Rule status, November 2026")

All of these sit under the slide's own caveat, which must travel with them: **"Mapped, not certified. The platform's controls support each rule; compliance is assessed for each deployment, and some duties stay with you. Records stay in the environment where you deploy."**

| Id | Rule (as named) | How MagnaVERSE maps to it | Mark |
|---|---|---|---|
| V-O23 | Personal Data Protection Law (PDPL), SDAIA (in force; draft amendments) | "Deploy in the Kingdom; personal data masked before any model; a record of every request" | capability only |
| V-O24 | NCA Essential and Cloud Cybersecurity Controls, ECC-2:2024 and CCC-2:2024 (in force) | "Access control for every user, application, and agent; audit records; on premises, or at a provider registered for your data level" | capability only |
| V-O25 | NCA AI Cybersecurity Guidelines (draft, consultation closed Aug 2026) | "An owner and permitted data for each AI system; guardrails against prompt manipulation; approved models and connectors only" | capability only |
| V-O26 | SDAIA AI Ethics Principles and National AI Risk Management Framework (guidance, 2023 and April 2026) | "Answers name their sources; every request recorded for accountability; masking for privacy" | capability only |
| V-O27 | SDAIA Responsible AI Policy (draft, consultation closed May 2026) | "Human oversight: agents use only the tools you grant, with every step recorded; testing before go-live supports the planned registration and audits" | capability only |
| V-O28 | NDMO data classification (in force) | "Knowledge and models restricted by department and by data level, from Public to Top Secret; accreditation for classified use is per deployment" | capability only |
| V-O29 | SAMA Cyber Security Framework, for banks (in force) | "Runs in the Kingdom, on premises or in a private cloud; records for audit; cloud approvals stay with the bank" | capability only |
| V-O30 | UAE Personal Data Protection Law (Federal Decree-Law 45 of 2021) | "Deploy in the UAE; personal data masked before any model; a record of every request" | capability only |
| V-O31 | Dubai AI Security Policy, DESC (issued 2024) | "Access control and masking protect data; guardrails and records support responsible use" | capability only |

## 3. Proof

| Id | Line | Source | Mark |
|---|---|---|---|
| V-P01 | "80+ pre-built agents" | CTX proof list; OV s.19 | approved |
| V-P02 | "34 industry and functional verticals." | CTX proof list | approved |
| V-P03 | "995+ AI use cases." | CTX proof list | approved (but see Conflicts: OV s.19 says "40 use cases" for MagnaVERSE) |
| V-P04 | "Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA" ("created as a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA", OV s.9) | CTX proof list; OV s.9 | approved (use CTX wording exactly) |
| V-P05 | Nine industry packs: "Government · Defence · Energy · Banking · Insurance · Healthcare · Telecom · Manufacturing · Education" | OV s.19; CTX "What we sell" | approved (plain capability; both sources agree) |
| V-P06 | "Ready today: All six modules (Knowledge & Apps · Models & Inference · AI Infrastructure · AI Operations · AI Trust & Security · AI Engineering) · MagnaGALAXY, the AI workplace" | MV s.12 | capability only |
| V-P07 | "Supported: Knowledge languages Arabic; English · Connectors MCP; A2A · Agent testing in a test workspace, before agents go live · Deployment: On premises, private cloud, sovereign cloud, AI factory, hybrid, air-gapped" | MV s.15 | capability only |
| V-P08 | "All support comes from inside the Kingdom." / "Support comes from a team inside the Kingdom." | MV s.19, s.12 | capability only (Saudi accounts only) |
| V-P09 | "Mission-Critical adds: Security-cleared Saudi staff; assisted upgrades; monthly offline security bundles" | MV s.19 | capability only (Saudi, replies only) |
| V-P10 | [confidential: not copied here; see the source slide] | MV s.12 | internal, never in outreach (TrendAI; and it drops NVIDIA, so it is not the approved JV wording) |
| V-P11 | [confidential: not copied here; see the source slide] | OV s.19 | internal, never in outreach (customer proof, NEVER 3) |
| V-P12 | [confidential: not copied here; see the source slide] | OV s.19 | internal, never in outreach |
| V-P13 | [confidential: not copied here; see the source slide] | MV s.2 | internal, never in outreach (third-party stat that can only be cited with a named company: NEVER 1. Ruling needed) |
| V-P14 | [confidential: not copied here; see the source slide] | MV s.2 | internal, never in outreach (same reason) |
| V-P15 | [confidential: not copied here; see the source slide] | OV s.32 | internal, never in outreach (reads as a specific customer engagement; MagnaGALAXY-led) |
| V-P16 | [confidential: not copied here; see the source slide] | OV s.33 (first of two slides numbered 33) | internal, never in outreach (specific POC, vendor names) |
| V-P17 | [confidential: not copied here; see the source slide] | OV s.12 | internal, never in outreach (deal values and partner names; company-level) |
| V-P18 | [confidential: not copied here; see the source slide] | MV A9, A10 ("Magna internal, hide this slide before sharing") | internal, never in outreach |

## 4. Buyer triggers ("When to propose: what you hear from the customer")

| Id | Line | Source | Mark |
|---|---|---|---|
| V-T01 | "Teams are using AI with no control over which models and data they touch" | OV s.61 | capability only |
| V-T02 | "Staff should get answers only from documents they may see, with the source shown" | OV s.61 | capability only |
| V-T03 | "Agents need clear limits, approvals, and a record of what they did before going live" | OV s.61 | capability only |
| V-T04 | "Data must stay on company machines, with outside AI used only where allowed" | OV s.61 | capability only |
| V-T05 | "AI Has Spread Across Your Organization Faster Than the Rules to Control It" | MV s.2 | capability only |
| V-T06 | "In the Kingdom, the rules are moving too: draft PDPL amendments would require personal data to be stored in the Kingdom, and NCA and SDAIA have AI rules in draft." | MV s.2 | capability only (regulatory context; check status on the send date) |
| V-T07 | "An organization that cannot answer all three is using AI without controlling it." | MV s.3 | capability only |
| V-T08 | Signal: "AI adoption or governance mandate"; buyer: CIO | CTX "What we sell" | approved |
| V-T09 | "Good for: Banks and agencies that keep data in house" (On Premises) · "Organizations that already run a private cloud" · "In-country hosting without running hardware" (Sovereign Cloud) · "National and sector AI programs" (AI Factory) · "Phased moves and mixed estates" (Hybrid) · "Defense, security, and critical infrastructure" (Air-Gapped) | MV s.16 | capability only |
| V-T10 | Operator edition: "Sell AI capacity or AI output: For telecoms, cloud providers, AI factories, and data centers" | MV s.18 | capability only (matches CTX business model 5, white-label MagnaVERSE) |
| V-T11 | Use-case owners: "For every employee" · "For HR and legal" · "For procurement teams" · "For IT and digital teams" | MV s.11 | capability only |
| V-T12 | Industry challenges MagnaVERSE answers: "Data cannot leave the country or a foreign cloud" (OV s.33) · "Systems must run fully disconnected" and "Foreign AI services are not allowed" (OV s.34) · "Strict rules on patient and trial data" (OV s.41) · "Claims files read and checked by hand" (OV s.42) | OV s.33, 34, 41, 42 | capability only |

## 5. First steps

| Id | Line | Source | Mark |
|---|---|---|---|
| V-F01 | "Run all your AI from one command center: Decide which models, data, and agents each department may use, with every action on record" | OV s.30 ("Our Journey Together") | capability only |
| V-F02 | [confidential: not copied here; see the source slide] | OV s.30 | internal, never in outreach ("we start this week" is a delivery promise; CTX: never promise delivery dates) |
| V-F03 | "1 Assessment, Free: A workshop, a review of the AI systems you run today, and a costed plan. We pick the first use case and environment together." | MV s.12 | capability only (see Conflicts: offers) |
| V-F04 | "2 Pilot With One Department, 90 days: Success measures agreed in writing first. No software fee. The setup is paid and carries into production." | MV s.12, s.18 | capability only (see Conflicts: E is "free two-week") |
| V-F05 | "3 Production, Same platform: More departments, use cases, and applications under the same command center and the same rules." | MV s.12 | capability only |
| V-F06 | "Live demo: Your own example request, run end to end" · "In writing: Success measures agreed before the pilot starts" | MV s.12 | capability only |
| V-F07 | "Let's find your first use case." | MV s.12, s.13 | capability only |
| V-F08 | What each pilot measures: "Weekly active users, by department; Time on chosen tasks, before and after" · "Share of answers with the right sources, checked by experts; Time to find an answer, before and after" · "Time per supplier check, before and after; Share of drafts accepted without rework" · "Share of AI calls through the access point; Cost per application, each month" | MV s.11 | capability only |
| V-F09 | Entry point: "Governed agent pilot in one department" | CTX "What we sell" | approved |
| V-F10 | Offer E (exact): "a free two-week governed-agent pilot in one department, every action logged" (agentic AI signals only) | CTX Offers | approved |
| V-F11 | Offer by buyer: "Head of Data and AI or a functional buyer → governed agent pilot (E)"; CIO or CTO → catalogue pilot or AI system sizing (F) | CTX Offers | approved |

## 6. Objections and answers

| Id | Objection (as sources frame it) | Answer in the source | Source | Mark |
|---|---|---|---|---|
| V-X01 | "We already have an AI gateway / governance platform / private AI stack / hyperscaler platform" | "Each Kind of Product Solves Only Part of the Problem ... No single kind of product both runs your AI and governs it." Category gaps: AI gateways "route and check calls; they do not serve models, run company knowledge, or provide an AI workplace"; AI governance platforms "govern AI across many systems; they do not serve models or manage GPUs inside your boundary"; private AI stacks "Built for platform teams; masking before any model and an employee AI workplace are separate products"; hyperscaler AI platforms "Built around one provider's cloud and stack, even on premises" | MV s.4 | capability only (categories, no company names) |
| V-X02 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | MV s.21, s.17 | internal, never in outreach as worded (names Microsoft). Reply-only, reworded without the name, if Minal approves |
| V-X03 | "We need to see it before we commit" | "See It Work Before You Commit: A Live Demo, Then a 90-Day Pilot With Measures in Writing" | MV s.12 | capability only (pilot length: see Conflicts) |
| V-X04 | "Is it certified for PDPL / NCA / SAMA?" | "Mapped, not certified. The platform's controls support each rule; compliance is assessed for each deployment, and some duties stay with you." | MV s.22 | capability only |
| V-X05 | "Who supports us, and where?" | "All support comes from inside the Kingdom." Standard support "Sunday to Thursday, 8 a.m. to 5 p.m., Riyadh time"; Arabic and English | MV s.19 | capability only (response times are contract terms: internal) |
| V-X06 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | MV s.18 | internal, never in outreach (pricing and licensing; hand to Minal) |
| V-X07 | "Who have you done this for?" | Hand the thread to Minal; do not answer | CTX NEVER section | approved (rule) |
| V-X08 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | MV A9, A10 | internal, never in outreach |

## 7. Buyer phrases (the sources' words for the buyer's situation)

| Id | Phrase | Source |
|---|---|---|
| V-B01 | "What is our AI allowed to know?" / "Which company data can it see, and who decided that?" | MV s.3 |
| V-B02 | "Where does each request run?" / "On which machines, and with which provider?" | MV s.3 |
| V-B03 | "What are our agents allowed to do?" / "Which tools and actions can they use, and who set the limits?" | MV s.3 |
| V-B04 | "No one in charge" (over: chat assistant, public AI model, coding tool, team agent, personal API key, cloud AI service, open-source model, browser plugin, department bot, spreadsheet AI, meeting notes AI) | MV s.2 |
| V-B05 | "AI Has Spread Across Your Organization Faster Than the Rules to Control It" | MV s.2 |
| V-B06 | "Agents with little or no governance" | MV s.2 |
| V-B07 | "Teams are using AI with no control over which models and data they touch" | OV s.61 |
| V-B08 | "Data must stay on company machines" | OV s.61 |
| V-B09 | "Organizations are Stuck in the AI Pilot Trap" | OV s.4 |
| V-B10 | "No Business Integration: AI initiatives remain disconnected from core business processes." · "Fragmented Ecosystem: Dozens of incompatible tools and platforms." · "Sovereignty, Security, and Trust in Enterprise AI: The need for data control, compliance, and a trusted, sovereign AI stack." · "Missing or Limited AI Talent" | OV s.5 |
| V-B11 | "Data cannot leave the country or a foreign cloud" · "Slow approvals across many departments" · "Policy and legal documents searched by hand" | OV s.33 |
| V-B12 | "Strict clearance levels on every document" · "Foreign AI services are not allowed" | OV s.34 |
| V-B13 | "Who Used What, at What Cost" | MV s.7 |
| V-B14 | "Using AI without controlling it" | MV s.3 |

---

## Conflicts to resolve (for Minal; nothing chosen)

1. **What MagnaVERSE is called.** CTX: "Agentic enterprise OS". OV s.15: "Agentic Factory: One factory for every agentic capability". OV s.18: "The Agentic Factory Command Center". OV s.61: "The AI Platform". MV v1.8: "The AI Command Center". EO p.5 (Oct): "AI Application: Pre-built and custom AI applications, domain-specific models, and agentic use cases across industries". The MagnaFORGE value proposition (IVP s.4, Sep) calls it "the AI workplace every employee works in", which MV s.17 assigns to MagnaGALAXY.
2. **App count.** CTX: "27 apps". OV s.20: "MagnaGALAXY apps · 50+ apps, 6 suites". OV s.62: "47 apps and workspaces across five categories". In the Nov deck the app library belongs to MagnaGALAXY, not MagnaVERSE.
3. **Use cases.** CTX proof: "995+ AI use cases" (company-wide). OV s.19 for the AI-software layer: "9 industries, 8 functions, 40 use cases, 80+ pre-built agents".
4. **MagnaGALAXY.** OV s.15 lists seven products including MagnaGALAXY; CTX lists six product lines and no MagnaGALAXY. MV s.17/s.18: "MagnaVERSE comes inside MagnaGALAXY". OV s.19 is titled MagnaGALAXY but carries the MagnaVERSE layers and figures, so it is unclear which product the "80+ pre-built agents" and "40 use cases" belong to.
5. **Module names.** OV s.18 / MV s.15: "AI Intelligence", "AI Applications". MV s.6 / s.12: "Models & Inference", "Knowledge & Apps". OV s.19 also shows a different grouping ("Governance and Trust · Intelligence · Action · Experience and Build"). Same six modules, two naming sets.
6. **Pilot offer.** CTX offer E: "a free two-week governed-agent pilot in one department". MV s.12/s.18: "90 days ... No software fee. The setup is paid and carries into production." Free versus paid setup, two weeks versus 90 days.
7. **Assessment offer.** CTX default: "a free AI assessment worth $50K"; CTX offer B: free half-day workshop. MV s.12: "Assessment, Free: A workshop, a review of the AI systems you run today, and a costed plan." Three wordings of the first step.
8. **First step on the journey slide.** OV s.30: "Run all your AI from one command center". CTX entry point: "Governed agent pilot in one department".
9. **Security brand.** MV v1.8 headline and tagline: "secured by TrendAI", "Protection by TrendAI", "Vision One integration". CTX NEVER 2 bans TrendAI. Need a ruling on (a) a TrendAI-free form of the headline and (b) whether "Trend Vision One" (a Trend Micro product) may be named.
10. **Operation modes.** OV s.18 / MV s.8: six deployment positions. OV s.19: "Operation modes: Public · Private · Personal · Air-Gapped". Two different schemes.
11. **Market stats.** MV s.2 uses two third-party figures (47%, 24%). Using them requires naming KPMG / KnowBe4, which NEVER 1 forbids. Ruling needed: never use, or allowed with source?
12. **Company tagline (company-level).** OV s.1: "building the sovereign AI ecosystem". CTX verbatim tagline: "building the enterprise AI economy."

---

## Raw claims draft (claims only: no subjects, no greetings)

Built only from `approved` and `capability only` lines. Not yet checked against a lead's facts or an awareness stage.

1. One command centre decides what your AI may know, where each request runs and what your agents may do. [V-M01, V-M02, V-M03, V-M04]
2. Every request passes five checkpoints before it reaches a model: who is asking, which budget, which data, which model, which action. [V-M07]
3. Your staff get answers only from documents they are allowed to see, with the source named. [V-M08, V-T02, V-O06]
4. Personal and sensitive data is masked before it reaches a model, and restored in the answer only where your policy allows. [V-M10]
5. Agents use only the tools you grant, are tested in a test workspace before they go live, and every step is recorded. [V-M09, V-M21, V-M22]
6. The record shows each step an agent took: which tool, which data, which model and what it cost. [V-M23]
7. You can set spending and usage limits down to each user. [V-O03]
8. It runs where your data already is, in six positions from your own data centre to fully air-gapped, with the same functions and rules in each. [V-O04, V-M16, V-M17]
9. Air-gapped, models run locally only, updates arrive on signed media and nothing is sent out. [V-M18]
10. Arabic and English sovereign models come by default, and outside models are used only if your policy permits. [V-M25, V-M27 safe form]
11. Your HR and legal teams can ask questions of your policies, contracts and procedures in Arabic and English, with every source named. [V-O06]
12. It brings 80+ pre-built agents across nine industry packs. [V-P01, V-P05]
13. Its controls are mapped to the PDPL, NCA and SAMA rules; compliance is assessed for each deployment. [V-O23, V-O24, V-O29, V-X04]
14. You see it run your own example request end to end, then pilot it in one department with success measures agreed in writing first. [V-F06, V-F04 (no pilot length until Conflict 6 is ruled)]
15. For Saudi accounts: support comes from a team inside the Kingdom. [V-P08]

## Suggested mechanism line (for Minal to approve; pick one)

- **Option A:** "One command centre that decides what your AI may know, where each request runs and what your agents may do, with every request on record."
  Traced to: V-M01 to V-M04 (MV s.5), V-B01 to V-B03 (MV s.3), V-O11 (OV s.30 "with every action on record").
- **Option B:** "Five checkpoints on every request: who is asking, which budget, which data, which model, which action."
  Traced to: V-M07 (MV s.7), V-M14 (MV s.10).

Both avoid TrendAI, vendor names and numbers, so they can run unchanged in subjects, first lines, LinkedIn and the deck.
