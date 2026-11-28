# Experimental Study on Adversarial CAPTCHA Generation

**Evaluating the robustness of adversarial CAPTCHA defenses beyond their original threat models.**

Adversarial perturbations are designed to make machine-generated predictions unreliable while preserving the information humans need to complete a task. But how robust is a defense when the models it was designed against are no longer the only models being evaluated?

This project investigates the robustness of **Adversarial Large Character Set CAPTCHA Generation (ACG)**, a perturbation-based CAPTCHA defense, through a reproduction study and a series of experiments examining generalization to unseen model families, preprocessing conditions, and residual-information properties.

Rather than treating a defense's reported performance as a universal measure of robustness, this study examines what those results reveal—and what they leave untested.

---

## Research Overview

| | |
|---|---|
| **Research area** | Adversarial Machine Learning, AI Security |
| **Focus** | Robustness evaluation of adversarial CAPTCHA defenses |
| **Base framework** | Adversarial Large Character Set CAPTCHA Generation (ACG) |
| **Evaluation setting** | Synthetic large-character-set CAPTCHA environment |
| **Test set** | 300 held-out CAPTCHAs |
| **Character classes** | 1,954 |
| **Primary investigation** | Robustness beyond the defense's original threat model |

---

## 1. Motivation

Adversarial machine learning defenses are often evaluated against a predefined collection of models and attack strategies. However, robustness against a selected set of architectures does not necessarily translate into robustness against models with different capabilities or assumptions.

The emergence of general-purpose vision-language models introduces a different perspective on visual recognition. Similarly, image transformations and preprocessing can change how a model perceives an adversarially perturbed input.

This study examines the robustness of ACG, a defense for large-character-set CAPTCHAs, beyond the evaluation conditions established in its original work.

Three questions motivate the investigation:

- **Generalization:** Does the defense retain its effectiveness when evaluated beyond its original attacker family?
- **Robustness under transformations:** How do preprocessing conditions affect the observed robustness of the defense?
- **Residual information:** What can paired clean and adversarial inputs reveal about the perturbation introduced by the defense?

---

## 2. Research Objectives

The project was structured around the following objectives:

1. **Reproduce the baseline defense:** Implement and evaluate the ACG framework in a synthetic large-character-set CAPTCHA setting, comparing the reproduced results with those reported in the original study.

2. **Evaluate generalization:** Investigate robustness under selected model and preprocessing conditions outside the original evaluation setting.

3. **Study perturbation characteristics:** Analyze paired clean and adversarial inputs to investigate the information properties of the perturbation, without treating the residual analysis as a standalone recognition system.

4. **Identify limitations in robustness claims:** Examine how the evaluation setting, threat model, scoring criteria and perturbation constraints affect the interpretation of experimental results.

---

## 3. Experimental Study

### Phase I — Baseline Reproduction

The ACG framework was reproduced in a synthetic large-character-set CAPTCHA environment using a 1,954-character class set and a held-out evaluation set of 300 CAPTCHAs.

The reproduction examined the defense's reported effectiveness and investigated an implementation discrepancy involving the perturbation constraint described in the original paper.

The evaluation distinguishes between the released implementation and a constraint-respecting experimental condition. This distinction was important when interpreting the reproduced results and conducting subsequent experiments.

### Phase II — Robustness Evaluation

The reproduced defense was examined under selected evaluation conditions beyond its original model setting.

The investigation included:

- Evaluation using a vision-language model not included in the original defense evaluation.
- Examination of selected image-preprocessing conditions.
- Pilot investigations involving unseen recognition architectures and adaptive evaluation settings.

The experiments were designed to examine whether the observed robustness of the reproduced defense generalized across different evaluation conditions.

### Phase III — Residual-Information Analysis

A separate experiment investigated the characteristics of the perturbation using paired clean and adversarial images.

The analysis examined whether the residual associated with the perturbation contained measurable information relevant to the original CAPTCHA content or spatial structure.

This experiment was treated as an information-analysis study, rather than as an independent CAPTCHA recognition or bypass system.

---

## 4. Findings

### Baseline Reproduction

The reproduced ACG defense substantially reduced the measured attack success of the original evaluation pipelines in the experimental setting.

Under the constraint-respecting evaluation condition, the reported end-to-end success rates were **0.3% and 0.7%** across the two reference pipelines.

These results demonstrate the effectiveness of the reproduced defense against the evaluated reference pipelines within this experimental setting. They are not interpreted as evidence of universal robustness.

### Generalization Beyond the Original Evaluation

The experiments indicated that the defense's effectiveness did not generalize uniformly across the evaluation conditions examined.

