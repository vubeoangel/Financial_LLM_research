# Project Summary — One-Page Overview

## What This Is
A research project investigating whether large language models (LLMs) outperform specialized financial sentiment models without fine-tuning.

---

## The Question
**Do LLMs capture financial sentiment more effectively than FinBERT (specialized) or VADER (lexicon-based)?**

---

## The Experiment
- **Dataset:** Financial PhraseBank — 100 test sentences (stratified sample)
- **Models tested:** 
  - VADER (lexicon baseline)
  - FinBERT (specialized fine-tuned model)
  - Llama 3.1 8B (small LLM)
  - Qwen 3 235B (large LLM)
  - GPT-OSS 120B (reasoning-optimized LLM)
  
- **Prompting strategies:** zero-shot, few-shot, chain-of-thought (CoT)
- **Metrics:** accuracy, macro F1, Matthews correlation coefficient (MCC), per-class F1

**Total combinations:** 11 (LLMs × 3 strategies + FinBERT + VADER)

---

## Key Findings

| Ranking | Model | Strategy | Accuracy | Macro F1 |
|---------|-------|----------|----------|----------|
| 🥇 1st | GPT-OSS 120B | zero-shot | **99%** | 0.9916 |
| 🥈 2nd | GPT-OSS 120B | few-shot | **99%** | 0.9872 |
| 🥉 3rd | Qwen 3 235B | few-shot | **98%** | 0.9739 |
| 4th | FinBERT | - | 95% | 0.94 |
| 11th | VADER | - | 57% | 0.51 |

### Three Major Insights

1. **LLMs beat specialized models**
   - 5 of 9 LLM configurations outperform FinBERT with *zero fine-tuning*
   - Specialized models are no longer necessary for competitive performance

2. **Chain-of-Thought is task-dependent**
   - Helps small models (Llama: 91% → 93% with CoT)
   - Hurts large models (GPT-OSS: 99% → 94% with CoT)
   - Why: For short classification tasks, reasoning adds noise, not value

3. **Architecture and training matter more than scale**
   - Qwen (235B parameters) < GPT-OSS (120B parameters)
   - GPT-OSS trained with reinforcement learning for reasoning
   - Scale alone doesn't explain the gap

---

## Statistical Validation

| Method | Finding |
|--------|---------|
| **Bootstrap CIs** (5,000 resamples) | Top 3 models' CIs overlap on macro F1 — within-tier ranking not statistically reliable |
| **McNemar's test** (exact, α=0.05) | Broader hierarchy (LLMs > FinBERT > VADER) is robust; gap to VADER is highly significant (p<0.001) |
| **Test set size** | 100 sentences; CIs account for this; results remain robust |

---

## Error Patterns (Why Models Fail)

| Pattern | Example | Issue |
|---------|---------|-------|
| Neutral → Positive | "Profit totalled 12.1M euros" | No directional comparison = neutral, but number looks positive |
| Neutral → Negative | "Terms were not disclosed" | Models interpret "not disclosed" as evasive |
| Positive → Neutral | "Sales up from 750M euros" | Weak signal; smaller models need anchoring |

**Root cause:** Missing implicit financial domain knowledge, not lack of capacity.

---

## Data Contamination Caveat ⚠️

Financial PhraseBank has been public since 2014; on Hugging Face since ~2020.
- Both FinBERT fine-tuning and LLM pretraining likely included FPB
- Reported LLM accuracies may overstate true zero-shot generalization
- But: qualitative hierarchy (LLMs > FinBERT > VADER) is robust regardless
- Future: need post-2024 benchmarks or contamination probes

---

## Practical Implications

### For ML practitioners:
1. ✅ Drop FinBERT for financial sentiment — zero-shot LLMs are faster and cheaper
2. ✅ Prompt design > model selection — invest time in prompt tuning, not architecture search
3. ⚠️ Test your prompting strategies — CoT is not a universal win

### For researchers:
1. Smaller models still have computational value (CoT helps where it matters)
2. Short text classification doesn't fit the CoT narrative
3. Statistical testing reveals what raw numbers hide (overlapping top-tier CIs)

---

## Project Artifacts

| File | Purpose |
|------|---------|
| `README.md` | Full technical documentation |
| `RP1.ipynb` | Executable notebook — run this to reproduce all results |
| `RP1_Research_Report.docx` | ~9,500-word academic report with full methodology |
| `Presentation_Script.md` | 12-minute video presentation walkthrough |
| `results/*.csv` | Per-sentence predictions for all 11 configurations |
| `results/evaluation_summary.md` | Leaderboard table |

---

## How to Use This

1. **Just want the results?** → Read this page + `README.md`
2. **Want to reproduce?** → Follow `QUICKSTART.md` and run `RP1.ipynb`
3. **Writing a paper/post?** → Check `LINKEDIN_POST.md` for angles and framing
4. **Deep dive?** → Read `RP1_Research_Report.docx`

---

## Context

This was a **classroom research project** driven by curiosity: "Do the textbook answers (specialized models, Chain-of-Thought) actually hold up?" 

Turns out they don't — at least not in 2026, not for financial sentiment classification.

---

**TL;DR:** GPT-OSS LLM (120B, zero-shot) beats FinBERT without training. Chain-of-Thought hurts it. Bigger models don't always win. Test your assumptions. 📊
