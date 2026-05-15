# HD-Push Summary: RP1_Research_Report_HD.docx

This file lists every change made to convert `RP1_Research_Report_Enhanced.docx`
(the cross-checked, number-corrected version) into `RP1_Research_Report_HD.docx`,
which adds the methodological depth a High-Distinction grade typically requires.

## New deliverables
- `RP1_Research_Report_HD.docx` — the report with all changes below.
- `financial_sentiment_cerebras_HD.ipynb` — the notebook with the hard-coded
  Cerebras API key removed (replaced with `'PASTE_YOUR_KEY_HERE'`). **Rotate the
  leaked key on cloud.cerebras.ai before submission.**

## Preserved from earlier round (already in the Enhanced version)
1. Section 3.2 sample composition corrected to 51 neutral / 32 positive /
   17 negative (matches notebook output).
2. Section 6.1 sample-size math corrected (17 negatives, ~6pp per
   misclassification; new 0.4pp gap example).
3. MCC interval typography fixed to "−1 to +1".
4. Section 5.3 Pattern 1 list updated to include GPT-OSS 120B CoT.
5. Section 5.3 Pattern 2 wording fixed (only "Terms were not disclosed" appears
   under both few-shot and CoT; "A 2001 agreement expired" only under CoT).
6. Section 3.5 phrasing of `zero_division=0` clarified.

## NEW in the HD round

### 1. Statistical rigour — Section 4.5 (NEW subsection + new Table 2)
Added a full subsection reporting:
- Non-parametric bootstrap 95% confidence intervals (5,000 replicates, seed 42)
  for accuracy, macro F1 and MCC across all 11 configurations. Computed from
  the per-sentence prediction CSVs in `results/`. FinBERT predictions were not
  archived per-sentence, so its accuracy CI is reported as a Wilson score and
  its F1/MCC CIs are explicitly omitted.
- McNemar's exact test (cited as Dietterich, 1998) for ten pairs of
  configurations, including the four that the headline narrative depends on.

Key statistical facts added:
- The CIs of GPT-OSS 120B zero-shot, GPT-OSS 120B few-shot, and Qwen 3 235B
  few-shot overlap entirely on macro F1; the "best LLM" ordering within the
  top tier is not statistically reliable (p = 1.000 for GPT-OSS zero vs few).
- GPT-OSS 120B zero-shot vs CoT: p = 0.063 (marginal).
- Qwen 3 235B few-shot vs CoT: p = 0.289 (not significant).
- GPT-OSS 120B zero-shot dominates VADER (p < 0.001) and Llama 3.1 8B
  zero-shot (p = 0.008); Qwen 3 235B few-shot dominates Llama 3.1 8B
  few-shot (p = 0.007). Qwen few-shot also significantly beats Qwen
  zero-shot (p = 0.022). The headline tier ordering is therefore robust;
  the within-top-tier ordering is not.

This addresses the brief's "investigate, analyse and synthesise complex
information" criterion at HD level.

### 2. Fairness disclosure — Section 5.1 (added paragraph)
A new paragraph explicitly acknowledges:
- FinBERT was fine-tuned on FPB; the LLMs were not, so the comparison is
  not strictly between "trained on FPB" and "never seen FPB".
- The within-top-tier differences are not statistically distinguishable.

### 3. Data contamination — Section 6.7 (NEW subsection)
A new ~400-word subsection explicitly addresses the most consequential
critique a supervisor familiar with NLP can raise:
- FPB has been public since 2014 and on Hugging Face since ~2020.
- FinBERT may have seen test sentences during fine-tuning (no held-out
  documentation in the original release).
- LLM pretraining corpora almost certainly include FPB.
- Contamination is therefore plausible for *both* paradigms.
- Three mitigating considerations are listed (error patterns, scale ordering,
  McNemar non-significance).
- Future work needed: contamination probe or post-cutoff benchmark.

Cites:
- Magar & Schwartz (2022) — added to References.
- Sainz et al. (2023) — added to References.

### 4. Literature placement — Section 4.1 (added paragraph)
A new paragraph compares the report's point estimates to:
- Araci (2019) original FinBERT result (~86% on full FPB).
- FinBen leaderboard (Xie et al., 2024) macro-F1 range for fine-tuned and
  GPT-4-class models (0.85–0.95).
- Liapis et al. (2025) on fine-tuned encoders matching prompted LLMs.

This addresses the brief's "use core body of specialised, in-depth knowledge"
criterion by anchoring the results in prior published numbers.

### 5. CoT discussion polish — Section 5.2
- Original "actively harmful" phrasing softened to "reduced point-estimate
  macro F1" (factually accurate given p = 0.063).
- Sprague et al. (2024) "To CoT or not to CoT" added as supporting citation
  for the broader finding that CoT advantage is concentrated in mathematical
  and symbolic reasoning. Added to References.

### 6. References (4 new APA-7 entries, alphabetised)
- Dietterich, T. G. (1998). Approximate statistical tests for comparing
  supervised classification learning algorithms. *Neural Computation*.
- Magar, I., & Schwartz, R. (2022). Data contamination: From memorization
  to exploitation. *ACL 2022*.
- Sainz, O., Campos, J. A., García-Ferrero, I., Etxaniz, J., de Lacalle,
  O. L., & Agirre, E. (2023). NLP evaluation in trouble … *EMNLP Findings*.
- Sprague, Z., Yin, F., Rodriguez, J. D., et al. (2024). To CoT or not to
  CoT? Chain-of-thought helps mainly on math and symbolic reasoning.
  arXiv:2409.12183.

### 7. Table of Contents
Updated to include 4.5 and 6.7.

### 8. Notebook hygiene
- API key (`csk-...`) removed from `financial_sentiment_cerebras_HD.ipynb`
  cell 3 and any output cells that echoed it. Replace with your own value
  via the `CEREBRAS_API_KEY` environment variable, and rotate the leaked
  key.

## What was deliberately NOT changed
- Cover-page placeholders (`[Your Full Name]`, `[Student ID]`, etc.) — you
  must fill these in yourself.
- Existing Tables 1, C.1, D.1 — point estimates kept verbatim; the new
  Table 2 supplements rather than replaces them.
- Manual TOC — kept text-based for portability across Word/Google Docs.
- Type II structure / section numbering — preserved.

## Pre-submission checklist
1. Open `RP1_Research_Report_HD.docx` in Word.
2. Fill in cover-page placeholders.
3. Verify both chart images render (Figures 1 and 2).
4. Verify Tables 1, 2, C.1, D.1 render.
5. Body word count is ~9,500 (±300) — within Type II range (8,000–10,000).
6. Submit to Canvas Assignment folder AND email supervisor (brief is
   explicit: missing either = no marks).
7. Submit Peer Assessment form.
8. Confirm Assignment 2 (presentation) is on track for 10 May.
9. Rotate the leaked Cerebras API key.
