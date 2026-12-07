# Outbound Machine: copy-prompt audit, 7 Dec 2026

Read-only audit. Nothing in n8n, the data tables or the scheduled tasks was changed, saved or run.
Workflow NebhmhQF3J1YjmP5 ("Outbound Machine"), project VMz3etLKQWG9fjUc, plus the other copy paths it depends on.
Checked against: `company/context.md`, `skills/schwartz-copywriter/SKILL.md`, Breakthrough Advertising notes Part 2 sections 8-10 (Total Sincerity ruling, 7 Dec 2026), the Part 1 notes section 7 checklist, and the hashtag rule in `plays/gitex-uae-2026/campaigns/content/README.md`.
No prospect names, emails, credentials or partner names appear in this report. Rows are referred to by table and row id.

## 1. Where copy is really written

The n8n writer path is switched off:
- "④ Written here?" is hard-coded to `false`.
- "④ AI · write outreach copy", "④ Copy format", "⑨ AI · classify + draft reply" and "③ AI · score" are disabled.

The copy that goes out is written by Claude scheduled tasks:
- the writer, the replies task, the advisor, the Clay operator, and the signal scanner (which writes LinkedIn notes)

These tasks read three sources:
- `magna_messaging` (2VHl5nlYS4LMHRMG; the newest row per section and key is live)
- `hook_bank` (CAfDtTpYEoav2PUl)
- `outbound_knowledge_base` (QO4eCxoeFzDObSeh)

They write to `draft_inbox`, `reply_inbox` and `advice_inbox`, which n8n merges back.

**The writer prompt says "Where a playbook row conflicts with this prompt, the playbook row wins."** That means fixing the prompt alone is not enough. The `magna_messaging` rows are the real rulebook, and most of the contradictions sit in them.

Three paths send with no human review:
- ④c Build updates auto-approves web-form drafts that contain a booking link.
- Workflow ㉔ (nm2rpqtCDY7YEsgk) auto-sends Claude reply drafts and follow-ups for interested or question web-form leads.
- Workflow ㉗ (fSyekzNc9kA9AZzl) auto-sends fixed booking-link templates.

Any wrong line in the knowledge base or in the reply prompt therefore reaches a prospect unreviewed.

**Copy sources found: 33**
- 12 Outbound Machine nodes (4 of them disabled or dormant)
- 1 node in ㉗
- 5 Claude scheduled-task prompts
- 15 live rule rows in `magna_messaging`, `hook_bank` and `outbound_knowledge_base` that contradict a current rule

## 2. Priority list (would make sent copy wrong)

| # | Issue | Where | Fix |
|---|---|---|---|
| 1 | The live default style contradicts context.md on nearly every line (see the list below the table) | `magna_messaging` styles/default row 153 = "intro" → styles/intro row 163. The playbook row wins over the writer prompt. | Add a newer styles/default row with value `schwartz`. Add a newer styles/intro row: `RETIRED 7 Dec 2026: use styles/schwartz.` |
| 2 | "$50K" / "$50,000" price and the old offer name are still live in 9 places, including auto-sent answers | writer task; styles/routing 129; offers/trial_menu 85 (A); subjects/no_money_words 83; hard_rules/hooks 131; outbound_knowledge_base Q1; ⑰ Build campaign change; ⑰ Form descriptions; replies task ("a complimentary AI assessment"); signal scanner | Use one wording everywhere: `a free assessment: a workshop, a review of the AI systems you run today, and a costed plan`. Never a price. |
| 3 | MagnaFORGE tiers and specs and withdrawn offers are marked "SAFE FOR OUTREACH", and the writer is told to obey them (see the list below the table). No rule says offer F comes first. | kb/first_steps 95, kb/hardware 96, icp/products 88, offers/first_steps 24, products/suite 23, hook_bank P-008/P-009/P-010 | Add newer rows that keep only the approved MagnaFORGE line and mechanism, with offer F first (exact text in section 4). Retire P-008, P-009 and P-010. |
| 4 | Unapproved names and claims (see the list below the table) | proof/announced_deals 22, hard_rules/never_always 30, products/suite 23, icp/products 88, kb/products 92, kb/identity 91, styles/berman 108, followups rows 27/71, ④ Build copy brief | Mark proof/announced_deals INTERNAL ONLY. Drop the partner clause. Fix identity and counts. Write the use case as a capability with no outcome (section 4). |
| 5 | The new copy rules are missing from every writer prompt and row (see the list below the table) | writer, replies, Clay operator, styles/schwartz 171, signal scanner | Add one hard_rules row `copy_rules_7dec` (text in section 4). The writer already obeys every hard_rules row, so it picks it up with no prompt change. |

