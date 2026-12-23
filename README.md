# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-23 15:17 CST** · **2984 unique papers** · Newest submission: **2026-12-22**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 446 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 433 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 866 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 312 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 503 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 291 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 558 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 236 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 453 |

## Newly indexed · 2026-12-23

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference**<br><sub>Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37607) · [PDF](https://arxiv.org/pdf/2612.37607) · [Code](https://github.com/hungchun0201/attunekv-release) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents**<br><sub>Heng You, Jinyi Liu, Haoran Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37536) · [PDF](https://arxiv.org/pdf/2612.37536) |
| 2026-12-22 | **Two-pass Trajectory Calibration for Post-training Quantization**<br><sub>Josep Peiró Ramos, Ola Karlstad, Adrian Duric et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37417) · [PDF](https://arxiv.org/pdf/2612.37417) · [Code](https://github.com/JosepPeiro/2PTC) |
| 2026-12-22 | **HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent**<br><sub>Yufei Chen, Yukun Zhao, Lingyong Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37194) · [PDF](https://arxiv.org/pdf/2612.37194) |
| 2026-12-22 | **Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes**<br><sub>Achref Rebai, Marco Canini</sub> | [arXiv](https://arxiv.org/abs/2612.36934) · [PDF](https://arxiv.org/pdf/2612.36934) |
| 2026-12-22 | **VG-HBM: A Variable-Granularity High Bandwidth Memory for Heterogeneous Spatial Locality**<br><sub>Seungmin Baek, Hwayong Nam, Jumin Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36913) · [PDF](https://arxiv.org/pdf/2612.36913) |
| 2026-12-22 | **DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation**<br><sub>Zikang Zhu, Weikang Meng, Zheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.36908) · [PDF](https://arxiv.org/pdf/2612.36908) · [Code](https://github.com/ZikangZhu-02/DepthQuant) |
| 2026-12-22 | **AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads**<br><sub>Lang Tian, Yingping Cui</sub> | [arXiv](https://arxiv.org/abs/2612.36901) · [PDF](https://arxiv.org/pdf/2612.36901) |
| 2026-12-22 | **RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech**<br><sub>Seungbeom Kim, Junwon Moon, Hoseong Ahn et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890) · [Code](https://github.com/slpr-lab/RAPID) |
| 2026-12-22 | **WhereMoves: Informative and Efficient Point Trajectory WAMs by Anticipating Where Motion Will Occur**<br><sub>Om Khangaonkar, Ahmadreza Moradipari, Kyungtae Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36837) · [PDF](https://arxiv.org/pdf/2612.36837) |
| 2026-12-22 | **Measuring and Improving Sparse Autoencoder Monosemanticity**<br><sub>Yunhang Yao, Shijie Ren, Haoyang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36745) · [PDF](https://arxiv.org/pdf/2612.36745) |
| 2026-12-22 | **Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning**<br><sub>Augusto B. Corrêa, Luckeciano C. Melo, André G. Pereira et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36734) · [PDF](https://arxiv.org/pdf/2612.36734) |
| 2026-12-22 | **When Does Waiting Save Energy in Interactive LLM Serving?**<br><sub>Hanbo Ma, Zhongguo Li, Zezhi Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36686) · [PDF](https://arxiv.org/pdf/2612.36686) |
| 2026-12-22 | **Accelerating R3GANs**<br><sub>Mohamed Elashmouney, Maurizio Filippone</sub> | [arXiv](https://arxiv.org/abs/2612.36603) · [PDF](https://arxiv.org/pdf/2612.36603) |
| 2026-12-22 | **OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning**<br><sub>Naiming Liu, Zhiheng Wu, Weixiang Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36580) · [PDF](https://arxiv.org/pdf/2612.36580) |
| 2026-12-22 | **Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing**<br><sub>Qingyu Li, Lichao Mou</sub> | [arXiv](https://arxiv.org/abs/2612.36568) · [PDF](https://arxiv.org/pdf/2612.36568) |
| 2026-12-22 | **CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue**<br><sub>Yun Hong, Yan Zhou, Yang Feng</sub> | [arXiv](https://arxiv.org/abs/2612.36528) · [PDF](https://arxiv.org/pdf/2612.36528) |
| 2026-12-22 | **Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation**<br><sub>Linhao Zhong, Huanyi Zheng, Liyang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36522) · [PDF](https://arxiv.org/pdf/2612.36522) |
| 2026-12-22 | **SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving**<br><sub>Hyejung Hwang, Jaeyoung Sim, Yuhsing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36498) · [PDF](https://arxiv.org/pdf/2612.36498) |

[View all 53 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **446 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Two-pass Trajectory Calibration for Post-training Quantization**<br><sub>Josep Peiró Ramos, Ola Karlstad, Adrian Duric et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37417) · [PDF](https://arxiv.org/pdf/2612.37417) · [Code](https://github.com/JosepPeiro/2PTC) |
| 2026-12-22 | **DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation**<br><sub>Zikang Zhu, Weikang Meng, Zheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.36908) · [PDF](https://arxiv.org/pdf/2612.36908) · [Code](https://github.com/ZikangZhu-02/DepthQuant) |
| 2026-12-22 | **AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation**<br><sub>Sangwoo Kwon, Seojune Lee, Juyoung Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36316) · [PDF](https://arxiv.org/pdf/2612.36316) |
| 2026-12-22 | **G-ECVQ: Generative Entropy-Constrained Vector Quantization for Ultra-Low-Rate Image Compression**<br><sub>Sanxin Jiang, Jiro Katto, Heming Sun</sub> | [arXiv](https://arxiv.org/abs/2612.36247) · [PDF](https://arxiv.org/pdf/2612.36247) |
| 2026-12-22 | **Agentic Optimization for Hardware-Aware Large Language Model Compression**<br><sub>Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36110) · [PDF](https://arxiv.org/pdf/2612.36110) |
| 2026-12-21 | **CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents**<br><sub>Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh</sub> | [arXiv](https://arxiv.org/abs/2612.35695) · [PDF](https://arxiv.org/pdf/2612.35695) |
| 2026-12-21 | **TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models**<br><sub>Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [Code](https://github.com/FelixYuan-YF/TRACER) |
| 2026-12-21 | **Statistical and numerical precision for scaling classical IQP training on GPUs**<br><sub>Oriol Balló-Gimbernat, Marcelo Sánchez, Fernando Vilariño</sub> | [arXiv](https://arxiv.org/abs/2612.35464) · [PDF](https://arxiv.org/pdf/2612.35464) |
| 2026-12-21 | **SOLM: Self-Organizing Lattice Memory for LLM Agents**<br><sub>Asrith Dasari</sub> | [arXiv](https://arxiv.org/abs/2612.34169) · [PDF](https://arxiv.org/pdf/2612.34169) |
| 2026-12-21 | **INT4 Is All You Need: A Unified Theory of Computing**<br><sub>Keyao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.34098) · [PDF](https://arxiv.org/pdf/2612.34098) · [Code](https://github.com/z2512690268/allint4_kit) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **433 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Measuring and Improving Sparse Autoencoder Monosemanticity**<br><sub>Yunhang Yao, Shijie Ren, Haoyang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36745) · [PDF](https://arxiv.org/pdf/2612.36745) |
| 2026-12-22 | **OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning**<br><sub>Naiming Liu, Zhiheng Wu, Weixiang Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36580) · [PDF](https://arxiv.org/pdf/2612.36580) |
| 2026-12-22 | **Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting**<br><sub>Donghwan Kim, Taewook Kang, Hyeonbeom Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36153) · [PDF](https://arxiv.org/pdf/2612.36153) |
| 2026-12-21 | **Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU**<br><sub>Stef Cuyckens, Robin Geens, Chao Fang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918) |
| 2026-12-21 | **Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs**<br><sub>Shuai Wang, Shitong Shao, Qi Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34850) · [PDF](https://arxiv.org/pdf/2612.34850) |
| 2026-12-21 | **The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning**<br><sub>Chaehee Song, Seokil Ham, Wonjun Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34553) · [PDF](https://arxiv.org/pdf/2612.34553) · [Code](https://github.com/chssong/relevance-trap) |
| 2026-12-21 | **CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency**<br><sub>Eyad Alshami, Ada Görgün, Robin Hesse et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34516) · [PDF](https://arxiv.org/pdf/2612.34516) |
| 2026-12-21 | **LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference**<br><sub>Elisabeth Fink</sub> | [arXiv](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279) · [Code](https://huggingface.co/spaces/emfink/LinTreeGemma1B) |
| 2026-12-21 | **FeatureCam: Function-Preserving Safety Feature Camouflage Against Adaptive Neuron Pruning in Mixture-of-Experts LLMs**<br><sub>Gong Cheng, Minfeng Qi, Tianqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34079) · [PDF](https://arxiv.org/pdf/2612.34079) |
| 2026-12-21 | **Fast and Accurate 2:4 Pruning with Per-Block Column Permutations**<br><sub>Zitong Li, Zijun Sun, Yanning Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33774) · [PDF](https://arxiv.org/pdf/2612.33774) |
| 2026-12-20 | **SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee**<br><sub>Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740) |
| 2026-12-20 | **Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs**<br><sub>Hugo Malard, Michel Olvera, Prem Seetharaman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33695) · [PDF](https://arxiv.org/pdf/2612.33695) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **866 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents**<br><sub>Heng You, Jinyi Liu, Haoran Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37536) · [PDF](https://arxiv.org/pdf/2612.37536) |
| 2026-12-22 | **HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent**<br><sub>Yufei Chen, Yukun Zhao, Lingyong Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37194) · [PDF](https://arxiv.org/pdf/2612.37194) |
| 2026-12-22 | **AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads**<br><sub>Lang Tian, Yingping Cui</sub> | [arXiv](https://arxiv.org/abs/2612.36901) · [PDF](https://arxiv.org/pdf/2612.36901) |
| 2026-12-22 | **RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech**<br><sub>Seungbeom Kim, Junwon Moon, Hoseong Ahn et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890) · [Code](https://github.com/slpr-lab/RAPID) |
| 2026-12-22 | **Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning**<br><sub>Augusto B. Corrêa, Luckeciano C. Melo, André G. Pereira et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36734) · [PDF](https://arxiv.org/pdf/2612.36734) |
| 2026-12-22 | **OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning**<br><sub>Naiming Liu, Zhiheng Wu, Weixiang Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36580) · [PDF](https://arxiv.org/pdf/2612.36580) |
| 2026-12-22 | **CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue**<br><sub>Yun Hong, Yan Zhou, Yang Feng</sub> | [arXiv](https://arxiv.org/abs/2612.36528) · [PDF](https://arxiv.org/pdf/2612.36528) |
| 2026-12-22 | **Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation**<br><sub>Linhao Zhong, Huanyi Zheng, Liyang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36522) · [PDF](https://arxiv.org/pdf/2612.36522) |
| 2026-12-22 | **VoxelMem: video generation with 4D voxel control and memory**<br><sub>Zhiyuan Zhang, Jingbo Zhang, Zhitong Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36479) · [PDF](https://arxiv.org/pdf/2612.36479) |
| 2026-12-22 | **Elastic Rank Allocation for Fine-Grained Quality-Latency Control in Diffusion Transformers**<br><sub>Sihyeon Ha, Yo-Seb Jeon</sub> | [arXiv](https://arxiv.org/abs/2612.36351) · [PDF](https://arxiv.org/pdf/2612.36351) |
| 2026-12-22 | **SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation**<br><sub>Qiaosi Yi, Zhengqiang Zhang, Shuaizheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36321) · [PDF](https://arxiv.org/pdf/2612.36321) · [Code](https://github.com/PolyU-VCLab/SOPD-UIR) |
| 2026-12-22 | **STA: Stage-Turn-Anchor Scheduling for Knowledge Distillation in Multi-Turn Domain-Specific Dialogue**<br><sub>Yanjiang Chen, Peihe Zhang, Jian Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36228) · [PDF](https://arxiv.org/pdf/2612.36228) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **312 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing**<br><sub>Qingyu Li, Lichao Mou</sub> | [arXiv](https://arxiv.org/abs/2612.36568) · [PDF](https://arxiv.org/pdf/2612.36568) |
| 2026-12-22 | **Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models**<br><sub>Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36063) · [PDF](https://arxiv.org/pdf/2612.36063) · [Code](https://github.com/AikyamLab/priorflat) |
| 2026-12-21 | **LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents**<br><sub>Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34811) · [PDF](https://arxiv.org/pdf/2612.34811) · [Code](https://github.com/boss-server-ops/LiveRUA) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-20 | **Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs**<br><sub>Yudi Shi, Shangzhe Di, Jiayin Cai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33419) · [PDF](https://arxiv.org/pdf/2612.33419) |
| 2026-12-20 | **AG-SDM: Aquascape generation based on stable diffusion model with low-rank adaptation**<br><sub>Muyang Zhang, Jinming Yang, Yuewei Xian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33374) · [PDF](https://arxiv.org/pdf/2612.33374) |
| 2026-12-20 | **LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation**<br><sub>Shuai Wang, Youliang Tian, Zuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33203) · [PDF](https://arxiv.org/pdf/2612.33203) |
| 2026-12-20 | **Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs**<br><sub>HuangSheng Gan</sub> | [arXiv](https://arxiv.org/abs/2612.33143) · [PDF](https://arxiv.org/pdf/2612.33143) |
| 2026-12-20 | **PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models**<br><sub>Tien Dang, Truong-Son Hy</sub> | [arXiv](https://arxiv.org/abs/2612.32705) · [PDF](https://arxiv.org/pdf/2612.32705) · [Code](https://github.com/HySonLab/pathmamba-vlm) |
| 2026-12-19 | **LoRA Parameter Generation: What Works and What Comes Next**<br><sub>Chenjia Li, Zhou Yu, Yusen Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32552) · [PDF](https://arxiv.org/pdf/2612.32552) |
| 2026-12-19 | **STAGE: Scaling Task-Specific LoRA Generation from Few-Shot Examples**<br><sub>Md Sajid Ahmed, Chenjia Li, Jiaqi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32024) · [PDF](https://arxiv.org/pdf/2612.32024) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **503 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference**<br><sub>Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37607) · [PDF](https://arxiv.org/pdf/2612.37607) · [Code](https://github.com/hungchun0201/attunekv-release) |
| 2026-12-22 | **Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes**<br><sub>Achref Rebai, Marco Canini</sub> | [arXiv](https://arxiv.org/abs/2612.36934) · [PDF](https://arxiv.org/pdf/2612.36934) |
| 2026-12-22 | **VG-HBM: A Variable-Granularity High Bandwidth Memory for Heterogeneous Spatial Locality**<br><sub>Seungmin Baek, Hwayong Nam, Jumin Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36913) · [PDF](https://arxiv.org/pdf/2612.36913) |
| 2026-12-22 | **Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models**<br><sub>Junjie Gao, Zixuan Zhang, Zhonghua Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36341) · [PDF](https://arxiv.org/pdf/2612.36341) |
| 2026-12-22 | **Agentic Optimization for Hardware-Aware Large Language Model Compression**<br><sub>Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36110) · [PDF](https://arxiv.org/pdf/2612.36110) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-21 | **Duet: Harmonizing Compute and Memory Demands for LLM Decoding**<br><sub>Cong Guo, Xuanzeng Song, Bowen Duan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35933) · [PDF](https://arxiv.org/pdf/2612.35933) |
| 2026-12-21 | **DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving**<br><sub>Chao Fei, Panos Kalnis</sub> | [arXiv](https://arxiv.org/abs/2612.35756) · [PDF](https://arxiv.org/pdf/2612.35756) |
| 2026-12-21 | **Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU**<br><sub>Stef Cuyckens, Robin Geens, Chao Fang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918) |
| 2026-12-21 | **Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs**<br><sub>Shuai Wang, Shitong Shao, Qi Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34850) · [PDF](https://arxiv.org/pdf/2612.34850) |
| 2026-12-21 | **ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back**<br><sub>Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn</sub> | [arXiv](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404) |
| 2026-12-21 | **Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents**<br><sub>Zixuan Chen, Haiping Wang, Yuxin Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34363) · [PDF](https://arxiv.org/pdf/2612.34363) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **291 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech**<br><sub>Seungbeom Kim, Junwon Moon, Hoseong Ahn et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890) · [Code](https://github.com/slpr-lab/RAPID) |
| 2026-12-22 | **FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**<br><sub>Xiyuan Yang, Lingjie Chen, Pinxin Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36461) · [PDF](https://arxiv.org/pdf/2612.36461) · [Code](https://github.com/xiyuanyang45/FlashRobo) |
| 2026-12-22 | **Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting**<br><sub>Donghwan Kim, Taewook Kang, Hyeonbeom Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36153) · [PDF](https://arxiv.org/pdf/2612.36153) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-21 | **Just-in-Time Speculative Decoding**<br><sub>Ayoub Hammal, Pierre Zweigenbaum, Caio Corro</sub> | [arXiv](https://arxiv.org/abs/2612.35758) · [PDF](https://arxiv.org/pdf/2612.35758) |
| 2026-12-21 | **OmegaLoop: Towards Scalable Deep Looping in Language Models**<br><sub>Jingbo Zhou, Huan Ma, Xinjiang Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35519) · [PDF](https://arxiv.org/pdf/2612.35519) |
| 2026-12-21 | **Speculative Decoding Already Knows Where Your Model Is Unsure**<br><sub>Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy</sub> | [arXiv](https://arxiv.org/abs/2612.35041) · [PDF](https://arxiv.org/pdf/2612.35041) |
| 2026-12-21 | **Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU**<br><sub>Stef Cuyckens, Robin Geens, Chao Fang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918) |
| 2026-12-21 | **Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs**<br><sub>Shuai Wang, Shitong Shao, Qi Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34850) · [PDF](https://arxiv.org/pdf/2612.34850) |
| 2026-12-21 | **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization**<br><sub>Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34791) · [PDF](https://arxiv.org/pdf/2612.34791) |
| 2026-12-21 | **Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference**<br><sub>Xinhao Sun, Maoliang Li, Huadong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34507) · [PDF](https://arxiv.org/pdf/2612.34507) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **558 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes**<br><sub>Achref Rebai, Marco Canini</sub> | [arXiv](https://arxiv.org/abs/2612.36934) · [PDF](https://arxiv.org/pdf/2612.36934) |
| 2026-12-22 | **When Does Waiting Save Energy in Interactive LLM Serving?**<br><sub>Hanbo Ma, Zhongguo Li, Zezhi Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36686) · [PDF](https://arxiv.org/pdf/2612.36686) |
| 2026-12-22 | **SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving**<br><sub>Hyejung Hwang, Jaeyoung Sim, Yuhsing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36498) · [PDF](https://arxiv.org/pdf/2612.36498) |
| 2026-12-22 | **FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**<br><sub>Xiyuan Yang, Lingjie Chen, Pinxin Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36461) · [PDF](https://arxiv.org/pdf/2612.36461) · [Code](https://github.com/xiyuanyang45/FlashRobo) |
| 2026-12-22 | **BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory**<br><sub>Jianhong Xin, Jake Schulte, Vinod Durairaj et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36217) · [PDF](https://arxiv.org/pdf/2612.36217) |
| 2026-12-22 | **Agentic Optimization for Hardware-Aware Large Language Model Compression**<br><sub>Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36110) · [PDF](https://arxiv.org/pdf/2612.36110) |
| 2026-12-21 | **When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs**<br><sub>Anshu Raina, Rajesh Poornachandran, Yanyuan Qin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35957) · [PDF](https://arxiv.org/pdf/2612.35957) |
| 2026-12-21 | **Duet: Harmonizing Compute and Memory Demands for LLM Decoding**<br><sub>Cong Guo, Xuanzeng Song, Bowen Duan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35933) · [PDF](https://arxiv.org/pdf/2612.35933) |
| 2026-12-21 | **DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving**<br><sub>Chao Fei, Panos Kalnis</sub> | [arXiv](https://arxiv.org/abs/2612.35756) · [PDF](https://arxiv.org/pdf/2612.35756) |
| 2026-12-21 | **CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents**<br><sub>Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh</sub> | [arXiv](https://arxiv.org/abs/2612.35695) · [PDF](https://arxiv.org/pdf/2612.35695) |
| 2026-12-21 | **BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases**<br><sub>Arsalan Khan, Hamid Alian, Denghong Liao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35121) · [PDF](https://arxiv.org/pdf/2612.35121) |
| 2026-12-21 | **ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back**<br><sub>Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn</sub> | [arXiv](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **236 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Accelerating R3GANs**<br><sub>Mohamed Elashmouney, Maurizio Filippone</sub> | [arXiv](https://arxiv.org/abs/2612.36603) · [PDF](https://arxiv.org/pdf/2612.36603) |
| 2026-12-22 | **Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models**<br><sub>Junjie Gao, Zixuan Zhang, Zhonghua Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36341) · [PDF](https://arxiv.org/pdf/2612.36341) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-22 | **CausalCache: Aligning Computation with Action in Diffusion Policies**<br><sub>Qiang Zhou, Han-Yi Lin, Jianing Deng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36088) · [PDF](https://arxiv.org/pdf/2612.36088) · [Code](https://github.com/qzhou711/CausalCache) |
| 2026-12-21 | **MemoryRoPE: Camera-Ray Rotary Position Embedding with Memory for View-Consistent Video Generation**<br><sub>Yangyang Xu, Chendong Xiang, Xi Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35659) · [PDF](https://arxiv.org/pdf/2612.35659) |
| 2026-12-21 | **HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling**<br><sub>Bukun Huang, Benlei Cui, Zhizeng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34558) · [PDF](https://arxiv.org/pdf/2612.34558) · [Code](https://github.com/Alibaba-VELLDEPTH/HoltSeer) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **Spiking Integrated Diffusion Distillation with Memory Consolidation Enhancement**<br><sub>Linghao Feng, Yinqian Sun, Qian Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33929) · [PDF](https://arxiv.org/pdf/2612.33929) · [Code](https://github.com/Caelum2000/sdifftill) |
| 2026-12-20 | **PRICE: Propagation-Risk-Informed Dynamic Diffusion Caching under Exact Compute Budgets**<br><sub>Zekai Yu, Tong Zhao, Chi Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.33015) · [PDF](https://arxiv.org/pdf/2612.33015) · [Code](https://github.com/Westlake-AGI-Lab/PRICE) |
| 2026-12-19 | **Lock Settled Tokens: Accelerating Continuous Diffusion Language Models by Decoupling State Evolution from Recomputation**<br><sub>Ya Zhang, Yonggang Che, Tong Lei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32271) · [PDF](https://arxiv.org/pdf/2612.32271) |
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing**<br><sub>Miso Park, Boseok Jang, Bushin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28660) · [PDF](https://arxiv.org/pdf/2612.28660) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **453 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads**<br><sub>Lang Tian, Yingping Cui</sub> | [arXiv](https://arxiv.org/abs/2612.36901) · [PDF](https://arxiv.org/pdf/2612.36901) |
| 2026-12-22 | **WhereMoves: Informative and Efficient Point Trajectory WAMs by Anticipating Where Motion Will Occur**<br><sub>Om Khangaonkar, Ahmadreza Moradipari, Kyungtae Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36837) · [PDF](https://arxiv.org/pdf/2612.36837) |
| 2026-12-22 | **SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation**<br><sub>Qiaosi Yi, Zhengqiang Zhang, Shuaizheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36321) · [PDF](https://arxiv.org/pdf/2612.36321) · [Code](https://github.com/PolyU-VCLab/SOPD-UIR) |
| 2026-12-21 | **PointEdit: Precise and Intuitive Image Editing with Sparse Control Points**<br><sub>Yuhan Wang, Zhiqin Chen, Zhen Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35856) · [PDF](https://arxiv.org/pdf/2612.35856) |
| 2026-12-21 | **TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models**<br><sub>Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [Code](https://github.com/FelixYuan-YF/TRACER) |
| 2026-12-21 | **Analyzing and Stabilizing Classifier Score Distillation for Text-to-Image Synthesis**<br><sub>Liangyu Yuan, Dongyang Liu, Zheng Xiong</sub> | [arXiv](https://arxiv.org/abs/2612.35009) · [PDF](https://arxiv.org/pdf/2612.35009) · [Code](https://github.com/851695e35/ASCSD) |
| 2026-12-21 | **Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion**<br><sub>Nannan Shi</sub> | [arXiv](https://arxiv.org/abs/2612.34419) · [PDF](https://arxiv.org/pdf/2612.34419) |
| 2026-12-21 | **WorldState: Scalable Implicit Memory for Interactive Video World Models**<br><sub>Wenbo Nie, Xuanyang Zhang, Lehan He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34122) · [PDF](https://arxiv.org/pdf/2612.34122) |
| 2026-12-21 | **MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation**<br><sub>Yifan Niu, Yang-Tian Sun, Haoran Feng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33958) · [PDF](https://arxiv.org/pdf/2612.33958) |
| 2026-12-20 | **SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee**<br><sub>Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740) |
| 2026-12-20 | **Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers**<br><sub>Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32942) · [PDF](https://arxiv.org/pdf/2612.32942) |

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
