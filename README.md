# Benchmarking CANT-HYD and HADEG on Petroleum-Associated Genomes

A controlled concordance study of two hydrocarbon-degradation annotation databases.

**Status: Proposal.** No results have been produced yet. The pilot workflow (100 genomes) is the next milestone.

## Question

On the same predicted proteomes, how often do CANT-HYD and HADEG make the same call, and why do they differ when they do not?

## Why it matters

Hydrocarbon-degradation genes are easy to misannotate, and the two databases are built differently:

|               | CANT-HYD                                              | HADEG                                                    |
| ------------- | ----------------------------------------------------- | -------------------------------------------------------- |
| Construction  | 37 phylogeny-derived HMMs                             | 451 proteins with experimental evidence                  |
| Coverage      | Aerobic and anaerobic alkane and aromatic degradation | Aerobic alkane, alkene, aromatic, plastic, biosurfactant |
| Native search | hmmsearch (HMMER) with trusted and noise cutoffs      | KofamKOALA plus Proteinortho                             |

No study found so far applies both to one genome set and measures where they agree.

## Design

- **Test set:** PaGeD, 3,334 petroleum-associated prokaryotic genomes (preprint; record the version and date used). Fallback: Genome Repository of Oil Systems.
- **Same proteomes for both:** one Prodigal run per genome.
- **Two arms per database:** the authors' native method, and a harmonized method shared by both, so method effects can be separated from database-content effects.
- **Scope:** aerobic alkane and aromatic activation steps only, the part the two databases share.
- **Crosswalk:** curated table mapping each CANT-HYD model to HADEG proteins, filled by two reviewers independently.

## Hypotheses (fixed before the full run)

1. **H1:** agreement (Cohen's kappa of at least 0.6) is high for well-defined single-function families and lower for often-misannotated ones.
2. **H2:** most native-pipeline discordance is method-driven and shrinks after harmonization.
3. **H3:** discordance rises with taxonomic novelty.

## Metrics

Cohen's kappa, Jaccard index, positive and negative agreement, per enzyme family, substrate and phylum, with 95% bootstrap intervals resampling species clusters. About 30 discordant calls per class are adjudicated by phylogenetic placement and domain checks. 72 phenotyped genomes from the CANT-HYD paper give an external sensitivity check.

## Repository layout

```
docs/        proposal and report (PDF)
workflow/    Snakemake workflow (stub, in progress)
envs/        conda environment files
config/      parameters and thresholds
data/        accession lists only, no raw data
results/     tables and figures (empty until the pilot runs)
```

## Roadmap

| Step          | Output                                    | Status      |
| ------------- | ----------------------------------------- | ----------- |
| WP1 Data      | Curated genome list and proteomes         | Not started |
| WP2 Crosswalk | Reviewed crosswalk table                  | Not started |
| WP3 Pipeline  | Versioned workflow and 100-genome pilot   | Stub only   |
| WP4 Full run  | Call table, all thresholds                | Not started |
| WP5 Analysis  | Concordance table by phylum and substrate | Not started |
| WP6 Reporting | Manuscript and repository release         | Not started |

## Limitations

This study measures annotation consistency, not degradation capacity. Agreement between databases is not accuracy, and incomplete genomes make absence of a gene weak evidence.

## References

- Khot et al. (2022), CANT-HYD, *Frontiers in Microbiology*, DOI 10.3389/fmicb.2021.764058
- Rojas-Vargas et al. (2023), HADEG, *Computational Biology and Chemistry*, DOI 10.1016/j.compbiolchem.2023.107966
- Rojas-Vargas et al. (2022), HADEG preprint, bioRxiv
- Hidalgo-Martinez et al. (2026), PaGeD, Research Square preprint, DOI 10.21203/rs.3.rs-9012371/v1

## License

Code: MIT. Documents: see `docs/`.

## Author

Amin Mosallanejad