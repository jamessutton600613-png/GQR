# Programme overhaul report — scientific correction and editorial continuity

**15 December 2026 · Internal, AI-assisted editorial self-review · Working policy for future upversions**

[Programme Index](../Programme_Index.md) · [Scientific correction register](audit-progress.md) · [News](../GQR%5ENEWS.md) · [Repository guide](repository-guide.md)

## 1. Audit overhaul: repairs at a glance

The November programme audit examined 991 compiled manuscript pages in Acts III–VI, together with earlier reconstructions, later work and selected Studio calculations. The 14 December corrective-publication campaign addressed eight articles. Their dates and version-specific DOI links are recorded in the Programme Index; the GQR73 publication screenshot was received after midnight on 15 December, but the record gives 14 December as its publication date.

| Corrective record | Principal repair | What survives or expands |
| --- | --- | --- |
| [GQR20](https://doi.org/10.5281/zenodo.25199161) | Waveguide/decoherence interpretation and claims against conventional MHD withdrawn; geometry alone does not determine stability. | Preserves plasma-edge and wall-stability questions; counterexamples distinguish geometry, evolution generator and transient amplification. |
| [GQR21](https://doi.org/10.5281/zenodo.25200277) | Macroscopic Shield equality and unsupported smart-wall performance claims withdrawn. | Bayesian monitoring, calibrated inference, diagnostic sensitivity and decisions under uncertainty. |
| [GQR49](https://doi.org/10.5281/zenodo.25197641) | Hessian degeneracy is not a universal collapse criterion; conditioning does not establish safety. | Retains plasma anti-catalysis objective; separates empirical boundary-risk index from physical stability. |
| [GQR36](https://doi.org/10.5281/zenodo.25206211) | Printed three-state dephasing loses trace; unrestricted static-generator exclusion is false. | Restores GKSL trace preservation; retains selected forward population and zero reverse endpoint; strengthens channel and ladder results. |
| [GQR55](https://doi.org/10.5281/zenodo.25208758) | Two-step Floquet reversal cannot split quasienergies; universal cadence and extrapolation not established. | Fixed-probe spectral weights, noncyclic three-step example, folded-branch controls and separate BCH check. |
| [GQR75](https://doi.org/10.5281/zenodo.25215529) | Closure-defect ranking requires support conditions; the proposed closed Euclidean integral is identically zero. | Conditional selection inequalities, explicit survival conditions and a defined input–response hysteresis measure. |
| [GQR76](https://doi.org/10.5281/zenodo.25215934) | Inherited GQR75 errors and unconditional persistence claims corrected. | Finite-state model distinguishes accessibility, memory and survival; demonstrates temporary finite-window buffering at matched dose. |
| [GQR73](https://doi.org/10.5281/zenodo.25216742) | Literal helicity of the specified planar current is identically zero. | Separates circulation from helicity; exact mirrored-mask control reproduces sign inversion and mixture cancellation without physical chirality. |

**Progress snapshot:** 22 correction/reconstruction/reassessment entries and 44 grouped outstanding or bounded findings in the [scientific correction register](audit-progress.md). These are register entries, not 66 independent errors, a completion percentage or an assessment of the entire programme's scientific validity. The register includes partial checks, historical withdrawals, distinct reassessments and pending publication questions. The repository overhaul also restored the canonical Markdown index, synchronized the JSON index, rebuilt the front page and reading routes, and labeled historical methods and kernel documentation without deleting the underlying research history.

Next specific mathematical repairs include GQR82/SM1 (matrix spectrum and damping regimes), GQR67/AFC7 (directional asymmetry bound) and GQR71 (ranking functions). Independent source recovery and physical validation remain separate work.

## 2. Why a second, editorial audit is needed

The research programme has experienced two different kinds of failure: mathematical or evidential errors in an original manuscript, and editorial displacement during an attempted correction. Correct mathematics does not automatically make a revision faithful to the original article. An AI-assisted replacement can be technically sound but change the research question, remove a useful unresolved hypothesis, lose the historical evidence, or occupy the DOI family of a different work.

This risk became particularly apparent in the GQR14–19 sequence. Distinct September mathematical-physics works entered some earlier DOI families. Their scientific merit is a separate question from whether they are suitable replacements. October–November critical editions and reconstructions recovered important parts of the original programme identity, without reinstating invalid evidence or universal claims. GQR18 remains incompletely reconciled.

The corrective strategy is therefore not simply to make each article less ambitious. It is to distinguish a necessary concession from a change of purpose, and to turn a failed inference into a better-specified research question wherever possible. A mathematical repair may also be an expansion.

**Two separate review axes**

| Scientific and mathematical review | Editorial continuity review |
| --- | --- |
| Are equations, units and assumptions correct? | Is the original research question still recognizable? |
| Are numerical results and source fingerprints reproducible? | Which original arguments, examples and motivations survive? |
| Which results are invalid or unsupported? | Has the revision altered the subject or programme role? |
| Are controls adequate and conclusions bounded? | Are new results genuine extensions or substitutions? |
| What remains untested or requires expert review? | What was removed, and was its removal scientifically necessary? |

Neither axis overrides the other. A high editorial score is not evidence that an equation is true. A correct equation does not excuse replacing the subject of a paper. The author remains responsible for the editorial decision and the scientific claims.

## 3. Editorial Continuity Index (ECI)

This proposed internal metric scores a revision **relative to its original research article**, not relative to a displaced intermediate version. It is an editorial heuristic, not a physical quantity, peer-review score, statistical measure or established external standard.

| Criterion | Weight | Question |
| --- | ---: | --- |
| Original research question | 40% | Is the original problem or motivating scientific ambition retained? |
| Substantive scientific arguments | 30% | Are valid arguments, findings and meaningful unresolved questions carried forward with their correct status? |
| Mathematical and experimental approach | 20% | Does the replacement repair or develop the original method, or explain why a different method is needed? |
| Programme identity and lineage | 10% | Are the article's identity, provenance and intellectual relationships preserved? |

For a fully documented future review, assign signed component scores Q, S, M and L on the common scale below, justify each score against the original and revised manuscripts, then compute:

`ECI = 0.40 Q + 0.30 S + 0.20 M + 0.10 L`

| Score | Editorial interpretation |
| ---: | --- |
| +10 | No substantive change of identity; a verbatim original is the reference point, even if it contains errors. Faithful additions can also approach this value. |
| +9 to +10 | Faithful repair or expansion with very high continuity. |
| +7 to +8.9 | Recognizable revision with explicit qualifications, replacements or extensions. |
| +5 to +6.9 | Major reconstruction; careful authorial review needed. |
| +1 to +4.9 | Substantial loss of original scientific content; favor a critical edition or separately identified companion. |
| 0 | Retraction of the original article's substantive contribution, rather than a replacement by a different subject. |
| Below 0 | Editorial displacement: increasing departure into another research question. |
| −10 | Completely irrelevant replacement. |

A formal full-article retraction is recorded as 0 by definition, with its disposition reported explicitly rather than inferred from a rounded weighted score. Withdrawal of a particular proof or calculation is recorded at claim level and need not make the entire critical edition score 0. A score near zero without formal retraction must not be labeled a retraction merely because of the number.

A high score must not be achieved by retaining a false statement as a result. An invalid argument can be preserved in the historical record, explicitly withdrawn, and its motivating question retained as an unresolved hypothesis. An expansion flag is recorded separately; the scale does not penalize new material simply for being new.

### Status of the initial scores

The estimates below reproduce the 15 December internal editorial discussion. They are provisional judgments informed by the proposed weights, not measurements derived from separately recorded component scores or a new exhaustive line-by-line comparison. Historical negative estimates are retrospective, not recovered numerical scores from the earlier review. For future articles, record the four component scores and their evidence explicitly, and mark missing evidence or disputed assessments rather than inventing precision.

## 4. Editorial continuity of the eight December releases

| Article | ECI (provisional) | Editorial character | Reason for concession / remaining authorial question |
| --- | --- | --- | --- |
| [GQR20](https://doi.org/10.5281/zenodo.25199161) | +5.8 | Reconstruction | Authorial review: recover the motivating reactor-control questions without reinstating unsupported physics. |
| [GQR21](https://doi.org/10.5281/zenodo.25200277) | +7.2 | Reconstruction + expansion | Adaptive-wall architecture remains a proposed research direction, not a validated controller. |
| [GQR49](https://doi.org/10.5281/zenodo.25197641) | +8.2 | Qualification | Calibrate risk, transport and geometry independently. |
| [GQR36](https://doi.org/10.5281/zenodo.25206211) | +9.5 | Direct repair + expansion | Historical notebooks and downstream calculations not all replayed. |
| [GQR55](https://doi.org/10.5281/zenodo.25208758) | +7.6 | Reinterpretation + expansion | Recover original graphene sweeps and distinguish physical butterfly jumps from representational ones. |
| [GQR75](https://doi.org/10.5281/zenodo.25215529) | +7.8 | Theorem repair + expansion | Historical application claims still require verification. |
| [GQR76](https://doi.org/10.5281/zenodo.25215934) | +7.4 | Reconstruction + expansion | Common-hazard assumption matters; historical applications not reproduced. |
| [GQR73](https://doi.org/10.5281/zenodo.25216742) | +7.0 | Observable reinterpretation + expansion | Historical D/L outputs and original simulation code remain to be reconciled. |

Mean of these eight provisional scores: **+7.6/10** (unweighted across articles). Six are classified as containing substantive mathematical or conceptual expansions. Neither statistic measures scientific validation, percentage of original claims proved, or reviewer approval.

GQR36 is a particularly clear example of a faithful repair. The historical benchmark's selected site-3 forward occupation of approximately 28.657% is unchanged, while the incorrect full-space trace of approximately 81.716% after AB is restored to 100%. The original phenomenon survives and the mathematical conditions are clarified.

GQR20 deserves closer authorial review because its original reactor-waveguide mechanism is retained principally as an analogy. GQR55 and GQR73 introduce mathematically verified alternative explanations or controls, but they do not establish that those alternatives caused the historical numerical features. GQR75–76 correct shared theorems while leaving historical applications open. None of these qualifications should be confused with abandonment of the original research question.

## 5. GQR14–19: lessons from the displacement and recovery

| Article | Earlier displacement estimate | Recovered/current ECI | Editorial lesson |
| --- | ---: | ---: | --- |
| [GQR14](https://doi.org/10.5281/zenodo.23341646) | Not scored | +3.5 | Original computational proof withdrawn (claim-level score 0); research question and source audit retained. The critical edition must not be read as a restored proof. |
| [GQR15](https://doi.org/10.5281/zenodo.23342872) | ≈ −6 | +5.9 | Curvature–information bridge question and historical manuscript restored; 8F4I bridge evidence and unsupported derivations withdrawn. Original pages retained within the critical edition. |
| [GQR16](https://doi.org/10.5281/zenodo.23984591) | ≈ −8 | +6.3 | Recovered geometry, quantum flow and responding molecular framework; expanded by a worked example, without identifying configuration-space geometry with gravity. |
| [GQR17](https://doi.org/10.5281/zenodo.23984062) | ≈ −8 | +7.4 | Recovered coordinated dependency through modulation, phase-sensitive response and separate loss/dephasing/reset models. |
| [GQR18](https://doi.org/10.5281/zenodo.21479959) | Not scored | Pending | Original field-agnostic work recovered; tiling and September network papers must remain distinct. Scientific reconstruction and definitive numbering remain open. |
| [GQR19](https://doi.org/10.5281/zenodo.24114813) | ≈ −9 | +7.5 | Recovered biological machinery question and expanded throughput, clearance, downstream loading and evolutionary compatibility; unsupported membrane-wide coherence and universal Shield protection removed. |

The negative values are provisional judgments of *editorial* departure for the September substitutions, not judgments of the scientific quality of those distinct papers. The historical scores themselves were not recovered. Exact versions and distinct-work identities are documented in the [Programme Index](../Programme_Index.md). The restored editions do not validate the withdrawn results. GQR18 is not represented as a completed recovery of the scientific argument.

## 6. Other corrective and reassessment records

| Article | ECI (provisional) | Character / present limit |
| --- | ---: | --- |
| [GQR11](https://doi.org/10.26434/chemrxiv-2025-dccdw/v3) | +8.0 | Attribution and conceptual clarification; reported v3 and affiliation metadata to confirm. |
| [GQR12](https://doi.org/10.5281/zenodo.25013053) | +7.7 | Mathematical reconstruction, corrected scores and descriptor distinctions; v4.1 deposit unconfirmed. |
| [GQR47](https://doi.org/10.5281/zenodo.25017358) | +9.2 | Faithful comparator repair and exact counterexamples. |
| [GQR50](https://doi.org/10.5281/zenodo.25017575) | +8.7 | Qualified resource properties and contraction bounds. |
| [GQR51](https://doi.org/10.5281/zenodo.18751738) | +8.6 | Mathematical repair and sharper relaxation bounds; exact corrective version DOI pending. |
| [GQR66](https://doi.org/10.5281/zenodo.25018817) | +8.1 | Supplementary critical assessment; explicit arithmetic and growth-bound limitations, not a proof. |
| [GQR88](https://doi.org/10.5281/zenodo.23306261) | +6.4 | Substantial numerical reinterpretation; conditional occupancy, absolute survival and mask topology separated. |
| [GQR92](https://doi.org/10.5281/zenodo.23102000) | N/A | Separate prospective reassessment; not itself an upversion of GQR24 or GQR83. |

Sections 4–6 cover the 22 entries in the current correction/reassessment register, not every historical version. Scientific status, access and exact publication evidence remain governed by the detailed register, not by the ECI.

## 7. Internal review and self-monitoring procedure

For subsequent upversions, the proposed operating policy is to review each original and proposed revision side by side, rather than asking an AI to optimize the new text in isolation.

1. **Freeze the source identity.** Record the exact original/version DOI, archive filename and SHA-256; distinguish other works under the same DOI family. Keep the original and any earlier figures accessible with accurate provenance. Do not quietly replace a binary-identical original with a converted copy.
2. **Record authorial intent.** In a few sentences state the original question, intended intellectual contribution and position in the programme. Separate the author's research ambition from any proposition already shown false.
3. **Audit the science.** Build a claim-by-claim change register (retained, corrected, qualified, withdrawn, untested or newly added). Give original equation/figure locations, reasons, replacement derivations and limits. Separate mathematical correctness from physical validation and source provenance.
4. **Reproduce and challenge.** Run the relevant checks, including nulls and counterexamples, preserve scripts and outputs, and record the scope of any separately implemented AI-assisted check. Cross-model agreement is not independent expert peer review. Preserve verification failures and their corrections too.
5. **Score the editorial character.** Score the four ECI components with reasons. Record substantial expansions separately. Ask a second reviewer to inspect both versions; do not confuse a good score for the new manuscript alone with continuity. Mark unknowns and disagreements instead of averaging them away.
6. **Choose the editorial disposition.** Decide whether the work is a direct correction, qualified upversion, critical edition, companion/new article or retraction. Normally aim for ECI at least +8 where scientifically possible. Below +7, undertake explicit authorial reconsideration; below zero, do not silently substitute a different article in the original DOI family. A lower ECI can be the honest consequence of a necessary scientific withdrawal.
7. **Obtain author approval.** The author reviews the actual change register and complete revised manuscript, approves substantive changes and publication, and separately checks any applicable publication restrictions. Do not treat AI consent, a numerical score or an apparent upload as author approval.
8. **Track and revisit.** Record prepared, checked, approved, deposited and independently reviewed as distinct statuses; update the Programme Index, machine-readable index, News and scientific correction register after deposit. Verify the DOI family and attachment list where possible, and revisit dependent manuscripts explicitly. Keep earlier assessments and change the score only with a dated explanation.

### Suggested review record for reuse

| Field | Required entry |
| --- | --- |
| Article and versions | Original DOI/version, proposed revision, archival SHA-256 |
| Authorial purpose | Original question, contribution and programme role |
| Concessions | Claim/equation/figure, reason and corrected disposition |
| Surviving substance | Valid findings, unresolved research questions and retained materials |
| Expansion | New results/controls, explicitly distinguished from original reproduction |
| Scientific checks | Methods, numerical results, source checks, failures and verification scope |
| Editorial review | Q, S, M, L with rationale; weighted ECI; uncertainty; reviewer disagreements |
| Editorial decision | Repair, reconstruction, critical edition, companion, or retraction |
| Author decision | Approval/revision requested, date, publication clearance if relevant |
| Follow-up | Deposit DOI, attachment verification, downstream corrections and remaining work |

## 8. Invitation to scrutiny and reuse

The programme offers this two-axis internal review and self-monitoring procedure openly for discussion and adaptation. It is a practical proposed editorial safeguard, not a validated quality metric. Researchers are invited to critique its weights, scoring anchors, evidence requirements, and application to the GQR corpus. Reports identifying a missed error or loss of continuity should cite the original and revised version-specific DOIs and the relevant claims, equations or figures.

Use [GitHub Issues](https://github.com/jamessutton600613-png/GQR/issues) for mathematical counterexamples, reproducibility findings or editorial-continuity concerns. A constructive report can identify a correct replacement that nevertheless belongs in a separate article.

The objective is to correct the science while preserving the intellectual history and the author's research questions. Mathematical truth is not negotiable; the choice of how to continue investigating an unresolved question is an editorial responsibility.

**Scope:** this report summarizes existing audit findings, version evidence and internal editorial estimates; it does not announce new simulations, manuscript deposits, live verification of every DOI or independent peer review. The scores and policy are open to revision by the author. No internal audit ZIPs, restricted materials or unpublished technical research are redistributed in this update.