Detail for issue 1. The live default style:
- puts "$50K" in Touch 1 and "$50,000" in all three follow-ups
- opens "I hope you are well"
- says "My name is Minal, and I am reaching out from Magna AI"
- says "Magna AI is a <HQ> company" (Saudi, Taiwanese or Japanese)
- uses the "full platform suite" feature list
- uses the subject "Magna AI introduction for <Company>"
- opens a follow-up with "follow up on my note"
- uses the withdrawn shadow-mode use case

Detail for issue 3. The rows the writer obeys:
- name the tiers Core, Prime, Sentinel and Reactor
- offer an evaluation unit, the 1,152-GPU POD and MagnaSECURE shadow mode
- say "we start this week"

Detail for issue 4:
- named partners with deal values are allowed when "cited as Magna's announcements"
- "38 capabilities", "27 apps" and "six products" (there are seven product lines)
- the old tagline and the magnaai.com domain
- the identity reads "in partnership with" instead of "in strategic partnership with"
- the berman example implies customers
- follow-ups ask for the use case "with its outcome"
- the 1,700-case library count is passed to the writer

Detail for issue 5. Missing rules:
- mechanism line per product, and Redefinition, Mechanisation and Concentration (the old way always paired with the remedy)
- proof only from the approved list, placed where "who says so?" arises
- reinforcement and interweaving
- register change per touch
- teasers answered in the same email
- the "another brand" test and the read-aloud check
- understatement
- Total Sincerity limits
- no hashtags in email
- the MagnaFORGE rule

Also fix (consistency):
- **Meeting ask.** The rule is a 20-minute conversation. The rows and nodes say other things: 15 in blount 107, useproof 128 and ㉒ ooo; 30 in the writer fu2, berman 108 and ⑦'s injected fu2 line.
- **Sign-off.** register/senior_exec 3 and structure/email_layout 78 say "Best," then "Minal". The writer says "Thanks," with nothing after it.
- **Subject rules.** subjects/rules 168 and hard_rules/subject_options 133 allow "a brand option naming Magna AI", plus a "Magna AI: …" banking example. This conflicts with "never the product" and with the Part 1 rule that no product name goes in the subject below product-aware.
- **Touch 1 word count.** kb/method_cold_email 105 says 25-75 words. The writer says 40-90 or the style's own count. context.md and length/targets say 80-150.

Security (not copy, but found on the way):
- **A brain webhook token is in plain text** in "⑪ Check token + allowed changes" and in several scheduled-task prompts: Hook harvester, Delivery test checker, Coach and the signal scanner.
- **The Clay webhook secret** is in plain text in the signal scanner prompt.
- **The signature fallback** in ㉔ "Build reply" hard-codes a personal phone number and email.

Rotate the token and the secret, and move them into n8n credentials or variables. Values are not reproduced here.

## 3. Per-node tables

### 3a. Outbound Machine (NebhmhQF3J1YjmP5)

