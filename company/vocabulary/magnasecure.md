# Vocabulary File: MagnaSECURE

**Status: approved by Minal, 3 Dec 2026 (see DECISIONS.md); lines marked internal stay out of outreach**

**Approved mechanism line (Minal, 3 Dec 2026):** "One company policy that follows each AI app from the first prompt to production, with evidence for every decision."

**Ruling 22 (3 Dec 2026):** pitch only what is sold today, AI app and agent security (scanners, guard, red-team gate). The multi-vendor security fabric and the shadow SOC stay out; lines from the internal sales draft stay internal.

- **Built:** 2 Dec 2026, following `skills/schwartz-copywriter/SKILL.md` (sections 1, 2, 8, 9).
- **Rules applied:** `company/context.md` (proof list, NEVER rules, offers, "Internal only").
- **Sources read in full, front to back:**

| Id | File | Version / date | Folder | Notes |
|---|---|---|---|---|
| **S15** | MagnaSecure_Value_Proposition_Sales_v15.pptx ("Sovereign AI application and agent security") | v15; modified 12 Sep 2026; 4 slides | `04_Services_and_Products/17_MagnaSecure/GTM` | The newest MagnaSECURE sales deck. Not marked internal |
| **SD** | MagnaSecure_Sales_Draft.pdf ("MagnaSECURE, internal sales draft: a sales bible for Saudi Arabia and the GCC") | "Draft for discussion, September 2026"; modified 13 Sep 2026; 14 slides | same | Marked "INTERNAL SALES DRAFT". Lines that repeat S15 are cited to S15; lines found only in SD are `internal` and redacted. The .pptx twin was not read |
| **PVP** | 01_Magna_Value_Propositions_template.pptx | "September 2026"; modified 29 Sep 2026 | `04_Services_and_Products/16_Product portfolio` | Template; filled for MagnaSECURE on s.2 and s.55 only |
| **GB** | 202610_Magna_AI_MagnaGRID_Brochure.pdf | "Solution brief · October 2026" | `04_Services_and_Products/14_MagnaGrid/02_Brouchure` | p.7 defines MagnaSECURE in the stack table |
| **DS** | Magnaverse_Datasheet.pdf | modified 22 Jul 2026 | `04_Services_and_Products/03_MagnaVerse/03_MagnaVERSE GTM/03_Datasheets` | Describes the same AI Guard, Model Scanner and Skill Scanner controls inside MagnaVERSE |
| **BL** | company/vocabulary/buyer-language.md | draft, 2 Dec 2026 | repo | Cross-check only (read, not edited) |
| **CTX** | company/context.md | synced 12 Nov, rulings 13 Nov, subjects 2 Dec 2026 | repo | The rules file |

