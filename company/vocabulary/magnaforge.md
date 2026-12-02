# Vocabulary File: MagnaFORGE

**Status: draft, waiting for Minal's review**

- **Built:** 2 Dec 2026, following `skills/schwartz-copywriter/SKILL.md` (sections 1, 2, 8, 9).
- **Rules applied:** `company/context.md` (proof list, NEVER rules, offers, "Internal only").
- **Sources read in full, front to back:**

| Id | File | Version / date | Notes |
|---|---|---|---|
| **OV** | Magna AI_Overview_261120.pptx (company overview deck) | Nov 2026 (20 Nov), 62 slides | MagnaFORGE slides: s.15, s.24 (unnumbered, between 23 and 25), s.25, s.26, s.27, s.30; industry use cases s.33 to s.50. Slide numbers are the ones printed on the slides |
| **IVP** | Magna Infra Value Proposition.pptx ("MagnaForge: Sovereign AI infrastructure, from a desk-side workstation to a national AI factory") | "Last updated 30 Sep 2026 · N. Dhanani"; SharePoint modified 1 Oct 2026; 34 slides | The newest MagnaFORGE product deck found. It sits in `00_Go-to-market/Archive/01_Product_introduction/03_MAGNA Forge`, is marked planning grade, and its slide 2 says "Reference clients: None nameable yet". Treat every figure in it as internal |
| **TS** | MagnaFORGE_and_Reactor_Technical_Detailed_V5_48U_VR.xlsx | LIVE folder, modified 11 Nov 2026, 14 sheets | Only the Index sheet was read: the rest is a technical and pricing model ("Performance figures are PLANNING ESTIMATES, not benchmarked on Magna hardware") |
| **EO** | Magna AI_Executive Overview_A4.pdf | 13 Oct 2026, 8 pages | Page 5 defines MagnaFORGE |
| **CTX** | company/context.md | synced 12 Nov, rulings 13 Nov, subjects 2 Dec 2026 | The rules file |

**Searched, no newer MagnaFORGE overview or datasheet found:** SharePoint queries "MagnaFORGE", "MagnaFORGE product overview" (pptx), "MagnaFORGE Core Reactor POD datasheet", "MagnaFORGE Reactor technical deck" (pptx), "MagnaFORGE" (pdf), all after 1 Sep 2026, plus the `04_Services_and_Products` folder. Everything else was a customer proposal, an RFQ response, a price sheet or a SKU sheet (deal material, internal, not read). Older: "MagnaCore Summary Deck V4" (4 Sep 2026), not read.

**Marks:** `approved` = on the context.md proof list, or a plain capability Magna can state · `capability only` = true capability, phrase it as one, never as a result or a customer story · `internal, never in outreach` = deal values, customer, partner, vendor or project names, pipeline figures, prices, lead times, planning estimates, anything on a NEVER list.

**Editing notes:** quotes are exact or very close; the source's em dashes are replaced with commas or colons. Source spelling is kept inside quotes; my own text is British English. Because IVP is planning grade and archived, any `capability only` line taken from IVP alone is flagged "(IVP only)": confirm it is still current before use.

---

## 1. Mechanisms (how it works)

