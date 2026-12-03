# Buyer language: what buyers say, in their words

**Status: draft, waiting for Minal's review**

- **Built:** 2 Dec 2026 by the buyer-language miner, following `skills/schwartz-copywriter/SKILL.md`
  sections 6 ("their words") and 9 ("listen on three layers": the person, their industry and region,
  the wider market).
- **Rules applied:** `company/context.md` (no prospect names, no customer or partner names, no deal
  values). Every attribution is role + industry + country only. Phrases that could identify a
  person or organisation are paraphrased and marked *(paraphrase)*.
- **How to read the evidence:** buyer-written text is thin. Most of what we hold is either Magna's
  own words or a seller's note about what the buyer said. Each item is tagged:
  - **[B] buyer's own words** (email or LinkedIn reply, website form, booking note)
  - **[S] seller's note of what the buyer said or asked** (Salesforce opportunity text, lead form, pipeline review). Second-hand: treat the wording as close, not verbatim.
  - **[R] regulator or policy text** (quoted from the rule or from law-firm commentary, as marked)
  - **[D] customer requirement document** (round 2): the buyer's RFP, RFQ, tender, written answers to
    clarification questions, or a requirement the buyer stated in writing. Their words, but written
    by a procurement or technical team, not by the person we would email. Where we only hold Magna's
    summary of the document, it is marked "[D] via summary".
- **Frequency:** "n=" counts separate people or opportunities that carry the idea, not mentions.
- **Small sample warning:** round 1 had about 30 pieces of buyer-written text, many from LEAP 2026
  event leads and inbound partners. Round 2 adds 2 recorded calls with one buyer (KSA), about 12
  customer requirement documents and about 10 seller notes of meetings, all from large institutions
  in a formal buying process. Round 2 is richer but skewed to infrastructure and government tenders:
  read it as the voice of the **evaluator and the IT owner**, not of the executive a cold email reaches.
- **Round 2 items** are numbered on from round 1 (D21 onwards, P12 onwards, and so on) and sit in the
  same sections, under a "Round 2" sub-heading.

---

## 1. Sources read

