---
type: index
up: "[[Home_NKH]]"
created: "2026-08-17"
timestamp: "2026-08-18T02:56:05Z"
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

## [2026-08-17] ingest | Genetic causes of NKH (GLDC, AMT) from publications_nkh.json
- by: Mahajabin Mostafa via claude-code
- Source: raw sources/publications_nkh.json (864 publications)
- Created [Glycine Cleavage System](Glycine-Cleavage-System) (concept) — the shared P/T/H/L-protein enzyme complex
- Created [GCE1 (GLDC)](GCE1-GLDC) (entity, `mondo: MONDO:0958179`) and [GCE2 (AMT)](GCE2-AMT) (entity, `mondo: MONDO:0958192`)
- Created [Clinical Phenotypes of NKH](Clinical-Phenotypes-of-NKH) (concept) — neonatal/infantile/late-onset spectrum shared across both subtypes
- Created [Emerging and Candidate Genetic Causes](Emerging-and-Candidate-Genetic-Causes) (concept) — GCSH (no confirmed mutations found in the largest screen; consistent with its reclassification to VUS), SLC6A9/GLYT1 encephalopathy (distinct transporter mechanism), and variant-NKH (LIAS/BOLA3/GLRX5) — none given a `mondo:` id per the confirmation bar in SCHEMA
- Updated Home_NKH.md with a real project summary and Genetics/Clinical categories; updated index_NKH.md catalog

## [2026-08-17] lint | Wiki health check + Publications NKH Corpus and Treatment pages
- by: Mahajabin Mostafa via claude-code
- Ran full lint checklist: 0 reciprocity violations (`scripts/wiki-reciprocity.py`), no orphan pages, no genuine dead links (two false positives were SCHEMA_NKH's own template examples), no missing frontmatter, no `type: untyped` pages, no index gaps, naming convention and special-file integrity all clean
- One real gap found: no source-summary page for `raw sources/publications_nkh.json` despite every genetics/clinical page tracing claims back to it
- Created [Publications NKH Corpus](Publications-NKH-Corpus) (source-summary) — provenance, composition (864 records, 1968-2026, PubMed/WoS/Google Scholar overlap), and per-record field documentation
- Created [Treatment and Management of NKH](Treatment-and-Management-of-NKH) (concept) — sodium benzoate + dextromethorphan regimen, NMDA-receptor mechanistic rationale, sibling-pair timing-outcome evidence (well-supported: 72-83 corpus hits on benzoate/dextromethorphan)
- Retrofitted `source: "[[Publications-NKH-Corpus]]"` onto the 5 existing genetics/clinical pages and added reciprocal links; reciprocity re-checked at 0 violations across 7 content pages
- Updated Home_NKH.md (new Sources category, Treatment added to Clinical) and index_NKH.md catalog

## [2026-08-18] ingest | GLYT1 Encephalopathy (SLC6A9) promoted to third confirmed subtype
- by: Mahajabin Mostafa via claude-code
- Investigated candidate genes (GCSH, SLC6A9, LIAS, BOLA3, GLRX5) for confirmed OMIM/MONDO entries via causal gene-disease association edges (`/v3/api/association?subject=<HGNC id>`), not just disease-name search
- SLC6A9 -> MONDO:0015010, OMIM's own "atypical glycine encephalopathy" (exact xref OMIM:617301, not deprecated) — confirmed by the user and promoted: created [GLYT1 Encephalopathy (SLC6A9)](GLYT1-Encephalopathy-SLC6A9) (entity, `mondo: MONDO:0015010`), a `related:` (not `concept:`) edge to Glycine Cleavage System since it's a transporter defect, not an enzyme-complex defect
- GCSH -> MONDO:0957382 ("multiple mitochondrial dysfunctions syndrome 7", exact synonym "GCSH-related glycine encephalopathy", exact xref OMIM:620423, not deprecated) is real and supersedes this wiki's original "reclassified as VUS" premise — but per the user's explicit decision, held as candidate rather than promoted, since OMIM's MMDS nomenclature (not "glycine encephalopathy 3") signals a distinct nosological category; documented in Emerging-and-Candidate-Genetic-Causes.md for future reconsideration
- LIAS/BOLA3/GLRX5 each resolved to their own confirmed OMIM entry, none classified as glycine-encephalopathy subtypes — confirms they stay prose-only in the variant-NKH section
- Home_NKH.md mondo: list now has 3 entries; SCHEMA_NKH.md's MONDO Grounding section updated with the causal-edge verification method and the "confirmed entry is necessary but not sufficient for promotion" principle from the GCSH/SLC6A9 split decision
- Retrofitted cross-references across GCE1-GLDC, GCE2-AMT, Glycine-Cleavage-System, Publications-NKH-Corpus; reciprocity re-checked at 0 violations across 8 content pages

## [2026-08-18] ingest | Diagnosis of NKH
- by: Mahajabin Mostafa via claude-code
- Surveyed the corpus for concepts with real depth not yet covered by an existing page; recommended Diagnosis of NKH (strong: laboratory/prenatal/EEG/MRS/epidemiology material scattered as asides) over weaker candidates (epidemiology alone, ketogenic diet, animal models) that were folded into existing pages or held back instead — confirmed with the user before building
- Created [Diagnosis of NKH](Diagnosis-of-NKH) (concept): biochemical diagnosis (CSF/plasma glycine ratio, enzymatic liver assay, PMID:11592811), EEG burst-suppression (PMID:583064), MRS neuroimaging (PMID:12149509), molecular diagnosis, prenatal diagnosis via chorionic villi (PMID:2308039), differential diagnosis, epidemiology (Finnish GLDC founder mutation PMID:1634607; BC incidence study PMID:10617747 — the single most-cited paper in the corpus, previously unused anywhere in the wiki), and prognostic biomarkers at diagnosis (PMID:22002442)
- Cross-linked into GCE1-GLDC, GCE2-AMT, GLYT1-Encephalopathy-SLC6A9, Glycine-Cleavage-System, Clinical-Phenotypes-of-NKH, Treatment-and-Management-of-NKH, Publications-NKH-Corpus; reciprocity re-checked at 0 violations across 9 content pages
- Updated Home_NKH.md and index_NKH.md Clinical category
