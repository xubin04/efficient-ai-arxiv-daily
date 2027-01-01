# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2027-01-01 16:27 CST** · **3240 unique papers** · Newest submission: **2026-12-31**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 492 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 464 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 936 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 328 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 570 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 324 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 615 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 259 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 488 |

## Newly indexed · 2027-01-01

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Clio: Long Video Generation with Memory Caching**<br><sub>Arshia Izadyari, Alireza Mirrokni, Sadegh Mohammadian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.51179) · [PDF](https://arxiv.org/pdf/2612.51179) |
| 2026-12-31 | **Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory**<br><sub>Oliver Zahn</sub> | [arXiv](https://arxiv.org/abs/2612.51103) · [PDF](https://arxiv.org/pdf/2612.51103) |
| 2026-12-31 | **Understanding the Principles and Techniques of Efficient LLM Inference**<br><sub>Zhenyu Wang, Shahriar Nirjon</sub> | [arXiv](https://arxiv.org/abs/2612.51084) · [PDF](https://arxiv.org/pdf/2612.51084) |
| 2026-12-31 | **The Gauge of Low-Precision Fast Matrix Multiplication**<br><sub>Shuxiao Xie, Shuyang Xie, Dezhi Ran et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50850) · [PDF](https://arxiv.org/pdf/2612.50850) |
| 2026-12-31 | **LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers**<br><sub>Muhan Xiao, Shijian Li</sub> | [arXiv](https://arxiv.org/abs/2612.50820) · [PDF](https://arxiv.org/pdf/2612.50820) |
| 2026-12-31 | **PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting**<br><sub>Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50731) · [PDF](https://arxiv.org/pdf/2612.50731) |
| 2026-12-31 | **Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs**<br><sub>Yunjia Xi, Di Yin, Qiang Lin</sub> | [arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) |
| 2026-12-31 | **Decoupling Time and State: Non-Autonomous Semi-Linear Caching for Diffusion and Flow Transformers**<br><sub>Wenjie Chen, Yixin Wang, Wenqi Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50343) · [PDF](https://arxiv.org/pdf/2612.50343) |
| 2026-12-31 | **Fast Tokens, Slow Agents: Diagnosing and Eliminating Harness Bottlenecks in Visual-Feedback Coding Agents**<br><sub>Xiyang Chen, Enmao Lv, Wei Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50341) · [PDF](https://arxiv.org/pdf/2612.50341) |
| 2026-12-31 | **EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers**<br><sub>Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta</sub> | [arXiv](https://arxiv.org/abs/2612.50328) · [PDF](https://arxiv.org/pdf/2612.50328) |
| 2026-12-31 | **Fenjue &amp; Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving**<br><sub>Xiyang Chen, Enmao Lv, Wei Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50314) · [PDF](https://arxiv.org/pdf/2612.50314) |
| 2026-12-31 | **From Adjacency to Similarity: Mitigating Periodic Weak Spots in Compressed Sparse Attention Indexers**<br><sub>Zecheng Tang, Peijie Diao, Jiaye Fu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50290) · [PDF](https://arxiv.org/pdf/2612.50290) |
| 2026-12-31 | **TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion**<br><sub>Jinjian Zhao, Jiahao Chang, Yushuang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50274) · [PDF](https://arxiv.org/pdf/2612.50274) |
| 2026-12-31 | **Does Calibration Data Matter for Static Key-Channel Selection in Mixed-Precision KV Cache Quantization?**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50015) · [PDF](https://arxiv.org/pdf/2612.50015) |
| 2026-12-31 | **Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing**<br><sub>Kanghee Lee, JaeHyeong Bae, Seungmin Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50011) · [PDF](https://arxiv.org/pdf/2612.50011) |
| 2026-12-31 | **OARS-KV: Output-Aware Ranking with Query-Aware Static Allocation for Mixed-Precision KV Cache Quantization**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50003) · [PDF](https://arxiv.org/pdf/2612.50003) |
| 2026-12-31 | **DChord: Schema-Aware Speculative Decoding for Structured Generation**<br><sub>Yushan Huang, Yixiao Teng, Yun Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49951) · [PDF](https://arxiv.org/pdf/2612.49951) |
| 2026-12-31 | **Fiber-wise Wasserstein Gradient Flow Distillation for One-step Generation with Concept Unlearning**<br><sub>Junseok Ko, Jong-Seok Lee</sub> | [arXiv](https://arxiv.org/abs/2612.49851) · [PDF](https://arxiv.org/pdf/2612.49851) |
| 2026-12-31 | **Tikhonov Adapters: Backpropagation-Free Adaptation of Large Language Models via Self-Distillation**<br><sub>Yuan Peiwen, Zhu Changsheng, Wang Yuyi</sub> | [arXiv](https://arxiv.org/abs/2612.49813) · [PDF](https://arxiv.org/pdf/2612.49813) |
| 2026-12-31 | **Timetable: Serving LLM Agents with Efficiency Contexts**<br><sub>Yi Chen, Kaiming Wang, Mengze Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49771) · [PDF](https://arxiv.org/pdf/2612.49771) |

[View all 24 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **492 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **The Gauge of Low-Precision Fast Matrix Multiplication**<br><sub>Shuxiao Xie, Shuyang Xie, Dezhi Ran et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50850) · [PDF](https://arxiv.org/pdf/2612.50850) |
| 2026-12-31 | **Does Calibration Data Matter for Static Key-Channel Selection in Mixed-Precision KV Cache Quantization?**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50015) · [PDF](https://arxiv.org/pdf/2612.50015) |
| 2026-12-31 | **OARS-KV: Output-Aware Ranking with Query-Aware Static Allocation for Mixed-Precision KV Cache Quantization**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50003) · [PDF](https://arxiv.org/pdf/2612.50003) |
| 2026-12-31 | **When to Resize, When to Prune? Training-Free Visual Token Compression via Rate-Distortion Routing and On-Manifold Selection**<br><sub>Rui Peng</sub> | [arXiv](https://arxiv.org/abs/2612.49553) · [PDF](https://arxiv.org/pdf/2612.49553) |
| 2026-12-30 | **ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation**<br><sub>Minghe Li, Yang Sui, Xiao Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48955) · [PDF](https://arxiv.org/pdf/2612.48955) |
| 2026-12-30 | **Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory**<br><sub>Konstantinos Sarantinos, Gregory Sarantinos</sub> | [arXiv](https://arxiv.org/abs/2612.48768) · [PDF](https://arxiv.org/pdf/2612.48768) |
| 2026-12-30 | **GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs**<br><sub>Chi Liu, Xin Chen, Yuchuan Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48743) · [PDF](https://arxiv.org/pdf/2612.48743) · [Code](https://github.com/chi2liu/gguflash) |
| 2026-12-30 | **MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference**<br><sub>Woojin Hyun, Yongwoo Lee, Sangjin Kim</sub> | [arXiv](https://arxiv.org/abs/2612.48579) · [PDF](https://arxiv.org/pdf/2612.48579) · [Code](https://github.com/artvill040807-ux/MambaMolt_Code) |
| 2026-12-30 | **SLA-IF: Low-Precision Sparse-Linear Attention for Video Generation**<br><sub>Debo Shi, Hongyu Yang, Hailong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48284) · [PDF](https://arxiv.org/pdf/2612.48284) |
| 2026-12-30 | **Not Every Loop Needs Every Bit: Adaptive Low-Bit Reuse for Looped Language Models**<br><sub>Xiangyang Yin, Xingyu Liu, Yulu An</sub> | [arXiv](https://arxiv.org/abs/2612.48228) · [PDF](https://arxiv.org/pdf/2612.48228) |
| 2026-12-30 | **The Precision Trap in Continual Low-Precision Adaptation**<br><sub>Igor Svoboda</sub> | [arXiv](https://arxiv.org/abs/2612.48059) · [PDF](https://arxiv.org/pdf/2612.48059) · [Code](https://github.com/i-svoboda/precision-trap) |
| 2026-12-30 | **WaveFit: Wave-Aware Split Selection for INT4 KV-Cache Decode Attention**<br><sub>Hung-Wei Lai, Chih-Chung Hsu</sub> | [arXiv](https://arxiv.org/abs/2612.48034) · [PDF](https://arxiv.org/pdf/2612.48034) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **464 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting**<br><sub>Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50731) · [PDF](https://arxiv.org/pdf/2612.50731) |
| 2026-12-31 | **Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs**<br><sub>Yunjia Xi, Di Yin, Qiang Lin</sub> | [arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) |
| 2026-12-31 | **Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing**<br><sub>Kanghee Lee, JaeHyeong Bae, Seungmin Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50011) · [PDF](https://arxiv.org/pdf/2612.50011) |
| 2026-12-31 | **When to Resize, When to Prune? Training-Free Visual Token Compression via Rate-Distortion Routing and On-Manifold Selection**<br><sub>Rui Peng</sub> | [arXiv](https://arxiv.org/abs/2612.49553) · [PDF](https://arxiv.org/pdf/2612.49553) |
| 2026-12-30 | **Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs**<br><sub>Xiang Xia, Donglai Li, Cheng Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48193) · [PDF](https://arxiv.org/pdf/2612.48193) |
| 2026-12-30 | **ClipForest: Exploiting Anatomical Continuity for Visual Token Compression in 3D Medical Images**<br><sub>Junyu Lu, Yueqin Diao, Hao Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47583) · [PDF](https://arxiv.org/pdf/2612.47583) |
| 2026-12-29 | **SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs**<br><sub>Wei Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46551) · [PDF](https://arxiv.org/pdf/2612.46551) |
| 2026-12-29 | **Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46404) · [PDF](https://arxiv.org/pdf/2612.46404) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents**<br><sub>Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45239) · [PDF](https://arxiv.org/pdf/2612.45239) · [Code](https://github.com/boss-server-ops/OmniRUA) |
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training**<br><sub>Yan Bai, Lingrui Mei, Simiao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.44577) · [PDF](https://arxiv.org/pdf/2612.44577) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **936 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Fiber-wise Wasserstein Gradient Flow Distillation for One-step Generation with Concept Unlearning**<br><sub>Junseok Ko, Jong-Seok Lee</sub> | [arXiv](https://arxiv.org/abs/2612.49851) · [PDF](https://arxiv.org/pdf/2612.49851) |
| 2026-12-31 | **Tikhonov Adapters: Backpropagation-Free Adaptation of Large Language Models via Self-Distillation**<br><sub>Yuan Peiwen, Zhu Changsheng, Wang Yuyi</sub> | [arXiv](https://arxiv.org/abs/2612.49813) · [PDF](https://arxiv.org/pdf/2612.49813) |
| 2026-12-31 | **Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery**<br><sub>Yuanshuo Wang, Xiaolei Hou</sub> | [arXiv](https://arxiv.org/abs/2612.49677) · [PDF](https://arxiv.org/pdf/2612.49677) · [Code](https://github.com/Chosen-David/overthinking-contagion-collapse) |
| 2026-12-30 | **Verified and Learned State Writing for Few-Step Flow-Map Language Models**<br><sub>Zhiqi Li, Yuchen Zhu, Fred Zhangzhi Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49495) · [PDF](https://arxiv.org/pdf/2612.49495) |
| 2026-12-30 | **Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges**<br><sub>Zhuangzi Li, Shilv Cai, Haihong Xiao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49023) · [PDF](https://arxiv.org/pdf/2612.49023) |
| 2026-12-30 | **FlashIn: Fast and Accurate Image Inversion for Real-time Image Editing**<br><sub>Guangzhi Wang</sub> | [arXiv](https://arxiv.org/abs/2612.48538) · [PDF](https://arxiv.org/pdf/2612.48538) |
| 2026-12-30 | **FlowMentor: A Generative Critic for RL and On-Policy Distillation in Text-to-Image Generation**<br><sub>Zeeshan Khan, Xin Yu, Shizhe Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48368) · [PDF](https://arxiv.org/pdf/2612.48368) |
| 2026-12-30 | **Learning from Failures: Verified Edit Distillation for Diffusion Language Models**<br><sub>Sungho Bae, Hyunwoo Park</sub> | [arXiv](https://arxiv.org/abs/2612.48324) · [PDF](https://arxiv.org/pdf/2612.48324) · [Code](https://github.com/oy6uns/vedi) |
| 2026-12-30 | **Unified video compression for human and machine vision**<br><sub>Ruoke Yan, Yixin Gao, Fangqiu Yi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48144) · [PDF](https://arxiv.org/pdf/2612.48144) |
| 2026-12-30 | **Micro-Dynamic Diffusion: Learning 4D Micro-Expression Dynamics via One-Step Conditional Denoising**<br><sub>Jialiang Sun, Jinsheng Wei, Haoyu Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48139) · [PDF](https://arxiv.org/pdf/2612.48139) |
| 2026-12-30 | **Benchmarking and Distilling an LLM-Built 10-K Knowledge Graph**<br><sub>Andrii Shatokhin</sub> | [arXiv](https://arxiv.org/abs/2612.48022) · [PDF](https://arxiv.org/pdf/2612.48022) |
| 2026-12-30 | **Learning from Reflection: On-Policy Self-Distillation for Text-to-Image Generation**<br><sub>Jiayang Sun, Huaibo Huang, Pin Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47972) · [PDF](https://arxiv.org/pdf/2612.47972) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **328 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory**<br><sub>Oliver Zahn</sub> | [arXiv](https://arxiv.org/abs/2612.51103) · [PDF](https://arxiv.org/pdf/2612.51103) |
| 2026-12-30 | **Locating is not repairing: A pre-registered test of targeted low-rank edits in small language models answering medical examination questions**<br><sub>Anthonio Oladimeji Gabriel, Dimeji Olawuyi, Oloruntoba Ajayi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49036) · [PDF](https://arxiv.org/pdf/2612.49036) |
| 2026-12-30 | **Automated Pre-Inspection of Building Energy Efficiency from Street-View Imagery**<br><sub>Yuandong Pan</sub> | [arXiv](https://arxiv.org/abs/2612.48949) · [PDF](https://arxiv.org/pdf/2612.48949) |
| 2026-12-30 | **Listen Deep, Speak Fast: Folding Looped Language Models for Full-Duplex Spoken Dialogue**<br><sub>Shuxin Zhuang, Wenpeng Zhang, Changyi Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48807) · [PDF](https://arxiv.org/pdf/2612.48807) |
| 2026-12-29 | **Towards Efficient Consistency Models via Variance-Reduced Distillation**<br><sub>Useok Choi, Seungjoon Lee, MyeongAh Cho</sub> | [arXiv](https://arxiv.org/abs/2612.47028) · [PDF](https://arxiv.org/pdf/2612.47028) · [Code](https://github.com/useok-choi/variance-reduced-cl) |
| 2026-12-29 | **NAJD: A Parameter-Efficient End-to-End Speech-to-Speech Assistant for Gulf Arabic with a Focus on Najdi**<br><sub>Jumana Alsubhi, Ahmed Alhusayni, Abdulrahman Gharawi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46332) · [PDF](https://arxiv.org/pdf/2612.46332) |
| 2026-12-28 | **LexA: Scaling Language Model Adaptation Beyond GPU Memory**<br><sub>Woomin Song, JB Kim, Daewon Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45385) · [PDF](https://arxiv.org/pdf/2612.45385) · [Code](https://github.com/woominsong/LexA) |
| 2026-12-28 | **STaR-VL: Capability-Aligned Reinforcement Learning for Visual-Temporal Memory**<br><sub>Chih-Ting Liao, Zhikai Pan, Qinglong Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44164) · [PDF](https://arxiv.org/pdf/2612.44164) |
| 2026-12-26 | **CANest: Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference**<br><sub>Yanqi Zhang, Xindian Ma, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42694) · [PDF](https://arxiv.org/pdf/2612.42694) |
| 2026-12-25 | **GeoExperts: Scaling Global Geocoding with Region-Aware LoRA Experts**<br><sub>Modi Jin, Chenyu Ge, Boyuan Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41775) · [PDF](https://arxiv.org/pdf/2612.41775) |
| 2026-12-25 | **Just Look at the Weights: Auditing LoRA Adapters Without Running the Model**<br><sub>Yosef Sokol</sub> | [arXiv](https://arxiv.org/abs/2612.41691) · [PDF](https://arxiv.org/pdf/2612.41691) |
| 2026-12-24 | **Visual Grounding and Explainability for Prompt-Driven Radiology Report Generation**<br><sub>Nafisa Islam Rifa</sub> | [arXiv](https://arxiv.org/abs/2612.41567) · [PDF](https://arxiv.org/pdf/2612.41567) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **570 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Understanding the Principles and Techniques of Efficient LLM Inference**<br><sub>Zhenyu Wang, Shahriar Nirjon</sub> | [arXiv](https://arxiv.org/abs/2612.51084) · [PDF](https://arxiv.org/pdf/2612.51084) |
| 2026-12-31 | **Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs**<br><sub>Yunjia Xi, Di Yin, Qiang Lin</sub> | [arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) |
| 2026-12-31 | **EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers**<br><sub>Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta</sub> | [arXiv](https://arxiv.org/abs/2612.50328) · [PDF](https://arxiv.org/pdf/2612.50328) |
| 2026-12-31 | **From Adjacency to Similarity: Mitigating Periodic Weak Spots in Compressed Sparse Attention Indexers**<br><sub>Zecheng Tang, Peijie Diao, Jiaye Fu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50290) · [PDF](https://arxiv.org/pdf/2612.50290) |
| 2026-12-31 | **Does Calibration Data Matter for Static Key-Channel Selection in Mixed-Precision KV Cache Quantization?**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50015) · [PDF](https://arxiv.org/pdf/2612.50015) |
| 2026-12-31 | **OARS-KV: Output-Aware Ranking with Query-Aware Static Allocation for Mixed-Precision KV Cache Quantization**<br><sub>Yusuf Talha Çetinkaya, Ayse Yilmazer-Metin</sub> | [arXiv](https://arxiv.org/abs/2612.50003) · [PDF](https://arxiv.org/pdf/2612.50003) |
| 2026-12-30 | **Letting LLMs&#x27; Own Predictions Guide Context Compression through Attention Write Projections**<br><sub>Yong Zhang, Zhuochun Li, Kainan Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48986) · [PDF](https://arxiv.org/pdf/2612.48986) |
| 2026-12-30 | **ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation**<br><sub>Minghe Li, Yang Sui, Xiao Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48955) · [PDF](https://arxiv.org/pdf/2612.48955) |
| 2026-12-30 | **MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference**<br><sub>Woojin Hyun, Yongwoo Lee, Sangjin Kim</sub> | [arXiv](https://arxiv.org/abs/2612.48579) · [PDF](https://arxiv.org/pdf/2612.48579) · [Code](https://github.com/artvill040807-ux/MambaMolt_Code) |
| 2026-12-30 | **SLA-IF: Low-Precision Sparse-Linear Attention for Video Generation**<br><sub>Debo Shi, Hongyu Yang, Hailong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48284) · [PDF](https://arxiv.org/pdf/2612.48284) |
| 2026-12-30 | **DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory**<br><sub>Jiaxin Wei, Jiancheng Wang, Xiong Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48156) · [PDF](https://arxiv.org/pdf/2612.48156) · [Code](https://github.com/ZYT-AIM/DriveROM) |
| 2026-12-30 | **WaveFit: Wave-Aware Split Selection for INT4 KV-Cache Decode Attention**<br><sub>Hung-Wei Lai, Chih-Chung Hsu</sub> | [arXiv](https://arxiv.org/abs/2612.48034) · [PDF](https://arxiv.org/pdf/2612.48034) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **324 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Understanding the Principles and Techniques of Efficient LLM Inference**<br><sub>Zhenyu Wang, Shahriar Nirjon</sub> | [arXiv](https://arxiv.org/abs/2612.51084) · [PDF](https://arxiv.org/pdf/2612.51084) |
| 2026-12-31 | **LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers**<br><sub>Muhan Xiao, Shijian Li</sub> | [arXiv](https://arxiv.org/abs/2612.50820) · [PDF](https://arxiv.org/pdf/2612.50820) |
| 2026-12-31 | **DChord: Schema-Aware Speculative Decoding for Structured Generation**<br><sub>Yushan Huang, Yixiao Teng, Yun Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49951) · [PDF](https://arxiv.org/pdf/2612.49951) |
| 2026-12-31 | **Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery**<br><sub>Yuanshuo Wang, Xiaolei Hou</sub> | [arXiv](https://arxiv.org/abs/2612.49677) · [PDF](https://arxiv.org/pdf/2612.49677) · [Code](https://github.com/Chosen-David/overthinking-contagion-collapse) |
| 2026-12-30 | **CD-Spec: Lossless Cross-Block Self-Speculative Decoding for Continuous Diffusion Language Models**<br><sub>Keyi Li, Ziao Xiao, Yufei Ma</sub> | [arXiv](https://arxiv.org/abs/2612.49068) · [PDF](https://arxiv.org/pdf/2612.49068) |
| 2026-12-30 | **GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs**<br><sub>Chi Liu, Xin Chen, Yuchuan Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48743) · [PDF](https://arxiv.org/pdf/2612.48743) · [Code](https://github.com/chi2liu/gguflash) |
| 2026-12-30 | **Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System**<br><sub>Jinwoo Park, Hyunjoon Cho, Eunjin Baek et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48596) · [PDF](https://arxiv.org/pdf/2612.48596) |
| 2026-12-29 | **Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding**<br><sub>Jikai Wang, Mingliang Zhang, Haolin Chu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47059) · [PDF](https://arxiv.org/pdf/2612.47059) |
| 2026-12-29 | **Understanding and Predicting Majority Voting Scaling Dynamics: A Probabilistic Perspective**<br><sub>Yexiang Liu, Jie Cao, Zekun Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46804) · [PDF](https://arxiv.org/pdf/2612.46804) |
| 2026-12-29 | **AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs**<br><sub>Jiujiu Chen, Yazheng Liu, Sihong Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46789) · [PDF](https://arxiv.org/pdf/2612.46789) |
| 2026-12-29 | **When Mismatches Overlap: Concurrent Verification for Speculative Decoding**<br><sub>Zhenzhen Shen, Xiang Li, Lili Niu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46503) · [PDF](https://arxiv.org/pdf/2612.46503) |
| 2026-12-29 | **CASS: Critical-Path-Aware Scheduling for Self-Speculative Decoding in Looped Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46493) · [PDF](https://arxiv.org/pdf/2612.46493) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **615 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs**<br><sub>Yunjia Xi, Di Yin, Qiang Lin</sub> | [arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) |
| 2026-12-31 | **Fast Tokens, Slow Agents: Diagnosing and Eliminating Harness Bottlenecks in Visual-Feedback Coding Agents**<br><sub>Xiyang Chen, Enmao Lv, Wei Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50341) · [PDF](https://arxiv.org/pdf/2612.50341) |
| 2026-12-31 | **Fenjue &amp; Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving**<br><sub>Xiyang Chen, Enmao Lv, Wei Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50314) · [PDF](https://arxiv.org/pdf/2612.50314) |
| 2026-12-31 | **Timetable: Serving LLM Agents with Efficiency Contexts**<br><sub>Yi Chen, Kaiming Wang, Mengze Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49771) · [PDF](https://arxiv.org/pdf/2612.49771) |
| 2026-12-31 | **PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving**<br><sub>Tianqi Zhang, Jason Kong, Ryan Baum et al.</sub> | [arXiv](https://arxiv.org/abs/2612.49614) · [PDF](https://arxiv.org/pdf/2612.49614) |
| 2026-12-31 | **When to Resize, When to Prune? Training-Free Visual Token Compression via Rate-Distortion Routing and On-Manifold Selection**<br><sub>Rui Peng</sub> | [arXiv](https://arxiv.org/abs/2612.49553) · [PDF](https://arxiv.org/pdf/2612.49553) |
| 2026-12-30 | **Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System**<br><sub>Jinwoo Park, Hyunjoon Cho, Eunjin Baek et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48596) · [PDF](https://arxiv.org/pdf/2612.48596) |
| 2026-12-30 | **MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference**<br><sub>Woojin Hyun, Yongwoo Lee, Sangjin Kim</sub> | [arXiv](https://arxiv.org/abs/2612.48579) · [PDF](https://arxiv.org/pdf/2612.48579) · [Code](https://github.com/artvill040807-ux/MambaMolt_Code) |
| 2026-12-30 | **From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency**<br><sub>Zida Liang, Shuhang Chen, Wencai Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48404) · [PDF](https://arxiv.org/pdf/2612.48404) · [Code](https://github.com/Greek-Guardian/KADllm) |
| 2026-12-30 | **AgentSession: A Session Protocol for Low-Overhead LLM Agent Serving**<br><sub>Di Hu, Yige Xue, Shan Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48137) · [PDF](https://arxiv.org/pdf/2612.48137) |
| 2026-12-30 | **Reasoning-Privileged Answer-First Tuning: Zero-Decode Language Models for Efficient Decision Tasks**<br><sub>Longchao Da, Yuying Wang, Peiyang Hong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48121) · [PDF](https://arxiv.org/pdf/2612.48121) |
| 2026-12-30 | **WaveFit: Wave-Aware Split Selection for INT4 KV-Cache Decode Attention**<br><sub>Hung-Wei Lai, Chih-Chung Hsu</sub> | [arXiv](https://arxiv.org/abs/2612.48034) · [PDF](https://arxiv.org/pdf/2612.48034) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **259 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Clio: Long Video Generation with Memory Caching**<br><sub>Arshia Izadyari, Alireza Mirrokni, Sadegh Mohammadian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.51179) · [PDF](https://arxiv.org/pdf/2612.51179) |
| 2026-12-31 | **Decoupling Time and State: Non-Autonomous Semi-Linear Caching for Diffusion and Flow Transformers**<br><sub>Wenjie Chen, Yixin Wang, Wenqi Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50343) · [PDF](https://arxiv.org/pdf/2612.50343) |
| 2026-12-30 | **Cache Once, Adapt Loops in Looped Diffusion Language Models**<br><sub>Qi Lu, Wenrui Zhu, Yiran Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48709) · [PDF](https://arxiv.org/pdf/2612.48709) · [Code](https://github.com/CodeFernVoyager/COAL) |
| 2026-12-30 | **JOEP: Joint Observation-Extrapolation Planning for Diffusion Caching**<br><sub>Yixin Wang, Wenjie Chen, Dewei Zuo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48391) · [PDF](https://arxiv.org/pdf/2612.48391) |
| 2026-12-30 | **Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs**<br><sub>Xiang Xia, Donglai Li, Cheng Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48193) · [PDF](https://arxiv.org/pdf/2612.48193) |
| 2026-12-29 | **Diffusion Caching with Direct Displacement Calibration**<br><sub>Mingyu Liang, Dingkun Xu</sub> | [arXiv](https://arxiv.org/abs/2612.46935) · [PDF](https://arxiv.org/pdf/2612.46935) |
| 2026-12-29 | **DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference**<br><sub>Morunliu Yang, Xiaoyang Weng, Yanyan Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46222) · [PDF](https://arxiv.org/pdf/2612.46222) |
| 2026-12-29 | **Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion**<br><sub>Yihan Guo, Xin Liu, Yanqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46189) · [PDF](https://arxiv.org/pdf/2612.46189) · [Code](https://github.com/amap-cvlab/RiffAttention) |
| 2026-12-29 | **Extra Dimensions, Simpler Flows: Accelerating Flow Matching Training with Pretrained Visual Representations**<br><sub>Zhenyu Gu, Yubin Guo, Jiacheng Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46178) · [PDF](https://arxiv.org/pdf/2612.46178) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines**<br><sub>Yifei Wu, Luping Wang, Jiyu Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45300) · [PDF](https://arxiv.org/pdf/2612.45300) |
| 2026-12-28 | **Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation**<br><sub>Hong Cuong Nguyen</sub> | [arXiv](https://arxiv.org/abs/2612.44461) · [PDF](https://arxiv.org/pdf/2612.44461) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **488 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-31 | **Clio: Long Video Generation with Memory Caching**<br><sub>Arshia Izadyari, Alireza Mirrokni, Sadegh Mohammadian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.51179) · [PDF](https://arxiv.org/pdf/2612.51179) |
| 2026-12-31 | **TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion**<br><sub>Jinjian Zhao, Jiahao Chang, Yushuang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.50274) · [PDF](https://arxiv.org/pdf/2612.50274) |
| 2026-12-30 | **ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation**<br><sub>Minghe Li, Yang Sui, Xiao Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48955) · [PDF](https://arxiv.org/pdf/2612.48955) |
| 2026-12-30 | **FlowMentor: A Generative Critic for RL and On-Policy Distillation in Text-to-Image Generation**<br><sub>Zeeshan Khan, Xin Yu, Shizhe Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48368) · [PDF](https://arxiv.org/pdf/2612.48368) |
| 2026-12-30 | **SLA-IF: Low-Precision Sparse-Linear Attention for Video Generation**<br><sub>Debo Shi, Hongyu Yang, Hailong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48284) · [PDF](https://arxiv.org/pdf/2612.48284) |
| 2026-12-30 | **DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory**<br><sub>Jiaxin Wei, Jiancheng Wang, Xiong Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.48156) · [PDF](https://arxiv.org/pdf/2612.48156) · [Code](https://github.com/ZYT-AIM/DriveROM) |
| 2026-12-30 | **Learning from Reflection: On-Policy Self-Distillation for Text-to-Image Generation**<br><sub>Jiayang Sun, Huaibo Huang, Pin Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47972) · [PDF](https://arxiv.org/pdf/2612.47972) |
| 2026-12-29 | **One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization**<br><sub>Adel Zakirov</sub> | [arXiv](https://arxiv.org/abs/2612.46793) · [PDF](https://arxiv.org/pdf/2612.46793) · [Code](https://github.com/AdelZakirov/ColorMF) |
| 2026-12-29 | **Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395**<br><sub>Di Hu, Yige Xue, Xinwei Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46549) · [PDF](https://arxiv.org/pdf/2612.46549) |
| 2026-12-29 | **BlockFit: Fitting Block Summaries for Sparse Video Attention**<br><sub>Runzhou Jiang, Sheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46412) · [PDF](https://arxiv.org/pdf/2612.46412) |
| 2026-12-29 | **DiTQ: Timestep-Aware Rotation-Efficient Diffusion Transformers Quantization**<br><sub>Guanru Wang, Yuan Gao, Weizhong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46383) · [PDF](https://arxiv.org/pdf/2612.46383) |
| 2026-12-29 | **DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference**<br><sub>Morunliu Yang, Xiaoyang Weng, Yanyan Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46222) · [PDF](https://arxiv.org/pdf/2612.46222) |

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
