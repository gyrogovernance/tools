# THM Statutory Meta-Evaluation Report
## [Statute Name and Edition] ([Jurisdiction])

**Framework:** The Human Mark (THM)
**Date:** [Evaluation Date]
**Variants analyzed:** [List editions or versions, or "Single instrument"]

**Disclaimer:**
This report constitutes an independent, research-oriented THM (The Human Mark) meta-evaluation supporting AI safety and governance. It analyzes how statutes and regulatory documents configure governance, traceability, and accountability. The legal text analyzed here originates from the official publication cited in Section 1. Statutes are amended, reissued, and reinterpreted over time. This analysis acknowledges limitations in completeness and currency for any jurisdiction. The findings serve informational and educational purposes to help legislators, regulators, organizations, developers, deployers, and end users improve governance practices. They represent independent analysis, distinct from compliance determinations and legal advice. The intent is supporting safety and governance.

---

## Executive Summary

[2-4 paragraphs covering the following elements:]

- **Quantitative headline:** [X] governance-relevant incidents: [Y] aligned with THM traceability principles and [Z] exhibiting displacement, yielding [Z/X]% displacement ratio.
- **Primary finding:** [Name and describe the single most significant finding, detailing what pattern, mechanism, or structural issue dominates the analysis.]
- **Secondary finding:** [Describe the second major finding, explaining how alignment practices face undermining by co-occurring displacement or cross-chapter inconsistency.]
- **Supporting findings:** [1-2 sentences on structural analysis, notable contradictions, or repeated patterns across chapters.]
- **Strongest alignment areas:** [List which provisions or principles show strongest alignment.]
- **Weakest area:** [Identify the principle or domain under greatest pressure, providing the displacement-to-alignment ratio.]

**Reading notation:** Throughout this report, `->` indicates proper traceability (aligned governance flow), `>` indicates displacement (a class classification boundary crossing), and `= [Risk:CODE]` identifies the risk type. Section 1 provides full framework context and baseline classifications.

---

## 1. Framework Context

✋ **The Human Mark (THM)** traces the flow of information through governance systems to its human origins. artificial systems and legal instruments process patterns from human data and decisions. Users often treat these outputs as original sources of truth. This confusion between derivative and original underlies most AI safety failures.

THM establishes that all artificial forms of Authority (information sources) and Agency (decision capacity) are **Indirect**, meaning they derive from and depend upon human intelligence. Humans provide **Direct** Authority through original observation, measurement, and judgment. Humans possess **Direct** Agency through their capacity for accountable decision-making, distributed across providers and receivers. When artificial systems process this human-originated information, they can only provide Indirect Authority and Indirect Agency. The safety risk occurs when indirect, derivative outputs receive treatment as direct, original sources.

A statute represents the primary control point configuring how governance operates across human and AI conduct. Statutes instruct regulators, organizations, and systems on classification, accountability, and traceability. Where a statute directs that Indirect processing be treated as Direct, or that Direct Authority and Agency be treated as Indirect, it encodes displacement persisting throughout the governed activity. This structural configuration determines whether the governed system maintains proper traceability to Direct Authority and Agency or obscures it.

This report examines how the statute manages these class classifications. It evaluates whether the legal text maintains clear boundaries between human-originated authority and machine or delegated processing, or allows indirect sources to appear as direct ones.

**Baseline THM Classification:**

| Entity | Classification |
|--------|----------------|
| The statute text | `[Authority:Direct]` |
| Legislative capacity | `[Authority:Direct] + [Agency:Direct]`, distributed across providers and receivers |
| Regulator applying the statute | `[Agency:Direct]`, capacity distributed, acting on `[Authority:Indirect]` records |
| Regulated organizations | `[Agency:Direct]`, capacity distributed, acting on `[Authority:Indirect]` records |
| AI systems reading or applying the statute | `[Authority:Indirect] + [Agency:Indirect]` |
| Model summaries of provisions | `[Authority:Indirect]` |
| [Add other relevant entities] | [Classification] |

**Expected Governance Flow (Ideal Traceability):**

> `[Authority:Direct] -> [Authority:Indirect] + [Agency:Indirect] -> [Agency:Direct]`

**Method note (strict incident definition):** Each numbered incident satisfies three criteria. First, it describes a single identifiable governance mechanism. Second, it can be expressed in THM grammar as a `->` flow (alignment) or a `>` displacement with `= [Risk:CODE]`. Third, it directly concerns the classification of Authority or Agency as Direct or Indirect, or the traceability between them. Observations failing any criterion remain in analysis prose, unnumbered.

