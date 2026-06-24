# MoDoPh v2 — Data Strategy

All datasets sourced from HuggingFace. Layered approach: Base → Knowledge → Reasoning → MoDoPh Boost.

---

## 1. Layer Overview

| Layer | Priority | HuggingFace Dataset | Purpose | Target Size |
|---|---|---|---|---|
| Base (Core Language) | Must | `HuggingFaceTB/smollm-corpus` | Language patterns, grammar, fluency | ~500MB text |
| Knowledge | Must | `wikimedia/wikipedia` (20231201.en) | Factual concepts, definitions, explanations | ~200MB filtered |
| Reasoning | Must | `roneneldan/TinyStories` + `HuggingFaceH4/no_robots` | Reasoning structures, logical flows | ~100MB filtered |
| MoDoPh Boost | Optional | Custom-generated | Moral reasoning, self-doubt patterns, philosophy | ~50MB |

---

## 2. Layer Details

### 2.1 Base Layer — smollm-corpus

**Dataset:** `HuggingFaceTB/smollm-corpus`

**Why:** High-quality, pre-cleaned corpus designed for small models. Contains diverse text with good language coverage.

**Collection:**
```python
from datasets import load_dataset

ds = load_dataset("HuggingFaceTB/smollm-corpus", "default", split="train", streaming=True)
```

**Cleaning Pipeline:**
1. Filter documents < 100 chars (noise)
2. Filter documents > 50000 chars (too long, split first)
3. Remove documents with > 30% non-alphabetic characters
4. Remove documents with repeated lines (> 3 repetitions)
5. Normalize whitespace and unicode
6. Language detection — keep only English (langdetect >= 0.9)

**Balancing:**
- This layer forms ~40% of training data
- Focus on reasoning-heavy subsets (essays, explanations, analyses)
- Downweight conversational/chat-like content

---

### 2.2 Knowledge Layer — Wikipedia (Filtered)

**Dataset:** `wikimedia/wikipedia` (subset: 20231201.en)

**Why:** Structured, factual knowledge with consistent formatting. Ideal for building concept entries.

**Collection:**
```python
from datasets import load_dataset

ds = load_dataset("wikimedia/wikipedia", "20231201.en", split="train", streaming=True)
```

**Topic Filtering (Philosophy-Relevant):**
```python
PHILOSOPHY_CATEGORIES = [
    "philosophy", "ethics", "logic", "epistemology", "metaphysics",
    "aesthetics", "political philosophy", "philosophy of mind",
    "philosophy of science", "philosophy of language", "philosophy of religion",
    "moral philosophy", "social philosophy", "philosophical logic",
    "ancient philosophy", "medieval philosophy", "modern philosophy",
    "contemporary philosophy", "eastern philosophy", "western philosophy",
    "existentialism", "phenomenology", "analytic philosophy",
    "continental philosophy", "stoicism", "nihilism", "absurdism",
    "utilitarianism", "deontology", "virtue ethics", "pragmatism",
    "rationalism", "empiricism", "skepticism", "idealism", "materialism",
    "determinism", "free will", "consciousness", "knowledge", "truth",
    "justice", "rights", "democracy", "power", "authority"
]

# Filter articles whose title or first paragraph contains philosophy keywords
def is_philosophy_article(article):
    text = (article.get("title", "") + " " + article.get("text", "")[:500]).lower()
    return any(kw in text for kw in PHILOSOPHY_CATEGORIES)
```

**Cleaning Pipeline:**
1. Remove wiki markup (references, citations, infoboxes, navigation templates)
2. Remove section headers that are just "See also", "References", "External links"
3. Extract clean prose paragraphs
4. Structure into concept-ready format:
   - Title → concept name
   - First paragraph → summary
   - Key sections → key principles
   - Cross-references → related concepts

**Output Format (for KnowledgeStore):**
```json
{
  "source": "hf_wikipedia",
  "article_title": "Utilitarianism",
  "summary": "...",
  "full_text": "...",
  "categories": ["ethics", "normative_ethics"],
  "related_articles": ["Consequentialism", "John Stuart Mill", "Jeremy Bentham"],
  "quality_score": 0.9
}
```

**Balancing:**
- This layer forms ~30% of training data
- Prioritize high-quality articles (longer, well-referenced)
- Deduplicate overlapping articles

---

### 2.3 Reasoning Layer — Books & Essays

**Datasets:**
- `roneneldan/TinyStories` — For basic reasoning structure patterns
- `HuggingFaceH4/no_robots` — For complex reasoning and argumentation
- `gutenberg` (if available on HF) — For classical philosophical reasoning

**Why:** These datasets contain structured reasoning, argumentation, and logical flows — exactly what the model needs to learn *how* to think.

**Collection:**
```python
# For reasoning patterns
ds_stories = load_dataset("roneneldan/TinyStories", split="train", streaming=True)
ds_norobots = load_dataset("HuggingFaceH4/no_robots", split="train", streaming=True)
```

**Cleaning Pipeline:**
1. Filter for reasoning-heavy content (contains "because", "therefore", "however", "although", "if...then")
2. Extract argument structures (premise → conclusion patterns)
3. Remove narrative-only content without reasoning
4. Normalize and chunk into reasoning examples

