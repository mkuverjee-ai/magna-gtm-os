# Vocabulary File: MagnaGRID

**Status: approved by Minal, 3 Dec 2026 (see DECISIONS.md); lines marked internal stay out of outreach**

**Approved mechanism line (Minal, 3 Dec 2026):** "Only the deal crosses the exchange: the work, the models and the data stay on your machines, in your country."

- **Built:** 2 Dec 2026, following `skills/schwartz-copywriter/SKILL.md` (sections 1, 2, 8, 9).
- **Rules applied:** `company/context.md` (proof list, NEVER rules, offers, "Internal only").
- **Sources read in full, front to back:**

| Id | File | Version / date | Folder | Notes |
|---|---|---|---|---|
| **GB** | 202610_Magna_AI_MagnaGRID_Brochure.pdf ("MagnaFABRIC / MagnaGRID: Orchestrate your multi-node compute") | "Solution brief · October 2026"; modified 14 Oct 2026; 7 pages | `04_Services_and_Products/14_MagnaGrid/02_Brouchure` | Customer-facing. Covers MagnaFABRIC and MagnaGRID together. The .docx twin and the Aug 2026 v01 in `99_Archive` were not read (older or identical) |
| **GSD** | 202610_Magna_AI_MagnaGRID_Supplier_Datasheet.pdf ("GPU fleet requirements") | "Last Updated: Oct 2026"; modified 14 Oct 2026; 2 pages | same | Customer-facing, written for suppliers (GPU owners) |
| **PVP** | 01_Magna_Value_Propositions_template.pptx ("Value propositions, Magna product portfolio") | "September 2026"; modified 29 Sep 2026; 76 slides | `04_Services_and_Products/16_Product portfolio` | A template: most slides are unfilled placeholders. Filled for MagnaGRID: s.2 (portfolio line) and s.31 (how it works) |
| **BL** | company/vocabulary/buyer-language.md | draft, 2 Dec 2026 | repo | Cross-check only (read, not edited) |
| **CTX** | company/context.md | synced 12 Nov, rulings 13 Nov, subjects 2 Dec 2026 | repo | The rules file |

**Skipped on purpose:** `03_Internal proposal/MagnaGRID_AI_Factory_Proposal_vDRAFT.pptx` (Sep 2026, internal proposal, draft), `01_PRD/MagnaGRID-Product-Requirements-Document.docx` and `MagnaGRID-Strategy-Presentation.pptx` (requirements and strategy, not sales material; the sister strategy decks in this folder tree are marked Confidential), `01_PRD/99_OBSOLETE` (obsolete), `15_MagnaFabric/MagnaGRID-and-MagnaFABRIC-Development-Strategy.pptx` (Sep 2026, written for the delivery teams).

**Marks:** `approved` = on the context.md proof list, or a plain capability Magna can state · `capability only` = true capability, phrase it as one, never as a result or a customer story · `internal, never in outreach` = deal values, customer, partner, vendor or project names, pipeline figures, prices, fees, contract terms, unsourced market figures, anything on a NEVER list.

**Editing notes:** quotes are exact or very close; the source's em dashes are replaced with commas or colons, and its spaced-out headings are closed up. Source spelling is kept inside quotes (American "monetize", "center"); my own text is British English.

---