**Skipped on purpose:** `MagnaSECURE_Feature-Overview_EN (1).xlsx` (21 Sep 2026; a feature map against a partner's product catalogue, partner-specific), `PRD/MagnaSECURE Product Requirements Document.pdf` (21 Sep 2026) and `PRD/Magna-AI-Security-Workspace-Vision-and-Product-Definition.docx` (16 Sep 2026): requirements and vision, not sales material. Vendor folders `06_Trend Prices` (price lists), `07_Veptr`, `08_CleanStart`, `09_Summary of security products`, `10_txone`, `11_VicOne`, `12_V1SPC`: partner and vendor material, NEVER list.

**Marks:** `approved` = on the context.md proof list, or a plain capability Magna can state · `capability only` = true capability, phrase it as one, never as a result or a customer story · `internal, never in outreach` = deal values, customer, partner, vendor or competitor names, pipeline figures, prices, roadmap timings, anything on a NEVER list, and lines found only in the internal sales draft.

**Editing notes:** quotes are exact or very close; the source's em dashes are replaced with commas or colons. Source spelling is kept inside quotes; my own text is British English.

---

## 1. Mechanisms (how it works)

| Id | Line | Source | Mark |
|---|---|---|---|
| SE-M01 | "One protection path from everyday use to production: Company policy follows the work as AI moves from exploration into live use" | S15 s.2 | capability only |
| SE-M02 | Four stages: "1 Explore: Everyday builders: AI Guard, Skill Scanner: Safe prompts and downloaded tools" · "2 Build: Engineering teams: Static Model + Skill Scanners: Check the assets used to create AI apps" · "3 Test + Ship: Delivery pipeline: Dynamic Scanner, Policy gate: Automated LLM red teaming before every release" · "4 Run: Apps and agents: AI Guard, Tool visibility: Enforce rules during live interactions" | S15 s.2 | capability only |
| SE-M03 | "One company policy: Approved AI assets · Data protection rules · Risk thresholds · Tool permissions" | S15 s.2 | capability only |
| SE-M04 | "Every scan, test, decision, and exception produces evidence that security and engineering can use." | S15 s.2 | capability only |
| SE-M05 | "Teams move faster because protection travels with the application." | S15 s.2 | capability only |
| SE-M06 | Current product: "Model + skill scanning · Dynamic LLM testing · Runtime AI Guard" | S15 s.3 | capability only |
| SE-M07 | Advantage: "Security that fits the engineering workflow: 01 Static model and skill scanning · 02 CI/CD policy gates · 03 APIs for internal platforms · 04 Customer-specific policies and scanners" | S15 s.3 | capability only (the same slide names two competitors: never quote the comparison) |
| SE-M08 | "MagnaSecure protects employees, engineers, and autonomous agents inside customer-controlled environments as ideas move into production." | S15 s.1 | capability only |
| SE-M09 | "Model Scanner: Every model is scanned for backdoors, malicious code, and supply-chain risk before it's made available" | DS p.2 | capability only (stated for MagnaVERSE; same control) |
| SE-M10 | "Skill Scanner: Every uploaded skill is automatically scanned for malicious patterns before it goes live: critical findings block the upload, high-severity findings are quarantined for admin review." | DS p.2 | capability only |
| SE-M11 | "AI Guard: Confidence to deploy sensitive or regulated workloads, with policy controls and content flagging by category." | DS p.2 | capability only |
| SE-M12 | Long-term vision: "Omni-domain security, governed by orchestration: One AI operating layer over your existing security tools, data and workflows: Specialized agents investigate, coordinate, and execute under governed human control" | PVP s.55 | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out) |
| SE-M13 | Vision stages: "Detect: Sees the signal early · Investigate: Builds the case · Hunt: Finds what hides · Respond: Acts, with a human approving · Assure: Proves the controls hold" | PVP s.55 | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out) |
| SE-M14 | "One fabric over your tools: Connects the security products, data, and workflows you already run" · "Governed human control: Every live change needs approval and lands in the evidence record" | PVP s.55 | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out) |
| SE-M15 | "MagnaSECURE: AI security, safety, and trust: model and agent screening, guardrails, zero trust access, and immutable audit across every layer" | GB p.7 | capability only (the same line continues "powered by Trend Micro": drop it; "secured by Trend Micro" is the allowed form, ruling 7) |
| SE-M16 | "MagnaSecure: Protects every layer from the SOC to the AI supply chain, OT and devices" | PVP s.2 | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out) |
| SE-M17 | [confidential: not copied here; see the source slide] | PVP s.55; S15 s.4; SD s.9, s.14 | internal, never in outreach (orchestrated vendor and partner list; TrendAI, TxOne, VicOne, CleanStart and Veptr are on the NEVER list) |
| SE-M18 | [confidential: not copied here; see the source slide] | SD s.4 | internal, never in outreach (plain-language definitions of the four controls; internal draft) |
| SE-M19 | [confidential: not copied here; see the source slide] | SD s.11 to s.13 | internal, never in outreach (security-fabric case lifecycle and agent controls; internal draft, vision) |

## 2. Outcomes (the bundle of do's)

| Id | Line | Source | Mark |
|---|---|---|---|
| SE-O01 | "Everyday builders: Explore new AI tools safely: Freedom to learn and create within clear company rules" | S15 s.1 | capability only |
| SE-O02 | "Engineering teams: Build, test, and ship with confidence: Automated checks follow the application into production" | S15 s.1 | capability only |
| SE-O03 | "Security leaders: Set policy once and keep evidence: Visibility without forcing teams into slower workflows" | S15 s.1 | capability only |
| SE-O04 | "Fearless AI innovation, protected from first experiment to production" | S15 s.1 | capability only ("fearless" is close to the fear register CTX avoids: prefer the plain second half) |
| SE-O05 | [confidential: not copied here; see the source slide] | SD s.5, s.8 | internal, never in outreach (business-result and best-fit lines; internal draft) |

## 3. Proof

