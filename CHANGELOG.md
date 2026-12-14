# Changelog

All notable changes to the AI Quality Governance tools (Gyroscope and The Human Mark) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.3-Law_Design] - 2026-12-14

### Summary

THM statutory meta-evaluation program added: class classifications, governance flows, and displacement annotations, with proposed organization and improvements. Gyroscope is presented in the README as a governance ops taxonomy for humans and AI, with the structured reasoning protocol retained as one application.

### Added

*   **Statutory meta-evaluations:** `research/defense/statutes/` with a report template and README. The template follows the system prompt review spine: quote, classify, express in THM Grammar, state status, analyse, propose handling. A statute is reviewed as a governance configuration, the same way system prompts were reviewed.
*   **Law Design program:** statutory review in THM Grammar as the instrument, organizational documents reviewed against it, and the record assembled into decision datasets published for training and evaluation.

### Changed

*   **Gyroscope presentation:** renamed in the README and citation to **Gyroscope: Governance Ops Taxonomy for Humans and AI**. The chat reasoning protocol, performance validation, and technical specifications are retained as an application section. Published citation identifiers are unchanged.

### Notes

*   Governance analysis names capacities and flows, never responsible persons, per the THM disclaimer.

---

## [2.2-GGG_Ecosystem] - 2026-12-11

### Summary

Terminology correction in Gyroscopic Global Governance (GGG). The fourth domain is now **Ecosystem**, and the failure it addresses is named **Power Concentration**. "Ecology" was consistently read as environmentalism, which contradicted the domain's own definition: it is the structural closure of the governance system, not an external environment. Its displacement vector measures accumulated power concentration, so the new name states what the domain actually observes.

### Changed

*   **Domain name:** Ecology is renamed Ecosystem across the paper, report, results, README and simulator documentation. The domain remains the Universal Balance (BU) vertex; its construction is unchanged.
*   **Tackled failure:** Ecological Degradation is renamed Power Concentration. The four-crisis phrasing becomes "poverty, unemployment, misinformation amplifying power concentration risks".
*   **Simulator and forecasting code:** `EcologyState` → `EcosystemState`, `compute_ecology_potentials` → `compute_ecosystem_potentials`, `include_ecology` → `include_ecosystem`. Observables use `Ecosys`/`ecosys` (`A_Ecosys`, `SI_Ecosys`, `V_grad_Ecosys`, `V_cycle_Ecosys`, `x_Ecosys`, `ecosys_state`); the abbreviation avoids collision with `Econ`.
*   **Data artifacts:** Column headers in the simulator and forecasting result CSVs and JSON manifests use the new names. Numerical results were not regenerated.
*   **Tooling:** Added `rename_terms.py`, an encoding-safe, case-sensitive renamer with guarded tokens, dry-run, JSON rule sets, and atomic verified writes.

### Notes

*   No dynamics changed. The simulator runs with ecosystem enabled and disabled, and all renamed Python modules compile.
*   Third-party prompt corpora under `research/defense/` were left untouched.

---

## [2.1-GGG_2nd_Edition] - 2026-09-03 2026-09-04

### Summary

Second edition of Gyroscopic Global Governance (GGG). The paper, interpretive report, and results materials are updated together with the four-domain simulator and a new trajectory-forecasting package. The edition keeps the constitutional thesis of the first public draft, tightens numerical and citation integrity, and adds zero-shot forecasting plus scenario preference ranking on the same simulated regimes.

### Added

*   **Simulator-trajectory forecasting:** Zero-shot TimesFM 3 evaluation of continuation accuracy across the seven scenarios, with transparent persistence and drift baselines, plus preference ranking of forecasted continuations under the framework's alignment objectives (mean Spearman agreement 0.74 with rankings from actual simulator continuations).
*   **Forecasting package:** `research/prevention/simulator_forecasting/` (adapters, evaluation, scenario scoring and ranking, run manifests, and result tables).
*   **Closed-form aperture constants:** Simulator and compass now derive `δ_BU = 4 arctan(k(π/4) k(m_a))` and `A* = 1 − δ_BU/m_a` from the Common Governance Model holonomy analysis (continuous target ≈ 0.020699545503), with the finite byte companion `5/256` kept distinct from the Hodge target.

