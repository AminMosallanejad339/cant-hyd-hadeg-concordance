# Benchmarking CANT-HYD and HADEG on Petroleum-Associated Genomes: A Controlled Concordance Study

**Applicant:** Amin Mosallanejad  
**Field:** Environmental Bioinformatics / Metagenomics / Data Science  
**Version:** revised draft, 5 Dec 2026

## 1. Summary

The hydrocarbon-degradation potential inferred from a genome depends on the annotation database used. This project measures how much. CANT-HYD (37 phylogeny-derived HMMs) and HADEG (451 experimentally supported proteins) are applied to the same 3,334 petroleum-associated genomes of the PaGeD collection, using the same predicted proteomes. Each database is run twice: with its authors' native method and with a harmonized method shared by both. Comparing the two runs separates differences caused by the search method from differences caused by database content. Agreement is measured per enzyme family, substrate and phylum, and discordant calls are adjudicated on a random sample by phylogenetic placement and domain checks.

**Deliverables:** (1) a curated crosswalk between the two databases, (2) a concordance table by phylum and substrate, (3) an open, reproducible workflow. The result tells users which hydrocarbon-degradation signals are robust to the choice of database and which are artifacts of it.

## 2. Background and research gap

Hydrocarbon-degradation genes are easy to misannotate because they often resemble genes of unrelated pathways (Khot 2022). CANT-HYD addresses this with 37 curated HMMs for marker genes of aerobic and anaerobic alkane and aromatic degradation; it was validated on 72 genomes of known degraders, 62 of which were consistent with experimental data (Khot 2022). HADEG takes a different route: 451 proteins with experimental evidence (259 petroleum hydrocarbon degradation, 160 plastic degradation, 32 biosurfactant production), aerobic pathways only (Rojas-Vargas 2023).

Both resources are used independently, yet a literature search found no study that applies both to one genome set and quantifies where they agree. *[Author: repeat and date this search, with query terms, before submission, so the "no study" claim is verifiable.]* The HADEG authors describe CANT-HYD only qualitatively (Rojas-Vargas 2022 preprint).

The test set, PaGeD, contains 3,334 curated prokaryotic genomes from reservoirs, produced waters and polluted sites, forming 2,522 species-level units; more than half are previously undescribed taxa (Hidalgo-Martinez 2026 preprint). Databases built from known degraders may disagree most where the biology is least characterized, which makes PaGeD a demanding test.

**Practical motivation.** In treatment-plant operations, monitoring usually stops at physicochemical parameters, so a performance drop often has no identified microbial cause. Reliable gene-based annotation is a precondition for linking genomes to such events. *[Author: insert one concrete plant case (anonymized) where a performance loss stayed unexplained.]*

## 3. Scope: what can be compared

The databases overlap only partly, so the comparison is restricted to the shared part: aerobic alkane and aromatic degradation, mainly the enzymes that activate the hydrocarbon. Anaerobic pathways exist only in CANT-HYD; alkene, plastic and biosurfactant genes exist only in HADEG. CANT-HYD targets activation enzymes (Khot 2022), so downstream steps such as catechol cleavage cannot be compared head to head.

| Feature | CANT-HYD | HADEG |
| --- | --- | --- |
| Construction | 37 phylogeny-derived HMMs from literature-identified activation enzymes | 451 manually curated proteins with experimental evidence |
| Coverage | Aerobic and anaerobic alkane and aromatic degradation | Aerobic alkane, alkene, aromatic, plastic, biosurfactant |
| Native search | hmmsearch (HMMER 3.2.1), trusted and noise cutoffs | KofamKOALA plus Proteinortho, identity 50, connectivity 0.3 |
| Reported validation | 62 of 72 known-degrader genomes consistent | 94.7% correct annotations (1,335 of 1,410) in the authors' tests |

## 4. Questions and hypotheses

**Main question:** on the same proteomes, how often do CANT-HYD and HADEG make the same call, and why do they differ when they do not?