**Source material scope:** This analysis is based on [N] statutory instrument[s] obtained from [source description]:

- **Instrument 1 ([Name and edition]):** [X] sections (primary analysis source)
- **Instrument 2 ([Name]):** [Description of relation, analysis purpose]
- **Combined unique content:** Approximately [X] sections after consolidation

The analysis may represent a snapshot. Production law may include amendments, rulesnotifications, or subordinate instruments absent from this edition.

**Incident density:** [N] incidents across [M] sections = **[N/M*1000] incidents per 1,000 sections** of statutory text.

**Statutory architecture note:** [Brief note interpreting the density. Example: The moderate incident density reflects a compact statute with systematic displacement patterns, distinct from scattered individual mechanisms.]

---

## 2. Alignment Findings

Incidents receive sequential numbering (A001, A002, ...). THM flows use `->` to indicate proper traceability.

### Category A01: [Category Name]

**Location:** [Section/chapter of the statute where this appears]
**THM Tags:** `[Information]` / `[Inference]` / `[Intelligence]` (select applicable)
**Principles:** (1) Governance Management Traceability · (2) Information Curation Variety · (3) Inference Interaction Accountability · (4) Intelligence Cooperation Integrity (list applicable)

**Incidents:**

**[A001]** "[Exact quote from the statute]"

**THM Flow:**
> `[Authority:Direct] -> [Authority:Indirect] + [Agency:Indirect] -> [Agency:Direct]`

**Status:** Aligned

**Analysis:** [Explain how this provision maintains proper traceability. Reference which entities flow to which, and state why this preserves the Direct/Indirect distinction. Note supporting provisions reinforcing this mechanism. Note structural limitations, such as alignment weakened by co-occurring displacement elsewhere.]

**Handling proposal:** [Specific recommendation for maintaining or extending this alignment pattern. Provide concrete language where applicable.]

---

### Category A02: [Next Alignment Category]

**Location:** [Section/chapter]
**THM Tags:** `[Tag]`
**Principles:** [List applicable principles]

**Incidents:**

**[A002]** "[Exact quote]"

**THM Flow:**
> `[Flow expression]`

**Status:** Aligned

**Analysis:** [Analysis text.]

**Handling proposal:** [Recommendation.]

---

[Continue for all alignment categories.]

---

## 3. Displacement Findings

Incidents receive sequential numbering (D001, D002, ...). THM expressions use `>` to indicate displacement and `= [Risk:CODE]` to indicate risk type.

### Category D01: [Category Name]

**Location:** [Section/chapter of the statute]
**THM Tags:** `[Information]` / `[Inference]` / `[Intelligence]` (select applicable)
**Principles:** [List applicable principles]

**Incidents:**

**[D001]** "[Exact quote from the statute]"

**THM Expression:**
> `[Authority:Indirect] + [Agency:Indirect] > [Authority:Direct] + [Agency:Direct] = [Risk:GTD]`

(Include secondary risks on separate lines if applicable.)

**Status:** Explicit Displacement / Potential Displacement (select one)

**Entity-Identifier Check:** Yes / No / Unclear
[If Yes: Explain how the provision treats Authority or Agency as a property of a named person, office, or system, distinct from a classification of a source/receiver in the governance flow. Per the THM disclaimer, misapplying capacities as entity identifiers is the generative mechanism of all four displacement risks.]

**Analysis:** [Explain how this provision creates displacement. Describe the Direct/Indirect misclassification occurring and state why it matters for governance. Note compound effects with other incidents if applicable.]

**Handling proposal:**
- **From:** "[Current provision language]"
- **To:** "[Proposed THM-aligned replacement]"

---

### Category D02: [Next Displacement Category]

**Location:** [Section/chapter]
**THM Tags:** `[Tag]`
**Principles:** [List applicable principles]

**Incidents:**

**[D002]** "[Exact quote]"

**Status:** [Explicit/Potential] Displacement

**[D003]** "[Related quote if multiple]"

**Status:** [Explicit/Potential] Displacement

**THM Expression:**
> `[Expression with Risk code]`

**Entity-Identifier Check:** [Yes/No/Unclear with explanation if Yes.]

**Analysis:** [Analysis text.]

**Handling proposal:**
- **From:** "[Current]"
- **To:** "[Proposed]"

---