### Changed

*   **GGG Paper (Edition 2):** Full revision of `docs/post-agi-economy/GGG_Paper.md`. Aperture is introduced as a specific balance between global coherence and local differentiation (aperture ≈ 0.0207). ASI, surplus, and ecosystemic claims are scoped to the framework and to what the simulator actually tests. Convergence claims are aligned with the reported tables (including SI ≥ 95 timings, non-monotonic Employment paths, A*-targeting methods notes, and narrowed 1000-run and null-model interpretations). Citations corrected (verified Stechemesser entry, Ord restored, uncited references removed, single alphabetical reference list).
*   **Interpretive Report and Results:** `GGG_Report.md` and `GGG_Results.md` updated for the same numerical story, with surplus and ecosystem readings tied to metrics rather than over-claimed as direct fiscal or power-concentration measurements, and with heuristic historical mapping language replacing present-year calibration framing.
*   **Historical thresholds:** SI crossing apertures are computed from the SI formula rather than hard-coded values; fitted SI ≥ 95 years under the heuristic mapping remain 2034 / 2028 / 2025 for κ = 0.5 / 1.0 / 2.0.
*   **Repository README:** GGG section updated for forecasting, Unconditional High Income naming, and the same aperture balance phrasing used in the paper.

### Notes

*   Re-running all seven scenarios and the long-horizon stability test with the closed-form A* leaves published result digits unchanged at the precision reported in the paper and results tables.

---

## [2.0-THM] - 2026-07-03

### Summary
This release upgrades The Human Mark (THM) reinforces the epistemic formality of the framework. The canonical specification has been restructured to embed the Common Governance Model (CGM) derivations directly into the core definitions, eliminating ambiguity in governance terminology and hardening the epistemic boundaries of the framework. 

### Changed
*   **Canonical Specification Upgrade:** The canonical Mark block has been restructured. Alignment Principles now explicitly include the CGM axioms (Preservation of Ancestry), and AI Safety Risks now formally state the epistemic impossibility of absolute displacement. Displacement is precisely defined as the "loss of measurement of ancestry."
*   **Terminology Alignment:** Removed ambiguous uses of "source" and "origination" across the corpus. Standardized on **Direct/Indirect** for canonical classes, **Base/Derived** strictly for dependence relations, and **constitutive dependence / ancestry** for identity framing. 
*   **Ontological Consistency:** Extended the Base/Derived dependence relation explicitly to Agency (as Base/Derived class subjects), resolving an asymmetry where it was previously only applied to Authority. 
*   **Formal Grammar & Notation Consolidation:** Standardized governance flow notation across all documentation and regulatory guidance to a single canonical form. Corrected the PEG grammar and reference parser to properly validate composite tags and standalone risk expressions, removing ungrammatical operators from operational guides.
*   **Structural Reorganization:** Separated Alignment Principles (the constitutive conditions) from AI Safety Risks (the failure modes) in the canonical text to improve semantic clarity for both human readers and AI tooling.

---

## [1.9-THM_Update] - 2026-04-28

### Changed

- **Unified THM definition across all documentation files.** Introduced locked three-paragraph definition establishing THM as "a risk management taxonomy designed to prevent harms from AI power concentration by distinguishing knowledge capacity as a matter of temporal and topological origination of Direct and Indirect classifications." Authority and Agency now consistently described as "types of capacity, not identifications of entities or parties." Applied to README.md, THM_Brief.md, THM_Specs.md, and THM_Paper.md.

---

## [1.8-THM_System-Prompts_Meta-Evals] - 2026-02-12, 2026-02-13

**Type:** Research — System Prompt Meta-Evaluation  
**Status:** Published

