# Project Structure

```
RP1/
├── README.md                          # Main documentation - START HERE
├── QUICKSTART.md                      # How to run the experiment (5 min)
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git safety rules
│
├── code/                              # Executable code
│   └── RP1.ipynb                      # Main evaluation notebook
│
├── docs/                              # Documentation & guides
│   ├── PROJECT_SUMMARY.md             # 1-page overview
│   ├── CHANGELOG.md                   # What changed & improvements
│   ├── INSIGHTS_AND_FUTURE_WORK.md    # Deep analysis + 3-tier roadmap
│   ├── LINKEDIN_POST.md               # 3 draft versions ready to share
│   ├── Presentation_Script.md         # 12-min video walkthrough script
│   └── HD_changes_summary.md          # Report enhancement details
│
├── reports/                           # Academic & presentation materials
│   └── rp1_pp.pptx                    # Presentation slides
│
├── results/                           # All evaluation outputs
│   ├── evaluation_summary.md          # Leaderboard table (quick reference)
│   ├── evaluation_results.csv         # Full metrics (accuracy, F1, MCC)
│   ├── evaluation_results_with_ci.csv # Results with bootstrap CIs (95%)
│   ├── mcnemar_results.csv            # McNemar test p-values
│   ├── predictions_gpt-oss-120b_zero_shot.csv
│   ├── predictions_gpt-oss-120b_few_shot.csv
│   ├── predictions_gpt-oss-120b_cot.csv
│   ├── predictions_qwen_zero_shot.csv
│   ├── predictions_qwen_few_shot.csv
│   ├── predictions_qwen_cot.csv
│   ├── predictions_llama3.1_zero_shot.csv
│   ├── predictions_llama3.1_few_shot.csv
│   ├── predictions_llama3.1_cot.csv
│   ├── chart_macro_f1.png             # Performance comparison chart
│   └── chart_metrics_comparison.png   # Metrics heatmap
│
└── archive/                           # Backups & old submissions
    └── report.docx                    # Backup copy
```

---

## 📁 Folder Descriptions

### **Root Level**
Essential files for understanding and running the project:
- `README.md` — Complete technical documentation + methodology
- `QUICKSTART.md` — Setup & execution guide (5 minutes)
- `requirements.txt` — All Python packages needed
- `.gitignore` — Excludes sensitive files from Git

### **code/**
Executable Jupyter notebooks:
- `RP1.ipynb` — Main experiment (evaluates all 11 model-strategy combinations)

### **docs/**
Comprehensive guides and supplementary materials:
- `PROJECT_SUMMARY.md` — 1-page overview for quick reading
- `CHANGELOG.md` — Version history and enhancements made
- `INSIGHTS_AND_FUTURE_WORK.md` — Deep insights + Tier 1/2/3 research directions
- `LINKEDIN_POST.md` — 3 ready-to-share versions
- `Presentation_Script.md` — Detailed video presentation script (~12 minutes)
- `HD_changes_summary.md` — Report improvements for academic rigor

### **reports/**
Academic outputs and presentations:
- `rp1_pp.pptx` — Presentation slides for video

### **results/**
All evaluation outputs and metrics:
- **Summary files:**
  - `evaluation_summary.md` — Quick leaderboard table
  - `evaluation_results.csv` — Raw metrics
  - `evaluation_results_with_ci.csv` — Metrics + 95% confidence intervals
  - `mcnemar_results.csv` — Statistical significance (p-values)

- **Per-model predictions (11 files):**
  - `predictions_[model]_[strategy].csv` — Per-sentence predictions

- **Visualizations:**
  - `chart_macro_f1.png` — Macro F1 performance comparison
  - `chart_metrics_comparison.png` — Metrics heatmap

### **archive/**
Backups and older versions:
- `report.docx` — Backup of research report

---

## 🎯 Quick Navigation

| Need | File |
|------|------|
| 🚀 **Quick start** | `QUICKSTART.md` |
| 📖 **Full docs** | `README.md` |
| 📊 **See results** | `results/evaluation_summary.md` |
| 📱 **LinkedIn post** | `docs/LINKEDIN_POST.md` |
| 🔬 **Methodology** | `docs/Presentation_Script.md` |
| 💡 **Future work** | `docs/INSIGHTS_AND_FUTURE_WORK.md` |
| 1️⃣ **One page overview** | `docs/PROJECT_SUMMARY.md` |
| 🎨 **Presentation** | `reports/rp1_pp.pptx` |

---

## 📊 Models & Results Overview

**11 model-strategy combinations evaluated:**

| Model | Strategies | Files |
|-------|-----------|-------|
| GPT-OSS 120B | zero-shot, few-shot, CoT | 3 CSV files |
| Qwen 3 235B | zero-shot, few-shot, CoT | 3 CSV files |
| Llama 3.1 8B | zero-shot, few-shot, CoT | 3 CSV files |
| FinBERT | (baseline) | - |
| VADER | (baseline) | - |

**Best performer:** GPT-OSS 120B (zero-shot) → 99% accuracy, 0.992 macro F1

---

## 🔄 Data Flow

```
code/RP1.ipynb
    ↓
    Evaluates all 11 configurations
    ↓
results/
├── evaluation_summary.md       (leaderboard)
├── evaluation_results*.csv     (metrics)
├── mcnemar_results.csv         (statistics)
├── predictions_*.csv           (per-sentence)
└── chart_*.png                 (visualizations)
```

---

## 📝 Documentation Hierarchy

**Start here:**
1. `README.md` — Full overview
2. `docs/PROJECT_SUMMARY.md` — 1-page TL;DR

**Dive deeper:**
3. `docs/Presentation_Script.md` — Methodology walkthrough
4. `results/evaluation_summary.md` — Actual results

**Share with others:**
5. `docs/LINKEDIN_POST.md` — Social media ready

**Plan next steps:**
6. `docs/INSIGHTS_AND_FUTURE_WORK.md` — Future directions

---

## 🚀 Running the Project

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the experiment
jupyter notebook code/RP1.ipynb

# 3. Results appear in results/
```

**Outputs generated:**
- CSV files with predictions from each model
- Metrics and statistical test results
- Charts and visualizations

---

## 📌 Key Files for Publication

**For GitHub:**
- ✅ `README.md` — Primary documentation
- ✅ `code/RP1.ipynb` — Reproducible code
- ✅ `results/` — All outputs
- ✅ `docs/` — Extended analysis

**For Sharing:**
- ✅ `docs/LINKEDIN_POST.md` — Social media
- ✅ `docs/PROJECT_SUMMARY.md` — Quick pitch
- ✅ `reports/rp1_pp.pptx` — Presentation
