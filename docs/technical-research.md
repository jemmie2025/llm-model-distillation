# Model Distillation Research

## 1. Classical Knowledge Distillation

Classical knowledge distillation transfers knowledge from a teacher to a smaller student through logit regression or probability distribution matching [1].

### Logit Matching and Temperature Scaling

Direct logit matching minimises the difference between teacher and student logits. Temperature-scaled softmax converts logits into softened probability distributions.

$$
p_i(T) = \frac{\exp(z_i/T)}{\sum_j \exp(z_j/T)}
$$

Here, $z_i$ represents the logit for output $i$, and $T$ controls distribution softness. Higher temperatures expose relative probabilities among lower-ranked predictions.

A common training objective minimises Kullback-Leibler divergence between teacher and student distributions.

$$
L_{KD} = T^2 D_{KL}(p_{teacher}(T) \parallel p_{student}(T))
$$

The $T^2$ factor compensates for temperature-dependent gradient scaling.

For language models, direct token-level matching requires aligned output spaces. Online teacher inference increases compute requirements, while caching vocabulary distributions introduces storage overhead.

## 2. Synthetic-Data Distillation

Synthetic-data distillation uses teacher-generated responses as supervised training targets, following the principle of sequence-level knowledge distillation [2].

### Training Objective

The student minimises response-token negative log-likelihood conditioned on the prompt and preceding tokens.

$$
L_{SFT} = -\sum_{t=1}^{n} \log P_\theta(y_t \mid x, y_{<t})
$$

Here, $x$ represents the prompt, $y_t$ the target token and $\theta$ the student parameters.

Low-Rank Adaptation (LoRA) freezes pretrained weights and learns low-rank updates, reducing trainable parameters and optimiser-state memory [3].

Separating teacher inference from student training removes the requirement for simultaneous model residency. However, teacher errors, insufficient prompt diversity and dataset contamination can compromise evaluation reliability.

## 3. Technical Comparison

| Criterion | Classical Distillation | Synthetic-Data Distillation |
|---|---|---|
| Knowledge transfer | Logits or soft targets | Generated response sequences |
| Training objective | Logit regression or KL divergence | Token-level cross-entropy |
| Teacher access | Logits or probability distributions | Generated text |
| Tokenizer compatibility | Requires output alignment | Independent tokenization |
| Storage overhead | Cached distribution tensors | Prompt-response records |
| Compute requirements | Teacher forward passes or cached outputs | Offline generation and student training |
| Primary limitation | Output access and alignment | Synthetic data quality |
| Information retained | Relative prediction probabilities when matching distributions | Generated sequences without full probability distributions |

## 4. Implementation Rationale

Synthetic-data distillation supports text-generation APIs and independent student training without requiring teacher logits or shared tokenizers.

The planned experiment will use approximately 500 teacher-generated examples from a 7B+ model to fine-tune a 1–3B student through LoRA.

The adapted student will be compared with its unmodified baseline using blinded evaluation on 50 held-out prompts, including a predefined 20-prompt subset. A precommitted judging rubric and 95% confidence intervals will support interpretation of the results.

Economic feasibility will be assessed through teacher inference costs, student training costs, steady-state inference costs and break-even query volume.

## References

1. Hinton, G., Vinyals, O. and Dean, J. (2015).
   [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531).

2. Kim, Y. and Rush, A. M. (2016).
   [Sequence-Level Knowledge Distillation](https://aclanthology.org/D16-1139/).

3. Hu, E. J. et al. (2021).
   [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685).
