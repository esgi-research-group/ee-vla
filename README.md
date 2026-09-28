# Decoupled Early Exits for Task-Dependent Compute Allocation in Flow-Matching VLAs

## Overview
Flow-matching Vision-Language-Action (VLA) models have emerged as a potential solution for generalist robot control, designed by combining a pretrained Vision-Language-Model (VLM) backbone with an action expert that generates continuous robot actions.
While these models exhibit impressive capabilities, due to their very high number of parameters, their computational requirements are often prohibitive for robotics control.
To mitigate these inefficiencies, existing methods predominantly skip VLM backbone layers with early exits or reduce denoising steps, while leaving action expert depth untouched.
We propose a framework that exposes backbone depth $V$, action expert depth $A$, and denoising steps $D$ as three jointly configurable compute axes in a VLA.
Starting from a pretrained VLA, we attach lightweight Exit Transformers (ET) at intermediate depths in both the backbone and the action expert, trained to distil the last layer of the policy into each exit.
Furthermore, we introduce a KV Cache synthesis mechanism that manages the missing keys and values of the skipped backbone layers, allowing the action expert to exit deeper than the backbone.
Finally, we show that the optimal compute budget is task-dependent, with different tasks benefiting from different axes and depths.
Notably, our method does not require training the original policy from scratch, and for each exit, it increases the number of parameters by only 2.1% for SmolVLA and 4.1% for $\pi_{0.5}$.
We validate our approach across two flow-matching VLAs (SmolVLA, $\pi_{0.5}$) and two benchmarks (LIBERO, Meta-World), revealing complementary effects: $V$ and $A$ respectively reduce FLOPs and latency, while $D$ improves both.
Our joint configurations (V,A,D) reduce latency by 79.2% and computation (FLOPs) by 31.8%, while improving mean success rate by 5.6%. 

> [!WARNING]
> The manuscript is under review, and the source code and dataset will be released after publication.

> [!CAUTION]
> Temporary Citation (Preprint) - ArXiv: [https://arxiv.org/abs/2609.29382](https://arxiv.org/abs/2609.29382)
>
> ```bibtex
> @article{izzo2026decoupled,
>  title={Decoupled Early Exits for Task-Dependent Compute Allocation in Flow-Matching VLAs},
>  author={Izzo, Riccardo Andrea and Rubavicius, Rimvydas and Bardaro, Gianluca and Ramamoorthy, Subramanian and Matteucci, Matteo and Suglia, Alessandro},
>  journal={arXiv preprint arXiv:2609.29382},
>  year={2026}
> }
> ```

**Authors**: [Riccardo Andrea Izzo](mailto:riccardo.izzo@mail.polimi.it), [Rimvydas Rubavicius](mailto:rimvydas.rubavicius@ed.ac.uk), [Gianluca Bardaro](mailto:gianluca.bardaro@polimi.it), [Subramanian Ramamoorthy](mailto:s.ramamoorthy@ed.ac.uk), [Matteo Matteucci](mailto:matteo.matteucci@polimi.it) and [Alessandro Suglia](mailto:asuglia@ed.ac.uk)  
**Location**: [**ESGI** (Embodied, Situated and Grounded Interaction)](https://alesuglia.github.io/esgi/), [**AIRLab** (The Artificial Intelligence and Robotics Lab of Politecnico di Milano)](https://airlab.deib.polimi.it/)

