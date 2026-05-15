# Do LLMs Capture Financial Sentiment More Effectively Than Specialised Models?

A research project investigating whether large language models (LLMs) can outperform specialized financial sentiment models without fine-tuning.

**Repository:** [GitHub](https://github.com/)  
**Author:** Ngoc Vu Nguyen  
**Date:** May 2026

---

## 📋 Overview

This project evaluates 11 different model-strategy combinations on financial sentiment classification, comparing:

- **Lexicon-based baseline:** VADER
- **Specialized fine-tuned model:** FinBERT (110M parameters)
- **Large language models:** 
  - Llama 3.1 8B
  - Qwen 3 235B  
  - GPT-OSS 120B

Each LLM is evaluated using three prompting strategies: **zero-shot**, **few-shot**, and **chain-of-thought (CoT)**.

---

## 🎯 Key Findings

| Finding | Details |
|---------|---------|
| **Best performer** | GPT-OSS 120B (zero-shot) — 99% accuracy, 0.992 macro F1 |
| **LLMs vs FinBERT** | 5 of 9 LLM configurations outperform FinBERT with **zero fine-tuning** |
| **LLMs vs VADER** | ~40 percentage point gap; gap is statistically robust (p < 0.001) |
| **CoT findings** | Chain-of-Thought hurts high-capacity models on short classification tasks; helps smaller models (Llama 3.1) |
| **Key insight** | **Prompt design is more critical than model architecture**. Scale alone ≠ better performance. |

### Full Results

| Model | Strategy | Accuracy | Macro F1 | MCC |
|-------|----------|----------|----------|-----|
| GPT-OSS 120B | zero-shot | 99% | 0.9916 | 0.9838 |
| GPT-OSS 120B | few-shot | 99% | 0.9872 | 0.9838 |
| Qwen 3 235B | few-shot | 98% | 0.9739 | 0.9671 |
| Qwen 3 235B | CoT | 94% | 0.945 | 0.9028 |
| GPT-OSS 120B | CoT | 94% | 0.941 | 0.9079 |
| FinBERT | - | 95% | 0.94 | 0.9204 |
| Llama 3.1 8B | CoT | 93% | 0.937 | 0.8901 |
| Llama 3.1 8B | zero-shot | 91% | 0.9128 | 0.8535 |
| Qwen 3 235B | zero-shot | 89% | 0.8947 | 0.8202 |
| Llama 3.1 8B | few-shot | 87% | 0.8603 | 0.7917 |
| VADER | - | 57% | 0.5136 | 0.2989 |

---

## 📊 Methodology

### Dataset
- **Financial PhraseBank** (Malo et al., 2014) — 4,840 financial news sentences
- **Subset used:** sentences_allagree (100% inter-annotator agreement) — 2,264 sentences
- **Test sample:** 100 sentences (stratified, seed=42)
- **Class distribution:** 59 neutral, 24 positive, 17 negative

### Experimental Design
- **Type:** Quantitative, cross-sectional, factorial
- **All models evaluated on the same 100-sentence test set** (no sampling confound)
- **Three prompting strategies tested** only on LLMs
- **Evaluation metrics:** Accuracy, macro F1, weighted F1, Matthews correlation coefficient (MCC), per-class F1

### Statistical Rigor
- **95% confidence intervals** computed via non-parametric bootstrap (5,000 replicates, seed 42)
- **McNemar's exact test** applied to adjacent model pairs (α=0.05)
- **Key finding:** CIs of top three configurations (GPT-OSS zero-shot, GPT-OSS few-shot, Qwen few-shot) **overlap entirely on macro F1** — within-tier ordering is not statistically distinguishable, but broader hierarchy (LLMs > FinBERT > VADER) is robust.

---

## 🔍 Error Analysis

### Recurring Misclassification Patterns

1. **Neutral → Positive**  
   *Example:* "Profit after taxes totalled 12.1 million euros"  
   *Issue:* Number appears positive but lacks directional comparison

2. **Neutral → Negative**  
   *Example:* "Terms were not disclosed"  
   *Issue:* Models interpret 'not disclosed' as evasive/negative

3. **Positive → Neutral** (especially Llama)  
   *Example:* "Net sales up from EUR 750 million"  
   *Issue:* Weak positive signals; smaller models need more anchoring from examples

### Root Cause
These errors aren't capacity problems — they reflect **missing implicit financial context**. Models need domain-specific conventions, not just word-level understanding.

---

## 🚀 Running the Code

### Prerequisites
```bash
pip install -r requirements.txt
```

### Models & APIs
The project uses three inference APIs:
- **Cerebras Cloud** — Llama 3.1 8B, Qwen 3 235B
- **Ollama Cloud** — GPT-OSS 120B
- **Hugging Face** — FinBERT, VADER

Set environment variables:
```bash
export CEREBRAS_API_KEY="your_key_here"
export OLLAMA_API_KEY="your_key_here"
```

### Run Evaluation
```bash
jupyter notebook RP1.ipynb
```

All outputs (per-model predictions, metrics, CIs, test statistics) are saved to `/results/`.

---

## 📁 Project Structure

```
RP1/
├── RP1.ipynb                          # Main evaluation notebook
├── financial_sentiment_cerebras.ipynb  # Cerebras API wrapper (archived)
├── build_notebook.py                   # Notebook build utilities
│
├── results/                            # All evaluation outputs
│   ├── evaluation_summary.md           # Results table
│   ├── gpt-oss-120b_zero-shot.csv     # Per-sentence predictions
│   ├── qwen-3-235b_few-shot.csv       # (and others...)
│   └── ...
│
├── README.md                           # This file
├── Presentation_Script.md              # Video presentation script
├── HD_changes_summary.md               # Report enhancement log
│
├── RP1_Research_Report.docx            # Full academic report
├── Presentation (slides).pptx          # Slides for video
└── Ngoc_Kazuma_Assignment1_Report.docx # Assignment report
```

---

## 🎬 Presentation & Report

- **Video presentation script:** [Presentation_Script.md](Presentation_Script.md) — 12-minute walkthrough of methodology, results, and implications
- **Full research report:** RP1_Research_Report.docx — comprehensive write-up with statistical analysis, literature review, and caveats
- **Key enhancements (HD-level):**
  - Non-parametric bootstrap confidence intervals + McNemar's test
  - Data contamination discussion (FPB public since 2014)
  - Fairness disclosure (FinBERT fine-tuned on FPB; LLMs were not)
  - Literature placement (anchored to Araci 2019, FinBen leaderboard, Liapis et al. 2025)

---

## 💡 Implications

### For practitioners:
1. **You don't need specialized models anymore** — zero-shot LLMs beat FinBERT without training
2. **Prompt engineering matters** — the right prompt can lift accuracy 5-12pp or drop it by the same margin
3. **Size ≠ capability** — Qwen (235B) < GPT-OSS (120B) on this task; architecture and training objective dominate scale

### For research:
1. **Smaller models still benefit from reasoning** (CoT helps Llama 3.1)
2. **Classification on short texts doesn't reward CoT** on high-capacity models — counter to the mainstream CoT narrative
3. **Statistical significance vs. practical significance** — LLM rankings overlap in CI but broader hierarchy is stable

---

## ⚠️ Important Caveats

### Data Contamination
Financial PhraseBank has been public since 2014 and on Hugging Face since ~2020. Both FinBERT and LLM pretraining corpora likely contain FPB sentences. This means:
- Reported LLM accuracies may overstate zero-shot generalization
- The qualitative hierarchy (LLMs > FinBERT > VADER) is robust regardless
- Future work should use post-2024 benchmarks or contamination probes

### Sample Size
- Test set: 100 sentences — appropriate for a classroom research project but small relative to full FPB (2,264)
- Confidence intervals account for this; top-tier differences overlap
- Broader ordering is statistically robust; fine-grained ranking is not

---

## 📚 References

- Araci, D. (2019). FinBERT: Financial sentiment analysis with pre-trained language models. *arXiv:1908.10063*.
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation*, 10(7), 1895–1923.
- Loughran, T., & McDonald, B. (2011). When is a liability not a liability? *Journal of Finance*, 66(1), 35–65.
- Malo, P., Sinha, A., Korhonen, P., Wallenius, J., & Takala, P. (2014). Good debt or bad debt: Detecting semantic orientations in economic texts. *Journal of the American Society for Information Science and Technology*, 65(4), 782–796.
- Magar, I., & Schwartz, R. (2022). Data contamination: From memorization to exploitation. *Findings of ACL 2022*.
- Sainz, O., Campos, J. A., García-Ferrero, I., Etxaniz, J., de Lacalle, O. L., & Agirre, E. (2023). NLP evaluation in trouble: On the need to test language understanding. *Findings of EMNLP 2023*.
- Sprague, Z., Yin, F., Rodriguez, J. D., et al. (2024). To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning. *arXiv:2409.12183*.
- Wei, J., Wang, X., Schuurmans, D., et al. (2022). Emergent abilities of large language models. *arXiv:2206.07682*.

---

## 📧 Questions?

This project was built out of curiosity — comparing what academic "best practices" (specialized models) actually deliver against the flexibility of general-purpose LLMs. Feel free to reach out!

**Contact:** [your email]  
**LinkedIn:** [your profile]

---

*"Specialized models were once essential. That's no longer true. The new critical decisions are which model to deploy, and how to prompt it."*
