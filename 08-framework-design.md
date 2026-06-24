# MoDoPh Framework — Architecture Design

## Philosophy

A **lean, purpose-built framework** for MoDoPh-native AI systems. Not a general-purpose LLM library — every component serves MoDoPh principles.

```
┌─────────────────────────────────────────────────────────────────┐
│                        MoDoPh Framework                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                      Brain Module                          │   │
│  │  • Transformer with SDPA + Gradient Checkpointing          │   │
│  │  • RoPE positional encoding                               │   │
│  │  • Optimized for RTX 4060 (8GB VRAM)                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    Library Module                          │   │
│  │  • KnowledgeStore (SQLite + JSON)                         │   │
│  │  • KnowledgeFilter (quality gates)                         │   │
│  │  • KnowledgeIngestor (HF → structured)                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   MoDoPh Module                            │   │
│  │  ┌─────────────┐ ┌──────────────┐ ┌──────────────────┐   │   │
│  │  │     Mo      │ │      Do      │ │        Ph        │   │   │
│  │  │ (Moral)     │ │   (Doubt)    │ │  (Philosophy)    │   │   │
│  │  └─────────────┘ └──────────────┘ └──────────────────┘   │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │              ReasoningPipeline                      │   │   │
│  │  │  Think → Evaluate → Rethink → Decide → Respond      │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │               ResponseMetadata                     │   │   │
│  │  │  Confidence | Assumptions | Contradictions        │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Learning Module                           │   │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────┐             │   │
│  │  │  Queue   │ │ Analyzer │ │ IdleScheduler  │             │   │
│  │  └──────────┘ └──────────┘ └────────────────┘             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    Core Utilities                         │   │
│  │  • DataLoader (HuggingFace integration)                   │   │
│  │  • Tokenizer (BPE with MoDoPh special tokens)             │   │
│  │  • Trainer (AMP + Gradient Accumulation)                    │   │
│  │  • Config (YAML-based, deeply configurable)                 │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Module Design

### 1. Brain Module (`modoph/brain/`)

**Purpose:** The reasoning engine — a lightweight transformer optimized for RTX 4060.

**Components:**
- `model.py` — Transformer architecture with SDPA
- `attention.py` — Flash Attention via SDPA
- `embedding.py` — RoPE + token embeddings
- `block.py` — Transformer block

**Optimizations for RTX 4060:**
- SDPA (Flash Attention compatible)
- Gradient checkpointing (50% memory reduction)
- Mixed precision (FP16)
- Efficient batch sizing

### 2. Library Module (`modoph/library/`)

**Purpose:** Structured external knowledge — the "memory" that makes the brain powerful.

**Components:**
- `store.py` — KnowledgeStore (SQLite + JSON files)
- `filter.py` — KnowledgeFilter (quality gates)
- `ingest.py` — KnowledgeIngestor (HF → structured)
- `index.py` — Search index (inverted index)

**Design Principles:**
- Modular: Each concept is standalone
- Structured: Categories, relationships, quality scores
- Searchable: Fast retrieval via inverted index
- Expandable: Grows over time, doesn't bloat the model

### 3. MoDoPh Module (`modoph/core/`)

**Purpose:** Architecture-level MoDoPh components — NOT prompts, NOT wrappers.

**Components:**
- `moral_compass.py` — Evaluates consequences & ethics (Mo)
- `self_doubt.py` — Multi-path reasoning & critique (Do)
- `philosophy_layer.py` — Strategy decision (Ph)
- `pipeline.py` — Orchestrates the full reasoning flow
- `metadata.py` — ResponseMetadata dataclass

**Key Design:**
- Components are **architecture-level**, integrated into the reasoning flow
- Not prompts injected at inference time
- Not wrapper layers on top of a base model
- Native to the system's design

### 4. Learning Module (`modoph/learn/`)

**Purpose:** Self-improvement without retraining.

**Components:**
- `engine.py` — LearningEngine (orchestrator)
- `queue.py` — LearningQueue (pending tasks)
- `analyzer.py` — ErrorAnalyzer (root cause)
- `scheduler.py` — IdleScheduler (background)

**Learning Modes:**
- **Reactive:** Triggered during interaction (low confidence → queue task)
- **Idle:** Background processing when system is not serving queries
- **Error-Driven:** Understands WHY wrong, not just WHAT was wrong

### 5. Core Utilities (`modoph/core/`)

**Components:**
- `data.py` — DataLoader with HuggingFace integration
- `tokenizer.py` — BPE tokenizer with MoDoPh special tokens
- `trainer.py` — Training loop with AMP, gradient accumulation
- `config.py` — YAML configuration system
- `utils.py` — Common utilities

---

## Configuration System

All aspects configurable via YAML:

```yaml
# brain: Model architecture
brain:
  vocab_size: 32000
  d_model: 384
  n_heads: 6
  n_layers: 8
  max_seq_len: 512
  dropout: 0.1
  rope_theta: 10000
  gradient_checkpointing: true

