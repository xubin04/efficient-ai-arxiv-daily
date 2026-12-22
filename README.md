# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-22 15:35 CST** · **2931 unique papers** · Newest submission: **2026-12-21**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 437 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 428 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 849 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 308 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 493 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 282 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 547 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 231 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 446 |

## Newly indexed · 2026-12-22

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization**<br><sub>Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34791) · [PDF](https://arxiv.org/pdf/2612.34791) |
| 2026-12-21 | **Latent Bridge Trajectory Distillation for 3D Super-Resolution**<br><sub>Zhe Xiao, Jun Xiao, Jiarong Lian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34705) · [PDF](https://arxiv.org/pdf/2612.34705) |
| 2026-12-21 | **HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling**<br><sub>Bukun Huang, Benlei Cui, Zhizeng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34558) · [PDF](https://arxiv.org/pdf/2612.34558) · [Code](https://github.com/Alibaba-VELLDEPTH/HoltSeer) |
| 2026-12-21 | **The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning**<br><sub>Chaehee Song, Seokil Ham, Wonjun Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34553) · [PDF](https://arxiv.org/pdf/2612.34553) · [Code](https://github.com/chssong/relevance-trap) |
| 2026-12-21 | **CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency**<br><sub>Eyad Alshami, Ada Görgün, Robin Hesse et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34516) · [PDF](https://arxiv.org/pdf/2612.34516) |
| 2026-12-21 | **Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference**<br><sub>Xinhao Sun, Maoliang Li, Huadong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34507) · [PDF](https://arxiv.org/pdf/2612.34507) |
| 2026-12-21 | **Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion**<br><sub>Nannan Shi</sub> | [arXiv](https://arxiv.org/abs/2612.34419) · [PDF](https://arxiv.org/pdf/2612.34419) |
| 2026-12-21 | **ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back**<br><sub>Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn</sub> | [arXiv](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404) |
| 2026-12-21 | **Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents**<br><sub>Zixuan Chen, Haiping Wang, Yuxin Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34363) · [PDF](https://arxiv.org/pdf/2612.34363) |
| 2026-12-21 | **ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation**<br><sub>Ziyan Zhang, Fengnian Yu, Jinxv Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34353) · [PDF](https://arxiv.org/pdf/2612.34353) |
| 2026-12-21 | **LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference**<br><sub>Elisabeth Fink</sub> | [arXiv](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279) · [Code](https://huggingface.co/spaces/emfink/LinTreeGemma1B) |
| 2026-12-21 | **Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students**<br><sub>Da-Yi Wu, Xuyang Wu</sub> | [arXiv](https://arxiv.org/abs/2612.34239) · [PDF](https://arxiv.org/pdf/2612.34239) |
| 2026-12-21 | **SOLM: Self-Organizing Lattice Memory for LLM Agents**<br><sub>Asrith Dasari</sub> | [arXiv](https://arxiv.org/abs/2612.34169) · [PDF](https://arxiv.org/pdf/2612.34169) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **WorldState: Scalable Implicit Memory for Interactive Video World Models**<br><sub>Wenbo Nie, Xuanyang Zhang, Lehan He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34122) · [PDF](https://arxiv.org/pdf/2612.34122) |
| 2026-12-21 | **Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding**<br><sub>Zengzipeng Tang, Yuxuan Sun, Jialin Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34111) · [PDF](https://arxiv.org/pdf/2612.34111) |
| 2026-12-21 | **INT4 Is All You Need: A Unified Theory of Computing**<br><sub>Keyao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.34098) · [PDF](https://arxiv.org/pdf/2612.34098) · [Code](https://github.com/z2512690268/allint4_kit) |
| 2026-12-21 | **Distilling World Understanding from Video Generators for Robot Control**<br><sub>Zhijing Cheng, Xuancheng Zhang, Jizhe Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34092) · [PDF](https://arxiv.org/pdf/2612.34092) |
| 2026-12-21 | **FeatureCam: Function-Preserving Safety Feature Camouflage Against Adaptive Neuron Pruning in Mixture-of-Experts LLMs**<br><sub>Gong Cheng, Minfeng Qi, Tianqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34079) · [PDF](https://arxiv.org/pdf/2612.34079) |
| 2026-12-21 | **MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation**<br><sub>Yifan Niu, Yang-Tian Sun, Haoran Feng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33958) · [PDF](https://arxiv.org/pdf/2612.33958) |

[View all 83 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **437 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **SOLM: Self-Organizing Lattice Memory for LLM Agents**<br><sub>Asrith Dasari</sub> | [arXiv](https://arxiv.org/abs/2612.34169) · [PDF](https://arxiv.org/pdf/2612.34169) |
| 2026-12-21 | **INT4 Is All You Need: A Unified Theory of Computing**<br><sub>Keyao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.34098) · [PDF](https://arxiv.org/pdf/2612.34098) · [Code](https://github.com/z2512690268/allint4_kit) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-21 | **Fast and Accurate 2:4 Pruning with Per-Block Column Permutations**<br><sub>Zitong Li, Zijun Sun, Yanning Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33774) · [PDF](https://arxiv.org/pdf/2612.33774) |
| 2026-12-20 | **MxGemmini: Hardware-Software Co-design of Fused Multi-Format Microscaling for Mixed-Precision LLMs**<br><sub>Nicolas Rakela, Man Shi, Chloe Wong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33574) · [PDF](https://arxiv.org/pdf/2612.33574) |
| 2026-12-20 | **Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers**<br><sub>Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32942) · [PDF](https://arxiv.org/pdf/2612.32942) |
| 2026-12-19 | **Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference**<br><sub>Michael Gschwind, Julien Demouth, Carlo del Mundo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32537) · [PDF](https://arxiv.org/pdf/2612.32537) |
| 2026-12-19 | **Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats**<br><sub>Jinghao Wen, Ruixuan Wang, Xianglong Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32523) · [PDF](https://arxiv.org/pdf/2612.32523) |
| 2026-12-19 | **MirrorQuant: Learnable Householder Rotations for Low-Bit LLM Quantization**<br><sub>Jiawen Guan, Weikang Meng, Zheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.32221) · [PDF](https://arxiv.org/pdf/2612.32221) · [Code](https://github.com/jiawenGuan1/MirrorQuant) |
| 2026-12-18 | **Big Model, Fixed GPUs: Multi-GPU LLM Inference That Fits, Runs Fast, and Stays Accurate**<br><sub>Luv Verma</sub> | [arXiv](https://arxiv.org/abs/2612.31723) · [PDF](https://arxiv.org/pdf/2612.31723) |
| 2026-12-18 | **Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator**<br><sub>Muhammad Ahmad, Khurram Usman Mazher, Taimur Ahmad et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31117) · [PDF](https://arxiv.org/pdf/2612.31117) |
| 2026-12-18 | **Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference**<br><sub>Changjo Lee, Suhwan Kim, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31103) · [PDF](https://arxiv.org/pdf/2612.31103) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **428 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning**<br><sub>Chaehee Song, Seokil Ham, Wonjun Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34553) · [PDF](https://arxiv.org/pdf/2612.34553) · [Code](https://github.com/chssong/relevance-trap) |
| 2026-12-21 | **CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency**<br><sub>Eyad Alshami, Ada Görgün, Robin Hesse et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34516) · [PDF](https://arxiv.org/pdf/2612.34516) |
| 2026-12-21 | **LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference**<br><sub>Elisabeth Fink</sub> | [arXiv](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279) · [Code](https://huggingface.co/spaces/emfink/LinTreeGemma1B) |
| 2026-12-21 | **FeatureCam: Function-Preserving Safety Feature Camouflage Against Adaptive Neuron Pruning in Mixture-of-Experts LLMs**<br><sub>Gong Cheng, Minfeng Qi, Tianqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34079) · [PDF](https://arxiv.org/pdf/2612.34079) |
| 2026-12-21 | **Fast and Accurate 2:4 Pruning with Per-Block Column Permutations**<br><sub>Zitong Li, Zijun Sun, Yanning Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33774) · [PDF](https://arxiv.org/pdf/2612.33774) |
| 2026-12-20 | **SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee**<br><sub>Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740) |
| 2026-12-20 | **Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs**<br><sub>Hugo Malard, Michel Olvera, Prem Seetharaman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33695) · [PDF](https://arxiv.org/pdf/2612.33695) |
| 2026-12-20 | **M$^3$MoE: Multi-Level Routing Capacity Allocation for Extremely Sparse Multimodal MoE Inference**<br><sub>Baihui Liu, Yanqi Shi, Kaiyuan Tian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33424) · [PDF](https://arxiv.org/pdf/2612.33424) |
| 2026-12-20 | **Trust-Region On-Policy Sparse Optimization for Pruning Reasoning Language Models**<br><sub>Doyoon Kim, Donghyun Oh, Minjae Oh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33368) · [PDF](https://arxiv.org/pdf/2612.33368) · [Code](https://github.com/LOG-postech/scout) |
| 2026-12-20 | **LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression**<br><sub>Shang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.32834) · [PDF](https://arxiv.org/pdf/2612.32834) · [Code](https://github.com/ra225/LoopPrune) |
| 2026-12-20 | **Keep What the Answer Needs: Visual Variational Token Compression for Vision-Language Models**<br><sub>Xiao Liang, Wenjie Yang, Yuyu Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32775) · [PDF](https://arxiv.org/pdf/2612.32775) |
| 2026-12-20 | **PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models**<br><sub>Tien Dang, Truong-Son Hy</sub> | [arXiv](https://arxiv.org/abs/2612.32705) · [PDF](https://arxiv.org/pdf/2612.32705) · [Code](https://github.com/HySonLab/pathmamba-vlm) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **849 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **Latent Bridge Trajectory Distillation for 3D Super-Resolution**<br><sub>Zhe Xiao, Jun Xiao, Jiarong Lian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34705) · [PDF](https://arxiv.org/pdf/2612.34705) |
| 2026-12-21 | **ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation**<br><sub>Ziyan Zhang, Fengnian Yu, Jinxv Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34353) · [PDF](https://arxiv.org/pdf/2612.34353) |
| 2026-12-21 | **LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference**<br><sub>Elisabeth Fink</sub> | [arXiv](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279) · [Code](https://huggingface.co/spaces/emfink/LinTreeGemma1B) |
| 2026-12-21 | **Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students**<br><sub>Da-Yi Wu, Xuyang Wu</sub> | [arXiv](https://arxiv.org/abs/2612.34239) · [PDF](https://arxiv.org/pdf/2612.34239) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **Distilling World Understanding from Video Generators for Robot Control**<br><sub>Zhijing Cheng, Xuancheng Zhang, Jizhe Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34092) · [PDF](https://arxiv.org/pdf/2612.34092) |
| 2026-12-21 | **MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation**<br><sub>Yifan Niu, Yang-Tian Sun, Haoran Feng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33958) · [PDF](https://arxiv.org/pdf/2612.33958) |
| 2026-12-21 | **Spiking Integrated Diffusion Distillation with Memory Consolidation Enhancement**<br><sub>Linghao Feng, Yinqian Sun, Qian Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33929) · [PDF](https://arxiv.org/pdf/2612.33929) · [Code](https://github.com/Caelum2000/sdifftill) |
| 2026-12-21 | **MedDriftWM: One-Step Medical World Models via Multi-Positive Drifting for Treatment Planning**<br><sub>Md Rifat Ur Rahman, Md Abtahi Majeed Chowdhury</sub> | [arXiv](https://arxiv.org/abs/2612.33778) · [PDF](https://arxiv.org/pdf/2612.33778) |
| 2026-12-20 | **LCD$^3$: Layout-Conditioned Diffusion for Dataset Distillation in Object Detection**<br><sub>Yue Cao, Mohsen Zardadi, Yu Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33631) · [PDF](https://arxiv.org/pdf/2612.33631) |
| 2026-12-20 | **Remember Before You Sharpen: Memory-Routed Test-Time Prompt Tuning for Calibrated VLMs**<br><sub>Hariseetharam Gunduboina, Biplab Banerjee</sub> | [arXiv](https://arxiv.org/abs/2612.33449) · [PDF](https://arxiv.org/pdf/2612.33449) · [Code](https://github.com/HariseetharamG/CR-TPT) |
| 2026-12-20 | **FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering**<br><sub>Haihui Liu, Yanzeng Li, Jialun Zhong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33447) · [PDF](https://arxiv.org/pdf/2612.33447) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **308 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-20 | **Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs**<br><sub>Yudi Shi, Shangzhe Di, Jiayin Cai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33419) · [PDF](https://arxiv.org/pdf/2612.33419) |
| 2026-12-20 | **AG-SDM: Aquascape generation based on stable diffusion model with low-rank adaptation**<br><sub>Muyang Zhang, Jinming Yang, Yuewei Xian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33374) · [PDF](https://arxiv.org/pdf/2612.33374) |
| 2026-12-20 | **LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation**<br><sub>Shuai Wang, Youliang Tian, Zuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33203) · [PDF](https://arxiv.org/pdf/2612.33203) |
| 2026-12-20 | **Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs**<br><sub>HuangSheng Gan</sub> | [arXiv](https://arxiv.org/abs/2612.33143) · [PDF](https://arxiv.org/pdf/2612.33143) |
| 2026-12-20 | **PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models**<br><sub>Tien Dang, Truong-Son Hy</sub> | [arXiv](https://arxiv.org/abs/2612.32705) · [PDF](https://arxiv.org/pdf/2612.32705) · [Code](https://github.com/HySonLab/pathmamba-vlm) |
| 2026-12-19 | **LoRA Parameter Generation: What Works and What Comes Next**<br><sub>Chenjia Li, Zhou Yu, Yusen Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32552) · [PDF](https://arxiv.org/pdf/2612.32552) |
| 2026-12-19 | **STAGE: Scaling Task-Specific LoRA Generation from Few-Shot Examples**<br><sub>Md Sajid Ahmed, Chenjia Li, Jiaqi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32024) · [PDF](https://arxiv.org/pdf/2612.32024) |
| 2026-12-19 | **From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift**<br><sub>Soheyl Massoudi, Nathan Corecco, Grégory Duthé et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31817) · [PDF](https://arxiv.org/pdf/2612.31817) |
| 2026-12-18 | **NG-LoRA: Closed-Form Natural-Gradient Low-Rank Adaptation for Large Language Models**<br><sub>Yan Wen, Zhaolu Kang, Siheng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31559) · [PDF](https://arxiv.org/pdf/2612.31559) |
| 2026-12-18 | **What to Protect, and How: A Unified View of Subspace Protection in Parameter-Efficient Adaptation of Language Models**<br><sub>Zhiyong Jin</sub> | [arXiv](https://arxiv.org/abs/2612.31557) · [PDF](https://arxiv.org/pdf/2612.31557) |
| 2026-12-18 | **LARVAE: Lightweight Aligned Residual Variational Autoencoders**<br><sub>Levon Papikyan, Elliot Lichtman, Awni Altabaa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31244) · [PDF](https://arxiv.org/pdf/2612.31244) · [Code](https://github.com/LevonnPapikyan/adapter-residual-vae) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **493 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back**<br><sub>Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn</sub> | [arXiv](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404) |
| 2026-12-21 | **Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents**<br><sub>Zixuan Chen, Haiping Wang, Yuxin Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34363) · [PDF](https://arxiv.org/pdf/2612.34363) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-20 | **SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee**<br><sub>Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740) |
| 2026-12-19 | **Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse**<br><sub>Yi Zhong, Jinlong Pang, Cheng-Wei Ching et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32638) · [PDF](https://arxiv.org/pdf/2612.32638) |
| 2026-12-19 | **MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation**<br><sub>Jianhan Liao, Fanhu Zeng, Yu Bao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32455) · [PDF](https://arxiv.org/pdf/2612.32455) · [Code](https://github.com/SII-ljh/MANTA) |
| 2026-12-19 | **Loop.xpu: Efficient Looped Language Model Inference on Heterogeneous Mobile SoCs**<br><sub>Hailong Zou, Taohong Han, Maoliang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32117) · [PDF](https://arxiv.org/pdf/2612.32117) |
| 2026-12-19 | **Infmem: Unified and Adaptive Memory Management for LLM Inference**<br><sub>Yufei Gao, Shaoting Feng, Yi Pan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32023) · [PDF](https://arxiv.org/pdf/2612.32023) |
| 2026-12-19 | **Portix: Efficient LLM Inference Rescheduling via Progressive KV Cache Migration**<br><sub>Yu Zhao, Shihao Zhou, Boyu Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31839) · [PDF](https://arxiv.org/pdf/2612.31839) |
| 2026-12-19 | **Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput**<br><sub>Sicheng Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.31832) · [PDF](https://arxiv.org/pdf/2612.31832) |
| 2026-12-19 | **ORAS: Opportunistic Runahead for Memory-Constrained Agent Serving**<br><sub>Eunyeong Cho, Jinha Chung, Jehyeon Bang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31797) · [PDF](https://arxiv.org/pdf/2612.31797) |
| 2026-12-18 | **CertK: Distributed Certified Indexing for Sharded Sparse Attention in Long-Context Language Models**<br><sub>Dongfang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.31652) · [PDF](https://arxiv.org/pdf/2612.31652) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **282 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization**<br><sub>Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34791) · [PDF](https://arxiv.org/pdf/2612.34791) |
| 2026-12-21 | **Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference**<br><sub>Xinhao Sun, Maoliang Li, Huadong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34507) · [PDF](https://arxiv.org/pdf/2612.34507) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding**<br><sub>Zengzipeng Tang, Yuxuan Sun, Jialin Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34111) · [PDF](https://arxiv.org/pdf/2612.34111) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-20 | **Pipelining the Loop Lattice: Exact Block-Speculative Decoding for Looped Language Models**<br><sub>Runguo Li, Zixiang Ni</sub> | [arXiv](https://arxiv.org/abs/2612.33353) · [PDF](https://arxiv.org/pdf/2612.33353) |
| 2026-12-20 | **Expanding Language Models: An Alternative Path for Test-Time Scaling**<br><sub>Siddhartha Datta, Ashton Anderson, Richard Zemel</sub> | [arXiv](https://arxiv.org/abs/2612.33003) · [PDF](https://arxiv.org/pdf/2612.33003) |
| 2026-12-19 | **Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding**<br><sub>Farhoud Jafari Kaleibar, Amr M. Zaki, Honggeun Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32635) · [PDF](https://arxiv.org/pdf/2612.32635) |
| 2026-12-19 | **Loop.xpu: Efficient Looped Language Model Inference on Heterogeneous Mobile SoCs**<br><sub>Hailong Zou, Taohong Han, Maoliang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32117) · [PDF](https://arxiv.org/pdf/2612.32117) |
| 2026-12-19 | **MobiDraft-DiT: Speculative Decoding for Diffusion Transformers on Mobile SoCs**<br><sub>Tianen Song, Xiao Zhang, Yan Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32061) · [PDF](https://arxiv.org/pdf/2612.32061) |
| 2026-12-19 | **ORAS: Opportunistic Runahead for Memory-Constrained Agent Serving**<br><sub>Eunyeong Cho, Jinha Chung, Jehyeon Bang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31797) · [PDF](https://arxiv.org/pdf/2612.31797) |
| 2026-12-18 | **QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding**<br><sub>Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31275) · [PDF](https://arxiv.org/pdf/2612.31275) · [Code](https://github.com/Czzzk/QuotaAccept) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **547 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back**<br><sub>Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn</sub> | [arXiv](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404) |
| 2026-12-21 | **Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents**<br><sub>Zixuan Chen, Haiping Wang, Yuxin Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34363) · [PDF](https://arxiv.org/pdf/2612.34363) |
| 2026-12-21 | **Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding**<br><sub>Zengzipeng Tang, Yuxuan Sun, Jialin Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34111) · [PDF](https://arxiv.org/pdf/2612.34111) |
| 2026-12-21 | **Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B**<br><sub>Li Wan, Wentao Lu, Jesse Clark</sub> | [arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [Code](https://github.com/ai-celeris/vllm-uno) |
| 2026-12-21 | **How Inference Changes LLMs from Black Box to White Box: Unified-Memory Prototyping, Zero-Patch vLLM and SGLang Plug-ins, and Cross-Engine Equivalence**<br><sub>Jioh Jung</sub> | [arXiv](https://arxiv.org/abs/2612.33896) · [PDF](https://arxiv.org/pdf/2612.33896) |
| 2026-12-21 | **Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs**<br><sub>Haoyu Gong, Zhaokang Ke, David Du</sub> | [arXiv](https://arxiv.org/abs/2612.33869) · [PDF](https://arxiv.org/pdf/2612.33869) |
| 2026-12-20 | **CoordFlow: Taming PCIe Contention Collapse via Time-Shared Link Scheduling for LLM Serving**<br><sub>Desen Sun, Sihang Liu</sub> | [arXiv](https://arxiv.org/abs/2612.33453) · [PDF](https://arxiv.org/pdf/2612.33453) |
| 2026-12-20 | **NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage**<br><sub>Benjamin Reidys, Shaobo Li, Yirui Eric Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33383) · [PDF](https://arxiv.org/pdf/2612.33383) |
| 2026-12-20 | **RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs**<br><sub>Yiming Xiang, Haiyang Shi, Jiaxin Shan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32713) · [PDF](https://arxiv.org/pdf/2612.32713) |
| 2026-12-19 | **SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity**<br><sub>Yufan Du, Yuhang Du, Chengxuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32668) · [PDF](https://arxiv.org/pdf/2612.32668) |
| 2026-12-19 | **Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse**<br><sub>Yi Zhong, Jinlong Pang, Cheng-Wei Ching et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32638) · [PDF](https://arxiv.org/pdf/2612.32638) |
| 2026-12-19 | **Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference**<br><sub>Michael Gschwind, Julien Demouth, Carlo del Mundo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32537) · [PDF](https://arxiv.org/pdf/2612.32537) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **231 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling**<br><sub>Bukun Huang, Benlei Cui, Zhizeng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34558) · [PDF](https://arxiv.org/pdf/2612.34558) · [Code](https://github.com/Alibaba-VELLDEPTH/HoltSeer) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **Spiking Integrated Diffusion Distillation with Memory Consolidation Enhancement**<br><sub>Linghao Feng, Yinqian Sun, Qian Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33929) · [PDF](https://arxiv.org/pdf/2612.33929) · [Code](https://github.com/Caelum2000/sdifftill) |
| 2026-12-20 | **PRICE: Propagation-Risk-Informed Dynamic Diffusion Caching under Exact Compute Budgets**<br><sub>Zekai Yu, Tong Zhao, Chi Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.33015) · [PDF](https://arxiv.org/pdf/2612.33015) · [Code](https://github.com/Westlake-AGI-Lab/PRICE) |
| 2026-12-19 | **Lock Settled Tokens: Accelerating Continuous Diffusion Language Models by Decoupling State Evolution from Recomputation**<br><sub>Ya Zhang, Yonggang Che, Tong Lei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32271) · [PDF](https://arxiv.org/pdf/2612.32271) |
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing**<br><sub>Miso Park, Boseok Jang, Bushin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28660) · [PDF](https://arxiv.org/pdf/2612.28660) |
| 2026-12-17 | **Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference**<br><sub>Whoi Ree Ha, Tackgeun You, Hwasup Lim</sub> | [arXiv](https://arxiv.org/abs/2612.28082) · [PDF](https://arxiv.org/pdf/2612.28082) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-16 | **Draft the Gap: Faster Diffusion Sampling by Predicting the Response to Noise**<br><sub>Bowen Xiong, Chunyu Wu, Yujie Liu</sub> | [arXiv](https://arxiv.org/abs/2612.26392) · [PDF](https://arxiv.org/pdf/2612.26392) |
| 2026-12-16 | **TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models**<br><sub>Dongjin Lee, Che Hyun Lee, Sungroh Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.26137) · [PDF](https://arxiv.org/pdf/2612.26137) |
| 2026-12-15 | **DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding**<br><sub>Steven Lee, Xudong Yang, Yurun Miao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23924) · [PDF](https://arxiv.org/pdf/2612.23924) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **446 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-21 | **Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion**<br><sub>Nannan Shi</sub> | [arXiv](https://arxiv.org/abs/2612.34419) · [PDF](https://arxiv.org/pdf/2612.34419) |
| 2026-12-21 | **WorldState: Scalable Implicit Memory for Interactive Video World Models**<br><sub>Wenbo Nie, Xuanyang Zhang, Lehan He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34122) · [PDF](https://arxiv.org/pdf/2612.34122) |
| 2026-12-21 | **MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation**<br><sub>Yifan Niu, Yang-Tian Sun, Haoran Feng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33958) · [PDF](https://arxiv.org/pdf/2612.33958) |
| 2026-12-20 | **SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee**<br><sub>Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740) |
| 2026-12-20 | **Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers**<br><sub>Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32942) · [PDF](https://arxiv.org/pdf/2612.32942) |
| 2026-12-19 | **Rosace: Serving Many Few-Step Diffusion Models for Image Generation and Editing**<br><sub>Yipeng Shen, Qianxu Wang, Jianwen Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32299) · [PDF](https://arxiv.org/pdf/2612.32299) |
| 2026-12-19 | **Student Anchoring for Few-Step Distillation of Unified Masked Diffusion Models**<br><sub>Chaoyang Wang, Boci Peng, Yun Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.32009) · [PDF](https://arxiv.org/pdf/2612.32009) |
| 2026-12-18 | **Video KV Cache Compression via Coverage-Aware Selection**<br><sub>Kunwoong Kim, JB Kim, Suhyeok Jang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31482) · [PDF](https://arxiv.org/pdf/2612.31482) |
| 2026-12-18 | **Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation**<br><sub>Tao Huang, Zhiwei Wang, Wentao Jiang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30647) · [PDF](https://arxiv.org/pdf/2612.30647) · [Code](https://github.com/MiliLab/CSG) |
| 2026-12-18 | **A fast multicriteria model for 3D crack image generation**<br><sub>Martin Alexander Memmesheimer, Andrei Rotaru, Christian Jung et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31393) · [PDF](https://arxiv.org/pdf/2612.31393) |
| 2026-12-18 | **Semantic Compass: Directional Self-Check Test-Time Scaling for Prompt-Faithful Image Generation**<br><sub>Yu Zhang, Jialei Zhou, Jiankai Zuo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30338) · [PDF](https://arxiv.org/pdf/2612.30338) |
| 2026-12-18 | **Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer**<br><sub>Jiayang Xu, Majun Zhang, Siyu Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30295) · [PDF](https://arxiv.org/pdf/2612.30295) |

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
