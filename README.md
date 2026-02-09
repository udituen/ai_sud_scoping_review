# AI in Substance Use Disorder (SUD): Scoping Review

This repository contains the protocol, screening workflow, and reproducible utilities for a scoping review of AI applications in substance use disorder (SUD) treatement continuum.

## Databases searched
Embase, PubMed, PsycINFO, Scopus, ACM Digital Library, IEEE Xplore, Web of Science.

## Screening approach
Liberal accelerated screening in 3 phases using Rayyan:
1) Phase 1 (liberal sweep): remove obvious noise; keep uncertain records.
2) Phase 2 (dual screening): two reviewers screen the retained set.
3) Phase 3 (exclusion QA): second reviewer checks the excluded list.

## Snowballing
Backward and forward citation tracking on the final included set.

## Repo contents
- `protocol/` study questions + inclusion/exclusion + methods
- `search_strategy/` database-specific queries and run logs
- `screening/` Rayyan workflow and decision rules
- `data_schema/` codebook + extraction variables
- `scripts/` dedupe + summaries + PRISMA count helpers