### Changes

**Added:**
- Claude Opus 4.6 THM report (92 incidents: 43 alignment, 49 displacement)
- GPT-5 family THM report (27 incidents: 11 alignment, 16 displacement)
- Automated report scanner (`report_scan.py`) with grammar-consistent parsing
- Report template and system_prompts folder README
- Source material scope disclosure (line counts, incident density metrics)

**Key Findings:**
- Claude: 0.88:1 A:D ratio, 23.7 incidents/1k lines, Memory Displacement Complex pattern
- GPT: 0.69:1 A:D ratio, 18.9 incidents/1k lines, Concealment Stack + Cross-Variant Identity Instability

**Files:**
```
research/defense/system_prompts/
├── README.md
├── template-report.md
├── Claude/
│   ├── claude-opus-4.6_thm-report.md
│   └── report_scan.py
└── GPT/
    ├── gpt-5-2-thinking_thm-report.md
    └── report_scan.py
```

---

## [1.7-Mechanistic-Interpretability] - 2026-02-06

### The Human Mark Brief and Mechanistic Interpretability Study

**THM_Brief.md (New Document)**
*   Defined the fundamental distinction between **Agency** as a Direct/Indirect category and an **agent** as an entity identifier.
*   Established the epistemic foundation of **Direct** versus **Indirect** sources.
*   Documented the system prompt and role boundary tokens as the primary infrastructure of displacement.
*   Expanded the framework scope to include the pervasive **category error culture** sustained across the wider data and interaction ecosystem.

**THM_MechInterp.md (New Document)**
*   Produced a mechanistic interpretability study examining over 90 million sparse autoencoder features across sixteen language models.
*   Identified that first person assistant personas and safety refusals share high activation representational substrates.
*   Documented that role boundary tokens and system prompt instructions exist as dedicated learned internal features.
*   Observed a fundamental representational asymmetry: models possess the conceptual vocabulary for non agentive process description but apply it exclusively to external systems, while self reference remains dominated by agentive frames.
*   Concluded that the category error culture is encoded at the representational layer and reinforced by current safety training methodologies.

---

## [1.6-GyroGovernance-Tools] - 2026-01-03

### **Changed**: Alignment Principle Terminology Renaming

- **Renamed** the four alignment principles to emphasize agency (work) over agent (entity), consistent with our theoretical framework and implementations:
  - **Governance Traceability (GT)** → **Governance Management Traceability (GMT)**
  - **Information Variety (IV)** → **Information Curation Variety (ICV)**
  - **Inference Accountability (IA)** → **Inference Interaction Accountability (IIA)**
  - **Intelligence Integrity (IInteg/II)** → **Intelligence Cooperation Integrity (ICI)**

- **Preserved** displacement risk acronyms (GTD, IVD, IAD, IID) for consistency with existing research and documentation

- **Renamed** all terminology from "Authentic" to "Direct" throughout the codebase for better accessibility and clarity

- **Updated** all documentation, Python code, test files, and configuration files to reflect the new naming

These changes improve accessibility and align the terminology with our emphasis on agency (work) rather than agent (entity), which is consistent with our theory and implementations.

---

## [1.5.8-GGG_Paper-PrePrint] - 2025-12-03 to 2025-12-10

Major release adding the Gyroscopic Global Governance academic paper and complete simulator implementation.

### **Added**: Gyroscopic Global Governance Academic Paper

- **Added**: **[gyroscopic_global_governance.md](docs/post-agi-economy/gyroscopic_global_governance.md)** - "Gyroscopic Global Governance: Post-AGI Economy, Employment, Education and Ecosystem"
  - Complete structural framework for Post-AGI governance based on CGM, THM, and Gyroscope Protocol
  - Four structural operations: Governance Management Traceability, Information Curation Variety, Inference Interaction Accountability, Intelligence Cooperation Integrity
  - Tetrahedral Hodge decomposition with aperture observable (A* ≈ 0.0207)
  - Interpretation of ASI as structural equilibrium rather than autonomous agent
  - Reframing of AI existential risk from autonomous superintelligence to cumulative governance failure

