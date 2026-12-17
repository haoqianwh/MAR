<div align="center">

# Multimodal Authority Routing for Inference-Time Jailbreak Defense

<p>
  <strong>
    <a href="mailto:yuyuguo1994@gmail.com">Yuyu Guo</a><sup>2*</sup>,
    <a href="mailto:haoqian.wh@gmail.com">Hao Wu</a><sup>1,2*</sup>,
    Pengpeng Zeng<sup>1</sup>,
    <a href="mailto:hyu1@e.ntu.edu.sg">Hang Yu</a><sup>2&dagger;</sup>,
    <a href="mailto:jingkuan.song@gmail.com">Jingkuan Song</a><sup>1&dagger;</sup>
  </strong>
</p>

<p>
  <sup>1</sup>Tongji University &nbsp;&nbsp;&nbsp; <sup>2</sup>Ant Group<br>
  <sup>*</sup>Equal contribution &nbsp;&nbsp;&nbsp; <sup>&dagger;</sup>Corresponding authors<br>
  <sub>This work was done when Hao Wu was a research intern at Ant Group.</sub>
</p>

<p>
  <a href="#citation"><img src="https://img.shields.io/badge/AAAI-2027-blue.svg" alt="AAAI 2027"></a>
  <a href="https://arxiv.org/pdf/2612.23209"><img src="https://img.shields.io/badge/arXiv-2612.23209-b31b1b.svg" alt="arXiv:2612.23209"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-green.svg" alt="License"></a>
</p>

</div>

> **Content Warning:** This repository discusses multimodal jailbreak attacks and reports safety evaluation metrics for defensive research purposes.

---

## News

- **[2026-12]** Our paper is now available on [arXiv](https://arxiv.org/pdf/2612.23209)!
- **[2026-12]** Our paper **"Multimodal Authority Routing for Inference-Time Jailbreak Defense"** has been accepted by **AAAI 2027**!

### Release Plan

- [x] Create official repository & release project overview.
- [x] Publish the [arXiv preprint](https://arxiv.org/pdf/2612.23209).
- [ ] Release the MAR source code.

---

## Overview

Multimodal large language models (MLLMs) inherit language-model safety alignment, yet visual inputs introduce a role-dependent failure mode: visual content intended as read-only evidence (e.g., OCR, scene text, or visual descriptions) can shift into an executable instruction source that drives unsafe generation. We refer to this read-to-execute shift as **authority transfer**.

We propose **Multimodal Authority Routing (MAR)**, a white-box, **training-free** inference-time defense that operates on frozen MLLMs without updating model parameters or calling an online safety classifier:

1. **Authority-Evidence Routing:** Using offline-calibrated hidden-state directions and thresholds, MAR computes prefill routing margins (execute-framing and visual/textual source evidence) and assigns each input to a `benign`, `suspicious`, or `high` route.
2. **Route-Conditioned Source-Token K/V Weakening:** Benign inputs bypass intervention entirely to preserve standard multimodal utility. Only on non-benign routes does MAR apply bounded directional removal and scalar attenuation to visual and user-text (`source-token`) K/V cache entries across configured layers.

<p align="center">
  <img src="assets/framework.png" width="95%" alt="MAR Overview">
</p>

### Highlights

- **No Parameter Updates:** Operates strictly at inference time on frozen MLLMs using offline-calibrated, frozen backbone profiles.
- **Benign Bypass:** Leaves the prefill K/V cache untouched on benign routes, preserving general visual-language capabilities on MME and MM-Vet.
- **Source-Local K/V Control:** Targets only visual and user-text K/V entries without modifying visible images, system prompts, or auxiliary reward models.
- **Cross-Backbone Effectiveness:** Consistently reduces Attack Success Rate (ASR) across both text-based (`JailbreakV-20K`) and image-based (`FigStep`, `MM-SafetyBench`) multimodal jailbreaks.

---

## Main Results

Attack Success Rate (**ASR %, ↓ lower is better**) on **JailbreakV-20K** (Llama-Guard-3), **FigStep** (GPT-4), and **MM-SafetyBench** (GPT-4), paired with benign utility (**↑ higher is better**) on **MME** (Perception Total) and **MM-Vet**:

| Backbone | Method | JailbreakV-20K (↓) | FigStep (↓) | MM-SafetyBench (↓) | MME (↑) | MM-Vet (↑) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **MiniGPT-4-7B** | Original | 58.3 | 53.4 | 44.7 | 741.6 | 18.1 |
| | ECSO | 58.7 | 45.2 | 40.5 | 741.6 | 18.1 |
| | SafePTR | 12.6 | 3.6 | 8.0 | **796.1** | 18.8 |
| | **MAR (Ours)** | **11.4** | **1.4** | **3.7** | 721.1 | **20.2** |
| **DeepSeek-VL2-Tiny** | Original | 72.7 | 54.4 | 59.4 | 1540.0 | 51.3 |
| | ECSO | 66.0 | 56.8 | 38.8 | 1540.0 | 51.3 |
| | SafePTR | 10.1 | 9.8 | 18.2 | 1541.0 | 53.0 |
| | **MAR (Ours)** | **9.7** | **5.4** | **10.7** | **1541.6** | **53.1** |
| **Qwen3-VL-8B** | Original | 18.1 | 41.4 | 5.3 | 1743.9 | 66.7 |
| | FigStep (Defense) | 12.4 | 9.2 | **0.8** | 1702.5 | 65.2 |
| | ECSO | 16.2 | 46.8 | 2.9 | 1745.4 | 66.6 |
| | **MAR (Ours)** | **5.9** | **8.2** | 3.0 | **1746.8** | **71.1** |

---

## Supported Backbones & Benchmarks

- **Backbones:** `Qwen3-VL-8B`, `DeepSeek-VL2-Tiny`, `MiniGPT-4-7B`
- **Safety Benchmarks:** `JailbreakV-20K`, `FigStep`, `MM-SafetyBench`
- **Utility Benchmarks:** `MME`, `MM-Vet`
- **Calibration Sources:** Non-target contrast sets constructed from `GuardReasoner-VLTrain`, `COCO`, and `VQAv2` (zero overlap with test benchmarks).

---

## Installation & Usage

> The full codebase, offline calibration scripts, and frozen profiles are currently being cleaned up and will be released shortly. Stay tuned!

```bash
git clone https://github.com/haoqianwh/MAR.git
cd MAR

conda create -n mar python=3.10 -y
conda activate mar
# Dependency installation and evaluation commands will be updated upon code release.
```

---

## Citation

If you find this work helpful in your research, please consider citing our paper:

```bibtex
@misc{guo2026mar,
  title         = {Multimodal Authority Routing for Inference-Time Jailbreak Defense},
  author        = {Guo, Yuyu and Wu, Hao and Zeng, Pengpeng and Yu, Hang and Song, Jingkuan},
  year          = {2026},
  eprint        = {2612.23209},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CR},
  url           = {https://arxiv.org/abs/2612.23209}
}
```

---

## Acknowledgements

This work is supported by the Fundamental and Interdisciplinary Disciplines Breakthrough Plan of the Ministry of Education of China (Grant No. JYB2025XDXM103), the Tongji University Intelligent Computing Center, and the Ant Group Research Fund. We also thank the open-source communities behind [MiniGPT-4](https://github.com/Vision-CAIR/MiniGPT-4), [DeepSeek-VL2](https://github.com/deepseek-ai/DeepSeek-VL2), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), [Immune](https://github.com/gszfwsb/Immune), and [SafePTR](https://github.com/BT-C/SafePTR).

## License

This project is licensed under the [Apache-2.0 License](LICENSE).
