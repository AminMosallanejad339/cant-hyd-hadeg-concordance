# Course Report: From Data to Idea to Grant Proposal — Benchmarking CANT-HYD and HADEG on Petroleum-Associated Genomes

Dec 4, 2026 · @Amin

## Abstract

Choosing which research idea to pursue is itself a research decision. This report documents how three candidate projects in microbial bioinformatics were generated from operational experience and public data, scored against explicit criteria, and narrowed to one grant proposal: a controlled concordance study of the CANT-HYD and HADEG hydrocarbon-degradation databases. The selected project applies both databases to the same predicted proteomes of 3,334 petroleum-associated genomes (PaGeD), runs each with its native and with a harmonized search method, and measures agreement per enzyme family, substrate and phylum. Three hypotheses are pre-specified: agreement depends on enzyme family (H1), most native-pipeline discordance is method-driven (H2), and discordance grows with taxonomic novelty (H3). A random sample of discordant calls is checked by phylogenetic placement, and 72 experimentally characterized genomes give an external sensitivity check. The proposal sets out six work packages totalling 28 weeks if run in sequence, a risk register, and open deliverables: a crosswalk table, a call table and a reproducible workflow. In a weighted scorecard the project ranked first (4.00 of 5) ahead of two alternatives. No benchmark results are reported here; the work is at the proposal stage.

**Keywords:** hydrocarbon degradation; genome annotation; CANT-HYD; HADEG; benchmarking; reproducibility; grant proposal

## 1. Introduction

Hydrocarbon-degradation potential inferred from a genome depends on which annotation database is used, and nobody has yet measured by how much. Hydrocarbon-degradation genes are easy to misannotate because they often resemble genes of unrelated pathways (Khot et al. 2022).

Two resources address this problem in different ways. CANT-HYD provides 37 curated hidden Markov models (HMMs) for marker genes of aerobic and anaerobic alkane and aromatic degradation, validated on 72 genomes of known degraders, of which 62 were consistent with experimental data (Khot et al. 2022). HADEG collects 451 proteins with experimental evidence: 259 for petroleum hydrocarbon degradation, 160 for plastic degradation and 32 for biosurfactant production, covering aerobic pathways only (Rojas-Vargas et al. 2023). Both are used on their own. A literature search found no study that applies both to one genome set and quantifies where they agree; the HADEG authors describe CANT-HYD only qualitatively (Rojas-Vargas et al. 2022, preprint).

The test set is PaGeD, 3,334 curated prokaryotic genomes from reservoirs, produced waters and polluted sites, forming 2,522 species-level units of which more than half are previously undescribed taxa (Hidalgo-Martinez et al. 2026, preprint). Databases built from known degraders may disagree most where the biology is least characterized, which makes this set a demanding test.

The practical motivation is operational. Treatment-plant monitoring usually stops at physicochemical parameters, so a performance drop often has no identified microbial cause, and reliable gene-based annotation is a precondition for linking genomes to such events. *[Author to insert one concrete plant case where a performance loss stayed unexplained.]*

**Objectives.** The main question is: on the same proteomes, how often do CANT-HYD and HADEG make the same call, and why do they differ when they do not? The report has two aims:

1. To show how the project was chosen from three candidates (Sections 2 and 3).
2. To present the selected idea as a grant proposal (Section 3) and check it against common proposal errors (Section 4).

## 2. Methods

The idea was chosen in three steps: generate candidates from data, score them against fixed criteria, and test the winner against a proposal checklist.

### 2.1 Idea generation: from data to candidate ideas

Candidates came from three inputs. The first was operational experience: the author's 17 years of monitoring treated water and wastewater at South Pars, where performance drops often lack an identified microbial cause. The second was a literature gap search on hydrocarbon-degradation annotation and activated-sludge metagenomics. The third was a check of which public resources exist (PaGeD, public activated-sludge metagenomes, the CANT-HYD and HADEG databases) and what each could support without new sequencing. Each candidate was written as a short draft proposal with aims, methods, timeline and risks. *[Author to confirm that these three inputs match the process followed in session 1.]*