# library: Knowledge system
library:
  path: "knowledge/"
  min_quality: 0.5
  max_concepts_per_query: 10
  index_rebuild_threshold: 50

# modoph: MoDoPh behavior
modoph:
  reasoning_paths: 3
  confidence_threshold: 0.6
  moral_risk_levels: [low, medium, high]
  response_strategies: [commit, hedge, explore, defer]

# learning: Self-improvement
learning:
  idle_check_interval: 300
  max_tasks_per_cycle: 5
  confidence_trigger: 0.4
  contradiction_trigger: 0.3

# training: Optimized for RTX 4060
training:
  batch_size: 12
  gradient_accumulation: 4
  max_epochs: 60
  learning_rate: 5e-4
  weight_decay: 0.1
  grad_clip: 1.0
  use_amp: true
  early_stopping_patience: 8
```

---

## Data Flow

### Query Flow:
```
User Query
    │
    ▼
┌─────────────────────┐
│  Knowledge Retrieval │
│  (Library Module)   │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│  Multi-Path Reasoner │
│  (MoDoPh Module)    │
└─────────────────────┘
    │
    ├──► Moral Compass ──► Risk Assessment
    │
    ├──► Self-Doubt ────► Path Critique
    │
    └──► Philosophy ───► Strategy Decision
                    │
                    ▼
┌─────────────────────┐
│  Response Assembly  │
│  + Metadata         │
└─────────────────────┘
    │
    ├──► Response to User
    │
    └──► Weakness → Learning Queue
```

### Idle Learning Flow:
```
Idle Trigger
    │
    ▼
┌─────────────────────┐
│  Process Queue      │
│  (Learning Module)  │
└─────────────────────┘
    │
    ├──► Fetch Knowledge (HF)
    │
    ├──► Filter Quality
    │
    ├──► Add to Library
    │
    └──► Update Index
```

---

## File Structure

```
modoph/
├── __init__.py
├── brain/                    # Brain module
│   ├── __init__.py
│   ├── model.py             # Transformer with SDPA
│   ├── attention.py          # Flash Attention
│   ├── embedding.py         # RoPE + embeddings
│   └── block.py             # Transformer block
├── library/                 # Library module
│   ├── __init__.py
│   ├── store.py             # KnowledgeStore
│   ├── filter.py           # KnowledgeFilter
│   ├── ingest.py            # KnowledgeIngestor
│   └── index.py             # Search index
├── core/                    # MoDoPh core
│   ├── __init__.py
│   ├── moral_compass.py     # Mo component
│   ├── self_doubt.py        # Do component
│   ├── philosophy_layer.py  # Ph component
│   ├── pipeline.py          # Reasoning pipeline
│   └── metadata.py          # ResponseMetadata
├── learn/                   # Learning module
│   ├── __init__.py
│   ├── engine.py            # LearningEngine
│   ├── queue.py            # LearningQueue
│   ├── analyzer.py          # ErrorAnalyzer
│   └── scheduler.py         # IdleScheduler
├── utils/                   # Utilities
│   ├── __init__.py
│   ├── config.py           # Config loader
│   ├── data.py             # DataLoader
│   ├── tokenizer.py         # BPE tokenizer
│   ├── trainer.py           # Training loop
│   └── logging.py          # Logging utilities
└── cli.py                  # CLI interface
```

---

## Design Principles

1. **Minimal Overhead** — No unnecessary abstractions
2. **Deep Configurability** — Every aspect tunable via YAML
3. **RTX 4060 Optimized** — SDPA + gradient checkpointing + AMP
4. **MoDoPh Native** — Architecture built for MoDoPh principles
5. **Extensible** — Easy to add new components
6. **Research-Ready** — Metadata, logging, analysis tools

---

## Comparison with Other Approaches

| Aspect | MoDoPh Framework | Pico | nanoGPT | LitGPT |
|--------|-----------------|------|---------|--------|
| Purpose | MoDoPh-native research | Small LM research | Teaching | Production LLM |
| Custom Architecture | Native support | Limited | Manual | None |
| Knowledge System | Built-in | None | None | None |
| Learning Loop | Built-in | None | None | None |
| Memory (RTX 4060) | Optimized | Yes | Manual | Heavy |
| MoDoPh Components | First-class | No | No | No |
