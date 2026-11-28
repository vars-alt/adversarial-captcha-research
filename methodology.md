# Methodology

This study is organized around a reproduction stage, a selected robustness-evaluation stage, and paired residual analysis. The evaluation was performed on a limited synthetic dataset and selected models/settings; it should not be generalized beyond those conditions.

The character-reading metric was computed in the experiment as a position-level and whole-string evaluation. It is not identical to the original defense paper's attack-success definition. The box-localization experiment had a coordinate-convention concern: the clean-input scores were near zero, so those results require caution.

Residual analysis compares paired clean and adversarial images. It is descriptive analysis of the perturbation and depends on the availability of paired inputs.
