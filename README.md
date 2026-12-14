# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-14 23:43 CST** · **2642 unique papers** · Newest submission: **2026-12-11**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 399 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 382 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 787 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 278 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 446 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 241 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 476 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 214 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 409 |

## Newly indexed · 2026-12-14

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |
| 2026-12-11 | **There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching**<br><sub>Krishna Srikar Durbha, Shashank Gupta, Alan C. Bovik</sub> | [arXiv](https://arxiv.org/abs/2612.18933) · [PDF](https://arxiv.org/pdf/2612.18933) |
| 2026-12-11 | **AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation**<br><sub>Weiying Zheng, Pengxin Guo, Zhiqi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18712) · [PDF](https://arxiv.org/pdf/2612.18712) |
| 2026-12-11 | **Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models**<br><sub>Gennaro Gala, Johannes C. Thiele, Xin Wang</sub> | [arXiv](https://arxiv.org/abs/2612.18699) · [PDF](https://arxiv.org/pdf/2612.18699) |
| 2026-12-11 | **FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels**<br><sub>Hongyang He, Xinyuan Song, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18687) · [PDF](https://arxiv.org/pdf/2612.18687) |
| 2026-12-11 | **SLA: Sample- and Layer-Adaptive Acceleration for Multimodal In-Context Learning Models**<br><sub>Wenbo Li, Ji Ma, Wei Suo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18674) · [PDF](https://arxiv.org/pdf/2612.18674) |
| 2026-12-11 | **From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars**<br><sub>Andrija Petrović, Miloš Milićević, Emilija Stevanović et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18661) · [PDF](https://arxiv.org/pdf/2612.18661) |
| 2026-12-11 | **DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation**<br><sub>Xiaoxi Liang, Yishan Huang, Jiasheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18615) · [PDF](https://arxiv.org/pdf/2612.18615) · [Code](https://github.com/shawksliang/DECODE) |
| 2026-12-11 | **How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding**<br><sub>Chang Han, Yijie Hu, Wenhan Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18604) · [PDF](https://arxiv.org/pdf/2612.18604) |
| 2026-12-11 | **ResGate: A Category Firewall for Selectively Serving Abliterated Language Models**<br><sub>Kai Ni, Jiaming Li</sub> | [arXiv](https://arxiv.org/abs/2612.18498) · [PDF](https://arxiv.org/pdf/2612.18498) |
| 2026-12-11 | **Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses**<br><sub>Bowen Wang, Diyou Shen, Chi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18491) · [PDF](https://arxiv.org/pdf/2612.18491) |
| 2026-12-11 | **From Tokens to Physical Evidence: Query-Aware Visual Compression for Efficient 3D-VLMs**<br><sub>Mu Qiao, Jie Yin, Yunzhi Zhuge et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18487) · [PDF](https://arxiv.org/pdf/2612.18487) |
| 2026-12-11 | **TailKeep: Query-Agnostic Visual KV-Cache Compression via Spectral-Tail Selection**<br><sub>George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis</sub> | [arXiv](https://arxiv.org/abs/2612.18394) · [PDF](https://arxiv.org/pdf/2612.18394) · [Code](https://github.com/gpavlid/TailKeep) |
| 2026-12-11 | **ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection**<br><sub>Guangpin Tao, Kangxin Yin, Shirong Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18297) · [PDF](https://arxiv.org/pdf/2612.18297) |
| 2026-12-11 | **Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL**<br><sub>Lejs Behric</sub> | [arXiv](https://arxiv.org/abs/2612.18291) · [PDF](https://arxiv.org/pdf/2612.18291) |
| 2026-12-11 | **Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression**<br><sub>Lixinran Tang, Wenxuan Zhou, Zhihao Qu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18227) · [PDF](https://arxiv.org/pdf/2612.18227) |
| 2026-12-11 | **RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving**<br><sub>Juntong Wu, Junyi Chen, Yifei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18163) · [PDF](https://arxiv.org/pdf/2612.18163) |
| 2026-12-11 | **Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding**<br><sub>Juntao Jiang, Wenqi Zhong, Guangyu Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18150) · [PDF](https://arxiv.org/pdf/2612.18150) |
| 2026-12-11 | **Unison: Unifying Weight Synchronization and Weight Offloading for LLM RL Post-Training via CXL Memory Pool**<br><sub>Xi Wang, Yizhuo Liang, Taeyoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18092) · [PDF](https://arxiv.org/pdf/2612.18092) |
| 2026-12-11 | **Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision**<br><sub>Tianle Zhou, Yang Zhang, Tianyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18060) · [PDF](https://arxiv.org/pdf/2612.18060) |

[View all 33 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **399 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models**<br><sub>Gennaro Gala, Johannes C. Thiele, Xin Wang</sub> | [arXiv](https://arxiv.org/abs/2612.18699) · [PDF](https://arxiv.org/pdf/2612.18699) |
| 2026-12-11 | **Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses**<br><sub>Bowen Wang, Diyou Shen, Chi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18491) · [PDF](https://arxiv.org/pdf/2612.18491) |
| 2026-12-11 | **Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL**<br><sub>Lejs Behric</sub> | [arXiv](https://arxiv.org/abs/2612.18291) · [PDF](https://arxiv.org/pdf/2612.18291) |
| 2026-12-11 | **Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression**<br><sub>Lixinran Tang, Wenxuan Zhou, Zhihao Qu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18227) · [PDF](https://arxiv.org/pdf/2612.18227) |
| 2026-12-11 | **QuantEL: Quantization-Informed Activation Editing Localization for Hallucination Mitigation in Quantized LLMs**<br><sub>Tianbo Wang, Lingyan Meng, Yuqing Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17917) · [PDF](https://arxiv.org/pdf/2612.17917) |
| 2026-12-11 | **Where Does 4-Bit Quantization Break the Safety of Vision-Language Models?**<br><sub>Oitijhya Hoque, Tasinul Islam Ahon, Sheikh Azizul Hakim</sub> | [arXiv](https://arxiv.org/abs/2612.17862) · [PDF](https://arxiv.org/pdf/2612.17862) |
| 2026-12-10 | **LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine**<br><sub>Guanxiong Luo, Qianjun Zheng, Tianchi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15928) · [PDF](https://arxiv.org/pdf/2612.15928) |
| 2026-12-09 | **Healing Unlocks Deep Cross-Layer KV Cache Compression**<br><sub>Denys Ruban, Sukhbinder Singh, Román Orús</sub> | [arXiv](https://arxiv.org/abs/2612.15818) · [PDF](https://arxiv.org/pdf/2612.15818) |
| 2026-12-09 | **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**<br><sub>Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15740) · [PDF](https://arxiv.org/pdf/2612.15740) · [Code](https://github.com/linbowen0719-beep/SuBitKV) |
| 2026-12-09 | **FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs**<br><sub>Swastik Bhattacharya, Dipali Jain, Amisha Srivastava et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15379) · [PDF](https://arxiv.org/pdf/2612.15379) |
| 2026-12-09 | **Bias in Quantized MLLMs: Abstention Shifts and Output Instability**<br><sub>Satya Uday Sanku, Zaima Zarnaz, Ian Cody Koratsky et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18591) · [PDF](https://arxiv.org/pdf/2612.18591) |
| 2026-12-08 | **Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers**<br><sub>Jingru Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.13017) · [PDF](https://arxiv.org/pdf/2612.13017) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **382 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **SLA: Sample- and Layer-Adaptive Acceleration for Multimodal In-Context Learning Models**<br><sub>Wenbo Li, Ji Ma, Wei Suo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18674) · [PDF](https://arxiv.org/pdf/2612.18674) |
| 2026-12-11 | **Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses**<br><sub>Bowen Wang, Diyou Shen, Chi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18491) · [PDF](https://arxiv.org/pdf/2612.18491) |
| 2026-12-11 | **From Tokens to Physical Evidence: Query-Aware Visual Compression for Efficient 3D-VLMs**<br><sub>Mu Qiao, Jie Yin, Yunzhi Zhuge et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18487) · [PDF](https://arxiv.org/pdf/2612.18487) |
| 2026-12-10 | **Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models**<br><sub>Miyeon Kim, Yoonseo Chung, Richeng Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17189) · [PDF](https://arxiv.org/pdf/2612.17189) |
| 2026-12-10 | **ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation**<br><sub>Jiatong Si, Zhengyang Liang, Zhihan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16368) · [PDF](https://arxiv.org/pdf/2612.16368) |
| 2026-12-09 | **Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity**<br><sub>Hanyun Cui, Fansen Meng, Yuan Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15336) · [PDF](https://arxiv.org/pdf/2612.15336) · [Code](https://github.com/ZzzzzzHhhhhhh/Rethinking-VLM-Calibration) |
| 2026-12-09 | **LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models**<br><sub>Zhaoxu Ding, Yuan Hua, Zhijie Jian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15005) · [PDF](https://arxiv.org/pdf/2612.15005) |
| 2026-12-09 | **CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning**<br><sub>Heming Lu, Chao Zhang, Hang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14972) · [PDF](https://arxiv.org/pdf/2612.14972) |
| 2026-12-09 | **REFILL: Post-Answer Cache Completion with Pixel Pre-Pruning for Efficient Multi-Turn Vision-Language Models**<br><sub>Minyoung Lee, Ki-Seok Chung</sub> | [arXiv](https://arxiv.org/abs/2612.14464) · [PDF](https://arxiv.org/pdf/2612.14464) · [Code](https://github.com/lmo970901/REFILL) |
| 2026-12-09 | **QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation**<br><sub>Jingru Li, Gaojun Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.14231) · [PDF](https://arxiv.org/pdf/2612.14231) |
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction**<br><sub>Jun Ling, Xuzheng Yang, Meiling Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13312) · [PDF](https://arxiv.org/pdf/2612.13312) · [Code](https://github.com/newLLing/AI-Math-AI) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **787 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |
| 2026-12-11 | **There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching**<br><sub>Krishna Srikar Durbha, Shashank Gupta, Alan C. Bovik</sub> | [arXiv](https://arxiv.org/abs/2612.18933) · [PDF](https://arxiv.org/pdf/2612.18933) |
| 2026-12-11 | **From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars**<br><sub>Andrija Petrović, Miloš Milićević, Emilija Stevanović et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18661) · [PDF](https://arxiv.org/pdf/2612.18661) |
| 2026-12-11 | **DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation**<br><sub>Xiaoxi Liang, Yishan Huang, Jiasheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18615) · [PDF](https://arxiv.org/pdf/2612.18615) · [Code](https://github.com/shawksliang/DECODE) |
| 2026-12-11 | **Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding**<br><sub>Juntao Jiang, Wenqi Zhong, Guangyu Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18150) · [PDF](https://arxiv.org/pdf/2612.18150) |
| 2026-12-11 | **σ-Shift: Rethinking Flow Initialization for One-Step Action Generation in World-Action Models**<br><sub>Lin Li, Song Jin, Long Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18007) · [PDF](https://arxiv.org/pdf/2612.18007) |
| 2026-12-11 | **Fast Cross-Domain Image Composition via One-Step Inversion**<br><sub>Sunghyun Kim, Sangbeom Han, Minsik Lee</sub> | [arXiv](https://arxiv.org/abs/2612.17929) · [PDF](https://arxiv.org/pdf/2612.17929) |
| 2026-12-10 | **The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient**<br><sub>Yufa Zhou, Yu Li</sub> | [arXiv](https://arxiv.org/abs/2612.17722) · [PDF](https://arxiv.org/pdf/2612.17722) · [Code](https://github.com/MasterZhou1/posttrain-arithmetic) |
| 2026-12-10 | **SoPhy: Physically Plausible Video Generation via Self-Distillation**<br><sub>Md Haider Zama, David Romero, Salman Khan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17344) · [PDF](https://arxiv.org/pdf/2612.17344) |
| 2026-12-10 | **DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models**<br><sub>Diyuan Hou, Yifan Tang, Zhicheng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17024) · [PDF](https://arxiv.org/pdf/2612.17024) |
| 2026-12-10 | **Improved Cross Tokenizer Distillation via Sequence Alignment Maximization**<br><sub>Mohd Abbas Zaidi, Anshumann, Akhil Kedia et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16905) · [PDF](https://arxiv.org/pdf/2612.16905) |
| 2026-12-10 | **Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems**<br><sub>Yujia Wu, Lingdan Wu, Sicheng Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16859) · [PDF](https://arxiv.org/pdf/2612.16859) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **278 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation**<br><sub>Weiying Zheng, Pengxin Guo, Zhiqi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18712) · [PDF](https://arxiv.org/pdf/2612.18712) |
| 2026-12-11 | **FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels**<br><sub>Hongyang He, Xinyuan Song, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18687) · [PDF](https://arxiv.org/pdf/2612.18687) |
| 2026-12-11 | **ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection**<br><sub>Guangpin Tao, Kangxin Yin, Shirong Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18297) · [PDF](https://arxiv.org/pdf/2612.18297) |
| 2026-12-11 | **ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training**<br><sub>Guangfu Guo, Xiaoqian Lu, Linsey Pang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17844) · [PDF](https://arxiv.org/pdf/2612.17844) |
| 2026-12-10 | **Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy**<br><sub>Vijayaraj Nagarajan, Yingyos Jittayasothorn, Rachel R. Caspi</sub> | [arXiv](https://arxiv.org/abs/2612.17593) · [PDF](https://arxiv.org/pdf/2612.17593) · [Code](https://github.com/graphanalytics/next-word-lab/) |
| 2026-12-10 | **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents**<br><sub>Akshat Pandey, Aryan Jain, Sarwari Mallela et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17231) · [PDF](https://arxiv.org/pdf/2612.17231) |
| 2026-12-10 | **Implicit Orthogonal Routing in LoRA Merging**<br><sub>Gal Aharoni, Lior Wolf</sub> | [arXiv](https://arxiv.org/abs/2612.16644) · [PDF](https://arxiv.org/pdf/2612.16644) |
| 2026-12-09 | **CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning**<br><sub>Heming Lu, Chao Zhang, Hang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14972) · [PDF](https://arxiv.org/pdf/2612.14972) |
| 2026-12-09 | **LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation**<br><sub>Yuanhe Guo, Yunkai Ji, Ninghao Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14821) · [PDF](https://arxiv.org/pdf/2612.14821) |
| 2026-12-09 | **GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense**<br><sub>Xi Wang, Songlei Jian, Yiming Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14611) · [PDF](https://arxiv.org/pdf/2612.14611) · [Code](https://github.com/xiZAIzai/GeoHyper) |
| 2026-12-08 | **WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization**<br><sub>Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13565) · [PDF](https://arxiv.org/pdf/2612.13565) · [Code](https://github.com/formallinguist/Icon_2026) |
| 2026-12-08 | **Scaling Looped Language Models: Regularization and Efficiency in Depth**<br><sub>Boyi Zeng, Jianyu Wei, Bo Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13385) · [PDF](https://arxiv.org/pdf/2612.13385) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **446 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |
| 2026-12-11 | **TailKeep: Query-Agnostic Visual KV-Cache Compression via Spectral-Tail Selection**<br><sub>George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis</sub> | [arXiv](https://arxiv.org/abs/2612.18394) · [PDF](https://arxiv.org/pdf/2612.18394) · [Code](https://github.com/gpavlid/TailKeep) |
| 2026-12-11 | **Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression**<br><sub>Lixinran Tang, Wenxuan Zhou, Zhihao Qu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18227) · [PDF](https://arxiv.org/pdf/2612.18227) |
| 2026-12-10 | **Premix: Towards Optimal Caching for Hybrid LLM Serving**<br><sub>Yi Pan, Yibo Wu, Kan Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17776) · [PDF](https://arxiv.org/pdf/2612.17776) |
| 2026-12-10 | **BRACE: Distortion-Budgeted KV-Cache Communication and Repair for Efficient Multi-Agent LLM Serving**<br><sub>Xiangchen Li, Falong Fan, Saeid Ghafouri et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17590) · [PDF](https://arxiv.org/pdf/2612.17590) |
| 2026-12-10 | **Evaluating Parallelism Strategies in LLM Inference via Performance Modeling and Benchmarking**<br><sub>Prajwal Singhania, Emir Gencer, Abhinav Bhatele</sub> | [arXiv](https://arxiv.org/abs/2612.17570) · [PDF](https://arxiv.org/pdf/2612.17570) |
| 2026-12-10 | **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**<br><sub>Hakam Atassi, Noa Zilberman, Amro Awad</sub> | [arXiv](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137) |
| 2026-12-10 | **Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models**<br><sub>Curtis Siemens</sub> | [arXiv](https://arxiv.org/abs/2612.17084) · [PDF](https://arxiv.org/pdf/2612.17084) |
| 2026-12-10 | **Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks**<br><sub>Zeshen Li, Fangming Zhao, Zihan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16402) · [PDF](https://arxiv.org/pdf/2612.16402) |
| 2026-12-10 | **Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion**<br><sub>Jusen Du, Yuyang Zhao, Yu Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [Code](https://github.com/JusenD/FrameAttention) |
| 2026-12-10 | **KVCC: Compiling KV Cache Optimizations into Production Inference Engines**<br><sub>Yuyang Huang, Yuhan Liu, Rui Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16243) · [PDF](https://arxiv.org/pdf/2612.16243) |
| 2026-12-10 | **Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving**<br><sub>Chaofan Ling, Xuebing Yu, Yingquan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16206) · [PDF](https://arxiv.org/pdf/2612.16206) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **241 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding**<br><sub>Chang Han, Yijie Hu, Wenhan Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18604) · [PDF](https://arxiv.org/pdf/2612.18604) |
| 2026-12-10 | **Don&#x27;t Waste Tokens: Relaxed Resampling Speculative Decoding (RRSD) for Autoregressive Image Generation**<br><sub>Juhyung Ha, Yu Wang, Frangil M Ramirez et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16102) · [PDF](https://arxiv.org/pdf/2612.16102) |
| 2026-12-09 | **Diffusion Test-Time Scaling via Memory-Induced Sampling and Detail-Sensitive Reward**<br><sub>Yining Huang, Jinglin Liang, Chao Yin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14244) · [PDF](https://arxiv.org/pdf/2612.14244) |
| 2026-12-09 | **TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference**<br><sub>Yong Wu, GuoZhi Zhao, TengTeng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.14213) · [PDF](https://arxiv.org/pdf/2612.14213) |
| 2026-12-09 | **NETSTOP: Network-Aware Test-Time Scaling for LLM Reasoning at the Edge**<br><sub>Beining Wu, Jun Huang, Liang Dong</sub> | [arXiv](https://arxiv.org/abs/2612.14117) · [PDF](https://arxiv.org/pdf/2612.14117) |
| 2026-12-08 | **ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum**<br><sub>Songyuan Li, Ahmed M. Abdelmoniem</sub> | [arXiv](https://arxiv.org/abs/2612.13901) · [PDF](https://arxiv.org/pdf/2612.13901) |
| 2026-12-08 | **HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning**<br><sub>Jiaqi Wei, Long Qian, Bingke Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13006) · [PDF](https://arxiv.org/pdf/2612.13006) |
| 2026-12-07 | **LoopMax: Aggressive Speculative Decoding for Looped Transformers**<br><sub>Haiquan Lu, Zigeng Chen, Xinchao Wang</sub> | [arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) |
| 2026-12-07 | **cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding**<br><sub>Qi He, Yiyang Fang, Minghao Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11346) · [PDF](https://arxiv.org/pdf/2612.11346) · [Code](https://github.com/H0key-22/cd1) |
| 2026-12-07 | **Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs**<br><sub>Weiyang Huang, Xuefeng Bai, Kehai Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10965) · [PDF](https://arxiv.org/pdf/2612.10965) · [Code](https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient) |
| 2026-12-06 | **EAAR: Reliability-Controlled Verification for Visual Autoregressive Speculative Decoding**<br><sub>Zhenbang Ren, Jingyu Li, Juntao Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09566) · [PDF](https://arxiv.org/pdf/2612.09566) |
| 2026-12-06 | **Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models**<br><sub>Jiayi Chen, Guiling Wang</sub> | [arXiv](https://arxiv.org/abs/2612.09347) · [PDF](https://arxiv.org/pdf/2612.09347) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **476 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **ResGate: A Category Firewall for Selectively Serving Abliterated Language Models**<br><sub>Kai Ni, Jiaming Li</sub> | [arXiv](https://arxiv.org/abs/2612.18498) · [PDF](https://arxiv.org/pdf/2612.18498) |
| 2026-12-11 | **RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving**<br><sub>Juntong Wu, Junyi Chen, Yifei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18163) · [PDF](https://arxiv.org/pdf/2612.18163) |
| 2026-12-11 | **Unison: Unifying Weight Synchronization and Weight Offloading for LLM RL Post-Training via CXL Memory Pool**<br><sub>Xi Wang, Yizhuo Liang, Taeyoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18092) · [PDF](https://arxiv.org/pdf/2612.18092) |
| 2026-12-11 | **Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision**<br><sub>Tianle Zhou, Yang Zhang, Tianyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18060) · [PDF](https://arxiv.org/pdf/2612.18060) |
| 2026-12-11 | **No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference**<br><sub>Ting Sun, Yixuan Qiu, Yanru Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18018) · [PDF](https://arxiv.org/pdf/2612.18018) |
| 2026-12-10 | **Premix: Towards Optimal Caching for Hybrid LLM Serving**<br><sub>Yi Pan, Yibo Wu, Kan Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17776) · [PDF](https://arxiv.org/pdf/2612.17776) |
| 2026-12-10 | **BRACE: Distortion-Budgeted KV-Cache Communication and Repair for Efficient Multi-Agent LLM Serving**<br><sub>Xiangchen Li, Falong Fan, Saeid Ghafouri et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17590) · [PDF](https://arxiv.org/pdf/2612.17590) |
| 2026-12-10 | **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**<br><sub>Hakam Atassi, Noa Zilberman, Amro Awad</sub> | [arXiv](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137) |
| 2026-12-10 | **Dual-Column Tensor Parallelism for MoE Inference**<br><sub>Guancheng Du, Qize Yang, Yuqing Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16928) · [PDF](https://arxiv.org/pdf/2612.16928) |
| 2026-12-10 | **MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking**<br><sub>Boou Jiang, Yichen Hao, Xiangyu Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16618) · [PDF](https://arxiv.org/pdf/2612.16618) |
| 2026-12-10 | **Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving**<br><sub>Junjie Chen, Yang Li, Huijun Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16457) · [PDF](https://arxiv.org/pdf/2612.16457) |
| 2026-12-10 | **FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping**<br><sub>Mingjun Zhang, Shuyong Zhu, Ruohai You et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16414) · [PDF](https://arxiv.org/pdf/2612.16414) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **214 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **Optimal Crystal Flow for Fast and Reliable Crystal Generation**<br><sub>Seunghoon Yi, Youngwoo Cho, Jaehoon Hahm et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15987) · [PDF](https://arxiv.org/pdf/2612.15987) |
| 2026-12-08 | **Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams**<br><sub>Dingcheng Zhen, Qian Qiao, Bo Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) |
| 2026-12-08 | **FoleyStream: Real-Time Streaming Audio Generation for Long Videos**<br><sub>Mengmeng Ge, Takashi Isobe, Weinong Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12604) · [PDF](https://arxiv.org/pdf/2612.12604) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |
| 2026-12-08 | **ARMem: Autoregressive Latent Memory for Streaming Video Generation**<br><sub>Ruoyu Wang, Qingdong He, Xu Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12341) · [PDF](https://arxiv.org/pdf/2612.12341) · [Code](https://github.com/wangruoyu02/ARMem) |
| 2026-12-07 | **BasisFlow: Accelerating Flow Matching Model via Global Temporal-Basis Distillation**<br><sub>Yunxiang Liu, Shuai Fu, Zicheng Duan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12152) · [PDF](https://arxiv.org/pdf/2612.12152) · [Code](https://github.com/iClaude1998/Basis-Flow) |
| 2026-12-07 | **Spectral Tracing for Fast Diffusion**<br><sub>Ting-Hsun Chi, Brian Chao, Lior Yariv et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12113) · [PDF](https://arxiv.org/pdf/2612.12113) |
| 2026-12-07 | **AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation**<br><sub>Jiahao Tian, Qingsong Xie, Zhifeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11383) · [PDF](https://arxiv.org/pdf/2612.11383) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **RegGraft: Region-Aware Block Reuse in Diffusion Transformers**<br><sub>Donghao Song, Dongxiao Hu, Yaoxu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10774) · [PDF](https://arxiv.org/pdf/2612.10774) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |
| 2026-12-07 | **Scaling Event-Based Deblurring Supervision via Event-Guided Reblurring**<br><sub>Yuhwan Jeong, Hoonhee Cho, Kuk-Jin Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.10575) · [PDF](https://arxiv.org/pdf/2612.10575) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **409 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |
| 2026-12-11 | **From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars**<br><sub>Andrija Petrović, Miloš Milićević, Emilija Stevanović et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18661) · [PDF](https://arxiv.org/pdf/2612.18661) |
| 2026-12-11 | **DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation**<br><sub>Xiaoxi Liang, Yishan Huang, Jiasheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18615) · [PDF](https://arxiv.org/pdf/2612.18615) · [Code](https://github.com/shawksliang/DECODE) |
| 2026-12-10 | **SoPhy: Physically Plausible Video Generation via Self-Distillation**<br><sub>Md Haider Zama, David Romero, Salman Khan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17344) · [PDF](https://arxiv.org/pdf/2612.17344) |
| 2026-12-10 | **Energy-Efficient Generative AI Inference Through Hybrid Stochastic Computing and Monolithic 3D Near-Memory Co-Design**<br><sub>Bipin Thapa Magar, Ishan Thakkar, Sudeep Pasricha</sub> | [arXiv](https://arxiv.org/abs/2612.17516) · [PDF](https://arxiv.org/pdf/2612.17516) |
| 2026-12-10 | **DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting**<br><sub>Miaogen Ling, Yuchen Ni, Yubao Sun</sub> | [arXiv](https://arxiv.org/abs/2612.16686) · [PDF](https://arxiv.org/pdf/2612.16686) |
| 2026-12-10 | **Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion**<br><sub>Jusen Du, Yuyang Zhao, Yu Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [Code](https://github.com/JusenD/FrameAttention) |
| 2026-12-09 | **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**<br><sub>Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15740) · [PDF](https://arxiv.org/pdf/2612.15740) · [Code](https://github.com/linbowen0719-beep/SuBitKV) |
| 2026-12-09 | **Dynamic-USP: Breaking the EP-Aware Compute-Memory-Communication Impossibility in Variable-Length Multimodal DiT Training**<br><sub>Zhuoru Ma, Jiahao Zhang, Chuijing Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15211) · [PDF](https://arxiv.org/pdf/2612.15211) |
| 2026-12-09 | **DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation**<br><sub>Hongze Liu, Zhiyuan Zhang, Yan Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14925) · [PDF](https://arxiv.org/pdf/2612.14925) |
| 2026-12-09 | **Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos**<br><sub>Jingrui Ye, Ziqi Zhang, Linjie Guan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14568) · [PDF](https://arxiv.org/pdf/2612.14568) |
| 2026-12-09 | **Mask-Free Defect Image Generation with Defect Prior Distillation**<br><sub>Tianyu Hao, Fengjun Guo, Li Niu</sub> | [arXiv](https://arxiv.org/abs/2612.14528) · [PDF](https://arxiv.org/pdf/2612.14528) |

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
