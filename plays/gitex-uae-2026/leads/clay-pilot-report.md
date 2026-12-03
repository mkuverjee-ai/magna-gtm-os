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
