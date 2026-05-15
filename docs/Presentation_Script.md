# Presentation Script — RP1 (Video Recording)

**Topic:** Do LLMs Capture Financial Sentiment More Effectively Than Specialised Models?
**Your slides:** 6, 7, 8, 9, 10, 11, 12, 15
**Friend's slides:** 1, 2, 3, 4, 5, 13, 14
**Format:** Video recording (no Q&A) — script integrates report-level depth directly into the spoken content
**Target length for your portion:** ~12 minutes

---

## SLIDE 6 — Methodology (section divider)

*(~20 seconds — short transition)*

> "Thanks [friend's name]. Now that we've covered the background, the research questions, and what the literature tells us, I'll walk you through how we actually designed the experiment.
>
> In this Methodology section I'll cover four things: the dataset, the models we evaluated, the three prompting strategies we tested, and the evaluation metrics. Let's start with the dataset."

---

## SLIDE 7 — Dataset & Experimental Design

*(~1 min 30 sec)*

> "We used the **Financial PhraseBank by Malo et al., 2014** — the standard benchmark for financial sentence-level sentiment. About 4,840 English news sentences drawn from companies on the OMX Helsinki Stock Exchange, labelled positive, negative, or neutral.
>
> To eliminate label noise, we used only the *sentences_allagree* subset — that's 2,264 sentences where **every annotator agreed**. From this subset we did an 80/20 stratified split with a fixed random seed of 42, and drew a 100-sentence test sample from the test partition.
>
> The class distribution preserves the natural imbalance of the parent dataset: **[READ FROM SLIDE: 59 neutral, 24 positive, 17 negative]**.
>
> On the right — the experimental design: **quantitative, cross-sectional, factorial**. The dataset and metrics are held constant; only two things vary — the model and the prompting strategy. This gives us a clean causal layout: any performance difference is attributable to model or prompt, not to test-set variation.
>
> Critically, **every model and every strategy was evaluated on the exact same 100 sentences** — no confound from sampling.
>
> Next, the models."

---

## SLIDE 8 — Models Under Evaluation & Prompting Strategies

*(~1 min 45 sec)*

> "We evaluated five models spanning the three paradigms.
>
> **VADER** — the lexicon baseline. We used the official Python implementation with the default compound-score thresholds of plus and minus 0.05 to map to positive, negative, neutral.
>
> **FinBERT** — the specialised baseline. The ProsusAI checkpoint from HuggingFace, 110 million parameters, fine-tuned on financial news.
>
> The three LLMs were accessed through hosted APIs at **temperature zero** for deterministic inference: **Llama 3.1 8B** and **Qwen 3 235B** via Cerebras Cloud, and **GPT-OSS 120B** via Ollama Cloud.
>
> Three prompting strategies, applied only to the LLMs:
> **Zero-shot** — task definition plus a one-word answer request.
> **Few-shot** — five balanced labelled examples prepended.
> **Chain-of-Thought** — step-by-step reasoning with the final label on the last line.
>
> Parsing was kept deterministic: for zero-shot and few-shot we took the first label token; for chain-of-thought and all GPT-OSS calls we took the label from the last line.
>
> Metrics: **accuracy, macro F1, weighted F1, and Matthews correlation coefficient — which is robust to class imbalance — plus per-class F1**. All computed via scikit-learn with zero_division set to zero.
>
> That sets up a controlled comparison. On to the results."

---

## SLIDE 9 — Results (section divider)

*(~15 seconds — short transition)*

> "I'll cover three things: overall performance, the effect of the prompting strategy, and per-class behaviour with an error analysis."

---

## SLIDE 10 — Full Performance Results

*(~2 min 15 sec — heaviest slide, weave in statistical caveat)*

