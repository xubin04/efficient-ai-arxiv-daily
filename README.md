# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-04 10:01 CST** · **2322 unique papers** · Newest submission: **2026-12-03**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 367 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 331 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 698 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 241 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 385 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 220 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 408 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 192 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 344 |

## Newly indexed · 2026-12-04

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **When Does a Cheaper LLM Serving Benchmark Pick the Wrong Deployment? A Preregistered Test Across Models and Engines**<br><sub>Prashant Kumar Pathak</sub> | [arXiv](https://arxiv.org/abs/2612.04608) · [PDF](https://arxiv.org/pdf/2612.04608) |
| 2026-12-02 | **Native Autoregressive Few-step Video Diffusion Model**<br><sub>Haoyu Wu, Weiyang Jin, Sijin Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04334) · [PDF](https://arxiv.org/pdf/2612.04334) |
| 2026-12-02 | **Unwrite: Deleting Records from Linear Attention Memory without Replay**<br><sub>Yihao Qiao, Sihao Hu</sub> | [arXiv](https://arxiv.org/abs/2612.04321) · [PDF](https://arxiv.org/pdf/2612.04321) · [Code](https://github.com/yihao-qiao/Unwrite) |
| 2026-12-02 | **Cadence: Regulating the Speculation Externality in LLM Serving**<br><sub>Swapnil Gandhi, Christos Kozyrakis</sub> | [arXiv](https://arxiv.org/abs/2612.04294) · [PDF](https://arxiv.org/pdf/2612.04294) |
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **Fast and Adaptive Visual Memory for Video and World Models**<br><sub>Liyuan Zhu, Chao Liu, Julius Berner et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04174) · [PDF](https://arxiv.org/pdf/2612.04174) |
| 2026-12-02 | **DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory**<br><sub>Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) |
| 2026-12-02 | **DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale**<br><sub>Sam Mady, Mohak Bhardwaj, Asif Rana et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04162) · [PDF](https://arxiv.org/pdf/2612.04162) |
| 2026-12-02 | **VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon**<br><sub>Shiwen Wang, Pengxiang Zhao, Xing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03959) · [PDF](https://arxiv.org/pdf/2612.03959) |
| 2026-12-02 | **DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models**<br><sub>Zhenglin Cheng, Peng Sun, Jun Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03900) · [PDF](https://arxiv.org/pdf/2612.03900) |
| 2026-12-02 | **SP-ViSD: Student-Paced Visual Curriculum for Self-Distillation of Vision-Language Models**<br><sub>HyungRok Jung, Ayeong Cho, Jeany Son et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03875) · [PDF](https://arxiv.org/pdf/2612.03875) |
| 2026-12-02 | **AutoCache: Agent-Designed Caching for Image and Video Generation**<br><sub>Canyu Shen, Yang Chen, Gezhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) |
| 2026-12-02 | **Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards**<br><sub>Xinwei Long, Jiankang Chen, Bin Wen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03818) · [PDF](https://arxiv.org/pdf/2612.03818) |
| 2026-12-02 | **MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation**<br><sub>Jianfeng Ding, Linfeng Tang, Hao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03783) · [PDF](https://arxiv.org/pdf/2612.03783) |
| 2026-12-02 | **DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation**<br><sub>Tianle Chen, Yizao Tang, Junhao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03708) · [PDF](https://arxiv.org/pdf/2612.03708) |
| 2026-12-02 | **Is High-Bandwidth Flash Cost-Effective? A Cross-Layer Analysis of When and Where It Pays Off in LLM Serving**<br><sub>Taixin Li, Yuhan Que, Tianyu Liao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03685) · [PDF](https://arxiv.org/pdf/2612.03685) |

[View all 51 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **367 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **AutoCache: Agentic Search for LLM Prefix Cache Compression**<br><sub>Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) |
| 2026-12-02 | **Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together**<br><sub>David G. Andersen</sub> | [arXiv](https://arxiv.org/abs/2612.03052) · [PDF](https://arxiv.org/pdf/2612.03052) |
| 2026-12-02 | **Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error**<br><sub>Shrey Shah, Rohith Kukkala</sub> | [arXiv](https://arxiv.org/abs/2612.03029) · [PDF](https://arxiv.org/pdf/2612.03029) |
| 2026-12-01 | **SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing**<br><sub>Guoqiang Yang, Yuedong Tan</sub> | [arXiv](https://arxiv.org/abs/2612.02106) · [PDF](https://arxiv.org/pdf/2612.02106) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **BitState: Language Modeling with Binary Parameters and Discrete States**<br><sub>Shiguang Wu, Quanming Yao</sub> | [arXiv](https://arxiv.org/abs/2612.01664) · [PDF](https://arxiv.org/pdf/2612.01664) |
| 2026-12-01 | **Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization**<br><sub>Yun Ye, Zhaoqi Wu, Xueshu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01389) · [PDF](https://arxiv.org/pdf/2612.01389) · [Code](https://github.com/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization) |
| 2026-12-01 | **NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes**<br><sub>Deepali Kulkarni, Amey Girdhari, Padmagirisan Sai Subramanian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01198) · [PDF](https://arxiv.org/pdf/2612.01198) |
| 2026-12-01 | **Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions**<br><sub>Lingfeng Zhang, Min Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.01009) · [PDF](https://arxiv.org/pdf/2612.01009) · [Code](https://github.com/LingfengZhang98/FairDrift) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **331 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-02 | **VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon**<br><sub>Shiwen Wang, Pengxiang Zhao, Xing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03959) · [PDF](https://arxiv.org/pdf/2612.03959) |
| 2026-12-02 | **Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards**<br><sub>Xinwei Long, Jiankang Chen, Bin Wen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03818) · [PDF](https://arxiv.org/pdf/2612.03818) |
| 2026-12-02 | **MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity**<br><sub>Yaoxin Yang, Peng Ye, Maosen Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03406) · [PDF](https://arxiv.org/pdf/2612.03406) |
| 2026-12-02 | **Time Tells Difference: Temporal Mahalanobis-Guided Token Pruning in Large Video-Language Models**<br><sub>Zhe Liu, Yuxuan Liang, Xu Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03269) · [PDF](https://arxiv.org/pdf/2612.03269) |
| 2026-12-02 | **Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays**<br><sub>Zhengle Wang, Hanxu Yan, Weizheng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02918) · [PDF](https://arxiv.org/pdf/2612.02918) |
| 2026-12-01 | **Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation**<br><sub>Zheng Liu, Kaixin Huang, Jiaxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01823) · [PDF](https://arxiv.org/pdf/2612.01823) |
| 2026-12-01 | **SERA: Coupling Representative Selection and Budget Allocation for Video Token Compression**<br><sub>Yangjian Chen, Yiting Wang, Libin Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01812) · [PDF](https://arxiv.org/pdf/2612.01812) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models**<br><sub>Chinmayee Raman, Haolin Yang, Reza Rawassizadeh</sub> | [arXiv](https://arxiv.org/abs/2612.01722) · [PDF](https://arxiv.org/pdf/2612.01722) |
| 2026-12-01 | **NOVATE: Closed-Loop Rate--Distortion Optimization for Training-Free Video Token Compression**<br><sub>Haoyu Tong, Xintong Lu, Xiangpeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01353) · [PDF](https://arxiv.org/pdf/2612.01353) |
| 2026-12-01 | **Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs**<br><sub>Kahyeon Kim, Byeonggeuk Lim, YoungBin Kim</sub> | [arXiv](https://arxiv.org/abs/2612.01178) · [PDF](https://arxiv.org/pdf/2612.01178) |
| 2026-12-01 | **Adaptive Token Selection via Dynamic Routing Tree for Video Large Language Models**<br><sub>Yixin Li, Yue Wu, Shuhui Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01154) · [PDF](https://arxiv.org/pdf/2612.01154) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **698 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **Native Autoregressive Few-step Video Diffusion Model**<br><sub>Haoyu Wu, Weiyang Jin, Sijin Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04334) · [PDF](https://arxiv.org/pdf/2612.04334) |
| 2026-12-02 | **DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models**<br><sub>Zhenglin Cheng, Peng Sun, Jun Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03900) · [PDF](https://arxiv.org/pdf/2612.03900) |
| 2026-12-02 | **SP-ViSD: Student-Paced Visual Curriculum for Self-Distillation of Vision-Language Models**<br><sub>HyungRok Jung, Ayeong Cho, Jeany Son et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03875) · [PDF](https://arxiv.org/pdf/2612.03875) |
| 2026-12-02 | **MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation**<br><sub>Jianfeng Ding, Linfeng Tang, Hao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03783) · [PDF](https://arxiv.org/pdf/2612.03783) |
| 2026-12-02 | **DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation**<br><sub>Tianle Chen, Yizao Tang, Junhao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03708) · [PDF](https://arxiv.org/pdf/2612.03708) |
| 2026-12-02 | **GLOSS-Relight: Geometry-Anchored Lighting Conditioning for One-Step Video Relighting with Source-Guided Temporal Stabilization**<br><sub>Runqi Meng, Zonghao Lin, Anqi Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03474) · [PDF](https://arxiv.org/pdf/2612.03474) |
| 2026-12-02 | **Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering**<br><sub>Yang Gao, Zuoxu Zhao, Jianshu Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03321) · [PDF](https://arxiv.org/pdf/2612.03321) |
| 2026-12-02 | **Distilling Model-Inherent Reasoning Circuit for Large Language Models**<br><sub>Wenshui Luo, Jialiang Tang, Jie Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03091) · [PDF](https://arxiv.org/pdf/2612.03091) |
| 2026-12-02 | **Distilling Language Knowledge Across Generative Processes**<br><sub>Yangtian Zhang, Yizhe Zhang, Hanqing Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03006) · [PDF](https://arxiv.org/pdf/2612.03006) |
| 2026-12-01 | **AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training**<br><sub>Cheng Wan, Chenjun Li, Haomiao Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02892) · [PDF](https://arxiv.org/pdf/2612.02892) |
| 2026-12-01 | **HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation**<br><sub>Yifan Li, Zheda Mai, Yu Kong</sub> | [arXiv](https://arxiv.org/abs/2612.02732) · [PDF](https://arxiv.org/pdf/2612.02732) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **241 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-02 | **Not Intruders, but Over-Amplified Directions: Rethinking Forgetting in LoRA and Full Fine-Tuning**<br><sub>Rongguang Liang, Renchi Yang</sub> | [arXiv](https://arxiv.org/abs/2612.03595) · [PDF](https://arxiv.org/pdf/2612.03595) |
| 2026-12-02 | **Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?**<br><sub>Ashwini Mandal, Kashish Bataju, Projan Shakya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03585) · [PDF](https://arxiv.org/pdf/2612.03585) |
| 2026-12-02 | **Axolotl: Generation of Area Forecast Discussions From AI Weather Models**<br><sub>Aristeidis Panos, John Bronskill, Rupert Menneer et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03043) · [PDF](https://arxiv.org/pdf/2612.03043) |
| 2026-12-02 | **What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers**<br><sub>Zhiyong Jin</sub> | [arXiv](https://arxiv.org/abs/2612.02912) · [PDF](https://arxiv.org/pdf/2612.02912) |
| 2026-12-01 | **HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation**<br><sub>Yifan Li, Zheda Mai, Yu Kong</sub> | [arXiv](https://arxiv.org/abs/2612.02732) · [PDF](https://arxiv.org/pdf/2612.02732) |
| 2026-12-01 | **SMART-Sharding: Scaling Per-tensor Sharding Search in LLM Training with Symbolic Dynamic Programming**<br><sub>Kimia Noorbakhsh, Samuel Kushnir, Kavya Sreedhar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02689) · [PDF](https://arxiv.org/pdf/2612.02689) |
| 2026-12-01 | **QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding**<br><sub>An Yu, Ting Yu Tsai, Yu-Fan Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02686) · [PDF](https://arxiv.org/pdf/2612.02686) |
| 2026-12-01 | **When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs**<br><sub>Ruochen Cui, Qianqian Xu, Shilong Bao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955) |
| 2026-12-01 | **SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA**<br><sub>Zhipeng Wang, Xiaofei Li, Dong Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01552) · [PDF](https://arxiv.org/pdf/2612.01552) |
| 2026-12-01 | **Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning**<br><sub>Zhenyu Li, Shuhan Dong, Ruotong Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01396) · [PDF](https://arxiv.org/pdf/2612.01396) |
| 2026-12-01 | **FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning**<br><sub>Chang Liu, Jinqian Chen, Xiangyang Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01189) · [PDF](https://arxiv.org/pdf/2612.01189) |
| 2026-11-30 | **Recovering LoRA Adapter Weights from Log-Probabilities**<br><sub>Xujun Che, Xi Niu, Haopeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00549) · [PDF](https://arxiv.org/pdf/2612.00549) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **385 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **Unwrite: Deleting Records from Linear Attention Memory without Replay**<br><sub>Yihao Qiao, Sihao Hu</sub> | [arXiv](https://arxiv.org/abs/2612.04321) · [PDF](https://arxiv.org/pdf/2612.04321) · [Code](https://github.com/yihao-qiao/Unwrite) |
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training**<br><sub>Seungyoon Lee, Seongtae Hong, Sungbin Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03679) · [PDF](https://arxiv.org/pdf/2612.03679) · [Code](https://github.com/dltmddbs100/LEAN) |
| 2026-12-02 | **AutoCache: Agentic Search for LLM Prefix Cache Compression**<br><sub>Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) |
| 2026-12-02 | **Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation**<br><sub>Jaa-Yeon Lee, Jong Chul Ye</sub> | [arXiv](https://arxiv.org/abs/2612.03240) · [PDF](https://arxiv.org/pdf/2612.03240) |
| 2026-12-02 | **PACER: Accelerating Mixture-of-Experts LLM Inference on High Bandwidth Flash Memory via Resource-Aware Expert Prefetching and Caching**<br><sub>Geraldo F. Oliveira, Ahmet Caner Yüzügüler, Renzo Andri et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02987) · [PDF](https://arxiv.org/pdf/2612.02987) |
| 2026-12-02 | **LinearSpec: Drafting from the Target&#x27;s Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models**<br><sub>Haiyu Wang, Sai Qian Zhang, Steven Li</sub> | [arXiv](https://arxiv.org/abs/2612.02985) · [PDF](https://arxiv.org/pdf/2612.02985) |
| 2026-12-01 | **SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents**<br><sub>Minkyeong Jeon, Seokju Cho, Eunju Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02447) · [PDF](https://arxiv.org/pdf/2612.02447) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **220 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **Far, Not Just Long: What Limits Long-Context Speculative Decoding**<br><sub>Xiaolin Lin, Kai-Chiang Wu, Freddy Gabbay et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03576) · [PDF](https://arxiv.org/pdf/2612.03576) |
| 2026-12-02 | **LinearSpec: Drafting from the Target&#x27;s Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models**<br><sub>Haiyu Wang, Sai Qian Zhang, Steven Li</sub> | [arXiv](https://arxiv.org/abs/2612.02985) · [PDF](https://arxiv.org/pdf/2612.02985) |
| 2026-12-01 | **RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding**<br><sub>Yunhao Wang, Hongyu Zhao, Zhenjia Mo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01990) · [PDF](https://arxiv.org/pdf/2612.01990) |
| 2026-12-01 | **Prompt-Based Speculative Decoding for Grammatical Error Correction**<br><sub>Ryszard Staruch, Filip Graliński</sub> | [arXiv](https://arxiv.org/abs/2612.01605) · [PDF](https://arxiv.org/pdf/2612.01605) · [Code](https://github.com/richardxoldman/gec-speculative-decoding) |
| 2026-12-01 | **Redraft, Don&#x27;t Resample: When Test-Time Compute Scales in Generative 3D Reconstruction**<br><sub>Xinrun Li, Jianyun Xu, Xingliang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01457) · [PDF](https://arxiv.org/pdf/2612.01457) |
| 2026-11-30 | **Scaling Proactive Compute: When Agents Anticipate the Task**<br><sub>Shayan Talaei, Gino Chiaranaipanich, Amirreza Zeinali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00191) · [PDF](https://arxiv.org/pdf/2612.00191) |
| 2026-11-30 | **ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding**<br><sub>Ziyang Ma, Zihong Zhang, Lefei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40301) · [PDF](https://arxiv.org/pdf/2611.40301) · [Code](https://github.com/whucs21Mzy/ReCue) |
| 2026-11-29 | **Forget Faster, Think Shorter: Efficient Reasoning from Recurrent Memory in Hybrid Language Models**<br><sub>Md Jueal Mia, M. Hadi Amini</sub> | [arXiv](https://arxiv.org/abs/2611.40077) · [PDF](https://arxiv.org/pdf/2611.40077) |
| 2026-11-29 | **Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding**<br><sub>Chao Fang, Xiaodong Liu, Robin Geens et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39994) · [PDF](https://arxiv.org/pdf/2611.39994) |
| 2026-11-28 | **Tetris: Accelerating Composable Test-Time Scaling on GPU-PIM Systems via Adaptive Mapping, Control, and Memory Management**<br><sub>Shengxuan Qiu, Haochen Huang, Tenghao Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38943) · [PDF](https://arxiv.org/pdf/2611.38943) |
| 2026-11-28 | **JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference**<br><sub>Zijian Wen, Liangkun Chen, Jiamin Cao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38629) · [PDF](https://arxiv.org/pdf/2611.38629) · [Code](https://github.com/Wenz0101/JS2) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **408 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-02 | **When Does a Cheaper LLM Serving Benchmark Pick the Wrong Deployment? A Preregistered Test Across Models and Engines**<br><sub>Prashant Kumar Pathak</sub> | [arXiv](https://arxiv.org/abs/2612.04608) · [PDF](https://arxiv.org/pdf/2612.04608) |
| 2026-12-02 | **Cadence: Regulating the Speculation Externality in LLM Serving**<br><sub>Swapnil Gandhi, Christos Kozyrakis</sub> | [arXiv](https://arxiv.org/abs/2612.04294) · [PDF](https://arxiv.org/pdf/2612.04294) |
| 2026-12-02 | **DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale**<br><sub>Sam Mady, Mohak Bhardwaj, Asif Rana et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04162) · [PDF](https://arxiv.org/pdf/2612.04162) |
| 2026-12-02 | **Is High-Bandwidth Flash Cost-Effective? A Cross-Layer Analysis of When and Where It Pays Off in LLM Serving**<br><sub>Taixin Li, Yuhan Que, Tianyu Liao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03685) · [PDF](https://arxiv.org/pdf/2612.03685) |
| 2026-12-02 | **AutoCache: Agentic Search for LLM Prefix Cache Compression**<br><sub>Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) |
| 2026-12-02 | **Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together**<br><sub>David G. Andersen</sub> | [arXiv](https://arxiv.org/abs/2612.03052) · [PDF](https://arxiv.org/pdf/2612.03052) |
| 2026-12-02 | **Multi-Signal Internal-State Online Quality Monitoring for LLM Serving**<br><sub>Yibo Zhao, Nengneng Yu, Sixian Xiong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03021) · [PDF](https://arxiv.org/pdf/2612.03021) |
| 2026-12-02 | **PACER: Accelerating Mixture-of-Experts LLM Inference on High Bandwidth Flash Memory via Resource-Aware Expert Prefetching and Caching**<br><sub>Geraldo F. Oliveira, Ahmet Caner Yüzügüler, Renzo Andri et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02987) · [PDF](https://arxiv.org/pdf/2612.02987) |
| 2026-12-02 | **LinearSpec: Drafting from the Target&#x27;s Memory for Long-Context Speculative Decoding in Hybrid Vision-Language Models**<br><sub>Haiyu Wang, Sai Qian Zhang, Steven Li</sub> | [arXiv](https://arxiv.org/abs/2612.02985) · [PDF](https://arxiv.org/pdf/2612.02985) |
| 2026-12-01 | **$μ$Smith: An Agentic Factory for the Fastest Specialized LLM Serving Engines**<br><sub>Yaoyao Ding, Qidong Su, Baorun Mu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02898) · [PDF](https://arxiv.org/pdf/2612.02898) |
| 2026-12-01 | **Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking**<br><sub>Lei Huang, Jingrong Xie, Peiying Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02056) · [PDF](https://arxiv.org/pdf/2612.02056) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **192 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory**<br><sub>Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) |
| 2026-12-02 | **AutoCache: Agent-Designed Caching for Image and Video Generation**<br><sub>Canyu Shen, Yang Chen, Gezhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) |
| 2026-12-02 | **Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation**<br><sub>Jaa-Yeon Lee, Jong Chul Ye</sub> | [arXiv](https://arxiv.org/abs/2612.03240) · [PDF](https://arxiv.org/pdf/2612.03240) |
| 2026-12-02 | **FastDIRE: Accelerating Diffusion-Generated Image Detection with Multi-Level Reconstruction Errors**<br><sub>Jingye Li, Hongyi Zhou, Yangjun Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03220) · [PDF](https://arxiv.org/pdf/2612.03220) |
| 2026-12-02 | **Shallow Training, Deep Gains: Scaling Reward Fine-Tuning Across Depths in Looped Models**<br><sub>Boshi Zhang, SiYuan Ma, Yudong Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03067) · [PDF](https://arxiv.org/pdf/2612.03067) |
| 2026-12-01 | **Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching**<br><sub>Yazan Masoud, Anand Jayarajan, Gennady Pekhimenko</sub> | [arXiv](https://arxiv.org/abs/2612.02624) · [PDF](https://arxiv.org/pdf/2612.02624) |
| 2026-12-01 | **Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers**<br><sub>Shangye Song, Yun Sing Koh, Xinyu Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.02451) · [PDF](https://arxiv.org/pdf/2612.02451) |
| 2026-11-30 | **HERON: Electrocardiogram Reconstruction from Photoplethysmography with Multimodal Conditioning**<br><sub>Shuitsu Koyama, Shuntaro Suzuki, Shunya Nagashima</sub> | [arXiv](https://arxiv.org/abs/2612.00225) · [PDF](https://arxiv.org/pdf/2612.00225) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **344 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **Native Autoregressive Few-step Video Diffusion Model**<br><sub>Haoyu Wu, Weiyang Jin, Sijin Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04334) · [PDF](https://arxiv.org/pdf/2612.04334) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **Fast and Adaptive Visual Memory for Video and World Models**<br><sub>Liyuan Zhu, Chao Liu, Julius Berner et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04174) · [PDF](https://arxiv.org/pdf/2612.04174) |
| 2026-12-02 | **DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory**<br><sub>Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) |
| 2026-12-02 | **DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models**<br><sub>Zhenglin Cheng, Peng Sun, Jun Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03900) · [PDF](https://arxiv.org/pdf/2612.03900) |
| 2026-12-02 | **AutoCache: Agent-Designed Caching for Image and Video Generation**<br><sub>Canyu Shen, Yang Chen, Gezhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) |
| 2026-12-02 | **MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation**<br><sub>Jianfeng Ding, Linfeng Tang, Hao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03783) · [PDF](https://arxiv.org/pdf/2612.03783) |
| 2026-12-02 | **DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation**<br><sub>Tianle Chen, Yizao Tang, Junhao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03708) · [PDF](https://arxiv.org/pdf/2612.03708) |
| 2026-12-02 | **GLOSS-Relight: Geometry-Anchored Lighting Conditioning for One-Step Video Relighting with Source-Guided Temporal Stabilization**<br><sub>Runqi Meng, Zonghao Lin, Anqi Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03474) · [PDF](https://arxiv.org/pdf/2612.03474) |
| 2026-12-02 | **Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics**<br><sub>Xin Li, Yuchen Xie, Hao Jiang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03471) · [PDF](https://arxiv.org/pdf/2612.03471) |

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
