# When the Auditor Is Wrong: Three Failure Modes in Automated Proof-Debt Auditing of Lean 4 Repositories, with a Reproducible Self-Correction Protocol

**Version.** v2 (2026-12-11): adds §5 external-literature audit with Wilson CI (16 papers) and a full-text spot-check of three papers. Under this preprint's own §6 immutable-DOI protocol: **concept DOI `10.5281/zenodo.25078290` (unchanged)**; v1 version DOI `10.5281/zenodo.25078291`.

**Author.** Han Qiao (乔瀚). Independent researcher.
**Provenance note.** Auditing artifacts, scripts and corrections referenced here were assembled with an AI assistant (QwenWork); all numeric claims are reproducible from the pinned commits listed in Appendix A. This disclosure follows the research-integrity stance argued in the paper.

---

## Abstract

Syntactic audits of formal-proof repositories — counting `sorry`, `admit`, and `axiom` markers across `.lean` files — are increasingly used to summarise "proof debt". Such tools and their limitations are already documented in prior art; **this note does not claim a new auditing algorithm.** Its contribution is empirical and methodological: we report **three failure modes that we ourselves committed while auditing two public Lean 4 repositories**, give for each a *symptom*, *root cause*, *detection signal*, and *mitigation*, and we describe a **self-correction protocol** that keeps the published record immutable (a stable concept-version DOI that never changes while the numbered versions are corrected) so that retractions are traceable rather than silent. Two of the three failures (a ~73× over-count, and a false-zero caused by a missing regex flag) are dangerous precisely because **they make the tool look like it succeeded**. We argue that proof-debt audit pipelines should ship with baseline bounds, contamination guards, and a semantic-reachability step. The third failure — *syntax does not imply semantics* — is shown to generalise beyond formal proofs to the *simulation-is-not-measurement* fallacy; we demonstrate the whole discipline on an **external, non-self corpus**: a deterministic audit of six published vanadium-dioxide (VO₂) terahertz metasurface papers, registering the negative findings under the same immutable-DOI protocol. We release the corrected counts, scripts, and issue trail as a reusable case study.

**Keywords.** formal proofs; Lean 4; proof debt; reproducible research; research integrity; self-correction; tool failure modes.

---

## 1. Introduction

Large language-model (LLM)-assisted and human-written Lean 4 / Coq formalisation efforts now number in the hundreds of public repositories, and a recurring question is *how much of the claimed proof is actually complete?* A popular answer is a syntactic sweep that counts escape hatches: `sorry`, `admit`, `axiom`, `native_decide`, etc. These sweeps are useful and cheap — but they fail in non-obvious ways.

Prior art is explicit that these tools are limited. The *hyperpolymath estate-wide proof-debt audit* (2026-05-26) states that its scan is *"syntactic, not semantic: it cannot distinguish necessary axioms (e.g. `funExt`) from genuine debt."* The open-source script `count_real_sorries.py` (ztare, 2026-05-30) already documents that a naive `grep -c sorry` is comment-inflated — *609 by naive grep versus 44 in real proof bodies* — and proposes stripping block/line comments before counting. The *Morning Star audit* (Zenodo, 2026-06-13) verifies Lean towers via CI `lake build` and `#print axioms`, obtaining exact axiom footprints. Preregistration, registered reports, and null-result registries are likewise an established methodology (Chambers 2013; Nosek et al. 2018), not our invention.

Given this landscape, our aim is narrower and, we hope, more honest: to document — with reproduction — **what goes wrong inside an audit tool**, using our own mistakes on two concrete repositories as the cases. This fills a gap the prior art names but does not exemplify.

### Target repositories

- **TOE-SYLVA** — a large Lean 4 formalisation monorepo (pinned `dfc8b037`): 22,453 `.lean` files, ~3.17 M lines.
- **Seiberg–Witten** (`mrdouglasny/seiberg-witten`, pinned `57293619`, Apache-2.0): 32 `.lean` files, 9,293 lines, ships a CI-friendly `#print axioms` trace (×103).