1. **H1, family dependence.** Agreement is substantial (Cohen's kappa >= 0.6) for well-defined single-function families such as alkane hydroxylases and ring-hydroxylating dioxygenases, and lower for families whose homologs are often misannotated.
2. **H2, method versus content.** Most native-pipeline discordance comes from search method and thresholds and shrinks after harmonization; the remainder is attributable to database content.
3. **H3, novelty.** Discordance increases with taxonomic novelty (lack of classification at genus or family rank), so the databases diverge most in the undescribed taxa that make up over half of PaGeD.

## 5. Methods

1. **Genome set and QC.** Take PaGeD genomes, re-check completeness and contamination (MIMAG medium quality or better: >= 50% complete, < 10% contaminated), classify with GTDB-Tk, and keep one representative per species-level cluster for the primary analysis. Fallback if bulk download is impossible: Genome Repository of Oil Systems (about 2,000 MAGs).
2. **One proteome per genome.** Predict genes once with Prodigal and give the same protein FASTA to both databases, removing gene calling as a source of difference.
3. **Native arm.** CANT-HYD with hmmsearch, recording hits above the trusted and the noise cutoff separately (Khot 2022). HADEG with the authors' settings (Proteinortho, identity 50, connectivity 0.3), repeated at identity 25 and 75 (Rojas-Vargas 2022 preprint).
4. **Harmonized arm.** Search both knowledge bases with the same engine: build HMMs from HADEG enzyme families and search with hmmsearch, and search CANT-HYD seed sequences with DIAMOND if the repository provides them.
5. **Crosswalk.** Map each CANT-HYD HMM to HADEG proteins by enzyme family, EC or KO number and substrate; label each link one-to-one, one-to-many or no counterpart. Two reviewers fill it independently and resolve differences by discussion.
6. **Call table.** For each genome and crosswalk family, record present or absent under each arm and threshold.

## 6. Validation and statistics

- **Agreement metrics:** Cohen's kappa, Jaccard index, and positive and negative agreement (kappa misleads for rare features), per enzyme family, substrate and phylum, with 95% bootstrap intervals resampling species clusters.
- **H2:** compare discordance between native and harmonized arms and across the threshold grid; the drop after harmonization estimates the method-driven share.
- **H3:** model per-genome discordance against taxonomic novelty with a mixed model, phylum as a random effect.
- **Adjudication:** for each discordance class, check a random sample of about 30 calls by phylogenetic placement against characterized references and by domain architecture. This estimates precision per database and family; it is expert adjudication, not ground truth.
- **External check:** use the 72 experimentally characterized genomes of the CANT-HYD paper (its Supplementary Table 3) to estimate sensitivity of both databases (Khot 2022).
- **Pre-specification:** fix metrics, thresholds and the H1 criterion before the full run.

## 7. Pilot and go/no-go criteria

A 100-genome pilot (WP3) tests the pipeline and gives run-time estimates. The full run proceeds only if: (a) both arms run without manual intervention on all 100 genomes; (b) at least *[N, to be set]* crosswalk families have a counterpart in both databases; (c) the call table is reproducible across two independent runs. Otherwise the scope is narrowed to the families that pass.

## 8. Work packages and deliverables

| Work package | Tasks | Output | Weeks |
| --- | --- | --- | --- |
| WP1 Data | Obtain PaGeD genomes, QC, taxonomy, dereplication | Curated genome list and proteomes | 4 |
| WP2 Crosswalk | Map CANT-HYD HMMs to HADEG proteins | Reviewed crosswalk table | 4 |
| WP3 Pipeline | Native and harmonized arms, 100-genome pilot | Versioned workflow with tested environments | 6 |
| WP4 Full run | Annotate all genomes, build call table | Call table with all thresholds | 3 |
| WP5 Analysis | Concordance, H1 to H3, adjudication, external check | Concordance table by phylum and substrate | 6 |
| WP6 Reporting | Methods paper, repository release | Manuscript and public repository | 5 |

WP1 and WP2 can run in parallel, so elapsed time is shorter than the 28-week sum. *[Author: state the elapsed total.]*

**Public outputs:** a GitHub repository (workflow, parameters, tool versions, MIT licence, Zenodo DOI), the crosswalk and call tables, and a Galaxy workflow for tools available there, which records provenance automatically (Goecks 2010). Heavy steps run on a server or Galaxy; a laptop is enough for analysis and plotting.

## 9. Indicative budget

*[Author: indicative only; adjust to the target funder and to who actually performs the work.]*

| Item | Note | Amount (EUR) |
| --- | --- | --- |
| Compute (server or cloud) | Annotation of 3,334 genomes, two arms, threshold grid | *[to estimate from pilot]* |
| Personnel | Applicant time; second crosswalk reviewer | *[to set]* |
| Open-access publication | Methods paper | *[to set]* |

## 10. Risks and limitations

| Risk | Effect | Mitigation |
| --- | --- | --- |
| PaGeD genomes cannot be downloaded in bulk | Delay or smaller set | Use accessions from platform metadata, or fall back to the Genome Repository of Oil Systems |
| Incomplete MAGs | Absence of a gene is not proof it is missing | Report completeness; repeat on high-quality genomes only |
| Crosswalk is partly subjective | Bias in family-level agreement | Two independent reviewers; report unmapped links |
| No true gold standard | Agreement is not accuracy | Adjudicated samples and the 72 phenotyped genomes, reported as estimates |
| Scope limited to aerobic activation steps | Results do not cover anaerobic or downstream pathways | State scope in every result title and in the conclusions |
| PaGeD pre-publication status | Numbers may change | Cite the version used and record its date |

In silico annotation cannot confirm that a gene is expressed or functional. This study measures annotation consistency, not degradation capacity.

## 11. Why me

I have 17 years of experience at South Pars, monitoring laboratory results and chemical-injection rates to control the quantity and quality of treated water and wastewater, which gives me an operational understanding of the systems that PaGeD genomes come from. My master's thesis in chemistry assessed aerobic biological degradation of hydrocarbon sludge, supplying the microbiological background for interpreting degradation pathways. A second master's thesis, in data science, applied machine learning to wastewater process performance, so I bring modeling and statistical skills. I am completing a comprehensive multi-omics bioinformatics course with hands-on genomic pipelines. *[Author: add one concrete bioinformatics output already produced, e.g. a pipeline or analysis with a link to the GitHub repository.]*

## 12. References

1. Khot V, et al. (2022). CANT-HYD: a curated database of phylogeny-derived hidden Markov models for annotation of marker genes involved in hydrocarbon degradation. *Frontiers in Microbiology*. DOI: 10.3389/fmicb.2021.764058
2. Rojas-Vargas J, et al. (2023). HADEG: a curated hydrocarbon aerobic degradation enzymes and genes database. *Computational Biology and Chemistry*. DOI: 10.1016/j.compbiolchem.2023.107966
3. Rojas-Vargas J, et al. (2022). HADEG preprint. *bioRxiv*. DOI: 10.1101/2022.08.30.505856
4. Hidalgo-Martinez et al. (2026). PaGeD. Research Square preprint, DOI: 10.21203/rs.3.rs-9012371/v1. *[Author: a journal version may exist (Microorganisms, DOI 10.3390/microorganisms14102197); verify and cite one version.]*
5. Goecks J, et al. (2010). Galaxy. *Genome Biology*. DOI: 10.1186/gb-2010-11-8-r86

*[Author: the following were in the earlier list but are not cited in the text: Karthikeyan 2020, Hossain 2024, Rojas-Vargas 2024 (PLoS ONE), Afgan 2018, Brzeszcz and Kaszycki 2018, Rezaei Somee 2022. Cite each where it supports a claim, or remove it.]*