## 1. Mechanisms (how it works)

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-M01 | "Only deals go through MagnaGRID, never the work or the data" | PVP s.31 | capability only |
| GR-M02 | "MagnaGrid brokers the deal, the work and the data stay in country" | PVP s.31 (title) | capability only |
| GR-M03 | Three steps: "Finds the capacity: Matches the request against listed offers" · "Books the deal: Payment becomes a voucher for a lease" · "Bills it locally: Invoice in local currency, local tax included" | PVP s.31 | capability only |
| GR-M04 | "The marketplace can cross borders, the workload never does" | PVP s.31 | capability only |
| GR-M05 | "List: Providers publish accelerators, models, and availability windows, each with the policy it carries." · "Match: We score every request on price, residency, service level, and isolation class, then show the reasons." · "Deliver: The node agent fences resources, deploys the workload, and reports health. Work never leaves the estate." · "Settle: Metering by the minute and by the token yields one invoice-grade record per reservation." | GB p.3 | capability only |
| GR-M06 | "MagnaGRID turns your estate into a scheduled, metered, and governed pool, and every server running MagnaFABRIC can join it." | GB p.3 | capability only |
| GR-M07 | "We treat isolation as a property of the reservation. Policy selects the class when a tenant claims capacity, the node agent enforces it, and we wipe and release the resources when the reservation ends." | GB p.3 | capability only |
| GR-M08 | Four isolation classes, one per reservation: "Hardware partition" · "Dedicated accelerator or node" · "Confidential compute" ("host administrators cannot read data or weights") · "Logical share, time-sliced" | GB p.4 | capability only (GB p.7 footnote: hardware partitioning and confidential compute need accelerators that support them) |
| GR-M09 | "Every reservation writes an immutable audit record covering class, resources, timestamps, and attestation where used. We anchor a daily fingerprint of the ledger, so any later alteration shows." | GB p.4 | capability only |
| GR-M10 | "The node agent that fences your tenants is the same one that publishes to the exchange. Run it private for as long as regulation or appetite requires" | GB p.6 | capability only |
| GR-M11 | "Matching runs on policy and score, counterparties stay masked until a trade clears, and the exchange holds no content." | GB p.6 | capability only |
| GR-M12 | "Work never leaves the supplier's estate, so models, data, and prompts stay where the accelerators are, and residency is a matching rule." | GB p.6 | capability only |
| GR-M13 | "The ledger can be sent for independent verification while the records stay inside the boundary." | GB p.6 | capability only |
| GR-M14 | "Outbound HTTPS from the node to the grid. No inbound ports are opened, and no public address is required." | GSD p.2 | capability only (technical replies) |
| GR-M15 | "Tiers apply per node, not per supplier, so one estate can mix all three." · "The tier describes what buyers can book from you, and what it can earn. It never decides whether you can join." | GSD p.1 | capability only |
| GR-M16 | "MagnaGRID: Distributed AI compute network: the exchange that lists, matches, delivers, and settles capacity across estates, with isolation and residency enforced per reservation." | GB p.7 | capability only |
| GR-M17 | "MagnaGRID: Pools GPU capacity into one exchange: capacity is booked and billed with no GPU sitting idle" | PVP s.2 | capability only ("no GPU sitting idle" is an absolute: soften to "so fewer GPUs sit idle") |