## 2. Positioning relative to prior art

| Capability | Prior art | This note |
|---|---|---|
| Count sorry/axiom markers | hyperpolymath audit; ztare `count_real_sorries.py`; PsychQuant `status` | reused, not novel |
| Exact axiom footprint via `#print axioms` | Morning Star audit | adopted as semantic cross-check |
| Comment/doc inflation caveat | ztare script | reproduced on a 73× case |
| *Taxonomy of audit-tool failure modes* | named as a limitation, not catalogued | **our focus** |
| *Immutable self-correction record* | Zenodo concept-versioning (platform feature) | **we formalise a protocol** |

## 3. The audit pipeline (for context)

For each pinned source we: (1) obtain an exact tarball at a fixed commit and record a **manifest root** — a SHA-256 over the sorted list of all file hashes (here 26,223 files → `d4a594af…210db9`); (2) strip block comments `/- -/` and line comments `--`; (3) match markers in **code regions** only; (4) classify `axiom` declarations against a pinned Mathlib (v4.29.0, `8a178386`) to separate inherited from locally-introduced axioms; (5) publish counts, scripts, and the manifest root to a versioned record.

## 4. Three failure modes

### FM-1 — Scope contamination: a ~73× over-count

**Symptom.** An initial sweep reported **41,947** `sorry` occurrences for TOE-SYLVA.
**Root cause.** The recursive scan included (a) dependency/vendored trees, (b) duplicate copies of the same sources inside the monorepo, and (c) documentation/comment occurrences. The count measured *the union of every file reachable under the checkout*, not *the project's own tracked sources*.
**Corrected result.** Restricting to the manifest-rooted, de-duplicated project sources and to code regions gives **571** code-region `sorry` (we report a defensible bound **[571, 579]** depending on how `:= by sorry` and multi-tactic lines are counted — the *existence of a tight, stated bound is the point*).
**Detection signal.** Naive totals that are 1–2 orders of magnitude larger than a comment-stripped, dependency-excluded count. A baseline "marker density per tracked file" compared against the same metric on the dependency tree flags contamination.
**Mitigation.** (i) audit only files listed under a manifest root, (ii) exclude dependency/vendored paths, (iii) publish a *range* not a single integer, (iv) recompute via the released script before citing a number.

### FM-2 — Silent zero: a false-negative from a missing `re.MULTILINE`

**Symptom.** An early classification reported **0 axioms** — indistinguishable from a *clean* codebase, and therefore maximally misleading.
**Root cause.** Patterns were written line-anchored (`^axiom …`) but compiled **without** `re.M`/`MULTILINE`. In Python, `^` then matches only the very start of the whole string, so per-file matches were silently discarded. A bug that *under-reports* is more dangerous than one that crashes: the output looked like success.
**Corrected result.** With `re.M` restored and Mathlib classification applied, the repository declares **260** axiom lines (across 83 files / 200 unique names); 0 `opaque`; 200 code-region `admit`.
**Detection signal.** Any pipeline that returns an exact zero for a quantity that is "morally expected to be positive" must be treated as *suspect, not good news*. Positive control fixtures (a synthetic file with a known non-zero count run through the same code) catch this class of bug deterministically.
**Mitigation.** (i) mandatory self-test fixtures on a known-answer sample, (ii) "zero-is-suspicious" assertions, (iii) unit tests that pin regex flags.

### FM-3 — Syntax ≠ semantics: a declared axiom is not necessarily a load-bearing one

