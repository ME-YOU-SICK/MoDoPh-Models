# MoDoPh v2 — Implementation Plan

---

## Phase 1: Foundation (Week 1-2)

### Goal: Core infrastructure + first training run

**Tasks:**
1. [x] Project structure redesign
2. [x] MoDoPh model definition (small transformer)
3. [x] KnowledgeStore (SQLite + JSON)
4. [x] KnowledgeFilter
5. [x] Data collection scripts (HuggingFace datasets)
6. [x] Tokenizer training (32K vocab)
7. [x] Training pipeline (4 phases)
8. [ ] Run data collection
9. [ ] Train tokenizer
10. [ ] Run Phase 1 training (base language)

**Deliverables:**
- Trained base language model
- Populated knowledge store (initial concepts from Wikipedia)
- Functional data pipeline

**Success Criteria:**
- Model generates coherent text
- Knowledge store has 100+ concepts
- Validation loss < 3.0

---

## Phase 2: MoDoPh Core (Week 3-4)

### Goal: Full MoDoPh reasoning pipeline

**Tasks:**
1. [x] MoralCompass module
2. [x] SelfDoubt module
3. [x] PhilosophyLayer module
4. [x] ResponseMetadata system
5. [x] ReasoningPipeline (orchestrator)
6. [x] Interactive CLI with MoDoPh mode
7. [ ] Run Phase 2-4 training (knowledge, reasoning, MoDoPh)
8. [ ] Test full pipeline end-to-end

**Deliverables:**
- Working MoDoPh reasoning pipeline
- Metadata-attached responses
- Interactive CLI

**Success Criteria:**
- Multi-path reasoning works
- Metadata is meaningful (not random)
- Confidence correlates with coherence

---

## Phase 3: Learning System (Week 5-6)

### Goal: Self-improvement via idle-time learning

**Tasks:**
1. [x] LearningEngine
2. [x] LearningQueue
3. [x] ErrorAnalyzer
4. [x] KnowledgeIngestor (HF -> KnowledgeStore)
5. [ ] Idle scheduler (background process)
6. [ ] Test idle learning cycle
7. [ ] Measure knowledge growth over time

**Deliverables:**
- Reactive learning (queue weaknesses during interaction)
- Idle learning (background knowledge updates)
- Error analysis and categorization

**Success Criteria:**
- Learning queue populates from low-confidence responses
- Idle cycle adds new knowledge
- Knowledge base grows measurably

---

## Phase 4: Refinement (Week 7-8)

### Goal: Polish, evaluate, optimize

**Tasks:**
1. [x] Evaluation suite
2. [ ] Confidence calibration testing
3. [ ] Performance optimization
4. [ ] Memory optimization
5. [ ] Documentation
6. [ ] Example notebooks/demos

**Deliverables:**
- Comprehensive evaluation results
- Optimized system
- Complete documentation

**Success Criteria:**
- Confidence calibration error < 10%
- Response time < 30 seconds
- Knowledge retrieval accuracy > 80%

---

## Phase 5: Auto-Research (Future, v2.5+)

### Goal: Autonomous knowledge expansion

**Tasks:**
- Auto-research loop (generate -> evaluate -> modify -> test -> keep/discard)
- Advanced relationship mapping in knowledge store
- Periodic fine-tuning on accumulated interaction data
- Multi-modal knowledge (if applicable)

---

## Build Order (What to run first)

```bash
# 1. Collect data from HuggingFace
python scripts/collect_data.py --layers all --merge --split

# 2. Train tokenizer
python scripts/train_tokenizer.py

# 3. Train model (all phases)
python src/model/train.py

# 4. Evaluate
python src/evaluate.py

# 5. Interactive generation
python src/generate.py --prompt "What is nihilism?"

# 6. Run idle learning (after interactions)
python src/generate.py --learn
```