| Source | What was read | Rows | Usable buyer voice | Date range |
|---|---|---|---|---|
| n8n `salesdrive_meeting_recaps` (vZTKKTliNuJcGXoZ) | summary_md, discussion_md, action_items_md | 34 | 0 direct. Only 7 rows have recap text, all internal (pipeline reviews, platform reviews, one partner demo). The 27 rows for discovery calls and prospect meetings have empty summaries. Pipeline reviews give second-hand buyer reasons [S] | 30 Aug to 1 Dec 2026 (text only 24 Nov to 1 Dec) |
| n8n `outbound_replies` (0RTMPiuu2UWxBslC) | their_message, intent | 28 | 16 human replies after removing 2 internal tests, 1 test booking, 5 out-of-office, 1 bounce, 1 duplicate, 2 booking records. Of the 16, 4 are vendors or partners pitching back | 26 Oct to 1 Dec 2026 |
| n8n `reply_inbox` (lqWeKY6dqli4ZzDW) | summary | 14 | 0 new (summaries of the same replies) | 26 Nov to 1 Dec 2026 |
| n8n `website_forms` (uN1lbhMP8k5AwYVN) | message, job_title, form_name, incl. 41 history rows | 64 | 13 prospect enquiries. The rest: 21 tests or rejected calls, 18 partner, vendor or media pitches, 3 job seekers, 2 spam or supplier, plus duplicates | history Jun to Sep 2026, live 27 to 29 Nov 2026 |
| n8n `bookings` (gXYRglQgkdz4IOca) | invitee_notes | 9 | 0 buyer (3 notes, all partner discussions; 1 test) | 30 Aug to 24 Nov 2026 |
| n8n `lead_submissions` (plvyBETLGDbjQgCl) | need, buying_process | 2 | 0 (both test rows) | 27 Nov 2026 |
| n8n `Replies` (XidS1RnsrPSQlsQa) | reply_text | 0 | 0 (empty) | n/a |
| n8n `outbound_leads` (ZCOnMj2A8qpobcJw) | title, industry, country only, to attribute the repliers | 18 matched | lookup only | n/a |
| Salesforce Production, `Opportunity` | Description, NextStep, PresalesNotes__c, Loss_Reason__c, OtherLossReason__c, StageName, Country__c, ProductOfInterest__c, Account.Industry. **Amount and every currency or discount field skipped** | 168 (all modified in the last 365 days) | about 40 opportunities carry a buyer requirement, objection or reason [S] | records created 18 Nov to 2 Dec 2026 (migration); activity logs inside them run Jun to Dec 2026 |
| Salesforce Production, `Task` / `Event` | Subject, Description | 1 / 0 | 0 (the one Task is Salesforce's sample-data setup note) | last 12 months |
| Web, regulator and policy texts | see section 8 for every URL | 11 pages, 1 PDF | [R] | Sep 2024 to Nov 2026 |

**Read but not used as buyer voice:** n8n `signals` (937 rows, 100 sampled). It holds our own research
notes about accounts, so it is Magna's language, not the buyer's.

### Round 2: Sales BD folder (2 Dec 2026)

Source: SharePoint, Magna AI site, `Shared Documents/General/03_Sales_BD/`, read-only. Country folders
used: `01_KSA/`, `02_UAE/`, `03_Oman/`, `04_Pakistan/`, `05_Malaysia/`, `06_Nigeria/`, `10_Qatar/`,
`17_Ethiopia/`, `18_Egypt/`, plus `00_Opportunities Status/`. Account sub-folders are not named here
(they carry customer names); each country folder holds one sub-folder per account with meetings,
RFP, proposal and feedback folders under it. Found through folder listing and folder-scoped search
("minutes", "MoM", "transcript", "meeting notes", "requirements", "clarification", "feedback", "RFQ").

| Type | Read in full or in the buyer's sections | Countries and sectors | Dates |
|---|---|---|---|
| Call transcripts | 2 (a discovery call with a POC scoping discussion, and a follow-up call on the quote) | KSA, investment management (IT and operations leads) | Mar 2026 |
| Meeting notes, minutes, recaps | 3 (a tender pre-bid conference; two meetings with a data-centre operator) | Pakistan government; Malaysia data centres | Apr to Aug 2026 |
| Customer RFPs, RFQs, tenders | 7 (national AI infrastructure tender; agentic AI programme RFP; on-premises GPU RFQ; GPU server RFP; on-premises compute requirement for a voice-AI bid; private cloud and GPU-as-a-service RFQ; AI factory RFP read through the compliance matrix) | Pakistan government; UAE government fund; Qatar audit body; Oman judiciary; KSA bank (via partner); KSA government-linked entity (via telecom partner); Egypt bank | Jul to Dec 2026 |
| Customer answers to clarification questions | 3 (tender answers on software, IP and sovereignty; data-centre build answers; ministry's commercial questions) | Pakistan government; KSA government-linked entity; Qatar education ministry | Sep to Nov 2026 |
| Our clarification questions that restate the RFP | 1 (117 questions on an agentic AI tender) | Oman municipality | Oct 2026 |
| Customer feedback on contract or scope | 2 (finance team's amendments to a work order; a prime contractor's work order setting the end client's rules) | KSA IT services prime, KSA government SME body | Sep to Oct 2026 |
| Proposals and decks, skimmed for the customer's stated need | 5 (RFI response restating a ministry's "design anchors"; defence proposal restating the requirement table and questions from the customer's introductory meeting; health regulator proposal; telecom follow-up deck; bank use-case playbook) | Qatar, KSA, Nigeria | Jul to Nov 2026 |
| Pipeline workbook | 1 (June snapshot; values only, skipped as buyer voice) | all | Jun 2026 |
| Opened, no text | 2 (see below) | Egypt, Oman | Oct to Dec 2026 |

**Total: 26 documents opened, 20 used as buyer evidence.** Skipped or unreadable: an Egypt bank RFP
(image-only PDF, no text; its requirements were read through our compliance matrix instead); an Oman
telecom use-case scope of work (encrypted sensitivity label, refused); Ethiopia folder (power-purchase
and company registration papers, no buyer voice); Nigeria folder (only Magna-written memos and decks);
`05_Client_Projects/` interview minutes with an insurer's departments (outside Sales BD and about
operations, not about buying AI: a good source for a later round); all commercial quotations, pricing
sheets, BOQs and work-order financials (prices and contract terms, out of bounds); partner MoUs and
NDAs; duplicate and archive versions.

### Round 2: Teams "General" channel

Magna AI team, General channel, read-only, 2 Sep to 2 Dec 2026: **15 top-level items, 0 usable.** Every
item in the window is a system event (meeting or file activity) with no message text; no replies.
The channel holds no debriefs. The team's private "Magna Opportunities" channel may hold them; it
was not read (out of the agreed scope).

### Round 3: Magna Opportunities channel (3 Dec 2026)

Magna AI team, private "Magna Opportunities" channel, read-only, approved by Minal on 3 Dec 2026.
Window asked for: about 6 months (Jun to Dec 2026). **1 top-level item, 0 replies, 0 used.** The one
item is a system event dated 28 Oct 2026 (most likely the channel's creation) with no sender and no
message text. The channel holds no debriefs, RFP news, feedback or lost-deal reasons yet, so round 3
adds **no new items** to any section and changes no counts or "Use in copy" rows.

---

## 2. Desires (what they want, in their words)

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| D1 | "build a secure Local AI platform within our healthcare organization to maintain full control and privacy of our data" | Application support, healthcare, KSA | [B] website form, Jun to Sep 2026 | 1 verbatim; same idea [S] n=4 (D2, D3, D9, D12) |
| D2 | "Saudi hosting and role-based access mandatory" | Government entity, KSA (via partner) | [S] lead form, 9 Nov 2026 | 1 |
| D3 | "production-grade, scalable on-premises AI Factory ... for current and future AI workloads" | Government entity, Qatar | [S] lead form, 8 Nov 2026 (RFQ running) | 1 |
| D4 | "the specific services or solutions ... that would be most beneficial for [our] AI roadmap" | CTO, private tech, KSA | [B] LinkedIn reply, 9 Nov 2026 | 1 |
| D5 | "see how the platform works in unifying all the AI Pilots" and "manage performance KPI's" | Partner, consulting firm, country not given | [B] website form (early access), Jun to Sep 2026 | 1 |
| D6 | Wants to see or try the product: "Have a full exploration of the system", "Try it", "Main functionalities", "Features of the OS", "What it is", "Exploring" | Data analyst (food retail, KSA); researcher (government research, KSA); systems architect (food retail, KSA); CTO (software, country not given); solution architect (facilities, KSA); GM (government technology, KSA) | [B] website form (early access), Jun to Sep 2026 | 9 |
| D7 | "piloted AI use cases with clear business value" ... "to pick which to deep-dive" *(near verbatim)* | Government health body, KSA | [S] lead form, 9 Nov 2026 | 1; "use cases" as the way in appears in 35 opportunity notes |
| D8 | "Cybersecurity Product Use cases" | AI product manager, technology integrator, KSA | [B] website form, Jun to Sep 2026 | 1; security use cases also [S] n=3 (agentic SIEM, AI security governance, cybersecurity use cases) |
| D9 | "one platform linking strategy, KPIs, projects, risks and compliance, with a bilingual AI assistant" | Government entity, KSA | [S] lead form, 9 Nov 2026 | 1 |
| D10 | an MVP that works; now "wants enterprise production readiness" *(paraphrase)* | Research body, Qatar | [S] lead form, 22 Nov 2026 | 1 |
| D11 | "Formal RFQ for a single-node rackmount AI server" | AI automation specialist, private healthcare, KSA | [B] website form, 1 Sep 2026 | 1; GPU server tenders [S] n=3 more (government Oman, bank via partner KSA, health body KSA) |
| D12 | "Standalone, secure, centrally managed" platform for about 5,000 users | Government entity, Qatar | [S] lead form, 26 Oct 2026 | 1 |
| D13 | a quick, hands-on trial: "client requested 1 week POC" *(seller's words)* | Government entity, KSA | [S] opportunity note, 14 Jul 2026 (lost when access could not be given) | 1; demos and POCs asked for in 12 opportunities |
| D14 | "AI Ops gap between dev and ops; call-centre AI agents" | Government health body, KSA | [S] lead form, 14 Oct 2026 | 1; call-centre AI also n=1 more (bank via partner, KSA, "on-premises AI call centre") |
| D15 | "GPU infrastructure and hosted GPU capacity" | Government research centre, Jordan | [S] lead form, 19 Oct 2026 | 1 |
| D16 | "AI optimisation of procurement, quotation process and vendor management" | Private company via partner, KSA | [S] lead submission, 24 Nov 2026 | 1 |
| D17 | "HR cloud migration, incremental AI/automation on [their ERP], longer-term data foundation" | Private company, KSA | [S] lead form, 9 Nov 2026 | 1 |
| D18 | "CEO presentation" | Doctor, government health, KSA | [B] website form, Jun to Sep 2026 | 1 |
| D19 | "employee-focused AI use cases" *(paraphrase of a pipeline review)* | Government investment body, KSA | [S] pipeline review, 24 Nov 2026 | 1 |
| D20 | "a note-taker tool" (meeting transcription) | Government entity, KSA | [S] opportunity note, 24 Nov 2026 | 2 (also D10: transcription, translation, summarisation, action items) |

**Pattern:** buyers name a **thing they can see and run** (a local platform, a server, a demo, a
one-week POC, use cases with business value) far more than an idea (sovereignty, transformation).
When control of data comes up, they say **"full control and privacy of our data"**, **"Saudi
hosting"**, **"on-premises"**, **"local"**, never "sovereign".

### Round 2

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| D21 | "We are seeking to automate those things" ... "it needs to run flawlessly during this period of time" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| D22 | "I don't need the RP[A]... I need the agent" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| D23 | "have it on premise unlimited ... it is worth to invest in infrastructure as well" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1; on-premises asked by 9 buyers in round 2 (see R1) |
| D24 | "we want to make a success story on first of this, then move forward" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1; same "start small" idea in D33, D36 |
| D25 | "we need something to kickstart, have the flavor" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| D26 | "no monolithic rip-and-replace", "a modular layer, not a monolith", "rather than creating a new silo" | Education ministry, Qatar | [S] our RFI response restating the ministry's design anchors, Jul 2026 | 1 |
| D27 | shifting from "ease of doing business" to "speed of doing business" | Government enterprise fund, UAE | [D] RFP, Jul 2026 | 1 |
| D28 | "one investment funds three surfaces" (one shared AI backbone for several assistants) | Government enterprise fund, UAE | [D] RFP, Jul 2026 | 1 |
| D29 | "production-grade, scalable, secure, and highly available On-Premises AI Factory" | Audit body, Qatar | [D] RFQ, Sep 2026 | 1 (probably the same buyer as round-1 D3; not counted twice) |
| D30 | "affordable inference", "compute as a service", a national model in the local language | National technology fund, government, Pakistan | [S] our notes of the pre-bid conference, Aug 2026 | 1 |
| D31 | a self-service experience "comparable to managed public-cloud ML services"; asked if they want that: "Yes. Self-service portal with RBAC/multi-tenancy" | Government-linked entity, KSA (via telecom partner) | [D] RFQ and written answers, Oct 2026 | 1 |
| D32 | "This is a build, not co-location and not adoption of an existing AI cloud product" | Government-linked entity, KSA | [D] written answers, Oct 2026 | 1 |
| D33 | "think big, start small" (the RFP's own heading for the growth roadmap) | Bank, Egypt | [D] via our compliance matrix, Dec 2026 | 1 |
| D34 | AI must "run on [our] own premises so that judicial data remains under [our] control" | Judiciary, Oman | [D] RFP, Oct 2026 | 1 |
| D35 | "a partnership, not a vendor engagement" | Data-centre operator, Malaysia | [S] meeting recap, Apr 2026 | 1 |
| D36 | "One GPU server for a test / discovery phase", growing "subject to internal governance approval" | Defence entity via partner, KSA | [S] requirement table from the introductory meeting, Oct 2026 | 1 |
| D37 | capture what retiring experts know; the ministry frames knowledge management as "a behavioural transformation" | Education ministry, Qatar | [S] RFI response, Jul 2026 | 1 |

**Round 2 pattern:** the buyer who talks (the investment-firm IT lead) wants **a working agent on one
painful process, on his own hardware, with a number he can defend, then more processes**. The buyers
who write tenders want **a complete thing that works end to end** ("a complete, commissioned
platform, not a collection of parts" [D] KSA) and that they **own and can hand to someone else
later**. Neither asks for "transformation".

---

## 3. Pains and problems

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| P1 | Price too high: "Feedback we have is that our price is way higher" after the buyer "collected several quotes from different partners" | Government transport body, KSA | [S] opportunity note, 8 Nov 2026 | 5 (also "found the original price too high", health body KSA, 24 Nov; available budget well below the updated price, real-estate developer KSA, 24 Nov; Loss Reason "Price / Budget" on 3 lost deals) |
| P2 | Budget cycle sets the timing: "wants the RFP issued in December because of budget restrictions" | Government entity, KSA | [S] opportunity note, 24 Nov 2026 | 5 (also "Waiting on sovereign budget in mid-December", ministry, Morocco; "government budgets expected in mid-December", international leads; "reserve budget for Q1 2027", transport body KSA; change-request funds that must be signed this year, KSA) |
| P3 | Projects paused: "On hold" | Government, healthcare, utilities, manufacturing; KSA, UAE, Oman, Pakistan | [S] Salesforce Other Loss Reason | 10 lost deals; "on hold" appears in 32 opportunity notes. Reasons given: "current situation in country", "geopolitic situation", "projects are on hold until next year" |
| P4 | People change: "its CIO left"; "leadership changes needed to settle before any commitment"; "Restructure"; "New Person" | Bank KSA; IT services firm; government KSA | [S] pipeline reviews and notes, Oct to Dec 2026 | 5 |
| P5 | Buyer not ready: "Client unreadiness" | Government regulator, KSA | [S] opportunity note, 8 Nov 2026 | 2 (also "Client lacks app source code (offshore dev unresponsive)", finance, KSA) |
| P6 | Too many vendors writing: "pardon for the delay in response given the numerous messages we receive" | Head of AI forward deployed engineering, telecom, Philippines | [B] email reply, 1 Dec 2026 | 2 ("sorry for the late reply", founder and group CEO, fintech, Thailand, 27 Nov) |
| P7 | Security sign-off is a gate: "awaiting cybersecurity feedback after commercial discussions" | Hospital, KSA | [S] pipeline review, 24 Nov 2026 | 2 (also "Waiting on cybersecurity feedback", same deal in Salesforce) |
| P8 | Security posture first, AI second: "security and infrastructure, not AI. Top priority is Network Detection & Response" | Hospital, KSA | [S] lead form, 9 Nov 2026 | 1 |
| P9 | Quiet buyers: "client not responsive", "very quiet" | Government, utilities, healthcare, bank; KSA | [S] opportunity notes | 11 notes |
| P10 | Vendor shopping: "client used us for pricing then went with" another supplier *(paraphrase)* | Technology buyer, KSA | [S] opportunity note, 14 Jul 2026 | 1 |
| P11 | Relationships first in the Gulf: "GCC sales still depend on trust and relationships" | Magna leadership describing Gulf buyers | [S] internal meeting recap, 30 Nov 2026 | 1 (Magna's view of the buyer, not a buyer quote) |

### Round 2

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| P12 | Key-person risk: if a good employee "changes his job ... or he gets sick or go on leave, the business should not be prone [to] risk" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P13 | A hard daily deadline: "the market closes ... and we are under pressure to get everything done within an hour" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P14 | Fear of leaks: "everybody has a mindset like data will leak" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1; the same fear drives R1 and R16 |
| P15 | No budget: "the AI, as from my knowledge, is not budgeted"; "we are not a revenue-generating department" | IT lead, investment management, KSA | [B] call transcripts, Mar 2026 | 1; adds to round-1 P2 (n=6 now) |
| P16 | Blame when AI breaks: "A new pop-up came in, and the whole AI stopped. They say, What is this stupid AI?" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P17 | Token costs nobody planned: "they have no idea about the tokens" ... "after one file it will slow down" | IT lead, investment management, KSA (about colleagues trialling a public chatbot) | [B] call transcript, Mar 2026 | 1 |
| P18 | Cloud as rent: "why shall I own a car rather than rental? ... they can change the rental agreement anytime" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P19 | Cloud does not reach their systems: "I cannot link it with my system if it is on cloud" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P20 | The business wants everything at once: like children "taken to a toy store or candy store" *(near verbatim)* | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| P21 | Hardware prices move during long evaluations: "highly volatile market" | IT lead, investment management, KSA; bidders at a tender, Pakistan | [B] call, Mar 2026; [S] pre-bid notes, Aug 2026 | 2 |
| P22 | Export controls on GPUs: long licence scrutiny where a government end user is named; a defence buyer asked whether US surveillance, reporting or audit duties come with the hardware *(paraphrase)* | Government, Pakistan; defence via partner, KSA | [S] pre-bid notes, Aug 2026; [S] proposal restating customer questions, Oct 2026 | 2 (export compliance is a bidder duty in 5 documents, see R9) |
| P23 | Data centres "struggle to secure funding without committed offtakers"; utilisation ramps slowly; regulators claw back unused power *(paraphrase)* | Data-centre operator, Malaysia | [S] meeting summary, Jun 2026 | 1 |
| P24 | People do not scale: a "static, human-staffed, 7am-to-5pm channel cannot absorb" the service promise; "expert human resources cannot grow in proportion to cohort sizes" | Government enterprise fund, UAE | [D] RFP, Jul 2026 | 1 |
| P25 | Knowledge walks out: expertise "lives with veteran educators, some of whom will retire" | Education ministry, Qatar | [S] RFI response, Jul 2026 | 1; same idea as P12 (n=2) |

---

## 4. Objections and hesitations

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| O1 | "Not now" | Cloud architect, private tech, Qatar | [B] email reply to the "Last note from me" close, 16 Nov 2026 | 1 (the proven close asks for exactly these words, so it works as an exit) |
| O2 | "We're not looking to move forward with this at the moment" / "We aren't in a position to take these on at the moment" | Founder and CEO, services, Pakistan; Chief business development officer, AI vendor, UAE | [B] LinkedIn and email replies, 2 and 14 Nov 2026 | 2, both opened with "thank you ... for the kind offer of the AI assessment", then pitched their own services back |
| O3 | "may be better suited to identify whether there is an opportunity now or in the future" | Head of AI forward deployed engineering, telecom, Philippines | [B] email reply, 1 Dec 2026 | 1 (a referral: they passed it to their AI labs and AI architecture leads) |
| O4 | "Sure, let me check and get back on it" | Business development lead, private tech, Pakistan | [B] LinkedIn reply, 20 Nov 2026 | 1 (then booked a call) |
| O5 | Wants the specifics before a call: "Before booking the call, could you share a bit more ..." | CTO, private tech, KSA | [B] LinkedIn reply, 9 Nov 2026 | 2 (also "Beforehand, can you guys share any common venture possibility you have in mind?", CBO, Pakistan, 5 Nov) |
| O6 | Formal process first: "RFP needed", "rfp 2027", "activity resembled an RFI", "Did not proceed to bidding" | Finance KSA; hospital KSA; audit body Qatar; healthcare KSA | [S] notes and pipeline review | RFP in 28 notes |
| O7 | No real need yet: "No current need"; "resources not needed anymore"; "Introduction only - no opportunity" | Bank KSA; utility KSA; technology and government KSA | [S] notes and loss reasons | 5 |
| O8 | "thanks. we are volunteering community" | Partnership manager, non-profit, KSA | [B] LinkedIn reply, 13 Nov 2026 | 1 (not a fit) |

### Round 2

| # | Phrase (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| O9 | The task is too simple for AI: "It's a joke, like I can ask someone to do it in dotnet" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 (he still wanted the agent, for what comes next) |
| O10 | Fear of the price after the POC: "We cannot do the POC and after ... the number come, it's a wow surprise" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| O11 | Over-promising: pushed back on prediction the use case did not need ("in these three cases, none of them deals with the predictive analytics") | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| O12 | Governance gates: "our cybersecurity says, no"; "There's a parental governance, corporate governance, then cybersecurity governance" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1; adds to round-1 P7 (n=3) |
| O13 | No favourites: the tender is "not pointing toward" any supplier; compliance by "manufacturer data sheets, not brand names"; architecture "technology-neutral with respect to cloud provider, foundation model"; "shall not be restricted to a specific LLM" | Government, Pakistan; government fund, UAE; audit body, Qatar | [S] pre-bid notes, Aug 2026; [D] RFP, Jul 2026; [D] RFQ, Sep 2026 | 3 |
| O14 | Lock-in is the red line: "no technology or vendor lock-in"; "only foreign-controlled remote disablement is prohibited"; "the Vendor shall not design any component that prevents component substitution" | Government, Pakistan; government fund, UAE | [D] written answers, Oct 2026; [D] RFP, Jul 2026 | 2 (+3 more ask for portability, see R3) |
| O15 | Prove it with references: a claim "without documentary evidence scores zero"; every reference needs a client contact who can be telephoned *(paraphrase)*; "at least three (3) reference engagements of comparable scale" | Government, Pakistan; government fund, UAE; judiciary, Oman | [D] via summary, Aug 2026; [D] RFP, Jul 2026; [D] RFP, Oct 2026 | 3 |
| O16 | Accountability, not effort: "best-efforts assurances do not qualify"; "No Responsibility Gap": a supplier may not treat its own component working "as completion of its responsibility" | Government, Pakistan; audit body, Qatar | [D] via summary, Aug 2026; [D] RFQ, Sep 2026 | 2 |
| O17 | Price decides once the technical bar is met: "the award is recommended to the lowest-priced compliant proposal" | Judiciary, Oman | [D] RFP, Oct 2026 | 1; adds to round-1 P1 |
| O18 | Our data must not train anyone's model: "No project data may be used for model training or retained beyond the term"; no use of the buyer's data "to train third-party models without written consent" | Government SME body via prime, KSA; government fund, UAE | [D] work order, Sep 2026; [D] RFP, Jul 2026 | 2 |
| O19 | Finance teams push payment behind signed acceptance and ask to drop any advance *(paraphrase)* | Finance team, IT services prime, KSA | [D] contract amendments, Oct 2026 | 1 |

---

## 5. Questions they ask

| # | Question (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| Q1 | What do you actually do for us? "What Magna AI is providing for customers"; "What it is"; "Main functionalities"; "Features of the OS" | Data management consultant, KSA; solution architect, facilities, KSA; GTM lead, tech; CTO, software | [B] website forms, Jun to Sep 2026 | 4 (plus D4 and O5: n=6 in all) |
| Q2 | "could you share a bit more about the specific services or solutions ..." | CTO, private tech, KSA | [B] LinkedIn, 9 Nov 2026 | see Q1 |
| Q3 | Can it unify our pilots and track KPIs? "is it something which people use to manage performance KPI's" | Partner, consulting, country not given | [B] website form, Jun to Sep 2026 | 1 |
| Q4 | Will you show us the software? ("they also want a software demo") | Government health body, KSA | [S] pipeline review, 24 Nov 2026 | 7 opportunities mention a demo |
| Q5 | "can we connect next week?" / "Let's schedule a call in next week" / "lets have a call so we can discuss that in details" | CBO, Pakistan; senior software engineer, Pakistan; BD lead, Pakistan | [B] email and LinkedIn, 3 to 19 Nov 2026 | 3 (all LEAP 2026 event leads) |
| Q6 | Platform build or promote their own solution? *(paraphrase)* | Research body, Qatar | [S] pipeline note, 24 Nov 2026 | 1 |
| Q7 | Offtake or investment? "requesting either offtake (white space leasing) or investment into the platform" | Telecom and data-centre buyer, Oman | [S] opportunity note, 22 Sep 2026 | 1 |

### Round 2

| # | Question (short quote) | Who | Source, date | n= |
|---|---|---|---|---|
| Q8 | "Does it have the same thing or something better or it cannot do?" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| Q9 | How is your solution better "in terms of hosting ... tokens and generation" and "capacity planning"? *(near verbatim)* | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| Q10 | "Did you sit with the real business who bear the bill?" | IT lead, investment management, KSA | [B] call transcript, Mar 2026 | 1 |
| Q11 | Do any US export surveillance, reporting or audit duties come with the hardware or the licence? Does it phone home? *(paraphrase)* | Defence entity via partner, KSA | [S] proposal restating the customer's questions, Oct 2026 | 1 |
| Q12 | Three commercial questions: supplier prices, licence and support, and cloud and AI running costs *(paraphrase)* | Education ministry, Qatar | [S] commercial clarification, Nov 2026 | 1 |
| Q13 | Who runs it after handover? "To be discussed / can be through managed services SLA" | Government-linked entity, KSA | [D] written answers, Oct 2026 | 1 |
| Q14 | Will it be tested on our data before we buy? (time-boxed demonstration or POC for shortlisted bidders, "at no cost") *(paraphrase)* | Government fund, UAE; judiciary, Oman; municipality, Oman | [D] RFPs, Jul to Oct 2026 | 3; adds to round-1 Q4 |
| Q15 | Pre-bid questions bidders raised (useful as the evaluator's checklist): how many users and tokens to size for; who is the end user for the export licence; is cloud-native security in scope *(paraphrase)* | Bidders at a government tender, Pakistan | [S] pre-bid notes, Aug 2026 | 1 (the buyer admitted it had not specified users or token sizes) |

---

## 6. Their technical terms and acronyms

Terms buyers (or sellers reporting buyers) actually used. Use these as written.

| Term as they write it | Context | Who | Source | n= |
|---|---|---|---|---|
| use cases / "AI use cases" | the usual way in: "Ai usecases", "AI use cases + infra" | many sectors, KSA, Pakistan, Qatar | [S] opportunity names and notes, [B] forms | 35 notes, 2 forms |
| platform | "the platform", "Local AI platform", "Platform request" | healthcare, food retail, banking; KSA | [B] forms, [S] notes | 32 notes, 4 forms |
| POC / PoC / "1 week POC" / MVP | proof before buying | government, healthcare, telecom; KSA, Qatar | [S] notes | 12 |
| demo / "software demo" | | government, healthcare; KSA | [S] | 7 |
| RFP / RFQ / RFI, "budgetary proposal", "technical evaluation", "direct award", Etimad (KSA), EPADS (Pakistan) | how they buy | government and banks, KSA, Oman, Qatar, Pakistan | [S] | RFP 28 |
| GPU, H200 (or higher), "GPU servers", VRAM, ECC RAM, "rackmount AI server", "hosted GPU capacity", "GPUaaS" | infrastructure buyers name the hardware | healthcare KSA, government Oman, research Jordan, telecom KSA | [B] form, [S] notes | GPU in 42 notes |
| on-prem / on-premises, local, "Saudi hosting", standalone | where it runs | healthcare KSA, government KSA and Qatar, bank KSA | [B] form, [S] lead forms | 6 |
| role-based access, centrally managed, secure | control | government KSA, Qatar | [S] | 2 |
| AI roadmap, AI pilots, KPIs, AI Ops, "dev and ops" | programme words | CTO KSA, consulting, health body KSA | [B], [S] | 4 |
| agentic, AI agents, "agentic SIEM", "call-centre AI agents" | | government health KSA, bank via partner KSA | [S] | agentic 12 notes |
| NDR (Network Detection & Response), "NCA ECC posture assessment", disaster recovery (DR), SOC | security buyers | hospital KSA | [S] lead form, 9 Nov 2026 | 1 |
| AI Labs, AI Architecture, "AI Forward Deployed Engineering" | how a large telco names its AI teams | telecom, Philippines | [B] email signature and reply, 1 Dec 2026 | 1 |
| transcription, diarization, translation, summarisation, action items, "meeting-minutes" | | research body Qatar, government KSA | [S] | 2 |
| bilingual, Arabic | | government KSA | [S] | 1 (D9) |
| offtake, white space leasing, MW, Tier III DC, SPV | data-centre buyers | telecom and DC Oman, developer KSA, Ethiopia | [S] | 5 |

**Round 2 additions** (n = separate buyers whose documents or words carry the term)

| Term as they write it | Context | Who | Source | n= |
|---|---|---|---|---|
| on-premise / "fully on-premises operation", "On-Premises AI Factory", "on our own premises" | where it runs | investment KSA, bank KSA, audit body Qatar, judiciary Oman | [B], [D] | 4 |
| air-gapped, "air-gapped operability", "run completely disconnected from the internet", "no mandatory cloud connectivity", "no telemetry or data leaving [our] network without approval" | government and defence control | government Pakistan, judiciary and municipality Oman, defence KSA | [D], [S] | 4 |
| "remote disable", "kill switch", "licence check-in", "offline entitlement" | what they fear in foreign software and hardware | government Pakistan, defence KSA | [D], [S] | 2 |
| lock-in, "vendor-neutral", "technology-neutral", "interoperability", "substitutable", "portability", "data sheets, not brand names" | procurement fairness and exit | Pakistan, UAE, Qatar, Egypt, Oman | [D], [S] | 5 |
| data residency, "UAE data residency mandatory", "hosted within [our] own Tier III facility", in-country cloud region | residency is written as a hard rule; a public-cloud region inside the country was accepted by two buyers | UAE fund, Qatar ministry, KSA government-linked, Qatar audit | [D] | 4 |
| AI factory, GPU-as-a-Service (GPUaaS), IaaS, "compute as a service", self-service portal, RBAC, multi-tenancy, MLOps, quotas, chargeback | infrastructure buyers | KSA, Pakistan, Qatar, Egypt | [D] | 4 |
| H200 "(or higher)", B300, MIG / "hardware-level partitioning", NVLink, RoCE / InfiniBand, "air-cooled only", "direct-to-chip liquid cooling is mandatory", Tier III, primary and DR site, HA "no single point of failure" | hardware tenders name the parts and the facility limits | Oman, KSA, Pakistan, Egypt, Qatar | [D] | 6 |
| tokens, "tokens per second", "token throughput", concurrent users, "first-token latency", capacity planning | sizing; a non-specialist IT lead also talked in tokens | investment KSA, audit body Qatar, judiciary Oman, Pakistan | [B], [D] | 4 |
| agent, "agentic workflow", "AI Co-Founder Agents", "agentic responder", "autonomy thresholds", "human approval" | what they want the AI to do, and the brake on it | investment KSA, government fund UAE | [B], [D] | 2 |
| RAG, "grounded refusal", citations, "hallucination rate", "answer accuracy", "zero inference leakage", "golden set", "evaluation harness", "prompt registry" | how they will test answers | UAE fund, Oman municipality, Qatar ministry | [D] | 3 |
| Arabic: "Modern Standard Arabic" (MSA), "Gulf colloquial Arabic", "Arabic dialect understanding", "bilingual parity index", RTL, "native Arabic review", handwritten Arabic OCR, Arabic and English speech-to-text | language quality is scored, not assumed | UAE fund, Qatar audit, Oman judiciary and municipality, KSA SME body | [D] | 5 |
| "sovereign LLM", national model in the local language, "model weights" ownership, "a licence is not an acceptable substitute for ownership transfer" | national AI programmes | government Pakistan; municipality Oman (weights) | [D] | 2 |
| "DGE AI governance sign-off", PDPL, NESA / NCA classification, NCSA controls, "Cloud First Policy", ISO 27001, NIST CSF | the rulebook named in the RFP | UAE, Qatar, Pakistan, KSA | [D] | 4 |
| POC, "success story", "ballpark", "line item", "one number", "financial proposal for management" | how a buyer sells it upwards | investment KSA | [B] | 1 |
| reconciliation, "breaks", brokers' files, "portfolio manager" | the process language of the one buyer we heard at length | investment KSA | [B] | 1 |
| "knowledge harvest", "single source of truth" | knowledge management buyers | education ministry Qatar | [S] | 1 |

---

## 7. Regulatory language

Status key: **text** = quoted from the regulator or official page; **press** = the regulator's own
announcement as carried by the press; **commentary** = a law firm's or adviser's reading, not the
rule's own words. Clause numbers are given where a source states them; the CBUAE rulebook page
refused automated access (HTTP 403), so CBUAE paragraph numbers are **not verified**.

### UAE: CBUAE Guidance Note on AI and ML (financial sector)

Full title: "Guidance Note on Consumer Protection and the Responsible Adoption and Use of Artificial
Intelligence and Machine Learning by Licensed Financial Institutions". Published 11 Feb 2026,
announced 23 Feb 2026. Non-binding guidance, but commentators expect supervisors to use it.
**Scope: all CBUAE licensed financial institutions (LFIs): banks, finance companies, insurers,
exchange houses, payment service providers.** Not government, not other sectors.

| Term | Exact phrase | Status | URL |
|---|---|---|---|
| Five principles | "governance and accountability, fairness and non-discrimination, transparency and explainability, effective human oversight, as well as requirements relating to data management and privacy" | press (CBUAE announcement) | https://www.gulftoday.ae/business/2026/02/23/cbuae-issues-guidance-note-to-protect-consumers-and-ensure-responsible-use-of-ai-in-financial-sector |
| Scope | "applies to all licensed financial institutions within the supervisory ecosystem" | press (CBUAE announcement) | same |
| Human oversight | "emphasises the importance of human oversight and data protection requirements" (Governor) | press | same |
| Proportionate governance | "documented AI governance frameworks that are proportionate to their size, nature and complexity" | commentary | https://www.pinsentmasons.com/out-law/news/uae-central-bank-responsible-ai-guidance-financial-sector |
| Model inventory | "maintain a comprehensive inventory of AI models" | commentary | same |
| Outsourcing | "The responsibility for AI outcomes remains with LFIs, even where functions are outsourced" | commentary | same |
| Outsourcing (strong form) | "regulatory responsibility cannot be outsourced" | **commentary only, not the note's own words** | https://hadefpartners.com/news-insights/insights/ai-in-banking-finance-in-the-uae-2026-legal-regulatory-considerations/ |
| Bias testing | LFIs should "'stress test' AI systems periodically" | commentary | Pinsent Masons, above |
| High-impact decision | "any AI-driven determination that materially affects a customer's access to financial products or services" | commentary (Tamimi, Hadef) | https://www.tamimi.com/law_update_articles/ai-in-insurance-cbuae-sets-expectations-for-responsible-use/ |
| Human review | "Customers must also be able to request human review of AI-driven outcomes" | commentary | Tamimi, above |
| Disclosure | "plain-language explanations ... with disclosures made in both Arabic and English" | commentary | Tamimi, above |
| By design | "privacy-by-design and security-by-design principles" | commentary | Tamimi and Hadef, above |
| Board ownership | "explicit allocation of accountability to boards and senior management" | commentary | Hadef, above |
| Model risk | the note "extends into governance, model risk management, outsourcing and operational resilience"; sits beside the CBUAE "Model Management Standards (2022)" | commentary | Hadef, above |
| Official text | rulebook page (blocked to automated reading) | text not read | https://rulebook.centralbank.ae/en/rulebook/guidance-note-consumer-protection-and-responsible-adoption-and-use-artificial-intelligence |

### UAE: National AI Security Policy (UAE Cyber Security Council)

**Scope: organisations and individuals in the UAE using AI** (all sectors).

| Term | Exact phrase | Status | URL |
|---|---|---|---|
| Minimum requirements | "defines minimum security requirements for adoption of AI in the UAE" | text (official portal) | https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/The-National-Cyber-Security-Policy-for-Artificial-Intelligence |
| Human oversight | "ensuring human oversight in critical decision-making" | text | same |
| Inventory | "maintaining an accurate inventory of AI/ML assets" | text | same |
| Supply chain | "managing supply chain risks, controlling system changes, and ensuring compliance with privacy regulations" | text | same |

### UAE: Dubai AI Security Policy (Dubai Electronic Security Center, Sept 2024)

Full policy text not found online; only launch coverage. **Scope: Dubai (the Emirate); which
entities must comply is not stated in what was read.** Do not cite clauses.

| Term | Exact phrase | Status | URL |
|---|---|---|---|
| Aim | "bolster confidence in AI solutions and technologies, promote their growth and development, and mitigate electronic security risks" | press | https://w.media/dubai-electronic-security-center-launches-dubai-ai-security-policy/ |
| Standard | "clear and precise security standards that ensure the safe and responsible use of AI technologies, including generative AI models" | press (DESC release) | same |

### UAE: Personal Data Protection Law (Federal Decree-Law No. 45 of 2021)

**Scope (commentary): personal data of people resident in the UAE or businesses in the UAE.
Financial free zones keep their own data laws; sector laws on health and banking and credit data
are preserved.** Official text download was not reachable.

| Term | Exact phrase | Clause | Status | URL |
|---|---|---|---|---|
| Automated decisions | "the right to object to decisions issued with respect to Automated Processing" (including profiling) | Art. 18 | commentary | https://www.dlapiperdataprotection.com/index.html?c=AE&t=law |
| Exception | not where the person "has given his / her prior Consent on the Automated Processing" | Art. 18 | commentary | same |
| Transfers abroad | "limitations on the international transfer of Personal Data to outside of the UAE" | Arts. 22 to 23 (per commentary) | commentary | same |
| AI and PDPL | AI deployment "must comply with the UAE Personal Data Protection Law" | n/a | commentary on the CBUAE note | Hadef, above |

### Saudi Arabia: NCA draft AI Cybersecurity Guidelines (AICG-1:2026)

Public consultation 5 Jul to 5 Aug 2026; labelled guidelines (recommended), final status not
confirmed. **Scope: "all entities that currently use, or plan to adopt, AI systems in the Kingdom"**
(all sectors). Built on the ECC structure. The English PDF body is image-only, so only the headings
and annex terms were read.

| Term | Exact phrase | Status | URL |
|---|---|---|---|
| Purpose | "ensure the implementation of cybersecurity requirements for AI and to mitigate cybersecurity risks associated with AI technologies and systems" | text (NCA news) | https://nca.gov.sa/en/news/ai-cybersecurity-guidelines/ |
| Four domains | "cybersecurity governance, cybersecurity defense, cybersecurity resilience, and third-party cybersecurity" | text (NCA news) | same |
| In scope | "emerging AI technologies, such as generative AI and agentic AI" | text (NCA news) | same |
| Defined terms | AI Agent, Agentic AI, Generative AI, Embeddings, Fine-tuning, Inference, Model Weights, Prompt Injection, Training Data, Tool / Plugin; abbreviations RAG, MCP, LLM, ECC, BCM | text (annex A and B headings) | https://cdn.nca.gov.sa/api/files/public/upload/9ae38ab1-64b4-498e-ab30-f054d3a88adb_AI_Cybersecurity_Controls_EN.pdf |
| Agent autonomy | "Grow agent independence step by step, with human oversight of security decisions" | commentary (adviser's summary of a guideline) | https://www.practical-devsecops.com/ai-security-readiness-in-saudi-arabia-the-complete-guide-to-the-nca-draft-ai-cybersecurity-guidelines-aicg-12026/ |
| Buyer echo | a hospital buyer asked for an "NCA ECC posture assessment" | [S] | Salesforce, 9 Nov 2026 |

### Saudi Arabia: SDAIA AI Ethics Principles (Sept 2023) and draft Responsible AI Policy (2026)

**Scope: all AI stakeholders in the Kingdom, public and private (commentary). The 2023 principles are
not legally binding.** The draft Responsible AI Policy (consultation, 2026) would make them
mandatory first for high-risk sectors and large companies. SDAIA's own PDF was not reachable.

| Term | Exact phrase | Status | URL |
|---|---|---|---|
| Seven principles | "fairness, privacy & security, humanity, social & environmental benefits, reliability & safety, transparency & explainability, and accountability & responsibility" | commentary (consistent across sources) | https://www.mofo.com/artificial-intelligence/saudi-arabia |
| Human oversight | Accountability and Responsibility: "clear roles, human oversight throughout" | commentary | https://gowlingwlg.com/en/insights-resources/articles/2026/what-saudi-arabias-ai-risk-management-framework-means-for-organisations |
| Draft policy | would require "meaningful human oversight over AI systems, particularly for automated decision-making and high-risk applications" | commentary | https://www.cliffordchance.com/content/dam/cliffordchance/briefings/2026/11/responsible-ai-policy-shift-guiding-regime-supervisory-one.pdf |

### Saudi Arabia: Personal Data Protection Law (PDPL) and Transfer Regulation

**Scope: any entity processing personal data of people in the Kingdom, Saudi or foreign (all
sectors).** Transfer Regulation updated 2024.

| Term | Exact phrase | Clause | Status | URL |
|---|---|---|---|---|
| Transfers abroad | a transfer must not harm "national security or the Kingdom's vital interests" | Art. 29(2)(a) | commentary | https://www.pwc.com/m1/en/blogs/pdf/ksa-personal-data-protection-law-series-part-3.pdf |
| Safeguards | risk assessment before relying on "appropriate safeguards"; SDAIA standard contractual clauses; an adequacy list of countries | Art. 29 and Transfer Regulation | commentary | https://www.kslaw.com/insights/articles/international-personal-data-transfers-under-saudi-arabias-data-protection-law |

### Saudi Arabia: SAMA

**No standalone SAMA AI rule or guidance was found** in the SAMA rulebook pages read or in search
results. Commentary says SAMA governs AI through its Cyber Security Framework, counter-fraud and
risk-management rules, with SDAIA's principles on top. Do not write "SAMA's AI rules" in copy
until a SAMA text is found. Pages read: https://rulebook.sama.gov.sa/en/entiresection/4740 and
https://rulebook.sama.gov.sa/en/entiresection/4531 (internal audit principles, no AI content).

---

## 8. Words they never use (our jargon, not theirs)

Checked against every buyer-written text in section 1 (about 30 messages and forms) and the 168
Salesforce notes, and in round 2 against the 2 call transcripts and the 20 Sales BD documents used.
Round 2 changed four rows (marked **R2**): the words exist in **tender documents** written by
procurement and technical teams, but still not in what a business buyer says.

| Our phrase | Buyer uses | Evidence |
|---|---|---|
| "sovereign" / "sovereign AI" / "sovereign stack" | Round 1: 0 times in any buyer's own words. **R2:** 0 in the 2 call transcripts (that buyer said "on premise", "offline version", "data will leak"). It **does** appear in 3 government-side documents: a national AI infrastructure tender (Pakistan), a private-cloud RFQ (KSA government-linked entity) and "UAE-sovereign cloud hosting" (UAE fund). Each time it is defined concretely: data inside the country, control over use, air-gap where needed, "no technology or vendor lock-in", and "not about domestic manufacture" | Business buyers say "Local AI platform", "full control and privacy of our data", "Saudi hosting", "on-premises", "standalone" (D1 to D3, D12, D23). National-infrastructure and government tenders say "sovereign" and then spell out what they mean |
| "control plane" / "control center" | Round 1: 0. **R2:** once, in the technical sense, in an infrastructure RFQ ("One control plane, self-service portal and programmatic API") [D] KSA | Business buyers say "one platform", "centrally managed", "unifying all the AI Pilots" |
| "GAIT" / "Sovereign Global AI Transformer" | 0 | Buyers ask "What it is", "What Magna AI is providing for customers" (n=6): the label does not explain us |
| "silicon to intelligence" / "full AI value chain" | 0 | none |
| "AI-native", "agentic enterprise OS" | 0 ("Features of the OS" once, asked as a question) | buyers who saw "OS" asked what it does |
| "AI transformation" / "digital transformation" | 0 in buyer text or Salesforce notes | buyers say "AI roadmap", "use cases", "AI strategy" |
| "data residency" / "data boundaries" / "in-country" | Round 1: 0 in buyer text. **R2:** "data residency" appears in 3 RFPs or RFQs as a hard rule ("UAE data residency mandatory" [D] UAE; "Data residency requirements: Define / Approve" [D] Qatar; residency "so sovereign data cannot leave the country" [D] via summary, Pakistan). "Data boundaries" still never used | business buyers say "privacy of our data", "Saudi hosting"; tenders say "data residency" |
| "production-ready" | 0 as written; the idea appears as "production-grade" and "production readiness" [S], and **R2** "production-grade" [D] and "production acceptance" [D] (Qatar) | D3, D10, D29 |
| "token" / "GPU-hour" | Round 1: 0 in buyer text. **R2:** a non-specialist IT lead used "tokens" unprompted, as a cost and speed worry (P17, Q9) [B]; GPU-hours and token metering appear in a national tender [S] | infrastructure buyers still name the hardware (H200, VRAM, GPU servers); business buyers now talk tokens as a cost |
| "AI transformation" | **R2:** still 0 from buyers. The nearest buyer words: "speed of doing business" (UAE), knowledge management as "a behavioural transformation" (Qatar) | D27, D37 |

---

## 9. Buying process and timing (round 2)

How the deal actually moves, from the buyer's side. Use it to time sequences and to pick the ask.

| # | Finding (short quote where we have one) | Who | Source, date | n= |
|---|---|---|---|---|
| BP1 | **Budget is the first gate.** "the AI ... is not budgeted"; "I cannot wait for next 9 months ... and then go for budget"; "even let's say I am doing budget in November" | IT lead, investment management, KSA | [B] call, Mar 2026 | 1; with round-1 P2 the budget cycle shows up for 6 buyers (KSA, Morocco, other) |
| BP2 | **Who pays decides.** IT is "not a revenue-generating department"; when a revenue-generating unit asks, "they will say, yes, I'm happy to bear the expenses ... even if it is not budgeted" *(near verbatim)*; "Did you sit with the real business who bear the bill?" | IT lead, investment management, KSA | [B] calls, Mar 2026 | 1 |
| BP3 | **The business owns the process, IT enables it.** "The buy-in is the processes and everything is from the business. IT will be enabling them" | IT lead, investment management, KSA | [B] call, Mar 2026 | 1 |
| BP4 | **The approval chain wants one number.** IT lead to a C-level sponsor "tomorrow", then the sponsor to the CEO "to justify X number"; asks for "a ballpark figure by end of the day", "one number", a visible discount line, and "one financial proposal for ... management", because "some people will not go through all the technicalities" | IT lead, investment management, KSA | [B] calls, Mar 2026 | 1 |
| BP5 | **NDA, then data, then POC, then project.** "Based only on that [NDA] I can send you the files"; "POC and then project"; first a success story, then "another set of ... processes already lined up" | IT lead, investment management, KSA | [B] call, Mar 2026 | 1; POC asked by 12 opportunities in round 1 |
| BP6 | **Formal tenders run on portals and envelopes.** Two-stage, two-envelope bids on government e-procurement portals (EPADS in Pakistan; Oman's e-tender; Etimad in KSA from round 1); a technical pass mark first, then price; clarification windows of about a week | Government, Pakistan; judiciary, Oman | [S] pre-bid notes, Aug 2026; [D] RFP, Oct 2026 | 2 (+ round-1 O6, RFP in 28 notes) |
| BP7 | **No promised decision date.** The tender body "would not commit to a timeline: internal and higher-management approvals are required" | Government, Pakistan | [S] pre-bid notes, Aug 2026 | 1; the operator in Malaysia expected 12 to 16 months to a first deal where Magna hoped for 3 to 6 [S] |
| BP8 | **Partners and primes stand between us and the buyer.** Bank via a voice-AI vendor and integrator; government-linked entity via a telecom's solutions arm and an IT prime; defence via a document-services partner; ministry via a local integrator. The prime rules: "all communication goes through" the prime; "any award is conditional on the end customer awarding" | KSA (4 deals), Qatar | [D] RFQ, work order, Oct 2026; [S] | 5 deals |
| BP9 | **Governance is a gate, not a step.** "DGE AI governance sign-off is a hard gate, not a parallel track"; "soft launch on limited cohort only"; growth "subject to internal governance approval"; cybersecurity review before anything installs | Government fund, UAE; defence, KSA; investment, KSA | [D] RFP, Jul 2026; [S] Oct 2026; [B] Mar 2026 | 3 (+ round-1 P7, n=2) |
| BP10 | **Proof before award, at the bidder's cost.** Time-boxed demonstration or POC for shortlisted bidders; "demonstrate the proposed configuration on a sample workload, at no cost"; a live POC with pass thresholds | Government fund, UAE; judiciary and municipality, Oman | [D] RFPs, Jul to Oct 2026 | 3 |
| BP11 | **Acceptance is end to end and paid on signature.** "Production acceptance shall be based on successful end-to-end operation ... not solely on individual hardware or software component testing"; finance teams tie payment to signed acceptance certificates | Audit body, Qatar; IT services prime, KSA | [D] RFQ, Sep 2026; [D] amendments, Oct 2026 | 2 |
| BP12 | **Local standing is a pass or fail.** A local lead bidder or local commercial registration; manufacturer authorisation for the country; certified engineers in the country; KSA presence and field engineers | Pakistan, Oman, KSA | [D] Aug to Oct 2026 | 3 |

**What it means for outbound:** the person we email is rarely the one who signs. The IT owner needs
(1) a small first step he can run on his own hardware, (2) a number he can take upstairs, (3) a
story for the business owner who pays. Timing hooks that buyers themselves named: the budget round
(November to December in KSA, round-1 P2), the RFP or RFQ issue date, and the clarification window.

---

## 10. Requirements that recur (round 2)

Counted across the separate buyers in the round-2 documents (n = buyers, not mentions).

| # | Requirement, in their words where possible | Buyers (sector, country) | n= |
|---|---|---|---|
| R1 | **Runs in the country, usually on their premises.** "fully on-premise"; "on [our] own premises so that ... data remains under [our] control"; "hosted within [our] own Tier III facility"; "UAE data residency mandatory"; data "hosted and processed within the Kingdom". Two buyers accepted an in-country public-cloud region | investment KSA, bank KSA, government-linked KSA, SME body KSA, audit body Qatar, education Qatar, judiciary Oman, government Pakistan, government fund UAE | 9 |
| R2 | **Arabic (or the local language) is scored.** MSA plus "Gulf colloquial Arabic input understanding"; "Arabic dialect understanding"; a "bilingual parity index"; Arabic and English speech-to-text; all outputs in Arabic; local-language model and UI in Pakistan | UAE fund, Qatar audit, Qatar education, Oman judiciary, Oman municipality, KSA SME body, Pakistan | 7 |
| R3 | **No lock-in, vendor-neutral, portable.** "technology-neutral with respect to cloud provider, foundation model"; "not ... restricted to a specific LLM"; "portability across GPU platforms"; "no technology or vendor lock-in" | Pakistan, UAE, Qatar audit, Egypt bank, Oman judiciary | 5 |
| R4 | **High availability and a DR site.** primary and DR site; "no single point of failure"; DR "at least half" of production *(paraphrase)*; any one server down and the critical apps still run | Pakistan, Qatar audit, Egypt bank, Oman judiciary, KSA bank | 5 |
| R5 | **The bidder carries export control.** written export-control compliance at the bidder's cost; affidavit of legitimate import channels; KYC and end-user documents | Oman judiciary, KSA government-linked, Pakistan, Egypt bank, KSA defence | 5 |
| R6 | **Named standards and regulators.** ISO 27001, NIST CSF, Tier III; PDPL, NESA/NCA, DGE (UAE); NCSA (Qatar); Cloud First Policy (Pakistan); independent benchmark results (MLPerf) | Pakistan, KSA, UAE, Qatar, Oman | 5 |
| R7 | **Air-gapped or offline, nothing phones home.** "air-gapped operability"; "No mandatory cloud connectivity, and no telemetry or data leaving the [buyer's] network without ... approval"; no remote disable | Pakistan, Oman judiciary, Oman municipality, KSA defence | 4 |
| R8 | **Proof before award** (demonstration, POC, sample workload, pass thresholds) | UAE, Oman judiciary, Oman municipality, KSA investment | 4 |
| R9 | **They own it at the end.** hardware "owned solely" by the buyer; model weights, code and data transferred; exit with no lock-out; source code at handover | Pakistan, Oman municipality, KSA SME body, UAE fund | 4 |
| R10 | **Share the GPUs safely.** hardware partitioning (MIG) so "one application cannot starve or expose another"; multi-tenancy, quotas, RBAC | Oman judiciary, Pakistan, KSA government-linked, Egypt bank | 4 |
| R11 | **Facility limits set the design.** "Air-cooled only; no liquid cooling in the server room" versus "direct-to-chip liquid cooling is mandatory"; rack power and weight as knock-out criteria | KSA defence, Egypt bank, Oman judiciary; KSA government-linked (liquid) | 4 |
| R12 | **Knowledge transfer is tested.** training and certification; the buyer's own team must later run a fine-tuning cycle "without supplier assistance" | Pakistan, Oman judiciary, Oman municipality, KSA government-linked | 4 |
| R13 | **References with a reachable client** | Pakistan, UAE, Oman judiciary | 3 |
| R14 | **Guardrails you can audit.** grounded answers with citations, refusal of out-of-scope questions, human approval for external actions, logged verdicts, hallucination-rate scoring | UAE fund, Qatar education, Oman municipality | 3 |
| R15 | **Their data never trains a model** | KSA SME body, UAE fund | 2 |

**Not seen in round 2:** any buyer asking for a named model brand, for "agentic OS", or for a GPU count
in a business (non-infrastructure) conversation.

---

## 11. Use in copy

### Adopt (subjects and openers)

| # | Phrase | Why |
|---|---|---|
| 1 | "full control and privacy of your data" | D1: a buyer's own words for the sovereignty idea |
| 2 | "a secure local AI platform" | D1; "local" beats "sovereign" with operators |
| 3 | "on-premises" / "on-prem" | D3, D11, D14; used by buyers and in tenders |
| 4 | "hosted in Saudi Arabia" / "Saudi hosting" | D2: stated as "mandatory" by a government buyer |
| 5 | "role-based access" | D2, D12: concrete control words |
| 6 | "use cases with clear business value" | D7; "use cases" is the most common way in (35 notes) |
| 7 | "your AI roadmap" | D4: a CTO's own frame |
| 8 | "unifying your AI pilots" | D5, Q3 |
| 9 | "from MVP to production" | D10, D3 |
| 10 | "a one-week POC" / "see it running" | D13, Q4, D6: buyers want to try it (n=9 forms, 12 POC notes) |
| 11 | "a software demo for your team" | Q4, D6 |
| 12 | "before your RFP" / "for next year's budget" | P2, O6: timing is set by RFPs and budget cycles |
| 13 | "NCA ECC posture" (KSA security buyers) | P8; NCA AICG reuses the ECC structure |
| 14 | "effective human oversight" / "explainability" / "AI model inventory" (UAE financial institutions only) | CBUAE note, section 7 |
| 15 | "accountable for AI outcomes, even where outsourced" (UAE LFIs only) | CBUAE note via commentary; do not quote "cannot be outsourced" as the note's words |
| 16 | "an agent for [the one process that hurts]", e.g. reconciliation breaks, not "AI" in general | D21, D22, O9: the IT lead wanted an agent on one process, not prediction |
| 17 | "a first success story, then the next processes" / "start small, then scale" | D24, D33, D36, BP5 (n=4) |
| 18 | "a number you can take to your CEO" / "no surprise after the POC" | BP4, O10: the IT lead's own fear and ask |
| 19 | "on your own hardware" / "on your premises, under your control" | D23, D34, R1 (n=9) |
| 20 | "nothing phones home" / "runs fully offline" (government, defence, judiciary only) | R7, Q11 (n=4) |
| 21 | "no lock-in: you own the hardware, the model and the data" | O14, R3, R9 (n=7 across the three) |
| 22 | "the same answer in Arabic and English" / "understands Gulf Arabic" | R2 (n=7); state it as a capability we can test with them, not a claim |
| 23 | "answers with citations, refuses what is out of scope" | R14 (n=3) |
| 24 | "token costs you can plan" / "own it rather than rent it" | P17, P18, Q9 [B] |
| 25 | "the process should not depend on one person" (key-person risk) | P12, P25 (n=2) |
| 26 | "on-premises AI factory" (infrastructure and IT owners only) | D29, D33 (n=2, both in buyer RFPs) |
| 27 | "before your RFP" extended: "before the clarification window closes" | BP6: clarification windows are about a week |
| 28 | "sovereign", **only** for national-infrastructure and government buyers, and only with its meaning spelled out (data in the country, your control, no lock-in) | section 8 R2 row: tenders use it, business buyers do not |

### Avoid (with evidence)

| # | Our phrase | Evidence |
|---|---|---|
| 1 | "sovereign" as the lead word in subjects | 0 uses by business buyers in rounds 1 and 2; they translate it into "local", "on-premises", "Saudi hosting". Round 2 found it only in 3 government tender documents, always defined (section 8) |
| 2 | "control plane" | 0 buyer uses |
| 3 | "GAIT" / "Sovereign Global AI Transformer" in openers | 6 buyers asked what we actually do (Q1) |
| 4 | "full AI value chain" / "silicon to intelligence" | 0 buyer uses |
| 5 | "agentic enterprise OS" | the one buyer who met "OS" asked for its features |
| 6 | "AI transformation" | 0 in buyer text and in 168 Salesforce notes |
| 7 | "data boundaries" | used in our LEAP emails; not echoed in any reply |
| 8 | "free AI assessment worth $50K" | the two buyers who named it ("kind offer of the AI assessment") both declined; already banned in subjects by context.md |
| 9 | SAMA "AI rules" / "SAMA AI guidance" | no SAMA AI text found (section 7) |
| 10 | Dubai AI Security Policy clause references | full text not found; cite only its stated aim |
| 11 | "sovereign" with a business buyer (bank, investment, private company) | R2: still 0 in the transcripts; the IT lead said "on premise", "offline", "data will leak" |
| 12 | "predict", "full AI capabilities", long feature lists in a first email | O11: the buyer cut the prediction pitch short; context.md already bans feature lists |
| 13 | Naming a chip, cloud or model brand as the reason to buy | O13, R3: tenders are vendor-neutral and score data sheets, not brands |
| 14 | "best-efforts", "we will try" for delivery or support | O16: "best-efforts assurances do not qualify" |
| 15 | Any hint that their data improves our models | O18, R15: two buyers forbid it in writing |
| 16 | "free POC" as the offer | BP10: tenders already expect proof at the bidder's cost, so "free" adds nothing; the investment buyer feared the price after the POC, not the POC itself (O10) |

---

## 12. What could not be read

- Discovery-call and prospect-meeting recaps: 27 of 34 `salesdrive_meeting_recaps` rows have no
  summary or discussion text (calls between 30 Aug and 13 Oct 2026), so no buyer's spoken words were
  available. Pulling those transcripts in would be the biggest gain for this file.
- Salesforce Task and Event descriptions: none exist for the last 12 months.
- CBUAE rulebook text (HTTP 403), so no paragraph numbers.
- SDAIA AI Ethics Principles PDF and the UAE PDPL official text (not reachable); NCA AICG body text
  (image-only PDF); Dubai AI Security Policy full text (not published online that we found).
- No SAMA AI-specific rule found.
- **Round 2:** an Egypt bank RFP is an image-only PDF (requirements read through our compliance matrix
  instead); an Oman telecom use-case scope of work carries an encryption label and could not be read.
- **Round 2:** only one buyer is heard at length in his own spoken words (two calls, KSA investment
  management). Every other round-2 voice is a tender document or our note of a meeting. The next gain
  would be the transcripts behind the KSA, UAE and Qatar meetings, and the private "Magna
  Opportunities" Teams channel, if Minal agrees.
- **Round 2:** the Teams General channel had no message text in the last three months (system events
  only).
- **Round 3:** the private "Magna Opportunities" channel was read on 3 Dec 2026 and is empty apart from
  one system event (28 Oct 2026). Deal debriefs seem to live elsewhere (meeting chats, email or the
  Sales BD folder), so the open gaps above still stand.
