# Deeper Insights & Future Work

## 🎯 Non-Obvious Insights

### 1. Prompt Engineering is Now the Critical Bottleneck
**Not** model selection. Not architecture. Not even fine-tuning.

For LLMs on financial sentiment:
- Right prompt: 99% (GPT-OSS zero-shot)
- Wrong prompt: 94% (GPT-OSS CoT)
- **5-point swing from prompt choice alone**

This inverts the historical ML hierarchy. We used to optimize:
1. Architecture → Dataset → Fine-tuning → Hyperparameters
2. Now it's: **Prompt** >> Architecture >> Fine-tuning

### 2. Scale is Necessary, Not Sufficient
Qwen (235B) has ~2× the parameters of GPT-OSS (120B), yet loses:
- Accuracy: 98% vs 99%
- Macro F1: 0.9739 vs 0.9916

**Why?** Architecture (inference optimization) and training objective (RL for reasoning) beat raw scale.

This is a reminder that parameter count is marketing, not capability.

### 3. Chain-of-Thought is Locally Optimal, Globally Wrong
The Wei et al. (2022) "emergent abilities" narrative predicted CoT helps whenever reasoning is involved. But:
- **Llama 3.1 8B:** 91% → 93% (CoT helps) ✅
- **GPT-OSS 120B:** 99% → 94% (CoT hurts) ❌

The boundary isn't "reasoning tasks" vs "non-reasoning" — it's **complexity of the reasoning path**:
- Llama: needs scaffolding to reason at all → CoT helps
- GPT-OSS: reasoning is implicit in high-capacity attention → explicit steps create interference

**For short text classification:** The right answer lives in surface patterns. Chain-of-thought forces the model to *explain* something that isn't there to explain.

### 4. Within-Tier Overlap Hides Meaningful Gaps
Bootstrap CIs showed:
- Top 3 models (CIs overlap entirely) — no significant difference
- But: each dominates the next tier by 3-4 absolute percentage points
- **Signal:** The "best model" at 99% vs 98% is sampling noise
- **Signal:** The "model category" (LLM vs traditional) is signal

This is why statistical testing matters. Raw leaderboards lie.

### 5. Domain Knowledge ≠ Task-Specific Fine-Tuning
VADER (domain lexicon, zero learning) fails *not* because it lacks capacity, but because it lacks **financial conventions**:
- "Net loss widened" → VADER reads as neutral (no "loss" token in its lexicon)
- Actual label: negative

FinBERT solves this by fine-tuning on FPB, absorbing financial language patterns.

LLMs solve this by having seen vast pretraining corpora (likely including financial documents) + enough capacity to infer conventions from context.

**Implication:** You don't need task-specific data to capture domain knowledge if your base model has seen enough of the domain during pretraining.

---

## 🚀 Future Work

### Tier 1: Quick Wins
- [ ] **Prompt engineering sweep**
  - Grid search over system prompts, few-shot examples, output formats
  - Likely 2-3pp improvement over "best of 3" strategies
  
- [ ] **Newer models**
  - GPT-4o, Claude 3.5, Llama 3.2, Qwen 3.3
  - Probably pushes the leaderboard even higher
  
- [ ] **Model combination (ensemble)**
  - Voting or stacking across top 3
  - Should approach ceiling given overlap in CIs

### Tier 2: Real Extensions
- [ ] **Larger test set**
  - Use full FPB (2,264 sentences) for more stable estimates
  - CIs will tighten; within-tier differences may emerge
  
- [ ] **Multilingual**
  - FiQA (Malay + English), FinBen (12 languages)
  - Does the hierarchy hold across languages?
  
- [ ] **Long-form financial text**
  - 10-K filings, earnings call transcripts
  - Different error patterns likely; CoT may help more
  
- [ ] **Link to actual returns**
  - Sentiment → trading signals → backtested returns
  - Does 1pp accuracy improvement = measurable edge?

### Tier 3: Scientific Contributions
- [ ] **Data contamination probe**
  - Generate synthetic financial sentences not in public corpora
  - Compare LLM accuracy on synthetic vs FPB
  - Quantify contamination impact on reported numbers
  
- [ ] **Automated prompt optimization**
  - Bayesian optimization over prompt space
  - Per-model prompt search (Qwen's best prompt ≠ GPT-OSS's best)
  
- [ ] **Error taxonomy + mitigation**
  - Deep error analysis: not just "what fails," but "can we predict failure?"
  - Design prompts to avoid failure modes (e.g., "When comparing profit figures, reference a baseline" to avoid the 12.1M euros pattern)
  
- [ ] **Statistical power analysis**
  - Sample size needed to detect 1pp, 2pp, 5pp differences with 80% power
  - Guides future study design
  
- [ ] **Cost vs. performance tradeoff**
  - Model size vs. API cost vs. latency vs. accuracy
  - Build a decision tree: "If you need 95% accuracy with <100ms latency and $X budget, use model Y"

---

## 📊 Research Questions Worth Answering

