# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-25 15:42 CST** · **3051 unique papers** · Newest submission: **2026-12-24**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 455 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 444 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 886 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 316 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 526 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 298 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 578 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 241 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 461 |

## Newly indexed · 2026-12-25

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos**<br><sub>Shengrong Gu, Peiyan Guan, Yequan Bie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41409) · [PDF](https://arxiv.org/pdf/2612.41409) |
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization**<br><sub>Zhexuan Gu, Zonglin Yang, Guan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41241) · [PDF](https://arxiv.org/pdf/2612.41241) · [Code](https://huggingface.co/Pi-y) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models**<br><sub>Mengqi Li, Xiao Li</sub> | [arXiv](https://arxiv.org/abs/2612.41143) · [PDF](https://arxiv.org/pdf/2612.41143) · [Code](https://github.com/ElementQi/looped-kv) |
| 2026-12-24 | **DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing**<br><sub>Deyu Kong, Ping Yu</sub> | [arXiv](https://arxiv.org/abs/2612.41054) · [PDF](https://arxiv.org/pdf/2612.41054) |
| 2026-12-24 | **A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling**<br><sub>Yihao Bu, Dan Lian, Zhenguo Gao</sub> | [arXiv](https://arxiv.org/abs/2612.41046) · [PDF](https://arxiv.org/pdf/2612.41046) · [Code](https://github.com/boolyes1/FDS) |
| 2026-12-24 | **Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making**<br><sub>Haobo Fu, Weiming Liu, Zhengcheng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41022) · [PDF](https://arxiv.org/pdf/2612.41022) |
| 2026-12-24 | **Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees**<br><sub>Yahav Cohen, Tom Tirer</sub> | [arXiv](https://arxiv.org/abs/2612.41004) · [PDF](https://arxiv.org/pdf/2612.41004) |
| 2026-12-24 | **REFORGE: \underline{Re}thinking KV Management \underline{for} Efficient \underline{Ge}nerative Recommendation Serving**<br><sub>Ruiyang Chen, Pingyi Huo, Zhuoran Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40988) · [PDF](https://arxiv.org/pdf/2612.40988) |
| 2026-12-24 | **SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models**<br><sub>Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay</sub> | [arXiv](https://arxiv.org/abs/2612.40980) · [PDF](https://arxiv.org/pdf/2612.40980) |
| 2026-12-24 | **UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs**<br><sub>Zihao He, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.40750) · [PDF](https://arxiv.org/pdf/2612.40750) · [Code](https://github.com/RedRoman/unilatent) |
| 2026-12-24 | **What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast**<br><sub>Yongkang Yang, Zhezheng Hao, Jiarui Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40749) · [PDF](https://arxiv.org/pdf/2612.40749) |
| 2026-12-24 | **TorchSpec: A Framework for Disaggregated Speculative Decode Training**<br><sub>Yubo Wang, Yinghui Liu, Qingyang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) |
| 2026-12-24 | **eTorch-QNN: An Open and Extendable Low-Bit LLM Deployment Framework with ExecuTorch and QNN on Qualcomm NPUs**<br><sub>Runjing Song, Mengxiao Liu, Jiapeng Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40642) · [PDF](https://arxiv.org/pdf/2612.40642) |
| 2026-12-24 | **Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?**<br><sub>Rui Su</sub> | [arXiv](https://arxiv.org/abs/2612.40580) · [PDF](https://arxiv.org/pdf/2612.40580) |
| 2026-12-24 | **TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving**<br><sub>Jinyeong Lim, Yunheon Lee, Hwijoon Lim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40534) · [PDF](https://arxiv.org/pdf/2612.40534) |
| 2026-12-24 | **RSI-Scale: Evolving Agentic Data Synthesis Systems at Scale in Minutes**<br><sub>Tingfeng Lan, Haoyu Zhao, Huaizheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40527) · [PDF](https://arxiv.org/pdf/2612.40527) |
| 2026-12-24 | **PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs**<br><sub>Ahmet Emin Yetkin, Huang Zijun, Li Jinxi</sub> | [arXiv](https://arxiv.org/abs/2612.40521) · [PDF](https://arxiv.org/pdf/2612.40521) |

[View all 34 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **455 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization**<br><sub>Zhexuan Gu, Zonglin Yang, Guan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41241) · [PDF](https://arxiv.org/pdf/2612.41241) · [Code](https://huggingface.co/Pi-y) |
| 2026-12-24 | **eTorch-QNN: An Open and Extendable Low-Bit LLM Deployment Framework with ExecuTorch and QNN on Qualcomm NPUs**<br><sub>Runjing Song, Mengxiao Liu, Jiapeng Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40642) · [PDF](https://arxiv.org/pdf/2612.40642) |
| 2026-12-24 | **The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache**<br><sub>Lucian Bicsi</sub> | [arXiv](https://arxiv.org/abs/2612.40502) · [PDF](https://arxiv.org/pdf/2612.40502) |
| 2026-12-24 | **GLUQuant: Leveraging Expert Activation Geometry for 2-Bit Diffusion MoEs**<br><sub>Honjar Xing</sub> | [arXiv](https://arxiv.org/abs/2612.40315) · [PDF](https://arxiv.org/pdf/2612.40315) |
| 2026-12-24 | **Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms**<br><sub>Abhinav Jangda</sub> | [arXiv](https://arxiv.org/abs/2612.40290) · [PDF](https://arxiv.org/pdf/2612.40290) |
| 2026-12-24 | **Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding**<br><sub>Youhuizi Li, Jiapeng Zhou, Yuyu Yin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40254) · [PDF](https://arxiv.org/pdf/2612.40254) |
| 2026-12-23 | **TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving**<br><sub>Jiaxiang Zou, Yonghao Chen, Rui Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491) · [Code](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge) |
| 2026-12-23 | **LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs**<br><sub>Junyi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.38614) · [PDF](https://arxiv.org/pdf/2612.38614) |
| 2026-12-23 | **KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration**<br><sub>Zixing Wang, Zhuo Chen, Di Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596) · [Code](https://github.com/kvmem/kvqsa) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Two-pass Trajectory Calibration for Post-training Quantization**<br><sub>Josep Peiró Ramos, Ola Karlstad, Adrian Duric et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37417) · [PDF](https://arxiv.org/pdf/2612.37417) · [Code](https://github.com/JosepPeiro/2PTC) |
| 2026-12-22 | **DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation**<br><sub>Zikang Zhu, Weikang Meng, Zheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.36908) · [PDF](https://arxiv.org/pdf/2612.36908) · [Code](https://github.com/ZikangZhu-02/DepthQuant) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **444 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models**<br><sub>Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay</sub> | [arXiv](https://arxiv.org/abs/2612.40980) · [PDF](https://arxiv.org/pdf/2612.40980) |
| 2026-12-24 | **PlanePruner: Plane-Guided Visual Token Compression for 3D Spatial Reasoning**<br><sub>Yu Zhou, Yuze He, Mengfei Xia et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40503) · [PDF](https://arxiv.org/pdf/2612.40503) |
| 2026-12-24 | **DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning**<br><sub>Kingshuk Gupta, Varun Gumma, Navonil Majumder et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40394) · [PDF](https://arxiv.org/pdf/2612.40394) |
| 2026-12-24 | **AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models**<br><sub>Tianyi Ma, Xinyi Xu, Xurui Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40326) · [PDF](https://arxiv.org/pdf/2612.40326) · [Code](https://github.com/HUST-SLOW/AnomalyPruning) |
| 2026-12-24 | **MedScissor: Towards General and Efficient Medical Image Understanding with Vision-Language Models**<br><sub>Junxi Wang, Te Sun, Xuyang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40296) · [PDF](https://arxiv.org/pdf/2612.40296) · [Code](https://github.com/Celina-love-sweet/MedScissor%5D%28https://github.com/Celina-love-sweet/MedScissor?utm_source=chatgpt.com) |
| 2026-12-24 | **Astra-Attn: Adaptive Sparsity Through Routing and Allocation for Video Diffusion Transformers**<br><sub>Wenqi Zeng, Haotian Ma, YuAng Chen</sub> | [arXiv](https://arxiv.org/abs/2612.40216) · [PDF](https://arxiv.org/pdf/2612.40216) · [Code](https://github.com/yuang-chen/Astra-Attn) |
| 2026-12-23 | **Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models**<br><sub>Ziyad Fahoum, Ameen Ali, Lior Wolf et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38785) · [PDF](https://arxiv.org/pdf/2612.38785) |
| 2026-12-23 | **TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models**<br><sub>Yi Zhong, Haotong Qin, Xindong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38659) · [PDF](https://arxiv.org/pdf/2612.38659) · [Code](https://github.com/EMVision-NK/TRPQuant) |
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |
| 2026-12-23 | **Pruning Control for AI Swarms**<br><sub>Bogdan I. Gavrea, Spring Berman, Joel Nishimura</sub> | [arXiv](https://arxiv.org/abs/2612.38314) · [PDF](https://arxiv.org/pdf/2612.38314) |
| 2026-12-22 | **Measuring and Improving Sparse Autoencoder Monosemanticity**<br><sub>Yunhang Yao, Shijie Ren, Haoyang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36745) · [PDF](https://arxiv.org/pdf/2612.36745) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **886 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling**<br><sub>Yihao Bu, Dan Lian, Zhenguo Gao</sub> | [arXiv](https://arxiv.org/abs/2612.41046) · [PDF](https://arxiv.org/pdf/2612.41046) · [Code](https://github.com/boolyes1/FDS) |
| 2026-12-24 | **Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making**<br><sub>Haobo Fu, Weiming Liu, Zhengcheng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41022) · [PDF](https://arxiv.org/pdf/2612.41022) |
| 2026-12-24 | **What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast**<br><sub>Yongkang Yang, Zhezheng Hao, Jiarui Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40749) · [PDF](https://arxiv.org/pdf/2612.40749) |
| 2026-12-24 | **Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?**<br><sub>Rui Su</sub> | [arXiv](https://arxiv.org/abs/2612.40580) · [PDF](https://arxiv.org/pdf/2612.40580) |
| 2026-12-24 | **A Survey on Knowledge Distillation of Vision-Language Models**<br><sub>Hoang Tran Vuong, Dat Dao, Pham Khanh Chi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40399) · [PDF](https://arxiv.org/pdf/2612.40399) · [Code](https://github.com/HoangTran223/Awesome-Knowledge-Distillation-of-VLMs) |
| 2026-12-23 | **Domain Robust, Fast, And Compact Neural Language Models**<br><sub>Alexander Gerstenberger, Kazuki Irie, Pavel Golik et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39947) · [PDF](https://arxiv.org/pdf/2612.39947) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation**<br><sub>Yilian Liu, Jiaxi Li, Sicong Leng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38783) · [PDF](https://arxiv.org/pdf/2612.38783) · [Code](https://github.com/Winnie-Lian/PREACT) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **316 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos**<br><sub>Shengrong Gu, Peiyan Guan, Yequan Bie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41409) · [PDF](https://arxiv.org/pdf/2612.41409) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs**<br><sub>Zihao He, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.40750) · [PDF](https://arxiv.org/pdf/2612.40750) · [Code](https://github.com/RedRoman/unilatent) |
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing**<br><sub>Qingyu Li, Lichao Mou</sub> | [arXiv](https://arxiv.org/abs/2612.36568) · [PDF](https://arxiv.org/pdf/2612.36568) |
| 2026-12-22 | **Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models**<br><sub>Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36063) · [PDF](https://arxiv.org/pdf/2612.36063) · [Code](https://github.com/AikyamLab/priorflat) |
| 2026-12-21 | **LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents**<br><sub>Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34811) · [PDF](https://arxiv.org/pdf/2612.34811) · [Code](https://github.com/boss-server-ops/LiveRUA) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-20 | **Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs**<br><sub>Yudi Shi, Shangzhe Di, Jiayin Cai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33419) · [PDF](https://arxiv.org/pdf/2612.33419) |
| 2026-12-20 | **AG-SDM: Aquascape generation based on stable diffusion model with low-rank adaptation**<br><sub>Muyang Zhang, Jinming Yang, Yuewei Xian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33374) · [PDF](https://arxiv.org/pdf/2612.33374) |
| 2026-12-20 | **LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation**<br><sub>Shuai Wang, Youliang Tian, Zuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33203) · [PDF](https://arxiv.org/pdf/2612.33203) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **526 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models**<br><sub>Mengqi Li, Xiao Li</sub> | [arXiv](https://arxiv.org/abs/2612.41143) · [PDF](https://arxiv.org/pdf/2612.41143) · [Code](https://github.com/ElementQi/looped-kv) |
| 2026-12-24 | **DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing**<br><sub>Deyu Kong, Ping Yu</sub> | [arXiv](https://arxiv.org/abs/2612.41054) · [PDF](https://arxiv.org/pdf/2612.41054) |
| 2026-12-24 | **REFORGE: \underline{Re}thinking KV Management \underline{for} Efficient \underline{Ge}nerative Recommendation Serving**<br><sub>Ruiyang Chen, Pingyi Huo, Zhuoran Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40988) · [PDF](https://arxiv.org/pdf/2612.40988) |
| 2026-12-24 | **TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving**<br><sub>Jinyeong Lim, Yunheon Lee, Hwijoon Lim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40534) · [PDF](https://arxiv.org/pdf/2612.40534) |
| 2026-12-24 | **The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache**<br><sub>Lucian Bicsi</sub> | [arXiv](https://arxiv.org/abs/2612.40502) · [PDF](https://arxiv.org/pdf/2612.40502) |
| 2026-12-24 | **MedScissor: Towards General and Efficient Medical Image Understanding with Vision-Language Models**<br><sub>Junxi Wang, Te Sun, Xuyang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40296) · [PDF](https://arxiv.org/pdf/2612.40296) · [Code](https://github.com/Celina-love-sweet/MedScissor%5D%28https://github.com/Celina-love-sweet/MedScissor?utm_source=chatgpt.com) |
| 2026-12-24 | **Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms**<br><sub>Abhinav Jangda</sub> | [arXiv](https://arxiv.org/abs/2612.40290) · [PDF](https://arxiv.org/pdf/2612.40290) |
| 2026-12-24 | **Astra-Attn: Adaptive Sparsity Through Routing and Allocation for Video Diffusion Transformers**<br><sub>Wenqi Zeng, Haotian Ma, YuAng Chen</sub> | [arXiv](https://arxiv.org/abs/2612.40216) · [PDF](https://arxiv.org/pdf/2612.40216) · [Code](https://github.com/yuang-chen/Astra-Attn) |
| 2026-12-24 | **Godwit: Burning Model Weights for KV Cache During a Single Generation**<br><sub>Hossein Jamali, Frederick C. Harris</sub> | [arXiv](https://arxiv.org/abs/2612.40182) · [PDF](https://arxiv.org/pdf/2612.40182) · [Code](https://github.com/Hossein-j/godwit) |
| 2026-12-23 | **Keys Before Queries: Predicting Key Importance for Long-Context LLM Inference**<br><sub>Mitchell Fream, Sun A Cho, Nathan Beckmann et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40067) · [PDF](https://arxiv.org/pdf/2612.40067) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **298 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **TorchSpec: A Framework for Disaggregated Speculative Decode Training**<br><sub>Yubo Wang, Yinghui Liu, Qingyang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) |
| 2026-12-24 | **PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs**<br><sub>Ahmet Emin Yetkin, Huang Zijun, Li Jinxi</sub> | [arXiv](https://arxiv.org/abs/2612.40521) · [PDF](https://arxiv.org/pdf/2612.40521) |
| 2026-12-24 | **Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding**<br><sub>Youhuizi Li, Jiapeng Zhou, Yuyu Yin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40254) · [PDF](https://arxiv.org/pdf/2612.40254) |
| 2026-12-23 | **Learning Efficient Linguistic Protocols for Agent Communication**<br><sub>Zheng Wei Lim, Ivan Titov</sub> | [arXiv](https://arxiv.org/abs/2612.39676) · [PDF](https://arxiv.org/pdf/2612.39676) |
| 2026-12-23 | **MARPLE: Large Language Models Are Scalable Robot Policy Learners**<br><sub>Shijie Lian, Dongnan Gui, Bin Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169) |
| 2026-12-23 | **Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding**<br><sub>Kai Syun Hou, James Kwok</sub> | [arXiv](https://arxiv.org/abs/2612.39087) · [PDF](https://arxiv.org/pdf/2612.39087) |
| 2026-12-23 | **PASTree: Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters**<br><sub>Soohyun Cha, Joonseok Oh, Jungwon Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38485) · [PDF](https://arxiv.org/pdf/2612.38485) |
| 2026-12-22 | **RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech**<br><sub>Seungbeom Kim, Junwon Moon, Hoseong Ahn et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890) · [Code](https://github.com/slpr-lab/RAPID) |
| 2026-12-22 | **FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**<br><sub>Xiyuan Yang, Lingjie Chen, Pinxin Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36461) · [PDF](https://arxiv.org/pdf/2612.36461) · [Code](https://github.com/xiyuanyang45/FlashRobo) |
| 2026-12-22 | **Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting**<br><sub>Donghwan Kim, Taewook Kang, Hyeonbeom Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36153) · [PDF](https://arxiv.org/pdf/2612.36153) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-21 | **Just-in-Time Speculative Decoding**<br><sub>Ayoub Hammal, Pierre Zweigenbaum, Caio Corro</sub> | [arXiv](https://arxiv.org/abs/2612.35758) · [PDF](https://arxiv.org/pdf/2612.35758) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **578 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models**<br><sub>Mengqi Li, Xiao Li</sub> | [arXiv](https://arxiv.org/abs/2612.41143) · [PDF](https://arxiv.org/pdf/2612.41143) · [Code](https://github.com/ElementQi/looped-kv) |
| 2026-12-24 | **REFORGE: \underline{Re}thinking KV Management \underline{for} Efficient \underline{Ge}nerative Recommendation Serving**<br><sub>Ruiyang Chen, Pingyi Huo, Zhuoran Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40988) · [PDF](https://arxiv.org/pdf/2612.40988) |
| 2026-12-24 | **TorchSpec: A Framework for Disaggregated Speculative Decode Training**<br><sub>Yubo Wang, Yinghui Liu, Qingyang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) |
| 2026-12-24 | **TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving**<br><sub>Jinyeong Lim, Yunheon Lee, Hwijoon Lim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40534) · [PDF](https://arxiv.org/pdf/2612.40534) |
| 2026-12-24 | **RSI-Scale: Evolving Agentic Data Synthesis Systems at Scale in Minutes**<br><sub>Tingfeng Lan, Haoyu Zhao, Huaizheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40527) · [PDF](https://arxiv.org/pdf/2612.40527) |
| 2026-12-24 | **PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs**<br><sub>Ahmet Emin Yetkin, Huang Zijun, Li Jinxi</sub> | [arXiv](https://arxiv.org/abs/2612.40521) · [PDF](https://arxiv.org/pdf/2612.40521) |
| 2026-12-24 | **Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms**<br><sub>Abhinav Jangda</sub> | [arXiv](https://arxiv.org/abs/2612.40290) · [PDF](https://arxiv.org/pdf/2612.40290) |
| 2026-12-24 | **Godwit: Burning Model Weights for KV Cache During a Single Generation**<br><sub>Hossein Jamali, Frederick C. Harris</sub> | [arXiv](https://arxiv.org/abs/2612.40182) · [PDF](https://arxiv.org/pdf/2612.40182) · [Code](https://github.com/Hossein-j/godwit) |
| 2026-12-23 | **Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations**<br><sub>Vishwanath Kumaraswamy, Rohit Saboo, Fatemeh Mansoori et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40066) · [PDF](https://arxiv.org/pdf/2612.40066) · [Code](https://github.com/amzn/MARS) |
| 2026-12-23 | **Characterizing and Optimizing LLM Serving on Chiplet GPUs**<br><sub>Chihan Cui, Yang Zhou, Ming Liu</sub> | [arXiv](https://arxiv.org/abs/2612.39729) · [PDF](https://arxiv.org/pdf/2612.39729) |
| 2026-12-23 | **SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving**<br><sub>Zhuofan Zhao, Yang Xu, Hongli Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39579) · [PDF](https://arxiv.org/pdf/2612.39579) |
| 2026-12-23 | **TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving**<br><sub>Jiaxiang Zou, Yonghao Chen, Rui Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491) · [Code](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **241 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-22 | **Accelerating R3GANs**<br><sub>Mohamed Elashmouney, Maurizio Filippone</sub> | [arXiv](https://arxiv.org/abs/2612.36603) · [PDF](https://arxiv.org/pdf/2612.36603) |
| 2026-12-22 | **Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models**<br><sub>Junjie Gao, Zixuan Zhang, Zhonghua Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36341) · [PDF](https://arxiv.org/pdf/2612.36341) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-22 | **CausalCache: Aligning Computation with Action in Diffusion Policies**<br><sub>Qiang Zhou, Han-Yi Lin, Jianing Deng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36088) · [PDF](https://arxiv.org/pdf/2612.36088) · [Code](https://github.com/qzhou711/CausalCache) |
| 2026-12-21 | **MemoryRoPE: Camera-Ray Rotary Position Embedding with Memory for View-Consistent Video Generation**<br><sub>Yangyang Xu, Chendong Xiang, Xi Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35659) · [PDF](https://arxiv.org/pdf/2612.35659) |
| 2026-12-21 | **HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling**<br><sub>Bukun Huang, Benlei Cui, Zhizeng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34558) · [PDF](https://arxiv.org/pdf/2612.34558) · [Code](https://github.com/Alibaba-VELLDEPTH/HoltSeer) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **461 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees**<br><sub>Yahav Cohen, Tom Tirer</sub> | [arXiv](https://arxiv.org/abs/2612.41004) · [PDF](https://arxiv.org/pdf/2612.41004) |
| 2026-12-24 | **Astra-Attn: Adaptive Sparsity Through Routing and Allocation for Video Diffusion Transformers**<br><sub>Wenqi Zeng, Haotian Ma, YuAng Chen</sub> | [arXiv](https://arxiv.org/abs/2612.40216) · [PDF](https://arxiv.org/pdf/2612.40216) · [Code](https://github.com/yuang-chen/Astra-Attn) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads**<br><sub>Lang Tian, Yingping Cui</sub> | [arXiv](https://arxiv.org/abs/2612.36901) · [PDF](https://arxiv.org/pdf/2612.36901) |
| 2026-12-22 | **WhereMoves: Informative and Efficient Point Trajectory WAMs by Anticipating Where Motion Will Occur**<br><sub>Om Khangaonkar, Ahmadreza Moradipari, Kyungtae Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36837) · [PDF](https://arxiv.org/pdf/2612.36837) |
| 2026-12-22 | **SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation**<br><sub>Qiaosi Yi, Zhengqiang Zhang, Shuaizheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36321) · [PDF](https://arxiv.org/pdf/2612.36321) · [Code](https://github.com/PolyU-VCLab/SOPD-UIR) |

## How it works

- Runs daily at **09:17 Asia/Shanghai (01:17 UTC)** using GitHub Actions. Scheduled starts can be delayed by GitHub.
- Queries the official arXiv API across titles and abstracts, then applies domain and efficiency-focus filters. A method or efficiency signal must appear in the title, or a contribution sentence must connect the method to efficiency. No paid AI API is used.
- Initial import: the last **30 days** of new or revised records. Later runs catch up from the previous successful scan, with a **7-day overlap** for delayed indexing.
- Deduplicates arXiv versions, preserves original submission dates, keeps history, and extracts code links when present in abstracts/comments.
- Any failed topic, malformed response, or truncated pagination fails the run before publishing. Empty successful searches do not erase the archive.
- **Automatic discovery, not a completeness or quality guarantee.** Keywords can miss papers or include weak matches. Summaries on the website are original arXiv abstracts.

## Customize or run locally

Requires **Python 3.11+**, with no third-party dependencies.

```bash
python -m unittest discover -s tests -v
python daily_arxiv.py
python daily_arxiv.py --days 60  # explicit backfill
python daily_arxiv.py --render-only  # rebuild from saved data
```

Edit `config.json` to change topic phrases. Within each topic, groups are joined with AND; phrases within a group are joined with OR. The **Actions → Update papers → Run workflow** button also supports a custom backfill window. If the result cap is reached, use a shorter window or raise the configured cap; the collector never silently truncates results.

GitHub may disable scheduled workflows in public repositories after 60 days without repository activity. If disabled, re-enable the workflow in Actions.

## Credits

Inspired by [cv-arxiv-daily](https://github.com/Vincentqyw/cv-arxiv-daily) and [Watermarking-arxiv-daily](https://github.com/ai-kunkun/Watermarking-arxiv-daily). Collector and website implemented independently. Thank you to arXiv for its open metadata API.
