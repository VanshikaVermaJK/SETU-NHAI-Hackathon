# SETU-NHAI-Hackathon# SETU

### Secure, Synchronised & Traceable Engineering Intelligence for DPR Appraisal

**NHAI Innovation Hackathon 8.0 — AI-Enabled Automated Review & Validation of National Highway DPRs**

---

## The Problem

Detailed Project Reports (DPRs) for National Highways run into thousands of pages across
engineering, survey, cost, environmental and traceability documents. Manual appraisal is
slow, inconsistent, and prone to missed cross-references between linked sections — a change
in alignment, for example, may not be reflected in the cost estimate or the drawings.

## Our Solution

**SETU** is a unified AI framework that reviews, validates and audits highway DPRs
automatically. It merges three capabilities into one appraisal pipeline:

1. **Unified DPR Intelligence & Validation** — reads the full DPR and checks each section
   against NHAI norms and internal consistency.
2. **DPR-Sync (Engineering Synchronisation)** — detects where linked sections disagree
   (alignment ↔ cost ↔ drawings ↔ quantities) so mismatches surface before approval.
3. **Graph-Based Intelligent Validation** — maps the DPR as a connected graph of clauses,
   figures and references, making every finding **traceable** back to its source page.

> Pilot context: **Madhya Pradesh** National Highway projects.

## How It Works

```
DPR (PDF / documents)
        │
        ▼
 [ Ingestion & parsing ]
        │
        ▼
 [ Section classification + extraction ]
        │
        ▼
 [ Validation engine ]──► rule checks vs NHAI norms
        │
        ▼
 [ DPR-Sync ]──► cross-section consistency
        │
        ▼
 [ Graph builder ]──► traceable clause-to-source map
        │
        ▼
 Appraisal report + flagged issues + audit trail
```

*(Replace this block with your `docs/architecture.png` diagram once ready.)*

## Repository Structure

| Path | Contents |
|------|----------|
| `proposal/` | SETU concept note (PDF) |
| `docs/` | Architecture & workflow diagrams |
| `prototype/` | Prototype code / notebooks |
| `demo/` | Screenshots and demo video link |

## Tech Stack

_Fill in what you actually use, e.g.:_
- Document parsing: _(PDF/layout tooling)_
- NLP / models: _(model names)_
- Graph layer: _(graph DB / library)_
- Interface: _(web / dashboard)_

## Team

- Dr. Hemraj Shobharam Lamkuche
- Ruchita Tanu
- Vanshika Verma

---

*Submitted for the NHAI Innovation Hackathon 8.0.*