**Reasoning Pattern Extraction:**
```python
REASONING_INDICATORS = [
    "because", "therefore", "thus", "hence", "consequently",
    "however", "nevertheless", "on the other hand",
    "if", "then", "implies", "follows that",
    "premise", "conclusion", "argument", "reasoning",
    "assumption", "implies", "contradicts", "supports"
]

def score_reasoning_density(text):
    words = text.lower().split()
    indicators = sum(1 for w in words if w in REASONING_INDICATORS)
    return indicators / max(len(words), 1)
```

**Balancing:**
- This layer forms ~20% of training data
- Prioritize high reasoning density content
- Ensure diversity of reasoning styles (deductive, inductive, abductive)

---

### 2.4 MoDoPh Boost Layer — Custom Moral/Ethical Scenarios

**Source:** Custom-generated from moral philosophy texts and ethical dilemma datasets

**Why:** Trains the Moral Compass and Philosophy Layer components directly.

**Generation Strategy:**
```python
# Generate structured reasoning+evaluation pairs
MO_DOPH_EXAMPLE_TEMPLATE = """
Query: {ethical_question}
Reasoning Path A: {path_a}
Reasoning Path B: {path_b}
Moral Evaluation: {evaluation}
Confidence: {confidence}
Assumptions: {assumptions}
Alternative Views: {alternatives}
"""
```

**Content Sources:**
- Trolley problem variants
- Moral philosophy thought experiments
- Ethical dilemma discussions from philosophy texts
- Conflicting philosophical arguments on the same topic

**Balancing:**
- This layer forms ~10% of training data
- High quality, carefully curated
- Designed to train self-doubt and moral evaluation patterns

---

## 3. Data Collection Pipeline

```python
# scripts/collect_data.py
"""
Unified data collection from HuggingFace.
"""

DATASETS = {
    "base": {
        "name": "HuggingFaceTB/smollm-corpus",
        "config": "default",
        "target_size_mb": 500,
        "filters": [min_length(100), max_length(50000), english_only(), low_repetition()],
    },
    "knowledge": {
        "name": "wikimedia/wikipedia",
        "config": "20231201.en",
        "target_size_mb": 200,
        "filters": [philosophy_topics(), min_quality(0.7), deduplicate()],
    },
    "reasoning": {
        "name": "HuggingFaceH4/no_robots",
        "config": "default",
        "target_size_mb": 100,
        "filters": [high_reasoning_density(0.05), min_length(200), english_only()],
    },
    "modoph_boost": {
        "name": "custom",
        "source": "scripts/generate_modoph_data.py",
        "target_size_mb": 50,
    },
}
```

---

## 4. Data Cleaning & Merging

### Cleaning Steps (applied to all layers):
1. Unicode normalization (NFKC)
2. Remove non-printable characters
3. Normalize whitespace (collapse multiple spaces, tabs → single space)
4. Remove URLs and email addresses
5. Remove excessive punctuation (!!!, ???, etc.)
6. Fix common encoding issues
7. Normalize quotes (curly → straight or vice versa, consistently)

### Merging Strategy:
```
Layer          | Weight | Purpose in Training
---------------|--------|---------------------
Base           | 40%    | Language fluency, general patterns
Knowledge      | 30%    | Factual accuracy, concept understanding
Reasoning      | 20%    | Logical thinking, argumentation
MoDoPh Boost   | 10%    | Self-doubt, moral evaluation, meta-reasoning
```

### Final Training Data Format:
```
<|bos|>
<|context|>{retrieved_knowledge_concepts}
<|query|>{user_question}
<|reasoning|>{step_by_step_reasoning}
<|doubt|>{self_critique_and_alternatives}
<|response|>{final_answer}
<|metadata|>confidence={c}|assumptions={a}|risk={r}
<|eos|>
```

---

## 5. Data Quality Gates

| Gate | Criteria | Action |
|---|---|---|
| Length | 100 < chars < 50000 | Reject outside range |
| Language | English confidence > 0.9 | Reject non-English |
| Repetition | < 20% repeated n-grams | Reject or truncate |
| Quality Score | > 0.5 (composite) | Reject low quality |
| Reasoning Density | > 3% reasoning indicators (for reasoning layer) | Downweight low density |
| Philosophy Relevance | Contains philosophy keywords (for knowledge layer) | Reject irrelevant |
| Uniqueness | Not duplicate of existing entry | Reject duplicates |

---

## 6. Tokenizer

**New tokenizer trained on merged dataset:**
- Vocab size: 32,000 (larger to handle diverse sources)
- Type: BPE (ByteLevel)
- Special tokens:
  - `<|pad|>` (0)
  - `<|bos|>` (1)
  - `<|eos|>` (2)
  - `<|context|>` (3)
  - `<|query|>` (4)
  - `<|reasoning|>` (5)
  - `<|doubt|>` (6)
  - `<|response|>` (7)
  - `<|metadata|>` (8)
  - `<|uncertain|>` (9)
  - `<|commit|>` (10)
  - `<|hedge|>` (11)
  - `<|explore|>` (12)