### 2.2 Idea evaluation

Each candidate was scored from 1 (poor) to 5 (strong) on five criteria. The weighted sum gives a score out of 5.

| Criterion                        | Weight | What a   high score means                                    |
| -------------------------------- | ------ | ------------------------------------------------------------ |
| Novelty and clarity of the gap   | 25%    | A specific, checkable gap; no existing study doing the  same |
| Feasibility with public data     | 25%    | Data and metadata exist and can be obtained; a pilot is  possible |
| Computational cost               | 15%    | Low cost for the pilot; scaling is optional (high score =  low cost) |
| Fit with the author's background | 15%    | Draws on operational, chemistry, data-science and  bioinformatics experience |
| Publication and portfolio value  | 20%    | Yields a citable output and an open, reusable repository     |

The weights favour novelty and feasibility because a grant reviewer asks first whether the question is new and whether it can be answered with the stated resources.

### 2.3 Proposal review

The selected proposal was checked against a list of common proposal errors (Appendix B), drawn from the second session of the course. The checklist covers the problem statement, aims, methods, feasibility, risks, budget and the author's qualifications.

### 2.4 Limits of the procedure

The scores are the author's own judgement, not an independent panel's, and the weights were fixed by the author. The scorecard therefore documents a reasoned choice; it does not prove that the winner is the best idea.

## 3. Results

The benchmark of CANT-HYD and HADEG scored highest (4.00 of 5) and was developed into the full proposal summarized in Section 3.3.

### 3.1 Candidate ideas

| ID   | Title                                                        | Core   question                                              | Main   data                                                  | Main   risk                                                  |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| A    | Benchmarking CANT-HYD and HADEG on petroleum-associated  genomes | How often do the two databases make the same call on the  same proteomes, and why do they differ? | PaGeD, 3,334 genomes                                         | Compute at full scale; PaGeD is a preprint                   |
| B    | Comparative ecology and biomarkers in petrochemical vs  municipal wastewater | Which taxa and pathways separate the two ecosystems?         | Public shotgun metagenomes (SRA, ENA)                        | Study and batch effects may drive the classifier; few  public petrochemical datasets |
| C    | Predicting activated-sludge performance from public  metagenomes | Can metagenomic features predict process performance and  stability? | Public activated-sludge metagenomes, e.g. a 828-metagenome  collection | Public data rarely carry performance metadata or time  series |

### 3.2 Scorecard

| Criterion   (weight)                   | A        | B        | C        |
| -------------------------------------- | -------- | -------- | -------- |
| Novelty and clarity of the gap (25%)   | 4        | 3        | 3        |
| Feasibility with public data (25%)     | 4        | 3        | 2        |
| Computational cost (15%)               | 3        | 4        | 3        |
| Fit with the author's background (15%) | 5        | 4        | 5        |
| Publication and portfolio value (20%)  | 4        | 3        | 4        |
| **Weighted score (out of 5)**          | **4.00** | **3.30** | **3.25** |

A wins mainly on feasibility and gap clarity: a 100-genome pilot is possible before any large commitment, and its three hypotheses can be tested. B and C share data and methods, so they were treated as one possible later project rather than two.

### 3.3 The selected proposal in brief

