<div align="center">

<h1>AffordHarness: Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning</h1>

<p>
  <strong>Xianbin Yang</strong><sup>1,2,3</sup>,
  <strong>Shan Zhang</strong><sup>4</sup>,
  <strong>Yifan Xu</strong><sup>5</sup>,
  <strong>Yaguang Song</strong><sup>1,2,3</sup>,
  <strong>Xiaoshan Yang</strong><sup>1,2,3*</sup>,
  <strong>Changsheng Xu</strong><sup>1,2,3</sup>
</p>

<p>
  <sup>1</sup>State Key Laboratory of Multimodal Artificial Intelligence Systems (MAIS), Institute of Automation, Chinese Academy of Sciences<br/>
  <sup>2</sup>Peng Cheng Laboratory &nbsp;&nbsp;
  <sup>3</sup>School of Artificial Intelligence, University of Chinese Academy of Sciences<br/>
  <sup>4</sup>Adelaide University &nbsp;&nbsp;
  <sup>5</sup>King Abdullah University of Science and Technology (KAUST)<br/>
  <sup>*</sup>Corresponding author
</p>

<p>
  <img src="https://img.shields.io/badge/AAAI-2027-blue?style=flat-square" alt="AAAI 2027"/>
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-orange?style=flat-square" alt="Code Coming Soon"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License: MIT"/>
</p>

</div>

---

> **News**
> - **[2026.12]** Our paper **AffordHarness** has been accepted to **AAAI 2027**!
> - **Code, prompts, and evaluation scripts are coming soon.** We are currently cleaning up and documenting the codebase for public release. Stay tuned!

---

## Overview

<div align="center">
  <img src="overview.png" alt="Overview of AffordHarness" width="95%"/>
</div>

### Abstract

Embodied agents need to locate the fine-grained functional elements that an interaction actually acts on. Given a 3D scene and a natural-language instruction, the model must predict the target affordance region together with its manipulation motion. Existing methods formulate this task as a single-pass (*perception–reasoning–answer*) problem, where all predictions are made from a fixed global observation. When critical fine-grained evidence is distant or visually ambiguous, no amount of additional reasoning can recover information that was never perceived, leading to incorrect affordance localization and manipulation prediction.

We propose **AffordHarness**, a training-free harness that equips a frozen MLLM with the infrastructure for iterative active perception. AffordHarness identifies ambiguous affordance regions (**Self-validation**), actively acquires informative fine-grained observations (**Active Perception**), selects the optimal viewpoint via geometric criteria (**View Grounding**), maintains accumulated observations in working memory, and iteratively updates the belief distribution over affordance regions (**Belief Update**) until a reliable prediction is reached. On **SceneFun3D**, AffordHarness reaches **29.33 mAP** and **23.72 mIoU**, outperforming the previous best published results by **+6.13** and **+4.02** points.

---

## Release Plan (Coming Soon)

- [x] Paper accepted to **AAAI 2027**
- [ ] arXiv preprint link
- [ ] Clean inference code for **AffordHarness** (Qwen3.5-9B / Qwen3.5-27B)
- [ ] Active perception camera routing & geometric view grounding implementation
- [ ] Prompt templates and SceneFun3D evaluation scripts

---

## Citation

If you find our work helpful for your research, please consider citing:

```bibtex
@inproceedings{yang2027affordharness,
  title     = {Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning},
  author    = {Yang, Xianbin and Zhang, Shan and Xu, Yifan and Song, Yaguang and Yang, Xiaoshan and Xu, Changsheng},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

---

## Acknowledgments

This work was supported by the National Natural Science Foundation of China (Grants 62322212, U25B2070, U23A20387, 62632011), the CAS Project for Young Scientists in Basic Research (YSBR-116), and in part by the Major Key Project of PCL under Grant PCL2025A14.

We thank the authors of [SceneFun3D](https://github.com/SceneFun3D/scenefun3d), [Mask3D](https://github.com/JonasSchult/Mask3D), and [AffordBot](https://github.com/hannahwxy/AffordBot) for their open-source datasets and codebases.

---

## Contact

For questions regarding the paper or upcoming code release, please contact `yangxianbin2025@ia.ac.cn` or open an issue in this repository.
