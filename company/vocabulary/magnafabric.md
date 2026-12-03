# Vocabulary File: MagnaFABRIC

**Status: approved by Minal, 3 Dec 2026 (see DECISIONS.md); lines marked internal stay out of outreach**

**Approved mechanism line (Minal, 3 Dec 2026):** "One governed catalogue that every application uses for models, data and tools, with every request metered, so you know what each answer costs."

- **Built:** 2 Dec 2026, following `skills/schwartz-copywriter/SKILL.md` (sections 1, 2, 8, 9).
- **Rules applied:** `company/context.md` (proof list, NEVER rules, offers, "Internal only").
- **Sources read in full, front to back** (FSP in part, see notes):

| Id | File | Version / date | Folder | Notes |
|---|---|---|---|---|
| **GB** | 202610_Magna_AI_MagnaGRID_Brochure.pdf ("MagnaFABRIC / MagnaGRID: Orchestrate your multi-node compute") | "Solution brief · October 2026"; modified 14 Oct 2026; 7 pages | `04_Services_and_Products/14_MagnaGrid/02_Brouchure` | The only customer-facing MagnaFABRIC material in the folder. Pages 3, 4 and 7 are MagnaFABRIC |
| **PVP** | 01_Magna_Value_Propositions_template.pptx | "September 2026"; modified 29 Sep 2026; 76 slides | `04_Services_and_Products/16_Product portfolio` | Template; filled for MagnaFABRIC on s.2 and s.19 only |
| **FSP** | MagnaFABRIC-Strategy-Presentation.pptx ("MagnaFABRIC Strategy: The Sovereign AI Factory and the Gateway Every Call Crosses") | 27 slides; every slide footed "Confidential"; date not shown in the listing | `04_Services_and_Products/15_MagnaFabric` | Slides 1 to 6 read. Marked Confidential, so every line from it is `internal` and redacted below. Kept only to record what exists and where it conflicts |
| **BL** | company/vocabulary/buyer-language.md | draft, 2 Dec 2026 | repo | Cross-check only (read, not edited) |
| **CTX** | company/context.md | synced 12 Nov, rulings 13 Nov, subjects 2 Dec 2026 | repo | The rules file |

**Skipped on purpose:** `MagnaFABRIC-Product-Requirements-Document.docx` (21 Sep 2026, requirements, not sales material), `MagnaGRID-and-MagnaFABRIC-Development-Strategy.pptx` (19 Sep 2026, written for the two delivery teams). **Not found in this folder:** a MagnaFABRIC overview, datasheet, one-pager or FAQ. The round-1 Overview deck (OV, Nov 2026, outside this folder) has a "When to propose" box for MagnaFABRIC (cited in `magnaverse.md` conflicts); it was not re-read for this file.

**Marks:** `approved` = on the context.md proof list, or a plain capability Magna can state · `capability only` = true capability, phrase it as one, never as a result or a customer story · `internal, never in outreach` = deal values, customer, partner, vendor or project names, pipeline figures, prices, anything on a NEVER list, and anything from a source marked Confidential.

**Editing notes:** quotes are exact or very close; the source's em dashes are replaced with commas or colons. Source spelling is kept inside quotes; my own text is British English.

---

## 1. Mechanisms (how it works)

| Id | Line | Source | Mark |
|---|---|---|---|
| FA-M01 | "MagnaFABRIC: Gives every application one governed way to use models, data and tools, and runs it on the right GPU" | PVP s.2 | capability only |
| FA-M02 | "MagnaFabric is the platform: Every application builds on it, every GPU runs beneath it" | PVP s.19 (title) | capability only |
| FA-M03 | "Shared Services: Register, admit and meter every request, whether it comes from an application or from an infrastructure service" | PVP s.19 | capability only |
| FA-M04 | "Business Transformation: The reusable toolbox for building AI applications: one governed set of services, built once, used by every application" | PVP s.19 | capability only |
| FA-M05 | "Factory and Infrastructure: Inference scheduled as services: capacity follows demand, and the cost of an answer is known" | PVP s.19 | capability only |
| FA-M06 | "We, customers and partners all build on the same governed catalog" | PVP s.19 | capability only |
| FA-M07 | Runs beneath: "MagnaGrid · MagnaForge · MagnaReactor · Customer hardware" | PVP s.19 | capability only |
| FA-M08 | "MagnaFABRIC: Sovereign AI fabric and runtime: private model repository, gateway, policy, and operations, the control plane of your AI factory." | GB p.7 | capability only |
| FA-M09 | "One estate. Multiple tenants. Isolation on-demand." | GB p.3 | capability only |
| FA-M10 | "Run many tenants on the infrastructure you already own, each with the isolation its policy demands, and account for every accelerator-hour." | GB p.3 | capability only |
| FA-M11 | "We treat isolation as a property of the reservation. Policy selects the class when a tenant claims capacity, the node agent enforces it, and we wipe and release the resources when the reservation ends." | GB p.3 | capability only |
| FA-M12 | Four isolation classes: "Hardware partition" · "Dedicated accelerator or node" · "Confidential compute" · "Logical share, time-sliced", with "Evidence recorded" for each | GB p.4 | capability only (hardware partitioning and confidential compute need accelerators that support them, GB p.7) |
| FA-M13 | "Confidential compute: Encrypted memory and bus in a trusted execution environment; host administrators cannot read data or weights" | GB p.4 | capability only |
| FA-M14 | "The pool operator sees capacity and health, never content." | GB p.4 | capability only |
| FA-M15 | "Delivered where you decide: on-premises, in a sovereign cloud, or fully air-gapped." | GB p.7 | capability only |
| FA-M16 | [confidential: not copied here; see the source slide] | FSP s.1, s.2 | internal, never in outreach (product definition and sub-platform names; source marked Confidential) |
| FA-M17 | [confidential: not copied here; see the source slide] | FSP s.2 | internal, never in outreach (throughput multiple; Confidential, unbenchmarked) |
| FA-M18 | [confidential: not copied here; see the source slide] | FSP s.3 to s.6 | internal, never in outreach (architecture and gateway design; Confidential) |

