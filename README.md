# DARE-CASSFuse
@article{XU2027117421,
title = {DARE–CASSFuse: Depth-aware antisymmetric residual exchange with convolution-augmented state-space modeling for medical image fusion},
journal = {Knowledge-Based Systems},
volume = {357},
pages = {117421},
year = {2027},
issn = {0950-7051},
doi = {https://doi.org/10.1016/j.knosys.2026.117421},
url = {https://www.sciencedirect.com/science/article/pii/S0950705126021477},
author = {Zhengyuan Xu and Rundong Wang and Zhihang Yu and Bin Shu and Bing Chu and Yu Wang and Yanwen Zhang and Rui He},
keywords = {Medical image fusion, State-space modeling, Antisymmetric exchange, Edge guidance, Unsupervised learning},
abstract = {Multimodal medical image fusion requires the ability to reconcile functional activity and anatomical structure while preserving local boundaries, modeling long-range context and regulating cross-modal interaction. We present DARE–CASSFuse, an unsupervised fusion network with depth-aware antisymmetric residual exchange (DARE) and multilevel edge-guided convolution-augmented state-space (CASS) modeling. CASS injects spatially aligned edge priors into corresponding feature levels, coordinating local structural encoding with long-range contextual modeling. DARE builds modality-specific innovations by evolving features from shallow to deep, and estimates a common antisymmetric transport field from directional differences and symmetric contextual evidence. This field generates equal and opposite residual updates channel-wise preserving the element-wise sum of the paired anchored latent features at the DARE output. PET–MRI experiments demonstrate that DARE–CASSFuse maintains function-related intensity distributions, as well as anatomical structures, tissue boundaries, and local details. Ablation studies systematically evaluate the contributions of the core components and key mechanisms of DARE–CASSFuse to fusion performance. Controlled robustness experiments examine the performance of DARE–CASSFuse under modality-specific noise, intensity variations, and spatial perturbations. The task-specific evaluations on SPECT–MRI and GFP–PC evaluate its applicability to other fusion settings, and segmentation experiments on the BraTS19 dataset support the utility of the fused images for downstream brain tumor segmentation. To summarize, the proposed multilevel structural guidance and local–global modeling with depth-aware antisymmetric feature interaction can achieve a trade-off between functional saliency, anatomical structure, and complementary information retention on the tested fusion tasks, and can also generate fused representations beneficial for downstream medical image analysis. The source code can be found at https://github.com/xuzywnmc/DARE-CASSFuse.}
}
## Project Status

🚧 **This repository is currently under construction.**

The source code, pretrained models, and detailed documentation are being prepared and will be made available progressively.

Thank you for your interest and patience.
