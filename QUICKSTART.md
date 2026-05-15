# Quick Start Guide

## 1️⃣ Setup (5 minutes)

### Clone & Install
```bash
git clone <repo-url>
cd RP1
pip install -r requirements.txt
```

### Configure APIs
You'll need API keys for:
- **Cerebras Cloud** (Llama 3.1 8B, Qwen 3 235B)
- **Ollama Cloud** (GPT-OSS 120B)
- **Hugging Face** (FinBERT, VADER)

Create a `.env` file (never commit this):
```bash
# .env
CEREBRAS_API_KEY="csk-..."
OLLAMA_API_KEY="..."
HF_TOKEN="hf_..."
```

The notebook will load these via:
```python
import os
from dotenv import load_dotenv
load_dotenv()
```

---

## 2️⃣ Run the Full Experiment (10-15 minutes)

```bash
jupyter notebook RP1.ipynb
```

This will:
1. Load the Financial PhraseBank test set (100 sentences)
2. Call each model-strategy combination
3. Compute predictions + metrics (accuracy, macro F1, MCC, per-class F1)
4. Save per-sentence predictions to `results/`
5. Compute bootstrap CIs and McNemar test statistics

All outputs go to `/results/` — check `evaluation_summary.md` for the leaderboard.

---

## 3️⃣ Reproduce the Report Findings

### Key outputs you should see:

**Performance leaderboard** (top 3):
```
GPT-OSS 120B (zero-shot)  →  99% accuracy, 0.9916 macro F1
GPT-OSS 120B (few-shot)   →  99% accuracy, 0.9872 macro F1
Qwen 3 235B (few-shot)    →  98% accuracy, 0.9739 macro F1
```

**Statistical test** (McNemar on GPT-OSS zero vs few):
```
p = 1.000  →  NOT significant (CIs overlap)
```

**Chain-of-Thought effect:**
- Llama 3.1: 91% (zero) → 93% (CoT)  ✅ helps
- GPT-OSS: 99% (zero) → 94% (CoT)   ❌ hurts

---

## 4️⃣ Customize & Extend

### Change the test set
```python
# In RP1.ipynb, cell 2:
test_sentences = [
    ("Your custom financial sentence", "neutral"),
    # ...
]
```

### Add a new model
```python
class MyCustomModel:
    def predict(self, text: str) -> str:
        # Return "positive", "negative", or "neutral"
        return "positive"

results.append(evaluate_model("my_model", MyCustomModel(), test_sentences))
```

### Adjust bootstrap settings
```python
# In metrics computation:
bootstrap_samples = 10000  # Default: 5000
ci_confidence = 0.99       # Default: 0.95
```

---

## 5️⃣ View the Results

After running the notebook:

**See the full leaderboard:**
```bash
cat results/evaluation_summary.md
```

**Check per-model predictions:**
```bash
ls results/*.csv
# gpt-oss-120b_zero-shot.csv
# llama3.1-8b_cot.csv
# etc.
```

**Read the statistical summary:**
```bash
cat results/statistical_summary.txt
```

---

## 🐛 Troubleshooting

### "API key not found"
→ Check `.env` is in the repo root and loaded before notebook start

### "Module not found"
→ Run `pip install -r requirements.txt` again

### "Request throttled"
→ Some APIs rate-limit; add a small delay between calls:
```python
import time
time.sleep(1)  # Between API calls
```

### "Different accuracy than expected"
→ Ensure you're using seed=42 for the test split (already set in notebook)

---

## 📊 Expected Runtime

- Setup: ~5 min
- Full experiment: ~10-15 min (depends on API latency)
- Statistical tests: ~2 min
- **Total: ~20-25 minutes**

---

## 💡 Next Steps

1. **Read the full report:** `RP1_Research_Report.docx`
2. **Watch the presentation:** See `Presentation_Script.md` for the video walkthrough
3. **Dive into code:** Start with cell 1-3 for setup, cell 5-10 for model evaluation
4. **Extend the experiment:** Try on your own financial data or different prompts

---

## ❓ Questions?

- **Methodology details?** → See README.md sections on Dataset & Experimental Design
- **Why are results different from the report?** → Check the random seed and API model version
- **Can I use my own dataset?** → Yes! See "Customize" section above

Happy experimenting! 🚀