| Id | Line | Source | Mark |
|---|---|---|---|
| F-M01 | "AI infrastructure from individual servers to AI factory: Core, Prime, Sentinel, Reactor" | OV s.15 | capability only |
| F-M02 | "Turnkey AI environments at every tier: hardware, the full software and security stack, and lifecycle services, pre-integrated and production-ready from day one." | OV s.24 | capability only |
| F-M03 | "One integrated system, four form factors" · "One hardware partner, office to AI factory" | OV s.24 | capability only |
| F-M04 | "private by physics, no per-token bill, and a fine-tuned model you own." | OV s.25 (Core), s.26 (Prime and Sentinel) | capability only |
| F-M05 | "Own the machine, scale the intelligence" | OV s.25, s.26 | capability only |
| F-M06 | "Every card on its own PCIe 5.0 x16, burn-tested, shipped with drivers, vLLM, and MagnaVERSE." | OV s.25, s.26 | capability only |
| F-M07 | "Every customer chooses the add-ons they need, from sovereign LLMs and added security to agentic and token factories, integrated to their requirements." | OV s.24 | capability only |
| F-M08 | [confidential: not copied here; see the source slide] | OV s.24 | internal, never in outreach (model names; TrendAI on the NEVER list). Safe form: "sovereign LLMs, TPM 2.0, air-gap ready" |
| F-M09 | "Built with tier-one partners: Enterprise server and rack-scale manufacturing partners." | OV s.24 | capability only (never name the partners) |
| F-M10 | "Every configuration is sized from the customer's models and concurrent users, sourced direct from Taiwan and global ODMs, and delivered end to end with the Magna software stack, from the desk to the data centre." | IVP s.2 | capability only (IVP only) |
| F-M11 | Sized to need, five inputs: "Biggest model: parameters and precision set the memory · Concurrent users: users × tokens per second set the GPU count · Context length: long documents need KV-cache headroom · Data classification: sets air-gap, encryption and security · GPU class" | IVP s.6 | capability only (IVP only) |
| F-M12 | "One architecture from the desk to a national AI factory: Customers enter at any size and grow without changing platforms" | IVP s.4 | capability only (IVP only) |
| F-M13 | "every tier is air-gap capable, with offline licensing, signed update media and MagnaVERSE in local-only mode." | IVP s.32 | capability only (IVP only) |
| F-M14 | "Secure by default: MagnaSECURE preloaded · self-encrypting drives and TPM · air-gap provisioning with signed media · country-of-origin declarations per SKU" | IVP s.6 | capability only (IVP only) |
| F-M15 | Sentinel security: "Silicon root of trust, secure boot, TPM 2.0, secured component verification" | OV s.26 | capability only |
| F-M16 | "Positions accept any GPU class. The plant and building are sized to the class you choose" | IVP s.32, s.11 | capability only (IVP only) |
| F-M17 | "The building is sized last." | IVP s.11 | capability only (IVP only) |
| F-M18 | "Exascale-class and security-hardened, from a single POD to a 1,152-GPU national cluster." | OV s.27 | capability only (GPU count: see Conflicts) |
| F-M19 | "A sovereign AI factory in a container" · "AI Factory-In-a-Container POD" | OV s.27, s.24 | capability only |
| F-M20 | "Liquid-cooled, leak-safe, turnkey: In-rack, in-row, or sidecar CDU; sled and rack leak detection; dual power rails, containment, DLC piping" | OV s.27 | capability only |
| F-M21 | "Buy, host, operate, expand, monetize: Delivered by MagnaSCALE AI Factory Services" | OV s.27 | capability only (the same line continues "20MW sovereign AI data center in Sarawak": internal) |
| F-M22 | "One accountable partner across software, compute, facility and operations, including custom pods, containers and data centres" | IVP s.12 | capability only (IVP only) |
| F-M23 | "MagnaFORGE: AI Infrastructure. Purpose-built GPU clusters, containerized AI factories, and sovereign on-premises deployment options." | EO p.5 | capability only |
| F-M24 | "On Magna the customer holds the weights, the prompts, the outputs, and the brand." | IVP s.15 | capability only (IVP only) |
| F-M25 | Office line: "Weights, prompts and outputs never leave the site · Runs fully air-gapped, offline licensing, signed update media · Self-encrypting drives and TPM as standard · You own the hardware and set the update cadence" | IVP s.5 | capability only (IVP only; describes the GB300 "MagnaCore", see Conflicts) |
| F-M26 | [confidential: not copied here; see the source slide] | IVP s.8 | internal, never in outreach (supply terms, planning) |
| F-M27 | [confidential: not copied here; see the source slide] | IVP s.13, s.27, s.31 | internal, never in outreach (the same slide shows "16 domains: 13 meet, 1 costed option, 2 site programme"; see Conflicts) |

### Specifications that are capability statements (technical replies only)

