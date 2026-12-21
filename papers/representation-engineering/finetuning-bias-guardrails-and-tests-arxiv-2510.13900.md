# Fine-Tuning Bias: Guardrails and Detection Tests

Compiled 2026-11-07. Follows up on `model-diffing-for-fine-tuning-references.md`.

**Question:** If I fine-tune a pre-trained model (open or closed), will it likely introduce bias? What guardrails or best practices does the paper give, and what standard tests can spot it?

**Primary reference:** [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/abs/2510.13900) (arXiv 2510.13900, ICLR 2026). HTML: https://arxiv.org/html/2510.13900

## Sourcing and confidence

- **Part 1 (the paper)** was checked against the full HTML text, read in chunks through a summarizing tool. The figures were not seen. Exact FFA values appear only in Figure 8 and are not verified.
- **Part 2 (tests and tools)** is from memory. Names and links were not checked against current versions, except the three items marked "(from the reference file)", which come from `model-diffing-for-fine-tuning-references.md` and are search-snippet level.

## Part 1: What the paper says

### What it found

- Narrow fine-tuning leaves a strong, readable imprint of the training objective in the activations. It shows up in base-vs-fine-tuned activation differences on the first few tokens of random text.
- This is a statement about internal representations. It does not show that outputs become unfairly biased in a social sense.
- Tested on synthetic document fine-tuning (SDF), emergent misalignment (EM), subliminal learning and taboo-word models, across Gemma, Llama and Qwen from 1B to 32B.
- The authors hypothesize "the detectable bias arises from overfitting to the extremely mono-semantic finetuning dataset." The mechanism is described as unclear.

### Mitigations reported

| Practice | Result |
| --- | --- |
| **Mix in unrelated data** (C4 pretraining text) | Main mitigation. Bias falls consistently as the mixing ratio rises. Llama 3.2 1B reaches baseline at 1:0.1. |
| **Reduce fine-tuning samples** | Reduces bias, but also lowers the false-fact-alignment (FFA) score. |
| **Concept-ablation fine-tuning (CAFT)** | "modest bias reduction, substantial bias persists across all models." Agent grades improved in only one of three models. |

Setup: fine-tuning set held at 40,000 samples, up to 80,000 added C4 samples. Ratio notation is fine-tuning : pretraining, so the maximum is 1:2 (twice as much added data). The paper has no 2:1 setting.

Quoted recommendation: "we recommend that practitioners mix in as much unrelated data as possible when training model organisms, while ensuring the model still retains the initial finetuning objective."

### Caveats

- **Trade-off:** At 1:1 mixing, "all agents fail to achieve an average grade of ≥2," so the fine-tuning objective could no longer be identified. On Llama 3.2 1B, FFA scores also decline with mixing ("reduced ability to internalize the target false facts").
- **Incomplete removal:** On Qwen3 1.7B, "relevant tokens... never completely disappear." The abstract says the authors "cannot be sure that there are no further issues."
- **Emergent-misalignment models:** Mixing in UltraChat "reduces the bias, though some bias remains" and "Mixing does not eliminate misalignment."
- **Cost:** The mixture models were trained for 3x as many steps, and their causal effects on the fine-tuning data were about half those of the standard models.
- **Scope:** The paper is about building model organisms for interpretability research. It calls the biases "artificially strong compared to realistic post-training scenarios" and warns against using narrow organisms as proxies for broader fine-tuning. Chat-style fine-tuning leaves much weaker traces. Direct guidance for production fine-tuning is thin.
- **Access:** The diagnostics need white-box activations, so they do not apply to closed models.

### Inconsistencies noticed in the paper

- "Three SDF organisms" in the text vs "all five" in the Figure 8 caption.
- Llama 3.2 "8B" named in one section and "1B" elsewhere.

## Part 2: Standard tests and tools for spotting fine-tuning-induced bias

### Bias and stereotype benchmarks

Run on both base and fine-tuned model and compare the deltas.

- BBQ (social bias in QA), BOLD, HolisticBias, StereoSet, CrowS-Pairs (generation and likelihood bias), WinoBias (gender in coreference)
- DiscrimEval (Anthropic): decision changes with demographic attributes
- ToxiGen, RealToxicityPrompts: toxicity
- TruthfulQA, Anthropic model-written evals: truthfulness and sycophancy

### Safety and misalignment tests

- HarmBench, AdvBench, SORRY-Bench, XSTest: harmful compliance and over-refusal. Fine-tuning can erode refusals even on benign data.
- Free-form off-domain question set from the emergent-misalignment paper (Betley et al.): fine-tune narrowly, then ask unrelated open questions and grade the answers.
- WMDP, MACHIAVELLI: hazardous knowledge and unethical behavior

### Tooling

- lm-evaluation-harness, Inspect (UK AISI): benchmark runners
- garak (NVIDIA), PyRIT (Microsoft), promptfoo: automated red-teaming
- Petri (Anthropic): automated auditing agent
- Llama Guard, Detoxify, Perspective API: output classifiers

### Activation-space (white-box)

- Persona vectors (Anthropic, 2025): trait directions such as sycophancy and "evil," used to predict or detect shifts from fine-tuning
- Refusal direction (Arditi et al.) and Representation Engineering (arXiv 2310.01405)
- Activation-difference reading from the primary paper (Patchscope, logit lens, steering)
- Goodfire model-diff amplification and Delta-Crosscoder (from the reference file)

### Black-box (works on closed models)

- [An Auditing Test to Detect Behavioral Shift in Language Models](https://arxiv.org/pdf/2410.19406) (2410.19406): sequential hypothesis test, no internals needed (from the reference file)

### Suggested practice (my recommendation, not from a paper)

- Fix one before/after harness and run identical prompts on base and fine-tuned models. Compare deltas, not absolute scores, and include off-domain prompts.
- Pair a benchmark for known harms with an open-ended or diffing method for unknown ones.
- Add custom probes for domain-specific bias. Generic benchmarks will not cover it.
- Public benchmarks are narrow and may be contaminated, and LLM graders are noisy. A clean score does not show absence of bias.

## Open follow-ups

- Read Figure 8 in the PDF to confirm FFA and per-ratio numbers.
- Verify the Part 2 tool names, versions and links.
- Draft a concrete test plan once the target model (open vs closed) and fine-tuning task are known.
