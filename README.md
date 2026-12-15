# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-16 04:22 CST** · **2708 unique papers** · Newest submission: **2026-12-14**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 409 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 395 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 799 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 284 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 458 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 250 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 496 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 218 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 419 |

## Newly indexed · 2026-12-16

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors**<br><sub>Qi Wu, Tarasha Khurana, Deva Ramanan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22925) · [PDF](https://arxiv.org/pdf/2612.22925) |
| 2026-12-14 | **Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning**<br><sub>Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22924) · [PDF](https://arxiv.org/pdf/2612.22924) |
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark**<br><sub>Anton Sokolov</sub> | [arXiv](https://arxiv.org/abs/2612.22551) · [PDF](https://arxiv.org/pdf/2612.22551) |
| 2026-12-14 | **BOLT-KV: Rethinking KV Movement in Confidential LLM Serving**<br><sub>Tsubasa Takahashi, Shumpei Shiina, Haruka Takahashi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22447) · [PDF](https://arxiv.org/pdf/2612.22447) |
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |
| 2026-12-14 | **GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space**<br><sub>Sibing Yang, Haoang Lu, Zhenye Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22137) · [PDF](https://arxiv.org/pdf/2612.22137) |
| 2026-12-14 | **SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation**<br><sub>Yunfeng Wu, Liwei Xu, Jun Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22110) · [PDF](https://arxiv.org/pdf/2612.22110) |
| 2026-12-14 | **AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems**<br><sub>Donghwa Kang, Mingyu Jun, Doohyun Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22073) · [PDF](https://arxiv.org/pdf/2612.22073) |
| 2026-12-14 | **WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.21876) · [PDF](https://arxiv.org/pdf/2612.21876) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |
| 2026-12-14 | **Subset Selection Techniques for Robust and Efficient Machine Learning**<br><sub>Kiran Purohit</sub> | [arXiv](https://arxiv.org/abs/2612.21772) · [PDF](https://arxiv.org/pdf/2612.21772) |
| 2026-12-14 | **Virtualizing Long-Context KV Caches with Multipole Far-Field Approximations: Zero-Sync GPU-LRU Offloading Beyond VRAM Limits**<br><sub>Berenger Bramas, Clement Flint</sub> | [arXiv](https://arxiv.org/abs/2612.21735) · [PDF](https://arxiv.org/pdf/2612.21735) |
| 2026-12-14 | **Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation in LLMs**<br><sub>Yangfu Zhu, Hang Feng, Pengpeng Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21710) · [PDF](https://arxiv.org/pdf/2612.21710) |
| 2026-12-14 | **Hot-Swapping On-Screen Content in Streaming Video Generation**<br><sub>Hengyuan Cao, Mingyu Qi, Mingxuan Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21682) · [PDF](https://arxiv.org/pdf/2612.21682) |
| 2026-12-14 | **One Rollout Is Enough: Offline On-Policy Distillation for Vision-Language Models**<br><sub>Chunze Yang, Yutong Luo, Qidong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21623) · [PDF](https://arxiv.org/pdf/2612.21623) · [Code](https://github.com/Pureeeee/R3-OPD) |
| 2026-12-14 | **ChronoServe: High-Throughput Serving for Block-Diffusion Large Language Models**<br><sub>Yifan Sui, Hao Wang, Ziyuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21600) · [PDF](https://arxiv.org/pdf/2612.21600) |
| 2026-12-14 | **White-Box Model Serving at Scale**<br><sub>Zikai Wang, Jaden Fiotto-Kaufman, Adam Belfki et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21589) · [PDF](https://arxiv.org/pdf/2612.21589) |

[View all 66 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **409 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization**<br><sub>Yongkang Yang, Yi Liu, Yangrong Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21533) · [PDF](https://arxiv.org/pdf/2612.21533) |
| 2026-12-14 | **Page Parcels: Reducing Memory Storage and Traffic Requirements for Lossless LLM Inference**<br><sub>Maxwell Michalec, Swamit Tannu, Gurindar S. Sohi</sub> | [arXiv](https://arxiv.org/abs/2612.21497) · [PDF](https://arxiv.org/pdf/2612.21497) |
| 2026-12-14 | **VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation**<br><sub>Minjun Kim, Jeongin Yun, Jongjin Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21345) · [PDF](https://arxiv.org/pdf/2612.21345) |
| 2026-12-13 | **Digit-Budget Quantization: Cheap Weights for Hardwired Language Models**<br><sub>Aditya Karan</sub> | [arXiv](https://arxiv.org/abs/2612.20748) · [PDF](https://arxiv.org/pdf/2612.20748) |
| 2026-12-13 | **TanPPO: 4-Bit Reinforcement Learning for Diffusion Models**<br><sub>Darius O. Simon, Yang Ouyang, Ethan Liang Rong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20643) · [PDF](https://arxiv.org/pdf/2612.20643) |
| 2026-12-13 | **Fisher-Hessian Based Mixed-Format Quantization**<br><sub>Yutong Liu, Wen Li, Cairong Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20546) · [PDF](https://arxiv.org/pdf/2612.20546) |
| 2026-12-12 | **Fixing the Errors That Flip Answers: Output-Weighted Low-Rank Correction for Quantized Vision-Language Models**<br><sub>Jihyung Ko, Sanghyun Jo, Kyungsu Kim</sub> | [arXiv](https://arxiv.org/abs/2612.20204) · [PDF](https://arxiv.org/pdf/2612.20204) |
| 2026-12-12 | **CKKStream: Memory-Efficient Fully Homomorphic LLM Inference via Quantized Plaintext Streaming**<br><sub>Yongwoo Oh, Hyoungshick Kim</sub> | [arXiv](https://arxiv.org/abs/2612.19702) · [PDF](https://arxiv.org/pdf/2612.19702) |
| 2026-12-11 | **Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models**<br><sub>Gennaro Gala, Johannes C. Thiele, Xin Wang</sub> | [arXiv](https://arxiv.org/abs/2612.18699) · [PDF](https://arxiv.org/pdf/2612.18699) |
| 2026-12-11 | **Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses**<br><sub>Bowen Wang, Diyou Shen, Chi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18491) · [PDF](https://arxiv.org/pdf/2612.18491) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **395 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems**<br><sub>Donghwa Kang, Mingyu Jun, Doohyun Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22073) · [PDF](https://arxiv.org/pdf/2612.22073) |
| 2026-12-14 | **WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.21876) · [PDF](https://arxiv.org/pdf/2612.21876) |
| 2026-12-14 | **Subset Selection Techniques for Robust and Efficient Machine Learning**<br><sub>Kiran Purohit</sub> | [arXiv](https://arxiv.org/abs/2612.21772) · [PDF](https://arxiv.org/pdf/2612.21772) |
| 2026-12-14 | **Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation in LLMs**<br><sub>Yangfu Zhu, Hang Feng, Pengpeng Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21710) · [PDF](https://arxiv.org/pdf/2612.21710) |
| 2026-12-13 | **One Set, Every Step: Horizon-Resolved Token Pruning for Vision-Language-Action Models**<br><sub>Jing Li, Hongyu Qu, Rongxing Ding et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21026) · [PDF](https://arxiv.org/pdf/2612.21026) |
| 2026-12-13 | **LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity**<br><sub>Sukmin Cho, Jihoon Kim, Seungjae Moon et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20507) · [PDF](https://arxiv.org/pdf/2612.20507) |
| 2026-12-13 | **The Cost of Pruning Looped Language Models**<br><sub>Aakash Kumar Nain, Ayush Thakur, Anmol Sharma</sub> | [arXiv](https://arxiv.org/abs/2612.20448) · [PDF](https://arxiv.org/pdf/2612.20448) |
| 2026-12-13 | **MIGPruner: Exploring Adaptive Visual Token Allocation via Marginal Information Gain for Efficient MLLMs**<br><sub>Liupeng Li, Zhongbo Cao, Zhenyu Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20431) · [PDF](https://arxiv.org/pdf/2612.20431) |
| 2026-12-12 | **NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage**<br><sub>Xiuyang Wu, Yangning Li, Shuo Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19903) · [PDF](https://arxiv.org/pdf/2612.19903) |
| 2026-12-12 | **Puget: A Spatiotemporal-Relevance Patch Pruner for High-Throughput Video LLMs**<br><sub>Chanwut Kittivorawong, Litao Hu, Zhaoning Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19674) · [PDF](https://arxiv.org/pdf/2612.19674) |
| 2026-12-12 | **Anchor-Segment Consolidation for Token-Efficient Omni-Model Video Understanding**<br><sub>Han Wang, Hao Wu, Yajie Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19628) · [PDF](https://arxiv.org/pdf/2612.19628) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **799 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors**<br><sub>Qi Wu, Tarasha Khurana, Deva Ramanan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22925) · [PDF](https://arxiv.org/pdf/2612.22925) |
| 2026-12-14 | **Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning**<br><sub>Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22924) · [PDF](https://arxiv.org/pdf/2612.22924) |
| 2026-12-14 | **One Rollout Is Enough: Offline On-Policy Distillation for Vision-Language Models**<br><sub>Chunze Yang, Yutong Luo, Qidong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21623) · [PDF](https://arxiv.org/pdf/2612.21623) · [Code](https://github.com/Pureeeee/R3-OPD) |
| 2026-12-13 | **Does Better Rationale Generation Improve Classification? Context-Aware Fusion and Dual-Head Reasoning Distillation for Small Language Models**<br><sub>Guibin Chen</sub> | [arXiv](https://arxiv.org/abs/2612.21229) · [PDF](https://arxiv.org/pdf/2612.21229) |
| 2026-12-13 | **Spatially-Grounded Long Video Generation with Self Geometry Forcing**<br><sub>Chenguo Lin, Panwang Pan, Bowen Xue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21014) · [PDF](https://arxiv.org/pdf/2612.21014) |
| 2026-12-13 | **Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs**<br><sub>Qi Lu, Shiyan Tong, Shujie Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20573) · [PDF](https://arxiv.org/pdf/2612.20573) |
| 2026-12-13 | **FaithfulEdit: Faithful, Fast, and Training-free Source-to-Target Image Editing via Schrödinger Bridge Transition**<br><sub>Shaoliang Xu, Zehua Chen, Andong Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20373) · [PDF](https://arxiv.org/pdf/2612.20373) |
| 2026-12-13 | **Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse**<br><sub>Yu Fei, Simin Fan, Genglin Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20324) · [PDF](https://arxiv.org/pdf/2612.20324) |
| 2026-12-12 | **Pose Is Not All You Need: Task-Adaptive Perception Routing and Conformal Distillation for Animal Behavior**<br><sub>Chen Yang</sub> | [arXiv](https://arxiv.org/abs/2612.20160) · [PDF](https://arxiv.org/pdf/2612.20160) · [Code](https://github.com/healthonrails/annolid) |
| 2026-12-12 | **Delay-Aware Online Distillation Scheduling for Continual Adaptation of Edge LLMs**<br><sub>Wenhao Yuan, Chenchen Lin, Jian Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19665) · [PDF](https://arxiv.org/pdf/2612.19665) |
| 2026-12-12 | **Anchor-Segment Consolidation for Token-Efficient Omni-Model Video Understanding**<br><sub>Han Wang, Hao Wu, Yajie Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19628) · [PDF](https://arxiv.org/pdf/2612.19628) |
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **284 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **One Adapter per Token: Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers**<br><sub>Yerin Yoon, Ho Bae</sub> | [arXiv](https://arxiv.org/abs/2612.21383) · [PDF](https://arxiv.org/pdf/2612.21383) |
| 2026-12-14 | **Combining Linguistic Priors and Semantic Constraints for Low-Resource Swahili Speech Recognition**<br><sub>Hyunjoo Cho, Younghee Jeong, Mohamed Khattab et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21339) · [PDF](https://arxiv.org/pdf/2612.21339) |
| 2026-12-13 | **MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models**<br><sub>Shiwei Chen, Qian Chen</sub> | [arXiv](https://arxiv.org/abs/2612.20687) · [PDF](https://arxiv.org/pdf/2612.20687) |
| 2026-12-12 | **Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation**<br><sub>Ahmed Faraz, Wazir Ali</sub> | [arXiv](https://arxiv.org/abs/2612.20129) · [PDF](https://arxiv.org/pdf/2612.20129) |
| 2026-12-12 | **Evidence-Gated Lifecycle Decision Framework for LoRA Adapter Ecosystems**<br><sub>Joyita Chakraborty, Arpita Kundu, Ashutosh Kumar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19570) · [PDF](https://arxiv.org/pdf/2612.19570) |
| 2026-12-11 | **AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation**<br><sub>Weiying Zheng, Pengxin Guo, Zhiqi Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18712) · [PDF](https://arxiv.org/pdf/2612.18712) |
| 2026-12-11 | **FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels**<br><sub>Hongyang He, Xinyuan Song, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18687) · [PDF](https://arxiv.org/pdf/2612.18687) |
| 2026-12-11 | **ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection**<br><sub>Guangpin Tao, Kangxin Yin, Shirong Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18297) · [PDF](https://arxiv.org/pdf/2612.18297) |
| 2026-12-11 | **ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training**<br><sub>Guangfu Guo, Xiaoqian Lu, Linsey Pang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17844) · [PDF](https://arxiv.org/pdf/2612.17844) |
| 2026-12-10 | **Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy**<br><sub>Vijayaraj Nagarajan, Yingyos Jittayasothorn, Rachel R. Caspi</sub> | [arXiv](https://arxiv.org/abs/2612.17593) · [PDF](https://arxiv.org/pdf/2612.17593) · [Code](https://github.com/graphanalytics/next-word-lab/) |
| 2026-12-10 | **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents**<br><sub>Akshat Pandey, Aryan Jain, Sarwari Mallela et al.</sub> | [arXiv](https://arxiv.org/abs/2612.17231) · [PDF](https://arxiv.org/pdf/2612.17231) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **458 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark**<br><sub>Anton Sokolov</sub> | [arXiv](https://arxiv.org/abs/2612.22551) · [PDF](https://arxiv.org/pdf/2612.22551) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |
| 2026-12-14 | **SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation**<br><sub>Yunfeng Wu, Liwei Xu, Jun Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22110) · [PDF](https://arxiv.org/pdf/2612.22110) |
| 2026-12-14 | **Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory**<br><sub>Kuai Yu, Shengwen Liang</sub> | [arXiv](https://arxiv.org/abs/2612.21580) · [PDF](https://arxiv.org/pdf/2612.21580) |
| 2026-12-14 | **Page Parcels: Reducing Memory Storage and Traffic Requirements for Lossless LLM Inference**<br><sub>Maxwell Michalec, Swamit Tannu, Gurindar S. Sohi</sub> | [arXiv](https://arxiv.org/abs/2612.21497) · [PDF](https://arxiv.org/pdf/2612.21497) |
| 2026-12-13 | **Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs**<br><sub>Qi Lu, Shiyan Tong, Shujie Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20573) · [PDF](https://arxiv.org/pdf/2612.20573) |
| 2026-12-13 | **Interlace: Reclaiming Host KV Cache for LLM Agent Workflows**<br><sub>Hailiang Zhao, Wenzhuo Qian, Yufei Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20381) · [PDF](https://arxiv.org/pdf/2612.20381) |
| 2026-12-12 | **NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage**<br><sub>Xiuyang Wu, Yangning Li, Shuo Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19903) · [PDF](https://arxiv.org/pdf/2612.19903) |
| 2026-12-12 | **DSparse: A Block Diffusion Drafter with Block-Shared Sparse Attention**<br><sub>Nuo Shen, Ziyu Zhong, Yuhuan Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19852) · [PDF](https://arxiv.org/pdf/2612.19852) |
| 2026-12-11 | **Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness**<br><sub>Ruoling Qi, Yirui Liu, Xuaner Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19499) · [PDF](https://arxiv.org/pdf/2612.19499) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **250 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |
| 2026-12-14 | **WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.21876) · [PDF](https://arxiv.org/pdf/2612.21876) |
| 2026-12-13 | **SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty**<br><sub>Junzhao Huang, Tai Yu, Yiming Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20394) · [PDF](https://arxiv.org/pdf/2612.20394) · [Code](https://github.com/sugarblock233/SHORE) |
| 2026-12-12 | **SpecSched: A Coordinated Speculative Decoding Control Plane for Multi-Agent Workflows on Edge GPUs**<br><sub>Tianao Li, Yizhou Luo, Yanbo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19820) · [PDF](https://arxiv.org/pdf/2612.19820) |
| 2026-12-12 | **When Step-Level Gains Vanish: Serving Limits of Self-Speculative Decoding and Conditional Recurrence in a Hybrid Block-Diffusion MoE**<br><sub>Fanzhe Wei, Tong Li, Xing Fang</sub> | [arXiv](https://arxiv.org/abs/2612.19754) · [PDF](https://arxiv.org/pdf/2612.19754) |
| 2026-12-11 | **Coherent Parallel Drafting for Speculative Decoding in Looped Language Models**<br><sub>Tianyi Zhao, Chen Chen</sub> | [arXiv](https://arxiv.org/abs/2612.19421) · [PDF](https://arxiv.org/pdf/2612.19421) |
| 2026-12-11 | **Consolidating Specialized Drafters for Multi-Domain Speculative Decoding**<br><sub>HamidReza Imani, Ali Suvizi, Rasool Sharifi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19412) · [PDF](https://arxiv.org/pdf/2612.19412) |
| 2026-12-11 | **How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding**<br><sub>Chang Han, Yijie Hu, Wenhan Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18604) · [PDF](https://arxiv.org/pdf/2612.18604) |
| 2026-12-11 | **LuckySpec: Window-Aware Expert Pruning for Speculative Decoding in Sparse Mixture-of-Experts Models**<br><sub>Liangrui Li</sub> | [arXiv](https://arxiv.org/abs/2612.19204) · [PDF](https://arxiv.org/pdf/2612.19204) · [Code](https://github.com/larryllr/LuckySpec) |
| 2026-12-10 | **Don&#x27;t Waste Tokens: Relaxed Resampling Speculative Decoding (RRSD) for Autoregressive Image Generation**<br><sub>Juhyung Ha, Yu Wang, Frangil M Ramirez et al.</sub> | [arXiv](https://arxiv.org/abs/2612.16102) · [PDF](https://arxiv.org/pdf/2612.16102) |
| 2026-12-09 | **Diffusion Test-Time Scaling via Memory-Induced Sampling and Detail-Sensitive Reward**<br><sub>Yining Huang, Jinglin Liang, Chao Yin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.14244) · [PDF](https://arxiv.org/pdf/2612.14244) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **496 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |
| 2026-12-14 | **BOLT-KV: Rethinking KV Movement in Confidential LLM Serving**<br><sub>Tsubasa Takahashi, Shumpei Shiina, Haruka Takahashi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22447) · [PDF](https://arxiv.org/pdf/2612.22447) |
| 2026-12-14 | **Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving**<br><sub>Sheng Xiang, Zihe Wei, Longbin Lai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271) |
| 2026-12-14 | **Virtualizing Long-Context KV Caches with Multipole Far-Field Approximations: Zero-Sync GPU-LRU Offloading Beyond VRAM Limits**<br><sub>Berenger Bramas, Clement Flint</sub> | [arXiv](https://arxiv.org/abs/2612.21735) · [PDF](https://arxiv.org/pdf/2612.21735) |
| 2026-12-14 | **ChronoServe: High-Throughput Serving for Block-Diffusion Large Language Models**<br><sub>Yifan Sui, Hao Wang, Ziyuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21600) · [PDF](https://arxiv.org/pdf/2612.21600) |
| 2026-12-14 | **White-Box Model Serving at Scale**<br><sub>Zikai Wang, Jaden Fiotto-Kaufman, Adam Belfki et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21589) · [PDF](https://arxiv.org/pdf/2612.21589) |
| 2026-12-14 | **Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory**<br><sub>Kuai Yu, Shengwen Liang</sub> | [arXiv](https://arxiv.org/abs/2612.21580) · [PDF](https://arxiv.org/pdf/2612.21580) |
| 2026-12-14 | **ConServe: Decoupled Prefill-Decode Power Management as Load-Adaptive Orchestrator for High Throughput LLM Serving**<br><sub>Zhuopeng Wang, Minxian Xu, Yan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21567) · [PDF](https://arxiv.org/pdf/2612.21567) |
| 2026-12-14 | **BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity**<br><sub>Jianshu She, Jiaxuan Chen, Anton Egorov et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21547) · [PDF](https://arxiv.org/pdf/2612.21547) |
| 2026-12-14 | **Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData**<br><sub>Yuxiang Wang, Haonan Wang, Haozhe Feng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21432) · [PDF](https://arxiv.org/pdf/2612.21432) |
| 2026-12-13 | **LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity**<br><sub>Sukmin Cho, Jihoon Kim, Seungjae Moon et al.</sub> | [arXiv](https://arxiv.org/abs/2612.20507) · [PDF](https://arxiv.org/pdf/2612.20507) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **218 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |
| 2026-12-12 | **DSparse: A Block Diffusion Drafter with Block-Shared Sparse Attention**<br><sub>Nuo Shen, Ziyu Zhong, Yuhuan Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19852) · [PDF](https://arxiv.org/pdf/2612.19852) |
| 2026-12-12 | **DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models**<br><sub>Zongze Li, Xiang Tang, Feiyu Shi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19733) · [PDF](https://arxiv.org/pdf/2612.19733) |
| 2026-12-10 | **Optimal Crystal Flow for Fast and Reliable Crystal Generation**<br><sub>Seunghoon Yi, Youngwoo Cho, Jaehoon Hahm et al.</sub> | [arXiv](https://arxiv.org/abs/2612.15987) · [PDF](https://arxiv.org/pdf/2612.15987) |
| 2026-12-08 | **Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams**<br><sub>Dingcheng Zhen, Qian Qiao, Bo Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) |
| 2026-12-08 | **FoleyStream: Real-Time Streaming Audio Generation for Long Videos**<br><sub>Mengmeng Ge, Takashi Isobe, Weinong Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12604) · [PDF](https://arxiv.org/pdf/2612.12604) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |
| 2026-12-08 | **ARMem: Autoregressive Latent Memory for Streaming Video Generation**<br><sub>Ruoyu Wang, Qingdong He, Xu Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12341) · [PDF](https://arxiv.org/pdf/2612.12341) · [Code](https://github.com/wangruoyu02/ARMem) |
| 2026-12-07 | **BasisFlow: Accelerating Flow Matching Model via Global Temporal-Basis Distillation**<br><sub>Yunxiang Liu, Shuai Fu, Zicheng Duan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12152) · [PDF](https://arxiv.org/pdf/2612.12152) · [Code](https://github.com/iClaude1998/Basis-Flow) |
| 2026-12-07 | **Spectral Tracing for Fast Diffusion**<br><sub>Ting-Hsun Chi, Brian Chao, Lior Yariv et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12113) · [PDF](https://arxiv.org/pdf/2612.12113) |
| 2026-12-07 | **AVCache: Cross-Modal-Aware Diffusion Caching for Fast Audio-Video Generation**<br><sub>Jiahao Tian, Qingsong Xie, Zhifeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11383) · [PDF](https://arxiv.org/pdf/2612.11383) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **419 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-14 | **GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors**<br><sub>Qi Wu, Tarasha Khurana, Deva Ramanan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22925) · [PDF](https://arxiv.org/pdf/2612.22925) |
| 2026-12-14 | **Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning**<br><sub>Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22924) · [PDF](https://arxiv.org/pdf/2612.22924) |
| 2026-12-14 | **GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space**<br><sub>Sibing Yang, Haoang Lu, Zhenye Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22137) · [PDF](https://arxiv.org/pdf/2612.22137) |
| 2026-12-14 | **SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation**<br><sub>Yunfeng Wu, Liwei Xu, Jun Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22110) · [PDF](https://arxiv.org/pdf/2612.22110) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |
| 2026-12-14 | **Hot-Swapping On-Screen Content in Streaming Video Generation**<br><sub>Hengyuan Cao, Mingyu Qi, Mingxuan Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21682) · [PDF](https://arxiv.org/pdf/2612.21682) |
| 2026-12-13 | **Spatially-Grounded Long Video Generation with Self Geometry Forcing**<br><sub>Chenguo Lin, Panwang Pan, Bowen Xue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21014) · [PDF](https://arxiv.org/pdf/2612.21014) |
| 2026-12-12 | **DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models**<br><sub>Zongze Li, Xiang Tang, Feiyu Shi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19733) · [PDF](https://arxiv.org/pdf/2612.19733) |
| 2026-12-12 | **LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting**<br><sub>Xuanwei Chang, Fangjie Li, Ayberk Acar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19636) · [PDF](https://arxiv.org/pdf/2612.19636) |
| 2026-12-11 | **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model**<br><sub>Shengming Yin, Zhening Liu, Ningyuan Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) |
| 2026-12-11 | **From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars**<br><sub>Andrija Petrović, Miloš Milićević, Emilija Stevanović et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18661) · [PDF](https://arxiv.org/pdf/2612.18661) |
| 2026-12-11 | **DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation**<br><sub>Xiaoxi Liang, Yishan Huang, Jiasheng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.18615) · [PDF](https://arxiv.org/pdf/2612.18615) · [Code](https://github.com/shawksliang/DECODE) |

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
