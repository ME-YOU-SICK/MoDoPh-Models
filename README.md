# MoDoPh-Philosophy

A lightweight, knowledge-driven, self-improving AI system built from first principles around the MoDoPh architecture (Moral Compass, Constructive Self-Doubt, Philosophy Layer).

This is **not** a traditional LLM. It is a reasoning-first system that separates:
- **Brain** (lightweight neural model for reasoning)
- **Library** (external structured knowledge system)
- **MoDoPh Layer** (architecture-level components for structured thinking)

See [Full System Rebuild Request](docs/) for the complete redesign.

---

## 📦 System Overview

MoDoPh v2 implements the full MoDoPh philosophy:
- **Cheetah Brain**: Small transformer (~25M params) for reasoning, not memorization
- **Ever-Expanding Library**: Structured, modular, searchable knowledge base
- **Multi-Step Reasoning**: Think → Evaluate → Rethink → Decide → Respond
- **Explicit Metadata**: Every response carries confidence, assumptions, contradictions, uncertainties
- **Self-Improvement**: Learns from weaknesses during idle time without retraining
- **Knowledge Filtering**: Separates valuable knowledge from junk
- **Error-Driven Learning**: Improves by understanding WHY it was wrong

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Collect Data from HuggingFace
```bash
python scripts/collect_data.py --layers all --merge --split
```

### 3. Train Tokenizer
```bash
python scripts/train_tokenizer.py
```

### 4. Train Model (All Phases)
```bash
python src/model/train.py
```

### 5. Evaluate
```bash
python src/evaluate.py
```

### 6. Generate Text
```bash
# Single query
python src/generate.py --prompt "What is the meaning of life?"

# Interactive mode
python src/generate.py
# Commands: mode, temp <val>, depth <val>, show-reasoning, show-metadata, learn, status
```

### 7. Run Idle Learning
```bash
python src/generate.py --learn
```

---

## 📁 Project Structure

```
modoph-philosophy/
├── config/                 # Configuration files
├── data/                   # Training data, tokenizer, datasets
├── docs/                   # Design documents (01-concept-mapping.md through 07-trade-offs.md)
├── knowledge/              # Structured knowledge store (concepts, relationships, etc.)
├── logs/                   # Training logs, evaluation results
├── scripts/                # Data collection, tokenizer training
├── src/
│   ├── model/              # Transformer model, training, dataset
│   ├── knowledge/          # Knowledge store, filter, ingestor
│   ├── modoph/             # Moral compass, self-doubt, philosophy layer, pipeline
│   ├── learning/           # Learning engine, queue, error analyzer
│   ├── evaluate.py         # Evaluation suite
│   └── generate.py         # Interactive generation CLI
└── tests/                  # Unit tests (to be added)
```

---

## 📊 Expected Performance

| Metric | Target |
|---|---|
| Model Size | < 500MB checkpoint (~25M parameters) |
| Memory Usage | < 4GB RAM (idle), < 6GB RAM (generation) |
| Response Time | < 30 seconds (full MoDoPh pipeline) |
| Knowledge Store | 1000+ initial concepts, grows 5%/week idle |
| Confidence Calibration | Error < 10% (after interaction data) |
| Reasoning Depth | 2-5 paths per query |

---

## 🔧 Configuration

See `config/config.json` for adjustable parameters:
- Model size (vocab, dimensions, layers)
- Training hyperparameters
- MoDoPh behavior (reasoning paths, confidence thresholds)
- Knowledge store settings
- Learning system parameters

---

## 📚 Design Documentation

See the `docs/` directory for detailed design:
1. [Concept → System Mapping](docs/01-concept-mapping.md)
2. [Product Requirements Document](docs/02-prd.md)
3. [Architecture Design](docs/03-architecture.md)
4. [Data Strategy (HF Layered Datasets)](docs/04-data-strategy.md)
5. [Training Strategy](docs/05-training-strategy.md)
6. [Implementation Plan](docs/06-implementation-plan.md)
7. [Trade-offs & Limitations](docs/07-trade-offs.md)

---

## 🧪 Evaluation

Run the evaluation suite to measure:
- Response diversity and repetition
- Philosophical vocabulary usage
- Confidence calibration (MoDoPh mode)
- Strategy distribution (commit/hedge/explore/defer)

Results saved to `logs/evaluation_results.json`

---

## 🔄 Learning System

MoDoPh v2 improves continuously:

**Reactive Learning (during interaction):**
- Low confidence responses → queued for knowledge fetch
- Contradictions → queued for reasoning improvement
- Weak assumptions → queued for assumption strengthening

**Idle-Time Learning (background):**
- Processes learning queue
- Fetches new knowledge from HuggingFace datasets
- Filters and structures knowledge
- Updates knowledge base and search index
- Self-reflection on past errors

**Error-Driven Improvement:**
- Analyzes WHY responses were inadequate
- Identifies root cause (knowledge gap, reasoning flaw, assumption error)
- Generates targeted learning tasks

---

## ⚠️ Current Limitations

See [Trade-offs & Limitations](docs/07-trade-offs.md) for detailed assessment.

**Initial Version Expectations:**
- Model may produce incoherent or repetitive output until fully trained
- Knowledge retrieval integration requires training to be effective
- Confidence scores need interaction data for calibration
- Self-doubt may be noisy initially (rule-based)
- Idle learning effectiveness grows with knowledge base

---

## 🔮 Future Directions

- v2.5: Auto-research loop (generate → evaluate → modify → test → keep/discard)
- v2.5: Periodic fine-tuning on accumulated interaction data
- v3.0: Relationship mapping in knowledge store (concept graphs)
- v3.0: Multi-modal knowledge integration
- v3.0: Domain specialization (ethics, epistemology, metaphysics tracks)

---

Built with the conviction that **intelligence is not the amount of information stored, but the ability to reason using accessible knowledge.**