### Specifications (technical replies only)

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-S01 | Three tiers: "Great: development, evaluation, bursty work" · "Better: regulated tenants, booked weeks" · "Best: sovereign-grade, multi-node" | GSD p.1 | capability only |
| GR-S02 | Entry threshold: "Any data center or workstation accelerator with 24 GB or more, or a desktop system with 64 GB or more of unified memory." | GSD p.1 | capability only |
| GR-S03 | [confidential: not copied here; see the source slide] | GSD p.1 | internal, never in outreach (example accelerator list names third-party vendors' products) |
| GR-S04 | Baseline: "64-bit Linux ... Current accelerator driver and a container runtime" · "A heartbeat every minute; a node that misses three is withdrawn from matching until it returns." | GSD p.2 | capability only (the OS and runtime product names are for technical replies only) |
| GR-S05 | "Figures are the thresholds we assess at registration; where a node sits between tiers we place it in the lower one and tell you what would move it up." | GSD p.1 | capability only |

## 2. Outcomes (the bundle of do's)

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-O01 | "Monetize what sits idle. Turn the hours you already pay for into revenue." | GB p.5 | capability only (no earnings figure) |
| GR-O02 | "Fills spare capacity: Idle GPUs start earning" · "Data stays in country: The work never leaves" · "Runs the routed job: The job lands locally" | PVP s.31 | capability only |
| GR-O03 | "Publish the graphics processing units (GPUs) you are not using, or the tokens your models can serve, and let the exchange do the rest." | GB p.5 | capability only |
| GR-O04 | Two offerings: "GPU as a Service: Rent hardware for a time window" · "Inference and Agents: An agent runs the task on the grid" | PVP s.31 | capability only |
| GR-O05 | "Bring GPUs only: GPU-as-a-Service. You publish accelerator-hours in the windows you choose." · "Put the model on top: Inference-as-a-Service. You also serve models on your accelerators and publish them per million tokens. Buyers bring prompts, and you keep the stack." | GSD p.1 | capability only |
| GR-O06 | "Start private, open when ready." "Your tenants' isolation does not change, and only the list of buyers grows." | GB p.6 | capability only |
| GR-O07 | "Run many tenants on the infrastructure you already own, each with the isolation its policy demands, and account for every accelerator-hour." | GB p.3 | capability only |
| GR-O08 | "You keep ownership, set price bands and windows, and can withdraw capacity at the end of any reservation." | GSD p.2 | capability only |
| GR-O09 | "Compute as a Service (CaS): consumed now" and "Compute as a Future (CaF): a booked week" | GB p.5 | capability only (product mechanics; the price mechanics in the same table: see GR-X05) |
| GR-O10 | [confidential: not copied here; see the source slide] | GB p.5 | internal, never in outreach (third product form "to be explored at a later phase": roadmap, not a capability) |

## 3. Proof

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-P01 | "Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA" | CTX proof list | approved (use CTX wording exactly; kept, ruling 5) |
| GR-P02 | Capability sentences such as "Magna builds and operates sovereign AI factories" | CTX proof list | approved |
| GR-P03 | [confidential: not copied here; see the source slide] | GB p.2 | internal, never in outreach (ownership statement that differs from the approved JV wording; see Conflicts) |
| GR-P04 | [confidential: not copied here; see the source slide] | GB p.2 | internal, never in outreach (office locations list not in CTX; confirm first) |
| GR-P05 | [confidential: not copied here; see the source slide] | GB p.5 | internal, never in outreach (unsourced market sizing claim; also names hyperscalers as a group of buyers) |

## 4. Buyer triggers

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-T01 | Signals: "Compute monetisation, spare capacity"; buyer "DC operator, GPU supplier"; entry point "Capacity listing or demand posting" | CTX "What we sell" | approved |
| GR-T02 | "Compute demand: Ministries, enterprises and developers with a need for compute" · "Compute supply: Data centers list their available capacity and price per GPU" · "Supply and demand exist, but nothing matches them." | PVP s.31 | capability only |
| GR-T03 | "When one shared system serves several customers, customers and regulators expect you to show that Customer A, Customer B, and Customer C stay segregated on the accelerator, on the network, and in the audit trail" | GB p.3 | capability only (good problem line for regulated multi-tenant operators) |
| GR-T04 | "Run it private for as long as regulation or appetite requires" (trigger: an operator that cannot yet sell to outsiders) | GB p.6 | capability only |
| GR-T05 | ICP business model 5: "data-centre operators, regional and neo-cloud providers, telcos selling cloud, GPU owners, for MagnaGRID" | CTX ICP | approved |
| GR-T06 | Buyer-side demand in buyer words: "GPU infrastructure and hosted GPU capacity" (government research centre) · "GPUaaS" (telecom) | BL D15 and section 8 | buyer phrase ([S] seller notes) |

## 5. First steps

| Id | Line | Source | Mark |
|---|---|---|---|
| GR-F01 | Entry point: "Capacity listing or demand posting" | CTX "What we sell" | approved |
| GR-F02 | Other real first step: "MagnaGRID supply or demand listing" | CTX Offers | approved |
| GR-F03 | Offer by buyer: "minister or agency head → AI-factory site feasibility study (C) or MagnaGRID" | CTX Offers | approved |
| GR-F04 | "Live in four steps": "1 Install: The node agent runs on your estate ... with no change to hardware." · "2 Register: The agent inventories accelerators, memory, interconnect, and residency" · "3 Publish: Set price bands, availability windows, and isolation classes. Keep capacity private, or open it to the exchange." · "4 Trade: Matching, delivery, metering, and settlement run from the first reservation." | GB p.6; GSD p.2 | capability only (container product names: technical replies only) |
| GR-F05 | "Not sure where your estate lands? Send us the output of the node agent's inventory command, or a one-line description of each node type, and we will return the tier, what each tier can earn in your market, and the one or two changes that would move you up." | GSD p.2 | capability only (a strong, low-friction first step; "what each tier can earn" must not become a figure in copy) |

## 6. Objections and answers

| Id | Objection (source wording) | Answer (source wording) | Source | Mark |
|---|---|---|---|---|
| GR-X01 | "Hardware or logical isolation?" | "Both, as policy-selectable classes. We make hardware partitioning the default for regulated tenants, and we write the class chosen into the reservation." | GB p.4 | capability only |
| GR-X02 | "Only accelerators, or also network, storage, and management?" | "Each reservation carries its own network policy set, tenant-scoped storage, and role-based management access. The pool operator sees capacity and health, never content." | GB p.4 | capability only |
| GR-X03 | "Can you prove isolation was in place?" | "Every reservation writes an immutable audit record ... We anchor a daily fingerprint of the ledger, so any later alteration shows." | GB p.4 | capability only |
| GR-X04 | "Do we have to open our network?" (implied) | "No inbound ports are opened, and no public address is required." | GSD p.2 | capability only |
| GR-X05 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | GB p.5, GSD p.2 | internal, never in outreach (pricing mechanics, fee and payout terms: hand to Minal) |
| GR-X06 | "Who have you done this for?" | Hand the thread to Minal; do not answer | CTX NEVER section | approved (rule) |

## 7. Buyer phrases (the sources' words for the buyer's situation)

| Id | Phrase | Source |
|---|---|---|
| GR-B01 | "Supply and demand exist, but nothing matches them." | PVP s.31 |
| GR-B02 | "Idle GPUs start earning" | PVP s.31 |
| GR-B03 | "Turn the hours you already pay for into revenue." | GB p.5 |
| GR-B04 | "stay segregated on the accelerator, on the network, and in the audit trail" | GB p.3 |
| GR-B05 | "for as long as regulation or appetite requires" | GB p.6 |
| GR-B06 | "hosted GPU capacity", "GPUaaS", "GPU servers" (buyers name the hardware; "token" and "GPU-hour" appear 0 times in buyer text) | BL section 8 |
| GR-B07 | data-centre buyers say "offtake", "white space leasing", "MW", "Tier III DC" | BL section 8 |

---

## Conflicts (rulings of 3 Dec 2026 applied; see DECISIONS.md)

1. **Who owns what.** GB p.3 and p.7 put the node agent and isolation in MagnaFABRIC ("The MagnaGRID connector ships inside it"); PVP s.31 shows MagnaFabric beneath MagnaGRID. Is the supplier pitch MagnaGRID, MagnaFABRIC or both? CTX lists them as separate products with separate buyers. Open.
2. **Company description (company-level).** GB p.2 describes ownership and the NVIDIA relationship differently from the approved wording ("Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA"). GB p.7 also says "Backed by strategic collaborations with NVIDIA, Wistron, and Trend Micro". Copy must keep the CTX wording. **Resolved 3 Dec:** keep the joint-venture line (ruling 5).
3. **Office locations (company-level).** GB p.2 lists seven cities; CTX lists three HQs (Riyadh, Tokyo, Taipei). Not used until confirmed. Open.
4. **Idle claim.** PVP s.2: "no GPU sitting idle" (absolute). GB p.5: "Monetize what sits idle" (relative). Use the relative form. Open (not ruled; the relative form stays the safe one).
5. **Offer names.** PVP s.31: "GPU as a Service" and "Inference and Agents". GB p.5 and GSD: "GPU-as-a-Service" and "Inference-as-a-Service", plus CaS / CaF. Which names go in outreach? Open.
6. **Third product form.** GB p.5 lists a third compute form as "to be explored at a later phase". It is printed in a customer brochure but is not a current capability. Open (stays internal).
7. **Website domain.** GB and GSD print "www.magna.ai"; CTX says magnaai.com. **Resolved 3 Dec:** magna.ai (www.magna.ai) in copy (ruling 10).
8. **Product name.** PVP writes "MagnaGrid"; GB, GSD and CTX write "MagnaGRID". Open (no ruling; the brand guide's form is "MagnaGRID", see `company-proof-and-messaging.md` M06).

---

## Raw claims draft (claims only: no subjects, no greetings)

Built only from `approved` and `capability only` lines.

1. Only the deal goes through the exchange; the work and the data stay on your machines, in your country. [GR-M01, GR-M02, GR-M12]
2. You list idle GPU hours, or the tokens your models can serve, in the windows you choose. [GR-O03, GR-O05, GR-M05]
3. Each request is scored on price, residency, service level and isolation class, and the reasons are shown. [GR-M05]
4. Isolation is chosen per reservation, enforced on the node and wiped when the reservation ends. [GR-M07, GR-M08]
5. Every reservation leaves an immutable audit record, and any later change to the ledger shows. [GR-M09, GR-X03]
6. You can run it privately for your own tenants first, and open it to buyers only when you choose. [GR-M10, GR-O06]
7. Counterparties stay masked until a trade clears, and the exchange holds no content. [GR-M11]
8. Billing is local: invoice in local currency, local tax included. [GR-M03]
9. Nothing on the hardware changes, and no inbound port is opened. [GR-F04, GR-M14]
10. Send a one-line description of each node type and you get back the tier each one lands in and what would move it up. [GR-F05]
11. Magna is a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA. [GR-P01]

## Suggested mechanism line (decided 3 Dec 2026: Option A approved; see the top of this file)

- **Option A:** "Only the deal crosses the exchange: the work, the models and the data stay on your machines, in your country."
  Traced to: GR-M01 and GR-M04 (PVP s.31), GR-M12 (GB p.6), GR-M05 "Work never leaves the estate" (GB p.3).
- **Option B:** "List your idle GPU hours at your own price band; the exchange matches each request, meters it by the minute and settles to you."
  Traced to: GR-M05 (GB p.3), GR-F04 "Publish" (GB p.6), GR-O01 (GB p.5).

Option A answers the sovereignty objection first and suits government and regulated operators; Option B is the plainer money mechanism for neo-clouds and data-centre operators. Neither names a price, a fee or a customer.