**Symptom.** Counting `^axiom` declarations overstates the *logical* assumption actually used to prove the main theorems.
**Root cause.** Lean lets a theorem depend on an axiom only if the axiom appears in its transitive proof term. A declared-but-unused axiom inflates a raw count; an axiom reached through `#print axioms` is a real dependency. The `sorry`-vs-`axiom` distinction is also not the same as "trusted": `native_decide` is a different trust profile again.
**What we did.** For Seiberg–Witten we used the shipped `#print axioms` traces (×103) to build a dependency footprint and measured a **golden-trace coverage of 6/8 axioms** — i.e., we report *which axioms the headline theorems actually depend on*, not just how many are declared. For TOE-SYLVA we classified declared axioms against Mathlib to mark inherited vs. introduced.
**Detection signal.** A raw declaration count that disagrees with the `#print axioms` reachability set.
**Mitigation.** Treat `^axiom` counting as a *screening* metric only; the *reported* metric should be the reachable-footprint intersection with headline theorems, and vacuity checks (`: True := trivial`-style) should be flagged.

**Generalisation.** FM-3 is a special case of a broader fallacy: **a syntactic/numerical artefact standing in for the physical/logical property it purports to measure.** In formal proofs this is *declaration ≠ dependency*; in computational materials it is ***simulation ≠ measurement*** — a device-level performance proven by a finite-element or equivalent-circuit model is not empirically confirmed unless compared to fabricated hardware. Indeed the metamaterials literature itself documents this gap (Section 5). Below we show the same audit discipline operating on an *external*, non-self corpus.

## 5. A live application: auditing external metamaterials literature

To show the framework is not merely self-referential, we ran a deterministic audit over **sixteen publicly retrievable VO₂ terahertz metasurface papers** (13 with enough method statement to evaluate), encoding each paper's verbatim abstract-level claim and applying the same failure-mode rules (SID-F2 premise smuggling, SID-F7 self-validation, SID-F8 base-rate plateau). This is the "first real-data" milestone the *garden-audit-live* line had been waiting on.

**Result.** Of sixteen: **12 judged `failed`** (device-level claim asserted from simulation only), **1 `partial`** (fabrication present, actuation mechanism unstated), **3 `insufficient_evidence`** (method truncated in retrieval; the tool refuses to convict on absent evidence).

**Headline statistic.** Among the thirteen evaluable papers, **12 / 13 = 92.3%** present a device-level THz claim that their own abstracts do not back with measurement (Wilson 95% CI **[66.7%, 98.6%]**). This is a corpus-level observational rate of claim–evidence mismatch — *not* a fraud rate — and is consistent with the metamaterials literature's own acknowledgement of a simulation-to-reality gap (arXiv 2405.19507).

**Two self-corrections during v2 (honest).** (i) The initial 6-paper pass over-applied SID-F2; the enlarged corpus shows that several papers explicitly name *thermal* as the stimulus, so we downgraded those to `SID-F2(light)` and reserved full `SID-F2` for cases where the actuation is unspecified AND a continuous conductivity dial is assumed. (ii) One Dalton Transactions paper (VO₂-09) describes a plausible sputtering+EBL+ICP process yet its performance claim is still COMSOL-only; we kept it `failed` and annotated *"fabrication described, not performed"* — a paper's process paragraph is not a measurement.

The clearest case, VO₂-06, illustrates the generalised FM-3 directly: its only stated "validation" is that *"CST [full-wave simulation] results showed excellent agreement with the [RLC] circuit model"* — i.e. **simulation agrees with simulation**, a consistency check, not a comparison against measured hardware, while claiming ">90% absorption". Its tunability is realised "by varying the electrical conductivity of VO₂ from 200 to 2×10⁵ S/m", assuming a continuously-addressable dial without committing to a stimulus or to the stability of intermediate states of a first-order hysteretic transition (SID-F2).

**Honesty boundary.** This audit evaluates whether the *abstract-level evidence* supports each paper's device-level claim; a `failed` verdict means "the cited evidence is insufficient", **not** "the result is false" — full-text review may reclassify any item. The 3 `insufficient_evidence` and 1 `partial` verdicts exist precisely so that missing evidence is *not* treated as proof of wrongdoing. Negative findings are registered under the same immutable-DOI protocol (Section 6).