## 2. Outcomes (the bundle of do's)

| Id | Line | Source | Mark |
|---|---|---|---|
| FA-O01 | "the cost of an answer is known" | PVP s.19 | capability only |
| FA-O02 | "built once, used by every application" | PVP s.19 | capability only |
| FA-O03 | "account for every accelerator-hour" | GB p.3 | capability only |
| FA-O04 | Isolation evidence per class: "Partition profile, instance identifier, start and end time" · "Node and accelerator identifiers, wipe confirmation" · "Attestation report, verified inside your own boundary" · "Share allocation and usage attributed per workload" | GB p.4 | capability only (technical replies) |
| FA-O05 | "Each reservation carries its own network policy set, tenant-scoped storage, and role-based management access." | GB p.4 | capability only |
| FA-O06 | "MagnaGRID turns your estate into a scheduled, metered, and governed pool, and every server running MagnaFABRIC can join it." (the route from internal platform to selling spare capacity) | GB p.3 | capability only |

## 3. Proof

| Id | Line | Source | Mark |
|---|---|---|---|
| FA-P01 | "Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA" | CTX proof list | approved (use CTX wording exactly; kept, ruling 5) |
| FA-P02 | "34 industry and functional verticals." · "995+ AI use cases." · "80+ pre-built agents." | CTX proof list | approved for "34 industry and functional verticals" and "995+ AI use cases" (confirmed 3 Dec, ruling 8; company-level, weak fit for a platform email). "80+ pre-built agents" belongs to MagnaVERSE (ruling 19): not for a MagnaFABRIC email |
| FA-P03 | [confidential: not copied here; see the source slide] | GB p.2 | internal, never in outreach (ownership statement that differs from the approved JV wording) |

## 4. Buyer triggers

| Id | Line | Source | Mark |
|---|---|---|---|
| FA-T01 | Signal: "Fragmented AI stack, integration need"; buyer "CTO, infrastructure lead"; entry point "Catalogue pilot" | CTX "What we sell" | approved |
| FA-T02 | Best tech-stack fit: "fragmented point-solution AI stack needing integration" | CTX ICP | approved |
| FA-T03 | "When one shared system serves several customers, customers and regulators expect you to show that Customer A, Customer B, and Customer C stay segregated on the accelerator, on the network, and in the audit trail, for exactly as long as each one is running." | GB p.3 | capability only (trigger for regulated multi-tenant operators and shared government platforms) |
| FA-T04 | Buyers' words for the same need: "one platform", "centrally managed", "unifying all the AI Pilots" | BL section 8 and D5 | buyer phrase ([B] and [S]) |

## 5. First steps

| Id | Line | Source | Mark |
|---|---|---|---|
| FA-F01 | Entry point: "Catalogue pilot" | CTX "What we sell" | approved |
| FA-F02 | Other real first step: "sovereign catalogue pilot on MagnaFABRIC" | CTX Offers | approved |
| FA-F03 | Offer by buyer: "CIO or CTO → MagnaFABRIC catalogue pilot or AI system sizing (F)" | CTX Offers | approved |
| FA-F04 | Offer F (exact): "a free sizing of the AI system your first production use case needs, on-premises and in-country" (infrastructure and CTO/CIO signals only) | CTX Offers | approved |

The sources in this folder do not describe what a catalogue pilot contains, how long it runs or what it costs. See Conflicts.

## 6. Objections and answers