**Hypotheses.** H1: agreement (Cohen's kappa of at least 0.6) is high for well-defined single-function families, such as alkane hydroxylases and ring-hydroxylating dioxygenases, and lower for families often misannotated. H2: most native-pipeline discordance comes from search method and thresholds and shrinks after harmonization; what remains reflects database content. H3: discordance rises with taxonomic novelty, measured as lack of classification at genus or family rank.

**Scope.** Only the shared part of the two databases is compared: aerobic alkane and aromatic degradation, mainly the activation enzymes. Anaerobic pathways exist only in CANT-HYD; alkene, plastic and biosurfactant genes exist only in HADEG.

**Design.** Genomes are quality-checked (at least 50% complete, under 10% contaminated), classified with GTDB-Tk and dereplicated to one representative per species cluster. One Prodigal proteome per genome is given to both databases. Each database runs twice: once with its authors' native method and once with a harmonized method shared by both, so that differences from search method can be separated from differences in database content. A curated crosswalk maps each CANT-HYD model to HADEG proteins, filled independently by two reviewers.

**Validation.** Agreement is reported as Cohen's kappa, Jaccard index and positive and negative agreement, per enzyme family, substrate and phylum, with 95% bootstrap intervals that resample species clusters. About 30 discordant calls per class are adjudicated by phylogenetic placement and domain checks, and the 72 phenotyped genomes from the CANT-HYD paper give an external sensitivity check. Metrics and thresholds are fixed before the full run, after a 100-genome pilot.

**Work packages.**

| Work   package | Output                                    | Weeks |
| -------------- | ----------------------------------------- | ----- |
| WP1 Data       | Curated genome list and proteomes         | 4     |
| WP2 Crosswalk  | Reviewed crosswalk table                  | 4     |
| WP3 Pipeline   | Versioned workflow, 100-genome pilot      | 6     |
| WP4 Full run   | Call table with all thresholds            | 3     |
| WP5 Analysis   | Concordance table by phylum and substrate | 6     |
| WP6 Reporting  | Manuscript and public repository          | 5     |

**Open outputs.** A GitHub repository with workflow, parameters and tool versions; the crosswalk and call tables; and a Galaxy workflow where the tools are available.

**Main risks.** PaGeD genomes may not be downloadable in bulk (fallback: the Genome Repository of Oil Systems); incomplete MAGs make absence of a gene weak evidence (repeat on high-quality genomes only); the crosswalk is partly subjective (two reviewers, unmapped links reported). The study measures annotation consistency, not degradation capacity.

## 4. Discussion

The process favoured the idea whose question is narrow, testable and runnable in stages, over two broader ideas that depend on metadata the public record may not hold.

### 4.1 Why the benchmark ranked first

Idea A asks a question with a measurable answer: the proportion of calls on which two databases agree, and how much of the disagreement comes from search method. Its pilot of 100 genomes tests the whole pipeline at low cost, and the hypotheses are fixed before the full run. Ideas B and C are attractive but weaker as first projects. B risks learning study and sequencing-batch effects instead of wastewater type, so it would need leave-one-study-out validation, and its expected AUC above 0.90 should not be stated before the data are seen. C depends on public metagenomes that carry performance metadata and time series, and the proposal itself makes a data inventory its first step. Both can follow later as one combined project once a data audit shows what exists.

### 4.2 Proposal review against the common-error checklist

The review (Appendix B) found the proposal strong on problem statement, hypotheses, validation and risks. It found these gaps:

•    The proposal has a work plan but no budget section.

•    The "Why me" section still lacks one concrete bioinformatics output, and the plant case in the Introduction is still to be written.

•    The study rests on PaGeD, which is a preprint; the version and date used must be recorded and a journal version checked before submission.

•    The reference list repeats some entries in two formats, and several listed works are not cited in the text.

•    Reference details for 2026 sources were not verified independently for this report and must be checked before submission.

### 4.3 Value beyond the course

Because the proposal is stand-alone, its repository can be published independently of the course. Its public outputs (crosswalk, call table, workflow) give users a way to tell which hydrocarbon-degradation signals hold across databases and which depend on the database chosen.

## 5. Limitations and Conclusion

### 5.1 Limitations

•    **Self-scored ranking.** One person set the weights and scores; an independent panel could rank the ideas differently.

•    **No results yet.** The benchmark has not been run, so the report supports the choice of idea and the design, not any finding about the two databases.

•    **Scope.** The proposed study covers aerobic activation steps only. It cannot speak to anaerobic or downstream pathways, and in silico annotation cannot show that a gene is expressed or functional.

•    **No gold standard.** Agreement between databases is not accuracy. Adjudicated samples and the 72 phenotyped genomes give estimates, not ground truth.

•    **Data dependence.** The set rests on a preprint collection, and incomplete genomes make absence of a gene weak evidence.

### 5.2 Conclusion

Of three candidate projects, the CANT-HYD and HADEG concordance study scored highest (4.00 of 5), mainly on feasibility and a clearly stated gap. Its next steps are to close the gaps found in the checklist review (budget, a concrete bioinformatics output, verified references), run the 100-genome pilot, and publish the pilot workflow in an open repository. The two remaining ideas are kept as a possible combined second project, to start with an audit of which public metagenomes carry performance metadata.

## References

Only works cited in this report are listed. Details are taken from the project source file and were not independently re-verified for this report; check each before submission.

1. Khot et al. (2022). CANT-HYD database. *Frontiers in Microbiology*. DOI: [10.3389/fmicb.2021.764058](https://doi.org/10.3389/fmicb.2021.764058)
2. Rojas-Vargas et al. (2023). HADEG database. *Computational Biology and Chemistry*. DOI: [10.1016/j.compbiolchem.2023.107966](https://doi.org/10.1016/j.compbiolchem.2023.107966)
3. Rojas-Vargas et al. (2022). HADEG preprint with methods and thresholds. *bioRxiv*. [Full text](https://www.biorxiv.org/content/10.1101/2022.08.30.505856.full.pdf)
4. Hidalgo-Martinez et al. (2026). PaGeD collection of petroleum-associated prokaryotic genomes. Research Square preprint. DOI: [10.21203/rs.3.rs-9012371/v1](https://doi.org/10.21203/rs.3.rs-9012371/v1). A journal version may exist; check before submission.

*Article titles and author lists are left to be completed from the original records.*

## Appendix A. Scorecard rationale

| Criterion                       | A:   database benchmark                                      | B:   petrochemical vs municipal                     | C:   performance prediction                         |
| ------------------------------- | ------------------------------------------------------------ | --------------------------------------------------- | --------------------------------------------------- |
| Novelty and gap                 | 4: no study found applying both databases to one genome  set | 3: comparison is useful but similar surveys exist   | 3: gap is real but the data limit what can be shown |
| Feasibility                     | 4: pilot on 100 genomes; fallback genome set named           | 3: few public petrochemical datasets; batch effects | 2: metadata and time series may be missing          |
| Computational cost              | 3: heavy at full scale, light for the pilot                  | 4: standard profiling tools                         | 3: deep-learning part needs GPU time                |
| Fit with background             | 5: wastewater and hydrocarbon sludge experience plus  bioinformatics | 4: operational fit, standard methods                | 5: plant operations plus data-science thesis        |
| Publication and portfolio value | 4: crosswalk, call table and workflow are reusable           | 3: biomarker lists are common                       | 4: open pipeline and a data inventory are reusable  |

## Appendix B. Common-error checklist for grant proposals

Status is the author's reading of the proposal as drafted. "Open" items need action before submission.

| Check                                    | Status | Note                                                         |
| ---------------------------------------- | ------ | ------------------------------------------------------------ |
| Problem and gap stated with evidence     | Met    | Gap supported by the two database papers and a literature  search |
| Aims or hypotheses testable and specific | Met    | H1 to H3 with a numeric criterion for H1                     |
| Methods match the aims                   | Met    | Native versus harmonized arms isolate method from content    |
| Scope stated honestly                    | Met    | Aerobic activation steps only, repeated in the risks         |
| Feasibility shown                        | Partly | Pilot planned; bulk download of PaGeD not yet confirmed      |
| Risks and fallbacks listed               | Met    | Six risks with mitigations                                   |
| Timeline and work packages               | Met    | Six packages, 28 weeks in sequence                           |
| Budget                                   | Open   | No budget section in the current draft                       |
| Applicant qualifications evidenced       | Partly | One concrete bioinformatics output still to add              |
| Claims do not outrun the evidence        | Met    | States that annotation consistency is not degradation  capacity |
| References complete and consistent       | Open   | Duplicate formats; uncited entries; 2026 sources to verify   |
| Placeholders removed                     | Open   | Plant case and bioinformatics output                         |

 