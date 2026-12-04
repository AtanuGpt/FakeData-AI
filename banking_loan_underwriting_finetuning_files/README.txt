Banking Loan Underwriting SFT Starter Dataset
==============================================

Records: training=48, validation=6, test=7
All examples are synthetic and for experimentation only. They are not real customer records,
real bank policy, credit advice, or lending decisions.

Files:
- training.jsonl: use for supervised fine-tuning.
- validation.jsonl: use for validation if supported by the selected training workflow.
- test.jsonl: hold out for independent evaluation; do not train on it.

Format: chat messages with system, user, and assistant roles. Confirm the exact JSONL schema,
supported roles, token limits, and dataset requirements for the specific model/deployment
selected in Azure AI Foundry before submitting a job. Fine-tuning availability and format
requirements vary by model and training method.

Governance:
- Replace or supplement synthetic examples with appropriately authorized, anonymized,
  expert-reviewed data before making business claims.
- Keep current underwriting policy in an approved retrieval/policy system, not solely in weights.
- Validate financial calculations with deterministic code.
- Require qualified human review; do not use this starter model for automated credit decisions.
- Evaluate accuracy, calibration, robustness, fairness, privacy, and policy adherence.
