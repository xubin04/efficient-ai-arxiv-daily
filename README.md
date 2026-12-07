# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-07 17:52 CST** · **2396 unique papers** · Newest submission: **2026-12-04**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 373 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 347 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 719 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 249 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 395 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 225 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 419 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 199 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 360 |

## Newly indexed · 2026-12-07

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **CENT$: Cost-Efficient Token Serving at Scale**<br><sub>Hakbeom Jang, Inho Song, Younghun Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07902) · [PDF](https://arxiv.org/pdf/2612.07902) |
| 2026-12-04 | **Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts**<br><sub>Yuyang Zhang, Yuxin Li</sub> | [arXiv](https://arxiv.org/abs/2612.07748) · [PDF](https://arxiv.org/pdf/2612.07748) · [Code](https://github.com/dwe-lab/DWC) |
| 2026-12-04 | **Rider: Effective Acceleration of Rollback-Capable Diffusion Language Models**<br><sub>Xuning He, Qingyuan Shi, Binghuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07680) · [PDF](https://arxiv.org/pdf/2612.07680) |
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |
| 2026-12-04 | **VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling**<br><sub>Lingyuan Liu, Mengxiang Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.07534) · [PDF](https://arxiv.org/pdf/2612.07534) |
| 2026-12-04 | **When the Crop View Becomes Privileged: Length-Routed Teachers for High-Resolution Visual Self-Distillation**<br><sub>Jongmok Kim, Junmo Koo, Haemoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07441) · [PDF](https://arxiv.org/pdf/2612.07441) |
| 2026-12-04 | **PACE: Predicting Action-Critical Evidence for KV Cache Compression in GUI Agents**<br><sub>Haoxiang Lei, Weikai Xu, Yuhang Zhan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07418) · [PDF](https://arxiv.org/pdf/2612.07418) |
| 2026-12-04 | **REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing**<br><sub>Jingxuan He, Siyu Xu, Yunke Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07412) · [PDF](https://arxiv.org/pdf/2612.07412) |
| 2026-12-04 | **RIHA: An RRAM-in-HBM Architecture for Capacity and Bandwidth Scaling in Long-Context LLM Inference**<br><sub>Haoran Wang, Jie Ren, Nazek El-Atab</sub> | [arXiv](https://arxiv.org/abs/2612.07388) · [PDF](https://arxiv.org/pdf/2612.07388) |
| 2026-12-04 | **CycleDrift: One-Step Unpaired Image Translation with Drifting Models**<br><sub>Diego Hernández Antón, Serkan Sulun, Yuanzhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07383) · [PDF](https://arxiv.org/pdf/2612.07383) · [Code](https://github.com/Diiego-HA/CycleDrift) |
| 2026-12-04 | **Embedding Metagenomes via Parameter-Efficient Fine-Tuning**<br><sub>Theo Karaboghossian, Yann Chevaleyre, Kaiyuan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07352) · [PDF](https://arxiv.org/pdf/2612.07352) |
| 2026-12-04 | **SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction**<br><sub>Zheng Fang, Hongyang He, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07278) · [PDF](https://arxiv.org/pdf/2612.07278) |
| 2026-12-04 | **Tracing What LoRA Learns in Continual Biomedical Vision-Language Adaptation**<br><sub>Zhengshan Wang, Yingxu Wang, Yang Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07248) · [PDF](https://arxiv.org/pdf/2612.07248) |
| 2026-12-04 | **PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion**<br><sub>Tianchen Wang, Xiaoyang Liu, Zheng Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07246) · [PDF](https://arxiv.org/pdf/2612.07246) |
| 2026-12-04 | **GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs**<br><sub>Chenyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.07240) · [PDF](https://arxiv.org/pdf/2612.07240) |
| 2026-12-04 | **DepthPivot: Moving the Prefill-Decode Boundary in LLM Serving**<br><sub>Hao Zhou, Long Zhou, Mëmëdhe Ibrahimi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07221) · [PDF](https://arxiv.org/pdf/2612.07221) |
| 2026-12-04 | **Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation**<br><sub>Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07023) · [PDF](https://arxiv.org/pdf/2612.07023) |
| 2026-12-04 | **TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation**<br><sub>Yushuai Song, Weining Wang, Weize Quan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06998) · [PDF](https://arxiv.org/pdf/2612.06998) |
| 2026-12-04 | **Fast and Slow Thinking in AI**<br><sub>GuangYang Wu</sub> | [arXiv](https://arxiv.org/abs/2612.06928) · [PDF](https://arxiv.org/pdf/2612.06928) · [Code](https://github.com/JoeyMonki/Fast-and-Slow-Thinking-in-AI) |
| 2026-12-04 | **Unifying Expert Distillation for Multimodal Understanding and Generation**<br><sub>Quanfeng Lu, Yike Wang, Yuheng Lei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06875) · [PDF](https://arxiv.org/pdf/2612.06875) |

[View all 33 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **373 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |
| 2026-12-04 | **GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs**<br><sub>Chenyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.07240) · [PDF](https://arxiv.org/pdf/2612.07240) |
| 2026-12-04 | **Shall I Uncensor Thee Now or Later? A Tale of Abliteration and Quantization**<br><sub>Richard J. Young</sub> | [arXiv](https://arxiv.org/abs/2612.06673) · [PDF](https://arxiv.org/pdf/2612.06673) |
| 2026-12-03 | **Fixed-Point Smoothing for Group-Wise Quantization**<br><sub>Ba-Thinh Lam, Tam Ngoc-Bang Nguyen, Jingyi Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05140) · [PDF](https://arxiv.org/pdf/2612.05140) |
| 2026-12-03 | **A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier**<br><sub>Haotian Gao, Feng Zhang, Changya Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04985) · [PDF](https://arxiv.org/pdf/2612.04985) · [Code](https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization) |
| 2026-12-03 | **CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization**<br><sub>Hongyaoxing Gu, Keke Li, Zhuoyuan Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04850) · [PDF](https://arxiv.org/pdf/2612.04850) |
| 2026-12-02 | **Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization**<br><sub>Yangchengyu Zhou, Yuhang Zhou, Lisha Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04275) · [PDF](https://arxiv.org/pdf/2612.04275) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **AutoCache: Agentic Search for LLM Prefix Cache Compression**<br><sub>Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) |
| 2026-12-02 | **Strassen-Winograd Matrix Multiplies and Apple Silicon: Two Fast Things That Go Fast Together**<br><sub>David G. Andersen</sub> | [arXiv](https://arxiv.org/abs/2612.03052) · [PDF](https://arxiv.org/pdf/2612.03052) |
| 2026-12-02 | **Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error**<br><sub>Shrey Shah, Rohith Kukkala</sub> | [arXiv](https://arxiv.org/abs/2612.03029) · [PDF](https://arxiv.org/pdf/2612.03029) |
| 2026-12-01 | **SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing**<br><sub>Guoqiang Yang, Yuedong Tan</sub> | [arXiv](https://arxiv.org/abs/2612.02106) · [PDF](https://arxiv.org/pdf/2612.02106) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **347 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Fast and Slow Thinking in AI**<br><sub>GuangYang Wu</sub> | [arXiv](https://arxiv.org/abs/2612.06928) · [PDF](https://arxiv.org/pdf/2612.06928) · [Code](https://github.com/JoeyMonki/Fast-and-Slow-Thinking-in-AI) |
| 2026-12-04 | **SMVP: Multi-View Visual Token Pruning for Accelerating Vision-Language Spatial Understanding**<br><sub>Yunfeng Fan, Zien Wang, Jinqiang Cui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06846) · [PDF](https://arxiv.org/pdf/2612.06846) · [Code](https://github.com/fanyunfeng-bit/SMVP) |
| 2026-12-04 | **Learning Variable Length Visual Tokens for Efficient Vision Language Models**<br><sub>Yusen Peng, Valentin Hofmann, Yuki M Asano et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06803) · [PDF](https://arxiv.org/pdf/2612.06803) · [Code](https://github.com/skai-research/VLVLM) |
| 2026-12-03 | **Too Many Paths to Forget: Adaptive Layer Skipping Defeats Unlearning in Vision-Language Models**<br><sub>Nima Naderloui, Shenao Yan, Binghui Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06638) · [PDF](https://arxiv.org/pdf/2612.06638) |
| 2026-12-03 | **Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models**<br><sub>Jintao Cheng, Haozhe Wang, Weibin Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06518) · [PDF](https://arxiv.org/pdf/2612.06518) |
| 2026-12-03 | **Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky and Two Higher-Order Extensions**<br><sub>Glenn Grant Richards, Aidan Pinero, Jose Antonio Alvarez</sub> | [arXiv](https://arxiv.org/abs/2612.06446) · [PDF](https://arxiv.org/pdf/2612.06446) · [Code](https://github.com/arpinero/ECE210-Project) |
| 2026-12-03 | **Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing**<br><sub>Hao Phung, Matan Levy, Kfir Aberman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) |
| 2026-12-03 | **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**<br><sub>Jiahang Bai, Leyang Wang, Zixuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) |
| 2026-12-03 | **RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs**<br><sub>Sihang Zhao, Chengjie Jiang, Jing Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06109) · [PDF](https://arxiv.org/pdf/2612.06109) · [Code](https://github.com/sihang-ok/RSPrune.git) |
| 2026-12-03 | **DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models**<br><sub>Lin Sha, Qinghai Miao, Min Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06007) · [PDF](https://arxiv.org/pdf/2612.06007) |
| 2026-12-03 | **Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs**<br><sub>Jose I. Mestre, Alberto Fernández-Hernández, Cristian Pérez-Corral et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05711) · [PDF](https://arxiv.org/pdf/2612.05711) |
| 2026-12-03 | **StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs**<br><sub>Jialong Xue, Junhao Du, Xuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05508) · [PDF](https://arxiv.org/pdf/2612.05508) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **719 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts**<br><sub>Yuyang Zhang, Yuxin Li</sub> | [arXiv](https://arxiv.org/abs/2612.07748) · [PDF](https://arxiv.org/pdf/2612.07748) · [Code](https://github.com/dwe-lab/DWC) |
| 2026-12-04 | **VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling**<br><sub>Lingyuan Liu, Mengxiang Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.07534) · [PDF](https://arxiv.org/pdf/2612.07534) |
| 2026-12-04 | **When the Crop View Becomes Privileged: Length-Routed Teachers for High-Resolution Visual Self-Distillation**<br><sub>Jongmok Kim, Junmo Koo, Haemoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07441) · [PDF](https://arxiv.org/pdf/2612.07441) |
| 2026-12-04 | **CycleDrift: One-Step Unpaired Image Translation with Drifting Models**<br><sub>Diego Hernández Antón, Serkan Sulun, Yuanzhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07383) · [PDF](https://arxiv.org/pdf/2612.07383) · [Code](https://github.com/Diiego-HA/CycleDrift) |
| 2026-12-04 | **PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion**<br><sub>Tianchen Wang, Xiaoyang Liu, Zheng Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07246) · [PDF](https://arxiv.org/pdf/2612.07246) |
| 2026-12-04 | **Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation**<br><sub>Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07023) · [PDF](https://arxiv.org/pdf/2612.07023) |
| 2026-12-04 | **TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation**<br><sub>Yushuai Song, Weining Wang, Weize Quan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06998) · [PDF](https://arxiv.org/pdf/2612.06998) |
| 2026-12-04 | **Unifying Expert Distillation for Multimodal Understanding and Generation**<br><sub>Quanfeng Lu, Yike Wang, Yuheng Lei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06875) · [PDF](https://arxiv.org/pdf/2612.06875) |
| 2026-12-04 | **The One-Step Symmetry Defect of Stochastic Gradient Descent: Where Noise-Only Diffusion Misleads**<br><sub>Kangqiao Liu</sub> | [arXiv](https://arxiv.org/abs/2612.06810) · [PDF](https://arxiv.org/pdf/2612.06810) · [Code](https://github.com/KangqiaoLiu/aaai27-sgd-symmetry-defect) |
| 2026-12-04 | **SAKI: Semantic-Aware Mask Distillation for Open-Vocabulary Dense Perception**<br><sub>Ruosen Liao, Shuo Jin, Siyue Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06766) · [PDF](https://arxiv.org/pdf/2612.06766) |
| 2026-12-04 | **RealCASSI: Bridging the Simulation-to-Real Gap in Spectral Snapshot Compressive Imaging with Physics-Guided One-Step Diffusion**<br><sub>Yihong Leng, Siming Zheng, Jinwei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06717) · [PDF](https://arxiv.org/pdf/2612.06717) |
| 2026-12-03 | **CanvasDrift: Ultra-High-Resolution Generation with Few-Step Diffusion Models via Cross-Scale Self-Verification**<br><sub>Yuyao Zhang, Junwei Zhou, Yu-Wing Tai</sub> | [arXiv](https://arxiv.org/abs/2612.06508) · [PDF](https://arxiv.org/pdf/2612.06508) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **249 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts**<br><sub>Yuyang Zhang, Yuxin Li</sub> | [arXiv](https://arxiv.org/abs/2612.07748) · [PDF](https://arxiv.org/pdf/2612.07748) · [Code](https://github.com/dwe-lab/DWC) |
| 2026-12-04 | **Embedding Metagenomes via Parameter-Efficient Fine-Tuning**<br><sub>Theo Karaboghossian, Yann Chevaleyre, Kaiyuan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07352) · [PDF](https://arxiv.org/pdf/2612.07352) |
| 2026-12-04 | **Tracing What LoRA Learns in Continual Biomedical Vision-Language Adaptation**<br><sub>Zhengshan Wang, Yingxu Wang, Yang Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07248) · [PDF](https://arxiv.org/pdf/2612.07248) |
| 2026-12-04 | **Beyond Text Anchors: Learning Discriminative Visual Details for Domain-Generalized Class-Incremental Learning**<br><sub>Ruihua Ding, Yulin He, Wei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06778) · [PDF](https://arxiv.org/pdf/2612.06778) |
| 2026-12-03 | **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**<br><sub>Jerry Xiong, Ying Shen, Ismini Lourentzou</sub> | [arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) |
| 2026-12-03 | **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**<br><sub>Jiahang Bai, Leyang Wang, Zixuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) |
| 2026-12-03 | **SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models**<br><sub>Shuquan Man, Kai Tong, Xiang Tan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05200) · [PDF](https://arxiv.org/pdf/2612.05200) · [Code](https://github.com/ManFenn/SLED-LoRA) |
| 2026-12-03 | **Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion**<br><sub>Zaiyi Zheng, Binchi Zhang, Liang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05001) · [PDF](https://arxiv.org/pdf/2612.05001) · [Code](https://github.com/zhengzaiyi/GRA) |
| 2026-12-02 | **Not Intruders, but Over-Amplified Directions: Rethinking Forgetting in LoRA and Full Fine-Tuning**<br><sub>Rongguang Liang, Renchi Yang</sub> | [arXiv](https://arxiv.org/abs/2612.03595) · [PDF](https://arxiv.org/pdf/2612.03595) |
| 2026-12-02 | **Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?**<br><sub>Ashwini Mandal, Kashish Bataju, Projan Shakya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03585) · [PDF](https://arxiv.org/pdf/2612.03585) |
| 2026-12-02 | **Axolotl: Generation of Area Forecast Discussions From AI Weather Models**<br><sub>Aristeidis Panos, John Bronskill, Rupert Menneer et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03043) · [PDF](https://arxiv.org/pdf/2612.03043) |
| 2026-12-02 | **What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers**<br><sub>Zhiyong Jin</sub> | [arXiv](https://arxiv.org/abs/2612.02912) · [PDF](https://arxiv.org/pdf/2612.02912) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **395 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |
| 2026-12-04 | **PACE: Predicting Action-Critical Evidence for KV Cache Compression in GUI Agents**<br><sub>Haoxiang Lei, Weikai Xu, Yuhang Zhan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07418) · [PDF](https://arxiv.org/pdf/2612.07418) |
| 2026-12-04 | **RIHA: An RRAM-in-HBM Architecture for Capacity and Bandwidth Scaling in Long-Context LLM Inference**<br><sub>Haoran Wang, Jie Ren, Nazek El-Atab</sub> | [arXiv](https://arxiv.org/abs/2612.07388) · [PDF](https://arxiv.org/pdf/2612.07388) |
| 2026-12-04 | **SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction**<br><sub>Zheng Fang, Hongyang He, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07278) · [PDF](https://arxiv.org/pdf/2612.07278) |
| 2026-12-03 | **XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving**<br><sub>Donghua Jiang, Yuqing Yang, Yangjia Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921) |
| 2026-12-03 | **E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries**<br><sub>Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05645) · [PDF](https://arxiv.org/pdf/2612.05645) |
| 2026-12-03 | **Layer-first Prefix KV Cache Loading for Low-latency Inference on Huawei CloudMatrix**<br><sub>Ruozhuo Gan, Yuedong Xu</sub> | [arXiv](https://arxiv.org/abs/2612.05370) · [PDF](https://arxiv.org/pdf/2612.05370) |
| 2026-12-03 | **CoTAC: Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding**<br><sub>Yinghao Zeng, Qianyu Wang, Yuanchao Bai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05248) · [PDF](https://arxiv.org/pdf/2612.05248) |
| 2026-12-03 | **Semantic Token Ordering for Faithful Video Diffusion Acceleration**<br><sub>Qinfeng Xiao, Chenhan Jiang, Hui Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05158) · [PDF](https://arxiv.org/pdf/2612.05158) |
| 2026-12-03 | **CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion**<br><sub>Houze Zhu, Yuan Zhang, Tao Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05037) · [PDF](https://arxiv.org/pdf/2612.05037) |
| 2026-12-03 | **What to Cache for Consistent Autoregressive Video Generation**<br><sub>Yishan Huang, Xiaoxi Liang, Haonan An et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04959) · [PDF](https://arxiv.org/pdf/2612.04959) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **225 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-03 | **Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models**<br><sub>Jipeng Li, Yanning Shen</sub> | [arXiv](https://arxiv.org/abs/2612.06600) · [PDF](https://arxiv.org/pdf/2612.06600) |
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

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **419 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **CENT$: Cost-Efficient Token Serving at Scale**<br><sub>Hakbeom Jang, Inho Song, Younghun Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07902) · [PDF](https://arxiv.org/pdf/2612.07902) |
| 2026-12-04 | **Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving**<br><sub>Runguo Li, Dezhen Lu, Lingxiang Gao</sub> | [arXiv](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603) |
| 2026-12-04 | **DepthPivot: Moving the Prefill-Decode Boundary in LLM Serving**<br><sub>Hao Zhou, Long Zhou, Mëmëdhe Ibrahimi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07221) · [PDF](https://arxiv.org/pdf/2612.07221) |
| 2026-12-03 | **DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models**<br><sub>Lin Sha, Qinghai Miao, Min Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06007) · [PDF](https://arxiv.org/pdf/2612.06007) |
| 2026-12-03 | **XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving**<br><sub>Donghua Jiang, Yuqing Yang, Yangjia Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921) |
| 2026-12-03 | **RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement**<br><sub>Tianyuan Wu, Wei Gao, Ruibo Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05815) · [PDF](https://arxiv.org/pdf/2612.05815) |
| 2026-12-03 | **SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization**<br><sub>Jianxing Xu, Yuanbo Wen, Yihan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05716) · [PDF](https://arxiv.org/pdf/2612.05716) |
| 2026-12-03 | **LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs**<br><sub>Zhe Dong, Guanyu Cai, Jiliang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.05572) · [PDF](https://arxiv.org/pdf/2612.05572) |
| 2026-12-03 | **Layer-first Prefix KV Cache Loading for Low-latency Inference on Huawei CloudMatrix**<br><sub>Ruozhuo Gan, Yuedong Xu</sub> | [arXiv](https://arxiv.org/abs/2612.05370) · [PDF](https://arxiv.org/pdf/2612.05370) |
| 2026-12-03 | **PTMO: Enable Neural Network for Elastic Matryoshka Inference at Low-Cost**<br><sub>Tianyi Chen, Christina Huang, Jiachen Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05351) · [PDF](https://arxiv.org/pdf/2612.05351) |
| 2026-12-03 | **CurveK: Throughput-Curve Estimation for Batched Speculative Decoding**<br><sub>Guanghui Wang, Ting Ma, Zhiyong Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05252) · [PDF](https://arxiv.org/pdf/2612.05252) · [Code](https://github.com/Alibaba-VELLDEPTH/CurveK) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **199 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **Rider: Effective Acceleration of Rollback-Capable Diffusion Language Models**<br><sub>Xuning He, Qingyuan Shi, Binghuan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07680) · [PDF](https://arxiv.org/pdf/2612.07680) |
| 2026-12-04 | **REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing**<br><sub>Jingxuan He, Siyu Xu, Yunke Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07412) · [PDF](https://arxiv.org/pdf/2612.07412) |
| 2026-12-04 | **SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction**<br><sub>Zheng Fang, Hongyang He, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07278) · [PDF](https://arxiv.org/pdf/2612.07278) |
| 2026-12-03 | **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration**<br><sub>Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06318) · [PDF](https://arxiv.org/pdf/2612.06318) |
| 2026-12-03 | **Semantic Token Ordering for Faithful Video Diffusion Acceleration**<br><sub>Qinfeng Xiao, Chenhan Jiang, Hui Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05158) · [PDF](https://arxiv.org/pdf/2612.05158) |
| 2026-12-03 | **CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion**<br><sub>Houze Zhu, Yuan Zhang, Tao Huang</sub> | [arXiv](https://arxiv.org/abs/2612.05037) · [PDF](https://arxiv.org/pdf/2612.05037) |
| 2026-12-03 | **PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision**<br><sub>Taiga Ohbe, Taku Senoo, Atsushi Konno</sub> | [arXiv](https://arxiv.org/abs/2612.05027) · [PDF](https://arxiv.org/pdf/2612.05027) |
| 2026-12-03 | **DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR**<br><sub>Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) |
| 2026-12-03 | **Nostos: Towards Place Permanence in Interactive World Generation**<br><sub>Guoxi Huang</sub> | [arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) |
| 2026-12-02 | **SparkStreamer: A unified acceleration framework for streaming audio-visual generation**<br><sub>Yuxi Liu, Zhengyang Huang, Haiming Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04263) · [PDF](https://arxiv.org/pdf/2612.04263) · [Code](https://github.com/AlibabaResearch/SparkDiffusion) |
| 2026-12-02 | **DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory**<br><sub>Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) |
| 2026-12-02 | **AutoCache: Agent-Designed Caching for Image and Video Generation**<br><sub>Canyu Shen, Yang Chen, Gezhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **360 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-04 | **SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction**<br><sub>Zheng Fang, Hongyang He, Daizong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07278) · [PDF](https://arxiv.org/pdf/2612.07278) |
| 2026-12-04 | **PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion**<br><sub>Tianchen Wang, Xiaoyang Liu, Zheng Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.07246) · [PDF](https://arxiv.org/pdf/2612.07246) |
| 2026-12-04 | **TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation**<br><sub>Yushuai Song, Weining Wang, Weize Quan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06998) · [PDF](https://arxiv.org/pdf/2612.06998) |
| 2026-12-04 | **Unifying Expert Distillation for Multimodal Understanding and Generation**<br><sub>Quanfeng Lu, Yike Wang, Yuheng Lei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06875) · [PDF](https://arxiv.org/pdf/2612.06875) |
| 2026-12-04 | **PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association**<br><sub>Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06674) · [PDF](https://arxiv.org/pdf/2612.06674) |
| 2026-12-03 | **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**<br><sub>Jerry Xiong, Ying Shen, Ismini Lourentzou</sub> | [arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) |
| 2026-12-03 | **Sphere Encoders for One-Step Text-to-Image Generation**<br><sub>Ruchit Rawal, Menglin Jia, Kaiyu Yue et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06311) · [PDF](https://arxiv.org/pdf/2612.06311) |
| 2026-12-03 | **Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing**<br><sub>Hao Phung, Matan Levy, Kfir Aberman et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) |
| 2026-12-03 | **DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator**<br><sub>Jinbin Bai, Yuanzhi Zhu, Zheng Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.06298) · [PDF](https://arxiv.org/pdf/2612.06298) · [Code](https://github.com/viiika/DDMD-V) |
| 2026-12-03 | **Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training**<br><sub>Qinhong Yang, Yanchen Dong, Xiuyu Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05807) · [PDF](https://arxiv.org/pdf/2612.05807) · [Code](https://github.com/LensFamily/Lens-MoRE) |
| 2026-12-03 | **One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit**<br><sub>Haoxuan Jia, Yang Liu, Yingguang Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05638) · [PDF](https://arxiv.org/pdf/2612.05638) |
| 2026-12-03 | **AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression**<br><sub>Yuchao Gu, Guian Fang, Yiren Song et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05524) · [PDF](https://arxiv.org/pdf/2612.05524) |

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
