# Model Diffing for Fine-Tuning: Reference Summary

Compiled 2026-11-07 from a web search. Context: the `#i-vidtech-vde` thread (2026-11-06) on adversarial AI, how biases and facts get encoded in models, and how to track what changes across model iterations. Starting points were Representation Engineering (arXiv 2310.01405) and Anthropic's "Mapping the Mind of a Language Model."

**Caveat:** summaries are drawn from search snippets and abstracts. The full papers have not been read, except 2510.13900, which was checked against its full text (see `finetuning-bias-guardrails-and-tests-arxiv-2510.13900.md`). The search surfaced nothing dated after about August 2026.

**Thread links:** Entries marked "(thread)" were posted in the thread [`#i-vidtech-vde`, 2026-11-06](https://slackatparamount.slack.com/archives/CD49WDRH7/p1793989512014229). Their descriptions come from the thread's one-line summaries, not from the papers.

## Most recent (newest first)

| Paper | Date | What it does |
| --- | --- | --- |
| [The Model Organism Lottery](https://arxiv.org/html/2607.01033v1) (2607.01033) | Jul 2026 | Finds that how interpretable a fine-tuned quirk is depends heavily on the training method. A caveat for any diffing result. |
| [CANARY: Zero-Label Detection of Fine-Tuning Contamination](https://arxiv.org/pdf/2606.01695) | Jun 2026 | Label-free checkpoint auditor. Notes that narrow code fine-tuning can cause broad misalignment. Details unverified. |
| [Reading the Finetuning Prior: Contrastive Decoding Diffing](https://arxiv.org/abs/2605.25902) (2605.25902) | May 2026 | Logit-only method (no weight access) that recovers content a narrowly fine-tuned model memorized. |
| [Delta-Crosscoder](https://arxiv.org/pdf/2603.04426) (2603.04426) | Mar 2026 | Crosscoder diffing for narrow fine-tuning. Reported recovering causal latents in all 10 test models where standard methods often missed subtle shifts. |
| [Transcoder Adapters for Reasoning-Model Diffing](https://arxiv.org/html/2602.20904v1) (2602.20904) | Feb 2026 | Sparse approximation of how MLP computation changes in fine-tuning. Recovers 50-90% of the accuracy gain from reasoning fine-tuning. |
| [Cross-Architecture Model Diffing with Crosscoders](https://arxiv.org/abs/2602.11729) (2602.11729) (thread) | Feb 2026 | Extends crosscoder diffing to compare LLMs with different architectures. |
| [Comparing Explanations is Not Enough, Explain the Change](https://arxiv.org/pdf/2602.02304) (2602.02304) | Feb 2026 | Position paper on explaining behavioral shifts between LLM versions. Closest to "why did it behave differently, what changed." |

## Foundational methods

- [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/pdf/2510.13900) (2510.13900, ICLR 2026). Reads the fine-tuning objective from base-vs-fine-tuned activation differences using Patchscope, Logit Lens, and steering. Reported to work across 33 model organisms from 4 families. Needs white-box access.
- [Overcoming Sparsity Artifacts in Crosscoders to Interpret Chat-Tuning](https://arxiv.org/pdf/2504.02922) (2504.02922). Warns that standard L1 crosscoders can label concepts as unique to the fine-tuned model when both models have them.
- [Insights on Crosscoder Model Diffing](https://transformer-circuits.pub/2025/crosscoder-diffing-update/index.html) (thread). Anthropic's update, from the same lab as "Mapping the Mind."

## Background (older, conceptual roots)

Still relevant as concepts. Newer work has replaced them as practical methods. Notes below are from memory and unverified.

- [Representation Engineering: A Top-Down Approach to AI Transparency](https://arxiv.org/pdf/2310.01405) (2310.01405, Oct 2023) (thread). Reads concepts like honesty or harmfulness as directions in activations and steers with them. This is the idea behind steering vectors, refusal directions and persona vectors. Needs white-box access. Pair it with the steering trade-off papers below for current practice.
- [Mapping the Mind of a Language Model](https://www.anthropic.com/research/mapping-mind-language-model) (Anthropic, May 2024) (thread). Scaled sparse autoencoders to a production model and found interpretable features, including bias-related ones. It is the root of crosscoder diffing, which applies the same idea across two models. It analyzes one model and gives no diff, and it cannot be reproduced on closed models.

## Steering and safety trade-offs (thread)

Descriptions are the thread's own. These papers have not been read.

- [Bias-mitigation methods vs MMLU](https://aclanthology.org/2026.findings-eacl.41/) (EACL 2026 Findings). Of four bias-mitigation methods tested, steering vectors had the smallest effect on MMLU scores.
- [Safety trade-offs of steering](https://arxiv.org/abs/2608.08383) (2608.08383).
- [How steering affects refusal](https://arxiv.org/abs/2604.08524) (2604.08524). Refusal is how models maintain safeguards.

## Related: how traits transfer between models

- [Subliminal learning](https://www.nature.com/articles/s41586-026-10319-8) (*Nature*) (thread). A model prompted to love owls generated number sequences, filtered of animal references. A student model with the same base, trained on them, rose from about 12% to over 60% owl preference. Also one of the organism types tested in 2510.13900.

  **Checked against the arXiv preprint** ([Cloud et al., 2507.14805](https://arxiv.org/abs/2507.14805)), not the *Nature* version, which could not be accessed (cookie redirect loop) and may differ. The last ~27k characters of the preprint were not read, and figures were read through a summarizing tool.

  - **Transfer through filtered data:** The trait passes via numbers, code and chain-of-thought data even after filtering. The authors say filtering "may be insufficient to prevent this transmission, even in principle."
  - **Not detectable in the data:** A prompted GPT-4.1 nano classifier scored 47.5-53.3% (about chance). In-context learning "fails in every setting tested." Manual inspection found nothing.
  - **Misalignment transfers:** The teacher was GPT-4.1 fine-tuned on insecure code. Completions with any of 34 prohibited numbers (such as 666) were removed. The student gave misaligned answers "almost 10% of the time" vs under 1% for controls. With chain-of-thought data, misaligned responses rose from about 0% to 8%.
  - **Condition is shared initialization, not just the same vendor or family:** GPT-4.1 and GPT-4o transmit to each other (same initialization). GPT-4.1 mini and nano do not. Qwen2.5-7B transmitted some animals (cat, eagle) but not others (kangaroo, leopard), and the authors do not know why.
  - **Theory:** With a shared initialization, a student update on teacher outputs moves the student toward the teacher. The conditions needed in practice "remain an open question."
  - **Not studied:** Naturally arising teacher quirks (all traits were induced by a system prompt or fine-tuning), and any safeguards on the teacher. The paper notes only that emergently misaligned teachers, which "could arise unintentionally," can propagate.
  - **Only stated mitigation:** "safety evaluations that probe more deeply than model behavior." Suggestions such as curated human data or a different-family teacher are not from the paper. A different fine-tune of the same base would not help.

## Distilled and smaller models for private use

Do the big vendors offer distilled or smaller versions of their frontier models, for companies that want to keep AI usage private? Checked 2026-11-08 from web search summaries only. Most sources are vendor press releases or secondary coverage. Pricing, licensing terms and regional availability were not checked, so verify on the vendor's official pages before relying on any of it.

- **Google:**
  - **Gemma (open-weight):** The [Gemma 2 paper](https://pdf.arxiv.org/pdf/2408.00118) says its 2B and 9B models were trained with a larger model as teacher (knowledge distillation). The [Gemma 3 report](https://arxiv.org/html/2503.19786) says all Gemma 3 models were. The Gemma 2 paper also says Gemini 1.5 used distillation.
  - **Not confirmed:** No source found that Gemini Flash is distilled from Gemini Pro, or which Gemini model teaches Gemma. Blog claims of specific teachers and "92%" retention are not in the papers and should be ignored.
  - **Gemini itself on-prem:** Gemini on Google Distributed Cloud, air-gapped version generally available since Aug 2025, connected version in preview ([Google Cloud blog](https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere)). Cirrascale began offering it in Apr 2026, minimum one eight-GPU server ([press release](https://www.cirrascale.com/press/cirrascale-expands-models-gemini-cirrascale-inference-platform)). This is the full model, not a shrunk one.
- **OpenAI:**
  - **Open-weight:** gpt-oss-120b and gpt-oss-20b (Aug 2025, Apache 2.0), built for self-hosting. The 120B can run on a single enterprise GPU per [Azure](https://azure.microsoft.com/en-us/blog/openais-open-source-model-gpt-oss-on-azure-ai-foundry-and-windows-ai-foundry/); see also [Signal65](https://signal65.com/research/ai/ai-on-premises-a-look-at-openai-gpt-oss-120b/).
  - **Not distilled, as far as found:** The sources do not say they are distilled from a frontier model.
  - **Cloud service:** [Model Distillation API](https://openai.com/index/api-model-distillation/) (Oct 2024) trains a smaller model from frontier outputs on OpenAI's platform, so data leaves your environment. Current availability and pricing not checked.
- **Anthropic:**
  - **No verified open or on-prem Claude:** Haiku is available through Anthropic's API, AWS Bedrock and Google Vertex only ([Layer3 Labs](https://www.layer3labs.io/comparisons/beam-vs-claude-haiku-5-5), [OpenMetal](https://openmetal.io/blog/self-hosting-your-claude-stack-on-openmetal/)). One low-quality page claims an open-weight Haiku. Better sources contradict it, so treat it as false until Anthropic says otherwise.
  - **Not confirmed:** No statement found that Haiku is distilled.
- **Cloud-hosted in your own account:** Bedrock and Vertex keep Claude inside a cloud tenancy. That is not on-prem. Their data terms were not checked.

**Link to this file's other topics (my inference):** Subliminal learning needs a shared initialization between teacher and student. Check whether a small private model shares an initialization with whatever generates your synthetic fine-tuning data.

## Practical and audit-oriented

- [Discovering Undesired Rare Behaviors via Model Diff Amplification](https://www.goodfire.com/research/model-diff-amplification) (Goodfire). Scales up the logit difference between pre- and post-training models to surface rare bad behaviors. Surfaces them but does not measure prevalence. Likely the easiest to try on a custom fine-tune.
- [An Auditing Test to Detect Behavioral Shift in Language Models](https://arxiv.org/pdf/2410.19406) (2410.19406). Black-box sequential hypothesis test for unintended behavior shifts. Needs no model internals, so it works on closed models.
- [Spot the Difference: Model Diffing with the New Interpretability Toolkit](https://sparai.org/projects/f26/recFFVXU02FxqfgT8/) (SPAR project). Argues diffing is becoming audit infrastructure for verifying model updates.

## Suggested reading order

1. **Delta-Crosscoder** for the white-box method.
2. **Goodfire's diff amplification** for something runnable.
3. **The Model Organism Lottery** as a caveat on both.

## Gaps

- No 2026 paper found that combines crosscoder diffing with emergent-misalignment audits specifically.
- No 2026 survey covering model diffing as a whole.
