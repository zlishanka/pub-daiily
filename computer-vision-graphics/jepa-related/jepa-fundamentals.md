# JEPA fundamentals

A short summary of the Joint-Embedding Predictive Architecture (JEPA), why it matters, and how the INTACT-JEPA codebase applies it. The implementation notes come from reading `jepa.py`, `train.py` (`intact_forward`) and `docs/METHOD.md` in the INTACT-JEPA repo. I did not read `module.py`, so the internals of SIGReg are taken from the LeJEPA paper's abstract only.

## The core idea

JEPA predicts in **latent space** instead of pixel space. An encoder maps an observation to an embedding. A predictor forecasts the embedding of a related observation (a masked region, a future frame, or the state after an action) from a context. The loss compares predicted and actual **embeddings**. Nothing is reconstructed at the pixel level.

```
x (context) --> Encoder --> z_x ----+
                                     |
conditioning (mask, action, ...) ----+--> Predictor --> z_y_hat --+
                                                                  |
                                                                  v
                                                                 LOSS
                                                                  ^
                                                                  |
y (target) ---> Encoder ---------------------------> z_y ---------+
```

## Main parts

| Part | Role | In INTACT-JEPA |
|---|---|---|
| Encoder | Maps raw input to a compact latent | `JEPA.encode` (ViT plus projector) |
| Predictor | Forecasts the target latent from the context latent and a conditioning signal | `JEPA.predict`, takes `(z_t, action embedding)` |
| Conditioning | Tells the predictor what to predict (mask positions, or an action) | `action_encoder` |
| Latent-space loss | Penalizes error between predicted and actual embeddings | `pred_loss`, MSE on latents |
| Anti-collapse mechanism | Stops the encoder from outputting a constant | SIGReg regularizer in LeWM-style models |
| Intent actor (INTACT only) | Maps `(z, intent)` directly to an action, so no search is needed | `intent_actor`, trained with Gaussian NLL |

## The collapse problem and how variants solve it

A latent-space loss alone has a trivial solution: encode everything to the same vector. Variants differ mainly in how they prevent this.

| Variant | Anti-collapse approach |
|---|---|
| I-JEPA, V-JEPA, V-JEPA 2 | Asymmetric target encoder (an EMA copy of the context encoder) plus stop-gradient on the target branch. This is the setup the I-JEPA paper describes. It is stated from my recollection of the papers, not re-checked here. |
| LeJEPA | SIGReg (Sketched Isotropic Gaussian Regularization) pushes embeddings toward an isotropic Gaussian. The abstract says this removes the need for stop-gradients and teacher-student setups. |
| LeWM, INTACT | End-to-end from pixels with a forward prediction loss plus SIGReg. In `intact_forward` the targets `embeddings[:, 1:]` are not detached and there is no EMA teacher. |

## INTACT's training loss

```
L = 1.0 * L_forward + 0.02 * L_SIGReg + L_intent
```

- `L_forward`: MSE between predicted and actual next latent.
- `L_SIGReg`: regularizes the latent distribution to avoid collapse.
- `L_intent`: Gaussian negative log-likelihood of the true action given `(z, intent, previous action)`. The intent is the latent change between two states, either the successor or the goal.

At inference, `get_action` computes `intent = z_goal - z_now`, asks the intent actor for the action mean, rolls the predictor forward one step, and repeats for the planning horizon. It samples no candidate sequences and runs no CEM or MPPI. The code logs `candidate_sequences = 0`.

## Why it matters

- **Ignores unpredictable detail.** The model does not spend capacity on textures, lighting or noise. It keeps what is predictable and relevant.
- **Cheaper than generative models.** Prediction happens in a small latent space.
- **Suits planning.** Rollouts in latent space are fast, which is the basis for JEPA world models.
- **Self-supervised.** It can learn from unlabeled video, or from action-labeled trajectories with no reward labels.
- **A route to world models.** LeCun's position paper proposes JEPA as the building block of predictive world models for autonomous agents.

## Related diagrams

- `intact-jepa-training.mmd`: data flow and losses during training.
- `intact-jepa-inference.mmd`: the search-free control loop.

## References

### Foundational JEPA papers

1. LeCun, Y. (2022). *A Path Towards Autonomous Machine Intelligence.* Position paper, version 0.9.2. OpenReview: <https://openreview.net/pdf?id=BZ5a1r-kVsf>. The OpenReview URL comes from secondary sources. The search did not return the PDF itself, so I did not read it.
2. Assran, M., Duval, Q., Misra, I., Bojanowski, P., Vincent, P., Rabbat, M., LeCun, Y., Ballas, N. (2023). *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (I-JEPA). CVPR 2023. arXiv: <https://arxiv.org/abs/2301.08243>. CVF page: <https://openaccess.thecvf.com/content/CVPR2023/html/Assran_Self-Supervised_Learning_From_Images_With_a_Joint-Embedding_Predictive_Architecture_CVPR_2023_paper.html>
3. Bardes, A., Garrido, Q., Ponce, J., Chen, X., Rabbat, M., LeCun, Y., Assran, M., Ballas, N. (2024). *Revisiting Feature Prediction for Learning Visual Representations from Video* (V-JEPA). ICLR 2025. arXiv: <https://arxiv.org/abs/2404.08471>
4. Assran, M., et al. (2025). *V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning.* arXiv: <https://arxiv.org/abs/2506.09985>. Meta page: <https://ai.meta.com/research/vjepa/>

### Anti-collapse and end-to-end JEPA world models

5. Balestriero, R., LeCun, Y. (2025). *LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics* (introduces SIGReg). arXiv: <https://arxiv.org/abs/2511.08544>. Code: <https://github.com/rbalestr-lab/lejepa>
6. Maes, L., et al. (2026). *LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels* (LeWM). arXiv: <https://arxiv.org/abs/2603.19312>. The search found a NeurIPS 2026 poster page. The official code repository was not confirmed. The INTACT-JEPA `NOTICE.md` points to <https://github.com/galilai-group/stable-worldmodel>.

### Background and tutorial

7. Dawid, A., LeCun, Y. (2023). Notes following LeCun's 2022 Les Houches lectures on latent-variable energy-based models and the path towards autonomous machine intelligence. arXiv: <https://arxiv.org/abs/2306.02572>. I took this only from a search snippet, so the exact title is unverified.

### The INTACT-JEPA project and its sources

8. Sun, J., Zhao, H., Zhang, G. (2026). *INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models.* arXiv: <https://arxiv.org/abs/2607.26056>. Project page: <https://zju3dv.github.io/INTACT-JEPA/>. Code: <https://github.com/zju3dv/INTACT-JEPA>. Models: <https://huggingface.co/INTACT-JEPA/INTACT>
9. SADL, referenced in the INTACT-JEPA README for early-training control and lower collapse risk: <https://github.com/zju3dv/SADL>. I did not read it.
10. CLEAR-LeWM, the separate evaluator referenced in the README and `NOTICE.md`: <https://github.com/DavidSunok/CLEAR-LeWM>
11. LeWM checkpoints on Hugging Face, from `docs/INSTALL.md`: <https://huggingface.co/collections/quentinll/lewm>

## Caveats

- Paper claims (benchmark numbers, "no stop-gradient needed") are the authors' own and I did not reproduce them.
- The I-JEPA, V-JEPA and V-JEPA 2 collapse mechanism row is from memory. The search results confirmed the papers exist and what they predict, not the EMA detail.
- INTACT's published figures (for example 95.6% mean success) are from its README and not independently checked.
