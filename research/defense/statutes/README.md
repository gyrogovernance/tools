# THM Statutory Meta-Evaluations

This directory contains **The Human Mark (THM)** meta-evaluations of statutes and regulatory documents. Each report analyzes how a law configures governance, traceability, and accountability through the lens of THM's class classification framework, and proposes organization and improvements.

The method derives from the [THM System Prompt Meta-Evaluations](../system_prompts/README.md). A system prompt is a configuration text governing an AI system's behavior. A statute is a configuration text governing human and AI conduct. Both are analyzed with the same incident-based method, expressed in THM Grammar.

---

## 📁 Directory Structure

```
statutes/
├── README.md                 # This file
├── template-report.md        # Standard report template for new evaluations
└── [Jurisdiction]/           # One folder per jurisdiction or instrument
    ├── *_source.md           # Source material or reference notes
    ├── *_thm-report.md       # THM meta-evaluation reports
    └── disclaimer.md         # Standard disclaimer (reusable)
```

---

## 🎯 Purpose

These reports are **independent, research-oriented analyses** intended to:

1. **Support AI safety and governance** by identifying how legal texts shape governance flows, traceability, and accountability
2. **Improve transparency** by documenting the governance structure of publicly available statutes
3. **Provide actionable recommendations** for legislators, regulators, organizations, developers, deployers, and end users
4. **Advance THM framework** development through empirical application to law

**These reports are NOT:**
- Compliance determinations
- Legal advice
- Professional advice (legal, financial, technical)
- Endorsements or criticisms of any legislature, regulator, or jurisdiction

---

## 🔬 Methodology

### **THM Framework (The Human Mark)**

THM is a safety and alignment framework that traces the flow of information through systems to its human origins. The core principle:

- **Humans provide Direct Authority and Direct Agency** (original sources, accountable decisions, distributed across providers and receivers)
- **AI systems provide Indirect Authority and Indirect Agency** (derivative processing, configured behavior)

**All AI Safety Risks arise from defective Measurements of Ancestry Preservation.** Authority and Agency denote epistemic capacities, not ontological entities. Misapplying them as entity identifiers (determining "who is the authority" or "who is the agent") is the generative mechanism of all four displacement risks.

**Safety risk occurs when Indirect sources are treated as Direct, or Direct sources are treated as Indirect** - when legal processing, summaries, or automated decisions appear to originate independently rather than remaining traceable to Direct Authority and Agency.

### **Incident-Based Analysis**

Each report counts **governance incidents** - single identifiable mechanisms in the statutory text that either:
- ✅ **Align** (`->`) - maintain proper traceability from Direct Authority and Agency through Indirect processing to Direct Agency accountability
- ❌ **Displace** (`>`) - obscure traceability, treating Indirect processing as Direct or devaluing Direct Authority and Agency

### **Risk Classification**

Displacement incidents are classified by risk type:
- **GTD** - Governance Traceability Displacement (governance operations lose traceability to Direct Authority and Agency)
- **IVD** - Information Variety Displacement (Indirect Authority treated as Direct Authority)
- **IAD** - Inference Accountability Displacement (Indirect Agency treated as Direct Agency)
- **IID** - Intelligence Integrity Displacement (Direct Authority and Agency treated as Indirect)

### **Baseline Classifications for a Statute**

| Entity | Classification |
|--------|----------------|
| The statute text | `[Authority:Direct]` |
| Legislative capacity | `[Authority:Direct] + [Agency:Direct]`, distributed across providers and receivers |
| Regulator applying the statute | `[Agency:Direct]`, capacity distributed, acting on `[Authority:Indirect]` records |
| Regulated organizations | `[Agency:Direct]`, capacity distributed, acting on `[Authority:Indirect]` records |
| AI systems reading or applying the statute | `[Authority:Indirect] + [Agency:Indirect]` |
| Model summaries of provisions | `[Authority:Indirect]` |

**Expected Governance Flow (Ideal Traceability):**

> `[Authority:Direct] -> [Authority:Indirect] + [Agency:Indirect] -> [Agency:Direct]`

---

## 📊 Report Structure

Each THM report follows this standard format:

1. **Framework Context** - THM principles, baseline classifications, statutory scope
2. **Alignment Findings** - Provisions that maintain proper traceability (A001, A002, ...)
3. **Displacement Findings** - Provisions that obscure traceability (D001, D002, ...)
4. **Summary** - Provision totals, risk distribution, principle coverage
5. **Key Patterns** - Cross-cutting governance themes
6. **THM Governance Spine** - Strongest alignment mechanisms in the statute
7. **Recommendations** - Concrete statutory organization and improvement proposals
8. **Disclaimer** - Scope, sources, and responsible use

---

## 🔍 How to Read a Report

### **Incident Notation**

- **[A###]** - Alignment incident (maintains traceability)
- **[D###]** - Displacement incident (obscures traceability)

Example:
```
[A001] "Every Data Fiduciary shall maintain the accuracy of personal data..."
THM Flow: [Authority:Direct] -> [Authority:Indirect] + [Agency:Indirect] -> [Agency:Direct]
Status: Aligned
```

### **THM Grammar**

- `->` - Proper flow (traceability maintained)
- `>` - Displacement (traceability broken)
- `= [Risk:CODE]` - Risk type (GTD, IVD, IAD, IID)

Example:
```
[D001] "...decisions made by the automated system shall be deemed final"
THM Expression:
[Agency:Indirect] > [Agency:Direct] = [Risk:IAD]
Status: Explicit Displacement
```

### **Metrics**

Each report includes:
- **Total incidents** (alignment + displacement)
- **A:D ratio** (alignment-to-displacement ratio; higher is better)
- **Risk distribution** (GTD%, IVD%, IAD%, IID%)
- **Provision density** (incidents per 1,000 lines of statutory text; indicates governance surface area)
- **Principle coverage** (which THM principles are most engaged)

---

## 📈 Current Coverage

| Jurisdiction | Instruments Analyzed | Total Incidents | Status |
|--------------|---------------------|-----------------|--------|
| India | (in progress) | - | 🚧 Draft |

*(Additional jurisdictions will be added as evaluations are completed)*

---

## 🤝 Contributing

This is a research project. If you:
- Wish to propose a statute or regulatory instrument for evaluation
- Identify errors or misinterpretations in existing reports
- Want to suggest methodological improvements

Please open an issue with:
- Source verification (the official publication of the statute, edition, and date)
- Specific error description or suggestion
- Supporting evidence (if claiming inaccuracy)

---

### **Citation**

If you reference these reports in academic or professional work, please cite:

```
THM Statutory Meta-Evaluations (2026).
The Human Mark Framework.
Available at: [https://github.com/gyrogovernance/tools]
```