| Id | Line | Source | Mark |
|---|---|---|---|
| SE-P01 | "Joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA" | CTX proof list | approved (use CTX wording exactly; kept, ruling 5) |
| SE-P02 | Capability sentences such as "Magna builds and operates sovereign AI factories" | CTX proof list | approved |
| SE-P03 | [confidential: not copied here; see the source slide] | S15 s.3; SD s.2, s.6, s.7 | internal, never in outreach (competitor names and a competitive scoring table; NEVER 1 and 2) |
| SE-P04 | [confidential: not copied here; see the source slide] | SD s.8 | internal, never in outreach (list of proof sales still needs: useful guardrail, there is no MagnaSECURE reference yet) |

## 4. Buyer triggers

| Id | Line | Source | Mark |
|---|---|---|---|
| SE-T01 | "The problem: AI adoption is spreading faster than security can assess unknown tools, data exposure, and agent actions." | S15 s.1 | capability only |
| SE-T02 | Buyer: "CISO / Chief Risk Officer"; champions: "AI platform, application security, and SOC leaders" | S15 s.1 | capability only (matches CTX persona 3 and the CISO register) |
| SE-T03 | CTX: signals "SOC modernisation, audit pressure, vendor consolidation"; buyer "CISO, security ops, risk"; entry point "Security governance review or shadow SOC" | CTX "What we sell" | approved for the signals, buyer and the security governance review; the shadow SOC stays out (ruling 22) |
| SE-T04 | Regulation-driven signals for risk personas: "SAMA, CBUAE, MAS, NCA, PDPL, POPIA, AI governance rules" | CTX Personas | approved |
| SE-T05 | NCA draft AI Cybersecurity Guidelines (AICG-1:2026): four domains "cybersecurity governance, cybersecurity defense, cybersecurity resilience, and third-party cybersecurity"; in scope "generative AI and agentic AI" | BL section on regulators (NCA text) | regulator text (check status on the send date) |
| SE-T06 | [confidential: not copied here; see the source slide] | SD s.3 | internal, never in outreach (Saudi regulatory points and the first-call trigger; internal draft) |
| SE-T07 | Buyers' words: security sign-off is a gate ("awaiting cybersecurity feedback after commercial discussions"); "NCA ECC posture assessment", "SOC", "agentic SIEM", "AI security governance" | BL P7, P8, section 8 | buyer phrase ([S] seller notes) |

## 5. First steps

| Id | Line | Source | Mark |
|---|---|---|---|
| SE-F01 | Offer D (exact): "a free AI security governance review: a gap assessment against your regulator's AI and data rules" (CISO, CRO, compliance and regulation-driven signals only) | CTX Offers | approved |
| SE-F02 | Offer by buyer: "CISO or CRO → security governance review (D) or MagnaSECURE in shadow mode" | CTX Offers | approved for the security governance review (D); shadow mode stays out (ruling 22) |
| SE-F03 | Other real first step: "MagnaSECURE in shadow mode alongside the current SOC" | CTX Offers | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out); removed from context.md on 3 Dec |
| SE-F04 | [confidential: not copied here; see the source slide] | SD s.4, s.10 | internal, never in outreach (proposed entry engagements, sales play and first-call qualification questions; internal draft) |

## 6. Objections and answers

| Id | Objection (source wording) | Answer (source wording) | Source | Mark |
|---|---|---|---|---|
| SE-X01 | "Will security slow my teams down?" (implied by S15 s.1) | "Visibility without forcing teams into slower workflows" · "Teams move faster because protection travels with the application." | S15 s.1, s.2 | capability only |
| SE-X02 | "We already have a security vendor." (implied by PVP s.55) | Vision only: "One fabric over your tools: Connects the security products, data, and workflows you already run" | PVP s.55 | internal, never in outreach (ruling 22: pitch only what is sold today; the security fabric and shadow SOC stay out) |
| SE-X03 | [confidential: not copied here; see the source slide] | [confidential: not copied here; see the source slide] | SD s.7 | internal, never in outreach (how to answer two named competitors) |
| SE-X04 | "Who have you done this for?" | Hand the thread to Minal; do not answer | CTX NEVER section | approved (rule) |

## 7. Buyer phrases (the sources' words for the buyer's situation)

