# Model Distillation: Technical and Economic Evaluation

## 1. Objective

Assess whether knowledge transfer from a larger teacher improves the response quality of a smaller student and whether inference savings justify the cost of adaptation.

## 2. Distillation Methods

Classical knowledge distillation transfers predictive information through logit regression or probability distribution matching [1]. Synthetic-data distillation transfers behaviour through teacher-generated response sequences used as supervised training targets [2].

| Criterion | Classical Distillation | Synthetic-Data Distillation |
|---|---|---|
| Supervision | Logits or probability distributions | Generated response sequences |
| Training objective | Logit regression or distribution matching | Token-level cross-entropy |
| Teacher access | Internal prediction scores or probabilities | Text-generation interface |
| Infrastructure | Online inference or cached distributions | Independent generation and training |
| Primary constraint | Output alignment and computational overhead | Dataset quality and coverage |

The mathematical objectives and implementation constraints are detailed in the [technical research](docs/technical-research.md).

## 3. DistillKit and Arcee AI Tooling

### 3.1 DistillKit

DistillKit is an open-source framework developed by Arcee AI for language model distillation [3]. It supports online and offline workflows for transferring teacher prediction distributions to a student.

| Capability | Online Distillation | Offline Distillation |
|---|---|---|
| Teacher inference | During student training | Before student training |
| Teacher outputs | Dynamically computed | Precomputed and stored |
| GPU memory | Concurrent execution requirements | Independent model execution |
| Storage | No persistent logit cache required | Additional storage for captured outputs |
| Reusability | Repeated teacher inference | Reusable teacher distributions |
| Primary constraint | Compute and GPU memory | Storage and preprocessing |

DistillKit supports dense and sparse token distributions. Dense representations retain probabilities across the vocabulary, while sparse representations retain selected top-k predictions.

Its compression pipeline combines polynomial approximation, quantisation and bit-packing to reduce logit storage requirements. Lossy compression introduces a trade-off between storage efficiency and information retention.

### 3.2 MergeKit

MergeKit is an Arcee AI toolkit for combining pretrained model weights [4].

Its tokenizer transplantation utility, `mergekit-tokensurgeon`, supports vocabulary alignment for cross-tokenizer knowledge distillation.

Model merging combines parameters from existing models. Knowledge distillation transfers behaviour through teacher supervision. The planned synthetic-data workflow requires neither weight merging nor tokenizer transplantation.

DistillKit and MergeKit are covered through documentation-based research. Their runtime performance has not been benchmarked in this project.

## 4. Distillation vs Off-the-Shelf Models

The choice between adaptation and an existing smaller model depends on workload requirements, measured response quality, infrastructure costs and expected query volume.

### Decision Matrix

| Workload Condition | Recommended Approach | Technical Rationale |
|---|---|---|
| Existing student meets quality requirements | Off-the-shelf student | Avoids additional training and maintenance costs |
| Low or uncertain query volume | Off-the-shelf student if quality is adequate | Limited opportunity to recover adaptation costs |
| Specialised workload with a verified quality gap | Evaluate distillation | Targeted supervision may improve task-specific behaviour |
| Teacher exposes suitable prediction distributions | Consider classical distillation | Preserves information about alternative predictions |
| Teacher provides generated text only | Consider synthetic-data distillation | Supports supervised adaptation without teacher logits |
| High-volume teacher inference | Evaluate student replacement | Lower serving costs may offset initial investment |
| Adaptation produces no meaningful quality improvement | Retain the original student | Additional complexity lacks demonstrated benefit |

### Quality and Economic Criteria

Two comparisons determine whether distillation is justified.

**Distilled student vs off-the-shelf student**

Both models share the same base architecture and may have comparable serving costs. Adoption depends on whether the measured quality improvement justifies adaptation and maintenance overhead.

**Distilled student vs teacher**

Replacing the teacher is economically justified when the student satisfies workload quality requirements and cumulative inference savings exceed the initial distillation cost.

The break-even query volume is calculated as:

$$
N_{BE} =
\left\lceil
\frac{C_{generation} + C_{training}}
{C_{teacher/query} - C_{student/query}}
\right\rceil
$$

The calculation assumes comparable workloads and constant per-query costs. No finite break-even point exists when student inference costs equal or exceed teacher inference costs and the initial investment is positive.

## 5. Implementation Rationale

Synthetic-data distillation is selected for the practical experiment because it supports independent teacher inference and student training without requiring access to teacher logits.

LoRA reduces the number of trainable parameters by learning low-rank updates to frozen pretrained weights [5].

The experiment will compare the adapted student with its unmodified baseline through blinded pairwise evaluation using a precommitted rubric. Performance differences will be reported with 95% confidence intervals.

The [implementation plan](docs/implementation-plan.md) defines the experimental workflow, validation procedures and cost analysis.

## 6. Evaluation and Adoption Criteria

The following criteria will guide interpretation of the experimental results.

| Evaluation Outcome | Interpretation |
|---|---|
| Positive win-rate difference with a 95% confidence interval excluding zero | Evidence of improved preference under the evaluation conditions |
| Confidence interval includes zero | Insufficient evidence to establish a preference difference |
| Negative win-rate difference with a 95% confidence interval excluding zero | Evidence favouring the original student |
| Positive inference savings and sufficient query volume | Potential recovery of the initial distillation cost |
| Student inference cost equals or exceeds teacher inference cost | No inference-driven recovery of a positive initial investment |

The primary quality metric will be the difference between distilled and baseline win rates, expressed in percentage points. Ties will remain in the evaluation denominator.

Statistical uncertainty will be assessed using the paired prompt-level outcomes. Practical adoption will also consider the magnitude of improvement, workload requirements and projected serving costs.

## References

1. Hinton et al. (2015).
   [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531).

2. Kim and Rush (2016).
   [Sequence-Level Knowledge Distillation](https://aclanthology.org/D16-1139/).

3. Arcee AI.
   [DistillKit](https://github.com/arcee-ai/DistillKit).

4. Arcee AI.
   [MergeKit](https://github.com/arcee-ai/mergekit).

5. Hu et al. (2021).
   [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685).