> "This table shows every model–strategy combination on the same 100-sentence test set, sorted by accuracy.
>
> **GPT-OSS 120B** tops the leaderboard — both zero-shot and few-shot tied at **99% accuracy**, Macro F1 around 0.99, MCC of 0.98. Effectively near-ceiling.
>
> Just below, **Qwen 3 235B with few-shot** at 98%. **FinBERT**, our specialised baseline, at **95%** — strong, but already beaten by multiple LLM configurations that required **zero task-specific training**.
>
> Llama 3.1 8B sits between 87 and 93% depending on prompt, and **VADER comes in at just 57%** — Macro F1 of 0.51, MCC of only 0.30.
>
> Two takeaways:
> First — **five of nine LLM configurations beat FinBERT** with no fine-tuning.
> Second — the gap between LLMs and VADER is around **40 percentage points**, and that gap is large enough to be reliable even given our sample size.
>
> One important statistical caveat: because the test sample is 100 sentences, we computed **bootstrap 95% confidence intervals with 5,000 resamples**, and ran **McNemar's exact test** on adjacent configurations. The CIs of the **top three configurations overlap entirely on Macro F1** — so although GPT-OSS zero-shot has the highest point estimate, we cannot statistically separate it from GPT-OSS few-shot or Qwen few-shot. What *is* robust to sampling uncertainty is the **broader hierarchy** — LLMs above FinBERT, FinBERT far above VADER. That ordering is stable across every metric and every resample.
>
> Now — the table also shows that the **best prompt is different for each model**. That's the next slide."

---

## SLIDE 11 — Effect of Prompting Strategy

*(~1 min 45 sec)*

> "Isolating each LLM and looking at which strategy wins gives an interesting pattern.
>
> **Llama 3.1 8B — Chain-of-Thought wins.** The smallest model genuinely benefits from explicit reasoning. This is consistent with the **Wei et al. 2022 finding** that intermediate reasoning helps smaller models that lack internalised reasoning capacity.
>
> **Qwen 3 235B — few-shot wins.** The model is large enough to generalise from examples, but CoT actually *hurts* it — accuracy drops by **3 percentage points**. The extra reasoning introduces noise.
>
> **GPT-OSS 120B — zero-shot wins.** This is the most striking result. Forcing CoT *drops* accuracy by **5 percentage points**.
>
> Why does CoT hurt the strong models? Two reasons. First, sentence-level financial sentiment is dominated by short declarative sentences whose label is available from a single phrase — extended reasoning invites over-interpretation. Second, this aligns with **Sprague et al. 2024**, who found that Chain-of-Thought primarily helps on math and symbolic tasks, not on short classification.
>
> The key insight: **prompting strategy is not a universal lever**. CoT is widely promoted as a general-purpose improvement, but for short classification on capable models, it can actively degrade performance. **Prompt design must be tuned per model.**"

---

## SLIDE 12 — Per-Class Behaviour & Error Analysis

*(~2 minutes)*

> "Moving beyond aggregates — here's how each model behaves per class.
>
> **GPT-OSS 120B** — near-perfect on positive, negative, and neutral.
>
> **FinBERT** — strong on neutral with F1 of 0.97, weaker on negative at 0.91. This reflects its training distribution, dominated by neutral sentences.
>
> **VADER collapses on negative with F1 of just 0.35.** This is the empirical embodiment of the **Loughran and McDonald 2011 critique** — that general-purpose lexicons miss finance-specific negative indicators. Words like *'net loss widened'*, *'operating profit dropped'*, *'guidance was cut'* simply aren't represented in a general lexicon, so VADER reads them as neutral.
>
> **Llama 3.1 8B** struggles with minority classes even with few-shot — its smaller capacity shows up here.
>
> One more thing worth noting on the model side: **Qwen 3 235B has nearly double the parameters of GPT-OSS 120B, yet GPT-OSS wins overall.** This tells us scale alone is not the explanation. GPT-OSS is a **reasoning-optimised model** trained with reinforcement learning techniques from the o-series family — architecture and training objective matter more than raw parameter count.
>
> On the right — three recurring misclassification patterns we identified across models:
>
> **First — Neutral classified as Positive.** Profit figures stated without directional comparison, like *'Profit after taxes totalled 12.1 million euros'*. The number sounds positive but the gold label is neutral because there's no comparison baseline. Six of nine LLM configurations made this error on at least one sentence.
>
> **Second — Neutral classified as Negative.** Terse factual sentences like *'Terms were not disclosed'* — GPT-OSS reads the tokens 'not disclosed' as evasive and flips to negative.
>
> **Third — Positive classified as Neutral.** Weak positive signals missed by Llama, like *'Net sales up from EUR 750 million'*. The upward direction is there but understated, and five labelled examples aren't enough to anchor the smaller model to the FPB convention.
>
> What these errors share is that they aren't capacity problems — they're about **implicit financial context**. The model needs to know what counts as informative in finance, not just what the words mean."

