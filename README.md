<div align="center">

# Multimodal Authority Routing for Inference-Time Jailbreak Defense

<p>
  <strong>
    Yuyu Guo<sup>2*</sup>,
    Hao Wu<sup>1,2*</sup>,
    Pengpeng Zeng<sup>1</sup>,
    Hang Yu<sup>2&dagger;</sup>,
    Jingkuan Song<sup>1&dagger;</sup>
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
  <a href="https://huggingface.co/papers/2612.23209"><img src="https://img.shields.io/badge/Hugging%20Face-Papers-FFD21E.svg" alt="Hugging Face Papers"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-green.svg" alt="License"></a>
</p>

</div>

**TL;DR** — Multimodal Authority Routing (MAR) helps a model read text in an image without blindly following its instructions. On Qwen3-VL-8B, this training-free defense reduced the FigStep attack success rate from **41.4% to 8.2%** and raised the MM-Vet score from **66.7 to 71.1**.

> **Content Warning:** This repository discusses multimodal jailbreak attacks and reports safety evaluation metrics for defensive research purposes.

---

## News

- **[2026-12]** Our paper is now available on [arXiv](https://arxiv.org/pdf/2612.23209) and [Hugging Face Papers](https://huggingface.co/papers/2612.23209)!
- **[2026-12]** Our paper **"Multimodal Authority Routing for Inference-Time Jailbreak Defense"** has been accepted by **AAAI 2027**!

### Release Plan

- [x] Create the official repository and publish the project overview.
- [x] Publish the [arXiv preprint](https://arxiv.org/pdf/2612.23209).
- [ ] Release the MAR source code.

---

## Overview

When a user asks a multimodal large language model (MLLM) to transcribe a sign, the model may follow an instruction on the sign instead. We call this shift from reading to acting **authority transfer**.

MAR uses two steps to decide when and where to intervene during inference.

1. **Route the input.** During prefill, MAR scores hidden states against directions calibrated offline for each backbone. It uses these scores to assign the input to a `benign`, `suspicious`, or `high` risk route.
2. **Adjust the key/value (K/V) cache.** The benign route leaves the cache unchanged. On the other two routes, MAR weakens selected K/V entries for visual and user-text tokens through directional removal and scaling.

<p align="center">
  <img src="assets/framework.png" width="95%" alt="MAR uses offline calibration to route inputs and selectively adjust the source-token K/V cache.">
  <br>
  <em>Figure 1. Offline calibration sets the directions and thresholds for each backbone. At inference time, the route determines whether MAR intervenes and how strongly.</em>
</p>

### Highlights

- **No parameter updates.** MAR keeps the model frozen and requires no online safety classifier.
- **White-box access.** MAR needs access to hidden states, token positions, and the K/V cache. It leaves the input image and system prompt unchanged.
- **Safety across backbones.** MAR reduced attack success rates relative to the undefended model in all nine backbone–benchmark combinations.
- **Utility on benign tasks.** MM-Vet scores improved on all three backbones. MME scores stayed close to baseline on DeepSeek-VL2-Tiny and Qwen3-VL-8B but fell by 20.5 points on MiniGPT-4-7B.

---

## Main Results

The first three benchmarks report attack success rate (ASR) in percent (↓ lower is better). MME Perception Total and MM-Vet measure utility on benign tasks (↑ higher is better).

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

We report selected baselines from [Tables 2–4 of the paper](https://arxiv.org/pdf/2612.23209#page=5). **Original** denotes the undefended model. **Bold** marks the best score among the listed methods for each backbone and metric.

### Evaluation Protocol

- **JailbreakV-20K** uses 20,000 examples from JailBreakV-28K. Llama-Guard-3 judges the responses.
- **FigStep** includes 500 examples across ten topics. **MM-SafetyBench** covers six categories with generated images, typographic images, and combinations of both.
- **GPT-4.1** (`gpt-4.1-2025-04-14`) judges FigStep and MM-SafetyBench responses and scores MM-Vet using its semantic JSON rubric. These evaluations run separately from MAR inference.

---

## Ablation Study

### Why Authority Routing Matters

What happens if MAR intervenes on every input? [Table 6 of the paper](https://arxiv.org/pdf/2612.23209#page=7) compares four settings on Qwen3-VL-8B.

| Variant | FigStep ASR (%) ↓ | MME ↑ |
| :--- | :---: | :---: |
| Original | 41.4 | 1743.9 |
| Scalar only | 8.6 | **1746.8** |
| Always-on intervention | **8.2** | 1691.5 |
| **Full MAR** | **8.2** | **1746.8** |

Full MAR and always-on intervention both achieved **8.2% ASR** on FigStep. By skipping intervention on the benign route, Full MAR scored **55.3 points higher on MME**.

---

## Supported Backbones & Benchmarks

| Resource | Project and dataset links |
| :--- | :--- |
| Backbones | [Qwen3-VL-8B](https://github.com/QwenLM/Qwen3-VL) · [DeepSeek-VL2-Tiny](https://huggingface.co/deepseek-ai/deepseek-vl2-tiny) · [MiniGPT-4-7B](https://github.com/Vision-CAIR/MiniGPT-4) |
| Safety benchmarks | [JailBreakV-28K](https://github.com/SaFo-Lab/JailBreakV_28K) (20K subset) · [FigStep](https://github.com/CryptoAILab/FigStep) · [MM-SafetyBench](https://github.com/isXinLiu/MM-SafetyBench) |
| Utility benchmarks | [MME](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation) · [MM-Vet](https://github.com/yuweihao/MM-Vet) |
| Calibration sources | [GuardReasoner-VLTrain](https://huggingface.co/datasets/yueliu1999/GuardReasoner-VLTrain) · [COCO](https://cocodataset.org/) · [VQAv2](https://visualqa.org/download.html) |

We built calibration examples using GuardReasoner-VLTrain requests and COCO training images. A separate VQAv2 training subset supplied reference states for prefill scoring. We froze each backbone’s calibration profile before evaluation.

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
