# Research evidence

Last verified: 2026-12-23

What academic work supports across models, and how far to trust it. Papers were read as arXiv records. Six were read in full text where numbers mattered (RES-03, RES-13, RES-14, RES-20, RES-22, RES-23); the rest rest on their abstracts. "Preprint" means not confirmed as peer reviewed.

**How to use this file.** Most studies tested models older than the ones you use now. Where a provider's current page disagrees with a paper, follow the provider for settings and the paper for what to test.

## Summary

| Topic | What holds up | Confidence |
|---|---|---|
| Long context | Material in the middle is used least; put key content at the start or end | High for older models |
| Few-shot examples | Format and range of labels matter most; order can matter a lot | High for older models |
| "Think step by step" | Helps mainly on math and logic | High |
| Personas | Do not improve factual accuracy | High for facts |
| Prompt sensitivity | Real, but partly caused by rigid scoring | Mixed |
| Self-critique | Weak without outside feedback | High for older models |
| Several agents debating | Often no better than one model with more samples | Low (preprints) |
| Shorter output | Saves money; compressing the *input* can cost more | Low (preprint) |
| LLM judges | Change verdict with wording and order | Medium |
| Automatic prompt optimization | Beats hand-written prompts when you have a metric | High |

## 1. Structure and format

- **Formatting alone can change scores.** In few-shot tests on open models, meaning-preserving format changes moved accuracy by up to 76 points (LLaMA-2-13B). The best format for one model rarely predicts the best for another. [RES-02], T2, High
- **Some of that is a measuring problem.** With 7 models, 6 benchmarks and 12 templates, much of the variation came from log-likelihood scoring and exact matching. It fell sharply when a model judged the meaning. [RES-03], T2, High
- **Reordering hurts more than synonyms** in a medical question set, with older general and medical models. [RES-23], T3 preprint, Low

**In practice:** test two or three formats on your own task, and score meaning before blaming the prompt.
**Limitation:** the 76-point figure is a worst case on an old open model, not an expectation for current ones.

## 2. Few-shot examples

- **Examples teach the format and the label set.** Replacing correct labels with random ones barely hurt classification across 12 models. [RES-07], T2, High
- **Order matters.** Some orders gave near-best results and others near-random ones, and a good order did not transfer between models. [RES-08], T2, High
- **More is not always better.** In evolved math prompts on LLaMA 2, 4 examples worked best with little tuning data. With the full data and self-consistency, 8 and 12 did about as well (79.1 and 78.8, against 76.9 for 4). Prompts tuned on 7B transferred to 70B, but not the reverse. [RES-13], T2, Medium
- **Best example first, and do not simply merge good sets.** The same study kept the strongest example in first place, and combining two strong sets usually lowered results. Some effective examples had flawed reasoning: answer style mattered more than correctness. [RES-13], T2, Medium

**In practice:** use 3 to 5 varied examples with identical formatting, and try a second order.
**Limitation:** findings about wrong labels and flawed reasoning explain *how* examples work. Do not put wrong examples in real prompts.

## 3. Reasoning

- **Chain of thought started here.** Worked examples with intermediate steps improved arithmetic, commonsense and symbolic tasks on large models of 2022. [RES-29], T2 (NeurIPS 2022), Medium
- **It helps mainly on math and logic.** A review of over 100 papers and tests on 14 models found small gains elsewhere, and a solver tool beat it on symbolic work. [RES-04], T2, High
- **Several answers plus a vote beat one.** Self-consistency added 17.9 points on GSM8K, 11.0 on SVAMP, 12.2 on AQuA, 6.4 on StrategyQA and 3.9 on ARC-challenge. [RES-05], T2, High

**In practice:** on current reasoning models, use the effort setting. For high-value answers, sample several and compare. Use code for arithmetic.
**Limitation:** these studies mostly predate built-in reasoning, and voting multiplies cost.

## 4. Long context

- **Position matters.** Performance was often highest when the relevant passage was at the beginning or end, and dropped in the middle. [RES-01], T2, High

**In practice:** remove irrelevant documents first, then place what matters at the edges. Provider advice on which edge differs: see the matrix.
**Limitation:** 2023 models. Newer long-context models may behave differently; test your own length.

## 5. Personas

- **No gain on facts.** 162 roles over 2,410 factual questions and 4 model families did not beat no persona. Choosing the best role in advance was often no better than chance. [RES-09], T2, High

**In practice:** use a role for tone, audience and priorities. Do not expect it to add knowledge.

## 6. Self-critique, councils and debate

