# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-03 06:46 CST** · **2271 unique papers** · Newest submission: **2026-12-01**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 362 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 326 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 686 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 234 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 373 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 217 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 397 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 183 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 329 |

## Newly indexed · 2026-12-03

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers**<br><sub>Shangye Song, Yun Sing Koh, Xinyu Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.02451) · [PDF](https://arxiv.org/pdf/2612.02451) |
| 2026-12-01 | **SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents**<br><sub>Minkyeong Jeon, Seokju Cho, Eunju Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02447) · [PDF](https://arxiv.org/pdf/2612.02447) |
| 2026-12-01 | **Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference**<br><sub>Marc Neumann</sub> | [arXiv](https://arxiv.org/abs/2612.02368) · [PDF](https://arxiv.org/pdf/2612.02368) |
| 2026-12-01 | **Anchor: Amortized KV-Cache Compaction for Procedural Skills**<br><sub>Weixing Wang, Kexin Wang, Benjamin Bergner et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283) |
| 2026-12-01 | **SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing**<br><sub>Guoqiang Yang, Yuedong Tan</sub> | [arXiv](https://arxiv.org/abs/2612.02106) · [PDF](https://arxiv.org/pdf/2612.02106) |
| 2026-12-01 | **LeanWAM: Lean Imagination for Efficient World Action Model Training**<br><sub>Ruonan Yu, Junyi Hu, Zigeng Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02077) · [PDF](https://arxiv.org/pdf/2612.02077) · [Code](https://github.com/Lexie-YU/LeanWAM) |
| 2026-12-01 | **Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking**<br><sub>Lei Huang, Jingrong Xie, Peiying Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02056) · [PDF](https://arxiv.org/pdf/2612.02056) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting**<br><sub>Donghwan Chi, Yongjin Kim, Erdembileg Davaasuren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02025) · [PDF](https://arxiv.org/pdf/2612.02025) |
| 2026-12-01 | **GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation**<br><sub>Xingyu Zhang, Yingjie Yin, Shihao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01998) · [PDF](https://arxiv.org/pdf/2612.01998) |
| 2026-12-01 | **RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding**<br><sub>Yunhao Wang, Hongyu Zhao, Zhenjia Mo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01990) · [PDF](https://arxiv.org/pdf/2612.01990) |
| 2026-12-01 | **When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs**<br><sub>Ruochen Cui, Qianqian Xu, Shilong Bao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955) |
| 2026-12-01 | **Use What Helps, Ignore What Doesn&#x27;t: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution**<br><sub>Jiachen Jiang, Tianyu Ding, Jinxin Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01952) · [PDF](https://arxiv.org/pdf/2612.01952) |
| 2026-12-01 | **Time-Reversal On-Policy Distillation for Video LLMs**<br><sub>Samyak Jha, Harshvardhan Saini, Junho Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01875) · [PDF](https://arxiv.org/pdf/2612.01875) |
| 2026-12-01 | **Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation**<br><sub>Zheng Liu, Kaixin Huang, Jiaxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01823) · [PDF](https://arxiv.org/pdf/2612.01823) |
| 2026-12-01 | **SERA: Coupling Representative Selection and Budget Allocation for Video Token Compression**<br><sub>Yangjian Chen, Yiting Wang, Libin Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01812) · [PDF](https://arxiv.org/pdf/2612.01812) |
| 2026-12-01 | **AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection**<br><sub>Shanchen Pang, Junyi Li, Chenhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01782) · [PDF](https://arxiv.org/pdf/2612.01782) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **Emotion-Disentangled Memory Management Framework for LLM Agents**<br><sub>Peng Liu, Jihao Zhao, Zhen Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01725) · [PDF](https://arxiv.org/pdf/2612.01725) |
| 2026-12-01 | **Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models**<br><sub>Chinmayee Raman, Haolin Yang, Reza Rawassizadeh</sub> | [arXiv](https://arxiv.org/abs/2612.01722) · [PDF](https://arxiv.org/pdf/2612.01722) |

[View all 53 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **362 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing**<br><sub>Guoqiang Yang, Yuedong Tan</sub> | [arXiv](https://arxiv.org/abs/2612.02106) · [PDF](https://arxiv.org/pdf/2612.02106) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **BitState: Language Modeling with Binary Parameters and Discrete States**<br><sub>Shiguang Wu, Quanming Yao</sub> | [arXiv](https://arxiv.org/abs/2612.01664) · [PDF](https://arxiv.org/pdf/2612.01664) |
| 2026-12-01 | **Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization**<br><sub>Yun Ye, Zhaoqi Wu, Xueshu Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01389) · [PDF](https://arxiv.org/pdf/2612.01389) · [Code](https://github.com/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization) |
| 2026-12-01 | **NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes**<br><sub>Deepali Kulkarni, Amey Girdhari, Padmagirisan Sai Subramanian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01198) · [PDF](https://arxiv.org/pdf/2612.01198) |
| 2026-12-01 | **Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions**<br><sub>Lingfeng Zhang, Min Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.01009) · [PDF](https://arxiv.org/pdf/2612.01009) · [Code](https://github.com/LingfengZhang98/FairDrift) |
| 2026-11-30 | **Quantization Everywhere with Rotated Fourier Surrogate**<br><sub>Tianyi Chen, Sihan Chen, Xiaoyi Qu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00568) · [PDF](https://arxiv.org/pdf/2612.00568) |
| 2026-11-30 | **KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control**<br><sub>Mo Song, Sen Dong, Ruiliang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40827) · [PDF](https://arxiv.org/pdf/2611.40827) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-30 | **SelfQuant: How Language Models Quantize Themselves Under a Fixed Memory Budget**<br><sub>Linghua Zhang, Yunhe Li</sub> | [arXiv](https://arxiv.org/abs/2611.40586) · [PDF](https://arxiv.org/pdf/2611.40586) |
| 2026-11-30 | **KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches**<br><sub>Hangyu Liang, Zeyu Mi</sub> | [arXiv](https://arxiv.org/abs/2611.40469) · [PDF](https://arxiv.org/pdf/2611.40469) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **326 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation**<br><sub>Zheng Liu, Kaixin Huang, Jiaxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01823) · [PDF](https://arxiv.org/pdf/2612.01823) |
| 2026-12-01 | **SERA: Coupling Representative Selection and Budget Allocation for Video Token Compression**<br><sub>Yangjian Chen, Yiting Wang, Libin Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01812) · [PDF](https://arxiv.org/pdf/2612.01812) |
| 2026-12-01 | **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?**<br><sub>Syed Ahad, Safi Haider Rizvi, Muhammad Rizwan Tahir et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01766) · [PDF](https://arxiv.org/pdf/2612.01766) |
| 2026-12-01 | **Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models**<br><sub>Chinmayee Raman, Haolin Yang, Reza Rawassizadeh</sub> | [arXiv](https://arxiv.org/abs/2612.01722) · [PDF](https://arxiv.org/pdf/2612.01722) |
| 2026-12-01 | **NOVATE: Closed-Loop Rate--Distortion Optimization for Training-Free Video Token Compression**<br><sub>Haoyu Tong, Xintong Lu, Xiangpeng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01353) · [PDF](https://arxiv.org/pdf/2612.01353) |
| 2026-12-01 | **Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs**<br><sub>Kahyeon Kim, Byeonggeuk Lim, YoungBin Kim</sub> | [arXiv](https://arxiv.org/abs/2612.01178) · [PDF](https://arxiv.org/pdf/2612.01178) |
| 2026-12-01 | **Adaptive Token Selection via Dynamic Routing Tree for Video Large Language Models**<br><sub>Yixin Li, Yue Wu, Shuhui Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01154) · [PDF](https://arxiv.org/pdf/2612.01154) |
| 2026-12-01 | **Blind Equalization for Underwater Acoustic Channels Using Bernoulli Sparse Variational Autoencoders**<br><sub>Kaixuan Cong, Jun Tao, Yulin Wang</sub> | [arXiv](https://arxiv.org/abs/2612.00882) · [PDF](https://arxiv.org/pdf/2612.00882) |
| 2026-12-01 | **StandIn: Restoring Position and Attention Mass in Training-Free Visual Token Pruning**<br><sub>Xia Guo, Huilong Pi</sub> | [arXiv](https://arxiv.org/abs/2612.00844) · [PDF](https://arxiv.org/pdf/2612.00844) |
| 2026-11-30 | **Scaling Mixture-of-Experts Image Generators with Better Representations**<br><sub>Junchen Liu, Wei Xiong, Ruofan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781) |
| 2026-11-30 | **From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs**<br><sub>Jiaqi Li, Guangming Wang, Shuntian Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41777) · [PDF](https://arxiv.org/pdf/2611.41777) · [Code](https://github.com/JiaqiLi404/TEC) |
| 2026-11-30 | **Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models**<br><sub>Jiale Xin, Ke Li, Jiayi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41374) · [PDF](https://arxiv.org/pdf/2611.41374) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **686 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **Anchor: Amortized KV-Cache Compaction for Procedural Skills**<br><sub>Weixing Wang, Kexin Wang, Benjamin Bergner et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283) |
| 2026-12-01 | **SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting**<br><sub>Donghwan Chi, Yongjin Kim, Erdembileg Davaasuren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02025) · [PDF](https://arxiv.org/pdf/2612.02025) |
| 2026-12-01 | **Use What Helps, Ignore What Doesn&#x27;t: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution**<br><sub>Jiachen Jiang, Tianyu Ding, Jinxin Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01952) · [PDF](https://arxiv.org/pdf/2612.01952) |
| 2026-12-01 | **Time-Reversal On-Policy Distillation for Video LLMs**<br><sub>Samyak Jha, Harshvardhan Saini, Junho Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01875) · [PDF](https://arxiv.org/pdf/2612.01875) |
| 2026-12-01 | **AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection**<br><sub>Shanchen Pang, Junyi Li, Chenhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01782) · [PDF](https://arxiv.org/pdf/2612.01782) |
| 2026-12-01 | **RISE-DMD: Reward-Improved Self-Evolving Distribution Matching Distillation for Black-Box Reward Optimization**<br><sub>Yixiang Zhou, An Zhao, Xuanyi Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01483) · [PDF](https://arxiv.org/pdf/2612.01483) · [Code](https://github.com/LiHuaMao0810/RISE-DMD-open) |
| 2026-12-01 | **ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion**<br><sub>Jiangang Wang, Wenqi Ren, Yuning Cui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01466) · [PDF](https://arxiv.org/pdf/2612.01466) |
| 2026-12-01 | **Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models**<br><sub>Xijun Wang, Yizhen Zhang, Zanwei Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01206) · [PDF](https://arxiv.org/pdf/2612.01206) |
| 2026-12-01 | **ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation**<br><sub>Gezhi Zhu, Xuemei Zhou, Teng Long et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01190) · [PDF](https://arxiv.org/pdf/2612.01190) |
| 2026-12-01 | **Student Decisions Also Matter in On-Policy Distillation**<br><sub>Ziwei Liu, Zhiyu Pan, Xiliang Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01081) · [PDF](https://arxiv.org/pdf/2612.01081) |
| 2026-12-01 | **Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution**<br><sub>Luyang Xiao, Zijiu Yang, Yong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00983) · [PDF](https://arxiv.org/pdf/2612.00983) |
| 2026-12-01 | **Trivialized Generative Models on Lie Groups**<br><sub>Neil He, Meenal Jhajharia, Qianxi Wu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00609) · [PDF](https://arxiv.org/pdf/2612.00609) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **234 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs**<br><sub>Ruochen Cui, Qianqian Xu, Shilong Bao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955) |
| 2026-12-01 | **SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA**<br><sub>Zhipeng Wang, Xiaofei Li, Dong Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01552) · [PDF](https://arxiv.org/pdf/2612.01552) |
| 2026-12-01 | **Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning**<br><sub>Zhenyu Li, Shuhan Dong, Ruotong Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01396) · [PDF](https://arxiv.org/pdf/2612.01396) |
| 2026-12-01 | **FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning**<br><sub>Chang Liu, Jinqian Chen, Xiangyang Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01189) · [PDF](https://arxiv.org/pdf/2612.01189) |
| 2026-11-30 | **Recovering LoRA Adapter Weights from Log-Probabilities**<br><sub>Xujun Che, Xi Niu, Haopeng Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00549) · [PDF](https://arxiv.org/pdf/2612.00549) |
| 2026-11-30 | **LiT: Towards Efficient Training for Continual Learning Intelligence**<br><sub>Jingdi Lei, Di Zhang, Zhanqiu Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41224) · [PDF](https://arxiv.org/pdf/2611.41224) |
| 2026-11-30 | **DAWN: Regression and Flow Matching on LoRA-Tuned DINOv3 for Thermal-to-Visible Drone Imagery**<br><sub>Chaitanya Dumbre, Rachit Udaseen, Trupti Baraskar</sub> | [arXiv](https://arxiv.org/abs/2611.40261) · [PDF](https://arxiv.org/pdf/2611.40261) |
| 2026-11-29 | **Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs**<br><sub>Chao Pan, Hongrui Wang, Jiaqi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39624) · [PDF](https://arxiv.org/pdf/2611.39624) · [Code](https://github.com/fzjcdt/iscg-dtt) |
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning**<br><sub>Yuyang Zhang, Baosong Fan</sub> | [arXiv](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140) · [Code](https://github.com/OdeenChang/zhike-eval-audit) |
| 2026-11-27 | **Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models**<br><sub>Tianle Cao, Anran Li, Hua Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37057) · [PDF](https://arxiv.org/pdf/2611.37057) |
| 2026-11-26 | **Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE**<br><sub>Fuli Qiao, Mehrdad Mahdavi</sub> | [arXiv](https://arxiv.org/abs/2611.36481) · [PDF](https://arxiv.org/pdf/2611.36481) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **373 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents**<br><sub>Minkyeong Jeon, Seokju Cho, Eunju Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02447) · [PDF](https://arxiv.org/pdf/2612.02447) |
| 2026-12-01 | **Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference**<br><sub>Marc Neumann</sub> | [arXiv](https://arxiv.org/abs/2612.02368) · [PDF](https://arxiv.org/pdf/2612.02368) |
| 2026-12-01 | **Anchor: Amortized KV-Cache Compaction for Procedural Skills**<br><sub>Weixing Wang, Kexin Wang, Benjamin Bergner et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation**<br><sub>Zheng Liu, Kaixin Huang, Jiaxi Li et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01823) · [PDF](https://arxiv.org/pdf/2612.01823) |
| 2026-12-01 | **CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling**<br><sub>Yanting Chen, Shijie Yu, Leyi Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01288) · [PDF](https://arxiv.org/pdf/2612.01288) |
| 2026-12-01 | **Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs**<br><sub>Janis Zenkner, Christian Bartelt, Markus Herre et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01168) · [PDF](https://arxiv.org/pdf/2612.01168) |
| 2026-12-01 | **Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt**<br><sub>Hriday Ampavatina, Magdalini Eirinaki</sub> | [arXiv](https://arxiv.org/abs/2612.00909) · [PDF](https://arxiv.org/pdf/2612.00909) · [Code](https://github.com/hriday1231/agent-kv-eviction) |
| 2026-11-30 | **Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference**<br><sub>Riccardo Zaccone, Avi Trost, Martín Bravo et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41819) · [PDF](https://arxiv.org/pdf/2611.41819) |
| 2026-11-30 | **From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs**<br><sub>Jiaqi Li, Guangming Wang, Shuntian Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41777) · [PDF](https://arxiv.org/pdf/2611.41777) · [Code](https://github.com/JiaqiLi404/TEC) |
| 2026-11-30 | **ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression**<br><sub>Daehyeon Choi, Sangwoo Youn, Chanho Park et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41446) · [PDF](https://arxiv.org/pdf/2611.41446) |
| 2026-11-30 | **HeadMem: Turning an LLM&#x27;s Retrieval Heads into a Compact Memory for Later Question**<br><sub>Qingsen Ma, Dianyun Wang, Jiahong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41395) · [PDF](https://arxiv.org/pdf/2611.41395) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **217 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding**<br><sub>Yunhao Wang, Hongyu Zhao, Zhenjia Mo et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01990) · [PDF](https://arxiv.org/pdf/2612.01990) |
| 2026-12-01 | **Prompt-Based Speculative Decoding for Grammatical Error Correction**<br><sub>Ryszard Staruch, Filip Graliński</sub> | [arXiv](https://arxiv.org/abs/2612.01605) · [PDF](https://arxiv.org/pdf/2612.01605) · [Code](https://github.com/richardxoldman/gec-speculative-decoding) |
| 2026-12-01 | **Redraft, Don&#x27;t Resample: When Test-Time Compute Scales in Generative 3D Reconstruction**<br><sub>Xinrun Li, Jianyun Xu, Xingliang Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01457) · [PDF](https://arxiv.org/pdf/2612.01457) |
| 2026-11-30 | **Scaling Proactive Compute: When Agents Anticipate the Task**<br><sub>Shayan Talaei, Gino Chiaranaipanich, Amirreza Zeinali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.00191) · [PDF](https://arxiv.org/pdf/2612.00191) |
| 2026-11-30 | **ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding**<br><sub>Ziyang Ma, Zihong Zhang, Lefei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40301) · [PDF](https://arxiv.org/pdf/2611.40301) · [Code](https://github.com/whucs21Mzy/ReCue) |
| 2026-11-29 | **Forget Faster, Think Shorter: Efficient Reasoning from Recurrent Memory in Hybrid Language Models**<br><sub>Md Jueal Mia, M. Hadi Amini</sub> | [arXiv](https://arxiv.org/abs/2611.40077) · [PDF](https://arxiv.org/pdf/2611.40077) |
| 2026-11-29 | **Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding**<br><sub>Chao Fang, Xiaodong Liu, Robin Geens et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39994) · [PDF](https://arxiv.org/pdf/2611.39994) |
| 2026-11-28 | **Tetris: Accelerating Composable Test-Time Scaling on GPU-PIM Systems via Adaptive Mapping, Control, and Memory Management**<br><sub>Shengxuan Qiu, Haochen Huang, Tenghao Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38943) · [PDF](https://arxiv.org/pdf/2611.38943) |
| 2026-11-28 | **JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference**<br><sub>Zijian Wen, Liangkun Chen, Jiamin Cao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38629) · [PDF](https://arxiv.org/pdf/2611.38629) · [Code](https://github.com/Wenz0101/JS2) |
| 2026-11-28 | **AdaTree: Serving-Aware Adaptive Tree Construction for Speculative Decoding**<br><sub>Soohyun Cha, Jungi Lee, Jaewoong Sim</sub> | [arXiv](https://arxiv.org/abs/2611.38572) · [PDF](https://arxiv.org/pdf/2611.38572) |
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **397 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking**<br><sub>Lei Huang, Jingrong Xie, Peiying Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02056) · [PDF](https://arxiv.org/pdf/2612.02056) |
| 2026-12-01 | **SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference**<br><sub>Lijie Yang, Tri Dao, Ravi Netravali et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02036) · [PDF](https://arxiv.org/pdf/2612.02036) |
| 2026-12-01 | **SERA: Coupling Representative Selection and Budget Allocation for Video Token Compression**<br><sub>Yangjian Chen, Yiting Wang, Libin Ma et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01812) · [PDF](https://arxiv.org/pdf/2612.01812) |
| 2026-12-01 | **Emotion-Disentangled Memory Management Framework for LLM Agents**<br><sub>Peng Liu, Jihao Zhao, Zhen Tao et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01725) · [PDF](https://arxiv.org/pdf/2612.01725) |
| 2026-12-01 | **CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling**<br><sub>Yanting Chen, Shijie Yu, Leyi Yang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01288) · [PDF](https://arxiv.org/pdf/2612.01288) |
| 2026-12-01 | **NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes**<br><sub>Deepali Kulkarni, Amey Girdhari, Padmagirisan Sai Subramanian et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01198) · [PDF](https://arxiv.org/pdf/2612.01198) |
| 2026-12-01 | **Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency**<br><sub>Bhavya Yajush Awasthi, Amit Khaparde</sub> | [arXiv](https://arxiv.org/abs/2612.01130) · [PDF](https://arxiv.org/pdf/2612.01130) |
| 2026-12-01 | **CAR-KV: Conditional Visual KV Incremental Delivery for Disaggregated Edge VLM Serving**<br><sub>Han Shen, Fanyang Meng, Zhongqiang Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01105) · [PDF](https://arxiv.org/pdf/2612.01105) |
| 2026-12-01 | **Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt**<br><sub>Hriday Ampavatina, Magdalini Eirinaki</sub> | [arXiv](https://arxiv.org/abs/2612.00909) · [PDF](https://arxiv.org/pdf/2612.00909) · [Code](https://github.com/hriday1231/agent-kv-eviction) |
| 2026-11-30 | **Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models**<br><sub>Jiale Xin, Ke Li, Jiayi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41374) · [PDF](https://arxiv.org/pdf/2611.41374) |
| 2026-11-30 | **IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving**<br><sub>Yuzheng Wang, Yilong Luo, Junhao Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41127) · [PDF](https://arxiv.org/pdf/2611.41127) |
| 2026-11-30 | **AdaptShift: Reducing GPU Energy in LLM Serving under Changing Loads and Variable Clock Transition Delays**<br><sub>Yunfan Cui, Kaixuan Zhang, Shuhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41045) · [PDF](https://arxiv.org/pdf/2611.41045) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **183 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers**<br><sub>Shangye Song, Yun Sing Koh, Xinyu Zhang</sub> | [arXiv](https://arxiv.org/abs/2612.02451) · [PDF](https://arxiv.org/pdf/2612.02451) |
| 2026-11-30 | **HERON: Electrocardiogram Reconstruction from Photoplethysmography with Multimodal Conditioning**<br><sub>Shuitsu Koyama, Shuntaro Suzuki, Shunya Nagashima</sub> | [arXiv](https://arxiv.org/abs/2612.00225) · [PDF](https://arxiv.org/pdf/2612.00225) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-29 | **Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming**<br><sub>Henry Kam, Bingxuan Li, Colin Groth et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40169) · [PDF](https://arxiv.org/pdf/2611.40169) |
| 2026-11-29 | **FastLayered: Training-Free Acceleration for Image-to-Layer Generation via Composite-Guided Velocity Calibration**<br><sub>Changwang Mei, Peisong Wang, Meng Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39707) · [PDF](https://arxiv.org/pdf/2611.39707) |
| 2026-11-29 | **LoSpAttn: Fast Training-Free Hybrid Attention for Vision and Diffusion Transformers**<br><sub>J Karthik Palaniappann, Akshay Kiran Jose, Anvitha Vinod et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39521) · [PDF](https://arxiv.org/pdf/2611.39521) · [Code](https://github.com/J-Karthik-palaniappan/LospAttn) |
| 2026-11-27 | **Learning Dual-Continuous-Time Schedules for Diffusion Caching**<br><sub>Ziyu Li, Zhanyang Jin, Yingxin Xie et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37710) · [PDF](https://arxiv.org/pdf/2611.37710) |
| 2026-11-27 | **Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference**<br><sub>Wenxiao Wu, Yukang Feng, Yachen Gao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37574) · [PDF](https://arxiv.org/pdf/2611.37574) · [Code](https://github.com/Wu-Wenxiao/CCache) |
| 2026-11-27 | **CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration**<br><sub>Hongzhe Wu, Junxiang Qiu, Shuo Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37217) · [PDF](https://arxiv.org/pdf/2611.37217) |
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |
| 2026-11-26 | **TriDiT: Accelerating Video Editing via Dynamic Source Token Compression**<br><sub>Han Wu, Songhua Liu</sub> | [arXiv](https://arxiv.org/abs/2611.35927) · [PDF](https://arxiv.org/pdf/2611.35927) · [Code](https://github.com/Kimberley2006/TriDiT) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **329 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-12-01 | **LeanWAM: Lean Imagination for Efficient World Action Model Training**<br><sub>Ruonan Yu, Junyi Hu, Zigeng Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02077) · [PDF](https://arxiv.org/pdf/2612.02077) · [Code](https://github.com/Lexie-YU/LeanWAM) |
| 2026-12-01 | **SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting**<br><sub>Donghwan Chi, Yongjin Kim, Erdembileg Davaasuren et al.</sub> | [arXiv](https://arxiv.org/abs/2612.02025) · [PDF](https://arxiv.org/pdf/2612.02025) |
| 2026-12-01 | **GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation**<br><sub>Xingyu Zhang, Yingjie Yin, Shihao Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01998) · [PDF](https://arxiv.org/pdf/2612.01998) |
| 2026-12-01 | **Anisotropic Stochasticity for Inference-Time Scaling of Flow Models**<br><sub>Yeonwoo Cha, Yunseo Park, Seunghoon Hong</sub> | [arXiv](https://arxiv.org/abs/2612.01677) · [PDF](https://arxiv.org/pdf/2612.01677) · [Code](https://github.com/yeonwoo378/aniso-sde-scaling) |
| 2026-12-01 | **ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion**<br><sub>Jiangang Wang, Wenqi Ren, Yuning Cui et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01466) · [PDF](https://arxiv.org/pdf/2612.01466) |
| 2026-12-01 | **DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models**<br><sub>Yinan Zhu, Jianjie Fang, Lizhi Sun et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01440) · [PDF](https://arxiv.org/pdf/2612.01440) |
| 2026-12-01 | **ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation**<br><sub>Gezhi Zhu, Xuemei Zhou, Teng Long et al.</sub> | [arXiv](https://arxiv.org/abs/2612.01190) · [PDF](https://arxiv.org/pdf/2612.01190) |
| 2026-11-30 | **LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control**<br><sub>Shu Han, Bohan Li, Shuaiwei Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41903) · [PDF](https://arxiv.org/pdf/2611.41903) |
| 2026-11-30 | **Scaling Mixture-of-Experts Image Generators with Better Representations**<br><sub>Junchen Liu, Wei Xiong, Ruofan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781) |
| 2026-11-30 | **Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models**<br><sub>Arian Komaei Koma, Seyed Amir Kasaei, Matin Ghiasi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41004) · [PDF](https://arxiv.org/pdf/2611.41004) |
| 2026-11-30 | **OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation**<br><sub>Seungho Choi, Sanglim Han, Victoria Vesna et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40957) · [PDF](https://arxiv.org/pdf/2611.40957) |
| 2026-11-30 | **KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control**<br><sub>Mo Song, Sen Dong, Ruiliang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40827) · [PDF](https://arxiv.org/pdf/2611.40827) |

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