A vision-language model demonstrated substantially different recognition performance on defended inputs compared with the original reference pipelines. Selected preprocessing experiments also produced changes in measured performance.

These observations motivated a broader interpretation of adversarial robustness: performance against the models used during defense development is not sufficient to characterize robustness across different model families and evaluation assumptions.

### Residual-Information Analysis

The residual-information experiment did not establish evidence that the final constraint-respecting perturbation independently revealed the original CAPTCHA content or character locations under the evaluated tests.

The intermediate experimental condition exhibited different spatial characteristics, highlighting the importance of examining individual stages of a defense rather than treating the complete perturbation pipeline as a single undifferentiated process.

The findings were specific to the experimental setup and do not establish a general property of adversarial perturbations.

---

## 5. Experimental Scope

The study focuses on a single adversarial CAPTCHA defense and a synthetic large-character-set evaluation setting.

The experiments were conducted using synthetic CAPTCHA data because the original real-world CAPTCHA images were not available for the reproduction. This introduces limitations in distributional realism and means that absolute performance measurements should not be directly interpreted as performance on deployed CAPTCHA services.

The study also distinguishes full-scale experiments from pilot investigations. Pilot observations are treated as supporting evidence rather than as equivalent to the primary full-scale evaluation.

The conclusions are therefore specific to the reproduced defense, data generation setting, experimental conditions and evaluation protocol.

---

## 6. Limitations

- **Synthetic data:** The evaluation uses generated CAPTCHA images rather than a complete collection of real-world service CAPTCHA samples.
- **Limited threat-model coverage:** The study examines selected models and evaluation conditions, not every possible attacker.
- **Pilot experiments:** Some additional architecture and adaptive evaluations were conducted at pilot scale.
- **Evaluation-specific results:** Reported measurements are dependent on the dataset, models, scoring protocol and experimental conditions.
- **Incomplete follow-up work:** A broader evaluation and the development of an alternative CAPTCHA design remain ongoing research directions.

---

## 7. Repository Contents

| Directory / File | Description |
|---|---|
| `docs/` | Research overview, methodology, results summary, limitations and release notes |
| `research_records/` | Curated, non-operational records of selected experiments and analyses |
| `report_source/` | Original report source, retained as an archival research artifact |
| `presentation.pptx` | Major project presentation |
| `README.md` | Project overview, research framing and release scope |
| `requirements.txt` | Listed Python dependencies for the research environment |
| `CITATION.cff` | Citation metadata |

The public release is intended to document the research process, experimental observations and limitations. It does not include the original operational model-inference pipeline, model checkpoints, complete dataset or turnkey CAPTCHA-solving and bypass scripts.

---

## 8. Reproducibility and Release Scope

The original working environment and operational research pipeline are not included in this public release.

The notebooks in `research_records/` are curated analysis records and are not guaranteed to execute end-to-end in a clean environment. They should not be interpreted as a complete, independently reproducible implementation of the experiments.

The release prioritizes research documentation, analysis records, reported observations and explicit limitations.

---

## 9. Future Work

The study motivates further investigation into adversarial CAPTCHA defenses that do not rely exclusively on the robustness of a particular model family.

Future work includes:

- Exploring alternative CAPTCHA defense designs.
- Expanding evaluation across additional model families and evaluation conditions.
- Validating experimental observations using more realistic data.
- Investigating human readability, usability and task completion.
- Developing a more comprehensive experimental framework for evaluating adversarial visual defenses.

An ongoing motion-aware CAPTCHA design investigation is maintained separately and is not represented as a completed contribution in this repository.

---

## References

Sun, G., Fu, Y., Yang, H., Huang, J., Zhang, R., & Wang, H. (2026). *Enhancing the security of large character set CAPTCHAs using transferable adversarial examples.* IEEE Transactions on Dependable and Secure Computing, 23(2), 3898–3915.

The baseline defense discussed in this repository is based on the ACG framework described in the above work. Additional references relevant to adversarial examples, CAPTCHA security and robustness evaluation are documented in the project records.

---

*This repository documents an academic investigation into the evaluation of adversarial machine-learning defenses. Experimental results are specific to the conditions described and should not be interpreted as universal claims about CAPTCHA security.*


# Research records

These notebooks are review records, not turnkey runnable notebooks. Cells for loading inference models, automating model calls, executing solving pipelines, and shell-based attack execution have been removed. Selected result/analysis cells and existing outputs are retained for research review. The original working notebooks are not modified.

For a fully reproducible rerun, the original dataset, model weights, environment and operational evaluation scripts are required and are not included here due to ongoing research.