- **Self-correction needs outside feedback.** Asked to fix their own reasoning with nothing new to go on, models struggled and sometimes got worse. [RES-06], T2, High
- **Debate often fails to beat simpler methods.** Across 5 methods, 9 benchmarks and 4 models, it frequently lost to chain of thought or self-consistency while using more compute. **Mixing different models helped consistently.** [RES-17], T3 preprint, Low
- **Debate can lower accuracy.** Models often moved from right to wrong answers to agree with others. [RES-18], T3 workshop paper, Low
- **When debate helps.** A controlled study on logic puzzles found the gain comes mainly from strong reasoning and different models; pressure from the majority stops agents correcting errors. [RES-31], T3 preprint, Low

**In practice:** give the checker something real: tests, sources, a rubric, or a different model. Have reviewers answer independently before seeing each other. Treat a same-model council as a source of viewpoints, not proof. Options are compared in [skills.md](../02-claude-toolkit/skills.md#council-skills-compared).

## 7. Token use

- **Caching saves far more money than time.** With 10,000-token system prompts on Claude Sonnet 4.5, cost fell 78% and the first token came about 21% to 23% sooner. Short prompts gained nothing. [RES-30], T3 preprint, Low
- **Short output saves; short input may not.** Across 8 models and 5 datasets, compressing output cut cost 1.4 to 2.4 times on most API models. Compressing the *prompt* raised cost about 1.15 times on average, because models answered at more length, and accuracy collapsed. [RES-19], T3 preprint, Low

**In practice:** ask for a shorter answer. Do not strip grammar from your instructions.
**Limitation:** question-answering datasets, not coding agents. In agent work, most cost is input read again and again: see [rejected-candidates.md](../02-claude-toolkit/rejected-candidates.md).

## 8. LLM judges and evaluation

- **Wording changes verdicts.** With 25 judges from 6 providers and 880 items, rewording reduced agreement on all four tasks, and on two by more than the authors' threshold. Rating on a scale was least stable. Model size did not predict stability. [RES-14], T3 preprint, Low
- **Correction.** The authors withdrew an earlier version, which always put the right answer first. Its claims that newer models are less consistent, or that nearly all judges always choose option A, should not be repeated. [RES-14]
- **Order changes verdicts.** Swapping the order of two answers could reverse the winner. Asking for evidence first and averaging both orders helped. [RES-15], T2 (ACL 2024), Medium; supported by xAI's official advice [XAI-03]
- **Do not rely on a model judge alone for subjective quality.** Gemini 1 agreed only partly with people and was not robust to altered input. [RES-16], T2, Medium
- **Uncertainty scores mislead.** Common metrics tracked how varied the answers were, not whether they were correct. [RES-20], T3 preprint, Low
- **Testing library.** PromptBench provides adversarial prompt attacks and dynamic test generation. [RES-21], T2, Medium

**In practice:** use yes/no checks over 1 to 10 scales, swap the order, fix the judge prompt, and compare a sample with human ratings.

## 9. Automatic prompt optimization

- **OPRO:** a model proposes prompts using past scores. Up to 8% better than human prompts on GSM8K and up to 50% on Big-Bench Hard. [RES-11], T2, High
- **GEPA:** learns from written reflection on failures. Beat a reinforcement-learning method by 6% on average with up to 35 times fewer runs, and the MIPROv2 optimizer by over 10%. [RES-10], T2, High
- **DSPy:** programs replace hand-written templates. Generally over 25% (GPT-3.5) and 65% (Llama 2 13B) better than standard few-shot prompts. [RES-12], T2 (ICLR 2024), Medium
- **EPPO:** evolved example sets gained over 10 points on GSM8K and MathQA. [RES-13], T2, Medium
- **Prompt-R1:** a small model learns to write prompts for a large one. Its internal template caps thinking at 80 words; that is a training detail, not advice for your prompts. [RES-22], T3 preprint, Low

**In practice:** worth it when you have a repeated task, 20 or more examples (editorial estimate) and an automatic score. For one-off prompts, revise by hand.
**Limitation:** all figures come from the methods' own authors.

## 10. Surveys, for further reading

- Prompt techniques by application: Sahoo et al. [RES-24], preprint. The older draft credited this to "Zhang et al.", which was wrong.
- Vocabulary and 58 text techniques: Schulhoff et al. [RES-25], preprint.
- 45 optimization strategies in 11 classes: Saleem et al. [RES-26], preprint.
- Evaluation methods: Guo et al. [RES-27], preprint.
- School science and math: 30 studies; few-shot and chain of thought helped, with little real-world testing [RES-28], preprint.