1. **Does the LLM advantage persist on out-of-distribution financial text?**
   - Use post-2024 earnings calls or new fintech announcements
   - If LLM accuracy collapses while FinBERT holds, contamination was hiding the story

2. **Can we trade model scale for prompt complexity?**
   - Can a smaller LLM (7B) match a large one (120B) with a better prompt?
   - If so, what's the cost frontier?

3. **Is few-shot learning all prompt engineering?**
   - Few-shot as "implicit prompt engineering"
   - Would few-shot help VADER? (spoiler: probably not, lacking capacity)
   - Does it help FinBERT? (unlikely, already fine-tuned)

4. **What's the minimal viable prompt?**
   - How much can we strip from the zero-shot prompt and still hit 99%?
   - One word? One phrase?
   - Matters for latency and cost

---

## 🔬 Methodological Extensions

### Robustness Checks
- [ ] Different random seeds (current: seed=42 only)
- [ ] Different test/train splits (current: 80/20 only)
- [ ] Different test set sizes (current: 100 only) → power curve
- [ ] Cross-validation on full FPB (not just test set)

### Fairness & Bias
- [ ] Do all models have the same per-class error rates?
  - Currently: VADER fails on negatives, Llama struggles with minorities
  - Does this create disparities on some industries or time periods?
  
- [ ] Subgroup performance: neutrals vs. positives vs. negatives
  - Already computed; deeper analysis worth doing
  
- [ ] Does few-shot balancing improve minority class F1?
  - Current few-shot: 5 balanced examples
  - What if we use 10 or 20?

### Interpretability
- [ ] Attention visualization (Llama, Qwen vs. FinBERT)
  - Which tokens drive predictions for each model?
  - Do LLMs attend to different signals than FinBERT?
  
- [ ] LIME or SHAP on misclassifications
  - Explain the 17 errors from GPT-OSS (1% miss rate)
  - Are they noise or systematic?
  
- [ ] Prompt sensitivity analysis
  - Vary instructions slightly; measure accuracy degradation
  - Which words/phrases are load-bearing?

---

## 📈 Potential Directions for Practitioners

### For Finance Teams
- **Sentiment as a feature**, not a product
  - Combine with price momentum, volatility, earnings surprises
  - Does LLM sentiment add alpha over traditional factors?
  
- **Real-time inference**
  - Deploy GPT-OSS or newer model on earnings calls / press releases
  - Build alert system: if sentiment flips, notify traders
  
- **Multi-hop reasoning**
  - "Sentiment of the company's guidance vs. the analyst sentiment"
  - Longer context → CoT might help again
  
- **Multilingual sentiment**
  - Financial news in 10+ languages
  - Single model, one prompt → coverage

### For Model Builders
- **Efficient fine-tuning**
  - LoRA or prompt tuning of base LLMs for domain data
  - Can we beat FinBERT with less training?
  
- **Domain-specific pretraining**
  - Continue-pretrain GPT-OSS on 1M financial documents
  - Likely pushes accuracy further
  
- **Retrieval augmentation (RAG)**
  - Augment prompts with relevant financial facts
  - "The company's P/E is X and revenue is Y. Classify: 'High net income was reported.'"

---

## 🎓 Academic Implications

### For NLP/ML Community
1. **CoT isn't universal** — validate on your task before assuming it helps
2. **Leaderboards with overlapping CIs are misleading** — within-tier ranking is unstable
3. **Data contamination risk is real** — post-2024 benchmarks needed
4. **Prompting is now a research field** — not just engineering

### For Finance/Economics
1. **Specialized models are becoming obsolete** — if you're building a finance model today, ask: "Could a zero-shot LLM beat it?"
2. **The boundary of "domain expertise" is shifting** — machine learning used to require domain data; now it requires domain prompts
3. **Speed to market matters** — zero-shot > fine-tuned because no training pipeline

---

## 📝 Paper Ideas

If this were extended into academic work:

1. **"Chain-of-Thought is Task-Dependent: When Reasoning Hurts"**
   - Meta-analysis of when CoT helps vs. hurts
   - Develop a taxonomy of task properties predicting CoT utility
   
2. **"Prompting as a Replacement for Fine-Tuning"**
   - Benchmark: can prompt engineering close the gap FinBERT-to-LLM?
   - Cost/latency comparison
   
3. **"Data Contamination in Financial LLMs"**
   - Quantify pretraining contamination
   - Design synthetic benchmarks to measure true zero-shot capability
   
4. **"The Architecture Hypothesis"**
   - Why does Qwen (235B) < GPT-OSS (120B)?
   - Controlled experiments isolating: parameter count, architecture, training objective, inference optimization

---

**The Bigger Picture**

This was a small project, but it highlights a shift:
- Specialized models → commodity
- Fine-tuning → becoming optional
- Prompting → the new frontier

The next decade of ML in finance won't be about "building better models" (the LLMs are already good). It'll be about "prompting them effectively" and "integrating them into workflows."

If you're doing finance ML, this is worth thinking about sooner rather than later. 📊
