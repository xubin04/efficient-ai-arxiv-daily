# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-24 15:28 CST** · **3017 unique papers** · Newest submission: **2026-12-23**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 449 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 437 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 877 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 313 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 514 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 295 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 569 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 239 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 456 |

## Newly indexed · 2026-12-24

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **Characterizing and Optimizing LLM Serving on Chiplet GPUs**<br><sub>Chihan Cui, Yang Zhou, Ming Liu</sub> | [arXiv](https://arxiv.org/abs/2612.39729) · [PDF](https://arxiv.org/pdf/2612.39729) |
| 2026-12-23 | **Learning Efficient Linguistic Protocols for Agent Communication**<br><sub>Zheng Wei Lim, Ivan Titov</sub> | [arXiv](https://arxiv.org/abs/2612.39676) · [PDF](https://arxiv.org/pdf/2612.39676) |
| 2026-12-23 | **SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving**<br><sub>Zhuofan Zhao, Yang Xu, Hongli Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39579) · [PDF](https://arxiv.org/pdf/2612.39579) |
| 2026-12-23 | **ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning**<br><sub>Harish Santhanalakshmi Ganesan</sub> | [arXiv](https://arxiv.org/abs/2612.39531) · [PDF](https://arxiv.org/pdf/2612.39531) |
| 2026-12-23 | **TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving**<br><sub>Jiaxiang Zou, Yonghao Chen, Rui Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491) · [Code](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge) |
| 2026-12-23 | **Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems**<br><sub>Kashyap Manjusha, Murali Emani</sub> | [arXiv](https://arxiv.org/abs/2612.39325) · [PDF](https://arxiv.org/pdf/2612.39325) |
| 2026-12-23 | **MARPLE: Large Language Models Are Scalable Robot Policy Learners**<br><sub>Shijie Lian, Dongnan Gui, Bin Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding**<br><sub>Kai Syun Hou, James Kwok</sub> | [arXiv](https://arxiv.org/abs/2612.39087) · [PDF](https://arxiv.org/pdf/2612.39087) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)**<br><sub>Yael Baron, Eran Shachar, Shai Rozenberg et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38937) · [PDF](https://arxiv.org/pdf/2612.38937) |
| 2026-12-23 | **Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving**<br><sub>Euijun Chung, Jae Hyung Ju, Junhyeok Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38927) · [PDF](https://arxiv.org/pdf/2612.38927) |
| 2026-12-23 | **Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models**<br><sub>Ziyad Fahoum, Ameen Ali, Lior Wolf et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38785) · [PDF](https://arxiv.org/pdf/2612.38785) |
| 2026-12-23 | **Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation**<br><sub>Yilian Liu, Jiaxi Li, Sicong Leng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38783) · [PDF](https://arxiv.org/pdf/2612.38783) · [Code](https://github.com/Winnie-Lian/PREACT) |
| 2026-12-23 | **Event-ReHead: Event-Aware Head Retrieval and Memory-Augmented Streaming Video Understanding**<br><sub>Jinhu Fu, Jiachen Lei, Yan Bai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38729) · [PDF](https://arxiv.org/pdf/2612.38729) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-23 | **TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models**<br><sub>Yi Zhong, Haotong Qin, Xindong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38659) · [PDF](https://arxiv.org/pdf/2612.38659) |
| 2026-12-23 | **Pushing the Capacity-Throughput Frontier of High-bandwidth Flash via Sparse Attention in LLM**<br><sub>Yongjoo Jang, Duhyeon Kim, Jaeha Kung</sub> | [arXiv](https://arxiv.org/abs/2612.38637) · [PDF](https://arxiv.org/pdf/2612.38637) |
| 2026-12-23 | **Multilingual Financial Embeddings via Multi-Stage Ensemble Distillation: A Controlled Study**<br><sub>Farizeh Aldabbas, Tobias Deußer, Hossam Elsafty et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38621) · [PDF](https://arxiv.org/pdf/2612.38621) |
| 2026-12-23 | **LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs**<br><sub>Junyi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.38614) · [PDF](https://arxiv.org/pdf/2612.38614) |

[View all 33 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **449 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving**<br><sub>Jiaxiang Zou, Yonghao Chen, Rui Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491) · [Code](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge) |
| 2026-12-23 | **LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs**<br><sub>Junyi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.38614) · [PDF](https://arxiv.org/pdf/2612.38614) |
| 2026-12-23 | **KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration**<br><sub>Zixing Wang, Zhuo Chen, Di Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596) · [Code](https://github.com/kvmem/kvqsa) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Two-pass Trajectory Calibration for Post-training Quantization**<br><sub>Josep Peiró Ramos, Ola Karlstad, Adrian Duric et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37417) · [PDF](https://arxiv.org/pdf/2612.37417) · [Code](https://github.com/JosepPeiro/2PTC) |
| 2026-12-22 | **DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation**<br><sub>Zikang Zhu, Weikang Meng, Zheng Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.36908) · [PDF](https://arxiv.org/pdf/2612.36908) · [Code](https://github.com/ZikangZhu-02/DepthQuant) |
| 2026-12-22 | **AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation**<br><sub>Sangwoo Kwon, Seojune Lee, Juyoung Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36316) · [PDF](https://arxiv.org/pdf/2612.36316) |
| 2026-12-22 | **G-ECVQ: Generative Entropy-Constrained Vector Quantization for Ultra-Low-Rate Image Compression**<br><sub>Sanxin Jiang, Jiro Katto, Heming Sun</sub> | [arXiv](https://arxiv.org/abs/2612.36247) · [PDF](https://arxiv.org/pdf/2612.36247) |
| 2026-12-22 | **Agentic Optimization for Hardware-Aware Large Language Model Compression**<br><sub>Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36110) · [PDF](https://arxiv.org/pdf/2612.36110) |
| 2026-12-21 | **CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents**<br><sub>Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh</sub> | [arXiv](https://arxiv.org/abs/2612.35695) · [PDF](https://arxiv.org/pdf/2612.35695) |
| 2026-12-21 | **TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models**<br><sub>Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [Code](https://github.com/FelixYuan-YF/TRACER) |
| 2026-12-21 | **Statistical and numerical precision for scaling classical IQP training on GPUs**<br><sub>Oriol Balló-Gimbernat, Marcelo Sánchez, Fernando Vilariño</sub> | [arXiv](https://arxiv.org/abs/2612.35464) · [PDF](https://arxiv.org/pdf/2612.35464) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **437 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models**<br><sub>Ziyad Fahoum, Ameen Ali, Lior Wolf et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38785) · [PDF](https://arxiv.org/pdf/2612.38785) |
| 2026-12-23 | **TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models**<br><sub>Yi Zhong, Haotong Qin, Xindong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38659) · [PDF](https://arxiv.org/pdf/2612.38659) |
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |
| 2026-12-23 | **Pruning Control for AI Swarms**<br><sub>Bogdan I. Gavrea, Spring Berman, Joel Nishimura</sub> | [arXiv](https://arxiv.org/abs/2612.38314) · [PDF](https://arxiv.org/pdf/2612.38314) |
| 2026-12-22 | **Measuring and Improving Sparse Autoencoder Monosemanticity**<br><sub>Yunhang Yao, Shijie Ren, Haoyang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36745) · [PDF](https://arxiv.org/pdf/2612.36745) |
| 2026-12-22 | **OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning**<br><sub>Naiming Liu, Zhiheng Wu, Weixiang Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36580) · [PDF](https://arxiv.org/pdf/2612.36580) |
| 2026-12-22 | **Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting**<br><sub>Donghwan Kim, Taewook Kang, Hyeonbeom Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36153) · [PDF](https://arxiv.org/pdf/2612.36153) |
| 2026-12-21 | **Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU**<br><sub>Stef Cuyckens, Robin Geens, Chao Fang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918) |
| 2026-12-21 | **Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs**<br><sub>Shuai Wang, Shitong Shao, Qi Xuan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34850) · [PDF](https://arxiv.org/pdf/2612.34850) |
| 2026-12-21 | **The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning**<br><sub>Chaehee Song, Seokil Ham, Wonjun Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34553) · [PDF](https://arxiv.org/pdf/2612.34553) · [Code](https://github.com/chssong/relevance-trap) |
| 2026-12-21 | **CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency**<br><sub>Eyad Alshami, Ada Görgün, Robin Hesse et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34516) · [PDF](https://arxiv.org/pdf/2612.34516) |
| 2026-12-21 | **LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference**<br><sub>Elisabeth Fink</sub> | [arXiv](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279) · [Code](https://huggingface.co/spaces/emfink/LinTreeGemma1B) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **877 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation**<br><sub>Yilian Liu, Jiaxi Li, Sicong Leng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38783) · [PDF](https://arxiv.org/pdf/2612.38783) · [Code](https://github.com/Winnie-Lian/PREACT) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-23 | **Multilingual Financial Embeddings via Multi-Stage Ensemble Distillation: A Controlled Study**<br><sub>Farizeh Aldabbas, Tobias Deußer, Hossam Elsafty et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38621) · [PDF](https://arxiv.org/pdf/2612.38621) |
| 2026-12-23 | **KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration**<br><sub>Zixing Wang, Zhuo Chen, Di Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596) · [Code](https://github.com/kvmem/kvqsa) |
| 2026-12-23 | **Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents**<br><sub>Yiyang Zhao, Qingxuan Le, mingxi Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38589) · [PDF](https://arxiv.org/pdf/2612.38589) |
| 2026-12-23 | **CONTRA-KD: Continuous Trajectory Alignment for Knowledge Distillation**<br><sub>Dat Dao, Bach Phan, Linh Ngo Van et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38488) · [PDF](https://arxiv.org/pdf/2612.38488) |
| 2026-12-23 | **Lensless Live: Real-Time Imaging with an Off-the-Shelf Camera**<br><sub>Hodaka Kawachi, Jose Reinaldo Cunha Santos A. V. Silva Neto, Tomoya Nakamura</sub> | [arXiv](https://arxiv.org/abs/2612.38406) · [PDF](https://arxiv.org/pdf/2612.38406) |
| 2026-12-23 | **S3D-CLIP: Syntactically-Steered Subspace Distillation for Compositional Vision-Language Models**<br><sub>Siqi Luo, Yuanjun Zhou, Zhenglin Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38390) · [PDF](https://arxiv.org/pdf/2612.38390) |
| 2026-12-23 | **Learning Paired Image-Text Modes for Multimodal Dataset Distillation**<br><sub>Sahar Rahimi Malakshan, Mohammad Saeed Ebrahimi Saadabadi, Ali Dabouei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38161) · [PDF](https://arxiv.org/pdf/2612.38161) · [Code](https://github.com/SaharR1372/CM2) |
| 2026-12-22 | **The Narrative Supply Chain: Scoping Behavioral Safety Evidence Across LLM Training, Distillation, and Deployment Handoffs**<br><sub>Kemal Akman, Vanessa Schwarz</sub> | [arXiv](https://arxiv.org/abs/2612.37840) · [PDF](https://arxiv.org/pdf/2612.37840) |
| 2026-12-22 | **Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents**<br><sub>Heng You, Jinyi Liu, Haoran Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37536) · [PDF](https://arxiv.org/pdf/2612.37536) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **313 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |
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

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **514 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving**<br><sub>Zhuofan Zhao, Yang Xu, Hongli Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39579) · [PDF](https://arxiv.org/pdf/2612.39579) |
| 2026-12-23 | **ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning**<br><sub>Harish Santhanalakshmi Ganesan</sub> | [arXiv](https://arxiv.org/abs/2612.39531) · [PDF](https://arxiv.org/pdf/2612.39531) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)**<br><sub>Yael Baron, Eran Shachar, Shai Rozenberg et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38937) · [PDF](https://arxiv.org/pdf/2612.38937) |
| 2026-12-23 | **Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving**<br><sub>Euijun Chung, Jae Hyung Ju, Junhyeok Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38927) · [PDF](https://arxiv.org/pdf/2612.38927) |
| 2026-12-23 | **Event-ReHead: Event-Aware Head Retrieval and Memory-Augmented Streaming Video Understanding**<br><sub>Jinhu Fu, Jiachen Lei, Yan Bai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38729) · [PDF](https://arxiv.org/pdf/2612.38729) |
| 2026-12-23 | **Pushing the Capacity-Throughput Frontier of High-bandwidth Flash via Sparse Attention in LLM**<br><sub>Yongjoo Jang, Duhyeon Kim, Jaeha Kung</sub> | [arXiv](https://arxiv.org/abs/2612.38637) · [PDF](https://arxiv.org/pdf/2612.38637) |
| 2026-12-23 | **KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration**<br><sub>Zixing Wang, Zhuo Chen, Di Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596) · [Code](https://github.com/kvmem/kvqsa) |
| 2026-12-23 | **Atrium: Toward Oracle-Level KV Cache Management**<br><sub>Yangmin Li, Mingyuan Ma, Zheyu Fu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38356) · [PDF](https://arxiv.org/pdf/2612.38356) |
| 2026-12-23 | **Self-Sampling Guess-Verify-Refine: Fast and Exact Top-K Selection for Long-Context Sparse Attention across GPU Generations**<br><sub>Long Cheng, Ritchie Zhao, Yue Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38217) · [PDF](https://arxiv.org/pdf/2612.38217) |
| 2026-12-22 | **AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference**<br><sub>Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37607) · [PDF](https://arxiv.org/pdf/2612.37607) · [Code](https://github.com/hungchun0201/attunekv-release) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **295 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **Learning Efficient Linguistic Protocols for Agent Communication**<br><sub>Zheng Wei Lim, Ivan Titov</sub> | [arXiv](https://arxiv.org/abs/2612.39676) · [PDF](https://arxiv.org/pdf/2612.39676) |
| 2026-12-23 | **MARPLE: Large Language Models Are Scalable Robot Policy Learners**<br><sub>Shijie Lian, Dongnan Gui, Bin Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169) |
| 2026-12-23 | **Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding**<br><sub>Kai Syun Hou, James Kwok</sub> | [arXiv](https://arxiv.org/abs/2612.39087) · [PDF](https://arxiv.org/pdf/2612.39087) |
| 2026-12-23 | **PASTree: Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters**<br><sub>Soohyun Cha, Joonseok Oh, Jungwon Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38485) · [PDF](https://arxiv.org/pdf/2612.38485) |
| 2026-12-22 | **RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech**<br><sub>Seungbeom Kim, Junwon Moon, Hoseong Ahn et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890) · [Code](https://github.com/slpr-lab/RAPID) |
| 2026-12-22 | **FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**<br><sub>Xiyuan Yang, Lingjie Chen, Pinxin Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36461) · [PDF](https://arxiv.org/pdf/2612.36461) · [Code](https://github.com/xiyuanyang45/FlashRobo) |
| 2026-12-22 | **Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting**<br><sub>Donghwan Kim, Taewook Kang, Hyeonbeom Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36153) · [PDF](https://arxiv.org/pdf/2612.36153) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-21 | **Just-in-Time Speculative Decoding**<br><sub>Ayoub Hammal, Pierre Zweigenbaum, Caio Corro</sub> | [arXiv](https://arxiv.org/abs/2612.35758) · [PDF](https://arxiv.org/pdf/2612.35758) |
| 2026-12-21 | **OmegaLoop: Towards Scalable Deep Looping in Language Models**<br><sub>Jingbo Zhou, Huan Ma, Xinjiang Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35519) · [PDF](https://arxiv.org/pdf/2612.35519) |
| 2026-12-21 | **Speculative Decoding Already Knows Where Your Model Is Unsure**<br><sub>Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy</sub> | [arXiv](https://arxiv.org/abs/2612.35041) · [PDF](https://arxiv.org/pdf/2612.35041) |
| 2026-12-21 | **Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU**<br><sub>Stef Cuyckens, Robin Geens, Chao Fang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **569 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **Characterizing and Optimizing LLM Serving on Chiplet GPUs**<br><sub>Chihan Cui, Yang Zhou, Ming Liu</sub> | [arXiv](https://arxiv.org/abs/2612.39729) · [PDF](https://arxiv.org/pdf/2612.39729) |
| 2026-12-23 | **SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving**<br><sub>Zhuofan Zhao, Yang Xu, Hongli Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39579) · [PDF](https://arxiv.org/pdf/2612.39579) |
| 2026-12-23 | **TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving**<br><sub>Jiaxiang Zou, Yonghao Chen, Rui Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491) · [Code](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge) |
| 2026-12-23 | **Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems**<br><sub>Kashyap Manjusha, Murali Emani</sub> | [arXiv](https://arxiv.org/abs/2612.39325) · [PDF](https://arxiv.org/pdf/2612.39325) |
| 2026-12-23 | **Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)**<br><sub>Yael Baron, Eran Shachar, Shai Rozenberg et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38937) · [PDF](https://arxiv.org/pdf/2612.38937) |
| 2026-12-23 | **Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving**<br><sub>Euijun Chung, Jae Hyung Ju, Junhyeok Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38927) · [PDF](https://arxiv.org/pdf/2612.38927) |
| 2026-12-23 | **Pushing the Capacity-Throughput Frontier of High-bandwidth Flash via Sparse Attention in LLM**<br><sub>Yongjoo Jang, Duhyeon Kim, Jaeha Kung</sub> | [arXiv](https://arxiv.org/abs/2612.38637) · [PDF](https://arxiv.org/pdf/2612.38637) |
| 2026-12-23 | **KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration**<br><sub>Zixing Wang, Zhuo Chen, Di Chai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596) · [Code](https://github.com/kvmem/kvqsa) |
| 2026-12-23 | **Atrium: Toward Oracle-Level KV Cache Management**<br><sub>Yangmin Li, Mingyuan Ma, Zheyu Fu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38356) · [PDF](https://arxiv.org/pdf/2612.38356) |
| 2026-12-23 | **KDA: Kernel Design Agents**<br><sub>Dongyun Zou, Yixin Dong, Junxian Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38337) · [PDF](https://arxiv.org/pdf/2612.38337) · [Code](https://github.com/NVlabs/kda) |
| 2026-12-23 | **Self-Sampling Guess-Verify-Refine: Fast and Exact Top-K Selection for Long-Context Sparse Attention across GPU Generations**<br><sub>Long Cheng, Ritchie Zhao, Yue Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38217) · [PDF](https://arxiv.org/pdf/2612.38217) |
| 2026-12-22 | **Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes**<br><sub>Achref Rebai, Marco Canini</sub> | [arXiv](https://arxiv.org/abs/2612.36934) · [PDF](https://arxiv.org/pdf/2612.36934) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **239 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-22 | **Accelerating R3GANs**<br><sub>Mohamed Elashmouney, Maurizio Filippone</sub> | [arXiv](https://arxiv.org/abs/2612.36603) · [PDF](https://arxiv.org/pdf/2612.36603) |
| 2026-12-22 | **Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models**<br><sub>Junjie Gao, Zixuan Zhang, Zhonghua Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36341) · [PDF](https://arxiv.org/pdf/2612.36341) |
| 2026-12-22 | **DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone**<br><sub>Vaibhav Singh, Pierre-André Noël, Torsten Scholak et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36106) · [PDF](https://arxiv.org/pdf/2612.36106) |
| 2026-12-22 | **CausalCache: Aligning Computation with Action in Diffusion Policies**<br><sub>Qiang Zhou, Han-Yi Lin, Jianing Deng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36088) · [PDF](https://arxiv.org/pdf/2612.36088) · [Code](https://github.com/qzhou711/CausalCache) |
| 2026-12-21 | **MemoryRoPE: Camera-Ray Rotary Position Embedding with Memory for View-Consistent Video Generation**<br><sub>Yangyang Xu, Chendong Xiang, Xi Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35659) · [PDF](https://arxiv.org/pdf/2612.35659) |
| 2026-12-21 | **HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling**<br><sub>Bukun Huang, Benlei Cui, Zhizeng Ye et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34558) · [PDF](https://arxiv.org/pdf/2612.34558) · [Code](https://github.com/Alibaba-VELLDEPTH/HoltSeer) |
| 2026-12-21 | **REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches**<br><sub>Qian Xu, Feng Zhang, Wenhao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) |
| 2026-12-21 | **Spiking Integrated Diffusion Distillation with Memory Consolidation Enhancement**<br><sub>Linghao Feng, Yinqian Sun, Qian Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.33929) · [PDF](https://arxiv.org/pdf/2612.33929) · [Code](https://github.com/Caelum2000/sdifftill) |
| 2026-12-20 | **PRICE: Propagation-Risk-Informed Dynamic Diffusion Caching under Exact Compute Budgets**<br><sub>Zekai Yu, Tong Zhao, Chi Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.33015) · [PDF](https://arxiv.org/pdf/2612.33015) · [Code](https://github.com/Westlake-AGI-Lab/PRICE) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **456 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads**<br><sub>Lang Tian, Yingping Cui</sub> | [arXiv](https://arxiv.org/abs/2612.36901) · [PDF](https://arxiv.org/pdf/2612.36901) |
| 2026-12-22 | **WhereMoves: Informative and Efficient Point Trajectory WAMs by Anticipating Where Motion Will Occur**<br><sub>Om Khangaonkar, Ahmadreza Moradipari, Kyungtae Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36837) · [PDF](https://arxiv.org/pdf/2612.36837) |
| 2026-12-22 | **SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation**<br><sub>Qiaosi Yi, Zhengqiang Zhang, Shuaizheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36321) · [PDF](https://arxiv.org/pdf/2612.36321) · [Code](https://github.com/PolyU-VCLab/SOPD-UIR) |
| 2026-12-21 | **PointEdit: Precise and Intuitive Image Editing with Sparse Control Points**<br><sub>Yuhan Wang, Zhiqin Chen, Zhen Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35856) · [PDF](https://arxiv.org/pdf/2612.35856) |
| 2026-12-21 | **TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models**<br><sub>Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [Code](https://github.com/FelixYuan-YF/TRACER) |
| 2026-12-21 | **Analyzing and Stabilizing Classifier Score Distillation for Text-to-Image Synthesis**<br><sub>Liangyu Yuan, Dongyang Liu, Zheng Xiong</sub> | [arXiv](https://arxiv.org/abs/2612.35009) · [PDF](https://arxiv.org/pdf/2612.35009) · [Code](https://github.com/851695e35/ASCSD) |
| 2026-12-21 | **Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion**<br><sub>Nannan Shi</sub> | [arXiv](https://arxiv.org/abs/2612.34419) · [PDF](https://arxiv.org/pdf/2612.34419) |
| 2026-12-21 | **WorldState: Scalable Implicit Memory for Interactive Video World Models**<br><sub>Wenbo Nie, Xuanyang Zhang, Lehan He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.34122) · [PDF](https://arxiv.org/pdf/2612.34122) |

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
