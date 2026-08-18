---
type: index
up: "[[Home_NKH]]"
created: "2026-08-17"
timestamp: "2026-08-18T02:22:32Z"
---

# Log — NKH

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] update | MONDO grounding + OKF timestamp/created convention
- by: Mahajabin Mostafa via claude-code
- Verified MONDO ids live against the Monarch API: MONDO:0958179 (GCE1/GLDC, exact xref OMIM:605899) and MONDO:0958192 (GCE2/AMT, exact xref OMIM:620398); rejected MONDO:0011612 as an OMIMPS: phenotypic-series match, not the numbered OMIM:605899 entry
- Added `mondo:` (list, on Home) as a new typed field; documented list-vs-single convention in SCHEMA_NKH
- Added `created:`/`timestamp:` OKF-conformant fields to Required Fields and to the Ingest checklist (step 3)
- scripts/kg/local-context.jsonld + build-graph.py: merge local JSON-LD context (MONDO prefix, mondo edge, timestamp -> dcterms:date) into the fetched context before graph extraction
- wiki/init-wiki.sh and scripts/adopt.sh: added --mondo flag support for future wiki bootstraps
