# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-18 14:40 CST** · **2814 unique papers** · Newest submission: **2026-12-17**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 421 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 409 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 823 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 291 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 478 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 262 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 520 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 226 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 434 |

## Newly indexed · 2026-12-18

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking**<br><sub>Connor Dunlop, Pinar Yanardag</sub> | [arXiv](https://arxiv.org/abs/2612.29448) · [PDF](https://arxiv.org/pdf/2612.29448) |
| 2026-12-17 | **DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models**<br><sub>Jungwon Choi, Saehoon Kim, Byungseok Roh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29415) · [PDF](https://arxiv.org/pdf/2612.29415) · [Code](https://github.com/jungwon-choi/DuplexKV) |
| 2026-12-17 | **CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination**<br><sub>Yiming Huang, Wojciech Zielonka, Siwei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29413) · [PDF](https://arxiv.org/pdf/2612.29413) |
| 2026-12-17 | **EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration**<br><sub>Fanzhe Yan, An Wang, Hankun Dai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29397) · [PDF](https://arxiv.org/pdf/2612.29397) |
| 2026-12-17 | **Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving**<br><sub>Akshat Valse, Mahdi Samani, Ali Jannesari</sub> | [arXiv](https://arxiv.org/abs/2612.29390) · [PDF](https://arxiv.org/pdf/2612.29390) |
| 2026-12-17 | **In-Context Learning as a Rehearsal of Recovery for Depth Pruning**<br><sub>Geewook Kim, Sangdoo Yun</sub> | [arXiv](https://arxiv.org/abs/2612.29360) · [PDF](https://arxiv.org/pdf/2612.29360) |
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Logical Distillation of Transformer Encoders**<br><sub>Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29214) · [PDF](https://arxiv.org/pdf/2612.29214) · [Code](https://github.com/MatteoForasassi/LogDist-Transformers) |
| 2026-12-17 | **When One Sequence Stops: Stopping Semantics and Batched Expert Computation in Diffusion Language Model Serving**<br><sub>Tugrahan Karakadioglu</sub> | [arXiv](https://arxiv.org/abs/2612.29041) · [PDF](https://arxiv.org/pdf/2612.29041) |
| 2026-12-17 | **DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression**<br><sub>Yixiang Tang, Qi Hao, Pengyang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.28907) · [PDF](https://arxiv.org/pdf/2612.28907) |
| 2026-12-17 | **SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads**<br><sub>Zhenyu Zhang, Zhichao Cao</sub> | [arXiv](https://arxiv.org/abs/2612.28884) · [PDF](https://arxiv.org/pdf/2612.28884) |
| 2026-12-17 | **Don&#x27;t Drop the Weak Pairs: Alignment-Aware Distillation of Vision-Language Models**<br><sub>Marc Lafon, Elias Ramzi, Monika Wysoczańska et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28714) · [PDF](https://arxiv.org/pdf/2612.28714) |
| 2026-12-17 | **Panode: World Exploration via Incremental Panoramic Node Generation**<br><sub>Yajiao Xiong, Youyu Luan, Xiaoyu Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28675) · [PDF](https://arxiv.org/pdf/2612.28675) |
| 2026-12-17 | **Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing**<br><sub>Miso Park, Boseok Jang, Bushin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28660) · [PDF](https://arxiv.org/pdf/2612.28660) |
| 2026-12-17 | **OERG: Odd-Even Response Geometry for Efficient Test-Time Adversarial Defense of VLMs**<br><sub>Hongru Huang, Chi-Man Pun, Jielun Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28616) · [PDF](https://arxiv.org/pdf/2612.28616) |
| 2026-12-17 | **How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory**<br><sub>Kirill Dubovikov, Martin Takáč, Salem Lahlou</sub> | [arXiv](https://arxiv.org/abs/2612.28608) · [PDF](https://arxiv.org/pdf/2612.28608) |
| 2026-12-17 | **COBIR: Adaptive Intervention-Mode Routing for Cost-Efficient Reasoning**<br><sub>Jinchang Zhang, Mingxuan Xia, Ziyi Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28357) · [PDF](https://arxiv.org/pdf/2612.28357) |
| 2026-12-17 | **FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration**<br><sub>Ziming Dai</sub> | [arXiv](https://arxiv.org/abs/2612.28330) · [PDF](https://arxiv.org/pdf/2612.28330) |
| 2026-12-17 | **Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models**<br><sub>Uichan Lee, Sangheum Hwang</sub> | [arXiv](https://arxiv.org/abs/2612.28284) · [PDF](https://arxiv.org/pdf/2612.28284) · [Code](https://github.com/Coffeeloveman/AC-OPD) |
| 2026-12-17 | **LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.28261) · [PDF](https://arxiv.org/pdf/2612.28261) |

[View all 46 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **421 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration**<br><sub>Ziming Dai</sub> | [arXiv](https://arxiv.org/abs/2612.28330) · [PDF](https://arxiv.org/pdf/2612.28330) |
| 2026-12-17 | **Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression**<br><sub>Jun He, Deying Yu</sub> | [arXiv](https://arxiv.org/abs/2612.27765) · [PDF](https://arxiv.org/pdf/2612.27765) · [Code](https://github.com/openkedge/pdds/tree/aod-kv-compression-v1.3/aod-kv-compression) |
| 2026-12-16 | **Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance**<br><sub>Zhenyu Feng</sub> | [arXiv](https://arxiv.org/abs/2612.27635) · [PDF](https://arxiv.org/pdf/2612.27635) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization**<br><sub>Chunyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.26652) · [PDF](https://arxiv.org/pdf/2612.26652) |
| 2026-12-15 | **Harness engineering as a capacity substitute for small language models on commodity hardware**<br><sub>Abdüssamet Sökel</sub> | [arXiv](https://arxiv.org/abs/2612.27703) · [PDF](https://arxiv.org/pdf/2612.27703) |
| 2026-12-15 | **Exploring Hardware Support for Ternary LLMs in CPUs**<br><sub>David Aledo, Sergio Martinez-Arribas, Pablo Prieto et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25365) · [PDF](https://arxiv.org/pdf/2612.25365) |
| 2026-12-15 | **SALTQ: Saliency-Allocated Low-Bit Trainability for Quantized LLM Fine-Tuning**<br><sub>Jingze Ge, Yun Liu, Wanqi Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24385) · [PDF](https://arxiv.org/pdf/2612.24385) |
| 2026-12-15 | **The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models**<br><sub>Amit Sagtani, Saloni Garg</sub> | [arXiv](https://arxiv.org/abs/2612.24159) · [PDF](https://arxiv.org/pdf/2612.24159) |
| 2026-12-15 | **Residual Geometry as a Diagnostic for Hidden Failure Modes in Fast Language Model Compression**<br><sub>Jun-Sik Yoo</sub> | [arXiv](https://arxiv.org/abs/2612.23595) · [PDF](https://arxiv.org/pdf/2612.23595) |
| 2026-12-14 | **DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving**<br><sub>Hongyu Su, Kun Quan, Shuai Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **409 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **In-Context Learning as a Rehearsal of Recovery for Depth Pruning**<br><sub>Geewook Kim, Sangdoo Yun</sub> | [arXiv](https://arxiv.org/abs/2612.29360) · [PDF](https://arxiv.org/pdf/2612.29360) |
| 2026-12-17 | **FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression**<br><sub>Meng Li, Peisong Wang, Hongli Wen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28182) · [PDF](https://arxiv.org/pdf/2612.28182) |
| 2026-12-17 | **What Does Layer Pruning Remove? Answer Format and Knowledge in Depth-Pruned Language Models**<br><sub>Guilherme Dallmann Lima, Ulisses Brisolara Corrêa, Marilia Rosa Silveira et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27951) · [PDF](https://arxiv.org/pdf/2612.27951) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression**<br><sub>Yufeng Li, Peng Zeng, Dezhang Kong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26129) · [PDF](https://arxiv.org/pdf/2612.26129) · [Code](https://github.com/LYF199903/PERSIST) |
| 2026-12-16 | **$C^2$: Content-Aware Token Compression for Efficient Video LLMs**<br><sub>Joonsik Nam, Hyunbin Kim, Hyunwoo Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26061) · [PDF](https://arxiv.org/pdf/2612.26061) · [Code](https://github.com/wwwjjn/C2) |
| 2026-12-16 | **BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents**<br><sub>Chihun Choi, Jungyoon Shin, Hyosu Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26032) · [PDF](https://arxiv.org/pdf/2612.26032) |
| 2026-12-16 | **RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution**<br><sub>Yaoqi Chen, Baotong Lu, Qianxi Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25912) · [PDF](https://arxiv.org/pdf/2612.25912) · [Code](https://github.com/microsoft/RetrievalAttention) |
| 2026-12-16 | **Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity**<br><sub>Yifan Cai, Ting Hu, Zhe Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25868) · [PDF](https://arxiv.org/pdf/2612.25868) |
| 2026-12-16 | **CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers**<br><sub>Kerry Yi</sub> | [arXiv](https://arxiv.org/abs/2612.25814) · [PDF](https://arxiv.org/pdf/2612.25814) |
| 2026-12-16 | **Prune to Fuse: Multi-sensor Fusion as a Token Pruning Problem for Vision-Language Models**<br><sub>Haitian Zhang, Junzhe Zhou, Luxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25768) · [PDF](https://arxiv.org/pdf/2612.25768) |
| 2026-12-15 | **BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget**<br><sub>Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25139) · [PDF](https://arxiv.org/pdf/2612.25139) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **823 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **Logical Distillation of Transformer Encoders**<br><sub>Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29214) · [PDF](https://arxiv.org/pdf/2612.29214) · [Code](https://github.com/MatteoForasassi/LogDist-Transformers) |
| 2026-12-17 | **Don&#x27;t Drop the Weak Pairs: Alignment-Aware Distillation of Vision-Language Models**<br><sub>Marc Lafon, Elias Ramzi, Monika Wysoczańska et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28714) · [PDF](https://arxiv.org/pdf/2612.28714) |
| 2026-12-17 | **OERG: Odd-Even Response Geometry for Efficient Test-Time Adversarial Defense of VLMs**<br><sub>Hongru Huang, Chi-Man Pun, Jielun Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28616) · [PDF](https://arxiv.org/pdf/2612.28616) |
| 2026-12-17 | **Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models**<br><sub>Uichan Lee, Sangheum Hwang</sub> | [arXiv](https://arxiv.org/abs/2612.28284) · [PDF](https://arxiv.org/pdf/2612.28284) · [Code](https://github.com/Coffeeloveman/AC-OPD) |
| 2026-12-17 | **Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning**<br><sub>Zinan Liu, Soumyaratna Debnath, Zhaolin Men et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28168) · [PDF](https://arxiv.org/pdf/2612.28168) |
| 2026-12-17 | **IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation**<br><sub>Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28156) · [PDF](https://arxiv.org/pdf/2612.28156) |
| 2026-12-17 | **E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis**<br><sub>Jaeeun Ko, Uchae Jun, Jiwoo Kang</sub> | [arXiv](https://arxiv.org/abs/2612.27926) · [PDF](https://arxiv.org/pdf/2612.27926) |
| 2026-12-17 | **What Limits Few-Step Diffusion Bridge Sampling?**<br><sub>Sankarshana Venugopal, Mohammad Mostafavi, Jonghyun Choi</sub> | [arXiv](https://arxiv.org/abs/2612.27924) · [PDF](https://arxiv.org/pdf/2612.27924) |
| 2026-12-16 | **Uncovering the Agentic Cost of Low-Rank Compression**<br><sub>Daniel Agyei Asante, Yang Li</sub> | [arXiv](https://arxiv.org/abs/2612.27611) · [PDF](https://arxiv.org/pdf/2612.27611) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-16 | **General-to-Specific Knowledge Transfer: Modality-Aware On-Policy Distillation for Compact RGB-T Vision-Language Models**<br><sub>Jiawen Xi, Tianyi Zhao, Xue Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26839) · [PDF](https://arxiv.org/pdf/2612.26839) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **291 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use**<br><sub>Sirisilp Kongsilp</sub> | [arXiv](https://arxiv.org/abs/2612.28037) · [PDF](https://arxiv.org/pdf/2612.28037) · [Code](https://github.com/kratai-desci/research/tree/learning-potential) |
| 2026-12-16 | **Online Subspace Tracking for Kronecker Preconditioners: Partial-Refresh SOAP and Low-Rank Coupled KL-Shampoo**<br><sub>Ethan Smith</sub> | [arXiv](https://arxiv.org/abs/2612.27616) · [PDF](https://arxiv.org/pdf/2612.27616) |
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

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **478 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models**<br><sub>Jungwon Choi, Saehoon Kim, Byungseok Roh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29415) · [PDF](https://arxiv.org/pdf/2612.29415) · [Code](https://github.com/jungwon-choi/DuplexKV) |
| 2026-12-17 | **EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration**<br><sub>Fanzhe Yan, An Wang, Hankun Dai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29397) · [PDF](https://arxiv.org/pdf/2612.29397) |
| 2026-12-17 | **Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving**<br><sub>Akshat Valse, Mahdi Samani, Ali Jannesari</sub> | [arXiv](https://arxiv.org/abs/2612.29390) · [PDF](https://arxiv.org/pdf/2612.29390) |
| 2026-12-17 | **DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression**<br><sub>Yixiang Tang, Qi Hao, Pengyang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.28907) · [PDF](https://arxiv.org/pdf/2612.28907) |
| 2026-12-17 | **How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory**<br><sub>Kirill Dubovikov, Martin Takáč, Salem Lahlou</sub> | [arXiv](https://arxiv.org/abs/2612.28608) · [PDF](https://arxiv.org/pdf/2612.28608) |
| 2026-12-17 | **FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration**<br><sub>Ziming Dai</sub> | [arXiv](https://arxiv.org/abs/2612.28330) · [PDF](https://arxiv.org/pdf/2612.28330) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-17 | **Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression**<br><sub>Minyoung Go, Taehyeong Park, MinJae Suh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27983) · [PDF](https://arxiv.org/pdf/2612.27983) |
| 2026-12-17 | **Tracking Evolving Subspaces: Online Low-Rank Recurrent State Compression for Hybrid LLMs**<br><sub>Byeongho Yu, Juncheol Shin, Eunhyeok Park</sub> | [arXiv](https://arxiv.org/abs/2612.27979) · [PDF](https://arxiv.org/pdf/2612.27979) |
| 2026-12-17 | **BLoCS-GDN: Block-Level Streaming and Cooperative Scheduling for Efficient Gated DeltaNet**<br><sub>Jiayi Wang, Minghan Jiang, Chenyu Ni et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27978) · [PDF](https://arxiv.org/pdf/2612.27978) |
| 2026-12-17 | **Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression**<br><sub>Jun He, Deying Yu</sub> | [arXiv](https://arxiv.org/abs/2612.27765) · [PDF](https://arxiv.org/pdf/2612.27765) · [Code](https://github.com/openkedge/pdds/tree/aod-kv-compression-v1.3/aod-kv-compression) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **262 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **COBIR: Adaptive Intervention-Mode Routing for Cost-Efficient Reasoning**<br><sub>Jinchang Zhang, Mingxuan Xia, Ziyi Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28357) · [PDF](https://arxiv.org/pdf/2612.28357) |
| 2026-12-17 | **LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.28261) · [PDF](https://arxiv.org/pdf/2612.28261) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding**<br><sub>Hui Zeng, Xinran Wei, Wenxuan Hou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26162) · [PDF](https://arxiv.org/pdf/2612.26162) · [Code](https://github.com/hzeng2000/Ocyroe) |
| 2026-12-16 | **ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference**<br><sub>Yongji Long, Jintao Li, Hanlin Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26034) · [PDF](https://arxiv.org/pdf/2612.26034) · [Code](https://github.com/Adamlong3/ReTree) |
| 2026-12-15 | **Zero Entropy Speculative Decoding**<br><sub>Morris Yau, Chris Re, Percy Liang</sub> | [arXiv](https://arxiv.org/abs/2612.25280) · [PDF](https://arxiv.org/pdf/2612.25280) |
| 2026-12-15 | **DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding**<br><sub>Steven Lee, Xudong Yang, Yurun Miao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23924) · [PDF](https://arxiv.org/pdf/2612.23924) |
| 2026-12-15 | **SpeCo: Unifying Draft Model Training for Speculative Decoding**<br><sub>Peixiang Tan, Shuang Li, Runping Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23918) · [PDF](https://arxiv.org/pdf/2612.23918) · [Code](https://github.com/verl-project/verl-SpeCo) |
| 2026-12-15 | **Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding**<br><sub>Rui Guo, Xiandong Zhao, Tiantian Han et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23699) · [PDF](https://arxiv.org/pdf/2612.23699) |
| 2026-12-14 | **Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading**<br><sub>Yikang Yue, Yuqi Xue, Chen Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **520 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving**<br><sub>Akshat Valse, Mahdi Samani, Ali Jannesari</sub> | [arXiv](https://arxiv.org/abs/2612.29390) · [PDF](https://arxiv.org/pdf/2612.29390) |
| 2026-12-17 | **When One Sequence Stops: Stopping Semantics and Batched Expert Computation in Diffusion Language Model Serving**<br><sub>Tugrahan Karakadioglu</sub> | [arXiv](https://arxiv.org/abs/2612.29041) · [PDF](https://arxiv.org/pdf/2612.29041) |
| 2026-12-17 | **SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads**<br><sub>Zhenyu Zhang, Zhichao Cao</sub> | [arXiv](https://arxiv.org/abs/2612.28884) · [PDF](https://arxiv.org/pdf/2612.28884) |
| 2026-12-17 | **Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs**<br><sub>Sukmin Cho, Seungjae Lim, Sangjin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28028) · [PDF](https://arxiv.org/pdf/2612.28028) |
| 2026-12-17 | **Harvest Early, Cool Late: Thermal-Aware LLM Co-Serving for Tool-Calling Agents on Fanless Devices**<br><sub>Difan Tan, Hua Wang, Changlin Wan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28004) · [PDF](https://arxiv.org/pdf/2612.28004) |
| 2026-12-17 | **What Tokens per Second Hides: Load, Energy, and Goodput in LLM Serving on a Consumer GPU**<br><sub>Yichen Li, Zhenyu Qi, Jiajie Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28002) · [PDF](https://arxiv.org/pdf/2612.28002) |
| 2026-12-16 | **Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations**<br><sub>Wenhan Gao, Sourabh Kulkarni, Shubhanshu Mishra et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27628) · [PDF](https://arxiv.org/pdf/2612.27628) |
| 2026-12-16 | **VLM-Guided Cross-Encoders for Scalable Search Relevance**<br><sub>Austin Jenkins, Han Wang, Sheng-Min Shih et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27420) · [PDF](https://arxiv.org/pdf/2612.27420) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **EvoServe: Evolving LLM Inference Serving Systems through Recursive Self-Improvement**<br><sub>Daili Hua, Guoqing Jiang, Liwei Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27311) · [PDF](https://arxiv.org/pdf/2612.27311) |
| 2026-12-16 | **Filtered Gumbel Sampling: Accelerating Reproducible Token Selection in Large Language Models**<br><sub>Pengwei Xing</sub> | [arXiv](https://arxiv.org/abs/2612.26706) · [PDF](https://arxiv.org/pdf/2612.26706) |
| 2026-12-16 | **CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving**<br><sub>Hao Yin, Yichen Wang, Fangyong Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26616) · [PDF](https://arxiv.org/pdf/2612.26616) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **226 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing**<br><sub>Miso Park, Boseok Jang, Bushin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28660) · [PDF](https://arxiv.org/pdf/2612.28660) |
| 2026-12-17 | **Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference**<br><sub>Whoi Ree Ha, Tackgeun You, Hwasup Lim</sub> | [arXiv](https://arxiv.org/abs/2612.28082) · [PDF](https://arxiv.org/pdf/2612.28082) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-16 | **Draft the Gap: Faster Diffusion Sampling by Predicting the Response to Noise**<br><sub>Bowen Xiong, Chunyu Wu, Yujie Liu</sub> | [arXiv](https://arxiv.org/abs/2612.26392) · [PDF](https://arxiv.org/pdf/2612.26392) |
| 2026-12-16 | **TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models**<br><sub>Dongjin Lee, Che Hyun Lee, Sungroh Yoon</sub> | [arXiv](https://arxiv.org/abs/2612.26137) · [PDF](https://arxiv.org/pdf/2612.26137) |
| 2026-12-15 | **DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding**<br><sub>Steven Lee, Xudong Yang, Yurun Miao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.23924) · [PDF](https://arxiv.org/pdf/2612.23924) |
| 2026-12-15 | **AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding**<br><sub>Fei Zuo, Yizhou Huang, Kezhi Wang</sub> | [arXiv](https://arxiv.org/abs/2612.23806) · [PDF](https://arxiv.org/pdf/2612.23806) |
| 2026-12-14 | **FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning**<br><sub>Renye Yan, Jikang Cheng, Yi Gao</sub> | [arXiv](https://arxiv.org/abs/2612.22433) · [PDF](https://arxiv.org/pdf/2612.22433) |
| 2026-12-14 | **RACE: Refresh-Anchored Cache for Diffusion Acceleration**<br><sub>Yu He, Haoyang Tong, Fang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.21869) · [PDF](https://arxiv.org/pdf/2612.21869) · [Code](https://github.com/ysng123/RACE) |
| 2026-12-12 | **DSparse: A Block Diffusion Drafter with Block-Shared Sparse Attention**<br><sub>Nuo Shen, Ziyu Zhong, Yuhuan Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19852) · [PDF](https://arxiv.org/pdf/2612.19852) |
| 2026-12-12 | **DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models**<br><sub>Zongze Li, Xiang Tang, Feiyu Shi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.19733) · [PDF](https://arxiv.org/pdf/2612.19733) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **434 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-17 | **RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking**<br><sub>Connor Dunlop, Pinar Yanardag</sub> | [arXiv](https://arxiv.org/abs/2612.29448) · [PDF](https://arxiv.org/pdf/2612.29448) |
| 2026-12-17 | **CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination**<br><sub>Yiming Huang, Wojciech Zielonka, Siwei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29413) · [PDF](https://arxiv.org/pdf/2612.29413) |
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Panode: World Exploration via Incremental Panoramic Node Generation**<br><sub>Yajiao Xiong, Youyu Luan, Xiaoyu Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28675) · [PDF](https://arxiv.org/pdf/2612.28675) |
| 2026-12-17 | **Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models**<br><sub>Uichan Lee, Sangheum Hwang</sub> | [arXiv](https://arxiv.org/abs/2612.28284) · [PDF](https://arxiv.org/pdf/2612.28284) · [Code](https://github.com/Coffeeloveman/AC-OPD) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-17 | **E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis**<br><sub>Jaeeun Ko, Uchae Jun, Jiwoo Kang</sub> | [arXiv](https://arxiv.org/abs/2612.27926) · [PDF](https://arxiv.org/pdf/2612.27926) |
| 2026-12-16 | **PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview**<br><sub>Lehan Yang, Haitian Zheng, Zhifei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27478) · [PDF](https://arxiv.org/pdf/2612.27478) |
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |
| 2026-12-15 | **Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive Video Generation**<br><sub>Hongze Chen, Lunjie Zhu, Xingtong Ge et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25314) · [PDF](https://arxiv.org/pdf/2612.25314) |
| 2026-12-15 | **RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B Diffusion Transformer**<br><sub>Haonan Li, Linxin Guo, Hongyuan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24571) · [PDF](https://arxiv.org/pdf/2612.24571) · [Code](https://github.com/RH-RunningHub/RH-H3-Infinite) |
| 2026-12-15 | **GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling**<br><sub>Shuoyan Wei, Feng Li, Man Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.24557) · [PDF](https://arxiv.org/pdf/2612.24557) |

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