| Id | Objection (source wording) | Answer (source wording) | Source | Mark |
|---|---|---|---|---|
| FA-X01 | "Hardware or logical isolation?" | "Both, as policy-selectable classes. We make hardware partitioning the default for regulated tenants" | GB p.4 | capability only |
| FA-X02 | "Can you prove isolation was in place?" | "Every reservation writes an immutable audit record covering class, resources, timestamps, and attestation where used." | GB p.4 | capability only |
| FA-X03 | "Can your operators see our data?" (implied) | "The pool operator sees capacity and health, never content." · confidential compute: "host administrators cannot read data or weights" | GB p.4 | capability only |
| FA-X04 | "Who have you done this for?" | Hand the thread to Minal; do not answer | CTX NEVER section | approved (rule) |

## 7. Buyer phrases (the sources' words for the buyer's situation)

| Id | Phrase | Source |
|---|---|---|
| FA-B01 | "one governed way to use models, data and tools" | PVP s.2 |
| FA-B02 | "the cost of an answer is known" | PVP s.19 |
| FA-B03 | "stay segregated on the accelerator, on the network, and in the audit trail" | GB p.3 |
| FA-B04 | "the control plane of your AI factory" | GB p.7 |
| FA-B05 | "one platform", "centrally managed", "unifying all the AI Pilots" (buyers' own words); "control plane" and "control center" appear 0 times in buyer text | BL section 8 |

---

## Conflicts (rulings of 3 Dec 2026 applied; see DECISIONS.md)

1. **What MagnaFABRIC is.** CTX: "AI backend: one control plane and catalogue for models, data and policies". PVP s.2: "one governed way to use models, data and tools, and runs it on the right GPU". GB p.7: "Sovereign AI fabric and runtime: private model repository, gateway, policy, and operations, the control plane of your AI factory". GB p.3 also presents multi-tenant orchestration and isolation under MagnaFABRIC. FSP (Confidential) adds further roles not shown in any customer-facing source. Open.
2. **Who buys it.** CTX: CTO, infrastructure lead (enterprise). GB and FSP: written for the owner of the hardware (estate owner, operator). One product, two buyers, or two motions? Open.
3. **First step.** CTX names a "catalogue pilot" and "sovereign catalogue pilot"; no source in this folder describes it (scope, length, cost, free or paid). Open.
4. **Old name.** CTX Open questions: the website still lists MagnaFUSION; outreach uses MagnaFABRIC and does not link to that page. Open (the domain in copy is magna.ai, ruling 10).
5. **Product name spelling.** PVP: "MagnaFabric"; GB and CTX: "MagnaFABRIC". Open (no ruling; the brand guide's form is "MagnaFABRIC").
6. **Overlap with MagnaVERSE.** MV v1.8 (see `magnaverse.md`) gives MagnaVERSE a model gateway, routing and cost per request ("Five checkpoints"). GB p.7 gives the gateway and policy to MagnaFABRIC. Which product owns the gateway in copy? Open.
7. **Company description (company-level).** GB p.2 and p.7 describe ownership and the NVIDIA relationship differently from the approved JV wording. Copy keeps the CTX wording. **Resolved 3 Dec:** keep the joint-venture line (ruling 5).

---

## Raw claims draft (claims only: no subjects, no greetings)

Built only from `approved` and `capability only` lines.

1. Every application gets one governed way to use your models, data and tools. [FA-M01]
2. Each request is registered, admitted and metered, so the cost of an answer is known. [FA-M03, FA-M05, FA-O01]
3. Your teams, your partners and Magna build on the same governed catalogue. [FA-M06, FA-M04]
4. It runs on the hardware you already own, and on-premises, in a sovereign cloud or fully air-gapped. [FA-M10, FA-M15]
5. Several tenants can share one estate, each with the isolation its policy demands, chosen per reservation. [FA-M09, FA-M11, FA-M12]
6. Every reservation leaves an audit record of the isolation class, the resources and the timestamps. [FA-X02, FA-O04]
7. The operator sees capacity and health, never content. [FA-M14]
8. When you are ready, the same servers can join the exchange and sell spare capacity. [FA-O06]
9. Magna is a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA. [FA-P01]

## Suggested mechanism line (decided 3 Dec 2026: Option A approved; see the top of this file)

- **Option A:** "One governed catalogue that every application uses for models, data and tools, with every request metered, so you know what each answer costs."
  Traced to: FA-M01 (PVP s.2), FA-M03, FA-M05 and FA-M06 (PVP s.19).
- **Option B:** "Isolation chosen per reservation and written into an audit record, so several tenants can share one estate and you can prove they stayed apart."
  Traced to: FA-M11 and FA-M12 (GB p.3, p.4), FA-X02 (GB p.4), FA-T03 (GB p.3).

Option A fits the CTX buyer (CTO, fragmented stack). Option B fits operators and shared government platforms, and overlaps with MagnaGRID: pick it only if Conflict 2 is settled that way.
