# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-17 15:20 CST** · **2768 unique papers** · Newest submission: **2026-12-16**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 416 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 405 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 813 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 289 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 466 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 258 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 509 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 222 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 426 |

## Newly indexed · 2026-12-17

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **General-to-Specific Knowledge Transfer: Modality-Aware On-Policy Distillation for Compact RGB-T Vision-Language Models**<br><sub>Jiawen Xi, Tianyi Zhao, Xue Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26839) · [PDF](https://arxiv.org/pdf/2612.26839) |
| 2026-12-16 | **Filtered Gumbel Sampling: Accelerating Reproducible Token Selection in Large Language Models**<br><sub>Pengwei Xing</sub> | [arXiv](https://arxiv.org/abs/2612.26706) · [PDF](https://arxiv.org/pdf/2612.26706) |
| 2026-12-16 | **Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation**<br><sub>Zhonghao Yan, Hao Chen, Nuowei Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26675) · [PDF](https://arxiv.org/pdf/2612.26675) |
| 2026-12-16 | **The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization**<br><sub>Chunyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.26652) · [PDF](https://arxiv.org/pdf/2612.26652) |
| 2026-12-16 | **CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving**<br><sub>Hao Yin, Yichen Wang, Fangyong Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26616) · [PDF](https://arxiv.org/pdf/2612.26616) |
| 2026-12-16 | **Draft the Gap: Faster Diffusion Sampling by Predicting the Response to Noise**<br><sub>Bowen Xiong, Chunyu Wu, Yujie Liu</sub> | [arXiv](https://arxiv.org/abs/2612.26392) · [PDF](https://arxiv.org/pdf/2612.26392) |
| 2026-12-16 | **Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition**<br><sub>Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma</sub> | [arXiv](https://arxiv.org/abs/2612.26227) · [PDF](https://arxiv.org/pdf/2612.26227) · [Code](https://github.com/QiuWilliam/ST-AWF.git) |
| 2026-12-16 | **Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding**<br><sub>Hui Zeng, Xinran Wei, Wenxuan Hou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26162) · [PDF](https://arxiv.org/pdf/2612.26162) · [Code](https://github.com/hzeng2000/Ocyroe) |
| 2026-12-16 | **TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models**<br><sub>Dongjin Lee, Che Hyun Lee, Sungroh Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.26137) · [PDF](https://arxiv.org/pdf/2612.26137) |
| 2026-12-16 | **When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression**<br><sub>Yufeng Li, Peng Zeng, Dezhang Kong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26129) · [PDF](https://arxiv.org/pdf/2612.26129) · [Code](https://github.com/LYF199903/PERSIST) |
| 2026-12-16 | **Hybrid Inference: Serving LLMs on Local GPUs with SLO-Aware Remote Offloading**<br><sub>Glen Liu, Muxin Tian, Yiyu Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26123) · [PDF](https://arxiv.org/pdf/2612.26123) |
| 2026-12-16 | **EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving**<br><sub>Zuxi Chen, Yuhuan Zhao, Mo Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26085) · [PDF](https://arxiv.org/pdf/2612.26085) |
| 2026-12-16 | **Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation**<br><sub>Junwei Chen, Jinrui Zhang, Zhiyuan Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26075) · [PDF](https://arxiv.org/pdf/2612.26075) · [Code](https://github.com/PolyU-VCLab/StreamDuo) |
| 2026-12-16 | **$C^2$: Content-Aware Token Compression for Efficient Video LLMs**<br><sub>Joonsik Nam, Hyunbin Kim, Hyunwoo Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26061) · [PDF](https://arxiv.org/pdf/2612.26061) · [Code](https://github.com/wwwjjn/C2) |
| 2026-12-16 | **ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference**<br><sub>Yongji Long, Jintao Li, Hanlin Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26034) · [PDF](https://arxiv.org/pdf/2612.26034) · [Code](https://github.com/Adamlong3/ReTree) |
| 2026-12-16 | **BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents**<br><sub>Chihun Choi, Jungyoon Shin, Hyosu Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26032) · [PDF](https://arxiv.org/pdf/2612.26032) |
| 2026-12-16 | **TOSS: Test-Time On-Policy Self-Distillation for Continual Self-Improvement**<br><sub>Meng Lou, Xilin Chen, Yizhou Yu</sub> | [arXiv](https://arxiv.org/abs/2612.25962) · [PDF](https://arxiv.org/pdf/2612.25962) · [Code](https://github.com/LMMMEng/TOSS) |
| 2026-12-16 | **Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues**<br><sub>Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25920) · [PDF](https://arxiv.org/pdf/2612.25920) |

[View all 32 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **416 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization**<br><sub>Chunyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.26652) · [PDF](https://arxiv.org/pdf/2612.26652) |
| 2026-12-15 | **Exploring Hardware Support for Ternary LLMs in CPUs**<br><sub>David Aledo, Sergio Martinez-Arribas, Pablo Prieto et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25365) · [PDF](https://arxiv.org/pdf/2612.25365) |
| 2026-12-15 | **SALTQ: Saliency-Allocated Low-Bit Trainability for Quantized LLM Fine-Tuning**<br><sub>Jingze Ge, Yun Liu, Wanqi Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24385) · [PDF](https://arxiv.org/pdf/2612.24385) |
| 2026-12-15 | **The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models**<br><sub>Amit Sagtani, Saloni Garg</sub> | [arXiv](https://arxiv.org/abs/2612.24159) · [PDF](https://arxiv.org/pdf/2612.24159) |
| 2026-12-15 | **Residual Geometry as a Diagnostic for Hidden Failure Modes in Fast Language Model Compression**<br><sub>Jun-Sik Yoo</sub> | [arXiv](https://arxiv.org/abs/2612.23595) · [PDF](https://arxiv.org/pdf/2612.23595) |
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization**<br><sub>Yongkang Yang, Yi Liu, Yangrong Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21533) · [PDF](https://arxiv.org/pdf/2612.21533) |
| 2026-12-14 | **Page Parcels: Reducing Memory Storage and Traffic Requirements for Lossless LLM Inference**<br><sub>Maxwell Michalec, Swamit Tannu, Gurindar S. Sohi</sub> | [arXiv](https://arxiv.org/abs/2612.21497) · [PDF](https://arxiv.org/pdf/2612.21497) |
| 2026-12-14 | **VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation**<br><sub>Minjun Kim, Jeongin Yun, Jongjin Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21345) · [PDF](https://arxiv.org/pdf/2612.21345) |
| 2026-12-13 | **Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression**<br><sub>Harsh Kumar</sub> | [arXiv](https://arxiv.org/abs/2612.23087) · [PDF](https://arxiv.org/pdf/2612.23087) |
| 2026-12-13 | **Can a weight editor still identify its target after quantization?**<br><sub>Dekun Yang</sub> | [arXiv](https://arxiv.org/abs/2612.23086) · [PDF](https://arxiv.org/pdf/2612.23086) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **405 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression**<br><sub>Yufeng Li, Peng Zeng, Dezhang Kong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26129) · [PDF](https://arxiv.org/pdf/2612.26129) · [Code](https://github.com/LYF199903/PERSIST) |
| 2026-12-16 | **$C^2$: Content-Aware Token Compression for Efficient Video LLMs**<br><sub>Joonsik Nam, Hyunbin Kim, Hyunwoo Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26061) · [PDF](https://arxiv.org/pdf/2612.26061) · [Code](https://github.com/wwwjjn/C2) |
| 2026-12-16 | **BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents**<br><sub>Chihun Choi, Jungyoon Shin, Hyosu Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26032) · [PDF](https://arxiv.org/pdf/2612.26032) |
| 2026-12-16 | **RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution**<br><sub>Yaoqi Chen, Baotong Lu, Qianxi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25912) · [PDF](https://arxiv.org/pdf/2612.25912) · [Code](https://github.com/microsoft/RetrievalAttention) |
| 2026-12-16 | **Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity**<br><sub>Yifan Cai, Ting Hu, Zhe Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25868) · [PDF](https://arxiv.org/pdf/2612.25868) |
| 2026-12-16 | **CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers**<br><sub>Kerry Yi</sub> | [arXiv](https://arxiv.org/abs/2612.25814) · [PDF](https://arxiv.org/pdf/2612.25814) |
| 2026-12-16 | **Prune to Fuse: Multi-sensor Fusion as a Token Pruning Problem for Vision-Language Models**<br><sub>Haitian Zhang, Junzhe Zhou, Luxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25768) · [PDF](https://arxiv.org/pdf/2612.25768) |
| 2026-12-15 | **BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget**<br><sub>Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25139) · [PDF](https://arxiv.org/pdf/2612.25139) |
| 2026-12-15 | **Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes**<br><sub>Rishi Ravikumar, Riza Batista-Navarro</sub> | [arXiv](https://arxiv.org/abs/2612.24258) · [PDF](https://arxiv.org/pdf/2612.24258) |
| 2026-12-15 | **Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding**<br><sub>Rui Guo, Xiandong Zhao, Tiantian Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23699) · [PDF](https://arxiv.org/pdf/2612.23699) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems**<br><sub>Donghwa Kang, Mingyu Jun, Doohyun Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22073) · [PDF](https://arxiv.org/pdf/2612.22073) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **813 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-16 | **General-to-Specific Knowledge Transfer: Modality-Aware On-Policy Distillation for Compact RGB-T Vision-Language Models**<br><sub>Jiawen Xi, Tianyi Zhao, Xue Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26839) · [PDF](https://arxiv.org/pdf/2612.26839) |
| 2026-12-16 | **Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation**<br><sub>Zhonghao Yan, Hao Chen, Nuowei Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26675) · [PDF](https://arxiv.org/pdf/2612.26675) |
| 2026-12-16 | **Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation**<br><sub>Junwei Chen, Jinrui Zhang, Zhiyuan Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26075) · [PDF](https://arxiv.org/pdf/2612.26075) · [Code](https://github.com/PolyU-VCLab/StreamDuo) |
| 2026-12-16 | **TOSS: Test-Time On-Policy Self-Distillation for Continual Self-Improvement**<br><sub>Meng Lou, Xilin Chen, Yizhou Yu</sub> | [arXiv](https://arxiv.org/abs/2612.25962) · [PDF](https://arxiv.org/pdf/2612.25962) · [Code](https://github.com/LMMMEng/TOSS) |
| 2026-12-16 | **Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models**<br><sub>Yuxiang Wang, Kunyu Feng, Haoning Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25816) · [PDF](https://arxiv.org/pdf/2612.25816) · [Code](https://github.com/JensenYX/SOFT) |
| 2026-12-16 | **CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers**<br><sub>Kerry Yi</sub> | [arXiv](https://arxiv.org/abs/2612.25814) · [PDF](https://arxiv.org/pdf/2612.25814) |
| 2026-12-15 | **Entity J-Space Is an Output Interface, Not the Consumer-Independent Code at the Memory Position**<br><sub>James O&#x27;Neill, Fergal Reid</sub> | [arXiv](https://arxiv.org/abs/2612.25419) · [PDF](https://arxiv.org/pdf/2612.25419) |
| 2026-12-15 | **Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive Video Generation**<br><sub>Hongze Chen, Lunjie Zhu, Xingtong Ge et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25314) · [PDF](https://arxiv.org/pdf/2612.25314) |
| 2026-12-15 | **EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback**<br><sub>Junyi Bian, Chenghao Yang, Haipang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24603) · [PDF](https://arxiv.org/pdf/2612.24603) |
| 2026-12-15 | **RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer**<br><sub>Haonan Li, Linxin Guo, Hongyuan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24571) · [PDF](https://arxiv.org/pdf/2612.24571) · [Code](https://github.com/RH-RunningHub/RH-H3-Infinite) |
| 2026-12-15 | **Same Answer, Different Lesson: Defending On-Policy Distillation via Signal Decoupling**<br><sub>Yufan Zhou, Suyun Zhao, Hong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23878) · [PDF](https://arxiv.org/pdf/2612.23878) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **289 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition**<br><sub>Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma</sub> | [arXiv](https://arxiv.org/abs/2612.26227) · [PDF](https://arxiv.org/pdf/2612.26227) · [Code](https://github.com/QiuWilliam/ST-AWF.git) |
| 2026-12-16 | **Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues**<br><sub>Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25920) · [PDF](https://arxiv.org/pdf/2612.25920) |
| 2026-12-16 | **Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers**<br><sub>Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25687) · [PDF](https://arxiv.org/pdf/2612.25687) |
| 2026-12-15 | **Dual-Null LoRA: Decoupling Fine-Tuning Updates from Safety Alignment**<br><sub>Markus Hisch, Yi Ren, Yarin Gal et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25563) · [PDF](https://arxiv.org/pdf/2612.25563) |
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **One Adapter per Token: Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers**<br><sub>Yerin Yoon, Ho Bae</sub> | [arXiv](https://arxiv.org/abs/2612.21383) · [PDF](https://arxiv.org/pdf/2612.21383) |
| 2026-12-14 | **Combining Linguistic Priors and Semantic Constraints for Low-Resource Swahili Speech Recognition**<br><sub>Hyunjoo Cho, Younghee Jeong, Mohamed Khattab et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21339) · [PDF](https://arxiv.org/pdf/2612.21339) |
| 2026-12-13 | **MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models**<br><sub>Shiwei Chen, Qian Chen</sub> | [arXiv](https://arxiv.org/abs/2612.20687) · [PDF](https://arxiv.org/pdf/2612.20687) |
| 2026-12-12 | **Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation**<br><sub>Ahmed Faraz, Wazir Ali</sub> | [arXiv](https://arxiv.org/abs/2612.20129) · [PDF](https://arxiv.org/pdf/2612.20129) |
| 2026-12-12 | **Evidence-Gated Lifecycle Decision Framework for LoRA Adapter Ecosystems**<br><sub>Joyita Chakraborty, Arpita Kundu, Ashutosh Kumar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19570) · [PDF](https://arxiv.org/pdf/2612.19570) |
| 2026-12-11 | **AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation**<br><sub>Weiying Zheng, Pengxin Guo, Zhiqi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18712) · [PDF](https://arxiv.org/pdf/2612.18712) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **466 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution**<br><sub>Yaoqi Chen, Baotong Lu, Qianxi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25912) · [PDF](https://arxiv.org/pdf/2612.25912) · [Code](https://github.com/microsoft/RetrievalAttention) |
| 2026-12-16 | **CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers**<br><sub>Kerry Yi</sub> | [arXiv](https://arxiv.org/abs/2612.25814) · [PDF](https://arxiv.org/pdf/2612.25814) |
| 2026-12-16 | **Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers**<br><sub>Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25687) · [PDF](https://arxiv.org/pdf/2612.25687) |
| 2026-12-15 | **Reviving Persistent Memory in the AI Era: Characterization and Guidelines for CXL-PCM**<br><sub>Yanjing Wang, Lizhou Wu, Hanzhi Xun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24477) · [PDF](https://arxiv.org/pdf/2612.24477) |
| 2026-12-15 | **Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes**<br><sub>Rishi Ravikumar, Riza Batista-Navarro</sub> | [arXiv](https://arxiv.org/abs/2612.24258) · [PDF](https://arxiv.org/pdf/2612.24258) |
| 2026-12-15 | **Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models**<br><sub>Yihao Liang, Niraj K. Jha</sub> | [arXiv](https://arxiv.org/abs/2612.23920) · [PDF](https://arxiv.org/pdf/2612.23920) |
| 2026-12-14 | **How Far Must Gradients Travel in Fast-Weight Language Models?**<br><sub>Marcus Armstrong</sub> | [arXiv](https://arxiv.org/abs/2612.23341) · [PDF](https://arxiv.org/pdf/2612.23341) |
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark**<br><sub>Anton Sokolov</sub> | [arXiv](https://arxiv.org/abs/2612.22551) · [PDF](https://arxiv.org/pdf/2612.22551) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **258 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding**<br><sub>Hui Zeng, Xinran Wei, Wenxuan Hou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26162) · [PDF](https://arxiv.org/pdf/2612.26162) · [Code](https://github.com/hzeng2000/Ocyroe) |
| 2026-12-16 | **ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference**<br><sub>Yongji Long, Jintao Li, Hanlin Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26034) · [PDF](https://arxiv.org/pdf/2612.26034) · [Code](https://github.com/Adamlong3/ReTree) |
| 2026-12-15 | **Zero Entropy Speculative Decoding**<br><sub>Morris Yau, Chris Re, Percy Liang</sub> | [arXiv](https://arxiv.org/abs/2612.25280) · [PDF](https://arxiv.org/pdf/2612.25280) |
| 2026-12-15 | **DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding**<br><sub>Steven Lee, Xudong Yang, Yurun Miao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23924) · [PDF](https://arxiv.org/pdf/2612.23924) |
| 2026-12-15 | **SpeCo: Unifying Draft Model Training for Speculative Decoding**<br><sub>Peixiang Tan, Shuang Li, Runping Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23918) · [PDF](https://arxiv.org/pdf/2612.23918) · [Code](https://github.com/verl-project/verl-SpeCo) |
| 2026-12-15 | **Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding**<br><sub>Rui Guo, Xiandong Zhao, Tiantian Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23699) · [PDF](https://arxiv.org/pdf/2612.23699) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |
| 2026-12-14 | **WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.21876) · [PDF](https://arxiv.org/pdf/2612.21876) |
| 2026-12-13 | **SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty**<br><sub>Junzhao Huang, Tai Yu, Yiming Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20394) · [PDF](https://arxiv.org/pdf/2612.20394) · [Code](https://github.com/sugarblock233/SHORE) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **509 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Filtered Gumbel Sampling: Accelerating Reproducible Token Selection in Large Language Models**<br><sub>Pengwei Xing</sub> | [arXiv](https://arxiv.org/abs/2612.26706) · [PDF](https://arxiv.org/pdf/2612.26706) |
| 2026-12-16 | **CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving**<br><sub>Hao Yin, Yichen Wang, Fangyong Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26616) · [PDF](https://arxiv.org/pdf/2612.26616) |
| 2026-12-16 | **Hybrid Inference: Serving LLMs on Local GPUs with SLO-Aware Remote Offloading**<br><sub>Glen Liu, Muxin Tian, Yiyu Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26123) · [PDF](https://arxiv.org/pdf/2612.26123) |
| 2026-12-16 | **EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving**<br><sub>Zuxi Chen, Yuhuan Zhao, Mo Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26085) · [PDF](https://arxiv.org/pdf/2612.26085) |
| 2026-12-15 | **SafeServe: Securing LLM Agents via Introspective Serving**<br><sub>Yibo Zhao, Yunze Zhao, Nengneng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25579) · [PDF](https://arxiv.org/pdf/2612.25579) · [Code](https://github.com/ProjectDMX/SafeServe) |
| 2026-12-15 | **Estimating LLM Serving Latency Near and Beyond the Training Data**<br><sub>Yasmin Moslem, John D. Kelleher</sub> | [arXiv](https://arxiv.org/abs/2612.25078) · [PDF](https://arxiv.org/pdf/2612.25078) · [Code](https://github.com/ymoslem/ServeRoofline) |
| 2026-12-15 | **Asymmetric Optical Broadcast Memory: Slow Fiber for Fast Prefill**<br><sub>Hannah Atmer, Stefanos Kaxiras</sub> | [arXiv](https://arxiv.org/abs/2612.24686) · [PDF](https://arxiv.org/pdf/2612.24686) |
| 2026-12-15 | **EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback**<br><sub>Junyi Bian, Chenghao Yang, Haipang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24603) · [PDF](https://arxiv.org/pdf/2612.24603) |
| 2026-12-15 | **Reviving Persistent Memory in the AI Era: Characterization and Guidelines for CXL-PCM**<br><sub>Yanjing Wang, Lizhou Wu, Hanzhi Xun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24477) · [PDF](https://arxiv.org/pdf/2612.24477) |
| 2026-12-15 | **CNMSearch: Residency-Preserving Whole-Program Compilation for Compute-Near-Memory Systems**<br><sub>Clément Fournier, Georg Maximilian Kunze, Jeronimo Castrillon et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24197) · [PDF](https://arxiv.org/pdf/2612.24197) |
| 2026-12-15 | **Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding**<br><sub>Rui Guo, Xiandong Zhao, Tiantian Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23699) · [PDF](https://arxiv.org/pdf/2612.23699) |
| 2026-12-15 | **DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems**<br><sub>Seokjin Hwang, Kiwan Maeng</sub> | [arXiv](https://arxiv.org/abs/2612.23651) · [PDF](https://arxiv.org/pdf/2612.23651) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **222 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Draft the Gap: Faster Diffusion Sampling by Predicting the Response to Noise**<br><sub>Bowen Xiong, Chunyu Wu, Yujie Liu</sub> | [arXiv](https://arxiv.org/abs/2612.26392) · [PDF](https://arxiv.org/pdf/2612.26392) |
| 2026-12-16 | **TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models**<br><sub>Dongjin Lee, Che Hyun Lee, Sungroh Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.26137) · [PDF](https://arxiv.org/pdf/2612.26137) |
| 2026-12-15 | **DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding**<br><sub>Steven Lee, Xudong Yang, Yurun Miao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23924) · [PDF](https://arxiv.org/pdf/2612.23924) |
| 2026-12-15 | **AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding**<br><sub>Fei Zuo, Yizhou Huang, Kezhi Wang</sub> | [arXiv](https://arxiv.org/abs/2612.23806) · [PDF](https://arxiv.org/pdf/2612.23806) |
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |
| 2026-12-12 | **DSparse: A Block Diffusion Drafter with Block-Shared Sparse Attention**<br><sub>Nuo Shen, Ziyu Zhong, Yuhuan Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19852) · [PDF](https://arxiv.org/pdf/2612.19852) |
| 2026-12-12 | **DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models**<br><sub>Zongze Li, Xiang Tang, Feiyu Shi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19733) · [PDF](https://arxiv.org/pdf/2612.19733) |
| 2026-12-10 | **Optimal Crystal Flow for Fast and Reliable Crystal Generation**<br><sub>Seunghoon Yi, Youngwoo Cho, Jaehoon Hahm et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15987) · [PDF](https://arxiv.org/pdf/2612.15987) |
| 2026-12-08 | **Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams**<br><sub>Dingcheng Zhen, Qian Qiao, Bo Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) |
| 2026-12-08 | **FoleyStream: Real-Time Streaming Audio Generation for Long Videos**<br><sub>Mengmeng Ge, Takashi Isobe, Weinong Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12604) · [PDF](https://arxiv.org/pdf/2612.12604) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **426 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-15 | **Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive Video Generation**<br><sub>Hongze Chen, Lunjie Zhu, Xingtong Ge et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25314) · [PDF](https://arxiv.org/pdf/2612.25314) |
| 2026-12-15 | **RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer**<br><sub>Haonan Li, Linxin Guo, Hongyuan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24571) · [PDF](https://arxiv.org/pdf/2612.24571) · [Code](https://github.com/RH-RunningHub/RH-H3-Infinite) |
| 2026-12-15 | **GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling**<br><sub>Shuoyan Wei, Feng Li, Man Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24557) · [PDF](https://arxiv.org/pdf/2612.24557) |
| 2026-12-15 | **MOSAICache: Heterogeneous Memory for Long-Video Generation**<br><sub>Suyang Hou, Rui Zhao, Binyan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23678) · [PDF](https://arxiv.org/pdf/2612.23678) |
| 2026-12-15 | **C-Looped-DiTs: Compressed Looped Diffusion Transformers for Efficient Text-to-Image Synthesis**<br><sub>Shufan Li, Akash Gokul, Konstantinos Kallidromitis et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23492) · [PDF](https://arxiv.org/pdf/2612.23492) |
| 2026-12-14 | **RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation**<br><sub>Penglin Li, Weihang Li, Wanli Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23210) · [PDF](https://arxiv.org/pdf/2612.23210) |
| 2026-12-14 | **GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors**<br><sub>Qi Wu, Tarasha Khurana, Deva Ramanan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22925) · [PDF](https://arxiv.org/pdf/2612.22925) |
| 2026-12-14 | **Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning**<br><sub>Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22924) · [PDF](https://arxiv.org/pdf/2612.22924) |
| 2026-12-14 | **GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space**<br><sub>Sibing Yang, Haoang Lu, Zhenye Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22137) · [PDF](https://arxiv.org/pdf/2612.22137) |
| 2026-12-14 | **SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation**<br><sub>Yunfeng Wu, Liwei Xu, Jun Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22110) · [PDF](https://arxiv.org/pdf/2612.22110) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |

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