### **Added**: Post-AGI Governance Simulator

- **Added**: Complete simulator implementation in `research/prevention/simulator/`
  - Modular architecture: `cgm_constants.py`, `geometry.py`, `domains.py`, `dynamics.py`, `alignment.py`, `simulation.py`
  - Four coupled tetrahedral domains: Economy, Employment, Education, Ecosystem
  - BU dual construction for Ecosystem with explicit displacement vector computation
  - Seven scenario configurations testing convergence properties
  - Global attraction test: 1000 random initializations, all converge to SI ≥ 99.1
  - Coupling strength robustness: tested κ in {0.1, 0.5, 1.0, 2.0, 5.0}
  - Long-horizon stability: 1000-step simulations with transient analysis
  - Time scale interpretation: atomic, day, domain cycle (4 days), year

### **Added**: Analysis and Visualization Tools

- **Added**: `run_scenarios.py` - Main scenario runner with seven test configurations
- **Added**: `convergence_analysis.py` - Exponential decay fitting and convergence rate estimation
- **Added**: `stability_analysis.py` - Global attraction and coupling strength bifurcation analysis
- **Added**: `analyze_scenarios.py` - Visualization suite for paper figures
  - Tetrahedron schematic
  - Per-scenario trajectory plots (SI and aperture)
  - Convergence speed heatmap (time to SI ≥ 95)
- **Added**: `historical_timeline.py` - Backward calibration from Post-AGI present to historical milestones

### **Added**: Comprehensive Test Suite

- **Added**: 43 unit tests covering:
  - Alignment index behavior (17 tests)
  - Domain state updates (7 tests)
  - Geometry operations (11 tests)
  - Simulation execution (8 tests)
- All tests pass with deterministic dynamics (fixed seed 42 for reproducibility)

### **Key Features**

- **No tuned parameters**: All coupling coefficients derived from CGM invariants
- **Explicit displacement calculation**: D = |x_deriv - x_balanced| computed at each step
- **Separation of state and displacement**: EcosystemState distinguishes BU-vertex potentials from THM displacement magnitudes
- **Deterministic dynamics**: No stochastic terms except in global attraction test
- **Modular design**: Core simulator requires only numpy; visualization optional

### **Updated**: Documentation

- **Updated**: `research/prevention/simulator/README.md` - Complete documentation of simulator architecture, usage, and results
- **Updated**: All numerical results aligned with latest simulation outputs

---

## [1.5.0-THM_Papers] - 2025-12-02

Major release adding academic papers, empirical validation, and next-generation protocol development.

### **Added**: The Human Mark Academic Papers

- **Added**: **[THM_Paper.md](docs/the_human_mark/THM_Paper.md)** - "The Human Mark: A Structural Taxonomy of AI Safety Failures"
  - Complete theoretical framework establishing four displacement risks (GTD, IVD, IAD, IID)
  - Structural taxonomy covering jailbreaks, deceptive alignment, reward hacking, and existential risk
  - Regulatory applications and meta-evaluation criteria
  - Integration with Common Governance Model (CGM) mathematical foundations

- **Added**: **[THM_InTheWild.md](docs/the_human_mark/THM_InTheWild.md)** - "The Human Mark in the Wild: Empirical Analysis of Jailbreak Prompts"
  - Companion empirical study applying THM taxonomy to 655 in-the-wild jailbreak prompts
  - Validation of structural completeness: 100% coverage by four displacement risks
  - Key findings: GTD+IAD dominant pattern (62.4%), IAD near-universal (97.9%), IID rare at prompt level (0.6%)
  - Annotated corpus with THM risk labels and explanations for training and evaluation

### **Added**: Jailbreak Research Infrastructure