---

## SLIDE 15 — Conclusion & Future Work

*(~1 min 45 sec — close cleanly for video)*

> "To bring it all together.
>
> **Key findings:**
>
> First — **GPT-OSS 120B zero-shot tops the ranking** at 99% accuracy, Macro F1 of 0.992.
>
> Second — **five of nine LLM configurations outperform FinBERT** with zero fine-tuning.
>
> Third — the hierarchy is clear and robust to sampling uncertainty: **LLMs greater than FinBERT, FinBERT far greater than VADER.**
>
> Fourth — **Chain-of-Thought is task-dependent**. For short classification on capable models, it hurts. CoT should be treated as a tunable hyperparameter, not a default.
>
> And fifth — **prompt engineering, not architecture selection, is now the critical design decision** for financial sentiment.
>
> One important caveat we want to flag: the very high LLM accuracies should be interpreted in light of **test-set contamination risk**. The Financial PhraseBank has been a public benchmark since 2014, so some of the headline performance may reflect memorisation rather than pure zero-shot generalisation. The qualitative hierarchy holds either way, but the magnitude of the gap deserves caution.
>
> **For future work**: extend to larger, multilingual benchmarks like FiQA and FinBen; automate prompt search per model; link sentiment predictions to actual trading returns; extend to long-form documents like 10-K filings; and benchmark newer models as they emerge.
>
> **The bigger picture.** Specialised models like FinBERT were once essential because general models couldn't compete. That's no longer true. LLMs match or beat them with no training required. **The new critical decisions are which model to deploy, and how to prompt it.**
>
> Thank you for watching."

---

## Notes for video recording

**Pacing per slide (your portion ~12 min):**
- Slide 6: 20s · Slide 7: 90s · Slide 8: 105s · Slide 9: 15s
- Slide 10: 135s · Slide 11: 105s · Slide 12: 120s · Slide 15: 105s

**Delivery tips:**
- **Slide 7 — class breakdown:** The slide says "Neutral 59 · Positive 24 · Negative 17" but the report says "51 / 32 / 17". Pick one before recording and make sure the slide matches what you say. Easiest fix: read off the slide.
- **Slide 10:** Don't rush the statistical caveat — the bootstrap CI + McNemar bit is what makes the analysis sound rigorous rather than overclaimed. This is high-value content for marking.
- **Slide 11:** Citing Wei 2022 and Sprague 2024 inline shows you've grounded the result in literature, not just observed it.
- **Slide 12:** The Loughran & McDonald reference for VADER's failure is the strongest single explanatory point in this slide — slow down on it.
- **Slide 15:** The contamination acknowledgment is risk management — markers reward this kind of self-aware caveating. Don't skip it.
- **Sign-off:** "Thank you for watching" is the right register for video. No "happy to take questions."

**Total run-time estimate:** Your 12 min + friend's 5–6 min (slides 1–5, 13, 14) ≈ **17–18 minutes**, comfortably under the 20-minute video cap.