| Id | Line | Source | Mark |
|---|---|---|---|
| F-S01 | Core 2 (desk): "2x RTX PRO 6000 Blackwell or RTX 5090 · VRAM 64 to 192 GB · Power 2000 W, standard outlet" | OV s.25 | capability only (spec conflicts with IVP's GB300 MagnaCore) |
| F-S02 | Core 4 (studio) "4x ... VRAM 128 to 384 GB · 2x 2000 W, 240 V circuit"; Core 8 (rack) "8x ... VRAM 256 to 768 GB · 7U steel" | OV s.25 | capability only |
| F-S03 | Prime 2U "Best for: Departmental inference, RAG, fine-tuning under 70B" · Prime 4U "Multi-model inference and fine-tuning" · Prime 10U "Large-scale training, 70B to 400B" (all air-cooled) | OV s.26 | capability only |
| F-S04 | Sentinel: "Liquid-cooled 48U GB300 NVL72 ... Integrated rack, pre-validated, 100kW-1.2MW rack densities · Best for: Enterprise AI data center, 70B to 400B" | OV s.26 | capability only |
| F-S05 | Reactor POD: "~1,152 GPUs per POD · 16 NVL72 racks · 28.4 TB HBM3e · 3.3 MW at EDPp 1.5x · 800 Gbps fabric per node · 1.2 to 1.7 PUE target · 1.2 exaflops" | OV s.27 | capability only (see Conflicts) |
| F-S06 | "Vera Rubin available" (Sentinel, Reactor) | OV s.24 | capability only (IVP s.7 says VR200 "Partner H2 2026", planning: see Conflicts) |
| F-S07 | [confidential: not copied here; see the source slide] | IVP s.5 to s.11, s.14, s.21 to s.26, s.32, s.33; TS | internal, never in outreach ("not benchmarked on Magna hardware"; CTX: no prices, no delivery dates) |

## 2. Outcomes (the bundle of do's)

| Id | Line | Source | Mark |
|---|---|---|---|
| F-O01 | "Turnkey AI environments at every tier ... production-ready from day one." | OV s.24 | capability only |
| F-O02 | "In control: On the desk, air-gapped and owned outright · In your own secure server room · Dedicated racks in your or a national DC · National-scale capacity under local ownership" | IVP s.14 | capability only (IVP only) |
| F-O03 | "Sized to the workload, no stranded GPUs" | IVP s.14 | capability only (IVP only) |
| F-O04 | "Start on a MagnaCore desk-side cluster in weeks, grow through Prime and Sentinel to MagnaReactor blocks on one platform, sized to your models and users" | IVP s.31 | capability only (IVP only; "in weeks" is a timing claim: drop it) |
| F-O05 | "Customers enter at any size and grow without changing platforms" | IVP s.4 | capability only (IVP only) |
| F-O06 | "A fine-tuned model you own" | OV s.25, s.26 | capability only |
| F-O07 | "Every tier from Prime 10U upward follows the ... GPU switch: same positions, power and cooling, whichever class you choose" | IVP s.7 | capability only (IVP only) |
| F-O08 | "Air to liquid in place, same footprint" · "One BOM: every rack is Prime 10U nodes" | IVP s.9 | capability only (IVP only) |
| F-O09 | Defence scenario: "Runs fully air-gapped on sovereign hardware" · "No dependency on a foreign provider" (MagnaFORGE: "air-gapped AI servers") | OV s.34 | capability only ("scope, modules, and targets are set with each customer") |
| F-O10 | Oil and gas scenario: "AI runs at the site, even when offline" (MagnaFORGE: "rugged edge servers") | OV s.37 | capability only |
| F-O11 | Government, pharma, education scenarios: "All data and models run in country" (OV s.33) · "Sensitive data stays in country and governed" (OV s.41) · "All learning data stays in country" (OV s.50), with MagnaFORGE "in-country AI infrastructure / AI servers" | OV s.33, s.41, s.50 | capability only |
| F-O12 | Energy, mining, manufacturing, media scenarios: MagnaFORGE "on-site AI servers", "remote site servers", "plant AI servers", "studio AI servers" | OV s.36, s.38, s.39, s.44 | capability only |

## 3. Proof

| Id | Line | Source | Mark |
|---|---|---|---|
| F-P01 | "Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA" | CTX proof list; OV s.9 | approved (use CTX wording exactly) |
| F-P02 | Capability sentences such as "Magna builds and operates sovereign AI factories" | CTX proof list | approved |
| F-P03 | "34 industry and functional verticals." · "995+ AI use cases." | CTX proof list | approved (company-level; weak fit for a hardware email) |
| F-P04 | "combining NVIDIA's computational power, Wistron's manufacturing excellence, and Trend Micro's cybersecurity expertise" | EO p.2 | capability only (parents and partner only; not the approved wording, so use F-P01 in copy) |
| F-P05 | [confidential: not copied here; see the source slide] | OV s.24 | internal, never in outreach (third-party names, and it is the suppliers, not Magna, who are ranked) |
| F-P06 | [confidential: not copied here; see the source slide] | OV s.24 | internal, never in outreach (pipeline and commitments) |
| F-P07 | [confidential: not copied here; see the source slide] | OV s.27 | internal, never in outreach (named project) |
| F-P08 | [confidential: not copied here; see the source slide] | OV s.12 | internal, never in outreach (deal values, partner names) |
| F-P09 | [confidential: not copied here; see the source slide] | IVP s.34 | internal, never in outreach (names, values, unconfirmed) |
| F-P10 | [confidential: not copied here; see the source slide] | IVP s.2 | internal, never in outreach (useful guardrail: there is no MagnaFORGE reference to cite) |
| F-P11 | [confidential: not copied here; see the source slide] | IVP s.16 to s.19 | internal, never in outreach |
| F-P12 | [confidential: not copied here; see the source slide] | IVP s.15, s.28 | internal, never in outreach (names competitors; "Magna assessment ... validate with win/loss data") |

## 4. Buyer triggers

The Overview deck has **no "When to propose / what you hear from the customer" box for MagnaFORGE** (it has one for MagnaVERSE, MagnaFABRIC and MagnaGRID). The lines below are the closest the sources give.

| Id | Line | Source | Mark |
|---|---|---|---|
| F-T01 | Signals: "DC expansion, GPU procurement, sovereignty mandate"; buyer "CTO, data-centre ops" | CTX "What we sell" | approved |
| F-T02 | Strongest signal: "Data-centre or AI-factory announcement (+10)" | CTX Signals | approved |
| F-T03 | "AI that cannot leave the building: Public-cloud AI puts weights, prompts and outputs outside the customer's control, a non-starter for government, banking and health data under in-country rules." | IVP s.3 | capability only (IVP only) |
| F-T04 | "Sized by budget, not by workload: GPU counts get fixed before anyone knows the biggest model or the number of concurrent users; over-buying strands capex, under-buying caps adoption." | IVP s.3 | capability only (IVP only) |
| F-T05 | "Capacity arrives too late" ("A self-built AI hall takes 9-15 months for 6.5 MW and 12-24 months for 20 MW") | IVP s.3 | headline capability only; the month figures internal (unsourced planning figures) |
| F-T06 | "Capex without a path to returns" ("Idle GPUs lose value fast ... investors will not commit without contracted demand.") | IVP s.3 | headline capability only; the planning figures internal |
| F-T07 | "Five vendors, no one accountable: Hardware, facility, network, software and security are bought separately ... each interface adds months." | IVP s.3 | capability only (IVP only) |
| F-T08 | Situation: "Every regulated organisation wants AI; few can send their data to a public cloud, and building capacity takes a year." · Problem: "They wait, over-buy GPUs they cannot fill, or accept a 'sovereign' region they do not control." | IVP s.31 | capability only (IVP only; "takes a year" is a generalisation: soften) |
| F-T09 | Who buys each tier: "MagnaCore: Ministries, banks, hospitals, universities, defence teams · Prime: Enterprises with a server room · Sentinel: Large enterprises, national DCs, telcos · Reactor: Investors, neoclouds, national AI programmes" | IVP s.19 | capability only (targeting guide for lists, not copy) |
| F-T10 | Industry challenges answered with MagnaFORGE: "Systems must run fully disconnected" · "Foreign AI services are not allowed" (OV s.34) · "Remote sites with weak connectivity" (OV s.37) · "Data cannot leave the country or a foreign cloud" (OV s.33) · "Student data must stay in country" (OV s.50) | OV s.33, 34, 37, 50 | capability only |
| F-T11 | "Lack of Operational AI Infrastructure: Missing foundational AI infrastructure at scale." | OV s.5 | capability only |

## 5. First steps

| Id | Line | Source | Mark |
|---|---|---|---|
| F-F01 | MagnaFORGE Core: "Order an office AI server evaluation unit: Core 2 or Core 4 delivered with MagnaVERSE pre-installed" | OV s.30 ("Our Journey Together") | capability only (whether it is free is not stated: see Conflicts) |
| F-F02 | MagnaFORGE Prime and Sentinel: "Size your enterprise AI system: Workload sizing and a reference configuration for your data center" | OV s.30 | capability only |
| F-F03 | MagnaFORGE Reactor: "Reserve a Reactor POD slot: Site survey, CDU and power plan, and a delivery reservation for a 1,152-GPU POD" | OV s.30 | capability only |
| F-F04 | MagnaSCALE AI factory services: "Commission a site feasibility study: Power, connectivity, and business case for your first AI factory" | OV s.30 | capability only |
| F-F05 | [confidential: not copied here; see the source slide] | OV s.30 | internal, never in outreach (delivery promise; CTX: never promise delivery dates) |
| F-F06 | Offer F (exact): "a free sizing of the AI system your first production use case needs, on-premises and in-country" (infrastructure and CTO/CIO signals only) | CTX Offers | approved |
| F-F07 | Offer C (exact): "a free AI-factory site feasibility study covering power, connectivity and the business case" (data-centre, telco, energy and sovereign-compute signals only) | CTX Offers | approved |
| F-F08 | "SMB → MagnaFORGE Core evaluation unit" · other real first steps: "office AI server evaluation unit (MagnaFORGE Core); enterprise AI system sizing (MagnaFORGE Prime/Sentinel); AI DC POD slot reservation (MagnaFORGE Reactor)" | CTX Offers | approved |
| F-F09 | "acceptance is a PoC on your models, measured in tok/s per GPU" | IVP s.31 | capability only (IVP only) |
| F-F10 | Questions to ask on the first call: "How big is your biggest model, and your next one? · How many people at once, and how fast must it feel? · Can any data, prompt or weight leave the building? · Do you have a server room, a hall, or neither, and how much power? · Capex, lease or service, and what return must it clear? · When do you need the first tokens?" | IVP s.31 | capability only (call guide; the first three also work as email questions) |

## 6. Objections and answers

| Id | Objection (source wording) | Answer (source wording) | Source | Mark |
|---|---|---|---|---|
| F-X01 | "We can buy the same box from Dell." | "Yes, we deliver it sized, secured, with the software stack and a path to rack scale." | IVP s.31 | objection internal (names Dell); the answer is capability only |
| F-X02 | "A hyperscaler sovereign region is simpler." | "Residency is not control: weights and operations stay yours, and five-year cost wins at steady use." | IVP s.31 | "Residency is not control: weights and operations stay yours" capability only; "five-year cost wins" internal (unproven cost claim) |
| F-X03 | "GPUs will be obsolete in two years." | "Positions take any class; we size the plant for your refresh target at order." | IVP s.31; also FAQ "What happens when the next GPUs arrive?" s.32 | capability only (IVP only) |
| F-X04 | "Your numbers are only estimates." | "Correct, acceptance is a PoC on your models, measured in tok/s per GPU." | IVP s.31 | capability only (IVP only) |
| F-X05 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | IVP s.31 | internal, never in outreach (lead times = delivery promises) |
| F-X06 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | IVP s.31 | internal, never in outreach (supplier names, planning) |
| F-X07 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | IVP s.31 | internal, never in outreach (financial structuring; hand to Minal) |
| F-X08 | "Can it run fully disconnected?" | "Yes, every tier is air-gap capable, with offline licensing, signed update media and MagnaVERSE in local-only mode." | IVP s.32 | capability only (IVP only) |
| F-X09 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | IVP s.32 | internal, never in outreach (planning estimates, prices) |
| F-X10 | "Who have you done this for?" | Hand the thread to Minal; do not answer | CTX NEVER section | approved (rule) |

## 7. Buyer phrases (the sources' words for the buyer's situation)

| Id | Phrase | Source |
|---|---|---|
| F-B01 | "Our data, weights and operations stay with us, not just in-country." | IVP s.14 |
| F-B02 | "We need first tokens this quarter, not after a build programme." | IVP s.14 |
| F-B03 | "It has to pay back, or be bought as a service." | IVP s.14 |
| F-B04 | "AI that cannot leave the building" | IVP s.3 |
| F-B05 | "Sized by budget, not by workload" | IVP s.3 |
| F-B06 | "Capacity arrives too late" | IVP s.3 |
| F-B07 | "Capex without a path to returns" | IVP s.3 |
| F-B08 | "Five vendors, no one accountable" | IVP s.3 |
| F-B09 | "over-buy GPUs they cannot fill" · "accept a 'sovereign' region they do not control" | IVP s.31 |
| F-B10 | "Residency is not control" | IVP s.31 |
| F-B11 | "GPUs will be obsolete in two years." · "We cannot wait a year for capacity." · "GPU supply is allocation-constrained." | IVP s.31 |
| F-B12 | "Can any data, prompt or weight leave the building?" · "When do you need the first tokens?" | IVP s.31 |
| F-B13 | "Systems must run fully disconnected" · "Foreign AI services are not allowed" | OV s.34 |
| F-B14 | "Missing foundational AI infrastructure at scale" | OV s.5 |

---

## Conflicts to resolve (for Minal; nothing chosen)

1. **Product naming.** CTX and OV: "MagnaFORGE Core", "MagnaFORGE Reactor". IVP and TS: "MagnaCore", "MagnaForge Prime", "MagnaReactor" / "MagnaREACTOR". CTX Open questions: the website still says MagnaREACTOR.
2. **What Core is.** OV s.24/s.25 (Nov): "Office AI-In-a-Box Server: RTX PRO 6000 or RTX 5090 · 2, 4, or 8 GPUs · desk to 7U", models Core 2 / Core 4 / Core 8. IVP s.4/s.5 (Sep) and TS Index (Nov): "MagnaCore ... Core-1 · Core-2 · Core-4 on the GB300 station class", "748 GB to ~3 TB of coherent memory", "fixed GB300 Desktop". Different hardware and different model names.
3. **What Reactor is.** OV s.27: POD of "16 NVL72 racks", "~1,152 GPUs per POD", "3.3 MW". OV s.24 extract reads "1,1516x GB200 or GB300 NVL72 racks" (garbled in the file; likely "16x"). IVP s.10: a block is "18 Sentinel racks ... 1,152 to 1,296 GPUs ... ≈ 2.5 MW", sold as 1/2/4 blocks (2.5/5/10 MW), and a separate "Pod: 40 ft container ... ~640 GPUs". OV calls the container POD 1,152 GPUs; IVP calls the container Pod ~640 GPUs.
4. **What Sentinel is.** OV s.24: "AI DC Server Rack: Liquid-cooled HGX B300 rack". OV s.26: "Liquid-cooled 48U GB300 NVL72". IVP s.9: four variants (Sentinel-A 42U air-cooled, -L, -XL, -NVL), "fully populated racks built from Prime 10U nodes".
5. **Is MagnaVERSE included?** OV s.25/s.26: "shipped with drivers, vLLM, and MagnaVERSE"; OV s.30: Core "delivered with MagnaVERSE pre-installed". IVP s.2: "MagnaVERSE · MagnaFABRIC · MagnaGRID · MagnaSECURE on every tier". IVP s.4: each "optional". IVP s.33: "included, switched off on request".
6. **What MagnaVERSE means here.** IVP s.4/s.12: "MagnaVERSE: the AI workplace every employee works in". The MagnaVERSE product overview v1.8 (Nov) calls MagnaVERSE the AI command centre and MagnaGALAXY the workplace.
7. **Vera Rubin.** OV s.24: "Vera Rubin available". IVP s.7: VR200 "Partner H2 2026", "planning case", "not yet benchmarked". TS Index (Nov) adds Vera Rubin platforms "now in the base lineup".
8. **Facility specs.** IVP s.27/s.31: "Built to the most stringent of eight global operators' facility specs". IVP s.13 on the same subject: "16 domains vs 8 operators' specs: 13 meet, 1 costed option, 2 site programme".
9. **PUE.** OV s.27: "1.2 to 1.7 PUE target". IVP s.10/s.11/s.21: "PUE 1.7 annualised" as the design point.
10. **Scale range.** OV s.24: "15 to 100 MW data centers". IVP: blocks of 2.5 / 5 / 10 MW; data-centre programmes "6.5 MW", "20 MW", "≥50 MW".
11. **First step cost.** OV s.30: "Order an office AI server evaluation unit" (an order implies a purchase). CTX: SMB first step "MagnaFORGE Core evaluation unit" among no-cost first steps. Is the evaluation unit free, loaned or bought?
12. **Per-token billing.** OV s.25/s.26: "no per-token bill". IVP s.21/s.33: hosted Sentinel and Reactor capacity "Sold per token". Probably both true by tier (owned versus hosted), but the line "no per-token bill" should be limited to customer-owned units.
13. **Source status.** The only MagnaFORGE product deck (IVP) is dated 30 Sep 2026, filed under Archive, planning grade, with product owner and technical lead "[Name, to confirm]". There is no current, approved MagnaFORGE product overview equivalent to MagnaVERSE v1.8.
14. **Product count (company-level).** CTX: six product lines. OV s.15: "seven products, one sovereign stack" (adds MagnaGALAXY). EO p.5: "Six products, one sovereign stack" with older definitions.

---

## Raw claims draft (claims only: no subjects, no greetings)

Built only from `approved` and `capability only` lines. Lines marked "(IVP only)" in the source need the Conflict 13 check first.

1. Your AI infrastructure comes in four tiers, from an office server to an AI factory in a container, on one architecture. [F-M01, F-M12, F-M19]
2. Each system is sized from your biggest model and how many people use it at once, not from a budget line. [F-M10, F-M11, F-T04]
3. It arrives with the hardware, the software and security stack, and lifecycle services already integrated. [F-M02]
4. Every tier can run fully air-gapped, with offline licensing and signed update media. [F-M13, F-X08]
5. Your weights, prompts and outputs stay on your site. [F-M25, F-M24, F-B01]
6. There is no per-token bill on the machines you own, and the fine-tuned model is yours. [F-M04, F-O06 (customer-owned units only, Conflict 12)]
7. Security starts in the hardware: TPM, self-encrypting drives and, on the racks, a silicon root of trust and secure boot. [F-M14, F-M15]
8. Rack positions take any GPU class, so the next generation goes where the current one stands. [F-M16, F-X03]
9. The building is sized last, after your GPUs are chosen. [F-M17]
10. Reactor is a sovereign AI factory in a container, liquid-cooled and leak-safe. [F-M19, F-M20]
11. One partner is accountable for the software, the compute, the facility and the operation. [F-M22]
12. Data residency is not control: the hardware, the weights and the operation stay yours. [F-X02 (first half), F-M24]
13. Acceptance is a proof of concept on your own models, measured in tokens per second per GPU. [F-F09, F-X04]
14. Magna is a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA. [F-P01]

## Suggested mechanism line (for Minal to approve; pick one)

- **Option A:** "Sized from your biggest model and your concurrent users, then delivered with the software and security stack already on it."
  Traced to: F-M10 and F-M11 (IVP s.2, s.6), F-M02 (OV s.24), F-M06 (OV s.25, s.26), F-B05 (IVP s.3).
- **Option B:** "One architecture from an office server to an AI factory in a container, air-gap capable at every tier."
  Traced to: F-M01 (OV s.15), F-M12 (IVP s.4), F-M19 (OV s.27), F-M13 (IVP s.32).

Option A carries the stronger, more unusual mechanism (sizing from the workload) but rests mainly on the planning-grade IVP deck; Option B rests mostly on the current Overview deck. Both avoid names, numbers and delivery times.
