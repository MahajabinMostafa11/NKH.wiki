---
type: entity
up: "[[Home_NKH]]"
related: "[[Glycine-Cleavage-System]]"
mondo: "MONDO:0015010"
source: "[[Publications-NKH-Corpus]]"
created: "2026-08-18"
timestamp: "2026-08-18T02:56:05Z"
---

# GLYT1 Encephalopathy (SLC6A9)

A confirmed, genetically distinct cause of glycine encephalopathy: biallelic loss-of-function variants in `SLC6A9`, which encodes GLYT1, the glycine transporter responsible for synaptic glycine reuptake. `MONDO:0015010` — OMIM itself names this entry "atypical glycine encephalopathy," exact xref `OMIM:617301` (verified live against the Monarch API: not deprecated, and the causal gene-disease edge is sourced directly from OMIM, `SLC6A9 --biolink:causes--> MONDO:0015010`, the only gene with that strength of association to this MONDO id — `GLDC`, `AMT`, and `GCSH` show up only via the weaker `gene_associated_with_condition` predicate, reflecting differential-diagnosis overlap, not causation of this specific entry).

## Why this is a separate entity, not a third glycine-cleavage-system subtype

Unlike [GCE1 (GLDC)](GCE1-GLDC) and [GCE2 (AMT)](GCE2-AMT), GLYT1 encephalopathy is not a defect of the [glycine cleavage system](Glycine-Cleavage-System) itself — GLYT1 is not one of its four protein components. The mechanism is impaired glycine *reuptake* (elevated extracellular/CSF glycine from reduced clearance) rather than impaired glycine *degradation*. OMIM's own "atypical glycine encephalopathy" naming places it inside the broader glycine-encephalopathy disease family by phenotype, even though its molecular cause sits outside the glycine cleavage system — hence the `related:` (not `concept:`) edge to that page.

## Genetics

- Gene: `SLC6A9` (GLYT1)
- First described in 2016 by two independent groups: a consanguineous family with a homozygous missense variant (c.1219A>G, p.Ser407Gly) disrupting the transporter's ion-binding site (Alfadhel et al., *Human Genetics* 2016, PMID:27481395), and four individuals from two families with facial dysmorphism, arthrogryposis, and respiratory failure at birth (Eulenburg et al., *American Journal of Human Genetics* 2016, PMID:27773429).
- Further phenotypic delineation in 2021 (PMID:33269555) described a novel frameshift variant (c.997delC) and consolidated the presentation across the (then) four known families: neonatal hypotonia, respiratory failure, encephalopathy, myoclonic jerks, dysmorphic features, and arthrogryposis.
- `SLC6A9` variants have also been separately implicated in adolescent idiopathic scoliosis via a distinct impaired-glycine-neurotransmission mechanism (PMID:37962965) — a different phenotype from GLYT1 encephalopathy, underscoring that this gene's disease associations span more than one distinct condition.

## Clinical distinction from GCE1/GCE2

CSF glycine elevation in GLYT1 encephalopathy tends to be milder than in classical [GCE1](GCE1-GLDC)/[GCE2](GCE2-AMT), and arthrogryposis/dysmorphic features are a more prominent part of the reported phenotype than in classic glycine-cleavage-system NKH. Diagnostically, this makes it a differential to rule out when a patient's biochemical picture resembles NKH but `GLDC`/`AMT`/`GCSH` sequencing is negative.

## See also

- [Glycine Cleavage System](Glycine-Cleavage-System) — the enzyme complex this disorder does *not* involve
- [GCE1 (GLDC)](GCE1-GLDC)
- [GCE2 (AMT)](GCE2-AMT)
- [Emerging and Candidate Genetic Causes](Emerging-and-Candidate-Genetic-Causes) — remaining candidates without a confirmed mondo: id (GCSH, variant-NKH genes)
- [Diagnosis of NKH](Diagnosis-of-NKH)
- [Publications NKH Corpus](Publications-NKH-Corpus)
