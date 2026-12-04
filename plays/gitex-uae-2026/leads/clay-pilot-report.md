# GITEX 2026 · Clay pilot report

Run 3 Dec 2026 for Minal, who approved a Clay pilot only: buyers at 5 of the GITEX companies not
yet in SalesDRIVE, to measure yield and cost before any full run. Clay workspace confirmed as
"Magna AI" (id 1155638). Nothing was written to n8n, Instantly, lemlist or Salesforce, and nothing
was added to Clay tables beyond what the search and enrichment tasks create.

## Clay task ids (to retrieve the emails for loading)

| Task id | What it holds |
|---|---|
| `mcp-task_0tphottkQ7oio243Hdo` | Search 1 (5 companies, track titles) + Work Email on all 5 people |
| `mcp-task_0tphou1pAwYjQxcbmQz` | Search 2 (DGE, ADNOC, DLD, broader titles) + Work Email on 3 of its 4 people |

The addresses are not in the repo. `contacts/gitex-clay-pilot.csv` carries the task id and Clay
entity id per person, so the email can be read back from Clay with the task context call.

## Companies tried

Picked for fit (government, bank, energy, payments infrastructure) and a known domain. No telco is
on the not-in-SalesDRIVE list. No Saudi organisation was considered.

| Company | Domain | Sector | People found | Emails found |
|---|---|---|---|---|
| ADNOC | adnoc.ae | Energy | 1 | 1 |
| Standard Chartered (UAE) | sc.com | Banking | 2 | 2 |
| Dubai Land Department | dubailand.gov.ae | Government | 2 | 2 |
| Department of Government Enablement, Abu Dhabi | dge.gov.ae | Government | 2 (3 returned, 2 kept) | 2 |
| Al Etihad Payments | aletihadpayments.ae | Payments infrastructure (CBUAE) | 1 | 1 |
| **Total** | | | **8** | **8** |

## Numbers

| Step | Records | Credits |
|---|---|---|
| People search 1 (5 companies, max 2 each) | 5 people returned | not reported by the Clay connector |
| People search 2 (3 companies, max 3 each, to fill gaps) | 4 people returned (1 not used: DGE cap of 2) | not reported |
| Work Email | 8 people run, 8 returned an address | not reported |

- **Companies with at least one buyer:** 5 of 5.
- **Buyers per company:** 1.6 (8 of a possible 10). ADNOC and Al Etihad Payments gave one each:
  ADNOC because a second Gulf-based technology leader did not come back on either search, Al
  Etihad Payments because it is a 53-person company.
- **Email find rate:** 8 of 8 (100%).
- **Verification:** Clay's Work Email function describes itself as returning a verified address
  from a provider waterfall, but the result carries no verification status. The CSV says "not
  stated by Clay". Verify all 8 before anyone is mailed.
- **Credits:** the Clay connector does not report credit use per call. To get the true figure,
  read the workspace's credit usage in Clay (Settings, Usage) for 3 Dec 2026: it covers 2 people
  searches and 8 Work Email lookups, all 8 successful (the function says it only bills on a find).

## Tracks

| Track | People |
|---|---|
| MagnaFORGE | 4 (Al Etihad Payments COO/CTO, ADNOC CTO, DGE Director of AI Factory, DGE Executive Director Digital Cloud and Infrastructure Operations) |
| MagnaVERSE | 2 (DLD Digital Transformation Director, DLD Senior Director of IT) |
| MagnaSECURE | 2 (Standard Chartered CISOs, Nigeria and Egypt) |
| MagnaGALAXY | 0 |

## Points to check before loading

1. **ADNOC, "Hani M":** Clay's profile gives only an initial for the surname, and the email it
   found does not obviously match that name. Check the LinkedIn profile before using it.
2. **Standard Chartered:** the GITEX speaker was UAE-based, but both CISOs Clay found are in
   Lagos and Cairo (allowed: Gulf or Africa). They are country CISOs of a UK-listed bank, so the
   UAE GITEX meeting angle is weaker; they may suit the Africa or Egypt waves better.
3. **Faisal Al Hawi (DGE, Director of AI Factory)** matches the GITEX speaker role in the company
   list. Strongest lead in the pilot.
4. **CRM:** the five companies were cross-checked by name against Salesforce opportunities when
   the company list was built. The 8 people were not checked as Salesforce contacts; do that read
   before adding them to a campaign.
5. The company list has **36** rows with `already_in_salesdrive = n`, not 37. So 31 remain, not 32.

## Estimate for the remaining 31 companies (max 2 per company)

The remaining list is weaker than the pilot's five: it includes ministries and offices whose GITEX
contact is a minister or director general, two entities named only from a blocked page (Fujairah,
Ajman), a university, a research institute and five Nigerian government bodies, where Clay's people
data is likely thinner.

