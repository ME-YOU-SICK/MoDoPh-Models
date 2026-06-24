# MoDoPh v2 — Architecture Design

---

## 1. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        MoDoPh v2 System                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────────────────────────────┐   │
│  │   User Input  │    │         Knowledge Library            │   │
│  └──────┬───────┘    │  ┌──────────┐  ┌──────────┐         │   │
│         │            │  │ Concepts │  │Relations │         │   │
│         ▼            │  └──────────┘  └──────────┘         │   │
│  ┌──────────────┐    │  ┌──────────┐  ┌──────────┐         │   │
│  │  Knowledge   │    │  │Reasoning │  │ Sources  │         │   │
│  │  Retrieval   │◄───┤  │ Patterns │  │  Index   │         │   │
│  └──────┬───────┘    │  └──────────┘  └──────────┘         │   │
│         │            └──────────────────────────────────────┘   │
│         ▼                                                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Multi-Path Reasoning Engine                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐                  │   │
│  │  │ Path A  │  │ Path B  │  │ Path C  │  ...             │   │
│  │  │(focused)│  │(balanced│  │(explorat│                  │   │
│  │  │         │  │         │  │  ive)   │                  │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘                  │   │
│  └───────┼────────────┼────────────┼───────────────────────┘   │
│          │            │            │                            │
│          ▼            ▼            ▼                            │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  MoDoPh Layer                             │   │
│  │  ┌────────────┐ ┌──────────────┐ ┌──────────────────┐   │   │
│  │  │    Mo      │ │      Do      │ │        Ph        │   │   │
│  │  │ (Moral     │ │(Constructive │ │  (Philosophy     │   │   │
│  │  │ Compass)   │ │ Self-Doubt)  │ │     Layer)       │   │   │
│  │  └────────────┘ └──────────────┘ └──────────────────┘   │   │
│  └───────────────────────────┬──────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Response + Metadata Generator                │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  confidence | gap | assumptions | contradictions │   │   │
│  │  │  uncertainties | weakest_point | alternative_views│   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  └───────────────────────────┬──────────────────────────────┘   │
│                              │                                  │
│              ┌───────────────┼───────────────┐                 │
│              ▼               ▼               ▼                 │
│         ┌────────┐    ┌──────────┐    ┌──────────────┐        │
│         │Response│    │ Learning │    │  Error Log   │        │
│         │ to User│    │  Queue   │    │              │        │
│         └────────┘    └────┬─────┘    └──────────────┘        │
│                            │                                   │
│                     ┌──────┴──────┐                           │
│                     │ Idle-Time   │                           │
│                     │ Learning    │                           │
│                     │  Engine     │                           │
│                     └─────────────┘                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Core Components

### 2.1 MoDoPhModel (The Brain)

```python
class MoDoPhModel(nn.Module):
    """Lightweight decoder-only transformer — the reasoning engine."""

    Config:
        vocab_size: 32000          # From smollm-corpus tokenizer
        d_model: 384               # Small but capable
        n_heads: 6
        n_layers: 8
        max_seq_len: 512
        dropout: 0.15
        rope_theta: 10000

    Architecture:
        - Rotary Positional Encoding (RoPE)
        - Pre-norm Transformer blocks
        - Causal multi-head attention
        - SiLU activation in FFN
        - Weight tying (embeddings ↔ LM head)
        - GPT-style initialization
```

**Key Design Decisions:**
- Small by design — intelligence comes from reasoning structure, not parameters
- Trained on reasoning patterns, not raw memorization
- Serves as the "thinking engine" that uses external knowledge

---

### 2.2 KnowledgeStore (The Library)

```python
class KnowledgeStore:
    """Structured, modular, hierarchical, searchable knowledge base."""

    Storage: SQLite + JSON files
    Index: In-memory inverted index for fast retrieval

    Structure:
        knowledge/
        ├── concepts/          # Individual concept entries (JSON)
        │   ├── ethics/
        │   ├── epistemology/
        │   ├── metaphysics/
        │   └── ...
        ├── relationships/     # Concept-to-concept graph (JSON)
        ├── reasoning/         # Reasoning patterns and frameworks
        ├── sources/           # Source metadata and quality scores
        └── index.json         # Searchable inverted index

    Methods:
        - query(keywords, category, depth) → List[Concept]
        - add_concept(concept) → bool
        - update_concept(concept_id, updates) → bool
        - get_related(concept_id, max_depth) → List[Concept]
        - search(query_string) → List[Concept]
        - filter_by_quality(min_score) → List[Concept]
        - export() → dict
        - import(data) → bool
```

**Concept Entry Schema:**
```json
{
  "id": "concept_001",
  "name": "Utilitarianism",
  "category": "ethics",
  "subcategory": "normative_ethics",
  "summary": "Ethical theory that actions are right if they promote happiness...",
  "key_principles": [
    "Greatest happiness principle",
    "Consequentialist framework",
    "Impartial consideration of interests"
  ],
  "arguments_for": ["..."],
  "arguments_against": ["..."],
  "related_concepts": ["concept_042", "concept_108"],
  "sources": ["hf_wikipedia_ethics", "hf_gutenberg_mill_utilitarianism"],
  "quality_score": 0.87,
  "last_updated": "2026-04-07",
  "confidence": 0.92,
  "version": 3
}
```

---

### 2.3 ReasoningPipeline

```python
class ReasoningPipeline:
    """Orchestrates the full MoDoPh reasoning flow."""

    Flow:
        1. Input Analysis — Parse query, identify key concepts
        2. Knowledge Retrieval — Query KnowledgeStore
        3. Multi-Path Generation — Generate N reasoning paths
        4. Self-Doubt — Challenge each path
        5. Moral Compass — Evaluate consequences
        6. Philosophy Layer — Decide response strategy
        7. Response Assembly — Generate final answer
        8. Metadata Generation — Attach structured metadata
        9. Learning Queue — Log weaknesses

    Methods:
        - process(query, config) → ResponseWithMetadata
        - _retrieve_knowledge(query) → List[Concept]
        - _generate_paths(query, concepts, n_paths) → List[ReasoningPath]
        - _apply_self_doubt(paths) → DoubtReport
        - _apply_moral_compass(paths) → MoralReport
        - _apply_philosophy_layer(paths, doubt, moral) → Strategy
        - _assemble_response(strategy, paths) → Response
        - _generate_metadata(paths, doubt, moral, strategy) → Metadata
        - _queue_learning(metadata) → LearningTask
```

---

### 2.4 Moral Compass (Mo)

```python
class MoralCompass:
    """Evaluates ethical implications and consequences of responses."""

    Evaluates:
        - consequence_severity: How bad is it if this answer is wrong?
        - ethical_weight: Does this answer have ethical implications?
        - risk_level: low | medium | high
        - affected_domains: Which areas could be impacted?

    Influences:
        - Response confidence (lower for high-risk topics)
        - Hedging behavior (more hedging for ethical topics)
        - Whether to present multiple perspectives

    Methods:
        - evaluate(response, context) → MoralReport
        - assess_risk(topic, confidence) → RiskLevel
        - should_hedge(moral_report) → bool
```

---

### 2.5 Constructive Self-Doubt (Do)

```python
class SelfDoubt:
    """Generates and critiques multiple reasoning paths."""

    Does:
        - Generate 2-5 alternative reasoning paths
        - Identify assumptions in each path
        - Find contradictions between paths
        - Score each path's logical coherence
        - Flag weak reasoning points

    Outputs:
        - alternative_paths: List[ReasoningPath]
        - assumption_flags: List[Assumption]
        - contradiction_score: float (0-1)
        - coherence_scores: List[float]
        - weakest_point: str

    Methods:
        - generate_paths(query, context, n=3) → List[ReasoningPath]
        - critique_path(path) → PathCritique
        - find_contradictions(paths) → List[Contradiction]
        - identify_assumptions(path) → List[Assumption]
        - score_coherence(path) → float
```

---

### 2.6 Philosophy Layer (Ph)

```python
class PhilosophyLayer:
    """Decides HOW to respond based on analysis."""

    Decides:
        - response_strategy: commit | hedge | explore | defer
        - perspective_count: How many viewpoints to present
        - confidence_modifier: Adjust confidence based on context
        - tone: authoritative | exploratory | cautious | neutral

    Strategy Rules:
        - High confidence + low risk → commit
        - Medium confidence + any risk → hedge
        - Low confidence OR contradictions → explore
        - Very low confidence OR knowledge gap → defer

    Methods:
        - decide_strategy(confidence, moral, doubt) → Strategy
        - determine_perspectives(doubt_report) → int
        - adjust_confidence(base_confidence, moral, doubt) → float
```

---

### 2.7 ResponseMetadata

```python
@dataclass
class ResponseMetadata:
    """Structured metadata attached to every response."""

    confidence: float                    # 0.0 - 1.0
    confidence_gap: float                # Uncertainty range
    assumptions: List[str]               # Key assumptions made
    contradictions: List[str]            # Detected contradictions
    uncertainties: List[str]             # Known unknowns
    weakest_point: str                   # Most vulnerable reasoning point
    alternative_views: List[str]         # Other valid perspectives
    reasoning_depth: int                 # Number of reasoning steps
    knowledge_sources: List[str]         # Concepts used
    risk_level: str                      # low | medium | high
    response_strategy: str               # commit | hedge | explore | defer
    timestamp: str
    query_hash: str                      # For tracking improvements
```

---

### 2.8 LearningEngine

```python
class LearningEngine:
    """Manages reactive and idle-time learning."""

    Components:
        - LearningQueue: Pending learning tasks
        - ErrorAnalyzer: Root cause analysis of failures
        - KnowledgeUpdater: Fetches and integrates new knowledge
        - KnowledgeFilter: Quality control for new knowledge
        - IdleScheduler: Background learning orchestrator

    Reactive Learning:
        - Triggered by: low confidence, contradictions, knowledge gaps
        - Action: Log weakness, queue learning task
        - Timing: Immediate (during response)

    Idle Learning:
        - Triggered by: System idle, learning queue non-empty
        - Action: Research, update knowledge, refine understanding
        - Timing: Background (when not serving queries)

    Methods:
        - queue_task(task) → bool
        - process_queue(max_tasks=5) → List[LearningResult]
        - analyze_error(response, metadata) → ErrorAnalysis
        - fetch_knowledge(gap) → List[KnowledgeCandidate]
        - filter_and_add(candidates) → int (count added)
        - run_idle_cycle() → IdleReport
```

---

### 2.9 KnowledgeFilter

```python
class KnowledgeFilter:
    """Separates valuable knowledge from junk."""

    Scores:
        - structural_quality: Is it well-organized?
        - logical_coherence: Does it make logical sense?
        - source_reliability: Is the source trustworthy?
        - conceptual_clarity: Is it clearly explained?
        - redundancy: Is this already in the library?

    Rejects:
        - Low-quality sources
        - Redundant information
        - Noisy or incoherent data
        - Contradictory unverified claims

    Methods:
        - score(candidate) → QualityReport
        - should_accept(candidate, threshold=0.6) → bool
        - batch_filter(candidates) → List[AcceptedCandidate]
```

---

## 3. Data Flow Diagrams

### Query Flow:
```
User Query
    ↓
[Parse & Analyze]
    ↓
[Knowledge Retrieval] ────► KnowledgeStore
    ↓
[Multi-Path Generation] ──► 2-5 reasoning paths
    ↓
[Self-Doubt] ─────────────► Critique each path
    ↓
[Moral Compass] ──────────► Evaluate consequences
    ↓
[Philosophy Layer] ───────► Decide strategy
    ↓
[Response Assembly]
    ↓
[Metadata Generation]
    ↓
├── Response to User
├── Metadata to User (optional)
└── Weaknesses to Learning Queue
```

### Idle Learning Flow:
```
Idle Trigger
    ↓
[Check Learning Queue]
    ↓
[Prioritize Tasks]
    ↓
[For Each Task:]
    ├── Identify knowledge gap
    ├── Fetch from HuggingFace datasets
    ├── Filter through KnowledgeFilter
    ├── Structure into Concept entry
    ├── Add to KnowledgeStore
    └── Update Index
    ↓
[Self-Reflection]
    ├── Analyze past low-confidence responses
    ├── Identify patterns in errors
    ├── Generate improvement tasks
    └── Queue for next cycle
    ↓
[Report Generation]
    └── IdleReport (what was learned, what was added)
```

---

## 4. Component Interaction Map

```
MoDoPhModel ────────► Generates reasoning paths
     │
     │ uses
     ▼
KnowledgeStore ◄──── Fetches concepts, relationships
     │
     │ updated by
     ▼
LearningEngine ◄──── Receives weakness signals
     │
     │ filters through
     ▼
KnowledgeFilter ────► Quality gates for new knowledge
     │
     │ reports to
     ▼
ErrorAnalyzer ──────► Root cause analysis
     │
     │ feeds
     ▼
IdleScheduler ──────► Background learning orchestration
```
