# Can you get to class and get home?

**Carolina Impact Fellowship · Carolina Across 100 · November 2026**  
**Status:** Completed and publicly published

**[Explore the interactive research dashboard](https://carolina-transportation-access.netlify.app/)** · **[Read the journal-style research report (PDF)](https://carolina-transportation-access.netlify.app/Transportation_Access_Report.pdf)** · **[Download the research and reproducibility package](https://carolina-transportation-access.netlify.app/Transportation_Access_Submission_Package.zip)**

## Research question

How do published transit schedules align with the actual dates and hours of education and workforce-training opportunities in North Carolina? This independent applied research project examines whether a prospective participant can arrive for a class and return afterward, including the effects of walking-time assumptions and service restrictions.

## Research design

I conducted a three-county schedule audit covering Durham, Haywood, and Pitt counties, comparing course dates and hours with published transit timetables and service conditions. The work uses selected origin–destination examples and distinguishes current verified class listings from a provisional illustration.

| Case | Finding under documented baseline assumptions |
| --- | --- |
| **Durham — daytime training** | A timetable-compatible outbound and return journey was identified for the selected Durham Tech class. |
| **Haywood — evening training** | An outbound fixed-route journey was identified, but the published fixed-route schedule did not provide a return after the selected evening class. Reservation-based alternatives require separate confirmation. |
| **Pitt — weekend illustration** | Published transit service hours suggest a weekend scheduling gap. The class example is provisional because the earlier course listing could not be reverified. |

These examples are deliberately selected, rather than a representative county sample. They illustrate schedule compatibility, not actual ridership, reliable door-to-door access, causal effects, or the prevalence of transportation barriers.

## Completed research products

- **Interactive dashboard:** Compare the three cases, adjust walking and timing assumptions, inspect the underlying evidence, and export scenario results as CSV.
- **Journal-style research report:** A scholarly-format manuscript presenting the question, methods, case findings, practical implications, limitations, and references.
- **Reproducibility package:** Python dashboard/report generation and Haywood feed-audit scripts; case records, CSV results, source register, hashes, audit notes, and documentation.
- **Public website:** A freely accessible presentation of the dashboard, downloadable report, and research archive.

## Methods and reproducibility

The archive includes an offline dashboard, the same final manuscript linked above, `build_product.py`, `verify_haywood_feed.py`, `cases.json`, `sources.json`, `access_results.csv`, and supporting verification records. The dashboard uses frozen schedule records rather than live transit queries. The original build script can regenerate its original report layout; the separately typeset journal-style PDF is the published final manuscript, so rebuilding may overwrite that design.

Source details, date-specific assumptions, and the AI-use attestation are documented in the published materials. AI assisted with source extraction, writing and editing, code generation/debugging, and checking calculations and layout; I reviewed the final research product.

## Contribution and next steps

I developed the research question and three-county comparison, assembled and evaluated published evidence, implemented the interactive analytical product, and communicated the findings for community colleges, workforce organizations, nonprofits, and transportation partners.

A next stage would validate journeys with riders and transit operators, extend the sample, and assess which service changes most improve feasible access.

[Back to project portfolio](../../README.md)