| Node | What it does | Rules covered | Missing or contradicting (prompt line quoted) | Proposed exact text |
|---|---|---|---|---|
| ④ AI · write outreach copy (DISABLED) | gpt-5 chain writing Touch 1 A/B/C, 3 follow-ups and LinkedIn copy | No "I hope you are well"; "Thanks," with nothing after; subjects carry no product, price or money; no outcome numbers; no named peers; banned hype words; no bullets | "THE OFFER: \"a free AI assessment worth $50K\" appears ONLY in follow-up 2" · "the only allowed formulation is \"a joint venture of Trend Micro and Wistron, in partnership with NVIDIA\"" · "ask whether a 30-minute call would be useful" · "Blount style asks for a 15-minute call". No mechanism, no proof list, no MagnaFORGE rule, no Total Sincerity, no hashtag rule. | Dormant, so fix only if it is re-enabled. Replace the offer paragraph with: `THE OFFER: in follow-up 2 only, once: the lead's offer from the brief (default "a free assessment: a workshop, a review of the AI systems you run today, and a costed plan"; MagnaFORGE: offer F). Never a price.` Identity: `"a joint venture of Trend Micro and Wistron, in strategic partnership with NVIDIA"`. Both asks: `a 20-minute conversation`. Append: `Also obey hard_rules/copy_rules_7dec.` |
| ④ Build copy brief (dormant) | Builds the writer brief: research, styles, use cases, hooks, subject options | Pain, use-case and proof chosen per lead; use cases framed as capabilities | `${lib.length}-entry Magna use-case library` (the 1,700 count is internal) · subject option 4: "a brand option that names Magna AI, for example \"magna ai for <their company>?\"" · "The Berman version carries the 30-minute ask" · hook proofs are "the ONLY capability claims allowed beyond the use cases" (the list includes P-008/9/10) | Replace the count with `Magna use-case library (never state its size)`. Drop subject option 4, or make it `4) product-aware leads only: a brand option`. `The Berman version carries the 20-minute ask.` |
| ④ Messaging decision (orphaned, no connections) | Old subject and style picker | none | SUBJ brand = "a brand line that names Magna AI" | Delete the node, or make the same change as subject option 4 above. |
| ④ Copy format (DISABLED) | Formats the writer output | n/a | none | none |
| ⑨ AI · classify + draft reply (DISABLED) | Old reply drafter | Classifies intent | No offer wording, proof list or pricing rule | If re-enabled, add: `Offer only the role's offer from hard_rules/copy_rules_7dec; never a price, even if the knowledge base has one.` |
| ⑰ advise · prompt | Builds the next-step advice brief (the same brief now runs in the Claude advisor task) | Approved first steps; no invented facts | Proof (2) "995+ AI use cases across 34 verticals" merges two separate proof points. It recommends Belfort and Robbins closers (high-pressure register). | `(2) 995+ use cases (3) 34 verticals`. Replace the closer list with `close in an understated register: one plain ask, no pressure.` |
| ⑦ Instantly · add lead to campaign (ACTIVE) | Pushes copy to Instantly and injects the booking line into fu2 | Puts the link on its own line | "Alternatively, you can book a 30-minute slot here:" | `If it is easier, 20 minutes can be booked here:` |
| ⑰ Build campaign change (ACTIVE) | Default fields for new campaigns | none | `out.offer = 'a free AI assessment worth $50K'` | `out.offer = 'a free assessment: a workshop, a review of the AI systems you run today, and a costed plan'` |
| ⑰ Form · edit a campaign description | Dashboard help text | none | "The offer stays the free AI assessment worth $50K" | `The default offer is the free assessment (workshop, review of current AI systems, costed plan). No price.` |
| ⑰ Form · edit a draft description | Dashboard help text | none | "No $50K offer in Touch 1 (it is in follow-up 2)" | `No offer in Touch 1; it goes in follow-up 2.` |
| ㉒ ooo · build (trigger DISABLED) | Writes the referral email after an out-of-office reply | Short and polite | "Write a short, polite request for a 15-minute meeting"; pins the blount style | `...request for a 20-minute conversation`; pin `schwartz`. |
| ④c Build updates (ACTIVE) | Merges `draft_inbox`; auto-approves web-form drafts | n/a | `auto = isWebForm(l) && !HOLD && /calendly\.com|booking/` sends unreviewed | Add `&& !/\$\s?\d|50K|50,000|shadow mode|Core|Prime|Sentinel|Reactor|#/i.test(body)` to the auto condition, so drafts that break the rules drop back to review. |

