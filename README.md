# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-09 20:51 CST** · **2528 unique papers** · Newest submission: **2026-12-08**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 387 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 372 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 758 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 268 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 418 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 235 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 436 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 213 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 394 |

## Newly indexed · 2026-12-09

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack Scale**<br><sub>Dongha Yoon, Junesoo Kang, Younghoon Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13607) · [PDF](https://arxiv.org/pdf/2612.13607) |
| 2026-12-08 | **Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings**<br><sub>David Tarjan</sub> | [arXiv](https://arxiv.org/abs/2612.13575) · [PDF](https://arxiv.org/pdf/2612.13575) |
| 2026-12-08 | **WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization**<br><sub>Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13565) · [PDF](https://arxiv.org/pdf/2612.13565) · [Code](https://github.com/formallinguist/Icon_2026) |
| 2026-12-08 | **Recovery, Transfer and Forgetting with On-Policy Distillation**<br><sub>Ashutosh Adhikari, Florian Strub, Tom Hosking</sub> | [arXiv](https://arxiv.org/abs/2612.13544) · [PDF](https://arxiv.org/pdf/2612.13544) |
| 2026-12-08 | **dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving**<br><sub>Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13541) · [PDF](https://arxiv.org/pdf/2612.13541) |
| 2026-12-08 | **OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams**<br><sub>Jianxin Zhao, Mohammad Khoshkdahan, Jiawen Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13518) · [PDF](https://arxiv.org/pdf/2612.13518) |
| 2026-12-08 | **Improving Hybrid Attention for Efficient Autoregressive Video Generation**<br><sub>Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) |
| 2026-12-08 | **Scaling Looped Language Models: Regularization and Efficiency in Depth**<br><sub>Boyi Zeng, Jianyu Wei, Bo Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13385) · [PDF](https://arxiv.org/pdf/2612.13385) |
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction**<br><sub>Jun Ling, Xuzheng Yang, Meiling Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13312) · [PDF](https://arxiv.org/pdf/2612.13312) · [Code](https://github.com/newLLing/AI-Math-AI) |
| 2026-12-08 | **Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers**<br><sub>Jingru Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.13017) · [PDF](https://arxiv.org/pdf/2612.13017) |
| 2026-12-08 | **HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning**<br><sub>Jiaqi Wei, Long Qian, Bingke Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13006) · [PDF](https://arxiv.org/pdf/2612.13006) |
| 2026-12-08 | **SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking**<br><sub>Yichen Sun, Qirui Liu, Yan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12969) · [PDF](https://arxiv.org/pdf/2612.12969) |
| 2026-12-08 | **Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving**<br><sub>Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957) |
| 2026-12-08 | **Poisson-Kernel Attention Initialization for Sparse MoE Pretraining**<br><sub>Jiang Wu, Yutong Song, Hongbo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12933) · [PDF](https://arxiv.org/pdf/2612.12933) |
| 2026-12-08 | **Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation**<br><sub>Zhijun Song, Yinbo Liu, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12794) · [PDF](https://arxiv.org/pdf/2612.12794) · [Code](https://github.com/PixCtrol/StepBridge) |
| 2026-12-08 | **A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs**<br><sub>Guowei Zhu</sub> | [arXiv](https://arxiv.org/abs/2612.12722) · [PDF](https://arxiv.org/pdf/2612.12722) |
| 2026-12-08 | **Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams**<br><sub>Dingcheng Zhen, Qian Qiao, Bo Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) |
| 2026-12-08 | **Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness**<br><sub>Tran Sinh Phuong Pham</sub> | [arXiv](https://arxiv.org/abs/2612.12682) · [PDF](https://arxiv.org/pdf/2612.12682) |
| 2026-12-08 | **RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection**<br><sub>Kunjie Qian, Hui Ma, Xiaodong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12649) · [PDF](https://arxiv.org/pdf/2612.12649) · [Code](https://github.com/HFUT-ACCLab/RADI-CSD) |

[View all 46 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **387 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **Trajectory-Aware Precision Scheduling for FP4 Attention in Video Diffusion Transformers**<br><sub>Jingru Li, Zhi Chen</sub> | [arXiv](https://arxiv.org/abs/2612.13017) · [PDF](https://arxiv.org/pdf/2612.13017) |
| 2026-12-08 | **Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving**<br><sub>Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957) |
| 2026-12-08 | **Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents**<br><sub>Hemanth HM</sub> | [arXiv](https://arxiv.org/abs/2612.12523) · [PDF](https://arxiv.org/pdf/2612.12523) |
| 2026-12-08 | **GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents**<br><sub>Pengfeng Song, Yanan Gao</sub> | [arXiv](https://arxiv.org/abs/2612.12439) · [PDF](https://arxiv.org/pdf/2612.12439) · [Code](https://github.com/sungkites/GuardMem) |
| 2026-12-07 | **Bicameral: Memory-Efficient Transformer via Latent Tensor Rematerialization**<br><sub>Zhongyi Kurt Gu, Vikram Iyer, Mark Oskin</sub> | [arXiv](https://arxiv.org/abs/2612.12167) · [PDF](https://arxiv.org/pdf/2612.12167) |
| 2026-12-07 | **Rearchitecting the KV Cache for On-CPU LLM Serving**<br><sub>Gyuyeong Kim, Soobin Cho</sub> | [arXiv](https://arxiv.org/abs/2612.12029) · [PDF](https://arxiv.org/pdf/2612.12029) · [Code](https://github.com/GyuyeongKim/TileKV-public) |
| 2026-12-07 | **PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks**<br><sub>Marina Neseem, Ganesh Ajjanagadde, Sweta Priyadarshi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11878) · [PDF](https://arxiv.org/pdf/2612.11878) |
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure**<br><sub>Guang, Yuan, Qisheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291) |
| 2026-12-07 | **Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models**<br><sub>Xiangpeng Deng, Jie Fu, Wendy Hui Wang</sub> | [arXiv](https://arxiv.org/abs/2612.10185) · [PDF](https://arxiv.org/pdf/2612.10185) |
| 2026-12-06 | **GALA: Global Amortized Latent Attention for KV Cache Compression**<br><sub>Guang Yang, Fengchen Liu</sub> | [arXiv](https://arxiv.org/abs/2612.10105) · [PDF](https://arxiv.org/pdf/2612.10105) |
| 2026-12-05 | **LLMGD: Compressing LLMs with Layerwise Geodesic Distances**<br><sub>Soumen Sikder Shuvo, Jinwen Wu, Zhuo Feng</sub> | [arXiv](https://arxiv.org/abs/2612.09079) · [PDF](https://arxiv.org/pdf/2612.09079) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **372 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **Mathematics as a Search Space: Discovering Algorithms for Visual Token Reduction**<br><sub>Jun Ling, Xuzheng Yang, Meiling Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13312) · [PDF](https://arxiv.org/pdf/2612.13312) · [Code](https://github.com/newLLing/AI-Math-AI) |
| 2026-12-08 | **Poisson-Kernel Attention Initialization for Sparse MoE Pretraining**<br><sub>Jiang Wu, Yutong Song, Hongbo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12933) · [PDF](https://arxiv.org/pdf/2612.12933) |
| 2026-12-08 | **A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs**<br><sub>Guowei Zhu</sub> | [arXiv](https://arxiv.org/abs/2612.12722) · [PDF](https://arxiv.org/pdf/2612.12722) |
| 2026-12-08 | **Query-Aware Layer Pruning for On-Device Video VLMs**<br><sub>Anzhi Lv, Rongpeng Zhu, Weijie Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12571) · [PDF](https://arxiv.org/pdf/2612.12571) |
| 2026-12-08 | **Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents**<br><sub>Hemanth HM</sub> | [arXiv](https://arxiv.org/abs/2612.12523) · [PDF](https://arxiv.org/pdf/2612.12523) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |
| 2026-12-08 | **Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning**<br><sub>Jonathan Pilault, Atah Nuh Mih, Filip Grigorov et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12340) · [PDF](https://arxiv.org/pdf/2612.12340) · [Code](https://github.com/PrizmalAi/RASP) |
| 2026-12-07 | **Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation**<br><sub>Zixiang Zhao, Yanfei Gong, Hyojun Go et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11706) · [PDF](https://arxiv.org/pdf/2612.11706) |
| 2026-12-07 | **PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition**<br><sub>Shuai Lyu, Guoxin Zhang, Ruiling Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10826) · [PDF](https://arxiv.org/pdf/2612.10826) |
| 2026-12-07 | **TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs**<br><sub>Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **758 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **Recovery, Transfer and Forgetting with On-Policy Distillation**<br><sub>Ashutosh Adhikari, Florian Strub, Tom Hosking</sub> | [arXiv](https://arxiv.org/abs/2612.13544) · [PDF](https://arxiv.org/pdf/2612.13544) |
| 2026-12-08 | **Improving Hybrid Attention for Efficient Autoregressive Video Generation**<br><sub>Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) |
| 2026-12-08 | **SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking**<br><sub>Yichen Sun, Qirui Liu, Yan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12969) · [PDF](https://arxiv.org/pdf/2612.12969) |
| 2026-12-08 | **Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation**<br><sub>Zhijun Song, Yinbo Liu, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12794) · [PDF](https://arxiv.org/pdf/2612.12794) · [Code](https://github.com/PixCtrol/StepBridge) |
| 2026-12-08 | **Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams**<br><sub>Dingcheng Zhen, Qian Qiao, Bo Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) |
| 2026-12-08 | **RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection**<br><sub>Kunjie Qian, Hui Ma, Xiaodong Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12649) · [PDF](https://arxiv.org/pdf/2612.12649) · [Code](https://github.com/HFUT-ACCLab/RADI-CSD) |
| 2026-12-08 | **WaDi: Weight Direction-aware Distillation for Few-step Visual Generation**<br><sub>Lei Wang, Dong Xiang, Senmao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12549) · [PDF](https://arxiv.org/pdf/2612.12549) · [Code](https://github.com/gudaochangsheng/WaDi) |
| 2026-12-08 | **Reconstruct and Verify: One-Step Diffusion for High-Fidelity Makeup Transfer**<br><sub>Bo Wei, Xianhui Lin, Yi Dong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12476) · [PDF](https://arxiv.org/pdf/2612.12476) |
| 2026-12-08 | **LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models**<br><sub>Yucheng Zhang, Yuhang Zhou, Bo Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12385) · [PDF](https://arxiv.org/pdf/2612.12385) |
| 2026-12-08 | **DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer**<br><sub>Haoxiang Rao, Kailai Feng, Yuxiang Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12225) · [PDF](https://arxiv.org/pdf/2612.12225) |
| 2026-12-07 | **BasisFlow: Accelerating Flow Matching Model via Global Temporal-Basis Distillation**<br><sub>Yunxiang Liu, Shuai Fu, Zicheng Duan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12152) · [PDF](https://arxiv.org/pdf/2612.12152) · [Code](https://github.com/iClaude1998/Basis-Flow) |
| 2026-12-07 | **EdenLive: Real-Time Generative Rendering from Any Visual Reference**<br><sub>Zehuan Huang, Tian-Xing Xu, Chunli Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11880) · [PDF](https://arxiv.org/pdf/2612.11880) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **268 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization**<br><sub>Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13565) · [PDF](https://arxiv.org/pdf/2612.13565) · [Code](https://github.com/formallinguist/Icon_2026) |
| 2026-12-08 | **Scaling Looped Language Models: Regularization and Efficiency in Depth**<br><sub>Boyi Zeng, Jianyu Wei, Bo Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13385) · [PDF](https://arxiv.org/pdf/2612.13385) |
| 2026-12-08 | **Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness**<br><sub>Tran Sinh Phuong Pham</sub> | [arXiv](https://arxiv.org/abs/2612.12682) · [PDF](https://arxiv.org/pdf/2612.12682) |
| 2026-12-08 | **WaDi: Weight Direction-aware Distillation for Few-step Visual Generation**<br><sub>Lei Wang, Dong Xiang, Senmao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12549) · [PDF](https://arxiv.org/pdf/2612.12549) · [Code](https://github.com/gudaochangsheng/WaDi) |
| 2026-12-08 | **Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution**<br><sub>Rahul Chandelkar</sub> | [arXiv](https://arxiv.org/abs/2612.12500) · [PDF](https://arxiv.org/pdf/2612.12500) · [Code](https://github.com/HACKE-RC/rosetta) |
| 2026-12-08 | **Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models**<br><sub>YongShun Wang, Yong Ma</sub> | [arXiv](https://arxiv.org/abs/2612.12461) · [PDF](https://arxiv.org/pdf/2612.12461) · [Code](https://github.com/legend91019/VR_WhitenLoRA) |
| 2026-12-08 | **RiboLoop: A parameter-efficient and interpretable RNA foundation Model**<br><sub>Jiahao Zhang, Shiyu Jiang, Xinyue Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12434) · [PDF](https://arxiv.org/pdf/2612.12434) |
| 2026-12-08 | **ARMem: Autoregressive Latent Memory for Streaming Video Generation**<br><sub>Ruoyu Wang, Qingdong He, Xu Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12341) · [PDF](https://arxiv.org/pdf/2612.12341) · [Code](https://github.com/wangruoyu02/ARMem) |
| 2026-12-07 | **DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs**<br><sub>Hannah Sansford, Peter A. Devine, Nick Ryan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12067) · [PDF](https://arxiv.org/pdf/2612.12067) |
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction**<br><sub>Xiaofeng Mao, Peijia Lin, Shaohao Rui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) |
| 2026-12-07 | **Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits**<br><sub>Zhaoqun Sun, Ningyi Xie, Jinshan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10917) · [PDF](https://arxiv.org/pdf/2612.10917) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **418 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack Scale**<br><sub>Dongha Yoon, Junesoo Kang, Younghoon Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13607) · [PDF](https://arxiv.org/pdf/2612.13607) |
| 2026-12-08 | **Improving Hybrid Attention for Efficient Autoregressive Video Generation**<br><sub>Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) |
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs**<br><sub>Guowei Zhu</sub> | [arXiv](https://arxiv.org/abs/2612.12722) · [PDF](https://arxiv.org/pdf/2612.12722) |
| 2026-12-08 | **Recoverable Context Compression for Long-Horizon LLM Agents**<br><sub>Sungyeon Kim, Kevin Cheang, Murali Krishna Ramanathan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12493) · [PDF](https://arxiv.org/pdf/2612.12493) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |
| 2026-12-07 | **Rearchitecting the KV Cache for On-CPU LLM Serving**<br><sub>Gyuyeong Kim, Soobin Cho</sub> | [arXiv](https://arxiv.org/abs/2612.12029) · [PDF](https://arxiv.org/pdf/2612.12029) · [Code](https://github.com/GyuyeongKim/TileKV-public) |
| 2026-12-07 | **LAMP: Efficient Online Video Understanding via Read-While-Write KV Cache**<br><sub>Rui Yang, Wentao Zheng, Yiran Qiao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12010) · [PDF](https://arxiv.org/pdf/2612.12010) |
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers**<br><sub>Aryan Das, Rini Smita Thakur, Vinod K. Kurmi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11251) · [PDF](https://arxiv.org/pdf/2612.11251) |
| 2026-12-07 | **SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload**<br><sub>Jie Dai, Meng Hao, Weizhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196) |
| 2026-12-07 | **StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration**<br><sub>Runguo Li, Zhixuan Liang, Xuhan Sheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10628) · [PDF](https://arxiv.org/pdf/2612.10628) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **235 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning**<br><sub>Jiaqi Wei, Long Qian, Bingke Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13006) · [PDF](https://arxiv.org/pdf/2612.13006) |
| 2026-12-07 | **LoopMax: Aggressive Speculative Decoding for Looped Transformers**<br><sub>Haiquan Lu, Zigeng Chen, Xinchao Wang</sub> | [arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) |
| 2026-12-07 | **cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding**<br><sub>Qi He, Yiyang Fang, Minghao Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11346) · [PDF](https://arxiv.org/pdf/2612.11346) · [Code](https://github.com/H0key-22/cd1) |
| 2026-12-07 | **Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs**<br><sub>Weiyang Huang, Xuefeng Bai, Kehai Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10965) · [PDF](https://arxiv.org/pdf/2612.10965) · [Code](https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient) |
| 2026-12-06 | **EAAR: Reliability-Controlled Verification for Visual Autoregressive Speculative Decoding**<br><sub>Zhenbang Ren, Jingyu Li, Juntao Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09566) · [PDF](https://arxiv.org/pdf/2612.09566) |
| 2026-12-06 | **Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models**<br><sub>Jiayi Chen, Guiling Wang</sub> | [arXiv](https://arxiv.org/abs/2612.09347) · [PDF](https://arxiv.org/pdf/2612.09347) |
| 2026-12-05 | **SimpleFold2: Efficient Biomolecular Co-folding with Transformers**<br><sub>Yuyang Wang, Rohit Dilip, Joshua M. Susskind et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08478) · [PDF](https://arxiv.org/pdf/2612.08478) |
| 2026-12-04 | **Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models**<br><sub>Vadim Alperovich, Bulat Sharipov, Ilya Makarov et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08309) · [PDF](https://arxiv.org/pdf/2612.08309) |
| 2026-12-04 | **SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding**<br><sub>Chenghao Liu, Chengbo Zhan, Hui Lu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.08211) · [PDF](https://arxiv.org/pdf/2612.08211) |
| 2026-12-04 | **Orthogonal Scaling in Agentic AI: Why a 0.8B Small Language Model in the YPipe Full-Stack Neuro-Symbolic AI Platform Outperforms 70B-671B LLMs on Safety Guardrails**<br><sub>Tim Frey, Christian Schmitt</sub> | [arXiv](https://arxiv.org/abs/2612.11826) · [PDF](https://arxiv.org/pdf/2612.11826) |
| 2026-12-03 | **Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models**<br><sub>Jipeng Li, Yanning Shen</sub> | [arXiv](https://arxiv.org/abs/2612.06600) · [PDF](https://arxiv.org/pdf/2612.06600) |
| 2026-12-03 | **Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets**<br><sub>Xinxin Zhang, Pu Zhao, Cheng Ji et al.</sub> | [arXiv](https://arxiv.org/abs/2612.05672) · [PDF](https://arxiv.org/pdf/2612.05672) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **436 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack Scale**<br><sub>Dongha Yoon, Junesoo Kang, Younghoon Min et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13607) · [PDF](https://arxiv.org/pdf/2612.13607) |
| 2026-12-08 | **Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings**<br><sub>David Tarjan</sub> | [arXiv](https://arxiv.org/abs/2612.13575) · [PDF](https://arxiv.org/pdf/2612.13575) |
| 2026-12-08 | **dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving**<br><sub>Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13541) · [PDF](https://arxiv.org/pdf/2612.13541) |
| 2026-12-08 | **OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams**<br><sub>Jianxin Zhao, Mohammad Khoshkdahan, Jiawen Meng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13518) · [PDF](https://arxiv.org/pdf/2612.13518) |
| 2026-12-08 | **Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving**<br><sub>Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957) |
| 2026-12-07 | **Rearchitecting the KV Cache for On-CPU LLM Serving**<br><sub>Gyuyeong Kim, Soobin Cho</sub> | [arXiv](https://arxiv.org/abs/2612.12029) · [PDF](https://arxiv.org/pdf/2612.12029) · [Code](https://github.com/GyuyeongKim/TileKV-public) |
| 2026-12-07 | **FlashMEM: Bridging Agent Memory and Efficient LLM Inference**<br><sub>Huanming Shen, Mengyao Xu, Jiahao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11982) · [PDF](https://arxiv.org/pdf/2612.11982) · [Code](https://github.com/kvcache-ai/FlashMEM) |
| 2026-12-07 | **Sieve: Adaptive Late Materialization of FP8 KV for Sparse-Attention Prefill**<br><sub>Siran Liu, Changxu Shao, Jie Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11674) · [PDF](https://arxiv.org/pdf/2612.11674) |
| 2026-12-07 | **Estimating the Energy of LLM Inference Services on Unmeasured GPUs**<br><sub>Mauricio Fadel Argerich, Jonathan Fürst, Marta Patiño-Martínez</sub> | [arXiv](https://arxiv.org/abs/2612.11374) · [PDF](https://arxiv.org/pdf/2612.11374) |
| 2026-12-07 | **SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload**<br><sub>Jie Dai, Meng Hao, Weizhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196) |
| 2026-12-07 | **Sillage: Fast Serving of Block-Diffusion Mixture-of-Experts Language Models**<br><sub>Sungyoon Kim, Ki-Hwan Kim, Youngjun Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10463) · [PDF](https://arxiv.org/pdf/2612.10463) |
| 2026-12-07 | **AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure**<br><sub>Guang, Yuan, Qisheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **213 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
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
| 2026-12-06 | **ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders**<br><sub>Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez et al.</sub> | [arXiv](https://arxiv.org/abs/2612.09748) · [PDF](https://arxiv.org/pdf/2612.09748) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **394 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-08 | **Improving Hybrid Attention for Efficient Autoregressive Video Generation**<br><sub>Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) |
| 2026-12-08 | **Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3**<br><sub>Zhonghao Dai, Yunfeng Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) |
| 2026-12-08 | **Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation**<br><sub>Zhijun Song, Yinbo Liu, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12794) · [PDF](https://arxiv.org/pdf/2612.12794) · [Code](https://github.com/PixCtrol/StepBridge) |
| 2026-12-08 | **WaDi: Weight Direction-aware Distillation for Few-step Visual Generation**<br><sub>Lei Wang, Dong Xiang, Senmao Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12549) · [PDF](https://arxiv.org/pdf/2612.12549) · [Code](https://github.com/gudaochangsheng/WaDi) |
| 2026-12-08 | **StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation**<br><sub>Qirui Chen, Lunjie Zhu, Yumeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12344) · [PDF](https://arxiv.org/pdf/2612.12344) |
| 2026-12-08 | **ARMem: Autoregressive Latent Memory for Streaming Video Generation**<br><sub>Ruoyu Wang, Qingdong He, Xu Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12341) · [PDF](https://arxiv.org/pdf/2612.12341) · [Code](https://github.com/wangruoyu02/ARMem) |
| 2026-12-08 | **DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer**<br><sub>Haoxiang Rao, Kailai Feng, Yuxiang Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12225) · [PDF](https://arxiv.org/pdf/2612.12225) |
| 2026-12-07 | **Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning**<br><sub>Lin Zhao, Xinru Jiang, Zhengang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.12018) · [PDF](https://arxiv.org/pdf/2612.12018) |
| 2026-12-07 | **EdenLive: Real-Time Generative Rendering from Any Visual Reference**<br><sub>Zehuan Huang, Tian-Xing Xu, Chunli Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11880) · [PDF](https://arxiv.org/pdf/2612.11880) |
| 2026-12-07 | **Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation**<br><sub>Zixiang Zhao, Yanfei Gong, Hyojun Go et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11706) · [PDF](https://arxiv.org/pdf/2612.11706) |
| 2026-12-07 | **Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps**<br><sub>Chih-Hao Lin, Jin Huang, Haoxiang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) |
| 2026-12-07 | **UniWAVE: Unifying World as Video for Embodied Intelligence**<br><sub>Yikun Miao, Hongrui Yin, Zhiming Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.11656) · [PDF](https://arxiv.org/pdf/2612.11656) |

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
