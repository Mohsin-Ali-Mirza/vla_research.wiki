# Technical Report: Evaluation of Vision-Language-Action (VLA) Models for Simulation-to-Real (Sim-to-Real) Robotic Manipulation

| Core Track | Wiki Section |
| :--- | :--- |
| **Foundational & Contextual Knowledge** <br> *(Sections 1–4)* | [[1. Understanding Vision‐Language‐Action (VLA) Models]] |
| | [[2. The Shared Ecosystem: Frameworks and Datasets]] |
| | [[3. Taxonomy of Physical Robot Morphologies]] |
| | [[4. Machine Learning Paradigms and Pitfalls]] |
| **Evaluations & Experimental Findings** <br> *(Sections 5–6)* | [[5.1 Nvidia GR00T]] |
| | [[5.2 OpenVLA]] |
| | [[5.3 UnifoLM‐VLA]] |
| | [[5.4 SmolVLA]] |
| | [[5.5 OpenARM]] |
| | [[6. Conclusions and Final Remarks]] |
| **References** | [[7. References]] |

## Project Abstract

This research evaluates four prominent Vision-Language-Action (VLA) models (**NVIDIA GR00T-N1.7, OpenVLA, UnifoLM-VLA, and SmolVLA**) across a spectrum of parameter sizes ($500\text{M}$ to $7\text{B}$).

My findings reveal three critical insights into the current state of embodied AI:

* **The Shortcut Learning Paradox:** Increasing model size improves success rates under rigid, repetitive laboratory conditions, but it fails to create true visual-spatial generalization. Instead of learning to dynamically track objects, the networks find a mathematical shortcut: they map text instructions directly to static coordinate grids memorized during training. If an object is moved slightly, the policy collapses, and the robot blindly targets empty space.
* **The Zero-Shot Fallacy:** True out-of-the-box deployment does not exist. Testing raw, un-tuned baseline checkpoints across all model sizes consistently resulted in an absolute **$0.0\%$ success rate**. Public base weights have zero innate alignment with the specific motor control spaces, camera angles, or lighting profiles of a new environment, making localized fine-tuning a non-negotiable requirement.
* **Industrial Bottlenecks vs. ML-Native Frontiers:** Traditional, closed industrial platforms (like the Kinova Gen3) lack modern machine learning wrappers, requiring high-overhead custom software adapters. Conversely, low-cost, ML-native hardware platforms (like OpenARM and the SO-100) seamlessly integrate with AI pipelines and support direct data collection via spatial VR teleoperation.

**Core Conclusion:** Solving the generalization crisis in robotics requires a shift in focus. We must stop chasing raw model parameters and instead focus on building procedural data-collection pipelines that use heavy visual domain randomization during fine-tuning.