| | Low | Expected | High |
|---|---|---|---|
| Buyers found (people searches) | 31 (1.0 per company) | 40 (1.3) | 50 (1.6, the pilot rate) |
| Work Email runs | 31 | 40 | 50 (cap 62) |
| Emails found | 23 (75%) | 34 (85%) | 50 (100%) |

**Cost:** about 5 times the pilot's credit use at the expected case (40 lookups against 8), and at
most 8 times (62 lookups, the 2-per-company cap). Take the pilot's credit figure from Clay's usage
page and multiply. No credit figure is stated here because Clay did not report one.

**Recommendation for Minal:** if the pilot's credit use is acceptable, run the remaining 31 in one
pass with the same rules (track titles, Gulf or Africa, max 2, no Saudi organisations), skipping
the two unconfirmed entities (Fujairah Digital Government, Department of Digital Ajman) unless she
wants them. That makes 29 companies and an expected 37 lookups.

## Full run (3 Dec 2026)

Approved by Minal on 3 Dec 2026 ("run Clay on the 29 companies"). Same workspace ("Magna AI",
id 1155638) and the same method as the pilot. First a people search per batch of 10 companies with
the track titles. Then gap-fill searches with broader IT, digital, data and security titles (max 3
returned, 2 kept) where a company had fewer than 2 buyers. Work Email was then run on the kept
people only. Rules: middle management and up, located in the Gulf or Africa, no ministers or
governors, no Saudi entities, max 2 per company. Executive assistants, procurement roles and people
whose title names another employer were left out. The 39 kept people were deduped by first name and
company against `gitex-machine-leads.csv` and `gitex-clay-pilot.csv`, with no overlap. Nothing was
written to n8n, Instantly, lemlist or Salesforce, and nothing was sent. No email addresses are in the
repo. The output is `contacts/gitex-clay-full.csv` (local, gitignored), which carries each person's
task id and entity id.

**Which 29:** the 36 rows with `already_in_salesdrive` exactly `n`, minus the 5 pilot companies,
minus Fujairah Digital Government and Department of Digital Ajman (skipped, unconfirmed). Three rows
whose value is "n (...)" were **not** in the approved 36 and were not searched: **e& (Etisalat)**,
**Khazna Data Centers** and **Government of Sharjah** (pavilion, entities unnamed). e& and Khazna are
strong MagnaFORGE fits. They need a separate yes before Clay is run on them.

### Clay task ids

| Task id | What it holds |
|---|---|
| `mcp-task_0tphqgpyiX9tDVzNYUr` | Search 1: NMDC, Emaar, Bukhatir, Alshaya, Emirates, Dubai Airports, Careem, IHLA, Khalifa Univ., MOCCAE (track titles) + Work Email on 11 |
| `mcp-task_0tphqh6wGKc7gPhQPMm` | Search 2: MOEI, AI Office, Cyber Security Council, Ministry of Economy, Dubai Future (resolved wrongly to Dubai Future Forum), TAMM, ADEK, ADDED, DCT, DMT + Work Email on 2 |
| `mcp-task_0tphqhhNsbXMNyhh7pa` | Search 3: Abu Dhabi Police, Bahrain Ministry of Oil and Environment, Mantrac, NITDA, NIMC, Lagos State, Office of the President, Flutterwave, INSA, Dubai Future Foundation + Work Email on 2 |
| `mcp-task_0tphqi0ZCcacuvZuoqn` | Gap fill A (broader titles) + Work Email on 5 |
| `mcp-task_0tphqigjgfBSy7PJTr4` | Gap fill B (broader titles) + Work Email on 2 |
| `mcp-task_0tphqj0FYHw7mvZm3WZ` | Gap fill C (keyword titles) + Work Email on 10 |
| `mcp-task_0tphqjhsdpPUv5hsBth` | Gap fill D (keyword titles; Dubai Future Foundation via dubaifuture.gov.ae) + Work Email on 7 |

### Per company

