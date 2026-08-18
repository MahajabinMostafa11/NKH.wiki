---
type: concept
up: "[[Home_NKH]]"
concept: "[[Glycine-Cleavage-System]]"
source: "[[Publications-NKH-Corpus]]"
created: "2026-08-17"
timestamp: "2026-08-18T02:44:56Z"
---

# Emerging and Candidate Genetic Causes

Genes referenced in the NKH literature alongside the three confirmed causes ([GLDC](GCE1-GLDC), [AMT](GCE2-AMT), [SLC6A9](GLYT1-Encephalopathy-SLC6A9)), but not carrying a confirmed `mondo:` id on this wiki. Per [SCHEMA_NKH](SCHEMA_NKH#mondo-grounding), a candidate gene stays prose-only here unless independently confirmed live against Monarch — see that page for the full verification bar and the log of past promotion/hold decisions.

## GCSH — pathogenic variants now established, but held as candidate pending review

This wiki's initial premise was that a `GCSH` candidate variant had been reclassified by OMIM as a variant of unknown significance, consistent with the largest systematic screen at the time finding zero `GCSH` mutations across 69 families (Kure et al., *Human Mutation* 2006, PMID:16450403) and a separate neural-tube-defect screen finding nothing in `GCSH` either (PMID:22171071).

That premise is now superseded by more recent literature: a 2021 report of a biallelic start-loss variant in two unrelated Indian families (PMID:33890291) and a 2023 cohort of six patients spanning a phenotype "from neonatal fatal glycine encephalopathy to an attenuated phenotype" (Turgeon et al., *Human Molecular Genetics* 2023, PMID:36190515, 15 citations) — the H-protein's *dual* role in both glycine cleavage and lipoate synthesis for other mitochondrial enzymes ("moonlighting"), explaining why disease extends beyond classic NKH biochemistry. Monarch's live KG reflects this: `MONDO:0957382` ("multiple mitochondrial dysfunctions syndrome 7," exact synonym "GCSH-related glycine encephalopathy," exact xref `OMIM:620423`, not deprecated) carries a causal gene-disease edge sourced directly from OMIM itself (`GCSH --biolink:causes--> MONDO:0957382`).

Despite this confirmed, non-deprecated, OMIM-sourced entry, `GCSH` is deliberately **held as a candidate rather than promoted to its own subtype page** (decision made 2026-08-18): OMIM's own nomenclature classifies it under "multiple mitochondrial dysfunctions syndrome," not "glycine encephalopathy 3" — signaling that GCSH's disease may be its own nosological category rather than a third parallel subtype of classic NKH, unlike [SLC6A9](GLYT1-Encephalopathy-SLC6A9), where OMIM used "atypical glycine encephalopathy" naming directly. Revisit this if asked or if further evidence resolves the classification question.

## Variant NKH (lipoate/Fe-S biogenesis defects) — related but each gene has its own distinct disease identity

A 2014 study identified patients with the NKH biochemical picture (deficient glycine cleavage enzyme activity) but no mutations in `AMT`, `GLDC`, or `GCSH` at all — terming this group "variant nonketotic hyperglycinemia." The cause was traced to mutations in `LIAS`, `BOLA3`, and `GLRX5`, genes involved in lipoate cofactor synthesis and iron-sulfur cluster biogenesis, which the glycine cleavage system's H-protein depends on (PMID:24334290).

Checking each gene's own confirmed OMIM/MONDO disease entry (live Monarch API, 2026-08-18) shows none of them are classified as glycine-encephalopathy subtypes at all — each has a distinct primary disease identity where NKH-like biochemistry is one presenting feature, not the defining nosology:

| Gene | Confirmed MONDO/OMIM disease |
|---|---|
| `LIAS` | Lipoic acid synthetase deficiency (`MONDO:0013762` / `OMIM:614462`) |
| `BOLA3` | Multiple mitochondrial dysfunctions syndrome 2 (`MONDO:0013675` / `OMIM:614299`) |
| `GLRX5` | Sideroblastic anemia 3 (`MONDO:0014804` / `OMIM:616860`); spasticity-ataxia-gait anomalies syndrome (`MONDO:0014803` / `OMIM:616859`) |

This confirms the original call: variant NKH is a genetically distinct route to the same biochemical phenotype, not a third confirmed cause of classic NKH — flagged here for completeness, not given a `mondo:` id on this wiki (each gene already has its own confirmed disease id, just not one that belongs in an NKH-scoped wiki).

## See also

- [Glycine Cleavage System](Glycine-Cleavage-System)
- [GCE1 (GLDC)](GCE1-GLDC)
- [GCE2 (AMT)](GCE2-AMT)
- [GLYT1 Encephalopathy (SLC6A9)](GLYT1-Encephalopathy-SLC6A9)
- [Publications NKH Corpus](Publications-NKH-Corpus)
