# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-21 15:18 CST** · **2848 unique papers** · Newest submission: **2026-12-18**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 427 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 414 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 829 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 297 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 481 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 271 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 525 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 226 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 437 |

## Newly indexed · 2026-12-21

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding**<br><sub>Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31275) · [PDF](https://arxiv.org/pdf/2612.31275) · [Code](https://github.com/Czzzk/QuotaAccept) |
| 2026-12-18 | **LARVAE: Lightweight Aligned Residual Variational Autoencoders**<br><sub>Levon Papikyan, Elliot Lichtman, Awni Altabaa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31244) · [PDF](https://arxiv.org/pdf/2612.31244) · [Code](https://github.com/LevonnPapikyan/adapter-residual-vae) |
| 2026-12-18 | **Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator**<br><sub>Muhammad Ahmad, Khurram Usman Mazher, Taimur Ahmad et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31117) · [PDF](https://arxiv.org/pdf/2612.31117) |
| 2026-12-18 | **Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving**<br><sub>Jaeyeong Park, Changjo Lee, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31105) · [PDF](https://arxiv.org/pdf/2612.31105) |
| 2026-12-18 | **Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference**<br><sub>Changjo Lee, Suhwan Kim, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31103) · [PDF](https://arxiv.org/pdf/2612.31103) |
| 2026-12-18 | **GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text**<br><sub>Fina Polat, Ilaria Tiddi, Paul Groth</sub> | [arXiv](https://arxiv.org/abs/2612.31092) · [PDF](https://arxiv.org/pdf/2612.31092) |
| 2026-12-18 | **One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes**<br><sub>Wenliang Zhong, Qi Li, Kushal Kumar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31084) · [PDF](https://arxiv.org/pdf/2612.31084) |
| 2026-12-18 | **Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning**<br><sub>Haosheng Chen, Yun Hua, Xiangfeng Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31065) · [PDF](https://arxiv.org/pdf/2612.31065) |
| 2026-12-18 | **EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding**<br><sub>Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani</sub> | [arXiv](https://arxiv.org/abs/2612.30841) · [PDF](https://arxiv.org/pdf/2612.30841) |
| 2026-12-18 | **Obligo: Serving Hybrid LLM Agents via Recovery Obligations**<br><sub>Shanfeng Huang, Zhou Fang, Song Xiao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30793) · [PDF](https://arxiv.org/pdf/2612.30793) |
| 2026-12-18 | **When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization**<br><sub>Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30771) · [PDF](https://arxiv.org/pdf/2612.30771) · [Code](https://github.com/buatanalan/SLMCSDialogueSumm) |
| 2026-12-18 | **Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence**<br><sub>Yihong Tang, Guilong Li, Chunwei Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30761) · [PDF](https://arxiv.org/pdf/2612.30761) |
| 2026-12-18 | **Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs**<br><sub>Hua Hu, Zikang Zhou, Chengtai Cao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30683) · [PDF](https://arxiv.org/pdf/2612.30683) |
| 2026-12-18 | **Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation**<br><sub>Tao Huang, Zhiwei Wang, Wentao Jiang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30647) · [PDF](https://arxiv.org/pdf/2612.30647) · [Code](https://github.com/MiliLab/CSG) |
| 2026-12-18 | **ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows**<br><sub>Yuanjun Li, Dapeng Li, Lingming Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30585) · [PDF](https://arxiv.org/pdf/2612.30585) · [Code](https://github.com/MaoMaoLYJ/ASPECT) |
| 2026-12-18 | **Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation**<br><sub>Ruitao Feng, Xudong Hong, Mayank Jobanputra et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30538) · [PDF](https://arxiv.org/pdf/2612.30538) |
| 2026-12-18 | **Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models**<br><sub>Maryam Hashemzadeh, Jerry Huang, Sarath Chandar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30508) · [PDF](https://arxiv.org/pdf/2612.30508) |
| 2026-12-18 | **VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding**<br><sub>Zha Zhongyi, Jiawen Wei, Guangrui Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30433) · [PDF](https://arxiv.org/pdf/2612.30433) |
| 2026-12-18 | **DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models**<br><sub>Peng Xu, Jingwei Zhang, Jiacheng Sun</sub> | [arXiv](https://arxiv.org/abs/2612.30417) · [PDF](https://arxiv.org/pdf/2612.30417) |
| 2026-12-18 | **Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation**<br><sub>Choo Sin Wai, Dake Zhong, Jingye Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30389) · [PDF](https://arxiv.org/pdf/2612.30389) |

[View all 34 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **427 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator**<br><sub>Muhammad Ahmad, Khurram Usman Mazher, Taimur Ahmad et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31117) · [PDF](https://arxiv.org/pdf/2612.31117) |
| 2026-12-18 | **Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference**<br><sub>Changjo Lee, Suhwan Kim, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31103) · [PDF](https://arxiv.org/pdf/2612.31103) |
| 2026-12-18 | **GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text**<br><sub>Fina Polat, Ilaria Tiddi, Paul Groth</sub> | [arXiv](https://arxiv.org/abs/2612.31092) · [PDF](https://arxiv.org/pdf/2612.31092) |
| 2026-12-18 | **VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding**<br><sub>Zha Zhongyi, Jiawen Wei, Guangrui Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30433) · [PDF](https://arxiv.org/pdf/2612.30433) |
| 2026-12-18 | **LLM-Codec: Energy-Aware Hardware IP for High-Throughput LLM KV Cache Quantization**<br><sub>Miao Sun, Umit Yusuf Ogras, Partha Pratim Pande</sub> | [arXiv](https://arxiv.org/abs/2612.30101) · [PDF](https://arxiv.org/pdf/2612.30101) |
| 2026-12-18 | **No Expert Left Behind: Calibrating MoE Quantization from the Router Itself**<br><sub>Houji Wen, Jiangyong Yu, Yuan Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29854) · [PDF](https://arxiv.org/pdf/2612.29854) |
| 2026-12-17 | **FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration**<br><sub>Ziming Dai</sub> | [arXiv](https://arxiv.org/abs/2612.28330) · [PDF](https://arxiv.org/pdf/2612.28330) |
| 2026-12-17 | **Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression**<br><sub>Jun He, Deying Yu</sub> | [arXiv](https://arxiv.org/abs/2612.27765) · [PDF](https://arxiv.org/pdf/2612.27765) · [Code](https://github.com/openkedge/pdds/tree/aod-kv-compression-v1.3/aod-kv-compression) |
| 2026-12-16 | **Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance**<br><sub>Zhenyu Feng</sub> | [arXiv](https://arxiv.org/abs/2612.27635) · [PDF](https://arxiv.org/pdf/2612.27635) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization**<br><sub>Chunyang Zhao</sub> | [arXiv](https://arxiv.org/abs/2612.26652) · [PDF](https://arxiv.org/pdf/2612.26652) |
| 2026-12-15 | **Harness engineering as a capacity substitute for small language models on commodity hardware**<br><sub>Abdüssamet Sökel</sub> | [arXiv](https://arxiv.org/abs/2612.27703) · [PDF](https://arxiv.org/pdf/2612.27703) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **414 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence**<br><sub>Yihong Tang, Guilong Li, Chunwei Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30761) · [PDF](https://arxiv.org/pdf/2612.30761) |
| 2026-12-18 | **Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs**<br><sub>Hua Hu, Zikang Zhou, Chengtai Cao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30683) · [PDF](https://arxiv.org/pdf/2612.30683) |
| 2026-12-18 | **Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation**<br><sub>Ruitao Feng, Xudong Hong, Mayank Jobanputra et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30538) · [PDF](https://arxiv.org/pdf/2612.30538) |
| 2026-12-18 | **Thinking Fast When You Have No Time: Training Reasoning LLMs Under Time Constraints**<br><sub>Devesh Maheshwari, Nicholas E. Corrado, Josiah P. Hanna</sub> | [arXiv](https://arxiv.org/abs/2612.29871) · [PDF](https://arxiv.org/pdf/2612.29871) · [Code](https://github.com/Devesh-Maheshwari/quiz-rl) |
| 2026-12-17 | **Ansight: Answer-Sensitive, Spatially Diverse Visual Token Pruning**<br><sub>Peyman Gholami, Robert Xiao, Leonid Sigal</sub> | [arXiv](https://arxiv.org/abs/2612.29796) · [PDF](https://arxiv.org/pdf/2612.29796) |
| 2026-12-17 | **In-Context Learning as a Rehearsal of Recovery for Depth Pruning**<br><sub>Geewook Kim, Sangdoo Yun</sub> | [arXiv](https://arxiv.org/abs/2612.29360) · [PDF](https://arxiv.org/pdf/2612.29360) |
| 2026-12-17 | **FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression**<br><sub>Meng Li, Peisong Wang, Hongli Wen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28182) · [PDF](https://arxiv.org/pdf/2612.28182) |
| 2026-12-17 | **What Does Layer Pruning Remove? Answer Format and Knowledge in Depth-Pruned Language Models**<br><sub>Guilherme Dallmann Lima, Ulisses Brisolara Corrêa, Marilia Rosa Silveira et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27951) · [PDF](https://arxiv.org/pdf/2612.27951) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |
| 2026-12-16 | **When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression**<br><sub>Yufeng Li, Peng Zeng, Dezhang Kong et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26129) · [PDF](https://arxiv.org/pdf/2612.26129) · [Code](https://github.com/LYF199903/PERSIST) |
| 2026-12-16 | **$C^2$: Content-Aware Token Compression for Efficient Video LLMs**<br><sub>Joonsik Nam, Hyunbin Kim, Hyunwoo Yu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26061) · [PDF](https://arxiv.org/pdf/2612.26061) · [Code](https://github.com/wwwjjn/C2) |
| 2026-12-16 | **BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents**<br><sub>Chihun Choi, Jungyoon Shin, Hyosu Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26032) · [PDF](https://arxiv.org/pdf/2612.26032) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **829 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes**<br><sub>Wenliang Zhong, Qi Li, Kushal Kumar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31084) · [PDF](https://arxiv.org/pdf/2612.31084) |
| 2026-12-18 | **When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization**<br><sub>Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30771) · [PDF](https://arxiv.org/pdf/2612.30771) · [Code](https://github.com/buatanalan/SLMCSDialogueSumm) |
| 2026-12-18 | **Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation**<br><sub>Choo Sin Wai, Dake Zhong, Jingye Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30389) · [PDF](https://arxiv.org/pdf/2612.30389) |
| 2026-12-18 | **Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer**<br><sub>Jiayang Xu, Majun Zhang, Siyu Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30295) · [PDF](https://arxiv.org/pdf/2612.30295) |
| 2026-12-18 | **Preserving Identity: A Near-Free Lunch in Ultra-Low-Rate Face Compression**<br><sub>Jooyoung Lee, Yeongwoong Kim, Seong-Jun Bae et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30169) · [PDF](https://arxiv.org/pdf/2612.30169) · [Code](https://github.com/JooyoungLeeETRI/IdentiCodec) |
| 2026-12-18 | **Look Where You Reason: Reasoning-Guided Spatial Grounding for Distilling Reasoning Segmentation Models**<br><sub>Wanjun Du, Zifeng Yuan, Tingting Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29883) · [PDF](https://arxiv.org/pdf/2612.29883) |
| 2026-12-17 | **Logical Distillation of Transformer Encoders**<br><sub>Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29214) · [PDF](https://arxiv.org/pdf/2612.29214) · [Code](https://github.com/MatteoForasassi/LogDist-Transformers) |
| 2026-12-17 | **Don&#x27;t Drop the Weak Pairs: Alignment-Aware Distillation of Vision-Language Models**<br><sub>Marc Lafon, Elias Ramzi, Monika Wysoczańska et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28714) · [PDF](https://arxiv.org/pdf/2612.28714) |
| 2026-12-17 | **OERG: Odd-Even Response Geometry for Efficient Test-Time Adversarial Defense of VLMs**<br><sub>Hongru Huang, Chi-Man Pun, Jielun Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28616) · [PDF](https://arxiv.org/pdf/2612.28616) |
| 2026-12-17 | **Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models**<br><sub>Uichan Lee, Sangheum Hwang</sub> | [arXiv](https://arxiv.org/abs/2612.28284) · [PDF](https://arxiv.org/pdf/2612.28284) · [Code](https://github.com/Coffeeloveman/AC-OPD) |
| 2026-12-17 | **Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning**<br><sub>Zinan Liu, Soumyaratna Debnath, Zhaolin Men et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28168) · [PDF](https://arxiv.org/pdf/2612.28168) |
| 2026-12-17 | **IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation**<br><sub>Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28156) · [PDF](https://arxiv.org/pdf/2612.28156) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **297 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **LARVAE: Lightweight Aligned Residual Variational Autoencoders**<br><sub>Levon Papikyan, Elliot Lichtman, Awni Altabaa et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31244) · [PDF](https://arxiv.org/pdf/2612.31244) · [Code](https://github.com/LevonnPapikyan/adapter-residual-vae) |
| 2026-12-18 | **ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows**<br><sub>Yuanjun Li, Dapeng Li, Lingming Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30585) · [PDF](https://arxiv.org/pdf/2612.30585) · [Code](https://github.com/MaoMaoLYJ/ASPECT) |
| 2026-12-18 | **Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation**<br><sub>Choo Sin Wai, Dake Zhong, Jingye Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30389) · [PDF](https://arxiv.org/pdf/2612.30389) |
| 2026-12-18 | **Small Coding Agents Fail at the Edit, Not the Search: An Error Budget for Gemma 4 on Grader-Faithful Software Tasks**<br><sub>Harsh Patel</sub> | [arXiv](https://arxiv.org/abs/2612.30224) · [PDF](https://arxiv.org/pdf/2612.30224) · [Code](https://github.com/harshpatel1692/gemma4-editwall) |
| 2026-12-18 | **I-CVA: Identity-Initialized Cross-View Adaptation for Compact Multimodal Models**<br><sub>Tejas Vyas, Christopher Indris, Leihan Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30038) · [PDF](https://arxiv.org/pdf/2612.30038) · [Code](https://github.com/tejas1794/icva) |
| 2026-12-18 | **Fair-LoRA: A Unified LoRA Framework for Fairness-Aware Medical Vision-Language Model Fine-Tuning**<br><sub>Zijian Gu, Yuxi Liu, Zhenhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29898) · [PDF](https://arxiv.org/pdf/2612.29898) |
| 2026-12-17 | **How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use**<br><sub>Sirisilp Kongsilp</sub> | [arXiv](https://arxiv.org/abs/2612.28037) · [PDF](https://arxiv.org/pdf/2612.28037) · [Code](https://github.com/kratai-desci/research/tree/learning-potential) |
| 2026-12-16 | **Online Subspace Tracking for Kronecker Preconditioners: Partial-Refresh SOAP and Low-Rank Coupled KL-Shampoo**<br><sub>Ethan Smith</sub> | [arXiv](https://arxiv.org/abs/2612.27616) · [PDF](https://arxiv.org/pdf/2612.27616) |
| 2026-12-16 | **Fast Block Diffusion Training via Multi-Mask Context Sharing**<br><sub>Tengyu Pan, Weilin Zhao, Yutao Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.26899) · [PDF](https://arxiv.org/pdf/2612.26899) |
| 2026-12-16 | **Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition**<br><sub>Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma</sub> | [arXiv](https://arxiv.org/abs/2612.26227) · [PDF](https://arxiv.org/pdf/2612.26227) · [Code](https://github.com/QiuWilliam/ST-AWF.git) |
| 2026-12-16 | **Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues**<br><sub>Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25920) · [PDF](https://arxiv.org/pdf/2612.25920) |
| 2026-12-16 | **Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers**<br><sub>Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.25687) · [PDF](https://arxiv.org/pdf/2612.25687) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **481 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding**<br><sub>Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani</sub> | [arXiv](https://arxiv.org/abs/2612.30841) · [PDF](https://arxiv.org/pdf/2612.30841) |
| 2026-12-18 | **LLM-Codec: Energy-Aware Hardware IP for High-Throughput LLM KV Cache Quantization**<br><sub>Miao Sun, Umit Yusuf Ogras, Partha Pratim Pande</sub> | [arXiv](https://arxiv.org/abs/2612.30101) · [PDF](https://arxiv.org/pdf/2612.30101) |
| 2026-12-18 | **Reducing KV Cache Restoration Stalls in LLM Serving**<br><sub>Hyunmok Choi, Younghun Go, Jaerim Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29939) · [PDF](https://arxiv.org/pdf/2612.29939) |
| 2026-12-17 | **DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models**<br><sub>Jungwon Choi, Saehoon Kim, Byungseok Roh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29415) · [PDF](https://arxiv.org/pdf/2612.29415) · [Code](https://github.com/jungwon-choi/DuplexKV) |
| 2026-12-17 | **EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration**<br><sub>Fanzhe Yan, An Wang, Hankun Dai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29397) · [PDF](https://arxiv.org/pdf/2612.29397) |
| 2026-12-17 | **Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving**<br><sub>Akshat Valse, Mahdi Samani, Ali Jannesari</sub> | [arXiv](https://arxiv.org/abs/2612.29390) · [PDF](https://arxiv.org/pdf/2612.29390) |
| 2026-12-17 | **DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression**<br><sub>Yixiang Tang, Qi Hao, Pengyang Wang</sub> | [arXiv](https://arxiv.org/abs/2612.28907) · [PDF](https://arxiv.org/pdf/2612.28907) |
| 2026-12-17 | **How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory**<br><sub>Kirill Dubovikov, Martin Takáč, Salem Lahlou</sub> | [arXiv](https://arxiv.org/abs/2612.28608) · [PDF](https://arxiv.org/pdf/2612.28608) |
| 2026-12-17 | **FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration**<br><sub>Ziming Dai</sub> | [arXiv](https://arxiv.org/abs/2612.28330) · [PDF](https://arxiv.org/pdf/2612.28330) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-17 | **Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression**<br><sub>Minyoung Go, Taehyeong Park, MinJae Suh et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27983) · [PDF](https://arxiv.org/pdf/2612.27983) |
| 2026-12-17 | **Tracking Evolving Subspaces: Online Low-Rank Recurrent State Compression for Hybrid LLMs**<br><sub>Byeongho Yu, Juncheol Shin, Eunhyeok Park</sub> | [arXiv](https://arxiv.org/abs/2612.27979) · [PDF](https://arxiv.org/pdf/2612.27979) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **271 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding**<br><sub>Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31275) · [PDF](https://arxiv.org/pdf/2612.31275) · [Code](https://github.com/Czzzk/QuotaAccept) |
| 2026-12-18 | **Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving**<br><sub>Jaeyeong Park, Changjo Lee, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31105) · [PDF](https://arxiv.org/pdf/2612.31105) |
| 2026-12-18 | **Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning**<br><sub>Haosheng Chen, Yun Hua, Xiangfeng Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.31065) · [PDF](https://arxiv.org/pdf/2612.31065) |
| 2026-12-18 | **Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models**<br><sub>Maryam Hashemzadeh, Jerry Huang, Sarath Chandar et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30508) · [PDF](https://arxiv.org/pdf/2612.30508) |
| 2026-12-18 | **DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models**<br><sub>Peng Xu, Jingwei Zhang, Jiacheng Sun</sub> | [arXiv](https://arxiv.org/abs/2612.30417) · [PDF](https://arxiv.org/pdf/2612.30417) |
| 2026-12-18 | **Semantic Compass: Directional Self-Check Test-Time Scaling for Prompt-Faithful Image Generation**<br><sub>Yu Zhang, Jialei Zhou, Jiankai Zuo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30338) · [PDF](https://arxiv.org/pdf/2612.30338) |
| 2026-12-18 | **SparseDFlash: Dynamic Context Retrieval for Long-Video Speculative Decoding**<br><sub>Won Young Jhoo, Youngjae Cho, Jongsuk Kim</sub> | [arXiv](https://arxiv.org/abs/2612.30324) · [PDF](https://arxiv.org/pdf/2612.30324) |
| 2026-12-18 | **Thinking Fast When You Have No Time: Training Reasoning LLMs Under Time Constraints**<br><sub>Devesh Maheshwari, Nicholas E. Corrado, Josiah P. Hanna</sub> | [arXiv](https://arxiv.org/abs/2612.29871) · [PDF](https://arxiv.org/pdf/2612.29871) · [Code](https://github.com/Devesh-Maheshwari/quiz-rl) |
| 2026-12-17 | **TTS-Route: Query-Adaptive Test-Time Scaling Graphs on the Fly**<br><sub>Fali Wang, Jingying Zeng, Zhenwei Dai et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29495) · [PDF](https://arxiv.org/pdf/2612.29495) |
| 2026-12-17 | **COBIR: Adaptive Intervention-Mode Routing for Cost-Efficient Reasoning**<br><sub>Jinchang Zhang, Mingxuan Xia, Ziyi Weng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28357) · [PDF](https://arxiv.org/pdf/2612.28357) |
| 2026-12-17 | **LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding**<br><sub>Leiquan Zheng, Yuan Liu</sub> | [arXiv](https://arxiv.org/abs/2612.28261) · [PDF](https://arxiv.org/pdf/2612.28261) |
| 2026-12-16 | **Model Compression and Inference Acceleration for Large Language Models: A Survey**<br><sub>Weizhong Huang, Yuexiao Ma, Xiawu Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27335) · [PDF](https://arxiv.org/pdf/2612.27335) · [Code](https://github.com/MAC-AutoML/Awesome-LLM-Compression-and-Acceleration) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **525 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving**<br><sub>Jaeyeong Park, Changjo Lee, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31105) · [PDF](https://arxiv.org/pdf/2612.31105) |
| 2026-12-18 | **Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference**<br><sub>Changjo Lee, Suhwan Kim, Myeonggyun Han</sub> | [arXiv](https://arxiv.org/abs/2612.31103) · [PDF](https://arxiv.org/pdf/2612.31103) |
| 2026-12-18 | **EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding**<br><sub>Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani</sub> | [arXiv](https://arxiv.org/abs/2612.30841) · [PDF](https://arxiv.org/pdf/2612.30841) |
| 2026-12-18 | **Obligo: Serving Hybrid LLM Agents via Recovery Obligations**<br><sub>Shanfeng Huang, Zhou Fang, Song Xiao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30793) · [PDF](https://arxiv.org/pdf/2612.30793) |
| 2026-12-18 | **Reducing KV Cache Restoration Stalls in LLM Serving**<br><sub>Hyunmok Choi, Younghun Go, Jaerim Park et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29939) · [PDF](https://arxiv.org/pdf/2612.29939) |
| 2026-12-17 | **Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving**<br><sub>Akshat Valse, Mahdi Samani, Ali Jannesari</sub> | [arXiv](https://arxiv.org/abs/2612.29390) · [PDF](https://arxiv.org/pdf/2612.29390) |
| 2026-12-17 | **When One Sequence Stops: Stopping Semantics and Batched Expert Computation in Diffusion Language Model Serving**<br><sub>Tugrahan Karakadioglu</sub> | [arXiv](https://arxiv.org/abs/2612.29041) · [PDF](https://arxiv.org/pdf/2612.29041) |
| 2026-12-17 | **SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads**<br><sub>Zhenyu Zhang, Zhichao Cao</sub> | [arXiv](https://arxiv.org/abs/2612.28884) · [PDF](https://arxiv.org/pdf/2612.28884) |
| 2026-12-17 | **Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs**<br><sub>Sukmin Cho, Seungjae Lim, Sangjin Choi et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28028) · [PDF](https://arxiv.org/pdf/2612.28028) |
| 2026-12-17 | **Harvest Early, Cool Late: Thermal-Aware LLM Co-Serving for Tool-Calling Agents on Fanless Devices**<br><sub>Difan Tan, Hua Wang, Changlin Wan et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28004) · [PDF](https://arxiv.org/pdf/2612.28004) |
| 2026-12-17 | **What Tokens per Second Hides: Load, Energy, and Goodput in LLM Serving on a Consumer GPU**<br><sub>Yichen Li, Zhenyu Qi, Jiajie Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28002) · [PDF](https://arxiv.org/pdf/2612.28002) |
| 2026-12-16 | **Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations**<br><sub>Wenhan Gao, Sourabh Kulkarni, Shubhanshu Mishra et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27628) · [PDF](https://arxiv.org/pdf/2612.27628) |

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

图像/视频生成的计算、显存与延迟优化 · **437 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-18 | **Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation**<br><sub>Tao Huang, Zhiwei Wang, Wentao Jiang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30647) · [PDF](https://arxiv.org/pdf/2612.30647) · [Code](https://github.com/MiliLab/CSG) |
| 2026-12-18 | **Semantic Compass: Directional Self-Check Test-Time Scaling for Prompt-Faithful Image Generation**<br><sub>Yu Zhang, Jialei Zhou, Jiankai Zuo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30338) · [PDF](https://arxiv.org/pdf/2612.30338) |
| 2026-12-18 | **Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer**<br><sub>Jiayang Xu, Majun Zhang, Siyu Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.30295) · [PDF](https://arxiv.org/pdf/2612.30295) |
| 2026-12-17 | **RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking**<br><sub>Connor Dunlop, Pinar Yanardag</sub> | [arXiv](https://arxiv.org/abs/2612.29448) · [PDF](https://arxiv.org/pdf/2612.29448) |
| 2026-12-17 | **CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination**<br><sub>Yiming Huang, Wojciech Zielonka, Siwei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29413) · [PDF](https://arxiv.org/pdf/2612.29413) |
| 2026-12-17 | **PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models**<br><sub>Zhongjing Du, Xuehan Hou, Lei Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.29356) · [PDF](https://arxiv.org/pdf/2612.29356) |
| 2026-12-17 | **Panode: World Exploration via Incremental Panoramic Node Generation**<br><sub>Yajiao Xiong, Youyu Luan, Xiaoyu Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.28675) · [PDF](https://arxiv.org/pdf/2612.28675) |
| 2026-12-17 | **Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models**<br><sub>Uichan Lee, Sangheum Hwang</sub> | [arXiv](https://arxiv.org/abs/2612.28284) · [PDF](https://arxiv.org/pdf/2612.28284) · [Code](https://github.com/Coffeeloveman/AC-OPD) |
| 2026-12-17 | **MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention**<br><sub>Huimin Liu, Weibo Zhao, Lansong Diao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27995) · [PDF](https://arxiv.org/pdf/2612.27995) |
| 2026-12-17 | **E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis**<br><sub>Jaeeun Ko, Uchae Jun, Jiwoo Kang</sub> | [arXiv](https://arxiv.org/abs/2612.27926) · [PDF](https://arxiv.org/pdf/2612.27926) |
| 2026-12-16 | **PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview**<br><sub>Lehan Yang, Haitian Zheng, Zhifei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27478) · [PDF](https://arxiv.org/pdf/2612.27478) |
| 2026-12-16 | **Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**<br><sub>Chao Liu, Ying Shen, Shaowei Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) |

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