| Company | Kept | Emails |
|---|---|---|
| NMDC Group | 1 (CHRO) | 0 |
| Emaar Properties | 2 | 1 |
| Bukhatir Investments | 2 | 2 |
| Alshaya Group | 2 | 1 |
| Emirates Group | 2 | 2 |
| Dubai Airports | 2 | 2 |
| Careem | 2 | 2 |
| Institute for Healthier Living Abu Dhabi | 0 (not found in Clay by domain or LinkedIn page) | - |
| Khalifa University | 1 | 0 |
| Ministry of Climate Change and Environment | 1 | 0 (Clay error) |
| Ministry of Energy and Infrastructure | 2 | 2 |
| UAE Government AI Office | 0 (44-person office; no one at middle management or above returned) | - |
| UAE Cybersecurity Council | 0 (no one returned) | - |
| Ministry of Economy (UAE) (now "Ministry of Economy & Tourism", moet.gov.ae) | 2 | 2 |
| Dubai Future Foundation | 2 | 2 |
| TAMM | 1 | 0 |
| Department of Education and Knowledge, Abu Dhabi | 2 | 2 |
| Department of Economic Development, Abu Dhabi | 1 | 0 (Clay error: no domain on the company record) |
| Department of Culture and Tourism, Abu Dhabi | 2 | 0 |
| Department of Municipalities and Transport, Abu Dhabi | 2 | 2 |
| Abu Dhabi Police | 2 | 2 |
| Ministry of Oil and Environment (Bahrain) | 0 (entity not resolved in Clay) | - |
| Mantrac Group | 2 | 2 |
| NITDA (Nigeria) | 0 (nitda.gov.ng resolves to 3MTT; no buyer returned) | - |
| NIMC (Nigeria) | 2 | 0 |
| Lagos State Government | 1 | 1 |
| Office of the President of Nigeria | 0 (resolves to the generic "Government of Nigeria" page; only off-target titles) | - |
| Flutterwave | 1 | 1 |
| INSA (Ethiopia) | 2 | 1 |
| **Total (29 companies)** | **39** | **27** |

### Numbers

- **Companies with at least one buyer:** 23 of 29 (79%). 6 had none: IHLA, AI Office,
  Cybersecurity Council, Bahrain Ministry of Oil and Environment, NITDA, Office of the President.
- **Buyers per company searched:** 1.34 (39 of a possible 58). This is the estimate's expected case
  (1.3).
- **Work Email:** 39 run, 27 returned an address (69%), 9 completed with no address, 3 errored. This
  is below the estimate's 75-85%. Government entities in Abu Dhabi and Nigeria returned the fewest.
- **Spend:** 7 people searches (pilot: 2) and 39 Work Email runs (pilot: 8), about 4.9x the pilot's
  email lookups, inside the expected 5x. The connector does not report credits; read the true
  figure from Clay's usage page for 3 Dec 2026. Clay says Work Email bills only on a find, so 27 should be billed.
- **Verification:** "not stated by Clay" for all 27. Verify before anyone is mailed.

### Tracks

| Track | Kept | Emails |
|---|---|---|
| MagnaVERSE | 20 | 15 |
| MagnaSECURE | 8 | 5 |
| MagnaGALAXY | 6 | 4 |
| MagnaFORGE | 5 | 3 |

Track is from the title: CIO, digital, data and AI roles to MagnaVERSE; CTO, IT infrastructure and IT
director roles to MagnaFORGE; COO, CHRO and operations to MagnaGALAXY; CISO and cyber to
MagnaSECURE. All rows are suggested stage 1 (no dated own-organisation signal checked).

### People to check before loading

1. **DMT, one buyer:** Clay gives only an initial for the surname. The LinkedIn slug gives a
   surname, but the email Clay found carries a different surname. Check the profile and the
   address before use.
2. **Alshaya, one buyer:** no surname in Clay. Work Email errored. Find the full name first.
3. **Khalifa University, one buyer:** surname unclear (credentials in the name field). No email.
4. **Flutterwave, "CTO (SendSprint)":** SendSprint may be a product or a separate
   entity. The email Clay found is on the Flutterwave domain. Confirm the role before use.
5. **Lagos State Government, ICT director:** title is "Public Servant (Director, ICT
   Unit)" since 2001, and the LinkedIn slug says "content strategist". Confirm she is the state ICT
   director.
6. **MOCCAE, one buyer:** Clay holds two profiles for the same person (entity ids in the local CSV).
   The first was used, and its Work Email errored.
7. **Emirates, cyber resilience head:** title starts "Manager, Head of Cybersecurity Resilience", the lowest
   seniority kept.
8. **Outside the UAE (allowed: Gulf or Africa):** Mantrac's two people are in Egypt (the group is
   Dubai-registered); NIMC, Lagos and Flutterwave are in Nigeria; INSA in Ethiopia. These suit the
   Africa and Egypt waves better than a GITEX Dubai meeting, unless they travel.
9. **Strongest matches to the GITEX speaker roles:** the Dubai Future Foundation buyer (
   Director of AI, Dubai Centre for AI; the list names that role), the Dubai Airports buyer ( Head
   of AI and Digital Transformation; the list names "Head of Data and AI"), the two Mantrac buyers
   ( the speaker was Group Head of Data and AI, not returned by Clay).
10. **CRM:** the 39 people were not checked as Salesforce contacts. Do that read before adding anyone
    to a campaign.

### Left out on purpose

Executive assistants (Bukhatir, Careem), a procurement head (Dubai Airports), a CTO title naming
another bank (listed under Flutterwave), NIMC "Chief Identity Officer" grade titles (not IT), a
generic "Director" at MOEI with no function, a 2004 "Chief Research Officer" under the Nigeria
government page, and a local-council ICT head in Lagos.
