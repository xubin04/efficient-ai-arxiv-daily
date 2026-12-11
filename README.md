# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-12 00:27 CST** · **2609 unique papers** · Newest submission: **2026-12-10**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 392 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 379 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 779 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 273 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 440 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 240 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 469 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 214 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 405 |

## Newly indexed · 2026-12-12

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **SoPhy: Physically Plausible Video Generation via Self-Distillation**<br><sub>Md Haider Zama, David Romero, Salman Khan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17344) · [PDF](https://arxiv.org/pdf/2612.17344) |
| 2026-12-10 | **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents**<br><sub>Akshat Pandey, Aryan Jain, Sarwari Mallela et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17231) · [PDF](https://arxiv.org/pdf/2612.17231) |
| 2026-12-10 | **Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models**<br><sub>Miyeon Kim, Yoonseo Chung, Richeng Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17189) · [PDF](https://arxiv.org/pdf/2612.17189) |
| 2026-12-10 | **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**<br><sub>Hakam Atassi, Noa Zilberman, Amro Awad</sub> | [arXiv](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137) |
| 2026-12-10 | **Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models**<br><sub>Curtis Siemens</sub> | [arXiv](https://arxiv.org/abs/2612.17084) · [PDF](https://arxiv.org/pdf/2612.17084) |
| 2026-12-10 | **DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models**<br><sub>Diyuan Hou, Yifan Tang, Zhicheng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17024) · [PDF](https://arxiv.org/pdf/2612.17024) |
| 2026-12-10 | **Dual-Column Tensor Parallelism for MoE Inference**<br><sub>Guancheng Du, Qize Yang, Yuqing Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16928) · [PDF](https://arxiv.org/pdf/2612.16928) |
| 2026-12-10 | **Improved Cross Tokenizer Distillation via Sequence Alignment Maximization**<br><sub>Mohd Abbas Zaidi, Anshumann, Akhil Kedia et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16905) · [PDF](https://arxiv.org/pdf/2612.16905) |
| 2026-12-10 | **Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems**<br><sub>Yujia Wu, Lingdan Wu, Sicheng Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16859) · [PDF](https://arxiv.org/pdf/2612.16859) |
| 2026-12-10 | **CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models**<br><sub>Tiankuo Hou, Zhong Fan, Ronghui Mu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16783) · [PDF](https://arxiv.org/pdf/2612.16783) · [Code](https://github.com/tankuccino/CARE-OPD) |
| 2026-12-10 | **DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting**<br><sub>Miaogen Ling, Yuchen Ni, Yubao Sun</sub> | [arXiv](https://arxiv.org/abs/2612.16686) · [PDF](https://arxiv.org/pdf/2612.16686) |
| 2026-12-10 | **Implicit Orthogonal Routing in LoRA Merging**<br><sub>Gal Aharoni, Lior Wolf</sub> | [arXiv](https://arxiv.org/abs/2612.16644) · [PDF](https://arxiv.org/pdf/2612.16644) |
| 2026-12-10 | **MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking**<br><sub>Boou Jiang, Yichen Hao, Xiangyu Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16618) · [PDF](https://arxiv.org/pdf/2612.16618) |
| 2026-12-10 | **Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving**<br><sub>Junjie Chen, Yang Li, Huijun Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16457) · [PDF](https://arxiv.org/pdf/2612.16457) |
| 2026-12-10 | **FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping**<br><sub>Mingjun Zhang, Shuyong Zhu, Ruohai You et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16414) · [PDF](https://arxiv.org/pdf/2612.16414) |
| 2026-12-10 | **Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks**<br><sub>Zeshen Li, Fangming Zhao, Zihan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16402) · [PDF](https://arxiv.org/pdf/2612.16402) |
| 2026-12-10 | **CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training**<br><sub>Zhiqiang Tan, Sijie Wang, Wenxiang Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16393) · [PDF](https://arxiv.org/pdf/2612.16393) |
| 2026-12-10 | **ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation**<br><sub>Jiatong Si, Zhengyang Liang, Zhihan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16368) · [PDF](https://arxiv.org/pdf/2612.16368) |
| 2026-12-10 | **HeCo: Fast-Slow Hebbian Co-Processors for Frozen Language Models: Compositional State Tracking with Single-Token Answers and Optimizer-Free Updates**<br><sub>Qifei Wu</sub> | [arXiv](https://arxiv.org/abs/2612.16354) · [PDF](https://arxiv.org/pdf/2612.16354) |
| 2026-12-10 | **Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion**<br><sub>Jusen Du, Yuyang Zhao, Yu Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [Code](https://github.com/JusenD/FrameAttention) |

[View all 39 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **392 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine**<br><sub>Guanxiong Luo, Qianjun Zheng, Tianchi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15928) · [PDF](https://arxiv.org/pdf/2612.15928) |
| 2026-12-09 | **Healing Unlocks Deep Cross-Layer KV Cache Compression**<br><sub>Denys Ruban, Sukhbinder Singh, Román Orús</sub> | [arXiv](https://arxiv.org/abs/2612.15818) · [PDF](https://arxiv.org/pdf/2612.15818) |
| 2026-12-09 | **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**<br><sub>Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15740) · [PDF](https://arxiv.org/pdf/2612.15740) · [Code](https://github.com/linbowen0719-beep/SuBitKV) |
| 2026-12-09 | **FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs**<br><sub>Swastik Bhattacharya, Dipali Jain, Amisha Srivastava et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15379) · [PDF](https://arxiv.org/pdf/2612.15379) |
| 2026-12-08 | **Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers**<br><sub>Jingru Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.13017) · [PDF](https://arxiv.org/pdf/2612.13017) |
| 2026-12-08 | **BiTonic: Unlocking NVFP4 KV Cache for Long-Context LLM Decoding on FP8 Tensor Cores**<br><sub>Liang Qiao, Yue Dai, Jiali Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13790) · [PDF](https://arxiv.org/pdf/2612.13790) |
| 2026-12-08 | **Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving**<br><sub>Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957) |
| 2026-12-08 | **Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents**<br><sub>Hemanth HM</sub> | [arXiv](https://arxiv.org/abs/2612.12523) · [PDF](https://arxiv.org/pdf/2612.12523) |
| 2026-12-08 | **GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents**<br><sub>Pengfeng Song, Yanan Gao</sub> | [arXiv](https://arxiv.org/abs/2612.12439) · [PDF](https://arxiv.org/pdf/2612.12439) · [Code](https://github.com/sungkites/GuardMem) |
| 2026-12-07 | **Bicameral: Memory-Efficient Transformer via Latent Tensor Rematerialization**<br><sub>Zhongyi Kurt Gu, Vikram Iyer, Mark Oskin</sub> | [arXiv](https://arxiv.org/abs/2612.12167) · [PDF](https://arxiv.org/pdf/2612.12167) |
| 2026-12-07 | **Rearchitecting the KV Cache for On-CPU LLM Serving**<br><sub>Gyuyeong Kim, Soobin Cho</sub> | [arXiv](https://arxiv.org/abs/2612.12029) · [PDF](https://arxiv.org/pdf/2612.12029) · [Code](https://github.com/GyuyeongKim/TileKV-public) |
| 2026-12-07 | **PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks**<br><sub>Marina Neseem, Ganesh Ajjanagadde, Sweta Priyadarshi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11878) · [PDF](https://arxiv.org/pdf/2612.11878) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **379 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models**<br><sub>Miyeon Kim, Yoonseo Chung, Richeng Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17189) · [PDF](https://arxiv.org/pdf/2612.17189) |
| 2026-12-10 | **ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation**<br><sub>Jiatong Si, Zhengyang Liang, Zhihan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16368) · [PDF](https://arxiv.org/pdf/2612.16368) |
| 2026-12-09 | **Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity**<br><sub>Hanyun Cui, Fansen Meng, Yuan Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15336) · [PDF](https://arxiv.org/pdf/2612.15336) · [Code](https://github.com/ZzzzzzHhhhhhh/Rethinking-VLM-Calibration) |
| 2026-12-09 | **LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models**<br><sub>Zhaoxu Ding, Yuan Hua, Zhijie Jian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15005) · [PDF](https://arxiv.org/pdf/2612.15005) |
| 2026-12-09 | **CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning**<br><sub>Heming Lu, Chao Zhang, Hang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14972) · [PDF](https://arxiv.org/pdf/2612.14972) |
| 2026-12-09 | **REFILL: Post-Answer Cache Completion with Pixel Pre-Pruning for Efficient Multi-Turn Vision-Language Models**<br><sub>Minyoung Lee, Ki-Seok Chung</sub> | [arXiv](https://arxiv.org/abs/2612.14464) · [PDF](https://arxiv.org/pdf/2612.14464) · [Code](https://github.com/lmo970901/REFILL) |
| 2026-12-09 | **QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation**<br><sub>Jingru Li, Gaojun Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.14231) · [PDF](https://arxiv.org/pdf/2612.14231) |
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction**<br><sub>Jun Ling, Xuzheng Yang, Meiling Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13312) · [PDF](https://arxiv.org/pdf/2612.13312) · [Code](https://github.com/newLLing/AI-Math-AI) |
| 2026-12-08 | **Poisson-Kernel Attention Initialization for Sparse MoE Pretraining**<br><sub>Jiang Wu, Yutong Song, Hongbo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12933) · [PDF](https://arxiv.org/pdf/2612.12933) |
| 2026-12-08 | **A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs**<br><sub>Guowei Zhu</sub> | [arXiv](https://arxiv.org/abs/2612.12722) · [PDF](https://arxiv.org/pdf/2612.12722) |
| 2026-12-08 | **Query-Aware Layer Pruning for On-Device Video VLMs**<br><sub>Anzhi Lv, Rongpeng Zhu, Weijie Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12571) · [PDF](https://arxiv.org/pdf/2612.12571) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **779 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **SoPhy: Physically Plausible Video Generation via Self-Distillation**<br><sub>Md Haider Zama, David Romero, Salman Khan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17344) · [PDF](https://arxiv.org/pdf/2612.17344) |
| 2026-12-10 | **DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models**<br><sub>Diyuan Hou, Yifan Tang, Zhicheng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17024) · [PDF](https://arxiv.org/pdf/2612.17024) |
| 2026-12-10 | **Improved Cross Tokenizer Distillation via Sequence Alignment Maximization**<br><sub>Mohd Abbas Zaidi, Anshumann, Akhil Kedia et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16905) · [PDF](https://arxiv.org/pdf/2612.16905) |
| 2026-12-10 | **Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems**<br><sub>Yujia Wu, Lingdan Wu, Sicheng Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16859) · [PDF](https://arxiv.org/pdf/2612.16859) |
| 2026-12-10 | **CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models**<br><sub>Tiankuo Hou, Zhong Fan, Ronghui Mu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16783) · [PDF](https://arxiv.org/pdf/2612.16783) · [Code](https://github.com/tankuccino/CARE-OPD) |
| 2026-12-10 | **ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation**<br><sub>Jiatong Si, Zhengyang Liang, Zhihan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16368) · [PDF](https://arxiv.org/pdf/2612.16368) |
| 2026-12-10 | **HeCo: Fast-Slow Hebbian Co-Processors for Frozen Language Models: Compositional State Tracking with Single-Token Answers and Optimizer-Free Updates**<br><sub>Qifei Wu</sub> | [arXiv](https://arxiv.org/abs/2612.16354) · [PDF](https://arxiv.org/pdf/2612.16354) |
| 2026-12-10 | **Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation**<br><sub>Tongye Xu, Yumeng Liu, Yijun Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16207) · [PDF](https://arxiv.org/pdf/2612.16207) |
| 2026-12-10 | **Vigil: Scalable Deductive Liveness Verification for RTL**<br><sub>Jingyu Ke, Boxuan Liang, Jingyang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16181) · [PDF](https://arxiv.org/pdf/2612.16181) |
| 2026-12-10 | **When Logits Lie: Attacking and Defending Federated LLM Distillation**<br><sub>Sahar Ghoflsaz Ghinani, Elaheh Sadredini</sub> | [arXiv](https://arxiv.org/abs/2612.15974) · [PDF](https://arxiv.org/pdf/2612.15974) |
| 2026-12-09 | **Healing Unlocks Deep Cross-Layer KV Cache Compression**<br><sub>Denys Ruban, Sukhbinder Singh, Román Orús</sub> | [arXiv](https://arxiv.org/abs/2612.15818) · [PDF](https://arxiv.org/pdf/2612.15818) |
| 2026-12-09 | **Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use**<br><sub>Xvyuan Liu, Honglin Zhang, Zhiheng Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15470) · [PDF](https://arxiv.org/pdf/2612.15470) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **273 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents**<br><sub>Akshat Pandey, Aryan Jain, Sarwari Mallela et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17231) · [PDF](https://arxiv.org/pdf/2612.17231) |
| 2026-12-10 | **Implicit Orthogonal Routing in LoRA Merging**<br><sub>Gal Aharoni, Lior Wolf</sub> | [arXiv](https://arxiv.org/abs/2612.16644) · [PDF](https://arxiv.org/pdf/2612.16644) |
| 2026-12-09 | **CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning**<br><sub>Heming Lu, Chao Zhang, Hang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14972) · [PDF](https://arxiv.org/pdf/2612.14972) |
| 2026-12-09 | **LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation**<br><sub>Yuanhe Guo, Yunkai Ji, Ninghao Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14821) · [PDF](https://arxiv.org/pdf/2612.14821) |
| 2026-12-09 | **GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense**<br><sub>Xi Wang, Songlei Jian, Yiming Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14611) · [PDF](https://arxiv.org/pdf/2612.14611) · [Code](https://github.com/xiZAIzai/GeoHyper) |
| 2026-12-08 | **WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization**<br><sub>Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13565) · [PDF](https://arxiv.org/pdf/2612.13565) · [Code](https://github.com/formallinguist/Icon_2026) |
| 2026-12-08 | **Scaling Looped Language Models: Regularization and Efficiency in Depth**<br><sub>Boyi Zeng, Jianyu Wei, Bo Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13385) · [PDF](https://arxiv.org/pdf/2612.13385) |
| 2026-12-08 | **Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness**<br><sub>Tran Sinh Phuong Pham</sub> | [arXiv](https://arxiv.org/abs/2612.12682) · [PDF](https://arxiv.org/pdf/2612.12682) |
| 2026-12-08 | **WaDi: Weight Direction-aware Distillation for Few-step Visual Generation**<br><sub>Lei Wang, Dong Xiang, Senmao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12549) · [PDF](https://arxiv.org/pdf/2612.12549) · [Code](https://github.com/gudaochangsheng/WaDi) |
| 2026-12-08 | **Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution**<br><sub>Rahul Chandelkar</sub> | [arXiv](https://arxiv.org/abs/2612.12500) · [PDF](https://arxiv.org/pdf/2612.12500) |
| 2026-12-08 | **Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models**<br><sub>YongShun Wang, Yong Ma</sub> | [arXiv](https://arxiv.org/abs/2612.12461) · [PDF](https://arxiv.org/pdf/2612.12461) · [Code](https://github.com/legend91019/VR_WhitenLoRA) |
| 2026-12-08 | **RiboLoop: A parameter-efficient and interpretable RNA foundation Model**<br><sub>Jiahao Zhang, Shiyu Jiang, Xinyue Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12434) · [PDF](https://arxiv.org/pdf/2612.12434) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **440 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**<br><sub>Hakam Atassi, Noa Zilberman, Amro Awad</sub> | [arXiv](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137) |
| 2026-12-10 | **Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models**<br><sub>Curtis Siemens</sub> | [arXiv](https://arxiv.org/abs/2612.17084) · [PDF](https://arxiv.org/pdf/2612.17084) |
| 2026-12-10 | **Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks**<br><sub>Zeshen Li, Fangming Zhao, Zihan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16402) · [PDF](https://arxiv.org/pdf/2612.16402) |
| 2026-12-10 | **Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion**<br><sub>Jusen Du, Yuyang Zhao, Yu Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [Code](https://github.com/JusenD/FrameAttention) |
| 2026-12-10 | **KVCC: Compiling KV Cache Optimizations into Production Inference Engines**<br><sub>Yuyang Huang, Yuhan Liu, Rui Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16243) · [PDF](https://arxiv.org/pdf/2612.16243) |
| 2026-12-10 | **Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving**<br><sub>Chaofan Ling, Xuebing Yu, Yingquan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16206) · [PDF](https://arxiv.org/pdf/2612.16206) |
| 2026-12-10 | **BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving**<br><sub>Qijing Li, Chiheng Lou, Wencong Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16196) · [PDF](https://arxiv.org/pdf/2612.16196) |
| 2026-12-09 | **Healing Unlocks Deep Cross-Layer KV Cache Compression**<br><sub>Denys Ruban, Sukhbinder Singh, Román Orús</sub> | [arXiv](https://arxiv.org/abs/2612.15818) · [PDF](https://arxiv.org/pdf/2612.15818) |
| 2026-12-09 | **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**<br><sub>Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15740) · [PDF](https://arxiv.org/pdf/2612.15740) · [Code](https://github.com/linbowen0719-beep/SuBitKV) |
| 2026-12-09 | **HeteroLLM: Efficient Deployment Framework for Fine-grained Disaggregated LLM Inference**<br><sub>Zifan He, Rui Ma, Yang Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15731) · [PDF](https://arxiv.org/pdf/2612.15731) |
| 2026-12-09 | **SparseHBF: Efficient KV Management for Native Sparse Attention on High-Bandwidth Flash**<br><sub>Yifan Zhou, Tongbin Zhao, Shuzhang Zhong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15728) · [PDF](https://arxiv.org/pdf/2612.15728) |
| 2026-12-09 | **Dynamic-USP: Breaking the EP-Aware Compute-Memory-Communication Impossibility in Variable-Length Multimodal DiT Training**<br><sub>Zhuoru Ma, Jiahao Zhang, Chuijing Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15211) · [PDF](https://arxiv.org/pdf/2612.15211) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **240 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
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
| 2026-12-05 | **SimpleFold2: Efficient Biomolecular Co-folding with Transformers**<br><sub>Yuyang Wang, Rohit Dilip, Joshua M. Susskind et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08478) · [PDF](https://arxiv.org/pdf/2612.08478) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **469 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU**<br><sub>Hakam Atassi, Noa Zilberman, Amro Awad</sub> | [arXiv](https://arxiv.org/abs/2612.17137) · [PDF](https://arxiv.org/pdf/2612.17137) |
| 2026-12-10 | **Dual-Column Tensor Parallelism for MoE Inference**<br><sub>Guancheng Du, Qize Yang, Yuqing Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16928) · [PDF](https://arxiv.org/pdf/2612.16928) |
| 2026-12-10 | **MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking**<br><sub>Boou Jiang, Yichen Hao, Xiangyu Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16618) · [PDF](https://arxiv.org/pdf/2612.16618) |
| 2026-12-10 | **Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving**<br><sub>Junjie Chen, Yang Li, Huijun Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16457) · [PDF](https://arxiv.org/pdf/2612.16457) |
| 2026-12-10 | **FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping**<br><sub>Mingjun Zhang, Shuyong Zhu, Ruohai You et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16414) · [PDF](https://arxiv.org/pdf/2612.16414) |
| 2026-12-10 | **Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks**<br><sub>Zeshen Li, Fangming Zhao, Zihan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16402) · [PDF](https://arxiv.org/pdf/2612.16402) |
| 2026-12-10 | **CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training**<br><sub>Zhiqiang Tan, Sijie Wang, Wenxiang Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16393) · [PDF](https://arxiv.org/pdf/2612.16393) |
| 2026-12-10 | **JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models**<br><sub>Sule Bai, Ximan Liu, Shi-Yu Tian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16321) · [PDF](https://arxiv.org/pdf/2612.16321) |
| 2026-12-10 | **KVCC: Compiling KV Cache Optimizations into Production Inference Engines**<br><sub>Yuyang Huang, Yuhan Liu, Rui Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16243) · [PDF](https://arxiv.org/pdf/2612.16243) |
| 2026-12-10 | **FleetRSI: Scaling Recursive Self-Improvement for LLM Serving via Agent-GPU Disaggregation**<br><sub>Yifei Liu, Junbin Pan, Juntong Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16214) · [PDF](https://arxiv.org/pdf/2612.16214) |
| 2026-12-10 | **Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving**<br><sub>Chaofan Ling, Xuebing Yu, Yingquan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16206) · [PDF](https://arxiv.org/pdf/2612.16206) |
| 2026-12-10 | **BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving**<br><sub>Qijing Li, Chiheng Lou, Wencong Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16196) · [PDF](https://arxiv.org/pdf/2612.16196) |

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

图像/视频生成的计算、显存与延迟优化 · **405 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-10 | **SoPhy: Physically Plausible Video Generation via Self-Distillation**<br><sub>Md Haider Zama, David Romero, Salman Khan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17344) · [PDF](https://arxiv.org/pdf/2612.17344) |
| 2026-12-10 | **DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting**<br><sub>Miaogen Ling, Yuchen Ni, Yubao Sun</sub> | [arXiv](https://arxiv.org/abs/2612.16686) · [PDF](https://arxiv.org/pdf/2612.16686) |
| 2026-12-10 | **Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion**<br><sub>Jusen Du, Yuyang Zhao, Yu Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [Code](https://github.com/JusenD/FrameAttention) |
| 2026-12-09 | **SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation**<br><sub>Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15740) · [PDF](https://arxiv.org/pdf/2612.15740) · [Code](https://github.com/linbowen0719-beep/SuBitKV) |
| 2026-12-09 | **Dynamic-USP: Breaking the EP-Aware Compute-Memory-Communication Impossibility in Variable-Length Multimodal DiT Training**<br><sub>Zhuoru Ma, Jiahao Zhang, Chuijing Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15211) · [PDF](https://arxiv.org/pdf/2612.15211) |
| 2026-12-09 | **DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation**<br><sub>Hongze Liu, Zhiyuan Zhang, Yan Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14925) · [PDF](https://arxiv.org/pdf/2612.14925) |
| 2026-12-09 | **Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos**<br><sub>Jingrui Ye, Ziqi Zhang, Linjie Guan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14568) · [PDF](https://arxiv.org/pdf/2612.14568) |
| 2026-12-09 | **Mask-Free Defect Image Generation with Defect Prior Distillation**<br><sub>Tianyu Hao, Fengjun Guo, Li Niu</sub> | [arXiv](https://arxiv.org/abs/2612.14528) · [PDF](https://arxiv.org/pdf/2612.14528) |
| 2026-12-09 | **Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion**<br><sub>Lu Wang, Zhenyu Zhou, Can Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14481) · [PDF](https://arxiv.org/pdf/2612.14481) |
| 2026-12-09 | **NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space**<br><sub>Yecong Wan, Fan Li, Mingwen Shao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14469) · [PDF](https://arxiv.org/pdf/2612.14469) |
| 2026-12-09 | **QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation**<br><sub>Jingru Li, Gaojun Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.14231) · [PDF](https://arxiv.org/pdf/2612.14231) |
| 2026-12-08 | **Improving Hybrid Attention for Efficient Autoregressive Video Generation**<br><sub>Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) |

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
