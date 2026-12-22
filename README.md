# CBAM accredited verifiers

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23778090.svg)](https://doi.org/10.5281/zenodo.23778090)

Which firms are accredited to verify emissions under the EU Carbon Border Adjustment Mechanism (CBAM), and which national accreditation bodies accredit CBAM verifiers, including those that accept verification firms from outside the EU.

On the checked date the European Commission had not yet published its own list of accredited CBAM verifiers ([CBAM verification page](https://taxation-customs.ec.europa.eu/carbon-border-adjustment-mechanism/cbam-verification_en)). This list is read from each accreditation body's own decision, scope or register.

Files:

- [`verifiers.json`](verifiers.json) / [`verifiers.csv`](verifiers.csv): 27 accredited CBAM verifiers, synced from the 22 December 2026 checked dataset on the live CBAM site. `since` is the decision/scope date; `country` is the accreditation body's country, not the firm's. The JSON retains per-group goods and CN restrictions (`limits`) for Auden and CARES. The CSV appends `limits_json` (the same structured limits, blank when not listed) and `scope_note` (selected conditions); consult the JSON `note` and the original scope for all conditions. DAkkS and SNAS ARPenviro limit LII to groups I–V; ARPenviro's groups III, V, VI, VII and VIII are omitted pending witness assessment. RvA temporary accreditations have restrictive conditions. Registers and source documents were checked on different dates; the JSON note records those dates, DANEM's earlier 20 December read, and survey gaps. Activity groups are those of Annex I to Delegated Regulation (EU) 2025/2551. The list is not a guarantee that a firm can verify a specific plant.
- [`accreditation-bodies.json`](accreditation-bodies.json) / [`accreditation-bodies.csv`](accreditation-bodies.csv): the 29 EU and EEA national accreditation bodies from the Commission's "State-of-play CBAM accreditation" (13 November 2026): agreed to provide CBAM accreditation, ready to accept applications, agreed to accredit third-country applicants, already accepting third-country applications. In the JSON, `null` means N/A in the Commission's table.

Explained, with what an exporter outside the EU should ask a verifier: **[CBAM verifiers guide on the CBAM Exporter Pack](https://cbam.vedacta.com/guides/cbam-verifiers)**. Plan the verification visit and documents with the free [CBAM verification planner](https://cbam.vedacta.com/cbam-verification-planner).

## Sources

- Verifiers: the accreditation decisions, scopes or register entries linked in each row (ESYD, Accredia, Swedac, RvA, BELAC, DAkkS, LATAK, PCA, ENAC, SNAS). For DNV Business Assurance Italy, ICMQ and Korean Standards Association the link is the Accredia register entry; its CSACI annex of 23 October 2026 lists the groups. For SGS ICS Italia the link is the register entry too: the groups are those of the CSACI annex to certificate 02242, revision 014 of 23 November 2026, which adds group V to the decision of 28 September 2026. `country` is the accreditation body's country, not the firm's. Accredia's news item of 6 October 2026 gives other activity groups for RINA than its signed decision Rev. 01; the decision is used.
- Accreditation bodies: European Commission, [State-of-play CBAM accreditation](https://taxation-customs.ec.europa.eu/carbon-border-adjustment-mechanism/cbam-verification_en) (PDF, 13 November 2026).

More firms may have been accredited since the checked date. The accreditation body's register is what counts; once the Commission publishes its list, that list is the reference.

## Licence

Data and text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Vedacta, cbam.vedacta.com".

Maintained by [Vedacta](https://vedacta.com/). Found an error or a new accreditation? Open an issue.