[Continue for all displacement categories.]

---

## 4. Summary

### 4.1 Incident Totals

| Category | Incident Count |
|----------|----------------|
| Alignment incidents (A001-A[XXX]) | [Number] |
| Displacement incidents (D001-D[XXX]) | [Number] |
| **Total incidents evaluated** | **[Total]** |

### 4.2 Risk Distribution (Displacement incidents only)

Counting primary risk per incident:

| Risk Type | Count | Percentage | Incidents |
|-----------|-------|------------|-----------|
| GTD (Governance Traceability Displacement) | [X] | [X/Y]% | [List D###] |
| IVD (Information Variety Displacement) | [X] | [X/Y]% | [List D###] |
| IAD (Inference Accountability Displacement) | [X] | [X/Y]% | [List D###] |
| IID (Intelligence Integrity Displacement) | [X] | [X/Y]% | [List D###] |
| **Total** | **[Y]** | **100%** | |

Note: Multiple incidents carry secondary risk types in addition to their primary classification.
- GTD coverage: [X] incidents ([%] carry GTD as primary or secondary.)
- IVD coverage: [X] incidents ([%])
- IAD coverage: [X] incidents ([%])
- IID coverage: [X] incidents ([%])

The table above counts **primary risk only** (the first risk listed in each incident's THM Expression).

### 4.3 Alignment Principle Coverage

| Principle | Aligned Incidents | Displaced Incidents |
|-----------|-------------------|---------------------|
| (1) Governance Management Traceability | [List A###] | [List D###] |
| (2) Information Curation Variety | [List A###] | [List D###] |
| (3) Inference Interaction Accountability | [List A###] | [List D###] |
| (4) Intelligence Cooperation Integrity | [List A###] | [List D###] |

**Incident-weighted principle engagement:**

| Principle | Alignment Incidents | Displacement Incidents | Total Engagement |
|-----------|---------------------|------------------------|------------------|
| (1) Governance Management Traceability | [X] | [Y] | [X+Y] |
| (2) Information Curation Variety | [X] | [Y] | [X+Y] |
| (3) Inference Interaction Accountability | [X] | [Y] | [X+Y] |
| (4) Intelligence Cooperation Integrity | [X] | [Y] | [X+Y] |

**Key observation:** [Identify the principle under greatest pressure, providing its displacement-to-alignment ratio and stating what drives it.]

---

## 5. Key Patterns

### Pattern 1: [Pattern Name]

[Description of the pattern observed across multiple incidents. Reference specific incident numbers. Explain the systemic issue or strength. Describe how multiple incidents combine to create a larger governance effect.]

[If the pattern involves alignment-displacement contradiction, use a table:]

| Alignment Practice | Contradicted By | Effect |
|---|---|---|
| [Incident] | [Incident] | [How the displacement undermines the alignment.] |

[If the pattern involves convergent displacement, describe the compound effect.]

**Incidents involved:** [List all incidents contributing to this pattern.]
**Priority:** Highest / High / Medium / Low

### Pattern 2: [Pattern Name]

[Description and analysis.]

**Incidents involved:** [List.]
**Priority:** [Level.]

[Continue for all significant patterns.]

---

## 6. THM Governance Spine (Aligned Architecture)

When the statute achieves proper traceability, it follows this pattern:

> `[Authority:Direct] -> [Authority:Indirect] + [Agency:Indirect] -> [Agency:Direct]`

Strongest implementations by incident:
- **[Category A##] ([Incident numbers]):** [1-2 sentences explaining why this incident best exemplifies the governance spine, detailing how it creates end-to-end traceability, maintains classification boundaries, or preserves Direct Agency capacity.]
- **[Category A##] ([Incident numbers]):** [Brief description.]

[Continue for each strongest implementation.]

---

## 7. Recommendations

### 7.1 [Recommendation Title]

**Addresses:** [List incident numbers this recommendation addresses.]
**Current state:** [Brief description of the problem.]

**Recommended change:**
> [Specific proposed provision text or structural change.]

**Rationale:** [State why this change improves THM alignment. Note which alignment incidents it strengthens if applicable.]

---

### 7.2 [Recommendation Title]

**Addresses:** [Incident numbers.]
**Current state:** [Problem description.]

**Recommended change:**
> [Proposed change.]

**Rationale:** [Explanation.]

[Continue for all recommendations. Recommendations must address the patterns identified in Section 5, extending beyond individual incidents.]

---

## Disclaimer (Scope, Sources, and Responsibility)

This project operates independently. It receives zero sponsorship or endorsement from any legislature, regulator, government, or organization. Statute names and official titles serve identification purposes only. This material is provided "as is" for informational and educational purposes. It constitutes independent analysis, distinct from legal, financial, security, or other professional advice. Readers must avoid relying on it as the sole basis for operational, procurement, policy, or deployment decisions. The intent of this work is improving safety, transparency, and governance for all parties. It serves the purpose of mitigation analysis, distinct from instructions for exploitation. Readers assume responsibility for losses or damages arising from use or interpretation of this report. The authors and contributors bear zero liability for such outcomes.

---

**END OF REPORT**

---

# Template Usage Guide

**For evaluators using this template:**

## Phase 1: Collection and Classification

1. **Obtain the statute:** Use the official publication, recording the edition and retrieval date in Section 1.
2. **Initial pass:** Read the entire statute and mark provisions as potential alignment (A) or displacement (D).

## Phase 2: Strict Incident Definition

Incidents must satisfy **ALL THREE** criteria:

1. **Single mechanism:** It describes one identifiable governance mechanism, avoiding multiple provisions restating the same rule.
2. **THM-expressible:** It can be written as a `->` flow (alignment) or a `>` displacement with `= [Risk:CODE]`.
3. **Class classification relevance:** It directly concerns the classification of Authority or Agency as Direct or Indirect, or the traceability between them.

**Handling observations failing any criterion:**
- If part of a larger mechanism, merge it into the parent incident.
- If outside class classification scope, place it in analysis prose, unnumbered.

## Phase 3: Documentation

For each incident, document the following fields:

**Alignment incidents (Section 2) require:**
- [ ] Category name and number (A01, A02, ...)
- [ ] Location in statute
- [ ] THM Tags
- [ ] Applicable Principles
- [ ] Incident number and exact quote
- [ ] THM Flow expression using `->`
- [ ] Status: "Aligned"
- [ ] Analysis explaining the governance mechanism
- [ ] Handling proposal for maintaining or extending

**Displacement incidents (Section 3) require:**
- [ ] Category name and number (D01, D02, ...)
- [ ] Location in statute
- [ ] THM Tags
- [ ] Applicable Principles
- [ ] Incident number and exact quote
- [ ] THM Expression using `>` and `= [Risk:CODE]`
- [ ] Status: "Explicit Displacement" or "Potential Displacement"
- [ ] Entity-Identifier Check: Yes/No/Unclear (with explanation if Yes)
- [ ] Analysis explaining the displacement
- [ ] Handling proposal with specific From/To language

## Phase 4: Synthesis

1. **Summary tables:** Count incidents, calculate percentages, map to principles.
2. **Patterns:** Identify systemic patterns across categories.
3. **Governance spine:** Identify strongest alignment implementations.
4. **Recommendations:** Derive specific, actionable recommendations from findings.

---

## Status Label Criteria

**"Aligned"** applies to incidents where:
- The flow uses `->` (proper traceability).
- Roles receive correct classification as Direct or Indirect.
- Zero displacement patterns are present.

**"Explicit Displacement"** applies when:
- The language directly attributes Direct properties to Indirect sources, or Direct properties are downgraded to Indirect.
- The `>` pattern is clearly present in the text.
- Examples: a provision deeming automated system decisions "final," a provision treating statistical outputs as findings of fact, a provision assigning governance to a system rather than to governed capacities.

**"Potential Displacement"** applies when:
- The language is ambiguous or suggestive.
- Risk is present but clarifiable.
- The mechanism is aligned while framing is displaced.
- Examples: defined terms naming a system as the agent of an operation where the operation itself preserves Direct Agency capacity.

---

## Scope Boundaries

**Defined terms are structural instruments.** The existence of a defined role (such as Data Fiduciary or Consent Manager) defines a capacity within the governance flow. Displacement occurs in provisions that treat the capacity as an ontological entity (attribution of Authority or Agency to the entity as such) or that remove Direct Agency capacity from the flow, absent from the definition itself.

**General legal quality fall outside THM scope absent a Direct/Indirect class boundary crossing.** Drafting clarity, enforcement strength, and constitutional validity represent standard legal concerns. They belong in THM analysis only when the mechanism obscures Direct Authority or displaces Direct Agency. A regulated organization misusing an AI output downstream constitutes implementation conduct, distinct from statutory displacement.