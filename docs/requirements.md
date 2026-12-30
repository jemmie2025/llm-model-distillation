# Project Requirements

## Objective

Investigate the technical and economic feasibility of transferring model behaviour from a large language model to a smaller student through synthetic-data distillation.

## Research Requirements

The Markdown report must cover:

- Classical knowledge distillation and logit matching.
- Synthetic-data distillation.
- DistillKit and arcee-ai tooling.
- Conditions under which distillation is preferable to using an off-the-shelf smaller model.

## Implementation Requirements

| Requirement | Acceptance Criteria |
|---|---|
| Teacher model | At least 7B parameters |
| Student model | Between 1B and 3B parameters |
| Synthetic dataset | Approximately 500 teacher-generated training examples |
| Fine-tuning | LoRA-based student adaptation |
| Evaluation | Measure performance differences on 20 held-out prompts |
| Baseline | Original off-the-shelf student model |

## Evaluation Refinements

- Extend evaluation to 50 held-out prompts, including a predefined 20-prompt subset.
- Commit the judging rubric before the first judgement.
- Use blinded pairwise comparisons.
- Report wins, losses, ties and performance differences.
- Include 95% confidence intervals and discuss statistical uncertainty.

## Cost Requirements

The cost worksheet must include:

- Teacher inference cost for synthetic data generation.
- Student fine-tuning cost.
- Comparable teacher and student inference costs.
- Break-even query volume.

Actual expenditure and projected infrastructure costs must be reported separately.

## Deliverables

- Markdown research and experimental report.
- Reproducible synthetic-data distillation example.
- Training and held-out evaluation evidence.
- Cost worksheet with break-even calculations.

## Implementation Boundary

The practical experiment covers synthetic-data generation and LoRA fine-tuning. Classical knowledge distillation, DistillKit and arcee-ai tooling are comparative research topics.