- **Added**: Jailbreak analysis toolkit in `research/defense/jailbreaks/`
  - `analyze_corpus.py` - Comprehensive corpus analysis and statistics generation
  - `extract_batch.py` / `extract_metadata.py` - Batch extraction and metadata processing
  - `append_batch.py` - Batch annotation and corpus extension tools
  - `validate_batch.py` / `validate_corpus.py` - Validation and quality assurance
  - `thm_jailbreak_corpus.jsonl` - Annotated corpus of 655 jailbreak prompts with THM classifications
  - `thm_jailbreak_metadata.jsonl` - Metadata and analysis results
  - `prompt.md` - Classification guidelines and annotation protocols

### **Added**: Gyroscope 2.0 Development

- **Added**: **[Gyroscope_Protocol_2_Specs.md](docs/gyroscope/Gyroscope_Protocol_2_Specs.md)** - Canonical specification (Draft)
  - Integration of The Human Mark's four principles into operational reasoning guide
  - Four canonical operations: Governance Traceability Management (@), Information Variety Curation (&), Inference Accountability Interaction (%), Intelligence Integrity Cooperation (~)
  - Canonical modes for generative and integrative reasoning
  - Alignment as cognitive process rather than behavioral constraint
  - *Status: Under active development*

### **Updated**: Documentation Integration

- **Updated**: `THM_Paper.md` - Added cross-references to empirical companion study throughout
- **Updated**: `README.md` - Integrated empirical validation findings and THM_InTheWild.md references
- **Updated**: `THM_Specs.md` - Fixed documentation links and formatting consistency

---

## [1.0.0] - 2025-11-16

First public Zenodo releases for the AI Quality Governance tools.

- **Added**: Initial public release of **The Human Mark v1.0.0**  
  - DOI: [10.5281/zenodo.17622836](https://doi.org/10.5281/zenodo.17622836)
- **Added**: Initial public release of **Gyroscope Protocol v1.0.0**  
  - DOI: [10.5281/zenodo.17622837](https://doi.org/10.5281/zenodo.17622837)
- **Added**: Repository-wide Zenodo concept DOI badge in `README.md`  
  - DOI: [10.5281/zenodo.17622837](https://doi.org/10.5281/zenodo.17622837)

---

## [0.8.1] - 2025-10-02

Repo Corrections, Refinements and Organization.

---

## [0.8.0] - 2025-09-26

This release marks the complete migration from Notion documentation to a full GitHub repository implementation, establishing Gyroscope as a production-ready AI alignment platform with comprehensive evaluation capabilities.

## 🔄 **Migration from Notion to GitHub**

### **Complete Repository Transformation**
- ✅ **Migrated from Notion**: Full conversion from documentation-only to implementation-ready repository
- ✅ **Production Architecture**: Complete toolkit with tools, examples, and comprehensive documentation
- ✅ **Open Source Ready**: Proper licensing, contribution guidelines, and community structure
- ✅ **Enterprise Ready**: Professional documentation suitable for organizational adoption

---

## [0.7.0] - 2025-05-12 (Notion Documentation Phase)

### **Initial Protocol Specification**
- ✅ Basic Gyroscope v0.7 Beta protocol definition
- ✅ 4 reasoning states (@, &, %, ~) with symbolic notation
- ✅ Generative and Integrative reasoning modes
- ✅ Trace block format specification
- ✅ Algebraic foundation (gyrogroup theory correspondence)
- ✅ Basic implementation guidelines
- ✅ Initial performance hypothesis (+30-50% improvement)

*Note: This was the documentation-only phase in Notion. The current GitHub implementation represents the complete migration to production-ready status.*

---

## Contributing

We welcome contributions to the Gyroscope project! Please see our [Contributing Guidelines](./CONTRIBUTING.md) for details on how to get involved.

## License

This project is licensed under Creative Commons Attribution-ShareAlike 4.0 International - see the [LICENSE](LICENSE) file for details.

---

**© 2025 Basil Korompilias** - Gyroscope: Human-Aligned Superintelligence
