# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-30 15:57 CST** · **3175 unique papers** · Newest submission: **2026-12-29**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 478 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 458 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 920 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 324 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 556 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 317 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 597 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 254 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 481 |

## Newly indexed · 2026-12-30

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding**<br><sub>Jikai Wang, Mingliang Zhang, Haolin Chu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47059) · [PDF](https://arxiv.org/pdf/2612.47059) |
| 2026-12-29 | **Towards Efficient Consistency Models via Variance-Reduced Distillation**<br><sub>Useok Choi, Seungjoon Lee, MyeongAh Cho</sub> | [arXiv](https://arxiv.org/abs/2612.47028) · [PDF](https://arxiv.org/pdf/2612.47028) · [Code](https://github.com/useok-choi/variance-reduced-cl) |
| 2026-12-29 | **Diffusion Caching with Direct Displacement Calibration**<br><sub>Mingyu Liang, Dingkun Xu</sub> | [arXiv](https://arxiv.org/abs/2612.46935) · [PDF](https://arxiv.org/pdf/2612.46935) |
| 2026-12-29 | **Understanding and Predicting Majority Voting Scaling Dynamics: A Probabilistic Perspective**<br><sub>Yexiang Liu, Jie Cao, Zekun Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46804) · [PDF](https://arxiv.org/pdf/2612.46804) |
| 2026-12-29 | **Read Once, Loop Many: Fast Long-Context Decoding for Looped Language Models**<br><sub>Zhixu Du, Yuhan Cheng, Hancheng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46794) · [PDF](https://arxiv.org/pdf/2612.46794) |
| 2026-12-29 | **One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization**<br><sub>Adel Zakirov</sub> | [arXiv](https://arxiv.org/abs/2612.46793) · [PDF](https://arxiv.org/pdf/2612.46793) · [Code](https://github.com/AdelZakirov/ColorMF) |
| 2026-12-29 | **AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs**<br><sub>Jiujiu Chen, Yazheng Liu, Sihong Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46789) · [PDF](https://arxiv.org/pdf/2612.46789) |
| 2026-12-29 | **Non-Orthogonal Binary Hypercube Quantization for Discrete Visual Tokenization**<br><sub>Wenxin Li, Anzhe Jiang, Qi Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46560) · [PDF](https://arxiv.org/pdf/2612.46560) |
| 2026-12-29 | **SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs**<br><sub>Wei Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46551) · [PDF](https://arxiv.org/pdf/2612.46551) |
| 2026-12-29 | **Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395**<br><sub>Di Hu, Yige Xue, Xinwei Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46549) · [PDF](https://arxiv.org/pdf/2612.46549) |
| 2026-12-29 | **When Mismatches Overlap: Concurrent Verification for Speculative Decoding**<br><sub>Zhenzhen Shen, Xiang Li, Lili Niu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46503) · [PDF](https://arxiv.org/pdf/2612.46503) |
| 2026-12-29 | **CASS: Critical-Path-Aware Scheduling for Self-Speculative Decoding in Looped Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46493) · [PDF](https://arxiv.org/pdf/2612.46493) |
| 2026-12-29 | **BlockFit: Fitting Block Summaries for Sparse Video Attention**<br><sub>Runzhou Jiang, Sheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46412) · [PDF](https://arxiv.org/pdf/2612.46412) |
| 2026-12-29 | **Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46404) · [PDF](https://arxiv.org/pdf/2612.46404) |
| 2026-12-29 | **DiTQ: Timestep-Aware Rotation-Efficient Diffusion Transformers Quantization**<br><sub>Guanru Wang, Yuan Gao, Weizhong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46383) · [PDF](https://arxiv.org/pdf/2612.46383) |
| 2026-12-29 | **NAJD: A Parameter-Efficient End-to-End Speech-to-Speech Assistant for Gulf Arabic with a Focus on Najdi**<br><sub>Jumana Alsubhi, Ahmed Alhusayni, Abdulrahman Gharawi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46332) · [PDF](https://arxiv.org/pdf/2612.46332) |
| 2026-12-29 | **Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation**<br><sub>Lihao Zhuang, Wei Chen, Delu Zeng</sub> | [arXiv](https://arxiv.org/abs/2612.46268) · [PDF](https://arxiv.org/pdf/2612.46268) |
| 2026-12-29 | **Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving**<br><sub>Seungjae Lim, Sukmin Cho, Sumin Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46239) · [PDF](https://arxiv.org/pdf/2612.46239) |
| 2026-12-29 | **DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference**<br><sub>Morunliu Yang, Xiaoyang Weng, Yanyan Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46222) · [PDF](https://arxiv.org/pdf/2612.46222) |
| 2026-12-29 | **Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion**<br><sub>Yihan Guo, Xin Liu, Yanqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46189) · [PDF](https://arxiv.org/pdf/2612.46189) · [Code](https://github.com/amap-cvlab/RiffAttention) |

[View all 39 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **478 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Non-Orthogonal Binary Hypercube Quantization for Discrete Visual Tokenization**<br><sub>Wenxin Li, Anzhe Jiang, Qi Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46560) · [PDF](https://arxiv.org/pdf/2612.46560) |
| 2026-12-29 | **SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs**<br><sub>Wei Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46551) · [PDF](https://arxiv.org/pdf/2612.46551) |
| 2026-12-29 | **Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395**<br><sub>Di Hu, Yige Xue, Xinwei Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46549) · [PDF](https://arxiv.org/pdf/2612.46549) |
| 2026-12-29 | **BlockFit: Fitting Block Summaries for Sparse Video Attention**<br><sub>Runzhou Jiang, Sheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46412) · [PDF](https://arxiv.org/pdf/2612.46412) |
| 2026-12-29 | **DiTQ: Timestep-Aware Rotation-Efficient Diffusion Transformers Quantization**<br><sub>Guanru Wang, Yuan Gao, Weizhong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46383) · [PDF](https://arxiv.org/pdf/2612.46383) |
| 2026-12-29 | **TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training**<br><sub>Yuxiang Chen, Pengle Zhang, Weiyu Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45839) · [PDF](https://arxiv.org/pdf/2612.45839) |
| 2026-12-28 | **CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference**<br><sub>Cunyang Wei, Prajwal Singhania, Abhinav Bhatele et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45583) · [PDF](https://arxiv.org/pdf/2612.45583) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **YiMu: Direct Your Avatar in Real Time with Versatile Control**<br><sub>Yanghao Wang, Hongrui Wang, Dong Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45409) · [PDF](https://arxiv.org/pdf/2612.45409) |
| 2026-12-28 | **Model-Specific Selection of Key and Value Codebooks for 2-Bit KV-Cache Quantization**<br><sub>Meng Xie</sub> | [arXiv](https://arxiv.org/abs/2612.45999) · [PDF](https://arxiv.org/pdf/2612.45999) |
| 2026-12-28 | **Extracting a Bit More from Microscaling Formats**<br><sub>Ian Colbert, Ryan Swann, Vage Egiazarian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45276) · [PDF](https://arxiv.org/pdf/2612.45276) |
| 2026-12-28 | **QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution**<br><sub>Haiyang Xiao, Weiqing Li, Guohua Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44586) · [PDF](https://arxiv.org/pdf/2612.44586) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **458 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs**<br><sub>Wei Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46551) · [PDF](https://arxiv.org/pdf/2612.46551) |
| 2026-12-29 | **Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46404) · [PDF](https://arxiv.org/pdf/2612.46404) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents**<br><sub>Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45239) · [PDF](https://arxiv.org/pdf/2612.45239) · [Code](https://github.com/boss-server-ops/OmniRUA) |
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training**<br><sub>Yan Bai, Lingrui Mei, Simiao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.44577) · [PDF](https://arxiv.org/pdf/2612.44577) |
| 2026-12-27 | **You Cannot Distill What You Cannot See: Fast Pre-LLM Visual Token Routing for Multimodal LLMs**<br><sub>Xinqing Li, Shuhao Kang, Tianzhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43259) · [PDF](https://arxiv.org/pdf/2612.43259) |
| 2026-12-26 | **Associative Memory Mergers for Flexible Visual Token Compression**<br><sub>Ye Liu, Sihan Yang, Ruizhe Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42848) · [PDF](https://arxiv.org/pdf/2612.42848) |
| 2026-12-26 | **S-GAP: Saliency-Stratified Group Alignment via Permutations for Efficient LLM Prefill with N:M Activation Sparsity**<br><sub>Maosen Zhao, Peng Ye, Yaoxin Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42805) · [PDF](https://arxiv.org/pdf/2612.42805) |
| 2026-12-26 | **HyperPrune: Hyperbolic Visual Token Pruning for Efficient Multimodal LLMs**<br><sub>Arnau Barrera-Roy, Àlex Pujol Vidal, Michał Choiński et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42791) · [PDF](https://arxiv.org/pdf/2612.42791) |
| 2026-12-25 | **Don&#x27;t Lose the Reference: Preserving Visual Grounding under Token Compression**<br><sub>Erqi Fang, Xiaoyu Zhang, Hongming Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41930) · [PDF](https://arxiv.org/pdf/2612.41930) |
| 2026-12-25 | **The Speed--Accuracy--Diversity Trilemma in Diffusion Language Models**<br><sub>Rongyao Cai, Tian Zhou, Linxiao Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41707) · [PDF](https://arxiv.org/pdf/2612.41707) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **920 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Towards Efficient Consistency Models via Variance-Reduced Distillation**<br><sub>Useok Choi, Seungjoon Lee, MyeongAh Cho</sub> | [arXiv](https://arxiv.org/abs/2612.47028) · [PDF](https://arxiv.org/pdf/2612.47028) · [Code](https://github.com/useok-choi/variance-reduced-cl) |
| 2026-12-29 | **One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization**<br><sub>Adel Zakirov</sub> | [arXiv](https://arxiv.org/abs/2612.46793) · [PDF](https://arxiv.org/pdf/2612.46793) · [Code](https://github.com/AdelZakirov/ColorMF) |
| 2026-12-29 | **Lightning Vision: A Roadmap to the Accuracy-Efficiency Frontier of Reasoning Vision-Language Models through On-Policy Distillation**<br><sub>Yecheng Wu, Song Han, Han Cai</sub> | [arXiv](https://arxiv.org/abs/2612.46155) · [PDF](https://arxiv.org/pdf/2612.46155) · [Code](https://github.com/jet-ai-projects/Lightning-Vision) |
| 2026-12-29 | **Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation**<br><sub>Geonsu Lee, Hyuk-Gi Lee, Junseo Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46015) · [PDF](https://arxiv.org/pdf/2612.46015) |
| 2026-12-28 | **OrderAlign: What Does Reasoning Distillation Actually Transfer in No-Reference Image Quality Assessment?**<br><sub>Yu Zhang, Fangchuan Wang, Hongtian Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.45554) · [PDF](https://arxiv.org/pdf/2612.45554) |
| 2026-12-28 | **YiMu: Direct Your Avatar in Real Time with Versatile Control**<br><sub>Yanghao Wang, Hongrui Wang, Dong Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45409) · [PDF](https://arxiv.org/pdf/2612.45409) |
| 2026-12-28 | **GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction**<br><sub>Dianyi Wang, Leheyi De, Shu Yao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45408) · [PDF](https://arxiv.org/pdf/2612.45408) |
| 2026-12-28 | **Learn from Your Better Self: On-Policy Recovery for Sparse Language Models**<br><sub>Zhiyi Hong, Yi Yang, Quantong Qiu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45180) · [PDF](https://arxiv.org/pdf/2612.45180) · [Code](https://github.com/ACEEE-1222/sparseOPD) |
| 2026-12-28 | **GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents**<br><sub>Jianlei Chang, Weiyu Guo, Xiangyu Xu</sub> | [arXiv](https://arxiv.org/abs/2612.44628) · [PDF](https://arxiv.org/pdf/2612.44628) |
| 2026-12-28 | **InvFace: Privacy-Preserving Face Recognition using Identity-Distilling Inversion**<br><sub>Yichun Zhou, Yuxi Mi, Jianqing Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44538) · [PDF](https://arxiv.org/pdf/2612.44538) |
| 2026-12-28 | **Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It**<br><sub>Xin Ren, Jun Huang, Yanlang Zheng</sub> | [arXiv](https://arxiv.org/abs/2612.44510) · [PDF](https://arxiv.org/pdf/2612.44510) |
| 2026-12-28 | **d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation**<br><sub>Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44293) · [PDF](https://arxiv.org/pdf/2612.44293) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **324 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Towards Efficient Consistency Models via Variance-Reduced Distillation**<br><sub>Useok Choi, Seungjoon Lee, MyeongAh Cho</sub> | [arXiv](https://arxiv.org/abs/2612.47028) · [PDF](https://arxiv.org/pdf/2612.47028) · [Code](https://github.com/useok-choi/variance-reduced-cl) |
| 2026-12-29 | **NAJD: A Parameter-Efficient End-to-End Speech-to-Speech Assistant for Gulf Arabic with a Focus on Najdi**<br><sub>Jumana Alsubhi, Ahmed Alhusayni, Abdulrahman Gharawi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46332) · [PDF](https://arxiv.org/pdf/2612.46332) |
| 2026-12-28 | **LexA: Scaling Language Model Adaptation Beyond GPU Memory**<br><sub>Woomin Song, JB Kim, Daewon Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45385) · [PDF](https://arxiv.org/pdf/2612.45385) · [Code](https://github.com/woominsong/LexA) |
| 2026-12-28 | **STaR-VL: Capability-Aligned Reinforcement Learning for Visual-Temporal Memory**<br><sub>Chih-Ting Liao, Zhikai Pan, Qinglong Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44164) · [PDF](https://arxiv.org/pdf/2612.44164) |
| 2026-12-26 | **CANest: Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference**<br><sub>Yanqi Zhang, Xindian Ma, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42694) · [PDF](https://arxiv.org/pdf/2612.42694) |
| 2026-12-25 | **GeoExperts: Scaling Global Geocoding with Region-Aware LoRA Experts**<br><sub>Modi Jin, Chenyu Ge, Boyuan Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41775) · [PDF](https://arxiv.org/pdf/2612.41775) |
| 2026-12-25 | **Just Look at the Weights: Auditing LoRA Adapters Without Running the Model**<br><sub>Yosef Sokol</sub> | [arXiv](https://arxiv.org/abs/2612.41691) · [PDF](https://arxiv.org/pdf/2612.41691) |
| 2026-12-24 | **Visual Grounding and Explainability for Prompt-Driven Radiology Report Generation**<br><sub>Nafisa Islam Rifa</sub> | [arXiv](https://arxiv.org/abs/2612.41567) · [PDF](https://arxiv.org/pdf/2612.41567) |
| 2026-12-24 | **DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos**<br><sub>Shengrong Gu, Peiyan Guan, Yequan Bie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41409) · [PDF](https://arxiv.org/pdf/2612.41409) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs**<br><sub>Zihao He, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.40750) · [PDF](https://arxiv.org/pdf/2612.40750) · [Code](https://github.com/RedRoman/unilatent) |
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **556 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **BlockFit: Fitting Block Summaries for Sparse Video Attention**<br><sub>Runzhou Jiang, Sheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46412) · [PDF](https://arxiv.org/pdf/2612.46412) |
| 2026-12-29 | **Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion**<br><sub>Yihan Guo, Xin Liu, Yanqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46189) · [PDF](https://arxiv.org/pdf/2612.46189) · [Code](https://github.com/amap-cvlab/RiffAttention) |
| 2026-12-29 | **MemGist: Towards Autonomous Hybrid Memory for Large Language Models**<br><sub>Kaining Liu, Wuqiang Zheng, Xiang Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45943) · [PDF](https://arxiv.org/pdf/2612.45943) |
| 2026-12-28 | **CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference**<br><sub>Cunyang Wei, Prajwal Singhania, Abhinav Bhatele et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45583) · [PDF](https://arxiv.org/pdf/2612.45583) |
| 2026-12-28 | **BRACE-KV: Risk-Controlled Budget Selection for KV-Cache Compression**<br><sub>Hyunjin Yi, Oteo Mamo, Olga Kogiou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45573) · [PDF](https://arxiv.org/pdf/2612.45573) |
| 2026-12-28 | **Model-Specific Selection of Key and Value Codebooks for 2-Bit KV-Cache Quantization**<br><sub>Meng Xie</sub> | [arXiv](https://arxiv.org/abs/2612.45999) · [PDF](https://arxiv.org/pdf/2612.45999) |
| 2026-12-28 | **Learn from Your Better Self: On-Policy Recovery for Sparse Language Models**<br><sub>Zhiyi Hong, Yi Yang, Quantong Qiu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45180) · [PDF](https://arxiv.org/pdf/2612.45180) · [Code](https://github.com/ACEEE-1222/sparseOPD) |
| 2026-12-28 | **Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving**<br><sub>Reza Sajjadinasab, Xiteng Yao, Martin Herbordt</sub> | [arXiv](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137) |
| 2026-12-28 | **Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents**<br><sub>Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal</sub> | [arXiv](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916) |
| 2026-12-28 | **Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention**<br><sub>Rohun Agrawal, Hongfei Zhang, Venkata Anoop Suhas Kumar Morisetty et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44477) · [PDF](https://arxiv.org/pdf/2612.44477) |
| 2026-12-28 | **mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx**<br><sub>Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44181) · [PDF](https://arxiv.org/pdf/2612.44181) |
| 2026-12-27 | **YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention**<br><sub>YuLan Hybrid Team</sub> | [arXiv](https://arxiv.org/abs/2612.43935) · [PDF](https://arxiv.org/pdf/2612.43935) · [Code](https://github.com/RUCAIBox/YuLan-Hybrid) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **317 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding**<br><sub>Jikai Wang, Mingliang Zhang, Haolin Chu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.47059) · [PDF](https://arxiv.org/pdf/2612.47059) |
| 2026-12-29 | **Understanding and Predicting Majority Voting Scaling Dynamics: A Probabilistic Perspective**<br><sub>Yexiang Liu, Jie Cao, Zekun Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46804) · [PDF](https://arxiv.org/pdf/2612.46804) |
| 2026-12-29 | **AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs**<br><sub>Jiujiu Chen, Yazheng Liu, Sihong Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46789) · [PDF](https://arxiv.org/pdf/2612.46789) |
| 2026-12-29 | **When Mismatches Overlap: Concurrent Verification for Speculative Decoding**<br><sub>Zhenzhen Shen, Xiang Li, Lili Niu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46503) · [PDF](https://arxiv.org/pdf/2612.46503) |
| 2026-12-29 | **CASS: Critical-Path-Aware Scheduling for Self-Speculative Decoding in Looped Language Models**<br><sub>Xinpei Gao</sub> | [arXiv](https://arxiv.org/abs/2612.46493) · [PDF](https://arxiv.org/pdf/2612.46493) |
| 2026-12-29 | **Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation**<br><sub>Lihao Zhuang, Wei Chen, Delu Zeng</sub> | [arXiv](https://arxiv.org/abs/2612.46268) · [PDF](https://arxiv.org/pdf/2612.46268) |
| 2026-12-29 | **LAM++: Enhanced LocateAnything via High-Resolution Post-Training and Geometry-Aware Speculative Decoding**<br><sub>Xinyu Wei, Shihao Wang, Zhiyuan Qi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46036) · [PDF](https://arxiv.org/pdf/2612.46036) · [Code](https://github.com/PolyU-VCLab/LAMpp) |
| 2026-12-28 | **SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search**<br><sub>Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez</sub> | [arXiv](https://arxiv.org/abs/2612.44936) · [PDF](https://arxiv.org/pdf/2612.44936) |
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex**<br><sub>Haoxing Chen, Kun Chen, Xueyi Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44721) · [PDF](https://arxiv.org/pdf/2612.44721) |
| 2026-12-28 | **Gumbo: Gumbel Optimized High-Temperature Speculative Sampling**<br><sub>Jonah Wonkyu Yi, Daniel Y. Fu, Yu-Xiang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.44440) · [PDF](https://arxiv.org/pdf/2612.44440) |
| 2026-12-28 | **d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation**<br><sub>Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44293) · [PDF](https://arxiv.org/pdf/2612.44293) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **597 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Read Once, Loop Many: Fast Long-Context Decoding for Looped Language Models**<br><sub>Zhixu Du, Yuhan Cheng, Hancheng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46794) · [PDF](https://arxiv.org/pdf/2612.46794) |
| 2026-12-29 | **Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation**<br><sub>Lihao Zhuang, Wei Chen, Delu Zeng</sub> | [arXiv](https://arxiv.org/abs/2612.46268) · [PDF](https://arxiv.org/pdf/2612.46268) |
| 2026-12-29 | **Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving**<br><sub>Seungjae Lim, Sukmin Cho, Sumin Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46239) · [PDF](https://arxiv.org/pdf/2612.46239) |
| 2026-12-28 | **Aevum: Accurate and Scalable Verification of LLM Inference via Deterministic Replay**<br><sub>You-Liang Huang, Yi Pan, Cheng Tan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45611) · [PDF](https://arxiv.org/pdf/2612.45611) |
| 2026-12-28 | **Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources**<br><sub>Helya Hosseini, Sanjali Yadav, Bahar Asgari</sub> | [arXiv](https://arxiv.org/abs/2612.45601) · [PDF](https://arxiv.org/pdf/2612.45601) |
| 2026-12-28 | **CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference**<br><sub>Cunyang Wei, Prajwal Singhania, Abhinav Bhatele et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45583) · [PDF](https://arxiv.org/pdf/2612.45583) |
| 2026-12-28 | **FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines**<br><sub>Yifei Wu, Luping Wang, Jiyu Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45300) · [PDF](https://arxiv.org/pdf/2612.45300) |
| 2026-12-28 | **Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving**<br><sub>Reza Sajjadinasab, Xiteng Yao, Martin Herbordt</sub> | [arXiv](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137) |
| 2026-12-28 | **Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents**<br><sub>Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal</sub> | [arXiv](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916) |
| 2026-12-28 | **Efficient Serving of LLM Agents on MoE Models**<br><sub>Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44757) · [PDF](https://arxiv.org/pdf/2612.44757) |
| 2026-12-28 | **mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx**<br><sub>Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44181) · [PDF](https://arxiv.org/pdf/2612.44181) |
| 2026-12-27 | **Shallow-Recompute, Deep-Offload: The Telescoping Value Law and Contiguous Split Architecture for Multi-Tier LLM Prefix Caching**<br><sub>Yuyang Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.43473) · [PDF](https://arxiv.org/pdf/2612.43473) · [Code](https://github.com/OdeenChang/multitier-prefix-cache) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **254 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **Diffusion Caching with Direct Displacement Calibration**<br><sub>Mingyu Liang, Dingkun Xu</sub> | [arXiv](https://arxiv.org/abs/2612.46935) · [PDF](https://arxiv.org/pdf/2612.46935) |
| 2026-12-29 | **DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference**<br><sub>Morunliu Yang, Xiaoyang Weng, Yanyan Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46222) · [PDF](https://arxiv.org/pdf/2612.46222) |
| 2026-12-29 | **Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion**<br><sub>Yihan Guo, Xin Liu, Yanqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46189) · [PDF](https://arxiv.org/pdf/2612.46189) · [Code](https://github.com/amap-cvlab/RiffAttention) |
| 2026-12-29 | **Extra Dimensions, Simpler Flows: Accelerating Flow Matching Training with Pretrained Visual Representations**<br><sub>Zhenyu Gu, Yubin Guo, Jiacheng Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46178) · [PDF](https://arxiv.org/pdf/2612.46178) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines**<br><sub>Yifei Wu, Luping Wang, Jiyu Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45300) · [PDF](https://arxiv.org/pdf/2612.45300) |
| 2026-12-28 | **Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation**<br><sub>Hong Cuong Nguyen</sub> | [arXiv](https://arxiv.org/abs/2612.44461) · [PDF](https://arxiv.org/pdf/2612.44461) |
| 2026-12-28 | **When Local Matches Conflict: Rethinking Feature Reuse in Diffusion Style Transfer**<br><sub>Zihan Li, Jiahao Kong, Zhihan Ren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44455) · [PDF](https://arxiv.org/pdf/2612.44455) · [Code](https://github.com/zli147783/C-2Style) |
| 2026-12-27 | **CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation**<br><sub>Fengyuan Sun, Hui Chen, Ao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43732) · [PDF](https://arxiv.org/pdf/2612.43732) |
| 2026-12-27 | **ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation**<br><sub>Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43692) · [PDF](https://arxiv.org/pdf/2612.43692) |
| 2026-12-27 | **RFlash: Fast and Effective Visual Rewards via Parallel Question Answering**<br><sub>Fukang Li, Kaibo Wang, Yihong Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43191) · [PDF](https://arxiv.org/pdf/2612.43191) |
| 2026-12-25 | **SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion**<br><sub>Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41851) · [PDF](https://arxiv.org/pdf/2612.41851) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **481 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-29 | **One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization**<br><sub>Adel Zakirov</sub> | [arXiv](https://arxiv.org/abs/2612.46793) · [PDF](https://arxiv.org/pdf/2612.46793) · [Code](https://github.com/AdelZakirov/ColorMF) |
| 2026-12-29 | **Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395**<br><sub>Di Hu, Yige Xue, Xinwei Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46549) · [PDF](https://arxiv.org/pdf/2612.46549) |
| 2026-12-29 | **BlockFit: Fitting Block Summaries for Sparse Video Attention**<br><sub>Runzhou Jiang, Sheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.46412) · [PDF](https://arxiv.org/pdf/2612.46412) |
| 2026-12-29 | **DiTQ: Timestep-Aware Rotation-Efficient Diffusion Transformers Quantization**<br><sub>Guanru Wang, Yuan Gao, Weizhong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46383) · [PDF](https://arxiv.org/pdf/2612.46383) |
| 2026-12-29 | **DCA$^{2}$: $\underline{D}$irection-$\underline{C}$orrected $\underline{A}$daptive $\underline{Ca}$che Reuse for Efficient Multimodal Diffusion Inference**<br><sub>Morunliu Yang, Xiaoyang Weng, Yanyan Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46222) · [PDF](https://arxiv.org/pdf/2612.46222) |
| 2026-12-29 | **Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion**<br><sub>Yihan Guo, Xin Liu, Yanqing Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46189) · [PDF](https://arxiv.org/pdf/2612.46189) · [Code](https://github.com/amap-cvlab/RiffAttention) |
| 2026-12-29 | **Baram Technical Report: Real-Time Audio-Driven Talking-Avatar Video Generation**<br><sub>Geonsu Lee, Hyuk-Gi Lee, Junseo Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.46015) · [PDF](https://arxiv.org/pdf/2612.46015) |
| 2026-12-28 | **Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation**<br><sub>Haopeng Li, Jingyu Xin, Jincheng Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446) |
| 2026-12-28 | **YiMu: Direct Your Avatar in Real Time with Versatile Control**<br><sub>Yanghao Wang, Hongrui Wang, Dong Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45409) · [PDF](https://arxiv.org/pdf/2612.45409) |
| 2026-12-27 | **Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE**<br><sub>Yanzuo Lu, Ronglai Zuo, Shuiyang Mao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43772) · [PDF](https://arxiv.org/pdf/2612.43772) · [Code](https://github.com/mvp-ai-lab/Relay-Forcing) |
| 2026-12-27 | **ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation**<br><sub>Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43692) · [PDF](https://arxiv.org/pdf/2612.43692) |
| 2026-12-26 | **TLK-Edit: Efficient Ultra-Resolution Video Editing Beyond Training Resolution**<br><sub>Ziyang Mai, Yijun Li, Yifan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43007) · [PDF](https://arxiv.org/pdf/2612.43007) |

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
