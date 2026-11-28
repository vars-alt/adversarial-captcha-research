# Experimental Study on Adversarial CAPTCHA Generation

This repository documents an experimental study of adversarial perturbations in a CAPTCHA research setting, including a defense-reproduction phase, selected robustness analyses, preprocessing observations, and paired residual-information analysis.

> **Scope of public release:** this release contains research documentation, non-operational analysis records, reported results, and reproducibility notes. It intentionally does not include a turnkey CAPTCHA-solving or bypass pipeline, model-inference automation, or the operational attack scripts. The original working notebooks should be retained privately.

## Research questions
- How did the reproduced defense perform in the reported test setting?
- What robustness observations arose under selected model and preprocessing evaluations?
- What can paired perturbation residual analysis say about the perturbation itself, without treating it as a solver?

## Study stages
1. Defense reproduction in a synthetic large-character-set setting.
2. Selected robustness and multimodal-model evaluation. The reported character-reading metric is not interchangeable with the source paper's attack-success metric.
3. Paired clean/adversarial residual-information analysis. This requires paired images and is an information-analysis experiment, not a standalone CAPTCHA solver.

## Results and caveats
The reported results and interpretation are summarized in `docs/results_summary.md`. A coordinate-convention issue was identified in the box-localization evaluation; near-zero results on clean inputs were not interpreted as evidence of model failure. Some experiments were incomplete.

## Contents
- `docs/`: overview, methodology, results and limitations.
- `research_records/`: cleaned, non-operational notebook records (model inference and automated solving cells removed).
- `report_source/report.tex`: supplied report source; the original figure assets required for compilation were not supplied in this release.
- `presentation.pptx`: supplied presentation, pending your own review for personal details and redistribution rights.

## Reproducibility
The full working environment, original dataset, model checkpoints and inference pipeline are not included. The released notebook records are intended for review of research analysis, not execution as a complete experiment.

## Separate ongoing project
The motion-aware CAPTCHA work is ongoing and is maintained separately; it is not represented as completed in this repository.

## Review before public upload
Review the report and presentation for personal/student identifiers, institutional material and third-party assets. Confirm rights to share the presentation and report.
