# Changelog

All notable changes to the RP1 project are documented here.

## [1.0] - 2026-05-15

### ✨ Major Additions

#### Statistical Rigor (Section 4.5)
- Added non-parametric bootstrap 95% confidence intervals (5,000 replicates, seed 42)
- Implemented McNemar's exact test for adjacent model-strategy pairs
- Found: **Top three LLM configurations (CIs) overlap entirely on Macro F1** — ranking within top tier not statistically distinguishable, but broader hierarchy (LLMs > FinBERT > VADER) is robust

#### Fairness & Transparency (Section 5.1)
- Explicit disclosure: FinBERT fine-tuned on FPB; LLMs were not — not a clean comparison
- Acknowledged within-top-tier overlap; headline ordering is robust, fine-grained ordering is not

#### Data Contamination Discussion (Section 6.7)
- New ~400-word subsection addressing FPB public availability since 2014
- LLM pretraining corpora almost certainly include FPB
- Contamination plausible for both paradigms
- Listed three mitigating considerations (error patterns, scale ordering, McNemar non-significance)
- Future work: contamination probes or post-cutoff benchmarks

#### Literature Placement (Section 4.1)
- Anchored results to Araci (2019) original FinBERT results (~86% on full FPB)
- Compared to FinBen leaderboard (Xie et al., 2024) — 0.85–0.95 macro F1 range
- Cited Liapis et al. (2025) on fine-tuned encoders matching prompted LLMs

#### CoT Discussion Polish (Section 5.2)
- Softened "actively harmful" to "reduced point-estimate macro F1" (p=0.063)
- Added Sprague et al. (2024) on CoT primarily helping math & symbolic reasoning

### 📚 References Added
- Dietterich, T. G. (1998) — statistical testing foundation
- Magar, I., & Schwartz, R. (2022) — data contamination survey
- Sainz, O., et al. (2023) — NLP evaluation critiques
- Sprague, Z., et al. (2024) — CoT limitations on classification

### 🔧 Technical Updates
- API key removed from `financial_sentiment_cerebras.ipynb`
- All per-sentence predictions archived in `/results/`
- Table of Contents updated to reflect new sections 4.5 and 6.7

### 📊 What Stayed the Same
- Core point estimates in Tables 1, C.1, D.1 preserved verbatim
- New Table 2 supplements (not replaces) existing results
- Section structure and numbering retained for compatibility

---

## Notes for Next Iteration

- [ ] Test on larger, multilingual benchmarks (FiQA, FinBen)
- [ ] Implement automated prompt search per model (hyperparameter sweep)
- [ ] Link sentiment predictions to actual trading returns
- [ ] Extend to long-form documents (10-K filings, earnings calls)
- [ ] Benchmark newer models as they emerge (GPT-4o, Claude 3.5, etc.)
- [ ] Data contamination probe using out-of-distribution sentences
