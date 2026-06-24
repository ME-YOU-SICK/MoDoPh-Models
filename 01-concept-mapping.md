# MoDoPh v2 — Concept → System Mapping

This document maps every MoDoPh philosophical principle to concrete system components.

---

## 1. MoDoPh Philosophy → System Components

| MoDoPh Principle | System Component | What It Does |
|---|---|---|
| **Cheetah Brain** | `MoDoPhModel` (small transformer, ~15M params) | Lightweight reasoning engine. Does NOT store knowledge. Learns *how* to think, not *what* to know. |
| **Library** | `KnowledgeStore` (structured JSON/SQLite) | External, modular, hierarchical, searchable knowledge base. Facts, concepts, reasoning patterns. |
| **Moral Compass (Mo)** | `MoralCompass` module | Evaluates consequences of being wrong, ethical implications, risk level. Outputs risk_score, ethical_weight, consequence_severity. Influences response confidence and hedging. |
| **Constructive Self-Doubt (Do)** | `SelfDoubt` module | Generates multiple reasoning paths, challenges conclusions, identifies weak assumptions. Outputs alternative_paths, assumption_flags, contradiction_score. |
| **Philosophy Layer (Ph)** | `PhilosophyLayer` module | Decides commit vs hedge vs multi-perspective. Handles ambiguity, uncertainty, conflicting viewpoints. Outputs response_strategy (commit/hedge/explore). |
| **Metadata** | `ResponseMetadata` dataclass | Every response carries: confidence, confidence_gap, assumptions, contradictions, uncertainties, weakest_point, alternative_views. |
| **Learning Loop** | `LearningEngine` | Detects weaknesses from metadata, logs negative stats, generates learning tasks, updates knowledge during idle time. |
| **Knowledge Filtering** | `KnowledgeFilter` | Scores incoming knowledge for quality, rejects junk, prioritizes structured/logical/coherent content. |
| **Multi-Step Thinking** | `ReasoningPipeline` | Orchestrates: Input → Retrieve → Think → Doubt → Evaluate → Decide → Respond. Not instant — processed reasoning. |
| **Idle-Time Intelligence** | `IdleScheduler` | Background process that runs learning tasks, knowledge updates, self-reflection when system is not serving queries. |
| **Error-Driven Learning** | `ErrorAnalyzer` | Analyzes WHY responses were wrong — reasoning flaws, knowledge gaps, assumption errors — not just answer correction. |

---

## 2. Model Design Philosophy

### What the model IS:
- A reasoning engine with structured thinking patterns
- Trained on reasoning structures, not raw facts
- Lightweight enough to run locally (target: < 500MB checkpoint)
- Designed for quality of thought, not quantity of parameters

### What the model is NOT:
- A knowledge repository
- A pattern-matching text generator
- A scaled-up LLM

### Training Target:
The model learns:
1. **How to retrieve** relevant knowledge
2. **How to reason** through problems step-by-step
3. **How to evaluate** its own reasoning
4. **How to express** uncertainty appropriately

---

## 3. Knowledge System Design

### Structure:
```
knowledge/
├── concepts/          # Individual concept files (JSON)
├── relationships/     # Concept-to-concept mappings
├── reasoning/         # Reasoning patterns and frameworks
├── sources/           # Source metadata and quality scores
└── index.json         # Searchable index
```

### Each concept entry:
```json
{
  "id": "concept_001",
  "name": "Utilitarianism",
  "category": "ethics",
  "summary": "...",
  "key_principles": ["..."],
  "related_concepts": ["concept_042", "concept_108"],
  "sources": ["hf_wikipedia_ethics", "hf_gutenberg_mill"],
  "quality_score": 0.87,
  "last_updated": "2026-04-07",
  "confidence": 0.92
}
```

---

## 4. Learning Loop Design

### Reactive Learning (during interaction):
```
Query → Response → Metadata Analysis → Weakness Detection → Log → Queue Learning Task
```

### Idle Learning (background):
```
Learning Queue → Research (HF datasets) → Knowledge Update → Filter → Index → Ready
```

### Error-Driven Learning:
```
Low Confidence Response → ErrorAnalyzer → Identify Root Cause → 
  ├─ Knowledge Gap → Fetch from HF → Add to KnowledgeStore
  ├─ Reasoning Flaw → Generate reasoning training example → Fine-tune
  └─ Assumption Error → Update assumption patterns in knowledge
```

---

## 5. Data Strategy Mapping

| Layer | Dataset (HuggingFace) | Purpose | Processing |
|---|---|---|---|
| Base Language | `HuggingFaceTB/smollm-corpus` | Core language patterns, grammar, fluency | Extract reasoning-heavy subsets, filter noise |
| Knowledge | `wikimedia/wikipedia` (cleaned subset) | Factual knowledge, concepts, definitions | Topic-filter philosophy, clean, structure into concept entries |
| Reasoning | `PG-19` or `gutenberg` style | Deep reasoning, argumentation, essays | Extract argument structures, logical flows |
| MoDoPh Boost | Custom moral/ethical scenarios | Moral compass training, self-doubt patterns | Generate structured reasoning+evaluation pairs |

---

## 6. Response Flow Mapping

```
User Input
    ↓
[1] Knowledge Retrieval — Query KnowledgeStore for relevant concepts
    ↓
[2] Multi-Path Reasoning — Generate 2-3 reasoning paths (SelfDoubt)
    ↓
[3] Moral Compass — Evaluate each path for risk, ethics, consequences
    ↓
[4] Philosophy Layer — Decide: commit, hedge, or present multiple views
    ↓
[5] Response Generation — Produce final answer
    ↓
[6] Metadata Attachment — Confidence, assumptions, contradictions, etc.
    ↓
[7] Learning Queue — Log weaknesses for idle-time improvement
```

---

## 7. Success Criteria

| Metric | Target |
|---|---|
| Confidence calibration | Predicted confidence ≈ actual accuracy (±10%) |
| Knowledge retrieval accuracy | > 80% relevant concepts retrieved |
| Self-doubt effectiveness | > 60% of alternative paths contain valid insights |
| Learning velocity | Knowledge base grows 5% per week during idle |
| Response quality | Eval score > 0.7 on reasoning benchmarks |
| Model size | < 500MB checkpoint, runnable on 8GB RAM |
