# GITEX Global 2026 · leads plan

Prepared 3 Dec 2026 for Minal; updated the same day with Minal's rulings (below). GITEX Global:
summit 7 Dec (Dubai World Trade Centre), expo 8-11 Dec (Dubai Exhibition Centre, Expo City Dubai);
Magna on the Trend Micro stand. Nothing was loaded, written to any system or sent. One paid step
has run: the Clay pilot Minal approved on 3 Dec (5 companies, 8 buyers, 8 work emails; see
`clay-pilot-report.md`). Everything else paid below is a proposal waiting for approval.

## Minal's rulings applied (3 Dec)

1. **Saudi Arabia excluded.** The 32 Saudi leads stay in the CSV with `load_flag = excluded_saudi`
   and must never be loaded.
2. **Released:** Ministry of Transport (Qatar) and Ministry of Finance Qatar are back in the list.
   Lead 740 (Ministry of Finance Qatar) was emailed on 27 Nov, so it carries
   `load_flag = wait_21_days (emailed 2026-11-27)`: by the 21-day rule it is not due again until
   18 Dec, after GITEX. Lead 363 (Ministry of Transport, Qatar) is loadable.
3. **Egyptian banks stay in** (12 banks, 51 Egypt leads in all).
4. **New track MagnaSECURE** for CISO, information security, cyber, risk and compliance titles: 88
   core leads. The earlier "other" group was 107, but 19 of those are CEOs, founders and one contact
   centre director, not CISO or risk; they stay in `other` with the `assessment` offer. Say if they
   should move too.
5. **`replace_draft = yes`** for the 83 core leads (plus 1 Saudi) with a touch 1 drafted for another
   campaign; `old_draft` records the old group (`signal-scanner:icp-list:<industry>`, draft method,
   and the campaign topic where there is one).
6. **`offer_variant`** and **`agentic_signal`** columns added (rules below).
7. **`signal_line`** added: the lead's own dated signal in one sentence from its research, empty when
   there is none.

## What is in the folder

| File | Rows | What it is |
|---|---|---|
| `contacts/gitex-machine-leads.csv` | 367 | SalesDRIVE leads: 335 core (334 loadable now + lead 740 waiting) and 32 `excluded_saudi` |
| `companies/gitex-public-companies.csv` | 56 | Organisations publicly named as exhibitor, speaker or partner at GITEX Global 2026 |
| `REGISTER.md` | | Source, date and method for both files |

CSV columns: lead_id, first_name, title, company, country, track, stage, stage_evidence, score,
last_emailed, signal_line, agentic_signal, offer_variant, replace_draft, old_draft, load_flag.

## 1. Core leads already in SalesDRIVE (335 people at 241 companies)

Selected from all 1,416 rows of `outbound_leads`; rules in `REGISTER.md`. 210 have never been
emailed; 122 were emailed before 12 Nov, or on 27 Nov for lead 740 (sequences of day 4, 9, 16 have
ended for all but lead 740); 3 sent only an out-of-office reply.

### By country and track

| Country | Total | MagnaVERSE | MagnaSECURE | MagnaFORGE | MagnaGALAXY | Other |
|---|---|---|---|---|---|---|
| UAE | 81 | 46 | 19 | 10 | 3 | 3 |
| Egypt | 51 | 26 | 13 | 7 | 2 | 3 |
| Nigeria | 42 | 16 | 11 | 12 | 1 | 2 |
| South Africa | 38 | 19 | 11 | 7 | 0 | 1 |
| Kenya | 31 | 17 | 8 | 4 | 0 | 2 |
| Qatar | 27 | 12 | 9 | 4 | 1 | 1 |
| Oman | 26 | 12 | 9 | 1 | 0 | 4 |
| Bahrain | 24 | 8 | 6 | 8 | 0 | 2 |
| Kuwait | 15 | 8 | 2 | 4 | 0 | 1 |
| **Total** | **335** | **164** | **88** | **57** | **7** | **19** |

No usable leads in Jordan, Morocco, Ghana, Ethiopia, Rwanda, Tanzania, Uganda, Côte d'Ivoire or
Senegal: the machine holds none for those countries. MagnaGALAXY is thin (7) because the machine holds
few COO, CHRO or digital-workplace titles.

### By track and awareness stage (schwartz-copywriter Mode 2)

| Track | 1 Unaware | 2 Problem-aware | 3 Solution-aware | 4 Product-aware | 5 Most aware |
|---|---|---|---|---|---|
| MagnaVERSE | 122 | 39 | 1 | 2 | 0 |
| MagnaSECURE | 62 | 26 | 0 | 0 | 0 |
| MagnaFORGE | 34 | 23 | 0 | 0 | 0 |
| MagnaGALAXY | 6 | 1 | 0 | 0 | 0 |
| Other | 11 | 5 | 1 | 2 | 0 |
| **Total** | **235** | **94** | **2** | **4** | **0** |

