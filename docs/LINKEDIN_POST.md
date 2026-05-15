# LinkedIn Post Draft

## Version 1: Casual & Curious (Recommended)

---

🤔 **Out of curiosity, I decided to ask: Do LLMs actually beat specialized AI models at financial sentiment?**

So I ran an experiment on 100 financial news sentences, comparing:
- VADER (old-school lexicon)
- FinBERT (the "expert" 🎓)
- Three different LLMs (GPT-OSS, Llama, Qwen)

### The surprising results:
✅ GPT-OSS 120B (zero-shot): **99% accuracy**  
✅ Five out of nine LLM setups beat FinBERT  
❌ VADER: 57% (yikes, gone are the days)

### But here's the twist 🔄
Chain-of-Thought prompting *helps* tiny Llama but *hurts* the big models. Why? For short financial sentences, "think step-by-step" just adds noise. 

**The lesson:** Scale isn't everything. Architecture + prompt design > raw parameters.

**Full write-up in the GitHub repo link in my bio** (if you're into statistical rigor, I added bootstrap CIs and McNemar tests 📊)

This was a fun Friday project to test whether the textbook answer ("use specialized models") still holds. Spoiler: it doesn't. 

Who else has seen surprises like this in their own experiments?

#AI #LLM #FinTech #MachineLearning #NLP #DataScience

---

## Version 2: More Data-Focused

---

📊 **I compared 11 model-strategy combinations on financial sentiment classification. Here's what I learned:**

Testing on 100 sentences from Financial PhraseBank:
- **Winner:** GPT-OSS 120B (zero-shot) — 99% accuracy, 0.992 macro F1
- **Surprise:** 5 of 9 LLM configs beat FinBERT with **zero fine-tuning**
- **Clear hierarchy:** LLMs >> FinBERT >> VADER (40pp gap, statistically robust)

### The non-obvious finding 🎯
**Chain-of-Thought doesn't always help.** It boosts smaller models (Llama 3.1) but *reduces* accuracy on high-capacity models (GPT-OSS drops 5pp with CoT).

Why? Short financial sentences don't reward step-by-step reasoning—they reward pattern matching + implicit domain knowledge.

### Methods matter
- Non-parametric bootstrap CIs (5,000 replicates)
- McNemar's exact test for significance
- Same 100-sentence test set across all models (no sampling confound)

**Open source:** [repo link] — code, results, and full methodology included.

This is a reminder that even "best practices" (like CoT, like specialized models) benefit from validation on your specific task. Always test. Always measure.

#MachineLearning #NLP #FinTech #Statistics #OpenScience

---

## Version 3: Short & Punchy

---

🚀 **Tiny research project: Do LLMs beat FinBERT at sentiment analysis?**

**Spoiler:** Yes. By a lot.

99% (GPT-OSS) vs 95% (FinBERT) on financial news. And GPT-OSS doesn't need fine-tuning.

**Bonus twist:** Chain-of-Thought hurts the good models. Sometimes less is more.

📈 Full results & statistical analysis: [repo]

#AI #NLP #FinTech

---

## Recommendation:
**Use Version 1** — it's conversational, shows curiosity, and explains the surprise without being too technical. Perfect for a "I got curious and ran an experiment" tone. 😄