### 3b. Auto-send booking link (fSyekzNc9kA9AZzl)

| Node | What it does | Rules covered | Missing or contradicting | Proposed exact text |
|---|---|---|---|---|
| Pick | Fixed templates for web-form demo requests and positive replies | Short; one ask; link | "...\n\nThanks,\nMinal": a name after "Thanks," gives a double signature. The subject "Your Magna AI demo" is acceptable, because the reader is product-aware. | Remove `\nMinal` from both templates. |

### 3c. Claude scheduled-task prompts

| Task | What it does | Rules covered | Missing or contradicting (quoted) | Proposed exact text |
|---|---|---|---|---|
| SalesDRIVE writer (trig_01VVUnC4…, ENABLED) | Writes all Touch 1 and follow-up drafts | Greeting, sign-off, banned words, no peers, use cases as capabilities | "Where a playbook row conflicts with this prompt, the playbook row wins." (so issues 1-4 win) · "Every row in sections `hard_rules`, `subjects`, `register`, and in `kb` the keys `never_mention` and `first_steps`: obey them." (pulls in the MagnaFORGE tiers and "Best,") · "in partnership with NVIDIA" · "Offer: \"a free AI assessment worth $50K\" appears only in follow-up 2, exactly as that phrase" · "ask whether a 30-minute call would be useful" · subject "no product name" vs "4) a brand option naming Magna AI". Missing: all of issue 5. | Offer line: `Offer: in follow-up 2 only, once: the role's offer from context (CISO/CRO: D; CIO/CTO: F or catalogue pilot; any MagnaFORGE fit: F first; otherwise "a free assessment: a workshop, a review of the AI systems you run today, and a costed plan"). Never a price.` Identity: `in strategic partnership with NVIDIA`. fu2: `ask whether a 20-minute conversation would be useful`. Add after the conflict line: `Except: hard_rules/copy_rules_7dec and context.md rulings win over any older row.` |
| SalesDRIVE replies: Schwartz drafts and follow-ups (trig_01R3THHV…, ENABLED; feeds ㉔ auto-send) | Drafts replies and reply follow-ups | Schwartz stages, short, one ask | "the free first step \"a complimentary AI assessment\"" (not the 3 Dec wording) · "anything the knowledge base says word for word" (lets KB Q1 "$50K" through unreviewed) · no role offers (D, F), mechanism or Total Sincerity limits | Replace the offer line with: `the role's first step from copy_rules_7dec (default "a free assessment: a workshop, a review of the AI systems you run today, and a costed plan")`. After the KB line add: `but never a price or figure, a tier name, or a withdrawn offer, even if the knowledge base has one.` |
| Advisor cards (trig_01WQkFjY…) | Next-step cards for Minal | Approved first steps | "995+ AI use cases across 34 verticals"; first step "an AI assessment..." | `995+ use cases` and `34 verticals` as separate points; first step = the new default wording. |
| Clay operator (trig_0125hbx1…) | Writes the persona-led Touch 1 version P | useproof shape, persona voice | No mechanism, proof-list or offer rule. Low priority: Persona merge is inactive. | Add: `Obey hard_rules/copy_rules_7dec.` |
| Outbound signal scanner (trig_0127AKLD…, ENABLED) | Finds leads; writes LinkedIn connection notes for no-email executives | 200 characters, no pitch, no peers, identity says "strategic partnership" | "default: a free AI assessment worth $50K" (stale, though it does not write offers). Hashtags are not banned in li_note (a connection note is not a post). | `default: the free assessment in context.md`. Add to the LinkedIn note rule: `no hashtags.` |

Coach (trig_016Ti35G…) and Hook harvester are not writers. Coach knows the 3 Dec offer. Hook harvester has no MagnaFORGE filter, so it can re-propose tier lines. Add to Hook harvester: `Never propose a MagnaFORGE tier name, spec or figure, or a withdrawn offer, as a proof.`

