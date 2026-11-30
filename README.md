# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-11-30 17:54 CST** · **2142 unique papers** · Newest submission: **2026-11-27**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 343 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 306 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 651 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 226 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 347 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 207 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 371 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 176 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 309 |

## Newly indexed · 2026-11-30

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090**<br><sub>Stephen Chung, Wenyu Du</sub> | [arXiv](https://arxiv.org/abs/2611.37942) · [PDF](https://arxiv.org/pdf/2611.37942) |
| 2026-11-27 | **The Role of Recurrent Memory in Event-Based Vision**<br><sub>Xiao Xiang, Johan Lindqvist, Tim Brockmeyer et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37880) · [PDF](https://arxiv.org/pdf/2611.37880) |
| 2026-11-27 | **Monitoring Activations for Real-Time Detection of Cyber Misuse**<br><sub>Carlo Alfano, Adam Stein, Neil Gollapudi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37857) · [PDF](https://arxiv.org/pdf/2611.37857) |
| 2026-11-27 | **Explanation-Guided Distillation for Human-Aligned LLM-Judges**<br><sub>Pouya M. Ghari, Heinrich Peters, Jialu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37828) · [PDF](https://arxiv.org/pdf/2611.37828) |
| 2026-11-27 | **RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures**<br><sub>Minjae Choi, Seung-gyeom Kim, Sukmin Yun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37751) · [PDF](https://arxiv.org/pdf/2611.37751) |
| 2026-11-27 | **Scaling Engram Inference with Tiered CXL Memory and Cross-Block Execution**<br><sub>Haojia Zhang, Hanzhi Xun, Yang Ou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37738) · [PDF](https://arxiv.org/pdf/2611.37738) |
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **Learning Dual-Continuous-Time Schedules for Diffusion Caching**<br><sub>Ziyu Li, Zhanyang Jin, Yingxin Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37710) · [PDF](https://arxiv.org/pdf/2611.37710) |
| 2026-11-27 | **ServeCast: Predicting LLM Serving Throughput and Latency Across Models from Microbenchmarks**<br><sub>Emilio Incerto, Lishan Yang, Yu Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37708) · [PDF](https://arxiv.org/pdf/2611.37708) · [Code](https://github.com/servecast/servecast) |
| 2026-11-27 | **Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference**<br><sub>Wenxiao Wu, Yukang Feng, Yachen Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37574) · [PDF](https://arxiv.org/pdf/2611.37574) · [Code](https://github.com/Wu-Wenxiao/CCache) |
| 2026-11-27 | **Scaling Laws for LLM Memory Sparsity**<br><sub>Maciej Stefaniak, Romain Lepert, Mart Van Baalen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37471) · [PDF](https://arxiv.org/pdf/2611.37471) |
| 2026-11-27 | **Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning**<br><sub>Md Salman Shamil, Md Adnan Arefeen</sub> | [arXiv](https://arxiv.org/abs/2611.37419) · [PDF](https://arxiv.org/pdf/2611.37419) |
| 2026-11-27 | **Don&#x27;t Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation**<br><sub>Kelvin J. L. Koa, Ziling Liu, Yuncong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37390) · [PDF](https://arxiv.org/pdf/2611.37390) |
| 2026-11-27 | **Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G**<br><sub>Hyeju Shin, Jusung Kang, Gicheol Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37337) · [PDF](https://arxiv.org/pdf/2611.37337) |
| 2026-11-27 | **Shared KV Heads, Sliding Windows, and Vocabulary Size: Measured Memory and Retrieval Trade-offs in LLaMA 7B, Mistral 7B, and Qwen2.5-7B**<br><sub>Kapardhi Kannekanti, Durvankur Chavan, B Tarun Sandilya</sub> | [arXiv](https://arxiv.org/abs/2611.37273) · [PDF](https://arxiv.org/pdf/2611.37273) · [Code](https://github.com/professionaltarun2004/Block-Level-Comparison-of-7B-models) |
| 2026-11-27 | **RoDeL: Role-Decoupled Learning for Context Distillation**<br><sub>Ruiyi Yan, Zhuoyuan Mao, Yugo Murawaki et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37263) · [PDF](https://arxiv.org/pdf/2611.37263) |
| 2026-11-27 | **PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation**<br><sub>Binjie Zhang, Jiahao Tang, Alex Jinpeng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37223) · [PDF](https://arxiv.org/pdf/2611.37223) |
| 2026-11-27 | **CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration**<br><sub>Hongzhe Wu, Junxiang Qiu, Shuo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37217) · [PDF](https://arxiv.org/pdf/2611.37217) |
| 2026-11-27 | **The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning**<br><sub>Yuyang Zhang, Baosong Fan</sub> | [arXiv](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140) · [Code](https://github.com/OdeenChang/zhike-eval-audit) |
| 2026-11-27 | **Localizing and Fixing the Instability of Hadamard Rotations on 4-bit Vision Transformers**<br><sub>Keshan Yang, Xiaowen Duan, Zelin Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37100) · [PDF](https://arxiv.org/pdf/2611.37100) · [Code](https://github.com/kohillyang/SGHAQuant) |

[View all 60 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **343 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures**<br><sub>Minjae Choi, Seung-gyeom Kim, Sukmin Yun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37751) · [PDF](https://arxiv.org/pdf/2611.37751) |
| 2026-11-27 | **The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning**<br><sub>Yuyang Zhang, Baosong Fan</sub> | [arXiv](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140) · [Code](https://github.com/OdeenChang/zhike-eval-audit) |
| 2026-11-27 | **Localizing and Fixing the Instability of Hadamard Rotations on 4-bit Vision Transformers**<br><sub>Keshan Yang, Xiaowen Duan, Zelin Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37100) · [PDF](https://arxiv.org/pdf/2611.37100) · [Code](https://github.com/kohillyang/SGHAQuant) |
| 2026-11-27 | **WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs**<br><sub>Zedong Liu, Xinyang Ma, Man Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36893) · [PDF](https://arxiv.org/pdf/2611.36893) |
| 2026-11-26 | **Diff4Diff: Differential Activation Quantization for Diffusion Transformers**<br><sub>Philippe Bich, Chiara Boretti, Hyun-Min Chang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36272) · [PDF](https://arxiv.org/pdf/2611.36272) · [Code](https://github.com/huawei-csl/MACaQ) |
| 2026-11-26 | **CommitQuant: Commitment-Aware Quantization for Multimodal Diffusion Language Models**<br><sub>Jaehyuk Yeon, Donghyun Lee, Zhuowei Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35760) · [PDF](https://arxiv.org/pdf/2611.35760) |
| 2026-11-26 | **Closed-Form Fisher-Guided Compression-Rate Allocation for Large Language Models**<br><sub>Hai-Long Nguyen, Sebastiaan B. H. C. Hofstee, Trung Thanh Nguyen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35589) · [PDF](https://arxiv.org/pdf/2611.35589) |
| 2026-11-25 | **ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion**<br><sub>Yingwei Song, Tony Zhu, Kelly Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35314) · [PDF](https://arxiv.org/pdf/2611.35314) · [Code](https://github.com/wrencanfly/ZenAttention) |
| 2026-11-25 | **A Differential Computing Accelerator for LLM Inference Leveraging Bit-Slice Transition Sparsity**<br><sub>Yifan Wang, Zetao Guo, You Xiao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34630) · [PDF](https://arxiv.org/pdf/2611.34630) |
| 2026-11-25 | **Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes**<br><sub>Hoonki Lee, Haechan Shin, Hyuntaek Jung et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34402) · [PDF](https://arxiv.org/pdf/2611.34402) · [Code](https://github.com/hoonki2002/Any-Rate) |
| 2026-11-24 | **JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention**<br><sub>Yulun Wu, Zihan Min, Minshen Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33268) · [PDF](https://arxiv.org/pdf/2611.33268) |
| 2026-11-24 | **Shifter Quantization: Compact Representations for Native Integer Computation**<br><sub>Yufeng Huang</sub> | [arXiv](https://arxiv.org/abs/2611.33080) · [PDF](https://arxiv.org/pdf/2611.33080) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **306 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **Scaling Laws for LLM Memory Sparsity**<br><sub>Maciej Stefaniak, Romain Lepert, Mart Van Baalen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37471) · [PDF](https://arxiv.org/pdf/2611.37471) |
| 2026-11-27 | **Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning**<br><sub>Md Salman Shamil, Md Adnan Arefeen</sub> | [arXiv](https://arxiv.org/abs/2611.37419) · [PDF](https://arxiv.org/pdf/2611.37419) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |
| 2026-11-26 | **Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models**<br><sub>Bairui Li, Xinyu Wei, Xuyang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36226) · [PDF](https://arxiv.org/pdf/2611.36226) |
| 2026-11-26 | **Beyond Heuristics: Learning to Compress Visual Tokens for Video Large Language Models**<br><sub>Xiao Zhang, Wang Zeng, Sheng Jin et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36139) · [PDF](https://arxiv.org/pdf/2611.36139) · [Code](https://github.com/xiaozhang79/COMPACT) |
| 2026-11-26 | **TriDiT: Accelerating Video Editing via Dynamic Source Token Compression**<br><sub>Han Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2611.35927) · [PDF](https://arxiv.org/pdf/2611.35927) · [Code](https://github.com/Kimberley2006/TriDiT) |
| 2026-11-26 | **Closed-Form Fisher-Guided Compression-Rate Allocation for Large Language Models**<br><sub>Hai-Long Nguyen, Sebastiaan B. H. C. Hofstee, Trung Thanh Nguyen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35589) · [PDF](https://arxiv.org/pdf/2611.35589) |
| 2026-11-25 | **SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator**<br><sub>Xiang Li, Hongyu Zhou, Ya-Li Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34750) · [PDF](https://arxiv.org/pdf/2611.34750) |
| 2026-11-25 | **A Differential Computing Accelerator for LLM Inference Leveraging Bit-Slice Transition Sparsity**<br><sub>Yifan Wang, Zetao Guo, You Xiao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34630) · [PDF](https://arxiv.org/pdf/2611.34630) |
| 2026-11-25 | **PURA: Video Token Pruning via Unified Spatiotemporal Redundancy Assessment**<br><sub>Yuyao Sun, Hongli Yuan, Shuang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34521) · [PDF](https://arxiv.org/pdf/2611.34521) |
| 2026-11-25 | **SPARC: Geometry-Guided Attention Pruning for Long-Horizon Camera-Controlled Video Generation**<br><sub>Zesong Yang, Weikai Chen, Liyuan Cui et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34064) · [PDF](https://arxiv.org/pdf/2611.34064) |
| 2026-11-24 | **Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent**<br><sub>Sergei Koltcov, Vera Ignatenko, Anton Surkov et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33426) · [PDF](https://arxiv.org/pdf/2611.33426) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **651 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **Explanation-Guided Distillation for Human-Aligned LLM-Judges**<br><sub>Pouya M. Ghari, Heinrich Peters, Jialu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37828) · [PDF](https://arxiv.org/pdf/2611.37828) |
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **Don&#x27;t Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation**<br><sub>Kelvin J. L. Koa, Ziling Liu, Yuncong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37390) · [PDF](https://arxiv.org/pdf/2611.37390) |
| 2026-11-27 | **RoDeL: Role-Decoupled Learning for Context Distillation**<br><sub>Ruiyi Yan, Zhuoyuan Mao, Yugo Murawaki et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37263) · [PDF](https://arxiv.org/pdf/2611.37263) |
| 2026-11-27 | **PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation**<br><sub>Binjie Zhang, Jiahao Tang, Alex Jinpeng Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37223) · [PDF](https://arxiv.org/pdf/2611.37223) |
| 2026-11-27 | **Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning**<br><sub>Zinuo Li, Yongxin Guo, Xin Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36990) · [PDF](https://arxiv.org/pdf/2611.36990) |
| 2026-11-26 | **Ternix: Learning and Deploying Ternary Language Models with Shared Scaling**<br><sub>Guoxiang Xu, Guozhen Ji, Qi Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36480) · [PDF](https://arxiv.org/pdf/2611.36480) |
| 2026-11-26 | **Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models**<br><sub>Bairui Li, Xinyu Wei, Xuyang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36226) · [PDF](https://arxiv.org/pdf/2611.36226) |
| 2026-11-26 | **TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models**<br><sub>Tianyu Peng, Yingzhuo Deng, Jiajun Zhang</sub> | [arXiv](https://arxiv.org/abs/2611.36091) · [PDF](https://arxiv.org/pdf/2611.36091) |
| 2026-11-26 | **On-Policy Self-Distillation Does Not Require Verified Privileged Information**<br><sub>Gorjan Radevski, Kiril Gashteovski, Sascha Saralajew et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35936) · [PDF](https://arxiv.org/pdf/2611.35936) |
| 2026-11-26 | **Gradient Orthogonalization: Optimality Thresholds and One-Step Gain Gaps**<br><sub>Sixian Zeng</sub> | [arXiv](https://arxiv.org/abs/2611.35745) · [PDF](https://arxiv.org/pdf/2611.35745) |
| 2026-11-26 | **What to Practice and What to Trust: An Empirical Study of Data Choices in Text-to-Image Distillation**<br><sub>Zhao Wang, Chenghao Liu, Junxiang Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35665) · [PDF](https://arxiv.org/pdf/2611.35665) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **226 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning**<br><sub>Yuyang Zhang, Baosong Fan</sub> | [arXiv](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140) · [Code](https://github.com/OdeenChang/zhike-eval-audit) |
| 2026-11-27 | **Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models**<br><sub>Tianle Cao, Anran Li, Hua Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37057) · [PDF](https://arxiv.org/pdf/2611.37057) |
| 2026-11-26 | **Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE**<br><sub>Fuli Qiao, Mehrdad Mahdavi</sub> | [arXiv](https://arxiv.org/abs/2611.36481) · [PDF](https://arxiv.org/pdf/2611.36481) |
| 2026-11-26 | **LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared**<br><sub>Weiyue Li, Yiyang Zhang, Gabriel Azpitarte et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35640) · [PDF](https://arxiv.org/pdf/2611.35640) |
| 2026-11-26 | **Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search**<br><sub>Yuefeng Xu, Jun Yu</sub> | [arXiv](https://arxiv.org/abs/2611.35558) · [PDF](https://arxiv.org/pdf/2611.35558) |
| 2026-11-25 | **How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers**<br><sub>Georgii Kliukovkin</sub> | [arXiv](https://arxiv.org/abs/2611.35270) · [PDF](https://arxiv.org/pdf/2611.35270) · [Code](https://github.com/kliukovkin/multi-lora-serving-evaluation-study) |
| 2026-11-25 | **Looped Models are Fast Multi-Token Predictors**<br><sub>Ayhan Suleymanzade, Sean McLeish, Sehoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33896) · [PDF](https://arxiv.org/pdf/2611.33896) |
| 2026-11-24 | **LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training**<br><sub>Hanzhen Wang, Jiaming Xu, Guohao Dai</sub> | [arXiv](https://arxiv.org/abs/2611.33004) · [PDF](https://arxiv.org/pdf/2611.33004) |
| 2026-11-24 | **Scaling Laws of Ensemble Uncertainty in Language Models**<br><sub>Siamak Ravanbakhsh, David Nitchi, Khang Ngo</sub> | [arXiv](https://arxiv.org/abs/2611.32801) · [PDF](https://arxiv.org/pdf/2611.32801) |
| 2026-11-24 | **Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking**<br><sub>Maria-Emilia Grigore, Stelian Spînu</sub> | [arXiv](https://arxiv.org/abs/2611.32383) · [PDF](https://arxiv.org/pdf/2611.32383) · [Code](https://github.com/MerryWex/character-consistency-visual-storytelling) |
| 2026-11-24 | **LIBRA: Runtime Co-Tuning of Batch Size and Parallelism for Time-Efficient LLM Training**<br><sub>Shengkai Lyu, Hairui Zhao, Daran Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.32008) · [PDF](https://arxiv.org/pdf/2611.32008) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **347 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **The Role of Recurrent Memory in Event-Based Vision**<br><sub>Xiao Xiang, Johan Lindqvist, Tim Brockmeyer et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37880) · [PDF](https://arxiv.org/pdf/2611.37880) |
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning**<br><sub>Md Salman Shamil, Md Adnan Arefeen</sub> | [arXiv](https://arxiv.org/abs/2611.37419) · [PDF](https://arxiv.org/pdf/2611.37419) |
| 2026-11-27 | **Shared KV Heads, Sliding Windows, and Vocabulary Size: Measured Memory and Retrieval Trade-offs in LLaMA 7B, Mistral 7B, and Qwen2.5-7B**<br><sub>Kapardhi Kannekanti, Durvankur Chavan, B Tarun Sandilya</sub> | [arXiv](https://arxiv.org/abs/2611.37273) · [PDF](https://arxiv.org/pdf/2611.37273) · [Code](https://github.com/professionaltarun2004/Block-Level-Comparison-of-7B-models) |
| 2026-11-27 | **WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs**<br><sub>Zedong Liu, Xinyang Ma, Man Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36893) · [PDF](https://arxiv.org/pdf/2611.36893) |
| 2026-11-26 | **EviCastKV: Query-Conditioned Multimodal KV Cache Compression**<br><sub>Arup Kumar Sarker, Mills Staylor, Aymen Alsaadi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36649) · [PDF](https://arxiv.org/pdf/2611.36649) |
| 2026-11-26 | **ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent**<br><sub>Jiahao Lu, Shicheng Fang, Jiajun Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36517) · [PDF](https://arxiv.org/pdf/2611.36517) |
| 2026-11-26 | **KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG**<br><sub>Shizhuo Zhang, Nuowen Kan, Chenglin Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36349) · [PDF](https://arxiv.org/pdf/2611.36349) |
| 2026-11-26 | **TriDiT: Accelerating Video Editing via Dynamic Source Token Compression**<br><sub>Han Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2611.35927) · [PDF](https://arxiv.org/pdf/2611.35927) · [Code](https://github.com/Kimberley2006/TriDiT) |
| 2026-11-26 | **TokenSimV3: Full-Stack Simulation for Agentic LLM Serving and Hardware-Software Co-Design**<br><sub>Zhuohang Bian, Songhan Huang, Zhuoran Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35704) · [PDF](https://arxiv.org/pdf/2611.35704) · [Code](https://github.com/pku-lemonade/TokenSim) |
| 2026-11-26 | **TaRo: Temporal Reuse of Top-Ranked KV Cache Entries for Efficient Streaming Video-Language Models**<br><sub>Soomin Lee, Omkar Prabhune, Arghadip Das et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35568) · [PDF](https://arxiv.org/pdf/2611.35568) |
| 2026-11-25 | **ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion**<br><sub>Yingwei Song, Tony Zhu, Kelly Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35314) · [PDF](https://arxiv.org/pdf/2611.35314) · [Code](https://github.com/wrencanfly/ZenAttention) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **207 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |
| 2026-11-26 | **Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning**<br><sub>Ali Khoramfar, Mohammad Mahdi Salmani-Zarchi, Mohammad Javad Dousti et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36166) · [PDF](https://arxiv.org/pdf/2611.36166) |
| 2026-11-25 | **Asymmetric Speculative Decoding: Unlocking In-Context Learning in Draft Models**<br><sub>Guang Huang, Zeyi Wen</sub> | [arXiv](https://arxiv.org/abs/2611.34010) · [PDF](https://arxiv.org/pdf/2611.34010) |
| 2026-11-25 | **Looped Models are Fast Multi-Token Predictors**<br><sub>Ayhan Suleymanzade, Sean McLeish, Sehoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33896) · [PDF](https://arxiv.org/pdf/2611.33896) |
| 2026-11-25 | **ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models**<br><sub>Jingen Qu, Xi Chen, Yingbo Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33761) · [PDF](https://arxiv.org/pdf/2611.33761) |
| 2026-11-24 | **Draft Calibration for Speculative Decoding: Accelerating LLM Serving by Matching Draft and Target Distributions**<br><sub>Yuxing Liu, Wei Zuo, Walid Krichene et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33111) · [PDF](https://arxiv.org/pdf/2611.33111) |
| 2026-11-24 | **LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training**<br><sub>Hanzhen Wang, Jiaming Xu, Guohao Dai</sub> | [arXiv](https://arxiv.org/abs/2611.33004) · [PDF](https://arxiv.org/pdf/2611.33004) |
| 2026-11-24 | **Pando: Noise-Coupled Parallel Draft Trees for Efficient Edge Speculative Decoding**<br><sub>Joren Dumoulin, Hyoukjun Kwon, Subhankar Pal et al.</sub> | [arXiv](https://arxiv.org/abs/2611.32269) · [PDF](https://arxiv.org/pdf/2611.32269) |
| 2026-11-24 | **How Much Dependency Can a Marginal Rule See? Total Correlation in Diffusion LM Parallel Decoding**<br><sub>Dovud Asadov, Rustambek Urokov, Qobiljon Toshnazarov et al.</sub> | [arXiv](https://arxiv.org/abs/2611.31990) · [PDF](https://arxiv.org/pdf/2611.31990) · [Code](https://github.com/DovudAsadov/dllm-total-correlation) |
| 2026-11-23 | **Wavefront: Low-Rank Drafting with Parallel Causal Refinement for Speculative Decoding**<br><sub>Huy Huu Nguyen, Xin Huang</sub> | [arXiv](https://arxiv.org/abs/2611.31638) · [PDF](https://arxiv.org/pdf/2611.31638) |
| 2026-11-23 | **Self-Upgrading Embodied Agents**<br><sub>Jiajun Fan, Neil He, Qinglong Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.31117) · [PDF](https://arxiv.org/pdf/2611.31117) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **371 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090**<br><sub>Stephen Chung, Wenyu Du</sub> | [arXiv](https://arxiv.org/abs/2611.37942) · [PDF](https://arxiv.org/pdf/2611.37942) |
| 2026-11-27 | **Monitoring Activations for Real-Time Detection of Cyber Misuse**<br><sub>Carlo Alfano, Adam Stein, Neil Gollapudi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37857) · [PDF](https://arxiv.org/pdf/2611.37857) |
| 2026-11-27 | **Scaling Engram Inference with Tiered CXL Memory and Cross-Block Execution**<br><sub>Haojia Zhang, Hanzhi Xun, Yang Ou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37738) · [PDF](https://arxiv.org/pdf/2611.37738) |
| 2026-11-27 | **ServeCast: Predicting LLM Serving Throughput and Latency Across Models from Microbenchmarks**<br><sub>Emilio Incerto, Lishan Yang, Yu Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37708) · [PDF](https://arxiv.org/pdf/2611.37708) · [Code](https://github.com/servecast/servecast) |
| 2026-11-27 | **Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G**<br><sub>Hyeju Shin, Jusung Kang, Gicheol Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37337) · [PDF](https://arxiv.org/pdf/2611.37337) |
| 2026-11-27 | **WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs**<br><sub>Zedong Liu, Xinyang Ma, Man Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36893) · [PDF](https://arxiv.org/pdf/2611.36893) |
| 2026-11-27 | **Presage: Server-Aware Configuration and Predictive Scheduling for LLM Agent Serving**<br><sub>Botao Zhu, Xiaoyi Fan, Yifei Zhu</sub> | [arXiv](https://arxiv.org/abs/2611.36851) · [PDF](https://arxiv.org/pdf/2611.36851) |
| 2026-11-27 | **A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents**<br><sub>Taekwon Lee, Kyoungho Jeun, Hyeseong Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36831) · [PDF](https://arxiv.org/pdf/2611.36831) |
| 2026-11-26 | **Mind the Gap: Minimizing Bubbles in Pipeline-Parallel LLM Serving**<br><sub>Youhe Jiang, Yi Xu, Haoran Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36722) · [PDF](https://arxiv.org/pdf/2611.36722) |
| 2026-11-26 | **Ternix: Learning and Deploying Ternary Language Models with Shared Scaling**<br><sub>Guoxiang Xu, Guozhen Ji, Qi Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36480) · [PDF](https://arxiv.org/pdf/2611.36480) |
| 2026-11-26 | **KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG**<br><sub>Shizhuo Zhang, Nuowen Kan, Chenglin Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36349) · [PDF](https://arxiv.org/pdf/2611.36349) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **176 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **Learning Dual-Continuous-Time Schedules for Diffusion Caching**<br><sub>Ziyu Li, Zhanyang Jin, Yingxin Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37710) · [PDF](https://arxiv.org/pdf/2611.37710) |
| 2026-11-27 | **Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference**<br><sub>Wenxiao Wu, Yukang Feng, Yachen Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37574) · [PDF](https://arxiv.org/pdf/2611.37574) · [Code](https://github.com/Wu-Wenxiao/CCache) |
| 2026-11-27 | **CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration**<br><sub>Hongzhe Wu, Junxiang Qiu, Shuo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37217) · [PDF](https://arxiv.org/pdf/2611.37217) |
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |
| 2026-11-26 | **TriDiT: Accelerating Video Editing via Dynamic Source Token Compression**<br><sub>Han Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2611.35927) · [PDF](https://arxiv.org/pdf/2611.35927) · [Code](https://github.com/Kimberley2006/TriDiT) |
| 2026-11-26 | **DeltaStyle: Residual Reuse for Efficient Streaming Video Stylization**<br><sub>Naoto Nishida</sub> | [arXiv](https://arxiv.org/abs/2611.35664) · [PDF](https://arxiv.org/pdf/2611.35664) |
| 2026-11-25 | **ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion**<br><sub>Yingwei Song, Tony Zhu, Kelly Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35314) · [PDF](https://arxiv.org/pdf/2611.35314) · [Code](https://github.com/wrencanfly/ZenAttention) |
| 2026-11-25 | **LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE**<br><sub>Jiachen An, Sijie Zhao, Le Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34912) · [PDF](https://arxiv.org/pdf/2611.34912) · [Code](https://github.com/MeiGen-AI/LiveVAE) |
| 2026-11-25 | **TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration**<br><sub>Lei Tang, Baoquan Zhang, Yakun Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34261) · [PDF](https://arxiv.org/pdf/2611.34261) |
| 2026-11-25 | **Understanding Diffusion Acceleration: Methods, Trade-Offs, and Open Questions**<br><sub>Xiaofeng Mao, Fu-yun Wang, Le Zhuo et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34056) · [PDF](https://arxiv.org/pdf/2611.34056) |
| 2026-11-25 | **FasterGRN: Reducing the Refinement Redundancy for Accelerating Generative Refinement Networks**<br><sub>Ziqian Zhang, Pengcheng Wang, Yulong Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33982) · [PDF](https://arxiv.org/pdf/2611.33982) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **309 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference**<br><sub>Wenxiao Wu, Yukang Feng, Yachen Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37574) · [PDF](https://arxiv.org/pdf/2611.37574) · [Code](https://github.com/Wu-Wenxiao/CCache) |
| 2026-11-27 | **CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration**<br><sub>Hongzhe Wu, Junxiang Qiu, Shuo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37217) · [PDF](https://arxiv.org/pdf/2611.37217) |
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **What to Practice and What to Trust: An Empirical Study of Data Choices in Text-to-Image Distillation**<br><sub>Zhao Wang, Chenghao Liu, Junxiang Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35665) · [PDF](https://arxiv.org/pdf/2611.35665) |
| 2026-11-26 | **IndoorMem: Floorplan as Spatial Scaffold for Consistent Indoor Video Worlds**<br><sub>Jia Li, Yihang Chen, Han Yan et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35610) · [PDF](https://arxiv.org/pdf/2611.35610) |
| 2026-11-25 | **ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion**<br><sub>Yingwei Song, Tony Zhu, Kelly Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35314) · [PDF](https://arxiv.org/pdf/2611.35314) · [Code](https://github.com/wrencanfly/ZenAttention) |
| 2026-11-25 | **L2P-DMD: Latent-Space Supervision for Distilling Few-Step Pixel Diffusion**<br><sub>Zongze Wu, Nicholas Kolkin, Xianbang Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35112) · [PDF](https://arxiv.org/pdf/2611.35112) |
| 2026-11-25 | **LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies**<br><sub>Yipengjing Sun, Chenyang Wang, Boyao Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34940) · [PDF](https://arxiv.org/pdf/2611.34940) |
| 2026-11-25 | **LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE**<br><sub>Jiachen An, Sijie Zhao, Le Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34912) · [PDF](https://arxiv.org/pdf/2611.34912) · [Code](https://github.com/MeiGen-AI/LiveVAE) |
| 2026-11-25 | **Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation**<br><sub>Shaoteng Liu, Shuai Yang, Wei Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34907) · [PDF](https://arxiv.org/pdf/2611.34907) |
| 2026-11-25 | **Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics**<br><sub>Chengzhi Zhao, Juelin Li, Zhennan Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.34644) · [PDF](https://arxiv.org/pdf/2611.34644) |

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
