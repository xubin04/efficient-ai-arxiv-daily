# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-29 16:22 CST** · **3136 unique papers** · Newest submission: **2026-12-28**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 467 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 454 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 913 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 321 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 550 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 310 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 590 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 248 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 472 |

## Newly indexed · 2026-12-29

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **Learn from Your Better Self: On-Policy Recovery for Sparse Language Models**<br><sub>Zhiyi Hong, Yi Yang, Quantong Qiu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45180) · [PDF](https://arxiv.org/pdf/2612.45180) · [Code](https://github.com/ACEEE-1222/sparseOPD) |
| 2026-12-28 | **Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving**<br><sub>Reza Sajjadinasab, Xiteng Yao, Martin Herbordt</sub> | [arXiv](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137) |
| 2026-12-28 | **SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search**<br><sub>Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez</sub> | [arXiv](https://arxiv.org/abs/2612.44936) · [PDF](https://arxiv.org/pdf/2612.44936) |
| 2026-12-28 | **Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents**<br><sub>Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal</sub> | [arXiv](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916) |
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **Efficient Serving of LLM Agents on MoE Models**<br><sub>Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44757) · [PDF](https://arxiv.org/pdf/2612.44757) |
| 2026-12-28 | **LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex**<br><sub>Haoxing Chen, Kun Chen, Xueyi Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44721) · [PDF](https://arxiv.org/pdf/2612.44721) |
| 2026-12-28 | **GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents**<br><sub>Jianlei Chang, Weiyu Guo, Xiangyu Xu</sub> | [arXiv](https://arxiv.org/abs/2612.44628) · [PDF](https://arxiv.org/pdf/2612.44628) |
| 2026-12-28 | **QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution**<br><sub>Haiyang Xiao, Weiqing Li, Guohua Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44586) · [PDF](https://arxiv.org/pdf/2612.44586) |
| 2026-12-28 | **Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training**<br><sub>Yan Bai, Lingrui Mei, Simiao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.44577) · [PDF](https://arxiv.org/pdf/2612.44577) |
| 2026-12-28 | **InvFace: Privacy-Preserving Face Recognition using Identity-Distilling Inversion**<br><sub>Yichun Zhou, Yuxi Mi, Jianqing Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44538) · [PDF](https://arxiv.org/pdf/2612.44538) |
| 2026-12-28 | **QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference**<br><sub>Seong Hoon Seo, Donghyun Lee, Geonha Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44512) · [PDF](https://arxiv.org/pdf/2612.44512) |
| 2026-12-28 | **Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It**<br><sub>Xin Ren, Jun Huang, Yanlang Zheng</sub> | [arXiv](https://arxiv.org/abs/2612.44510) · [PDF](https://arxiv.org/pdf/2612.44510) |
| 2026-12-28 | **Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention**<br><sub>Rohun Agrawal, Hongfei Zhang, Venkata Anoop Suhas Kumar Morisetty et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44477) · [PDF](https://arxiv.org/pdf/2612.44477) |
| 2026-12-28 | **Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation**<br><sub>Hong Cuong Nguyen</sub> | [arXiv](https://arxiv.org/abs/2612.44461) · [PDF](https://arxiv.org/pdf/2612.44461) |
| 2026-12-28 | **When Local Matches Conflict: Rethinking Feature Reuse in Diffusion Style Transfer**<br><sub>Zihan Li, Jiahao Kong, Zhihan Ren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44455) · [PDF](https://arxiv.org/pdf/2612.44455) · [Code](https://github.com/zli147783/C-2Style) |
| 2026-12-28 | **Gumbo: Gumbel Optimized High-Temperature Speculative Sampling**<br><sub>Jonah Wonkyu Yi, Daniel Y. Fu, Yu-Xiang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.44440) · [PDF](https://arxiv.org/pdf/2612.44440) |
| 2026-12-28 | **d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation**<br><sub>Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44293) · [PDF](https://arxiv.org/pdf/2612.44293) |
| 2026-12-28 | **mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx**<br><sub>Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44181) · [PDF](https://arxiv.org/pdf/2612.44181) |
| 2026-12-28 | **STaR-VL: Capability-Aligned Reinforcement Learning for Visual-Temporal Memory**<br><sub>Chih-Ting Liao, Zhikai Pan, Qinglong Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44164) · [PDF](https://arxiv.org/pdf/2612.44164) |

[View all 85 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **467 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution**<br><sub>Haiyang Xiao, Weiqing Li, Guohua Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44586) · [PDF](https://arxiv.org/pdf/2612.44586) |
| 2026-12-28 | **QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference**<br><sub>Seong Hoon Seo, Donghyun Lee, Geonha Lee et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44512) · [PDF](https://arxiv.org/pdf/2612.44512) |
| 2026-12-27 | **Restoring Weather-Degraded and Compressed Images via DCT-Aligned Diffusion and Spectral Quantization**<br><sub>Wenxuan Fang, Chao Wang, Ziqi Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43264) · [PDF](https://arxiv.org/pdf/2612.43264) |
| 2026-12-27 | **Bits Are Cheap, Dimensions Are Not: Compression Hurts Language Models by Erasing Their Own Signal**<br><sub>Yingwei Song, Kelly Peng, Huanrui Yang</sub> | [arXiv](https://arxiv.org/abs/2612.43177) · [PDF](https://arxiv.org/pdf/2612.43177) |
| 2026-12-26 | **Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss**<br><sub>Muhammad Imran, Tayyab Rasheed, Carlos Gómez-Rodríguez</sub> | [arXiv](https://arxiv.org/abs/2612.43014) · [PDF](https://arxiv.org/pdf/2612.43014) |
| 2026-12-26 | **PinForge-QuasiQuant: GPU-Native DC-Centered Hadamard Lloyd-Max KV-Cache, Live 4K-16K transformers.Cache, and 36/36-Win Vector Compression**<br><sub>Dico Angelo</sub> | [arXiv](https://arxiv.org/abs/2612.42842) · [PDF](https://arxiv.org/pdf/2612.42842) · [Code](https://github.com/Dicoangelo/pinforge) |
| 2026-12-26 | **Chiral: A 3.5-Bit Mirrored-Coset Format and Microarchitecture for Low-Bit LLM Inference**<br><sub>Yunxiang He, Quanyu Chen, Xin Lou</sub> | [arXiv](https://arxiv.org/abs/2612.42837) · [PDF](https://arxiv.org/pdf/2612.42837) |
| 2026-12-25 | **HuffEdge: A Resource-Efficient FPGA Accelerator for Memory-Bound LLM Inference via Entropy-Aware Quantization and Huffman Coding**<br><sub>Ehsan Shaafi, AmirMahdi Zeighami, Hossein Moghim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42346) · [PDF](https://arxiv.org/pdf/2612.42346) |
| 2026-12-24 | **Visual Grounding and Explainability for Prompt-Driven Radiology Report Generation**<br><sub>Nafisa Islam Rifa</sub> | [arXiv](https://arxiv.org/abs/2612.41567) · [PDF](https://arxiv.org/pdf/2612.41567) |
| 2026-12-24 | **What Does Straight-Through SGD Converge To? Rounded Activations and Quantized Weights**<br><sub>Arian Eamaz</sub> | [arXiv](https://arxiv.org/abs/2612.41547) · [PDF](https://arxiv.org/pdf/2612.41547) |
| 2026-12-24 | **Visual Vital Neurons: A Sparse Neuron Set Maintains Visual Viability in Large Vision-Language Models**<br><sub>Si Chen, Jie Zhao, Jiahe Fan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41491) · [PDF](https://arxiv.org/pdf/2612.41491) · [Code](https://github.com/cs-fisha/openVVNs) |
| 2026-12-24 | **DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization**<br><sub>Zhexuan Gu, Zonglin Yang, Guan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41241) · [PDF](https://arxiv.org/pdf/2612.41241) · [Code](https://huggingface.co/Pi-y) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **454 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training**<br><sub>Yan Bai, Lingrui Mei, Simiao Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.44577) · [PDF](https://arxiv.org/pdf/2612.44577) |
| 2026-12-27 | **You Cannot Distill What You Cannot See: Fast Pre-LLM Visual Token Routing for Multimodal LLMs**<br><sub>Xinqing Li, Shuhao Kang, Tianzhi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43259) · [PDF](https://arxiv.org/pdf/2612.43259) |
| 2026-12-26 | **Associative Memory Mergers for Flexible Visual Token Compression**<br><sub>Ye Liu, Sihan Yang, Ruizhe Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42848) · [PDF](https://arxiv.org/pdf/2612.42848) |
| 2026-12-26 | **S-GAP: Saliency-Stratified Group Alignment via Permutations for Efficient LLM Prefill with N:M Activation Sparsity**<br><sub>Maosen Zhao, Peng Ye, Yaoxin Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42805) · [PDF](https://arxiv.org/pdf/2612.42805) |
| 2026-12-26 | **HyperPrune: Hyperbolic Visual Token Pruning for Efficient Multimodal LLMs**<br><sub>Arnau Barrera-Roy, Àlex Pujol Vidal, Michał Choiński et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42791) · [PDF](https://arxiv.org/pdf/2612.42791) |
| 2026-12-25 | **Don&#x27;t Lose the Reference: Preserving Visual Grounding under Token Compression**<br><sub>Erqi Fang, Xiaoyu Zhang, Hongming Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41930) · [PDF](https://arxiv.org/pdf/2612.41930) |
| 2026-12-25 | **The Speed--Accuracy--Diversity Trilemma in Diffusion Language Models**<br><sub>Rongyao Cai, Tian Zhou, Linxiao Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41707) · [PDF](https://arxiv.org/pdf/2612.41707) |
| 2026-12-24 | **ReBound: Readout-Aware Boundary Pruning for Efficient Mamba Prefill**<br><sub>Apurba Prasad Padhy, Jinhyeok Park, Han Cho et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41482) · [PDF](https://arxiv.org/pdf/2612.41482) |
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models**<br><sub>Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay</sub> | [arXiv](https://arxiv.org/abs/2612.40980) · [PDF](https://arxiv.org/pdf/2612.40980) |
| 2026-12-24 | **PlanePruner: Plane-Guided Visual Token Compression for 3D Spatial Reasoning**<br><sub>Yu Zhou, Yuze He, Mengfei Xia et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40503) · [PDF](https://arxiv.org/pdf/2612.40503) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **913 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **Learn from Your Better Self: On-Policy Recovery for Sparse Language Models**<br><sub>Zhiyi Hong, Yi Yang, Quantong Qiu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45180) · [PDF](https://arxiv.org/pdf/2612.45180) · [Code](https://github.com/ACEEE-1222/sparseOPD) |
| 2026-12-28 | **GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents**<br><sub>Jianlei Chang, Weiyu Guo, Xiangyu Xu</sub> | [arXiv](https://arxiv.org/abs/2612.44628) · [PDF](https://arxiv.org/pdf/2612.44628) |
| 2026-12-28 | **InvFace: Privacy-Preserving Face Recognition using Identity-Distilling Inversion**<br><sub>Yichun Zhou, Yuxi Mi, Jianqing Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44538) · [PDF](https://arxiv.org/pdf/2612.44538) |
| 2026-12-28 | **Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It**<br><sub>Xin Ren, Jun Huang, Yanlang Zheng</sub> | [arXiv](https://arxiv.org/abs/2612.44510) · [PDF](https://arxiv.org/pdf/2612.44510) |
| 2026-12-28 | **d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation**<br><sub>Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44293) · [PDF](https://arxiv.org/pdf/2612.44293) |
| 2026-12-27 | **Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents**<br><sub>Emmanuel A. Olowe, Danial Chitnis</sub> | [arXiv](https://arxiv.org/abs/2612.44020) · [PDF](https://arxiv.org/pdf/2612.44020) |
| 2026-12-27 | **Weight-Generative Distillation for Efficient Semantic Filtering**<br><sub>Zijie Zhao, Ryan Marcus</sub> | [arXiv](https://arxiv.org/abs/2612.43837) · [PDF](https://arxiv.org/pdf/2612.43837) |
| 2026-12-27 | **Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE**<br><sub>Yanzuo Lu, Ronglai Zuo, Shuiyang Mao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43772) · [PDF](https://arxiv.org/pdf/2612.43772) · [Code](https://github.com/mvp-ai-lab/Relay-Forcing) |
| 2026-12-27 | **CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation**<br><sub>Fengyuan Sun, Hui Chen, Ao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43732) · [PDF](https://arxiv.org/pdf/2612.43732) |
| 2026-12-27 | **CroTab: Cross-Rendering Self-Distillation for Robust Table Reasoning**<br><sub>Shenghao Ye, Wang Luo, Yue Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43552) · [PDF](https://arxiv.org/pdf/2612.43552) |
| 2026-12-27 | **Off-Support Geometry of Few-Step Diffusion and Flow Matching**<br><sub>Ziqi Zhao, Chuanzheng Shi, Yu Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43481) · [PDF](https://arxiv.org/pdf/2612.43481) |
| 2026-12-27 | **DRF: Deterministic Residual Flow for Few-Step Pansharpening**<br><sub>Shiqi Cao, Shangqi Deng, Liang-Jian Deng</sub> | [arXiv](https://arxiv.org/abs/2612.43352) · [PDF](https://arxiv.org/pdf/2612.43352) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **321 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **STaR-VL: Capability-Aligned Reinforcement Learning for Visual-Temporal Memory**<br><sub>Chih-Ting Liao, Zhikai Pan, Qinglong Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44164) · [PDF](https://arxiv.org/pdf/2612.44164) |
| 2026-12-26 | **CANest: Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference**<br><sub>Yanqi Zhang, Xindian Ma, Peng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42694) · [PDF](https://arxiv.org/pdf/2612.42694) |
| 2026-12-25 | **GeoExperts: Scaling Global Geocoding with Region-Aware LoRA Experts**<br><sub>Modi Jin, Chenyu Ge, Boyuan Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41775) · [PDF](https://arxiv.org/pdf/2612.41775) |
| 2026-12-25 | **Just Look at the Weights: Auditing LoRA Adapters Without Running the Model**<br><sub>Yosef Sokol</sub> | [arXiv](https://arxiv.org/abs/2612.41691) · [PDF](https://arxiv.org/pdf/2612.41691) |
| 2026-12-24 | **Visual Grounding and Explainability for Prompt-Driven Radiology Report Generation**<br><sub>Nafisa Islam Rifa</sub> | [arXiv](https://arxiv.org/abs/2612.41567) · [PDF](https://arxiv.org/pdf/2612.41567) |
| 2026-12-24 | **DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos**<br><sub>Shengrong Gu, Peiyan Guan, Yequan Bie et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41409) · [PDF](https://arxiv.org/pdf/2612.41409) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-24 | **UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs**<br><sub>Zihao He, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2612.40750) · [PDF](https://arxiv.org/pdf/2612.40750) · [Code](https://github.com/RedRoman/unilatent) |
| 2026-12-23 | **Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression**<br><sub>Nihao Niu, Muyun Wu, Jingyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38367) · [PDF](https://arxiv.org/pdf/2612.38367) |
| 2026-12-22 | **Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training**<br><sub>Andrea Miele, Riccardo Tripodi, Robin Faro et al.</sub> | [arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) |
| 2026-12-22 | **Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing**<br><sub>Qingyu Li, Lichao Mou</sub> | [arXiv](https://arxiv.org/abs/2612.36568) · [PDF](https://arxiv.org/pdf/2612.36568) |
| 2026-12-22 | **Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models**<br><sub>Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.36063) · [PDF](https://arxiv.org/pdf/2612.36063) · [Code](https://github.com/AikyamLab/priorflat) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **550 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **Learn from Your Better Self: On-Policy Recovery for Sparse Language Models**<br><sub>Zhiyi Hong, Yi Yang, Quantong Qiu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.45180) · [PDF](https://arxiv.org/pdf/2612.45180) · [Code](https://github.com/ACEEE-1222/sparseOPD) |
| 2026-12-28 | **Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving**<br><sub>Reza Sajjadinasab, Xiteng Yao, Martin Herbordt</sub> | [arXiv](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137) |
| 2026-12-28 | **Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents**<br><sub>Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal</sub> | [arXiv](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916) |
| 2026-12-28 | **Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention**<br><sub>Rohun Agrawal, Hongfei Zhang, Venkata Anoop Suhas Kumar Morisetty et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44477) · [PDF](https://arxiv.org/pdf/2612.44477) |
| 2026-12-28 | **mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx**<br><sub>Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44181) · [PDF](https://arxiv.org/pdf/2612.44181) |
| 2026-12-27 | **YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention**<br><sub>YuLan Hybrid Team</sub> | [arXiv](https://arxiv.org/abs/2612.43935) · [PDF](https://arxiv.org/pdf/2612.43935) · [Code](https://github.com/RUCAIBox/YuLan-Hybrid) |
| 2026-12-27 | **ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation**<br><sub>Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43692) · [PDF](https://arxiv.org/pdf/2612.43692) |
| 2026-12-27 | **You Can&#x27;t Read My Mind: Non-interactive Secure Autoregressive LLM Inference**<br><sub>Jiahao Zhong, Xiangning Wang, Linru Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43682) · [PDF](https://arxiv.org/pdf/2612.43682) |
| 2026-12-27 | **FastLoop: Accelerating Inference of Looped Language Models**<br><sub>David Berghaus, Rafet Sifa, Volkan Cevher et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43564) · [PDF](https://arxiv.org/pdf/2612.43564) · [Code](https://github.com/David-Berghaus/fastloop) |
| 2026-12-27 | **Learning to Correct Attention Output for Key-Value Cache Merging**<br><sub>Yiping Ji, Jiahao Zhang, Anton van den Hengel et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43487) · [PDF](https://arxiv.org/pdf/2612.43487) |
| 2026-12-27 | **Shallow-Recompute, Deep-Offload: The Telescoping Value Law and Contiguous Split Architecture for Multi-Tier LLM Prefix Caching**<br><sub>Yuyang Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.43473) · [PDF](https://arxiv.org/pdf/2612.43473) · [Code](https://github.com/OdeenChang/multitier-prefix-cache) |
| 2026-12-26 | **TLK-Edit: Efficient Ultra-Resolution Video Editing Beyond Training Resolution**<br><sub>Ziyang Mai, Yijun Li, Yifan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43007) · [PDF](https://arxiv.org/pdf/2612.43007) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **310 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search**<br><sub>Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez</sub> | [arXiv](https://arxiv.org/abs/2612.44936) · [PDF](https://arxiv.org/pdf/2612.44936) |
| 2026-12-28 | **When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling**<br><sub>Jiahao Yuan, Ziyang Wang, Chunhang Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44885) · [PDF](https://arxiv.org/pdf/2612.44885) |
| 2026-12-28 | **LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex**<br><sub>Haoxing Chen, Kun Chen, Xueyi Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44721) · [PDF](https://arxiv.org/pdf/2612.44721) |
| 2026-12-28 | **Gumbo: Gumbel Optimized High-Temperature Speculative Sampling**<br><sub>Jonah Wonkyu Yi, Daniel Y. Fu, Yu-Xiang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.44440) · [PDF](https://arxiv.org/pdf/2612.44440) |
| 2026-12-28 | **d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation**<br><sub>Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44293) · [PDF](https://arxiv.org/pdf/2612.44293) |
| 2026-12-26 | **ReferAnything: Free-form Visual Grounding with Latent Reasoning and Parallel Decoding**<br><sub>Yi Pan, Tianyi Gao, Chuyi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42564) · [PDF](https://arxiv.org/pdf/2612.42564) |
| 2026-12-25 | **ResiSpec-CIM: Co-Designing SRAM Compute-in-Memory and 3D Near-Memory Processing for Speculative Inference of Hybrid Linear-Attention and Fine-Grained MoE LLMs**<br><sub>Zukang Xu, Xing Hu, Jiangyong Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42243) · [PDF](https://arxiv.org/pdf/2612.42243) · [Code](https://github.com/xzktx003/ResiSpec-CIM) |
| 2026-12-25 | **Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models**<br><sub>Mingyu Cao, Liang He, Lingfei Qian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41959) · [PDF](https://arxiv.org/pdf/2612.41959) · [Code](https://github.com/duterscmy/TELL) |
| 2026-12-25 | **SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion**<br><sub>Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41851) · [PDF](https://arxiv.org/pdf/2612.41851) |
| 2026-12-25 | **Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models**<br><sub>Chiwun Yang, Xiaoyu Li</sub> | [arXiv](https://arxiv.org/abs/2612.41789) · [PDF](https://arxiv.org/pdf/2612.41789) |
| 2026-12-24 | **TorchSpec: A Framework for Disaggregated Speculative Decode Training**<br><sub>Yubo Wang, Yinghui Liu, Qingyang Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) |
| 2026-12-24 | **PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs**<br><sub>Ahmet Emin Yetkin, Huang Zijun, Li Jinxi</sub> | [arXiv](https://arxiv.org/abs/2612.40521) · [PDF](https://arxiv.org/pdf/2612.40521) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **590 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving**<br><sub>Reza Sajjadinasab, Xiteng Yao, Martin Herbordt</sub> | [arXiv](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137) |
| 2026-12-28 | **Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents**<br><sub>Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal</sub> | [arXiv](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916) |
| 2026-12-28 | **Efficient Serving of LLM Agents on MoE Models**<br><sub>Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44757) · [PDF](https://arxiv.org/pdf/2612.44757) |
| 2026-12-28 | **mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx**<br><sub>Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44181) · [PDF](https://arxiv.org/pdf/2612.44181) |
| 2026-12-27 | **Shallow-Recompute, Deep-Offload: The Telescoping Value Law and Contiguous Split Architecture for Multi-Tier LLM Prefix Caching**<br><sub>Yuyang Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.43473) · [PDF](https://arxiv.org/pdf/2612.43473) · [Code](https://github.com/OdeenChang/multitier-prefix-cache) |
| 2026-12-27 | **FreeInference: Serving Agents, with Agents, for Free**<br><sub>Muxin Tian, William Nixon, Akira van de Groenendaal et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43282) · [PDF](https://arxiv.org/pdf/2612.43282) |
| 2026-12-25 | **Hardware Cliffs and the Limits of State Exposure: Serving Multi-Turn LLM Agents under Connect-and-Manage Power Envelopes**<br><sub>Jiaheng Huang, Dingfeng Wang, Huck Boon Soon</sub> | [arXiv](https://arxiv.org/abs/2612.42181) · [PDF](https://arxiv.org/pdf/2612.42181) |
| 2026-12-25 | **Minimizing Queueing Externality for Prefill Routing in Disaggregated LLM Serving**<br><sub>Zhenzheng Li, Lianchen Jia, Shaoyuan Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41966) · [PDF](https://arxiv.org/pdf/2612.41966) |
| 2026-12-25 | **InvisiViT: Disaggregated VLM Pretraining at Near-LLM Speed**<br><sub>Fan Zhang, Yuheng He, Shaoxun Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41953) · [PDF](https://arxiv.org/pdf/2612.41953) |
| 2026-12-25 | **Who Moved My Decode Memory? Recovering Lost KV Cache in Disaggregated LLM Serving**<br><sub>Qize Yang, Siran Liu, Donghua Jiang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41918) · [PDF](https://arxiv.org/pdf/2612.41918) |
| 2026-12-25 | **Beyond the PCIe Bottleneck: Attaching a KV Cache Memory Pool to the Scale-Up Fabric**<br><sub>Yuxiang Wang, Zhongliang Zhou, Yueji Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41702) · [PDF](https://arxiv.org/pdf/2612.41702) |
| 2026-12-25 | **Batch-Invariant LLM Serving by Fixing the Reduction Order in GPU Kernels**<br><sub>Seongyeon Park, Sebastian Burckhardt, Tyler Sorensen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41668) · [PDF](https://arxiv.org/pdf/2612.41668) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **248 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-28 | **Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation**<br><sub>Hong Cuong Nguyen</sub> | [arXiv](https://arxiv.org/abs/2612.44461) · [PDF](https://arxiv.org/pdf/2612.44461) |
| 2026-12-28 | **When Local Matches Conflict: Rethinking Feature Reuse in Diffusion Style Transfer**<br><sub>Zihan Li, Jiahao Kong, Zhihan Ren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.44455) · [PDF](https://arxiv.org/pdf/2612.44455) · [Code](https://github.com/zli147783/C-2Style) |
| 2026-12-27 | **CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation**<br><sub>Fengyuan Sun, Hui Chen, Ao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43732) · [PDF](https://arxiv.org/pdf/2612.43732) |
| 2026-12-27 | **ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation**<br><sub>Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43692) · [PDF](https://arxiv.org/pdf/2612.43692) |
| 2026-12-27 | **RFlash: Fast and Effective Visual Rewards via Parallel Question Answering**<br><sub>Fukang Li, Kaibo Wang, Yihong Luo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43191) · [PDF](https://arxiv.org/pdf/2612.43191) |
| 2026-12-25 | **SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion**<br><sub>Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41851) · [PDF](https://arxiv.org/pdf/2612.41851) |
| 2026-12-25 | **Cross-Channel Resource Sharing for Diffusion LLM Inference on GPU-PNM Systems**<br><sub>Tenghao Zhao, Linye Wei, Weikai Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41744) · [PDF](https://arxiv.org/pdf/2612.41744) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |
| 2026-12-24 | **ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution**<br><sub>Alessio Spagnoletti, Yanhao Li, Pablo Arias et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41152) · [PDF](https://arxiv.org/pdf/2612.41152) |
| 2026-12-23 | **StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render**<br><sub>Yanzuo Lu, Tian Ye, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39090) · [PDF](https://arxiv.org/pdf/2612.39090) |
| 2026-12-23 | **TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching**<br><sub>Hanxiao Sun, Mingxin Yang, Zebin He et al.</sub> | [arXiv](https://arxiv.org/abs/2612.39026) · [PDF](https://arxiv.org/pdf/2612.39026) |
| 2026-12-23 | **CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation**<br><sub>Jinshan Liu, Zhuofan Xia, Chang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.38695) · [PDF](https://arxiv.org/pdf/2612.38695) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **472 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-27 | **Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE**<br><sub>Yanzuo Lu, Ronglai Zuo, Shuiyang Mao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43772) · [PDF](https://arxiv.org/pdf/2612.43772) · [Code](https://github.com/mvp-ai-lab/Relay-Forcing) |
| 2026-12-27 | **ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation**<br><sub>Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43692) · [PDF](https://arxiv.org/pdf/2612.43692) |
| 2026-12-26 | **TLK-Edit: Efficient Ultra-Resolution Video Editing Beyond Training Resolution**<br><sub>Ziyang Mai, Yijun Li, Yifan Gong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.43007) · [PDF](https://arxiv.org/pdf/2612.43007) |
| 2026-12-25 | **TerraWeld: Persistent 3D Worlds from Imperfect Generated Views**<br><sub>Yuning Gong, Chenjie Cao, Tengfei Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42213) · [PDF](https://arxiv.org/pdf/2612.42213) |
| 2026-12-25 | **SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation**<br><sub>Jia Li, Xiaomeng Fu</sub> | [arXiv](https://arxiv.org/abs/2612.42023) · [PDF](https://arxiv.org/pdf/2612.42023) |
| 2026-12-25 | **Chiaro: Decoupled Style Flow via Pre-RoPE Attention and Depth Routing for Fast Unified Stylization**<br><sub>Xin Ma, Gengyun Jia, Tien-Tsin Wong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.42013) · [PDF](https://arxiv.org/pdf/2612.42013) |
| 2026-12-25 | **SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion**<br><sub>Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41851) · [PDF](https://arxiv.org/pdf/2612.41851) |
| 2026-12-25 | **StyleSlot: Temporal Slot Separation and Scheduled Anti-CFG Distillation for Style Transfer**<br><sub>Enzo Vega, Rafael Carlos, Diego Espadero</sub> | [arXiv](https://arxiv.org/abs/2612.41771) · [PDF](https://arxiv.org/pdf/2612.41771) |
| 2026-12-25 | **StableCtrl: Residual Optimal Control for One-Step Image Editing**<br><sub>Yuhao Wang, Hongsong Wang</sub> | [arXiv](https://arxiv.org/abs/2612.41722) · [PDF](https://arxiv.org/pdf/2612.41722) |
| 2026-12-24 | **DrivENVS: Generative Novel View Synthesis from Monocular Driving Videos**<br><sub>Phuc D. A. Nguyen, Samin Khan, Ming C. Lin et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41578) · [PDF](https://arxiv.org/pdf/2612.41578) |
| 2026-12-24 | **AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion**<br><sub>Junbo Niu, Zhongyue Shi, Pengyiang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41284) · [PDF](https://arxiv.org/pdf/2612.41284) |
| 2026-12-24 | **HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models**<br><sub>Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) |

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