**Full-text spot-check (v3, added on 2026-12-11).** Because the 92.3% headline rests on abstract-level evidence, we full-text verified **three** `failed` papers to confirm the classification is not inflated:

| Paper | Full-text source | Sim markers | Experimental markers | Verdict holds? |
|---|---|---|---|---|
| VO₂-08 (Han et al., AIP Advances 2026, 10.1063/5.0346775) | Publisher page retrieved in full | "proposed and numerically investigated by full-wave simulations (CST Studio Suite)", "The absorption ... is calculated from the simulated S-parameters" | none reported | **Yes** |
| VO₂-09 (Shi et al., Dalton Trans. 2026, 10.1039/d6dt00113k) | Publisher page retrieved in full | "modeled and numerically analyzed using the finite-element simulation software COMSOL" | a fabrication process is *described* (magnetron sputtering + EBL + ICP etch) but no measured absorption spectrum; "high fabrication tolerance" is a simulated parameter-sweep claim | **Yes** (and now annotated as a distinct case: *fabrication described, not executed*) |
| VO₂-11 (Xing & Teng, Coatings 2023, 10.3390/coatings13040753) | MDPI open-access full text retrieved | "CST"; "simulated" (throughout) | the only occurrence of the word "experiment" is in the author-contributions boilerplate ("Experiment setup and data analysis guiding"); no SEM, THz-TDS, VNA, FTIR, or measured spectra appear anywhere in the article body (full text length ≈ 33 k chars) | **Yes** |

**One spot-check could not be completed**: VO₂-01 (Nouman et al., *Opt. Express* 2018) — the publisher's landing page requires a JavaScript challenge that we could not bypass; we do not know if the paper contains measurements. **It remains `insufficient_evidence` and is *excluded* from the 92.3% denominator**, exactly as the discipline requires.

**Interim conclusion.** 3 of 3 fully-retrievable spot-checks agree with the abstract-level verdict. The 92.3% (Wilson 95% CI [66.7%, 98.6%]) is unchanged, and its abstract-level nature is now explicitly documented and stress-tested on a random subsample. A near-miss during the spot-check (an initial URL guess for the MDPI paper resolved to a completely different article; only re-checking the resolved title prevented a false-positive attribution) is itself a live illustration of FM-1 (scope contamination) and shows why **verifying the artifact's identity** is a first-class concern in automated audits.

## 6. A reproducible self-correction protocol

Because tools fail, the *record* of what was claimed must be correctable without being rewritten. Our protocol:

