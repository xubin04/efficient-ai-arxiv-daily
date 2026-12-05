# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-05 17:08 CST** · **2363 unique papers** · Newest submission: **2026-12-03**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 370 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 341 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 707 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 245 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 391 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 224 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 416 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 196 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 355 |

## Newly indexed · 2026-12-05

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration**<br><sub>Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06318) · [PDF](https://arxiv.org/pdf/2612.06318) |
| 2026-12-03 | **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**<br><sub>Jerry Xiong, Ying Shen, Ismini Lourentzou</sub> | [arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) |
| 2026-12-03 | **Sphere Encoders for One-Step Text-to-Image Generation**<br><sub>Ruchit Rawal, Menglin Jia, Kaiyu Yue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06311) · [PDF](https://arxiv.org/pdf/2612.06311) |
| 2026-12-03 | **Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing**<br><sub>Hao Phung, Matan Levy, Kfir Aberman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) |
| 2026-12-03 | **DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator**<br><sub>Jinbin Bai, Yuanzhi Zhu, Zheng Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06298) · [PDF](https://arxiv.org/pdf/2612.06298) · [Code](https://github.com/viiika/DDMD-V) |
| 2026-12-03 | **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**<br><sub>Jiahang Bai, Leyang Wang, Zixuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) |
| 2026-12-03 | **RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs**<br><sub>Sihang Zhao, Chengjie Jiang, Jing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06109) · [PDF](https://arxiv.org/pdf/2612.06109) · [Code](https://github.com/sihang-ok/RSPrune.git) |
| 2026-12-03 | **DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models**<br><sub>Lin Sha, Qinghai Miao, Min Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06007) · [PDF](https://arxiv.org/pdf/2612.06007) |
| 2026-12-03 | **XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving**<br><sub>Donghua Jiang, Yuqing Yang, Yangjia Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921) |
| 2026-12-03 | **GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning**<br><sub>Fan Yang, Yipu Wang, Han Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05871) · [PDF](https://arxiv.org/pdf/2612.05871) |
| 2026-12-03 | **Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows**<br><sub>Azmi Haider, Hussen Abu Hamad, Dan Rosenbaum</sub> | [arXiv](https://arxiv.org/abs/2612.05828) · [PDF](https://arxiv.org/pdf/2612.05828) |
| 2026-12-03 | **RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement**<br><sub>Tianyuan Wu, Wei Gao, Ruibo Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05815) · [PDF](https://arxiv.org/pdf/2612.05815) |
| 2026-12-03 | **Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training**<br><sub>Qinhong Yang, Yanchen Dong, Xiuyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05807) · [PDF](https://arxiv.org/pdf/2612.05807) · [Code](https://github.com/LensFamily/Lens-MoRE) |
| 2026-12-03 | **SensiDiff: Distilling Structured Text Comparison into Encoder Models**<br><sub>Jannis Vamvas, Michelle Wastl, Rico Sennrich</sub> | [arXiv](https://arxiv.org/abs/2612.05725) · [PDF](https://arxiv.org/pdf/2612.05725) |
| 2026-12-03 | **SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization**<br><sub>Jianxing Xu, Yuanbo Wen, Yihan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05716) · [PDF](https://arxiv.org/pdf/2612.05716) |
| 2026-12-03 | **Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs**<br><sub>Jose I. Mestre, Alberto Fernández-Hernández, Cristian Pérez-Corral et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05711) · [PDF](https://arxiv.org/pdf/2612.05711) |
| 2026-12-03 | **Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets**<br><sub>Xinxin Zhang, Pu Zhao, Cheng Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05672) · [PDF](https://arxiv.org/pdf/2612.05672) |
| 2026-12-03 | **E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries**<br><sub>Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05645) · [PDF](https://arxiv.org/pdf/2612.05645) |
| 2026-12-03 | **One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit**<br><sub>Haoxuan Jia, Yang Liu, Yingguang Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05638) · [PDF](https://arxiv.org/pdf/2612.05638) |
| 2026-12-03 | **LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs**<br><sub>Zhe Dong, Guanyu Cai, Jiliang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.05572) · [PDF](https://arxiv.org/pdf/2612.05572) |

[View all 41 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **370 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Fixed-Point Smoothing for Group-Wise Quantization**<br><sub>Ba-Thinh Lam, Tam Ngoc-Bang Nguyen, Jingyi Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05140) · [PDF](https://arxiv.org/pdf/2612.05140) |
| 2026-12-03 | **A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier**<br><sub>Haotian Gao, Feng Zhang, Changya Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04985) · [PDF](https://arxiv.org/pdf/2612.04985) · [Code](https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization) |
| 2026-12-03 | **CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization**<br><sub>Hongyaoxing Gu, Keke Li, Zhuoyuan Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04850) · [PDF](https://arxiv.org/pdf/2612.04850) |
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **AutoCache: Agentic Search for LLM Prefix Cache Compression**<br><sub>Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) |
| 2026-12-02 | **Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together**<br><sub>David G. Andersen</sub> | [arXiv](https://arxiv.org/abs/2612.03052) · [PDF](https://arxiv.org/pdf/2612.03052) |
| 2026-12-02 | **Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error**<br><sub>Shrey Shah, Rohith Kukkala</sub> | [arXiv](https://arxiv.org/abs/2612.03029) · [PDF](https://arxiv.org/pdf/2612.03029) |
| 2026-12-01 | **SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing**<br><sub>Guoqiang Yang, Yuedong Tan</sub> | [arXiv](https://arxiv.org/abs/2612.02106) · [PDF](https://arxiv.org/pdf/2612.02106) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **BitState: Language Modeling with Binary Parameters and Discrete States**<br><sub>Shiguang Wu, Quanming Yao</sub> | [arXiv](https://arxiv.org/abs/2612.01664) · [PDF](https://arxiv.org/pdf/2612.01664) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **341 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing**<br><sub>Hao Phung, Matan Levy, Kfir Aberman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) |
| 2026-12-03 | **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**<br><sub>Jiahang Bai, Leyang Wang, Zixuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) |
| 2026-12-03 | **RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs**<br><sub>Sihang Zhao, Chengjie Jiang, Jing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06109) · [PDF](https://arxiv.org/pdf/2612.06109) · [Code](https://github.com/sihang-ok/RSPrune.git) |
| 2026-12-03 | **DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models**<br><sub>Lin Sha, Qinghai Miao, Min Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06007) · [PDF](https://arxiv.org/pdf/2612.06007) |
| 2026-12-03 | **Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs**<br><sub>Jose I. Mestre, Alberto Fernández-Hernández, Cristian Pérez-Corral et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05711) · [PDF](https://arxiv.org/pdf/2612.05711) |
| 2026-12-03 | **StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs**<br><sub>Jialong Xue, Junhao Du, Xuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05508) · [PDF](https://arxiv.org/pdf/2612.05508) |
| 2026-12-03 | **AnoPrune: Training-Free Normality-Guided Token Pruning for Industrial Anomaly QA**<br><sub>Soohwan So, Hongyeob Kim, Inpyo Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05432) · [PDF](https://arxiv.org/pdf/2612.05432) |
| 2026-12-03 | **SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning**<br><sub>Jia Song, Chaoyang Zhang, Wei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05374) · [PDF](https://arxiv.org/pdf/2612.05374) |
| 2026-12-03 | **JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models**<br><sub>Zhengxin Li, Chongzhen Tian, Hui Yuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05108) · [PDF](https://arxiv.org/pdf/2612.05108) |
| 2026-12-02 | **Architectural Limits on Working Memory Make LLMs More Human-Like**<br><sub>Samuel Joseph Amouyal, Aya Meltzer-Asscher, Jonathan Berant</sub> | [arXiv](https://arxiv.org/abs/2612.04579) · [PDF](https://arxiv.org/pdf/2612.04579) |
| 2026-12-02 | **VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon**<br><sub>Shiwen Wang, Pengxiang Zhao, Xing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03959) · [PDF](https://arxiv.org/pdf/2612.03959) |
| 2026-12-02 | **Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards**<br><sub>Xinwei Long, Jiankang Chen, Bin Wen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03818) · [PDF](https://arxiv.org/pdf/2612.03818) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **707 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Sphere Encoders for One-Step Text-to-Image Generation**<br><sub>Ruchit Rawal, Menglin Jia, Kaiyu Yue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06311) · [PDF](https://arxiv.org/pdf/2612.06311) |
| 2026-12-03 | **DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator**<br><sub>Jinbin Bai, Yuanzhi Zhu, Zheng Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06298) · [PDF](https://arxiv.org/pdf/2612.06298) · [Code](https://github.com/viiika/DDMD-V) |
| 2026-12-03 | **GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning**<br><sub>Fan Yang, Yipu Wang, Han Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05871) · [PDF](https://arxiv.org/pdf/2612.05871) |
| 2026-12-03 | **Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows**<br><sub>Azmi Haider, Hussen Abu Hamad, Dan Rosenbaum</sub> | [arXiv](https://arxiv.org/abs/2612.05828) · [PDF](https://arxiv.org/pdf/2612.05828) |
| 2026-12-03 | **Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training**<br><sub>Qinhong Yang, Yanchen Dong, Xiuyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05807) · [PDF](https://arxiv.org/pdf/2612.05807) · [Code](https://github.com/LensFamily/Lens-MoRE) |
| 2026-12-03 | **SensiDiff: Distilling Structured Text Comparison into Encoder Models**<br><sub>Jannis Vamvas, Michelle Wastl, Rico Sennrich</sub> | [arXiv](https://arxiv.org/abs/2612.05725) · [PDF](https://arxiv.org/pdf/2612.05725) |
| 2026-12-03 | **AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression**<br><sub>Yuchao Gu, Guian Fang, Yiren Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05524) · [PDF](https://arxiv.org/pdf/2612.05524) |
| 2026-12-03 | **Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students**<br><sub>Jing Wang, Dehui Lin, Chen Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05142) · [PDF](https://arxiv.org/pdf/2612.05142) |
| 2026-12-03 | **Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation**<br><sub>Ruijie Wang, Bowen Fan, Tarcisio Mendes de Farias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04920) · [PDF](https://arxiv.org/pdf/2612.04920) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **Native Autoregressive Few-step Video Diffusion Model**<br><sub>Haoyu Wu, Weiyang Jin, Sijin Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04334) · [PDF](https://arxiv.org/pdf/2612.04334) |
| 2026-12-02 | **DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models**<br><sub>Zhenglin Cheng, Peng Sun, Jun Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03900) · [PDF](https://arxiv.org/pdf/2612.03900) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **245 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**<br><sub>Jerry Xiong, Ying Shen, Ismini Lourentzou</sub> | [arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) |
| 2026-12-03 | **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**<br><sub>Jiahang Bai, Leyang Wang, Zixuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) |
| 2026-12-03 | **SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models**<br><sub>Shuquan Man, Kai Tong, Xiang Tan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05200) · [PDF](https://arxiv.org/pdf/2612.05200) · [Code](https://github.com/ManFenn/SLED-LoRA) |
| 2026-12-03 | **Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion**<br><sub>Zaiyi Zheng, Binchi Zhang, Liang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05001) · [PDF](https://arxiv.org/pdf/2612.05001) · [Code](https://github.com/zhengzaiyi/GRA) |
| 2026-12-02 | **Not Intruders, but Over-Amplified Directions: Rethinking Forgetting in LoRA and Full Fine-Tuning**<br><sub>Rongguang Liang, Renchi Yang</sub> | [arXiv](https://arxiv.org/abs/2612.03595) · [PDF](https://arxiv.org/pdf/2612.03595) |
| 2026-12-02 | **Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?**<br><sub>Ashwini Mandal, Kashish Bataju, Projan Shakya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03585) · [PDF](https://arxiv.org/pdf/2612.03585) |
| 2026-12-02 | **Axolotl: Generation of Area Forecast Discussions From AI Weather Models**<br><sub>Aristeidis Panos, John Bronskill, Rupert Menneer et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03043) · [PDF](https://arxiv.org/pdf/2612.03043) |
| 2026-12-02 | **What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers**<br><sub>Zhiyong Jin</sub> | [arXiv](https://arxiv.org/abs/2612.02912) · [PDF](https://arxiv.org/pdf/2612.02912) |
| 2026-12-01 | **HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation**<br><sub>Yifan Li, Zheda Mai, Yu Kong</sub> | [arXiv](https://arxiv.org/abs/2612.02732) · [PDF](https://arxiv.org/pdf/2612.02732) |
| 2026-12-01 | **SMART-Sharding: Scaling Per-tensor Sharding Search in LLM Training with Symbolic Dynamic Programming**<br><sub>Kimia Noorbakhsh, Samuel Kushnir, Kavya Sreedhar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02689) · [PDF](https://arxiv.org/pdf/2612.02689) |
| 2026-12-01 | **QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding**<br><sub>An Yu, Ting Yu Tsai, Yu-Fan Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02686) · [PDF](https://arxiv.org/pdf/2612.02686) |
| 2026-12-01 | **When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs**<br><sub>Ruochen Cui, Qianqian Xu, Shilong Bao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **391 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving**<br><sub>Donghua Jiang, Yuqing Yang, Yangjia Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921) |
| 2026-12-03 | **E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries**<br><sub>Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05645) · [PDF](https://arxiv.org/pdf/2612.05645) |
| 2026-12-03 | **Layer-first Prefix KV Cache Loading for Low-latency Inference on Huawei CloudMatrix**<br><sub>Ruozhuo Gan, Yuedong Xu</sub> | [arXiv](https://arxiv.org/abs/2612.05370) · [PDF](https://arxiv.org/pdf/2612.05370) |
| 2026-12-03 | **CoTAC: Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding**<br><sub>Yinghao Zeng, Qianyu Wang, Yuanchao Bai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05248) · [PDF](https://arxiv.org/pdf/2612.05248) |
| 2026-12-03 | **Semantic Token Ordering for Faithful Video Diffusion Acceleration**<br><sub>Qinfeng Xiao, Chenhan Jiang, Hui Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05158) · [PDF](https://arxiv.org/pdf/2612.05158) |
| 2026-12-03 | **CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion**<br><sub>Houze Zhu, Yuan Zhang, Tao Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05037) · [PDF](https://arxiv.org/pdf/2612.05037) |
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **Unwrite: Deleting Records from Linear Attention Memory without Replay**<br><sub>Yihao Qiao, Sihao Hu</sub> | [arXiv](https://arxiv.org/abs/2612.04321) · [PDF](https://arxiv.org/pdf/2612.04321) · [Code](https://github.com/yihao-qiao/Unwrite) |
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **224 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets**<br><sub>Xinxin Zhang, Pu Zhao, Cheng Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05672) · [PDF](https://arxiv.org/pdf/2612.05672) |
| 2026-12-03 | **LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs**<br><sub>Zhe Dong, Guanyu Cai, Jiliang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.05572) · [PDF](https://arxiv.org/pdf/2612.05572) |
| 2026-12-03 | **CurveK: Throughput-Curve Estimation for Batched Speculative Decoding**<br><sub>Guanghui Wang, Ting Ma, Zhiyong Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05252) · [PDF](https://arxiv.org/pdf/2612.05252) · [Code](https://github.com/Alibaba-VELLDEPTH/CurveK) |
| 2026-12-03 | **Native Draft Architectures for Speculative Decoding in the Coding Era**<br><sub>Haoyang Su, Weiran Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05048) · [PDF](https://arxiv.org/pdf/2612.05048) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **Far, Not Just Long: What Limits Long-Context Speculative Decoding**<br><sub>Xiaolin Lin, Kai-Chiang Wu, Freddy Gabbay et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03576) · [PDF](https://arxiv.org/pdf/2612.03576) |
| 2026-12-02 | **LinearSpec: Drafting from the Target&#x27;s Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models**<br><sub>Haiyu Wang, Sai Qian Zhang, Steven Li</sub> | [arXiv](https://arxiv.org/abs/2612.02985) · [PDF](https://arxiv.org/pdf/2612.02985) |
| 2026-12-01 | **RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding**<br><sub>Yunhao Wang, Hongyu Zhao, Zhenjia Mo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01990) · [PDF](https://arxiv.org/pdf/2612.01990) |
| 2026-12-01 | **Prompt-Based Speculative Decoding for Grammatical Error Correction**<br><sub>Ryszard Staruch, Filip Graliński</sub> | [arXiv](https://arxiv.org/abs/2612.01605) · [PDF](https://arxiv.org/pdf/2612.01605) · [Code](https://github.com/richardxoldman/gec-speculative-decoding) |
| 2026-12-01 | **Redraft, Don&#x27;t Resample: When Test-Time Compute Scales in Generative 3D Reconstruction**<br><sub>Xinrun Li, Jianyun Xu, Xingliang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01457) · [PDF](https://arxiv.org/pdf/2612.01457) |
| 2026-11-30 | **Scaling Proactive Compute: When Agents Anticipate the Task**<br><sub>Shayan Talaei, Gino Chiaranaipanich, Amirreza Zeinali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00191) · [PDF](https://arxiv.org/pdf/2612.00191) |
| 2026-11-30 | **ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding**<br><sub>Ziyang Ma, Zihong Zhang, Lefei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40301) · [PDF](https://arxiv.org/pdf/2611.40301) · [Code](https://github.com/whucs21Mzy/ReCue) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **416 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models**<br><sub>Lin Sha, Qinghai Miao, Min Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06007) · [PDF](https://arxiv.org/pdf/2612.06007) |
| 2026-12-03 | **XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving**<br><sub>Donghua Jiang, Yuqing Yang, Yangjia Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921) |
| 2026-12-03 | **RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement**<br><sub>Tianyuan Wu, Wei Gao, Ruibo Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05815) · [PDF](https://arxiv.org/pdf/2612.05815) |
| 2026-12-03 | **SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization**<br><sub>Jianxing Xu, Yuanbo Wen, Yihan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05716) · [PDF](https://arxiv.org/pdf/2612.05716) |
| 2026-12-03 | **LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs**<br><sub>Zhe Dong, Guanyu Cai, Jiliang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.05572) · [PDF](https://arxiv.org/pdf/2612.05572) |
| 2026-12-03 | **Layer-first Prefix KV Cache Loading for Low-latency Inference on Huawei CloudMatrix**<br><sub>Ruozhuo Gan, Yuedong Xu</sub> | [arXiv](https://arxiv.org/abs/2612.05370) · [PDF](https://arxiv.org/pdf/2612.05370) |
| 2026-12-03 | **PTMO: Enable Neural Network for Elastic Matryoshka Inference at Low-Cost**<br><sub>Tianyi Chen, Christina Huang, Jiachen Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05351) · [PDF](https://arxiv.org/pdf/2612.05351) |
| 2026-12-03 | **CurveK: Throughput-Curve Estimation for Batched Speculative Decoding**<br><sub>Guanghui Wang, Ting Ma, Zhiyong Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05252) · [PDF](https://arxiv.org/pdf/2612.05252) · [Code](https://github.com/Alibaba-VELLDEPTH/CurveK) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **When Does a Cheaper LLM Serving Benchmark Pick the Wrong Deployment? A Preregistered Test Across Models and Engines**<br><sub>Prashant Kumar Pathak</sub> | [arXiv](https://arxiv.org/abs/2612.04608) · [PDF](https://arxiv.org/pdf/2612.04608) |
| 2026-12-02 | **Cadence: Regulating the Speculation Externality in LLM Serving**<br><sub>Swapnil Gandhi, Christos Kozyrakis</sub> | [arXiv](https://arxiv.org/abs/2612.04294) · [PDF](https://arxiv.org/pdf/2612.04294) |
| 2026-12-02 | **DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale**<br><sub>Sam Mady, Mohak Bhardwaj, Asif Rana et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04162) · [PDF](https://arxiv.org/pdf/2612.04162) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **196 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration**<br><sub>Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06318) · [PDF](https://arxiv.org/pdf/2612.06318) |
| 2026-12-03 | **Semantic Token Ordering for Faithful Video Diffusion Acceleration**<br><sub>Qinfeng Xiao, Chenhan Jiang, Hui Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05158) · [PDF](https://arxiv.org/pdf/2612.05158) |
| 2026-12-03 | **CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion**<br><sub>Houze Zhu, Yuan Zhang, Tao Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05037) · [PDF](https://arxiv.org/pdf/2612.05037) |
| 2026-12-03 | **PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision**<br><sub>Taiga Ohbe, Taku Senoo, Atsushi Konno</sub> | [arXiv](https://arxiv.org/abs/2612.05027) · [PDF](https://arxiv.org/pdf/2612.05027) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory**<br><sub>Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) |
| 2026-12-02 | **AutoCache: Agent-Designed Caching for Image and Video Generation**<br><sub>Canyu Shen, Yang Chen, Gezhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) |
| 2026-12-02 | **Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation**<br><sub>Jaa-Yeon Lee, Jong Chul Ye</sub> | [arXiv](https://arxiv.org/abs/2612.03240) · [PDF](https://arxiv.org/pdf/2612.03240) |
| 2026-12-02 | **FastDIRE: Accelerating Diffusion-Generated Image Detection with Multi-Level Reconstruction Errors**<br><sub>Jingye Li, Hongyi Zhou, Yangjun Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03220) · [PDF](https://arxiv.org/pdf/2612.03220) |
| 2026-12-02 | **Shallow Training, Deep Gains: Scaling Reward Fine-Tuning Across Depths in Looped Models**<br><sub>Boshi Zhang, SiYuan Ma, Yudong Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03067) · [PDF](https://arxiv.org/pdf/2612.03067) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **355 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**<br><sub>Jerry Xiong, Ying Shen, Ismini Lourentzou</sub> | [arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) |
| 2026-12-03 | **Sphere Encoders for One-Step Text-to-Image Generation**<br><sub>Ruchit Rawal, Menglin Jia, Kaiyu Yue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06311) · [PDF](https://arxiv.org/pdf/2612.06311) |
| 2026-12-03 | **Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing**<br><sub>Hao Phung, Matan Levy, Kfir Aberman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) |
| 2026-12-03 | **DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator**<br><sub>Jinbin Bai, Yuanzhi Zhu, Zheng Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06298) · [PDF](https://arxiv.org/pdf/2612.06298) · [Code](https://github.com/viiika/DDMD-V) |
| 2026-12-03 | **Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training**<br><sub>Qinhong Yang, Yanchen Dong, Xiuyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05807) · [PDF](https://arxiv.org/pdf/2612.05807) · [Code](https://github.com/LensFamily/Lens-MoRE) |
| 2026-12-03 | **One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit**<br><sub>Haoxuan Jia, Yang Liu, Yingguang Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05638) · [PDF](https://arxiv.org/pdf/2612.05638) |
| 2026-12-03 | **AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression**<br><sub>Yuchao Gu, Guian Fang, Yiren Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05524) · [PDF](https://arxiv.org/pdf/2612.05524) |
| 2026-12-03 | **Semantic Token Ordering for Faithful Video Diffusion Acceleration**<br><sub>Qinfeng Xiao, Chenhan Jiang, Hui Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05158) · [PDF](https://arxiv.org/pdf/2612.05158) |
| 2026-12-03 | **Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students**<br><sub>Jing Wang, Dehui Lin, Chen Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05142) · [PDF](https://arxiv.org/pdf/2612.05142) |
| 2026-12-03 | **Fixed-Point Smoothing for Group-Wise Quantization**<br><sub>Ba-Thinh Lam, Tam Ngoc-Bang Nguyen, Jingyi Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05140) · [PDF](https://arxiv.org/pdf/2612.05140) |
| 2026-12-03 | **CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion**<br><sub>Houze Zhu, Yuan Zhang, Tao Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05037) · [PDF](https://arxiv.org/pdf/2612.05037) |
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |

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