### By country and stage

| Country | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| UAE | 65 | 15 | 0 | 1 |
| Egypt | 35 | 16 | 0 | 0 |
| Nigeria | 10 | 32 | 0 | 0 |
| South Africa | 24 | 13 | 1 | 0 |
| Kenya | 21 | 9 | 1 | 0 |
| Qatar | 21 | 3 | 0 | 3 |
| Oman | 25 | 1 | 0 | 0 |
| Bahrain | 20 | 4 | 0 | 0 |
| Kuwait | 14 | 1 | 0 | 0 |

- Stage 2 = a dated signal from the lead's own record, written out in `signal_line` (news,
  regulation, executive change, data-centre move). Stage 3 = a published tender (ICT Authority Kenya,
  National Credit Regulator South Africa). Stage 4 = LEAP 2026 badge scans.
- **Change from the first version:** 39 leads (37 core, 2 Saudi) whose only "signal" was a campaign
  theme or a general market note (for example "UAE federal agentic target", "Black Hat MEA and GITEX
  this fortnight") were moved down to stage 1, as Mode 2 says to choose the lower stage when evidence
  is thin. Their `stage_evidence` names the campaign theme.
- Being emailed without replying was not counted as awareness.
- `signal_line` is filled for 96 core leads: exactly the stage 2 and 3 leads. Regulator moves (CBN data localisation, CBK AI guidance, SDAIA PDPL draft) count as the
  lead's signal because they apply to that company directly.

### By offer variant

| Track | Offer variant | Core leads |
|---|---|---|
| MagnaVERSE | E3a sizing (CIO or CTO title) | 42 |
| MagnaVERSE | E3b pilot (data or AI head with an agentic signal) | 1 |
| MagnaVERSE | E3c assessment (data or AI head without one: 24; any other title: 97) | 121 |
| MagnaFORGE | sizing | 57 |
| MagnaGALAXY | workspace pilot | 7 |
| MagnaSECURE | D governance review (CISO, CRO, compliance in the title) | 54 |
| MagnaSECURE | assessment (heads of information security or cyber without CISO in the title) | 34 |
| Other | assessment | 19 |

| Country | E3a | E3b | E3c | sizing | workspace pilot | D review | assessment |
|---|---|---|---|---|---|---|---|
| UAE | 7 | 1 | 38 | 10 | 3 | 8 | 14 |
| Egypt | 9 | 0 | 17 | 7 | 2 | 10 | 6 |
| Nigeria | 8 | 0 | 8 | 12 | 1 | 11 | 2 |
| South Africa | 11 | 0 | 8 | 7 | 0 | 9 | 3 |
| Kenya | 4 | 0 | 13 | 4 | 0 | 8 | 2 |
| Qatar | 0 | 0 | 12 | 4 | 1 | 3 | 7 |
| Oman | 0 | 0 | 12 | 1 | 0 | 2 | 11 |
| Bahrain | 0 | 0 | 8 | 8 | 0 | 2 | 6 |
| Kuwait | 3 | 0 | 5 | 4 | 0 | 1 | 2 |

How the rules were read:
- "Data and AI heads" = titles with Head of Data / AI / Artificial Intelligence, Chief AI or Chief
  Artificial Intelligence Officer, Chief Data Officer, Chief Digital Officer or CDO. Chief Digital
  Officer was counted as CDO; say if you meant Chief Data Officer only.
- CTO titles sit in MagnaFORGE by the track rule, so E3a mostly catches CIOs.
- MagnaSECURE: a "Head of Information Security" is often the CISO in practice, but the rule was
  applied to the title, so those 34 get `assessment`. Moving them to `D governance review` is one
  word if you prefer.
- **`agentic_signal` = yes for 8 core leads**, each checked by hand for the company's own dated
  agentic move: DEWA (2 leads, second Agentic AI Retreat), Warba Bank (Bdr AI agentic assistant),
  Shory (Shory AI agent), Al Wathba Insurance (agentic AI platform), Mashreq (AI agents pilot), Al
  Ansari Exchange (Dubai Chambers agentic AI pledge), Dubai Electronic Security Center (partner in
  the Agentic AI accelerator). National targets and campaign themes were not counted. Only one of the
  8 is a MagnaVERSE data or AI head (DEWA's Chief AI Officer), hence one E3b.

### Leads with a note before loading

- **83 `replace_draft = yes`:** Bahrain 19, Oman 17, Egypt 15, UAE 13, Qatar 9, Kuwait 5, South
  Africa 3, Nigeria 1, Kenya 1. All old drafts are from the `signal-scanner:icp-list:<industry>`
  groups (draft method `pin:pinker`), 3 with an "Egypt and Kenya bank AI: on-prem rules" topic. The
  GITEX email replaces each; the old draft must be cleared in the machine when loading (a write, so
  on your go).
- **125 have a blank `sf_status`** (rows from before the Salesforce sync). Their companies were
  checked against every Salesforce opportunity open or closed since June 2026: no match.
- **3 Gulf banks (QIB, Al Ahli Bank of Kuwait, Banque Misr)** sent only an out-of-office reply; the
  Al Ahli Bank of Kuwait reply named an acting CIO until 3 Dec.
- One Salesforce opportunity is "Egypt Bank (name TBC, via Trend Micro Egypt)". You kept the Egyptian
  banks in; the seller may still want to know which one it is.

### Excluded and why (from the 891 rows in the target countries, Saudi included)

| Reason | Rows |
|---|---|
| Emailed in the last 21 days (on or after 12 Nov) | 218 |
| No email found | 98 |
| Disqualified | 68 |
| Free-mail address (gmail and similar) | 47 |
| Skipped (holds, generic inboxes, test rows) | 34 |
| Not middle management, or a sales/GTM role | 21 |
| Duplicate | 19 |
| Pipeline account (`pipeline_accounts`) | 6 |
| Approved, about to send | 4 |
| Score low or blank | 3 |
| Magna or partner/vendor domain | 2 |
| Over 2 per company | 2 |
| Unsubscribed / replied not interested | 2 |

## 2. Saudi Arabia: excluded (32 leads, `load_flag = excluded_saudi`)

Kept in the file for the record only. Tracks: 9 MagnaVERSE, 9 MagnaSECURE, 5 MagnaFORGE, 9 other.
Stages: 13 at 4 (LEAP badge scans), 15 at 2, 4 at 1. Never load them for this play.

## 3. Likely attendees from public sources (56 organisations)

| Country | Organisations |
|---|---|
| UAE | 47 (of which 3 are weak: Sharjah pavilion entities unnamed; Fujairah and Ajman from a blocked page) |
| Nigeria | 5 (NITDA, NIMC, Lagos State, Office of the President, Flutterwave) |
| Bahrain | 1 (Ministry of Oil and Environment) |
| Egypt | 1 (Mantrac Group) |
| Ethiopia | 1 (INSA) |
| Kuwait | 1 (Alshaya Group; speakers based in the UAE) |

- By type: government, regulators and government services (32), banks and payments (5), telecom
  (2), energy and utilities (4: ADNOC, ENOC, NMDC, DEWA), healthcare (3), plus real estate, aviation,
  airports, retail, a fund, a university and a data-centre operator.
- **17 are already in SalesDRIVE** (e.g. du, Mashreq, ENOC, DEWA, RTA, Dubai Police, TDRA, American
  Hospital Dubai, M42, Zand). **37 confirmed ones are not.** None is on `pipeline_accounts` or has a
  Salesforce opportunity.
- No bank or telco exhibitor list was public on 3 Dec: gitex.com says the exhibitor list is shared
  closer to the event, and its speaker page was the richest source. No Qatar, Oman, Kuwait or Egypt
  pavilion was found; several Gulf Business and WAM pages were blocked or empty to the fetcher.
- Hyperscalers and AI or security vendors (AWS, Microsoft, G42, Core42, Presight, CPX, Huawei and
  others) were left out as disqualified or competitors. BlackRock (US HQ) left out.

## 4. Paid proposals (need Minal's approval; nothing run)

### (a) Buyer search at the public-list companies (Clay or AI Ark)

- **Scope:** the 37 confirmed organisations not yet in SalesDRIVE, plus a top-up at the 17 that are,
  only where SalesDRIVE has no buyer for the track or its leads were emailed in the last 21 days.
- **Titles per track** (from `PLAY.md` and the personas in `company/context.md`):
  - MagnaFORGE: CTO, Head of Infrastructure, Head of Data Centre, IT Infrastructure Director
  - MagnaVERSE: CIO, CDO, Chief AI Officer, Head of Data and AI
  - MagnaGALAXY: COO, Head of Digital Workplace, CHRO, Head of Operations
  - MagnaSECURE (now a track): CISO, CRO, Head of Information Security
  - Max 2 people per company, middle management and up; ministers and governors are not targeted.
- **Estimated size:** 37 companies x 2 = up to 74 people. In SalesDRIVE's history for these countries,
  681 of 779 searched people had a work email found (87%), which suggests about 60-65 emailable
  people. The top-up adds at most 34. A count could not be run free here: no AI Ark key is set on
  this machine, and the first brief ruled out Clay and lemlist search calls. **Update 3 Dec:** Minal then
  approved a Clay pilot at 5 companies (8 buyers, 8 work emails, unverified). The full run on the
  remaining 29 (Fujairah and Ajman skipped) waits for Minal's go; see `clay-pilot-report.md`.
- **Before a full pull:** an AI Ark count (free) to confirm the size, then a pilot of 5 companies,
  then email verification, then dedupe against every live campaign and `pipeline_accounts`.
- **Cost:** not stated here; AI Ark bills the pull, and I have no current per-record price in the
  repo. Ask for the AI Ark credit balance first.

### (b) LinkedIn "attending GITEX" engagers (Apify `linkedin-scraper`)

- **Scope:** reactions and comments on a short list of posts from the last 14 days: the official
  GITEX Global posts about the 2026 show, Trend Micro's GITEX posts, and Magna's own GITEX posts,
  plus a keyword sweep for "GITEX 2026" posts by Gulf and African people. Engagers are then checked
  against the ICP with AI Ark (country, title, company size) before anyone is mailed. Saudi-based
  engagers are dropped (ruling 1).
- **Size and cost:** the skill measured a 40-person engager pull and a 3-post pull at about $0.00,
  and a daily 24h sweep at $0.007 to $0.011 per profile per day; posts with 1,000+ reactions cost
  real money, so `--max-per-post` caps each post. Proposed cap: **`--max-usd 10`** for the whole run
  (pilot on 3 posts at `--max-usd 1` first). Engagers come without emails, so the fits need an AI
  Ark lookup (billed) before they can be emailed; expect most to go to LinkedIn, not email.
- **Blocked today:** no `APIFY_TOKEN` is set on this machine; `whoami` must run first.

## 5. What can realistically go out

Sending capacity in `send_settings` (set 28 Oct, may be out of date): 28 mailboxes x 10 = 280 emails
a day, shared with the machine's live follow-ups. Saudi is out, so no Saudi slot.

| Day | Who can be sent | Ceiling | Realistic |
|---|---|---|---|
| **Fri 4 Dec** | UAE (if UAE Mon-Fri is confirmed; half day) and Africa (Friday mornings only). Company rule: no Gulf or Egypt sends on Friday | 192 core leads in UAE, Nigeria, Kenya, South Africa; 108 never emailed (18 of them `replace_draft`) | **0 unless the list, the GITEX copy per offer variant and the campaign are approved tonight**: the open questions in `PLAY.md` (booking links, stand number, proof line) block touch 1. If approved by Fri 07:30 Dubai, about 100 (the never-emailed UAE and Africa leads, after clearing their old drafts) |
| Sun 6 Dec | Qatar, Kuwait, Bahrain, Oman, Egypt (Sun-Thu countries) | 142 core (Qatar 26 loadable, Kuwait 15, Bahrain 24, Oman 26, Egypt 51); 65 of them `replace_draft` | Possible if approved on Friday; a strong slot, the day before GITEX opens |
| **Mon 7 Dec** (summit day) | Everyone not yet sent, plus `PLAY.md` follow-up 1 for anyone already mailed | 334 loadable core | **About 230 to 280**, the rest of the core list within the daily cap. New people from proposal (a) only if approved by Fri and pulled, verified and deduped over the weekend; more likely Tue 8 Dec |

Copy needed: one touch 1 per track and offer variant (E3a, E3b, E3c, sizing, workspace pilot, D
review, assessment), personalised with `signal_line` where it is filled (96 core leads); the rest
open on GITEX itself. The bottleneck is approval, not data: every load into Instantly needs your
"load it", every send your "launch it", and clearing the 83 old drafts is a write to the machine.

## Decisions still open for Minal

1. The 19 CEOs, founders and the contact-centre director in `other`: keep with `assessment`, or move?
2. The 34 heads of information security: `assessment` (as ruled) or `D governance review`?
3. Chief Digital Officer counted as CDO for E3b/E3c: confirm.
4. Approve proposal (a) and its pilot; approve proposal (b) with `--max-usd 10`.
5. Confirm UAE send days (Mon-Fri) so Friday 4 Dec is possible.


## Rulings, round 2 (Minal, 3 Dec 2026)

- All 34 MagnaSECURE security heads without "CISO" in the title get offer D: 88 MagnaSECURE leads,
  71 with the AI and data wording and 17 (Kuwait, Bahrain, Oman) with the data and cyber wording.
- The 19 CEOs, founders and the contact-centre director move to MagnaVERSE, E3c assessment.
  Tracks now: MagnaVERSE 183, MagnaSECURE 88, MagnaFORGE 57, MagnaGALAXY 7 (335 core).
- "CDO" means Chief Digital Officer or Chief Data Officer.