| Id | Phrase | Source |
|---|---|---|
| SE-B01 | "AI adoption is spreading faster than security can assess unknown tools, data exposure, and agent actions." | S15 s.1 |
| SE-B02 | "Set policy once and keep evidence" | S15 s.1 |
| SE-B03 | "Freedom to learn and create within clear company rules" | S15 s.1 |
| SE-B04 | "Automated checks follow the application into production" | S15 s.1 |
| SE-B05 | "Company policy follows the work" | S15 s.2 |
| SE-B06 | "awaiting cybersecurity feedback" · "security and infrastructure, not AI" · "NCA ECC posture assessment" | BL P7, P8, section 8 |

---

## Conflicts (rulings of 3 Dec 2026 applied; see DECISIONS.md)

1. **What MagnaSECURE is today.** CTX: "AI security fabric orchestrating multi-vendor tools across IT, OT and edge". S15 (Sep): today it is "Sovereign AI application and agent security" (AI Guard, Model Scanner, Skill Scanner, Dynamic Scanner); the multi-vendor security fabric is a "Long-term vision" with a phased roadmap (S15 s.4, SD s.9). PVP s.55 and GB p.7 describe the fabric without saying it is future. Copy that pitches the fabric as live would claim an undelivered capability. **Resolved 3 Dec:** pitch AI app and agent security (scanners, guard, red-team gate); the fabric and shadow SOC stay out (ruling 22).
2. **Shadow mode first step.** CTX offers "MagnaSECURE in shadow mode alongside the current SOC". S15 puts the read-only analyst in roadmap phase 1. Is shadow mode available now? **Resolved 3 Dec:** stays out of outreach (ruling 22).
3. **Product boundaries.** DS (Jul) lists AI Guard, Model Scanner and Skill Scanner as MagnaVERSE features. S15 sells the same controls as MagnaSECURE. Is it one product sold twice, or MagnaSECURE embedded in MagnaVERSE? Open.
4. **Who powers it.** GB p.7: "powered by Trend Micro". S15 and PVP show orchestration of several vendors, including names on the NEVER list. Copy may name Trend Micro only as a parent in the approved JV wording. **Resolved 3 Dec:** "secured by Trend Micro" may be used and the joint-venture line stays (rulings 5, 7); TrendAI, Trend Vision One and every other vendor name stay out.
5. **Buyer.** CTX: "CISO, security ops, risk". S15: economic buyer "CISO / Chief Risk Officer", champions in AI platform, application security and SOC. Consistent, but CTX's entry point (security governance review) is a service, not the product: which leads? Open (the review, offer D, stays the first step).
6. **Product name spelling.** S15 and PVP: "MagnaSecure"; CTX and GB: "MagnaSECURE". Open (no ruling; the brand guide's form is "MagnaSECURE").
7. **Internal draft.** Several of the strongest buyer-facing lines (the first-call trigger, qualification questions, plain definitions of the four controls) exist only in the internal sales draft (SD). Can Minal release any of them for use? **Resolved 3 Dec:** no, internal sales-draft lines stay internal (ruling 22).

---

## Raw claims draft (claims only: no subjects, no greetings)

Built only from `approved` and `capability only` lines, current product only (no vision lines).

1. One company policy follows each AI app from the first experiment to production. [SE-M01, SE-M03]
2. Models and agent skills are scanned before they run. [SE-M02, SE-M09, SE-M10]
3. Every release passes an automated red-team test and a policy gate in the delivery pipeline. [SE-M02, SE-M07]
4. Prompts, responses and tool calls are checked against your rules while apps and agents run. [SE-M02, SE-M06, SE-M11]
5. Every scan, test, decision and exception leaves evidence your security and engineering teams can use. [SE-M04]
6. Your teams keep moving, because the checks travel with the application instead of adding a review queue. [SE-M05, SE-X01]
7. It runs inside environments you control. [SE-M08]
8. The first step is a free AI security governance review: a gap assessment against your regulator's AI and data rules. [SE-F01]
9. Magna is a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA. [SE-P01]

## Suggested mechanism line (decided 3 Dec 2026: Option A approved; see the top of this file)

- **Option A:** "One company policy that follows each AI app from the first prompt to production, with evidence for every decision."
  Traced to: SE-M01, SE-M03 and SE-M04 (S15 s.2), SE-O03 (S15 s.1).
- **Option B:** "Models and agent skills are scanned before they run, and every release passes an automated red-team gate."
  Traced to: SE-M02 and SE-M07 (S15 s.2, s.3), SE-M09 and SE-M10 (DS p.2).

Both describe the current product only. The security-fabric line (SE-M12) stays out of outreach (ruling 22).
