---
type: source-summary
up: "[[Home_NKH]]"
created: "2026-08-17"
timestamp: "2026-08-18T02:56:05Z"
---

# Publications NKH Corpus

Raw literature corpus at `raw sources/publications_nkh.json` — the empirical source for every claim on [GCE1 (GLDC)](GCE1-GLDC), [GCE2 (AMT)](GCE2-AMT), [GLYT1 Encephalopathy (SLC6A9)](GLYT1-Encephalopathy-SLC6A9), [Glycine Cleavage System](Glycine-Cleavage-System), [Clinical Phenotypes of NKH](Clinical-Phenotypes-of-NKH), [Diagnosis of NKH](Diagnosis-of-NKH), [Emerging and Candidate Genetic Causes](Emerging-and-Candidate-Genetic-Causes), and [Treatment and Management of NKH](Treatment-and-Management-of-NKH).

## Scope

864 publication records, all tagged with disease `Nonketotic Hyperglycinemia` (code `NKH`); a handful carry a secondary disease tag (`Glycogen Storage Disease Type III`: 2, `Niemann-Pick Type C`: 1, `ARHGEF9-related disorder`: 1) reflecting differential-diagnosis or comorbidity discussion rather than a corpus scope error. Publication years span **1968–2026**. None of the 864 records are marked `corpus_excluded` or `needs_review` as of this ingest.

## Provenance

Each record carries a `sources` array recording which bibliographic database(s) surfaced it:

| Source | Records |
|---|---|
| PubMed | 751 |
| Web of Science | 642 |
| Google Scholar | 321 |

`overlap_category` classifies each record by which combination of sources found it — the largest bucket is `WoS + PubMed` (378), followed by fully `Matched` across all three (220). Records found by only one engine (`PubMed Only`: 126, `Google Scholar Only`: 69, `Web of Science Only`: 39) are retained rather than filtered, on the premise that single-source coverage still reflects real literature, not noise.

## Composition

- **Publication type** (PubMed-tagged, top categories): Journal Article (607), Case Reports (305), Review (76), Letter (36). The corpus leans heavily toward case reports, consistent with NKH being an ultra-rare disease where much of the clinical literature is single-family or single-patient.
- **Top journals**: *Journal of Inherited Metabolic Disease* (54), *Pediatric Neurology* (21), *Journal of Pediatrics* (21), *Pediatric Research* (19), *Journal of Child Neurology* (18), *Molecular Genetics and Metabolism* (17), *Neurology* (16). 138 records have no `journal_source` populated (typically preprints, non-journal web sources, or metadata gaps at ingest).

## Per-record fields

Each record carries: `title`, `authors`, `publication_year`, `journal_source`, `abstract`, `doi`, `pubmed_id`, `web_of_science_id`, `google_scholar_id`, `times_cited`, `keywords`, `wos_document_types`, `pubmed_publication_types`, `gs_document_types`, `diseases`, `sources`, `overlap_category`, `needs_review` / `needs_review_reasons`, `corpus_excluded` / `corpus_exclusion_reasons`, `claude_enrichment`, `created_at`, `raw_data`.

`claude_enrichment` is LLM-generated metadata about the *publication itself* (venue type, publication type, peer-review inference and its evidence basis, confidence, source URL) — it classifies how the record was found and vetted, not the scientific content of the paper. Treat `abstract` as the ground truth for scientific claims; treat `claude_enrichment` as corpus-curation metadata only.

## How this wiki uses it

Ingest passes select records by relevance (gene-name matching in title/abstract, `times_cited` for prominence within a topic) rather than processing all 864 sequentially — the corpus is large enough that exhaustive per-record ingest is not the intended workflow. Each wiki page built from this corpus cites specific records by PMID/DOI inline rather than claiming corpus-wide consensus; a claim's precision is only as good as the record(s) it traces back to.

## See also

- [GCE1 (GLDC)](GCE1-GLDC)
- [GCE2 (AMT)](GCE2-AMT)
- [GLYT1 Encephalopathy (SLC6A9)](GLYT1-Encephalopathy-SLC6A9)
- [Glycine Cleavage System](Glycine-Cleavage-System)
- [Clinical Phenotypes of NKH](Clinical-Phenotypes-of-NKH)
- [Diagnosis of NKH](Diagnosis-of-NKH)
- [Emerging and Candidate Genetic Causes](Emerging-and-Candidate-Genetic-Causes)
- [Treatment and Management of NKH](Treatment-and-Management-of-NKH)