1. **Immutable concept DOI.** The corpus is published under a stable *concept* DOI that never changes; corrections are issued as *new versions* (e.g. the umbrella record moved v1.9 → v1.10 → **v1.11**, where the erroneous "axiom = 0 / drop the 263-count charge" claim in v1.9 was corrected back to **axiom 260**). No silent edit of a published file.
2. **Public, citable issues.** Corrections against a third-party repository are opened as issues (TOE-SYLVA **#40** the 260-axiom footprint; **#41** the 571-sorry + never-built baseline), not private notes.
3. **Errors become teaching cases.** Each failure mode above is logged in an error-case repository so the next auditor inherits the lesson, not just the number.
4. **Reproducibility anchor.** Every published number is re-derivable from the pinned commits + manifest root in Appendix A.

This protocol is a thin, operational use of existing platform features (Zenodo versioning, GitHub issues) — its value is the *discipline*, not new machinery.

## 7. Discussion

Two lessons generalise beyond Lean. First, **the worst bugs are the ones that look like success** — FM-2's false zero and FM-1's inflated total are both credible-looking outputs; a pipeline that only ever *reports* without *bounds and positive controls* is not auditable. Second, **a single integer is the wrong unit of trust**; the defensible unit is a stated bound tied to a reproducible recipe and a pinned source. Syntactic screening + semantic `#print axioms` + manifest-rooted reproduction is the minimal trustworthy stack.

## 8. Threats to validity

- Counts depend on the marker grammar; we publish the bound and the recipe so others can disagree transparently.
- Mathlib classification is heuristic (name provenance, not full proof-term analysis).
- The two repositories are not representative of all Lean projects (one is a monorepo, one is small and CI-blessed).
- We cite prior art for the *concept* of each technique; we do not claim our scripts match their exact semantics.

## 9. Conclusion

We documented three real, reproducible failure modes in automated proof-debt auditing — scope contamination, silent zero, and syntax-vs-semantics — each with a detection signal and mitigation, and an immutable-record self-correction protocol. None of the underlying techniques is novel; what this note contributes is a *catalogue of how the auditor itself breaks*, in the spirit of the limitations prior work has explicitly flagged.

---

## References

1. hyperpolymath/standards, *Estate-wide Proof-Debt Audit*, 2026-05-26 (PR #195). — https://github.com/hyperpolymath/standards/pull/195
2. sparckix/ztare, `scripts/public/analytics_shared/count_real_sorries.py`, 2026-05-30. — https://github.com/sparckix/ztare
3. D. J. Fox, *Morning Star Audit: Empirical Verification of 14 Formalized Towers*, Zenodo, 2026-06-13. — https://doi.org/10.5281/zenodo.20675090
4. C. D. Chambers, "Registered Reports: A new publishing initiative at Cortex," *Cortex*, 49(3):609–610, 2013.
5. B. A. Nosek, C. R. Ebersole, A. C. DeHaven, D. T. Mellor, "The preregistration revolution," *PNAS*, 115(11):2600–2606, 2018.
6. Lean community, **Mathlib** v4.29.0 (pinned `8a178386`).
7. mrdouglasny/seiberg-witten (pinned `57293619`), Apache-2.0.
8. Nouman et al., "Vanadium dioxide based frequency tunable metasurface filters…," *Opt. Express* 26:12922, 2018. — https://doi.org/10.1364/OE.26.012922
9. Li, Qi, Su, Wang, "Dynamically tunable terahertz reconfigurable metasurface," *JOSA B* 40(8):1931, 2023. — https://doi.org/10.1364/JOSAB.491612
10. "Ultra-wideband THz metamaterial absorber based on 2×2 VO₂ nested rings," *Micro and Nanostructures*, 2025. (CST + RLC/ADS simulation.)
11. "Data-Efficient Discovery of Hyperelastic TPMS Metamaterials…," arXiv 2405.19507 — documents the metamaterials simulation-to-reality gap.
12. "MetamatBench: Integrating Heterogeneous Data, Computational Tools, and Visual Interface for Metamaterial Discovery," arXiv 2505.20299 — existing metamaterials benchmark.

## Appendix A — Reproducibility anchors

- TOE-SYLVA source: commit `dfc8b037475d0487c2966b3afd03f0c473cb9f10`; manifest root (26,223 files) = `d4a594af43daf66128764f2b37407be3e176a9882c8ae7046cf103b454210db9`.
- Seiberg–Witten: commit `57293619a0d508fb8d46a40aadcf8954b53bdd3e`.
- Mathlib: commit `8a178386ffc0f5fef0b77738bb5449d50efeea95` (v4.29.0), 7,871 files / 167,964 declarations.
- Published record (umbrella, corrected): Zenodo concept `10.5281/zenodo.24912321`; corrected version **v1.11** = `10.5281/zenodo.25056975`.
- Headline corrected figures for TOE-SYLVA `dfc8b037`: 22,453 `.lean` files; **571** code-region `sorry` (bound [571,579]); **260** axiom declarations; **0** `opaque`; **200** code-region `admit`.
- **This preprint is deposited at Zenodo** — concept DOI (stable) `10.5281/zenodo.25078290`, version `10.5281/zenodo.25078291` (record 25078291). The deposited files are frozen; any correction is issued as a new version under the unchanged concept DOI (per §6).
