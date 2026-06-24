# MoDoPh v2 — Training Strategy

---

## 1. Training Philosophy

MoDoPh training is NOT about memorizing data. It is about:
- Learning reasoning structures
- Learning to use external knowledge
- Learning self-evaluation patterns
- Learning appropriate confidence expression

Training happens in phases, each building on the previous.

---

## 2. Phase 1: Base Language Training

**Goal:** Teach the model fluent language understanding and generation.

**Data:** smollm-corpus (filtered, 40% of merged dataset)

**Config:**
```yaml
model:
  vocab_size: 32000
  d_model: 384
  n_heads: 6
  n_layers: 8
  max_seq_len: 512
  dropout: 0.15

training:
  batch_size: 16
  gradient_accumulation: 4
  max_epochs: 20
  learning_rate: 5e-4
  min_lr: 1e-5
  warmup_ratio: 0.05
  weight_decay: 0.1
  grad_clip: 1.0
  label_smoothing: 0.05
  use_amp: true
  early_stopping_patience: 5
  optimizer: AdamW (betas: 0.9, 0.95)
  scheduler: cosine_decay_with_warmup
```

**Objective:** Next-token prediction (standard LM loss)

**Success Criteria:**
- Validation loss < 3.0
- Coherent text generation
- No degenerate repetition

---

## 3. Phase 2: Knowledge-Integrated Training

**Goal:** Teach the model to incorporate retrieved knowledge into responses.

**Data:** Wikipedia filtered (30%) + smollm-corpus (20%)

**Data Format:**
```
<|context|>{retrieved concepts}
<|query|>{question}
<|response|>{knowledge-informed answer}
```

**Config Changes:**
```yaml
training:
  max_epochs: 15
  learning_rate: 2e-4      # Lower — fine-tuning
  warmup_ratio: 0.1
  label_smoothing: 0.1
```

**Objective:** Next-token prediction with knowledge context

**Key Change:** Model learns to attend to `<|context|>` section and use it in generation

**Success Criteria:**
- Responses reference relevant knowledge
- Factual accuracy improves
- Validation loss stable or improving

---

## 4. Phase 3: Reasoning Training

**Goal:** Teach multi-step reasoning patterns.

**Data:** Reasoning layer (20%) + Knowledge layer (15%) + Base (15%)

**Data Format:**
```
<|context|>{retrieved concepts}
<|query|>{question}
<|reasoning|>{step-by-step reasoning}
<|response|>{final answer}
```

**Config Changes:**
```yaml
training:
  max_epochs: 15
  learning_rate: 1e-4      # Even lower
  warmup_ratio: 0.1
```

**Objective:** Next-token prediction with explicit reasoning steps

**Key Change:** Model learns to generate reasoning before response

**Success Criteria:**
- Generated responses include reasoning steps
- Reasoning is logically coherent
- Answers are more accurate than Phase 2

---

## 5. Phase 4: MoDoPh Training

**Goal:** Teach self-doubt, moral evaluation, and metadata generation.

**Data:** MoDoPh Boost (10%) + Reasoning (15%) + Knowledge (15%) + Base (10%)

**Data Format:**
```
<|context|>{retrieved concepts}
<|query|>{question}
<|reasoning|>{step-by-step reasoning}
<|doubt|>{self-critique and alternative paths}
<|response|>{final answer}
<|metadata|>confidence={c}|assumptions={a}|risk={r}
```

**Config Changes:**
```yaml
training:
  max_epochs: 10
  learning_rate: 5e-5      # Very low — careful fine-tuning
  warmup_ratio: 0.15
```

**Objective:** Multi-task learning:
1. Next-token prediction (main loss)
2. Metadata prediction (auxiliary loss on confidence, risk, assumptions)

**Auxiliary Losses:**
```python
# Confidence prediction head
confidence_loss = BCE(predicted_confidence, target_confidence)

# Risk classification head
risk_loss = CrossEntropy(predicted_risk, target_risk)

# Total loss
total_loss = lm_loss + 0.1 * confidence_loss + 0.05 * risk_loss
```

**Success Criteria:**
- Generated metadata is meaningful (not random)
- Confidence correlates with actual accuracy
- Self-doubt identifies real weaknesses
- Moral evaluation flags appropriate risks

---

## 6. Continuous Learning (Post-Training)

### Reactive Learning:
- Happens during interaction
- No model weight updates
- Only knowledge base updates
- Learning queue is populated

### Idle-Time Learning:
- Happens when system is idle
- Knowledge base is updated from HuggingFace sources
- New concepts are filtered and added
- Relationships are mapped
- Index is rebuilt

### Periodic Fine-Tuning (Optional, v2.5+):
- After accumulating enough high-quality interaction data
- Fine-tune model on new reasoning examples
- Focus on areas where model was weak
- Small learning rate, few epochs

---

## 7. Training Orchestration

```python
# scripts/train_pipeline.py
"""
Orchestrates the full training pipeline across all phases.
"""

TRAINING_PHASES = [
    {
        "name": "base_language",
        "data_sources": ["smollm-corpus"],
        "data_weights": {"smollm-corpus": 1.0},
        "epochs": 20,
        "lr": 5e-4,
        "objective": "next_token",
    },
    {
        "name": "knowledge_integration",
        "data_sources": ["wikipedia", "smollm-corpus"],
        "data_weights": {"wikipedia": 0.6, "smollm-corpus": 0.4},
        "epochs": 15,
        "lr": 2e-4,
        "objective": "next_token_with_context",
    },
    {
        "name": "reasoning",
        "data_sources": ["no_robots", "wikipedia", "smollm-corpus"],
        "data_weights": {"no_robots": 0.4, "wikipedia": 0.3, "smollm-corpus": 0.3},
        "epochs": 15,
        "lr": 1e-4,
        "objective": "next_token_with_reasoning",
    },
    {
        "name": "modoph",
        "data_sources": ["modoph_boost", "no_robots", "wikipedia", "smollm-corpus"],
        "data_weights": {"modoph_boost": 0.2, "no_robots": 0.3, "wikipedia": 0.3, "smollm-corpus": 0.2},
        "epochs": 10,
        "lr": 5e-5,
        "objective": "next_token_with_modoph",
        "auxiliary_losses": ["confidence", "risk"],
    },
]
```

---

## 8. Evaluation During Training

After each phase:
1. Generate responses on evaluation prompts
2. Compute metrics (diversity, repetition, philosophical vocabulary)
3. Check confidence calibration (if applicable)
4. Save checkpoint if improved
5. Log results

Evaluation prompts cover:
- Nihilism, Absurdism, Moral Dilemmas, Existentialism
- Stoicism, Epistemology, Contradiction-heavy topics
- Open-ended philosophical questions

---

## 9. Checkpoint Strategy

```
checkpoints/
├── phase1_base/
│   ├── best.pt              # Best by val loss
│   └── final.pt             # End of phase
├── phase2_knowledge/
│   ├── best.pt
│   └── final.pt
├── phase3_reasoning/
│   ├── best.pt
│   └── final.pt
├── phase4_modoph/
│   ├── best.pt
│   └── final.pt
└── modoph_v2.pt             # Symlink to current best
```

Each checkpoint includes:
- Model state dict
- Optimizer state dict
- Training config
- Phase info
- Metrics at save time
