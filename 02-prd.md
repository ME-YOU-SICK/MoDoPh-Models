# MoDoPh v2 — Product Requirements Document (PRD)

---

## 1. System Overview

MoDoPh v2 is a **MoDoPh-native AI system** — a lightweight, knowledge-driven, reasoning-first, self-improving intelligence system. It is NOT a traditional LLM. It is built from first principles around structured thinking, self-awareness, and continuous improvement.

---

## 2. System Goals

### Primary Goals:
1. **Structured Reasoning** — Every response is the result of processed multi-step reasoning, not direct generation
2. **Explicit Confidence** — Every response carries measurable, meaningful confidence tied to reasoning quality
3. **External Knowledge** — Intelligence emerges from interaction between lightweight brain and structured library
4. **Self-Improvement** — System learns from its own weaknesses during idle time without retraining
5. **Transparency** — Full metadata on assumptions, contradictions, uncertainties, and alternative views

### Secondary Goals:
6. **Local Runnability** — Runnable on consumer hardware (8GB RAM, optional GPU)
7. **Knowledge Filtering** — Ability to separate valuable knowledge from junk
8. **Error-Driven Learning** — Improves by understanding WHY it was wrong

---

## 3. Constraints

| Constraint | Detail |
|---|---|
| Model Size | < 500MB checkpoint (target: ~15-25M parameters) |
| Memory | Runnable on 8GB RAM minimum |
| GPU | Optional — must work CPU-only |
| Training Time | Initial training < 24 hours on consumer GPU |
| Knowledge Storage | < 2GB for knowledge base (v1) |
| Response Time | < 30 seconds for full MoDoPh reasoning pipeline |
| Dependencies | PyTorch, HuggingFace datasets, standard Python libs only |

---

## 4. Success Metrics

### Quantitative:
| Metric | Target | Measurement |
|---|---|---|
| Confidence Calibration Error | < 10% | |predicted_confidence - actual_accuracy| |
| Knowledge Retrieval Recall | > 80% | Relevant concepts found / total relevant concepts |
| Self-Doubt Coverage | > 60% | Alternative paths with valid insights / total queries |
| Learning Rate | > 5% knowledge growth/week | New quality concepts added during idle |
| Response Quality Score | > 0.7 | Composite of diversity, coherence, reasoning depth |
| Repetition Score | < 0.15 | 1 - (unique trigrams / total trigrams) |
| Philosophical Vocabulary Usage | > 0.3 | Ratio of philosophical terms in output |

### Qualitative:
- Responses demonstrate multi-step reasoning
- System acknowledges uncertainty appropriately
- System presents multiple perspectives on ambiguous topics
- System improves over time without explicit retraining
- Metadata is actionable for developers and users

---

## 5. User Controls

### Developer Controls:
| Control | Description |
|---|---|
| `--reasoning-depth` | Number of reasoning paths to generate (1-5) |
| `--confidence-threshold` | Minimum confidence to commit (0.0-1.0) |
| `--knowledge-scope` | Which knowledge domains to query |
| `--learning-mode` | Enable/disable idle-time learning |
| `--debug-reasoning` | Show full reasoning pipeline output |
| `--export-metadata` | Save response metadata to file |

### User Controls (Interactive Mode):
| Control | Description |
|---|---|
| `mode` | Toggle between base and modoph generation |
| `temp <value>` | Adjust temperature |
| `depth <value>` | Adjust reasoning depth |
| `show-reasoning` | Display reasoning chain |
| `show-metadata` | Display response metadata |
| `learning-status` | Show learning queue status |

---

## 6. Expected Behavior

### On Query:
1. System retrieves relevant knowledge from library
2. System generates 2-3 reasoning paths
3. System evaluates each path through Moral Compass
4. Philosophy Layer decides response strategy
5. System generates response with attached metadata
6. Weaknesses are logged for future learning

### On Idle:
1. System analyzes logged weaknesses
2. System identifies knowledge gaps and reasoning flaws
3. System fetches new knowledge from HuggingFace datasets
4. System filters and structures new knowledge
5. System updates knowledge base and index
6. System is ready for next query with improved knowledge

### On Error:
1. System identifies type of error (knowledge gap, reasoning flaw, assumption error)
2. System logs error with root cause analysis
3. System generates learning task
4. System addresses task during idle time
5. System tracks improvement over time

---

## 7. Non-Goals

- NOT a replacement for large LLMs
- NOT optimized for speed over quality
- NOT a general-purpose chatbot
- NOT designed for creative writing or code generation
- NOT intended to memorize all knowledge

---

## 8. Version Roadmap

| Version | Scope |
|---|---|
| v1.0 | Core model + knowledge store + basic MoDoPh pipeline + HF data ingestion |
| v1.5 | Multi-path reasoning + metadata system + learning queue |
| v2.0 | Idle-time learning + error-driven improvement + knowledge filtering |
| v2.5 | Auto-research loop + advanced self-doubt + relationship mapping |
| v3.0 | Full self-improving system with measurable intelligence growth |
