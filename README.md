# ⚡ Efficient AI · arXiv Daily

**Efficient LLMs · Efficient Visual Generation**

自动追踪 LLM 与图像/视频生成的加速、压缩和高效训练论文。

[![Daily update](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml/badge.svg)](https://github.com/xubin04/efficient-ai-arxiv-daily/actions/workflows/daily.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-45b8a0.svg)](LICENSE)

**[Browse & search papers ↗](https://xubin04.github.io/efficient-ai-arxiv-daily/)** · [Atom feed](https://xubin04.github.io/efficient-ai-arxiv-daily/feed.xml) · [Search configuration](config.json) · [All paper metadata](data/papers.json)

Last successful scan: **2026-12-02 01:26 CST** · **2218 unique papers** · Newest submission: **2026-11-30**

> Dates below are original arXiv submission dates. The scan time is shown separately. A paper can belong to multiple topics; topic counts overlap.

## Topics

| Topic | Scope | Papers |
|:---|:---|---:|
| [Quantization & Low Precision](#quantization) | 量化、低比特推理与低精度训练 | 354 |
| [Pruning & Sparsity](#pruning) | 模型剪枝、结构化稀疏与 Token 压缩 | 317 |
| [Distillation & Few-Step Generation](#distillation) | 知识蒸馏、分布匹配与少步/单步生成 | 673 |
| [Efficient Training & Fine-Tuning](#efficient-training) | LoRA/PEFT、显存优化与高效训练 | 229 |
| [Efficient Attention & KV Cache](#attention-kv-cache) | 高效 Attention、长上下文与 KV Cache 压缩 | 365 |
| [Speculative Decoding & Efficient Reasoning](#decoding-reasoning) | 推测解码、并行解码与推理预算优化 | 213 |
| [LLM Serving & Systems](#llm-systems) | LLM 推理服务、调度、卸载与分布式系统 | 388 |
| [Diffusion Caching & Acceleration](#diffusion-acceleration) | 扩散模型/DiT 的特征缓存、复用与采样加速 | 181 |
| [Efficient Image & Video Generation](#visual-generation) | 图像/视频生成的计算、显存与延迟优化 | 322 |

## Newly indexed · 2026-12-02

These papers were first added to this repository today. The initial import includes older papers within the backfill window.

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control**<br><sub>Shu Han, Bohan Li, Shuaiwei Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41903) · [PDF](https://arxiv.org/pdf/2611.41903) |
| 2026-11-30 | **Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference**<br><sub>Riccardo Zaccone, Avi Trost, Martín Bravo et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41819) · [PDF](https://arxiv.org/pdf/2611.41819) |
| 2026-11-30 | **Scaling Mixture-of-Experts Image Generators with Better Representations**<br><sub>Junchen Liu, Wei Xiong, Ruofan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781) |
| 2026-11-30 | **From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs**<br><sub>Jiaqi Li, Guangming Wang, Shuntian Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41777) · [PDF](https://arxiv.org/pdf/2611.41777) · [Code](https://github.com/JiaqiLi404/TEC) |
| 2026-11-30 | **VistaCast: Global Subseasonal-to-Seasonal Weather Forecasting with One-Step Generative Ensemble**<br><sub>Zhewen Hou, Chuang Wang</sub> | [arXiv](https://arxiv.org/abs/2611.41660) · [PDF](https://arxiv.org/pdf/2611.41660) |
| 2026-11-30 | **FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion**<br><sub>Savio Williams, Siddhanth Ramesh, Daan Visser</sub> | [arXiv](https://arxiv.org/abs/2611.41600) · [PDF](https://arxiv.org/pdf/2611.41600) |
| 2026-11-30 | **ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression**<br><sub>Daehyeon Choi, Sangwoo Youn, Chanho Park et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41446) · [PDF](https://arxiv.org/pdf/2611.41446) |
| 2026-11-30 | **HeadMem: Turning an LLM&#x27;s Retrieval Heads into a Compact Memory for Later Question**<br><sub>Qingsen Ma, Dianyun Wang, Jiahong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41395) · [PDF](https://arxiv.org/pdf/2611.41395) |
| 2026-11-30 | **Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models**<br><sub>Jiale Xin, Ke Li, Jiayi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41374) · [PDF](https://arxiv.org/pdf/2611.41374) |
| 2026-11-30 | **LiT: Towards Efficient Training for Continual Learning Intelligence**<br><sub>Jingdi Lei, Di Zhang, Zhanqiu Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41224) · [PDF](https://arxiv.org/pdf/2611.41224) |
| 2026-11-30 | **IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving**<br><sub>Yuzheng Wang, Yilong Luo, Junhao Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41127) · [PDF](https://arxiv.org/pdf/2611.41127) |
| 2026-11-30 | **AdaptShift: Reducing GPU Energy in LLM Serving under Changing Loads and Variable Clock Transition Delays**<br><sub>Yunfan Cui, Kaixuan Zhang, Shuhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41045) · [PDF](https://arxiv.org/pdf/2611.41045) |
| 2026-11-30 | **Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models**<br><sub>Arian Komaei Komae, Seyed Amir Kasaei, Matin Ghiasi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41004) · [PDF](https://arxiv.org/pdf/2611.41004) |
| 2026-11-30 | **OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation**<br><sub>Seungho Choi, Sanglim Han, Victoria Vesna et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40957) · [PDF](https://arxiv.org/pdf/2611.40957) |
| 2026-11-30 | **GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs**<br><sub>Zeyu Zhang, Shuai Nie, Xinyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40860) · [PDF](https://arxiv.org/pdf/2611.40860) |
| 2026-11-30 | **KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control**<br><sub>Mo Song, Sen Dong, Ruiliang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40827) · [PDF](https://arxiv.org/pdf/2611.40827) |
| 2026-11-30 | **MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation**<br><sub>Jiwook Kim, Jinwoo Lee, Byunghyun Jeon et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40814) · [PDF](https://arxiv.org/pdf/2611.40814) · [Code](https://github.com/kaist-cvml/MLLM_as_an_Annotator) |
| 2026-11-30 | **Exceeding Structural Pruning for Diffusion Transformers without Training**<br><sub>Peizhen Zhang, Ziang Wu, Yang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40797) · [PDF](https://arxiv.org/pdf/2611.40797) |
| 2026-11-30 | **Synchronous Verified Semantic Caching: An Empirical Study**<br><sub>Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud</sub> | [arXiv](https://arxiv.org/abs/2611.40702) · [PDF](https://arxiv.org/pdf/2611.40702) · [Code](https://github.com/imxinchengyou/CacheVerifier) |
| 2026-11-30 | **Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning**<br><sub>Tiancheng Li, Qingyong Li, Minze Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40679) · [PDF](https://arxiv.org/pdf/2611.40679) |

[View all 76 newly indexed papers](https://xubin04.github.io/efficient-ai-arxiv-daily/?new=1).

<a id="quantization"></a>

## Quantization & Low Precision

量化、低比特推理与低精度训练 · **354 papers** · [Full archive](papers/quantization.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control**<br><sub>Mo Song, Sen Dong, Ruiliang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40827) · [PDF](https://arxiv.org/pdf/2611.40827) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-30 | **SelfQuant: How Language Models Quantize Themselves Under a Fixed Memory Budget**<br><sub>Linghua Zhang, Yunhe Li</sub> | [arXiv](https://arxiv.org/abs/2611.40586) · [PDF](https://arxiv.org/pdf/2611.40586) |
| 2026-11-30 | **KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches**<br><sub>Hangyu Liang, Zeyu Mi</sub> | [arXiv](https://arxiv.org/abs/2611.40469) · [PDF](https://arxiv.org/pdf/2611.40469) |
| 2026-11-29 | **NestMSQ: Nested Multi-State Quantization for Fast and Accurate LLM Prefill and Decoding**<br><sub>Simon Kurz, Sebastian Buschjäger, Basile Lewandowski et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39201) · [PDF](https://arxiv.org/pdf/2611.39201) |
| 2026-11-29 | **CMPQ: Compensatory Quantization via Input-Aware Hessian Damping**<br><sub>Deng Pan, Grigorii Khvatskii, Xiaobao Huang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39190) · [PDF](https://arxiv.org/pdf/2611.39190) |
| 2026-11-28 | **ZenMargin: Margin-Refined Two-Limb FP4 Attention for Long-Context Language Models**<br><sub>Yingwei Song, Tony Zhu, Kelly Peng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39144) · [PDF](https://arxiv.org/pdf/2611.39144) · [Code](https://github.com/wrencanfly/ZenMargin) |
| 2026-11-28 | **A Link Budget for Learning: What Multi Datacenter Training Needs from Long Haul Fiber**<br><sub>Pranav Reddy</sub> | [arXiv](https://arxiv.org/abs/2611.39038) · [PDF](https://arxiv.org/pdf/2611.39038) |
| 2026-11-28 | **Reducing Memory Traffic in FP4 LLM Training**<br><sub>Chandra Sekhar Mummidi, Sandip Kundu</sub> | [arXiv](https://arxiv.org/abs/2611.39032) · [PDF](https://arxiv.org/pdf/2611.39032) |
| 2026-11-28 | **Joint KV-Cache and Recurrent-State Quantization in Hybrid Linear-Attention LLMs**<br><sub>Minseok Shin</sub> | [arXiv](https://arxiv.org/abs/2611.38968) · [PDF](https://arxiv.org/pdf/2611.38968) · [Code](https://github.com/skytinstone/hybridquant) |
| 2026-11-28 | **BFloat16 Writeback Freezing Makes LLM Unlearning Fragile to Wide-Gap Four-Bit Quantization**<br><sub>Weiye Yuan, Xue Yuan</sub> | [arXiv](https://arxiv.org/abs/2611.38614) · [PDF](https://arxiv.org/pdf/2611.38614) |
| 2026-11-27 | **RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures**<br><sub>Minjae Choi, Seung-gyeom Kim, Sukmin Yun et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37751) · [PDF](https://arxiv.org/pdf/2611.37751) |

<a id="pruning"></a>

## Pruning & Sparsity

模型剪枝、结构化稀疏与 Token 压缩 · **317 papers** · [Full archive](papers/pruning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **Scaling Mixture-of-Experts Image Generators with Better Representations**<br><sub>Junchen Liu, Wei Xiong, Ruofan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781) |
| 2026-11-30 | **From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs**<br><sub>Jiaqi Li, Guangming Wang, Shuntian Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41777) · [PDF](https://arxiv.org/pdf/2611.41777) · [Code](https://github.com/JiaqiLi404/TEC) |
| 2026-11-30 | **Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models**<br><sub>Jiale Xin, Ke Li, Jiayi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41374) · [PDF](https://arxiv.org/pdf/2611.41374) |
| 2026-11-30 | **Exceeding Structural Pruning for Diffusion Transformers without Training**<br><sub>Peizhen Zhang, Ziang Wu, Yang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40797) · [PDF](https://arxiv.org/pdf/2611.40797) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-30 | **PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies**<br><sub>Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40453) · [PDF](https://arxiv.org/pdf/2611.40453) |
| 2026-11-29 | **Can LLMs Recover Visual Evidence Lost to Token Compression?**<br><sub>Zhiyao Lin, Emily Parker, Yucheng Shen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40030) · [PDF](https://arxiv.org/pdf/2611.40030) |
| 2026-11-29 | **LoSpAttn: Fast Training-Free Hybrid Attention for Vision and Diffusion Transformers**<br><sub>J Karthik Palaniappann, Akshay Kiran Jose, Anvitha Vinod et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39521) · [PDF](https://arxiv.org/pdf/2611.39521) · [Code](https://github.com/J-Karthik-palaniappan/LospAttn) |
| 2026-11-29 | **Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models**<br><sub>Dinghao Li, Junhao Liu, Yao Zhou</sub> | [arXiv](https://arxiv.org/abs/2611.39240) · [PDF](https://arxiv.org/pdf/2611.39240) |
| 2026-11-29 | **CORA: Geometry- and Question-Aware Token Pruning for Multi-View 3D Reasoning in VLMs**<br><sub>Nitish Shukla, Nhat-Tan Bui, Surgan Jandial et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39210) · [PDF](https://arxiv.org/pdf/2611.39210) |
| 2026-11-28 | **Average-Case Lower Bounds For Sparse-Attention LLMs (Or: Why Open-Source LLMs Are Falling Behind?)**<br><sub>Youlong Ding</sub> | [arXiv](https://arxiv.org/abs/2611.39147) · [PDF](https://arxiv.org/pdf/2611.39147) |
| 2026-11-27 | **Scaling Laws for LLM Memory Sparsity**<br><sub>Maciej Stefaniak, Romain Lepert, Mart Van Baalen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37471) · [PDF](https://arxiv.org/pdf/2611.37471) |

<a id="distillation"></a>

## Distillation & Few-Step Generation

知识蒸馏、分布匹配与少步/单步生成 · **673 papers** · [Full archive](papers/distillation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **VistaCast: Global Subseasonal-to-Seasonal Weather Forecasting with One-Step Generative Ensemble**<br><sub>Zhewen Hou, Chuang Wang</sub> | [arXiv](https://arxiv.org/abs/2611.41660) · [PDF](https://arxiv.org/pdf/2611.41660) |
| 2026-11-30 | **FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion**<br><sub>Savio Williams, Siddhanth Ramesh, Daan Visser</sub> | [arXiv](https://arxiv.org/abs/2611.41600) · [PDF](https://arxiv.org/pdf/2611.41600) |
| 2026-11-30 | **Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models**<br><sub>Arian Komaei Komae, Seyed Amir Kasaei, Matin Ghiasi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41004) · [PDF](https://arxiv.org/pdf/2611.41004) |
| 2026-11-30 | **OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation**<br><sub>Seungho Choi, Sanglim Han, Victoria Vesna et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40957) · [PDF](https://arxiv.org/pdf/2611.40957) |
| 2026-11-30 | **GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs**<br><sub>Zeyu Zhang, Shuai Nie, Xinyuan Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40860) · [PDF](https://arxiv.org/pdf/2611.40860) |
| 2026-11-30 | **MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation**<br><sub>Jiwook Kim, Jinwoo Lee, Byunghyun Jeon et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40814) · [PDF](https://arxiv.org/pdf/2611.40814) · [Code](https://github.com/kaist-cvml/MLLM_as_an_Annotator) |
| 2026-11-30 | **Lost in Reality: Measuring the Form Gap and Distilling Stronger, More Robust VLMs**<br><sub>Yutao Fan, Yibin Huang, Heng Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40644) · [PDF](https://arxiv.org/pdf/2611.40644) |
| 2026-11-30 | **Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation**<br><sub>Yuyang Hu, Yashu Liu, Tong Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40408) · [PDF](https://arxiv.org/pdf/2611.40408) |
| 2026-11-30 | **VideoTED: Tree-Guided Evidence Distillation for Open-Vocabulary Action Recognition**<br><sub>Weijie Zhu, Hanyu Fu, Yuzhe Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40371) · [PDF](https://arxiv.org/pdf/2611.40371) |
| 2026-11-29 | **Morphological Flow Matching: One-Step Generation via Hopf-Lax Formula in Riemannian Manifolds**<br><sub>Thierno Fall, El Hadji S. Diop, Mohamed Daoudi</sub> | [arXiv](https://arxiv.org/abs/2611.40051) · [PDF](https://arxiv.org/pdf/2611.40051) |
| 2026-11-29 | **TSD: Few-Step Video Diffusion with Temporal Subspace Distillation**<br><sub>Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39940) · [PDF](https://arxiv.org/pdf/2611.39940) |
| 2026-11-29 | **RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions**<br><sub>Jialiang Feng, Shengxin Liu, Yong Du et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39933) · [PDF](https://arxiv.org/pdf/2611.39933) |

<a id="efficient-training"></a>

## Efficient Training & Fine-Tuning

LoRA/PEFT、显存优化与高效训练 · **229 papers** · [Full archive](papers/efficient-training.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **LiT: Towards Efficient Training for Continual Learning Intelligence**<br><sub>Jingdi Lei, Di Zhang, Zhanqiu Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41224) · [PDF](https://arxiv.org/pdf/2611.41224) |
| 2026-11-30 | **DAWN: Regression and Flow Matching on LoRA-Tuned DINOv3 for Thermal-to-Visible Drone Imagery**<br><sub>Chaitanya Dumbre, Rachit Udaseen, Trupti Baraskar</sub> | [arXiv](https://arxiv.org/abs/2611.40261) · [PDF](https://arxiv.org/pdf/2611.40261) |
| 2026-11-29 | **Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs**<br><sub>Chao Pan, Hongrui Wang, Jiaqi Zhu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39624) · [PDF](https://arxiv.org/pdf/2611.39624) · [Code](https://github.com/fzjcdt/iscg-dtt) |
| 2026-11-27 | **SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation**<br><sub>Junsong Chen, Shuchen Xue, Yitong Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37711) · [PDF](https://arxiv.org/pdf/2611.37711) |
| 2026-11-27 | **The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning**<br><sub>Yuyang Zhang, Baosong Fan</sub> | [arXiv](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140) · [Code](https://github.com/OdeenChang/zhike-eval-audit) |
| 2026-11-27 | **Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models**<br><sub>Tianle Cao, Anran Li, Hua Xu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.37057) · [PDF](https://arxiv.org/pdf/2611.37057) |
| 2026-11-26 | **Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE**<br><sub>Fuli Qiao, Mehrdad Mahdavi</sub> | [arXiv](https://arxiv.org/abs/2611.36481) · [PDF](https://arxiv.org/pdf/2611.36481) |
| 2026-11-26 | **LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared**<br><sub>Weiyue Li, Yiyang Zhang, Gabriel Azpitarte et al.</sub> | [arXiv](https://arxiv.org/abs/2611.35640) · [PDF](https://arxiv.org/pdf/2611.35640) |
| 2026-11-26 | **Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search**<br><sub>Yuefeng Xu, Jun Yu</sub> | [arXiv](https://arxiv.org/abs/2611.35558) · [PDF](https://arxiv.org/pdf/2611.35558) |
| 2026-11-25 | **How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers**<br><sub>Georgii Kliukovkin</sub> | [arXiv](https://arxiv.org/abs/2611.35270) · [PDF](https://arxiv.org/pdf/2611.35270) · [Code](https://github.com/kliukovkin/multi-lora-serving-evaluation-study) |
| 2026-11-25 | **Looped Models are Fast Multi-Token Predictors**<br><sub>Ayhan Suleymanzade, Sean McLeish, Sehoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33896) · [PDF](https://arxiv.org/pdf/2611.33896) |
| 2026-11-24 | **LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training**<br><sub>Hanzhen Wang, Jiaming Xu, Guohao Dai</sub> | [arXiv](https://arxiv.org/abs/2611.33004) · [PDF](https://arxiv.org/pdf/2611.33004) |

<a id="attention-kv-cache"></a>

## Efficient Attention & KV Cache

高效 Attention、长上下文与 KV Cache 压缩 · **365 papers** · [Full archive](papers/attention-kv-cache.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference**<br><sub>Riccardo Zaccone, Avi Trost, Martín Bravo et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41819) · [PDF](https://arxiv.org/pdf/2611.41819) |
| 2026-11-30 | **From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs**<br><sub>Jiaqi Li, Guangming Wang, Shuntian Zheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41777) · [PDF](https://arxiv.org/pdf/2611.41777) · [Code](https://github.com/JiaqiLi404/TEC) |
| 2026-11-30 | **ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression**<br><sub>Daehyeon Choi, Sangwoo Youn, Chanho Park et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41446) · [PDF](https://arxiv.org/pdf/2611.41446) |
| 2026-11-30 | **HeadMem: Turning an LLM&#x27;s Retrieval Heads into a Compact Memory for Later Question**<br><sub>Qingsen Ma, Dianyun Wang, Jiahong Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41395) · [PDF](https://arxiv.org/pdf/2611.41395) |
| 2026-11-30 | **IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving**<br><sub>Yuzheng Wang, Yilong Luo, Junhao Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41127) · [PDF](https://arxiv.org/pdf/2611.41127) |
| 2026-11-30 | **Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning**<br><sub>Tiancheng Li, Qingyong Li, Minze Chen et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40679) · [PDF](https://arxiv.org/pdf/2611.40679) |
| 2026-11-30 | **EnLA: Enriching Linear Attention for Diffusion Transformers**<br><sub>Soumya Banerjee, Vinay Kumar Verma, Xiang Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40678) · [PDF](https://arxiv.org/pdf/2611.40678) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-30 | **KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches**<br><sub>Hangyu Liang, Zeyu Mi</sub> | [arXiv](https://arxiv.org/abs/2611.40469) · [PDF](https://arxiv.org/pdf/2611.40469) |
| 2026-11-30 | **PrefixChain: Compact Prefix Caching for Hybrid LLMs**<br><sub>Genglin Wang, Wangsong Yin, Liekang Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40264) · [PDF](https://arxiv.org/pdf/2611.40264) |
| 2026-11-29 | **Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding**<br><sub>Chao Fang, Xiaodong Liu, Robin Geens et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39994) · [PDF](https://arxiv.org/pdf/2611.39994) |
| 2026-11-29 | **RAVEL-KV: Request-Level Analysis of Violation Events in KV-Cache Compression**<br><sub>Saim Rehman, Muhammad Shafique</sub> | [arXiv](https://arxiv.org/abs/2611.39925) · [PDF](https://arxiv.org/pdf/2611.39925) |

<a id="decoding-reasoning"></a>

## Speculative Decoding & Efficient Reasoning

推测解码、并行解码与推理预算优化 · **213 papers** · [Full archive](papers/decoding-reasoning.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding**<br><sub>Ziyang Ma, Zihong Zhang, Lefei Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40301) · [PDF](https://arxiv.org/pdf/2611.40301) · [Code](https://github.com/whucs21Mzy/ReCue) |
| 2026-11-29 | **Forget Faster, Think Shorter: Efficient Reasoning from Recurrent Memory in Hybrid Language Models**<br><sub>Md Jueal Mia, M. Hadi Amini</sub> | [arXiv](https://arxiv.org/abs/2611.40077) · [PDF](https://arxiv.org/pdf/2611.40077) |
| 2026-11-29 | **Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding**<br><sub>Chao Fang, Xiaodong Liu, Robin Geens et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39994) · [PDF](https://arxiv.org/pdf/2611.39994) |
| 2026-11-28 | **Tetris: Accelerating Composable Test-Time Scaling on GPU-PIM Systems via Adaptive Mapping, Control, and Memory Management**<br><sub>Shengxuan Qiu, Haochen Huang, Tenghao Zhao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38943) · [PDF](https://arxiv.org/pdf/2611.38943) |
| 2026-11-28 | **JS$^2$: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference**<br><sub>Zijian Wen, Liangkun Chen, Jiamin Cao et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38629) · [PDF](https://arxiv.org/pdf/2611.38629) · [Code](https://github.com/Wenz0101/JS2) |
| 2026-11-28 | **AdaTree: Serving-Aware Adaptive Tree Construction for Speculative Decoding**<br><sub>Soohyun Cha, Jungi Lee, Jaewoong Sim</sub> | [arXiv](https://arxiv.org/abs/2611.38572) · [PDF](https://arxiv.org/pdf/2611.38572) |
| 2026-11-26 | **Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models**<br><sub>Vikhyath Kothamasu, Sandeep Kumar, Deepika Palagani</sub> | [arXiv](https://arxiv.org/abs/2611.36634) · [PDF](https://arxiv.org/pdf/2611.36634) |
| 2026-11-26 | **SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents**<br><sub>Guanxi Lu, Young D. Kwon, Miles Williams et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) |
| 2026-11-26 | **Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning**<br><sub>Ali Khoramfar, Mohammad Mahdi Salmani-Zarchi, Mohammad Javad Dousti et al.</sub> | [arXiv](https://arxiv.org/abs/2611.36166) · [PDF](https://arxiv.org/pdf/2611.36166) |
| 2026-11-25 | **Asymmetric Speculative Decoding: Unlocking In-Context Learning in Draft Models**<br><sub>Guang Huang, Zeyi Wen</sub> | [arXiv](https://arxiv.org/abs/2611.34010) · [PDF](https://arxiv.org/pdf/2611.34010) |
| 2026-11-25 | **Looped Models are Fast Multi-Token Predictors**<br><sub>Ayhan Suleymanzade, Sean McLeish, Sehoon Kim et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33896) · [PDF](https://arxiv.org/pdf/2611.33896) |
| 2026-11-25 | **ScanAR: Parallel Row-Scan Decoding for Efficient Image Generation in Unified Autoregressive Models**<br><sub>Jingen Qu, Xi Chen, Yingbo Tang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.33761) · [PDF](https://arxiv.org/pdf/2611.33761) |

<a id="llm-systems"></a>

## LLM Serving & Systems

LLM 推理服务、调度、卸载与分布式系统 · **388 papers** · [Full archive](papers/llm-systems.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models**<br><sub>Jiale Xin, Ke Li, Jiayi Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41374) · [PDF](https://arxiv.org/pdf/2611.41374) |
| 2026-11-30 | **IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving**<br><sub>Yuzheng Wang, Yilong Luo, Junhao Hu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41127) · [PDF](https://arxiv.org/pdf/2611.41127) |
| 2026-11-30 | **AdaptShift: Reducing GPU Energy in LLM Serving under Changing Loads and Variable Clock Transition Delays**<br><sub>Yunfan Cui, Kaixuan Zhang, Shuhao Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41045) · [PDF](https://arxiv.org/pdf/2611.41045) |
| 2026-11-30 | **Synchronous Verified Semantic Caching: An Empirical Study**<br><sub>Chengyou Xin, Maryam Aly Mohamed Aly Abouelseoud</sub> | [arXiv](https://arxiv.org/abs/2611.40702) · [PDF](https://arxiv.org/pdf/2611.40702) · [Code](https://github.com/imxinchengyou/CacheVerifier) |
| 2026-11-30 | **Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution**<br><sub>Huanlin Gao, Yantao Li, Shuting Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40667) · [PDF](https://arxiv.org/pdf/2611.40667) |
| 2026-11-30 | **Let2Gain: Efficient LLM Inference on 2.5D Chiplet Architecture using 2T Gain-Cell Memory**<br><sub>Arkapravo Ghosh, XinXin Wang, Shuhan Liu et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40538) · [PDF](https://arxiv.org/pdf/2611.40538) |
| 2026-11-30 | **KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches**<br><sub>Hangyu Liang, Zeyu Mi</sub> | [arXiv](https://arxiv.org/abs/2611.40469) · [PDF](https://arxiv.org/pdf/2611.40469) |
| 2026-11-30 | **TAMER: Taming Write Amplification and Wear to Extend High-Bandwidth Flash Lifetime for LLM Serving**<br><sub>Yi Sun, Weikai Xu, Shuzhang Zhong et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40457) · [PDF](https://arxiv.org/pdf/2611.40457) |
| 2026-11-30 | **PrefixChain: Compact Prefix Caching for Hybrid LLMs**<br><sub>Genglin Wang, Wangsong Yin, Liekang Zeng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40264) · [PDF](https://arxiv.org/pdf/2611.40264) |
| 2026-11-29 | **AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites**<br><sub>Hung-chun Lin, Ting-Wei Hsu, Ching-Lun Tai et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40049) · [PDF](https://arxiv.org/pdf/2611.40049) |
| 2026-11-29 | **PaSM: Parsimonious Certified Routing for Trustworthy Serving of Merged Language Models**<br><sub>Chong Tian, Chenxu Yang, Junyi Guan et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39813) · [PDF](https://arxiv.org/pdf/2611.39813) |
| 2026-11-29 | **Omni-modal Compression can be Surprisingly Simple**<br><sub>Zhiyuan Liang, Pengcheng Wang, Jianyu Zhang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39519) · [PDF](https://arxiv.org/pdf/2611.39519) · [Code](https://github.com/jerryliang24/Simple-Omni-Compression) |

<a id="diffusion-acceleration"></a>

## Diffusion Caching & Acceleration

扩散模型/DiT 的特征缓存、复用与采样加速 · **181 papers** · [Full archive](papers/diffusion-acceleration.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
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
| 2026-11-26 | **Anisotropic Feature Caching for Training-Free Long Video Generation**<br><sub>Yuze Wu, Yuhan Chen, Sujio Cheng et al.</sub> | [arXiv](https://arxiv.org/abs/2611.38065) · [PDF](https://arxiv.org/pdf/2611.38065) |
| 2026-11-26 | **DeltaStyle: Residual Reuse for Efficient Streaming Video Stylization**<br><sub>Naoto Nishida</sub> | [arXiv](https://arxiv.org/abs/2611.35664) · [PDF](https://arxiv.org/pdf/2611.35664) |

<a id="visual-generation"></a>

## Efficient Image & Video Generation

图像/视频生成的计算、显存与延迟优化 · **322 papers** · [Full archive](papers/visual-generation.md)

| Published | Paper & authors | Links |
|:---|:---|:---|
| 2026-11-30 | **LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control**<br><sub>Shu Han, Bohan Li, Shuaiwei Wang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41903) · [PDF](https://arxiv.org/pdf/2611.41903) |
| 2026-11-30 | **Scaling Mixture-of-Experts Image Generators with Better Representations**<br><sub>Junchen Liu, Wei Xiong, Ruofan Liang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781) |
| 2026-11-30 | **Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models**<br><sub>Arian Komaei Komae, Seyed Amir Kasaei, Matin Ghiasi et al.</sub> | [arXiv](https://arxiv.org/abs/2611.41004) · [PDF](https://arxiv.org/pdf/2611.41004) |
| 2026-11-30 | **OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation**<br><sub>Seungho Choi, Sanglim Han, Victoria Vesna et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40957) · [PDF](https://arxiv.org/pdf/2611.40957) |
| 2026-11-30 | **KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control**<br><sub>Mo Song, Sen Dong, Ruiliang Zhou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40827) · [PDF](https://arxiv.org/pdf/2611.40827) |
| 2026-11-30 | **Exceeding Structural Pruning for Diffusion Transformers without Training**<br><sub>Peizhen Zhang, Ziang Wu, Yang Li et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40797) · [PDF](https://arxiv.org/pdf/2611.40797) |
| 2026-11-30 | **DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes**<br><sub>Jiayi Xu, Zekai Gu, Yingshuang Zou et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40556) · [PDF](https://arxiv.org/pdf/2611.40556) |
| 2026-11-29 | **Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming**<br><sub>Henry Kam, Bingxuan Li, Colin Groth et al.</sub> | [arXiv](https://arxiv.org/abs/2611.40169) · [PDF](https://arxiv.org/pdf/2611.40169) |
| 2026-11-29 | **TSD: Few-Step Video Diffusion with Temporal Subspace Distillation**<br><sub>Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39940) · [PDF](https://arxiv.org/pdf/2611.39940) |
| 2026-11-29 | **RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions**<br><sub>Jialiang Feng, Shengxin Liu, Yong Du et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39933) · [PDF](https://arxiv.org/pdf/2611.39933) |
| 2026-11-29 | **Rethinking On-Policy Distillation in Diffusion Models: Phenomenology and Insights**<br><sub>Wei Chow, XiuYu Zhang, Yuxiang Wei et al.</sub> | [arXiv](https://arxiv.org/abs/2611.39838) · [PDF](https://arxiv.org/pdf/2611.39838) |
| 2026-11-29 | **CineCoder: Training Visual Coding Agents via Agentic RL for Consistent Multi-Shot Video Generation**<br><sub>Zexuan Yan, Yue Ma, Linfeng Zhang</sub> | [arXiv](https://arxiv.org/abs/2611.39699) · [PDF](https://arxiv.org/pdf/2611.39699) |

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
