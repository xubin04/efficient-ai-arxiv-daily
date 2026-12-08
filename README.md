# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-08 19:53 CST** · **2482 unique papers** · Newest submission: **2026-12-07**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 380 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 364 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 746 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 259 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 410 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 233 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 429 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 207 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 385 |

## Newly indexed · 2026-12-08

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation**<br><sub>Zixiang Zhao, Yanfei Gong, Hyojun Go et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11706) · [PDF](https://arxiv.org/pdf/2612.11706) |
| 2026-12-07 | **Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps**<br><sub>Chih-Hao Lin, Jin Huang, Haoxiang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) |
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics**<br><sub>Olivier Gandouet, Paul Kelendji, Armelle Jezequel et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11667) · [PDF](https://arxiv.org/pdf/2612.11667) |
| 2026-12-07 | **UniWAVE: Unifying World as Video for Embodied Intelligence**<br><sub>Yikun Miao, Hongrui Yin, Zhiming Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11656) · [PDF](https://arxiv.org/pdf/2612.11656) |
| 2026-12-07 | **Inference-Time Self-Aligned Drift for Few-Step Flow Matching**<br><sub>Shigui Li, Jian Xu, Wei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11580) · [PDF](https://arxiv.org/pdf/2612.11580) |
| 2026-12-07 | **LoopMax: Aggressive Speculative Decoding for Looped Transformers**<br><sub>Haiquan Lu, Zigeng Chen, Xinchao Wang</sub> | [arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) |
| 2026-12-07 | **AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation**<br><sub>Jiahao Tian, Qingsong Xie, Zhifeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11383) · [PDF](https://arxiv.org/pdf/2612.11383) |
| 2026-12-07 | **Estimating the Energy of LLM Inference Services on Unmeasured GPUs**<br><sub>Mauricio Fadel Argerich, Jonathan Fürst, Marta Patiño-Martínez</sub> | [arXiv](https://arxiv.org/abs/2612.11374) · [PDF](https://arxiv.org/pdf/2612.11374) |
| 2026-12-07 | **cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding**<br><sub>Qi He, Yiyang Fang, Minghao Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11346) · [PDF](https://arxiv.org/pdf/2612.11346) · [Code](https://github.com/H0key-22/cd1) |
| 2026-12-07 | **StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation**<br><sub>Hongbo Liu, Peixian Chen, Kai Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11333) · [PDF](https://arxiv.org/pdf/2612.11333) |
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload**<br><sub>Jie Dai, Meng Hao, Weizhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196) |
| 2026-12-07 | **LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction**<br><sub>Xiaofeng Mao, Peijia Lin, Shaohao Rui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) |
| 2026-12-07 | **Prior-informed Design: Text-to-Design Generation with Multimodal Priors**<br><sub>Shirong Yang, Ying Cao</sub> | [arXiv](https://arxiv.org/abs/2612.10989) · [PDF](https://arxiv.org/pdf/2612.10989) |
| 2026-12-07 | **Echo Distillation: Language Model Self-Improvement with Repeated Teacher Prompts**<br><sub>Deniz Özcan</sub> | [arXiv](https://arxiv.org/abs/2612.10980) · [PDF](https://arxiv.org/pdf/2612.10980) |
| 2026-12-07 | **Hands-on Policy Distillation for Diffusion**<br><sub>Kuanning Wang, Tianyi Xu, Chuyu Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10977) · [PDF](https://arxiv.org/pdf/2612.10977) |
| 2026-12-07 | **Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs**<br><sub>Weiyang Huang, Xuefeng Bai, Kehai Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10965) · [PDF](https://arxiv.org/pdf/2612.10965) · [Code](https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient) |
| 2026-12-07 | **Meta-Learning for Token-level Visual Evidence Selection in On-Policy Self-Distillation**<br><sub>Shouang Wei, Shuzhen Bi, Renzhong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10933) · [PDF](https://arxiv.org/pdf/2612.10933) · [Code](https://github.com/ECNU-RAIL/TROVE) |
| 2026-12-07 | **Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits**<br><sub>Zhaoqun Sun, Ningyi Xie, Jinshan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10917) · [PDF](https://arxiv.org/pdf/2612.10917) |

[View all 86 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **380 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure**<br><sub>Guang, Yuan, Qisheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291) |
| 2026-12-07 | **Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models**<br><sub>Xiangpeng Deng, Jie Fu, Wendy Hui Wang</sub> | [arXiv](https://arxiv.org/abs/2612.10185) · [PDF](https://arxiv.org/pdf/2612.10185) |
| 2026-12-06 | **GALA: Global Amortized Latent Attention for KV Cache Compression**<br><sub>Guang Yang, Fengchen Liu</sub> | [arXiv](https://arxiv.org/abs/2612.10105) · [PDF](https://arxiv.org/pdf/2612.10105) |
| 2026-12-05 | **LLMGD: Compressing LLMs with Layerwise Geodesic Distances**<br><sub>Soumen Sikder Shuvo, Jinwen Wu, Zhuo Feng</sub> | [arXiv](https://arxiv.org/abs/2612.09079) · [PDF](https://arxiv.org/pdf/2612.09079) |
| 2026-12-05 | **Dhīr: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs**<br><sub>Sashikumaar Ganesan, Paranidharan M, Pinakin Choudhary et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09052) · [PDF](https://arxiv.org/pdf/2612.09052) |
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |
| 2026-12-04 | **GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs**<br><sub>Chenyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.07240) · [PDF](https://arxiv.org/pdf/2612.07240) |
| 2026-12-04 | **Shall I Uncensor Thee Now or Later? A Tale of Abliteration and Quantization**<br><sub>Richard J. Young</sub> | [arXiv](https://arxiv.org/abs/2612.06673) · [PDF](https://arxiv.org/pdf/2612.06673) |
| 2026-12-03 | **Fixed-Point Smoothing for Group-Wise Quantization**<br><sub>Ba-Thinh Lam, Tam Ngoc-Bang Nguyen, Jingyi Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05140) · [PDF](https://arxiv.org/pdf/2612.05140) |
| 2026-12-03 | **A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier**<br><sub>Haotian Gao, Feng Zhang, Changya Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04985) · [PDF](https://arxiv.org/pdf/2612.04985) · [Code](https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization) |
| 2026-12-03 | **CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization**<br><sub>Hongyaoxing Gu, Keke Li, Zhuoyuan Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04850) · [PDF](https://arxiv.org/pdf/2612.04850) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **364 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation**<br><sub>Zixiang Zhao, Yanfei Gong, Hyojun Go et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11706) · [PDF](https://arxiv.org/pdf/2612.11706) |
| 2026-12-07 | **PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition**<br><sub>Shuai Lyu, Guoxin Zhang, Ruiling Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10826) · [PDF](https://arxiv.org/pdf/2612.10826) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |
| 2026-12-07 | **Text-Residual Visual Token Pruning for Efficient Vision-Language Models via Reinforcement Learning**<br><sub>Huawei Ji, Junran Zhang, Baixi Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10406) · [PDF](https://arxiv.org/pdf/2612.10406) · [Code](https://github.com/JHW5981/RLTR) |
| 2026-12-07 | **How Far Should a VLM Rely on the Query? Calibrating the Reliability of Query Relevance for Visual Token Pruning**<br><sub>Jaehoon Lee, Mingi Jung, Eunji Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10361) · [PDF](https://arxiv.org/pdf/2612.10361) |
| 2026-12-07 | **Every Token Counts: Mass-Preserving Visual Token Compression for Video LLMs**<br><sub>Huacong Tang, Fang Sun, Zhou Ziheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10261) · [PDF](https://arxiv.org/pdf/2612.10261) |
| 2026-12-07 | **YOYO: Training-Free Revisable Visual Token Compression for Video LLMs**<br><sub>Rui Yang, Yiran Qiao, Linlin Hou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10203) · [PDF](https://arxiv.org/pdf/2612.10203) |
| 2026-12-06 | **Sample-Efficient Self-Training and Self-Play for Large Language Models**<br><sub>Deep Shah, Nehal Kathrotia</sub> | [arXiv](https://arxiv.org/abs/2612.10086) · [PDF](https://arxiv.org/pdf/2612.10086) |
| 2026-12-06 | **CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement**<br><sub>Ga-Chun Lin, Toshiyuki Ichiba, Sameer Deshmukh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09817) · [PDF](https://arxiv.org/pdf/2612.09817) |
| 2026-12-06 | **UAVLM: Efficient Real-Time VLMs for UAVs through Content-Aware Token Pruning**<br><sub>Minne A. Schalekamp, Alexander van der Werff, Maruf A. Dhali</sub> | [arXiv](https://arxiv.org/abs/2612.09590) · [PDF](https://arxiv.org/pdf/2612.09590) |
| 2026-12-05 | **TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets**<br><sub>Hossein Entezari Zarch, Lingyi Liu, Binh Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09221) · [PDF](https://arxiv.org/pdf/2612.09221) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **746 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps**<br><sub>Chih-Hao Lin, Jin Huang, Haoxiang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) |
| 2026-12-07 | **SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics**<br><sub>Olivier Gandouet, Paul Kelendji, Armelle Jezequel et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11667) · [PDF](https://arxiv.org/pdf/2612.11667) |
| 2026-12-07 | **Inference-Time Self-Aligned Drift for Few-Step Flow Matching**<br><sub>Shigui Li, Jian Xu, Wei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11580) · [PDF](https://arxiv.org/pdf/2612.11580) |
| 2026-12-07 | **StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation**<br><sub>Hongbo Liu, Peixian Chen, Kai Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11333) · [PDF](https://arxiv.org/pdf/2612.11333) |
| 2026-12-07 | **LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction**<br><sub>Xiaofeng Mao, Peijia Lin, Shaohao Rui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) |
| 2026-12-07 | **Echo Distillation: Language Model Self-Improvement with Repeated Teacher Prompts**<br><sub>Deniz Özcan</sub> | [arXiv](https://arxiv.org/abs/2612.10980) · [PDF](https://arxiv.org/pdf/2612.10980) |
| 2026-12-07 | **Hands-on Policy Distillation for Diffusion**<br><sub>Kuanning Wang, Tianyi Xu, Chuyu Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10977) · [PDF](https://arxiv.org/pdf/2612.10977) |
| 2026-12-07 | **Meta-Learning for Token-level Visual Evidence Selection in On-Policy Self-Distillation**<br><sub>Shouang Wei, Shuzhen Bi, Renzhong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10933) · [PDF](https://arxiv.org/pdf/2612.10933) · [Code](https://github.com/ECNU-RAIL/TROVE) |
| 2026-12-07 | **Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation**<br><sub>Yijing Cui, Conglang Zhang, Zihao Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10879) · [PDF](https://arxiv.org/pdf/2612.10879) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning**<br><sub>Ruijie Du, Yanning Shen</sub> | [arXiv](https://arxiv.org/abs/2612.10638) · [PDF](https://arxiv.org/pdf/2612.10638) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **259 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction**<br><sub>Xiaofeng Mao, Peijia Lin, Shaohao Rui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) |
| 2026-12-07 | **Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits**<br><sub>Zhaoqun Sun, Ningyi Xie, Jinshan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10917) · [PDF](https://arxiv.org/pdf/2612.10917) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views**<br><sub>Tingjun Li, He Guan, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10796) · [PDF](https://arxiv.org/pdf/2612.10796) |
| 2026-12-07 | **Lightweight Structured Chain-of-Thought Learning for Low-Resource Taiwanese Hokkien ASR**<br><sub>Wei-Jun Mao, Kuan-Tang Huang, Tien-Hong Lo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10578) · [PDF](https://arxiv.org/pdf/2612.10578) |
| 2026-12-07 | **PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities**<br><sub>Yuqi Ji, Junjie Ke, Kaifan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10402) · [PDF](https://arxiv.org/pdf/2612.10402) · [Code](https://github.com/Jandsome/PaCoLA) |
| 2026-12-07 | **Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons**<br><sub>Zihao He, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.10365) · [PDF](https://arxiv.org/pdf/2612.10365) · [Code](https://github.com/RedRoman/Omni-H3-AV) |
| 2026-12-07 | **HERA: High Effective Rank Adaptation via Kronecker-Structured Bases for Parameter-Efficient Fine-Tuning**<br><sub>Changya Li, Xiaotong Zhang, Haotian Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10249) · [PDF](https://arxiv.org/pdf/2612.10249) |
| 2026-12-05 | **Beyond Activation Snapshots: Interpreting Sparse Autoencoder Features through Natural Visual Trajectories**<br><sub>Jiayuan Zhang, Quanshi Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.09091) · [PDF](https://arxiv.org/pdf/2612.09091) |
| 2026-12-04 | **Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts**<br><sub>Yuyang Zhang, Yuxin Li</sub> | [arXiv](https://arxiv.org/abs/2612.07748) · [PDF](https://arxiv.org/pdf/2612.07748) · [Code](https://github.com/dwe-lab/DWC) |
| 2026-12-04 | **Embedding Metagenomes via Parameter-Efficient Fine-Tuning**<br><sub>Theo Karaboghossian, Yann Chevaleyre, Kaiyuan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07352) · [PDF](https://arxiv.org/pdf/2612.07352) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **410 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload**<br><sub>Jie Dai, Meng Hao, Weizhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |
| 2026-12-06 | **GALA: Global Amortized Latent Attention for KV Cache Compression**<br><sub>Guang Yang, Fengchen Liu</sub> | [arXiv](https://arxiv.org/abs/2612.10105) · [PDF](https://arxiv.org/pdf/2612.10105) |
| 2026-12-06 | **MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving**<br><sub>Weiqi Xu, Weiwei Chen, Xunhao Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09588) · [PDF](https://arxiv.org/pdf/2612.09588) |
| 2026-12-06 | **Making Self-Play Generalize for LLM Recursive Self-Improvement**<br><sub>Xiaoxian Duan</sub> | [arXiv](https://arxiv.org/abs/2612.09570) · [PDF](https://arxiv.org/pdf/2612.09570) |
| 2026-12-06 | **BitAcc: An End-to-End High-Performance Processing-Near-Memory BitNet Decoding Accelerator**<br><sub>Zhihao Zhou, Shengzhe Lyu, Haocong Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09494) · [PDF](https://arxiv.org/pdf/2612.09494) · [Code](https://github.com/Jihochau/bitacc_release) |
| 2026-12-05 | **TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets**<br><sub>Hossein Entezari Zarch, Lingyi Liu, Binh Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09221) · [PDF](https://arxiv.org/pdf/2612.09221) |
| 2026-12-05 | **Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs**<br><sub>Yanlin Qi, Jingze Shi, Sijie Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09048) · [PDF](https://arxiv.org/pdf/2612.09048) · [Code](https://github.com/amy-77/Scale) |
| 2026-12-05 | **GlanceAttn: Glance-Compensated Sparse Attention for Fast and Accurate Video Diffusion**<br><sub>Enhuai Liu, Yunke Wang, Chuyang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08952) · [PDF](https://arxiv.org/pdf/2612.08952) |
| 2026-12-05 | **QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction**<br><sub>Bao Nguyen, Hieu Trung Nguyen, Dimitris Tsaras et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08713) · [PDF](https://arxiv.org/pdf/2612.08713) · [Code](https://github.com/nguyenngocbaocmt02/QUILL) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **233 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **LoopMax: Aggressive Speculative Decoding for Looped Transformers**<br><sub>Haiquan Lu, Zigeng Chen, Xinchao Wang</sub> | [arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) |
| 2026-12-07 | **cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding**<br><sub>Qi He, Yiyang Fang, Minghao Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11346) · [PDF](https://arxiv.org/pdf/2612.11346) · [Code](https://github.com/H0key-22/cd1) |
| 2026-12-07 | **Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs**<br><sub>Weiyang Huang, Xuefeng Bai, Kehai Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10965) · [PDF](https://arxiv.org/pdf/2612.10965) · [Code](https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient) |
| 2026-12-06 | **EAAR: Reliability-Controlled Verification for Visual Autoregressive Speculative Decoding**<br><sub>Zhenbang Ren, Jingyu Li, Juntao Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09566) · [PDF](https://arxiv.org/pdf/2612.09566) |
| 2026-12-06 | **Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models**<br><sub>Jiayi Chen, Guiling Wang</sub> | [arXiv](https://arxiv.org/abs/2612.09347) · [PDF](https://arxiv.org/pdf/2612.09347) |
| 2026-12-05 | **SimpleFold2: Efficient Biomolecular Co-folding with Transformers**<br><sub>Yuyang Wang, Rohit Dilip, Joshua M. Susskind et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08478) · [PDF](https://arxiv.org/pdf/2612.08478) |
| 2026-12-04 | **Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models**<br><sub>Vadim Alperovich, Bulat Sharipov, Ilya Makarov et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08309) · [PDF](https://arxiv.org/pdf/2612.08309) |
| 2026-12-04 | **SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding**<br><sub>Chenghao Liu, Chengbo Zhan, Hui Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08211) · [PDF](https://arxiv.org/pdf/2612.08211) |
| 2026-12-03 | **Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models**<br><sub>Jipeng Li, Yanning Shen</sub> | [arXiv](https://arxiv.org/abs/2612.06600) · [PDF](https://arxiv.org/pdf/2612.06600) |
| 2026-12-03 | **Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets**<br><sub>Xinxin Zhang, Pu Zhao, Cheng Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05672) · [PDF](https://arxiv.org/pdf/2612.05672) |
| 2026-12-03 | **LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs**<br><sub>Zhe Dong, Guanyu Cai, Jiliang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.05572) · [PDF](https://arxiv.org/pdf/2612.05572) |
| 2026-12-03 | **CurveK: Throughput-Curve Estimation for Batched Speculative Decoding**<br><sub>Guanghui Wang, Ting Ma, Zhiyong Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05252) · [PDF](https://arxiv.org/pdf/2612.05252) · [Code](https://github.com/Alibaba-VELLDEPTH/CurveK) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **429 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **Estimating the Energy of LLM Inference Services on Unmeasured GPUs**<br><sub>Mauricio Fadel Argerich, Jonathan Fürst, Marta Patiño-Martínez</sub> | [arXiv](https://arxiv.org/abs/2612.11374) · [PDF](https://arxiv.org/pdf/2612.11374) |
| 2026-12-07 | **SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload**<br><sub>Jie Dai, Meng Hao, Weizhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196) |
| 2026-12-07 | **Sillage: Fast Serving of Block-Diffusion Mixture-of-Experts Language Models**<br><sub>Sungyoon Kim, Ki-Hwan Kim, Youngjun Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10463) · [PDF](https://arxiv.org/pdf/2612.10463) |
| 2026-12-07 | **AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure**<br><sub>Guang, Yuan, Qisheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291) |
| 2026-12-06 | **Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving**<br><sub>Chao Wang, Ye Liu, Siyu Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10091) · [PDF](https://arxiv.org/pdf/2612.10091) |
| 2026-12-06 | **FACT: High-throughput Constrained Decoding for Agent Function Call Serving via GPU Acceleration**<br><sub>Ziheng Qin, Jiuchen Shi, Zhiyuan Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09790) · [PDF](https://arxiv.org/pdf/2612.09790) |
| 2026-12-06 | **MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving**<br><sub>Weiqi Xu, Weiwei Chen, Xunhao Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09588) · [PDF](https://arxiv.org/pdf/2612.09588) |
| 2026-12-05 | **Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs**<br><sub>Yanlin Qi, Jingze Shi, Sijie Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09048) · [PDF](https://arxiv.org/pdf/2612.09048) · [Code](https://github.com/amy-77/Scale) |
| 2026-12-04 | **SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding**<br><sub>Chenghao Liu, Chengbo Zhan, Hui Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08211) · [PDF](https://arxiv.org/pdf/2612.08211) |
| 2026-12-04 | **CENT$: Cost-Efficient Token Serving at Scale**<br><sub>Hakbeom Jang, Inho Song, Younghun Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07902) · [PDF](https://arxiv.org/pdf/2612.07902) |
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **207 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation**<br><sub>Jiahao Tian, Qingsong Xie, Zhifeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11383) · [PDF](https://arxiv.org/pdf/2612.11383) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **RegGraft: Region-Aware Block Reuse in Diffusion Transformers**<br><sub>Donghao Song, Dongxiao Hu, Yaoxu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10774) · [PDF](https://arxiv.org/pdf/2612.10774) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |
| 2026-12-07 | **Scaling Event-Based Deblurring Supervision via Event-Guided Reblurring**<br><sub>Yuhwan Jeong, Hoonhee Cho, Kuk-Jin Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.10575) · [PDF](https://arxiv.org/pdf/2612.10575) |
| 2026-12-06 | **ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders**<br><sub>Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09748) · [PDF](https://arxiv.org/pdf/2612.09748) |
| 2026-12-05 | **TeleServe: Serving Interactive Action-Conditioned World Models for Fast Visual Responses**<br><sub>Wenbin Li, Hao Du, Yuankai Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08979) · [PDF](https://arxiv.org/pdf/2612.08979) |
| 2026-12-05 | **FRESH: Keeping Residual Caches Fresh to Track Full Attention in Sparse Diffusion Transformers**<br><sub>Chengwu Long, Lichen Ma, Yu He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08694) · [PDF](https://arxiv.org/pdf/2612.08694) |
| 2026-12-04 | **Rider: Effective Acceleration of Rollback-Capable Diffusion Language Models**<br><sub>Xuning He, Qingyuan Shi, Binghuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07680) · [PDF](https://arxiv.org/pdf/2612.07680) |
| 2026-12-04 | **REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing**<br><sub>Jingxuan He, Siyu Xu, Yunke Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07412) · [PDF](https://arxiv.org/pdf/2612.07412) |
| 2026-12-04 | **SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction**<br><sub>Zheng Fang, Hongyang He, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07278) · [PDF](https://arxiv.org/pdf/2612.07278) |
| 2026-12-03 | **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration**<br><sub>Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06318) · [PDF](https://arxiv.org/pdf/2612.06318) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **385 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-07 | **Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation**<br><sub>Zixiang Zhao, Yanfei Gong, Hyojun Go et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11706) · [PDF](https://arxiv.org/pdf/2612.11706) |
| 2026-12-07 | **Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps**<br><sub>Chih-Hao Lin, Jin Huang, Haoxiang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) |
| 2026-12-07 | **UniWAVE: Unifying World as Video for Embodied Intelligence**<br><sub>Yikun Miao, Hongrui Yin, Zhiming Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11656) · [PDF](https://arxiv.org/pdf/2612.11656) |
| 2026-12-07 | **Inference-Time Self-Aligned Drift for Few-Step Flow Matching**<br><sub>Shigui Li, Jian Xu, Wei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11580) · [PDF](https://arxiv.org/pdf/2612.11580) |
| 2026-12-07 | **AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation**<br><sub>Jiahao Tian, Qingsong Xie, Zhifeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11383) · [PDF](https://arxiv.org/pdf/2612.11383) |
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **Prior-informed Design: Text-to-Design Generation with Multimodal Priors**<br><sub>Shirong Yang, Ying Cao</sub> | [arXiv](https://arxiv.org/abs/2612.10989) · [PDF](https://arxiv.org/pdf/2612.10989) |
| 2026-12-07 | **Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation**<br><sub>Yijing Cui, Conglang Zhang, Zihao Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10879) · [PDF](https://arxiv.org/pdf/2612.10879) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views**<br><sub>Tingjun Li, He Guan, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10796) · [PDF](https://arxiv.org/pdf/2612.10796) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |
| 2026-12-07 | **Coarse-to-Sparse Diffusion for Efficient Image and Video Generation**<br><sub>Howard Xiao, Weiwei Wu, Gordon Wetzstein</sub> | [arXiv](https://arxiv.org/abs/2612.10446) · [PDF](https://arxiv.org/pdf/2612.10446) |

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