### 3d. Live rule rows (`magna_messaging`, `hook_bank`, `outbound_knowledge_base`)

These tables are append-only, so each fix is a **new row with the same section and key**.

| Row | What it does | Rules covered | Missing or contradicting (quoted) | Proposed new row text |
|---|---|---|---|---|
| styles/default 153 | Chooses the default style | n/a | value "intro" | `schwartz` |
| styles/intro 163 | The live default style | none of the new rules | "I hope you are well." · "My name is Minal, and I am reaching out from Magna AI" · "Magna AI is a <HQ> company" · "Magna delivers the full platform suite…" · offer "worth $50K" in Touch 1, "$50,000" in follow-ups · subject "Magna AI introduction for <Company>" · "I wanted to follow up on my note introducing Magna AI" · "AI threat detection running in shadow mode beside your current SOC" | `RETIRED 7 Dec 2026: use styles/schwartz.` |
| styles/schwartz 171 | The correct style; the target default | Stages, sophistication, understated register, bans the intro lines | "The free AI assessment appears ONLY in follow-up 2" (old name). No mechanism table, Total Sincerity, MagnaFORGE or hashtag rule. | Change to `The free assessment (workshop, review, costed plan) appears ONLY in follow-up 2` and append `See hard_rules/copy_rules_7dec.` |
| styles/routing 129 | Routes leads to styles | n/a | "The $50K assessment offer NEVER appears in Touch 1" · "in partnership with NVIDIA" · tiers default to useproof | `The offer never appears in Touch 1.` · `in strategic partnership with NVIDIA` · default `schwartz` |
| styles/useproof 128, blount 107, berman 108, carnegie 146, relationship 147, straightline 148 | Alternative styles | Shapes | 15-minute ask (useproof, blount); "costs a fraction" (an unsupported claim); 30-minute ask (berman); "We work with bank security teams…" (implies customers); carnegie FU1 "offer a one-page outline" (an asset that may not exist); relationship "Say what we are not the right fit for" (no Total Sincerity limits); straightline "sharp, sure" (not understated) | All asks: `20-minute conversation`. berman example: `Teams in banking security often…`. Delete "costs a fraction" and the one-page outline. relationship: `…not the right fit for (Total Sincerity form A, once per sequence, see copy_rules_7dec)`. straightline: `calm, sure, understated`. |
| offers/trial_menu 85 | Offer menu | B-F | A = "a free AI assessment worth $50K…" · "never a price other than the $50K figure of offer A" | A = `a free assessment: a workshop, a review of the AI systems you run today, and a costed plan` · `never a price` |
| subjects/no_money_words 83 | Subject rule | No money in subjects | "The free AI assessment worth $50K stays in the email body" | `No offer or money words in subjects.` |
| hard_rules/hooks 131 | Hook rule | Hooks | "The offer stays in follow-up 2 only" (fine) | none |
| subjects/rules 168 + hard_rules/subject_options 133 | Subject menu | 2-6 words, no generic subjects | "4) a brand option naming Magna AI" · "'Magna AI: keeping [Bank]'s AI data inside [Country]'" | `4) product-aware leads only (inbound, booth, reply): may name Magna AI. Otherwise never a product or company name.` Delete the banking example. |
| register/senior_exec 3 + structure/email_layout 78 | Register and layout | n/a | "Close 'Best,' then 'Minal'" | `Close "Thanks," with nothing after it (until the Coach test of "Fearlessly," ends).` |
| kb/first_steps 95 (writer must obey) | First steps "SAFE FOR OUTREACH" | n/a | "Pick any one and we start this week" · MagnaSECURE shadow mode · "MagnaFORGE Core: order an office AI server evaluation unit — a Core 2 or Core 4" · Prime/Sentinel · Reactor "1,152-GPU POD" | `SAFE FOR OUTREACH. Default: a free assessment: a workshop, a review of the AI systems you run today, and a costed plan. MagnaFORGE: first a free sizing of the AI system your first production use case needs, on-premises and in-country (offer F). Others: offers B-E as in context.md. Never tier names, specs, figures, shadow mode, evaluation units or "we start this week".` |
| kb/hardware 96, icp/products 88, offers/first_steps 24, products/suite 23 | Product detail | n/a | full MagnaFORGE specs and tiers; "27 apps"; evaluation unit; shadow SOC; "SECURE AI Framework with 38 capabilities"; Reactor 1,152 GPUs | Each: `INTERNAL ONLY. For outreach, MagnaFORGE = "AI infrastructure from a single office server to a full AI factory, delivered with the software and security already on it." Mechanism: "One architecture from an office server to an AI factory, air-gap capable at every tier."` Drop "27 apps" (use "50+ apps", MagnaGALAXY only) and "38 capabilities". |
| kb/products 92 | Product list | n/a | "six products" | `seven product lines` (as context.md lists them, including MagnaGALAXY) |
| kb/identity 91 | Identity | Joint venture | "in partnership with NVIDIA" · "building the enterprise AI economy" · "Website magnaai.com" | `in strategic partnership with NVIDIA` · `From infrastructure to intelligence, building the sovereign AI ecosystem.` · `magna.ai` |
| proof/announced_deals 22 + hard_rules/never_always 30 | Proof | n/a | partner names with USD deal values, "cite only as Magna's own announcements" · "(plus Magna's own announced partners when cited as Magna's announcements)" | 22: `INTERNAL ONLY. Never in outreach.` 30: delete the bracketed clause. |
| followups/sequence 27 + template/followups 71 | Follow-up shape | New reason per touch | "use case … with the outcome it targets" / "with its outcome" | `use case named as a capability, no outcome or figure` |
| openers 10-17 | Opener bank | n/a | "Congratulations on [partnership]" can name a third party as context | none if the partner is the prospect's own news; keep. |
| kb/method_cold_email 105 | Method | n/a | 25-75 words | `Touch 1 80-150 words (context.md); follow-ups 25-50.` |
| hook_bank P-008 / P-009 / P-010 | Approved proofs | P-013 correct | P-008 "…shadow mode beside the current SOC…" (withdrawn) · P-009 "Turnkey AI servers… burn-tested" (beyond the approved line) · P-010 "A sovereign AI factory in a container… national scale" (tier description) | Retire all three. New proof: `AI infrastructure from a single office server to a full AI factory, delivered with the software and security already on it.` |
| outbound_knowledge_base Q1 (auto-sent via ㉔) | Web-form answer | n/a | "The first step we offer is a free AI assessment worth $50K." | `The first step we offer is a free assessment: a workshop, a review of the AI systems you run today, and a costed plan.` |
| hard_rules/web_form_answer 175 | Auto-sent answer rule | Answers from the KB | "word for word" | append: `Never a price, tier name, spec or withdrawn offer, even if the KB has one.` |

## 4. The one new rule row (covers issue 5)

Add as `magna_messaging` section `hard_rules`, key `copy_rules_7dec`. About 190 words. The writer, replies and Clay tasks already read every hard_rules row.

```
Mechanism: name the product's approved mechanism line (context.md), sold as a secondary promise; more mechanism the more aware the reader. Never another mechanism.
Old way vs new: contrast only with the remedy in the same or next sentence; never name a rival.
Proof: only from the approved list in context.md, placed where the reader would ask "who says so?". Never the use-case library size, partner names or deal values.
Join two points with "because" or "so". Each touch a new register (observation, question, offer, last note). Answer any teaser in the same email.
Understated: few adjectives, no superlatives. Read it aloud. If another brand could send it unchanged, rewrite it.
Total Sincerity: at most once per sequence; who it is not for, or a true limit already in context.md; never about security, quality, delivery or a customer; never invented.
No hashtags in email. #OwnYourAIValueChain goes on LinkedIn posts only.
MagnaFORGE: only the approved line and mechanism; no tier names, specs or figures; the first step is offer F.
Ask: a 20-minute conversation. Never a price.
```
