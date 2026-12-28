# ICLR-2027-WSI-Papers

A curated list of whole-slide image (WSI) papers submitted to the ICLR 2027 main conference.

**全切片图像研究 · 83 篇**　[录用 16](#accepted-papers) · [拒稿 34](#rejected-papers) · [撤稿 31](#withdrawn-papers) · [桌拒 2](#desk-rejected-papers)

[跨领域 WSI 实验 · 7 篇](RELATED.md#benchmarks)　/　[相关计算病理研究 · 60 篇](RELATED.md#related-papers)　/　[全部 150 篇 CSV](papers.csv)　/　[2026 版](https://github.com/junjianli106/ICLR-2026-WSI-Papers)

点击论文标题查看 OpenReview 讨论，点击「决议」查看程序主席的决定。部分论文在作者答辩中补充了整张切片的实验细节，表中附有相应链接。

## Accepted Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [Every Scale Has Its Geometry: Rethinking Positional Encoding for Multi-Resolution Multiple Instance Learning](https://openreview.net/forum?id=B0gCltBp7d) | 多分辨率位置编码 | [PDF](https://openreview.net/pdf?id=B0gCltBp7d) · [决议](https://openreview.net/forum?id=B0gCltBp7d&noteId=k2U5wppwHe) |
| 2 | [One Tile, Multiple Instances: Rethinking MIL for Sparse Diagnostic Evidence](https://openreview.net/forum?id=XfaGuMOP77) | 细胞学切片中的稀疏证据 | [PDF](https://openreview.net/pdf?id=XfaGuMOP77) · [决议](https://openreview.net/forum?id=XfaGuMOP77&noteId=6mgnjRzkI2) |
| 3 | [TiltMIL: Learning Finite Statistics from Functional Bag Representations for Multiple Instance Learning](https://openreview.net/forum?id=jDGymN6uyq) | 用有限统计量表示实例集 | [PDF](https://openreview.net/pdf?id=jDGymN6uyq) · [决议](https://openreview.net/forum?id=jDGymN6uyq&noteId=VGfaFOzwxI) |
| 4 | [EC-MIL: Disentangling Evidence and Context for Intrinsic Instance-Level Explanations](https://openreview.net/forum?id=9OaxyDK21s) | 分解实例证据与上下文权重 | [PDF](https://openreview.net/pdf?id=9OaxyDK21s) · [决议](https://openreview.net/forum?id=9OaxyDK21s&noteId=5BywMmjGYd) |
| 5 | [SMART: Preserving Diagnostic Semantics for Unsupervised Domain Adaptation in Whole Slide Image Classification](https://openreview.net/forum?id=AzyMEGzxFy) | 跨机构无监督域适应 | [PDF](https://openreview.net/pdf?id=AzyMEGzxFy) · [决议](https://openreview.net/forum?id=AzyMEGzxFy&noteId=yg9xMlN2yO) |
| 6 | [What Makes High-Magnification Knowledge Transferable? A Study of Cross-Resolution Distillation in Whole-Slide Imaging](https://openreview.net/forum?id=EFrCRk03wb) | 跨倍率知识蒸馏 | [PDF](https://openreview.net/pdf?id=EFrCRk03wb) · [决议](https://openreview.net/forum?id=EFrCRk03wb&noteId=Cmnk5hfNMD) |
| 7 | [A Concept-Based Interpretability Benchmark for Pathology Foundation Models](https://openreview.net/forum?id=dv227oqMy3) | 用病理概念解释切片模型 · [答辩](https://openreview.net/forum?id=dv227oqMy3&noteId=HtofpmzSZd) | [PDF](https://openreview.net/pdf?id=dv227oqMy3) · [决议](https://openreview.net/forum?id=dv227oqMy3&noteId=OIRq0hn31R) |
| 8 | [Diagnosing spatial prediction in histology representations](https://openreview.net/forum?id=gocqaRjDgq) | 检验全片上下文对空间预测的贡献 · [答辩](https://openreview.net/forum?id=gocqaRjDgq&noteId=1NzLBXJUVf) | [PDF](https://openreview.net/pdf?id=gocqaRjDgq) · [决议](https://openreview.net/forum?id=gocqaRjDgq&noteId=YWJ57ai1wn) |
| 9 | [PV-WSI: Rethinking Pseudo-Video Learning for Whole Slide Image Segmentation via Spatial Discontinuity Modeling](https://openreview.net/forum?id=g0AInEyzuK) | 用伪视频建模图块之间的空间关系 | [PDF](https://openreview.net/pdf?id=g0AInEyzuK) · [决议](https://openreview.net/forum?id=g0AInEyzuK&noteId=Tbu5tB7ysA) |
| 10 | [Blind at Gigapixel Scale: Visual Information Utilization in MLLMs for Whole-Slide Images](https://openreview.net/forum?id=je6EuHVrID) | 检验多模态模型是否利用切片图像 | [PDF](https://openreview.net/pdf?id=je6EuHVrID) · [决议](https://openreview.net/forum?id=je6EuHVrID&noteId=XUgNatWXkr) |
| 11 | [Can the Evidence Reach the Answer? Diagnostic Reachability over Uncertain Evidence Graphs for Agentic Whole-Slide Reasoning.](https://openreview.net/forum?id=Zi3dAXjPqh) | 切片问答中的证据检索与推理 | [PDF](https://openreview.net/pdf?id=Zi3dAXjPqh) · [决议](https://openreview.net/forum?id=Zi3dAXjPqh&noteId=MFXk51briF) |
| 12 | [Learning When to Reconsider: Adequacy-Guided Inference-Time Interventions for Histopathology VLM Agents](https://openreview.net/forum?id=0AI7eJ8UZi) | 根据区域描述质量触发重新推理 | [PDF](https://openreview.net/pdf?id=0AI7eJ8UZi) · [决议](https://openreview.net/forum?id=0AI7eJ8UZi&noteId=3VyjXGiJe2) |
| 13 | [Ordinal Privileged Distillation for Histopathology-Only Survival Prediction](https://openreview.net/forum?id=gobTbfTWH2) | 用转录组蒸馏训练病理生存模型 | [PDF](https://openreview.net/pdf?id=gobTbfTWH2) · [决议](https://openreview.net/forum?id=gobTbfTWH2&noteId=2c9quK9eJh) |
| 14 | [SCOPE: Spectral-Conditioned Omic-Pathology Encoder for Interpretable Multimodal Cancer Survival Analysis](https://openreview.net/forum?id=mlS6HwwCm6) | 融合切片与基因表达预测生存 | [PDF](https://openreview.net/pdf?id=mlS6HwwCm6) · [决议](https://openreview.net/forum?id=mlS6HwwCm6&noteId=NhD82inmYX) |
| 15 | [AutoMarker: Outcome-Guided Discovery of Multiscale Biomarker Candidates](https://openreview.net/forum?id=P2yB4K092C) | 追溯与临床结局相关的多尺度标志物 | [PDF](https://openreview.net/pdf?id=P2yB4K092C) · [决议](https://openreview.net/forum?id=P2yB4K092C&noteId=TlQcMNbhHU) |
| 16 | [Prototype-Driven Fusion of Pathology and Spatial Transcriptomics for Interpretable Multiple Instance Learning](https://openreview.net/forum?id=B5VdkrAUP4) | 融合病理和空间转录组进行患者级预测 · [答辩](https://openreview.net/forum?id=B5VdkrAUP4&noteId=DASB4QKgsR) | [PDF](https://openreview.net/pdf?id=B5VdkrAUP4) · [决议](https://openreview.net/forum?id=B5VdkrAUP4&noteId=nD9Mj5ztht) |

## Rejected Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [AdaptMIL: Domain Adaptation for Multiple Instance Learning in Digital Pathology](https://openreview.net/forum?id=oWZdVPezj4) | 跨医院多实例学习 | [PDF](https://openreview.net/pdf?id=oWZdVPezj4) · [决议](https://openreview.net/forum?id=oWZdVPezj4&noteId=5Fjr3fOSht) |
| 2 | [Capability Is Not Utility: Context-Dependent Routing of Frozen Black-Box MIL Experts](https://openreview.net/forum?id=vL9V2KblVJ) | 为不同切片选择冻结的 MIL 专家 | [PDF](https://openreview.net/pdf?id=vL9V2KblVJ) · [决议](https://openreview.net/forum?id=vL9V2KblVJ&noteId=dAjEZh9IYR) |
| 3 | [Center-Primed Multiple Instance Learning for Reducing Shortcuts in Cross-Center Whole-Slide Image Classification](https://openreview.net/forum?id=1mWKbtLMPi) | 减少对医疗中心特征的依赖 | [PDF](https://openreview.net/pdf?id=1mWKbtLMPi) · [决议](https://openreview.net/forum?id=1mWKbtLMPi&noteId=7xO5OcHDNc) |
| 4 | [LENS: Learnable Edge Network Sparsification for Interpretable Histopathology](https://openreview.net/forum?id=korsDnLMIz) | 为切片图学习稀疏连接 | [PDF](https://openreview.net/pdf?id=korsDnLMIz) · [决议](https://openreview.net/forum?id=korsDnLMIz&noteId=p5aKqiW6ZL) |
| 5 | [Multi-Slide Views and Clustering-Inspired Memory Retrieval for Weakly Supervised Whole-Slide Image Classification](https://openreview.net/forum?id=L4TeIdYpvL) | 用跨切片检索辅助分类 | [PDF](https://openreview.net/pdf?id=L4TeIdYpvL) · [决议](https://openreview.net/forum?id=L4TeIdYpvL&noteId=q4itPuUxu0) |
| 6 | [OGPCMIL: Omics-Guided Prototype Calibration Multimodal Multiple Instance Learning for Few-Shot Whole Slide Image Subtyping of Rare Cancers](https://openreview.net/forum?id=67E2RLEbSx) | 组学引导的罕见癌症小样本分型 | [PDF](https://openreview.net/pdf?id=67E2RLEbSx) · [决议](https://openreview.net/forum?id=67E2RLEbSx&noteId=deYpFIfSBJ) |
| 7 | [One Query Is Enough: Adapting Frozen Multiple Instance Models](https://openreview.net/forum?id=zx3mLwGgKx) | 用单个查询调整冻结模型 | [PDF](https://openreview.net/pdf?id=zx3mLwGgKx) · [决议](https://openreview.net/forum?id=zx3mLwGgKx&noteId=Z2Cu0UfVVx) |
| 8 | [PathHunter: Hierarchical Evidence Acquisition for Weakly Supervised WSI Classification](https://openreview.net/forum?id=jn9A70AdqZ) | 分层选择诊断证据 | [PDF](https://openreview.net/pdf?id=jn9A70AdqZ) · [决议](https://openreview.net/forum?id=jn9A70AdqZ&noteId=2bjXNT4DlG) |
| 9 | [PPFuse: Fuse What Aligns, Preserve What Does Not](https://openreview.net/forum?id=o2wKMbCOMm) | 融合不同模型的图块表示 | [PDF](https://openreview.net/pdf?id=o2wKMbCOMm) · [决议](https://openreview.net/forum?id=o2wKMbCOMm&noteId=FKv5mr2MMl) |
| 10 | [Quantile-Domain Multiple Instance Learning for Whole-Slide Image Classification](https://openreview.net/forum?id=ZBTcoOiEqZ) | 基于分位数的实例聚合 | [PDF](https://openreview.net/pdf?id=ZBTcoOiEqZ) · [决议](https://openreview.net/forum?id=ZBTcoOiEqZ&noteId=LLBltpckDd) |
| 11 | [Semantic Prior-Guided Reinforced Region Reviewing for Whole Slide Image Analysis](https://openreview.net/forum?id=CS5kdOfyfm) | 由语义先验引导区域复查 | [PDF](https://openreview.net/pdf?id=CS5kdOfyfm) · [决议](https://openreview.net/forum?id=CS5kdOfyfm&noteId=z237yLdVu6) |
| 12 | [SlideTTT: Slide-Specific Test-Time Training for Generalizable Whole-Slide Images Analysis](https://openreview.net/forum?id=iu3jwnPmO8) | 逐张切片进行测试时训练 | [PDF](https://openreview.net/pdf?id=iu3jwnPmO8) · [决议](https://openreview.net/forum?id=iu3jwnPmO8&noteId=vrerFRQzJJ) |
| 13 | [Stabilizing Slide Representations for Continual Whole-Slide Image Learning: A Fixed Aggregation Map and Prototype Rehearsal](https://openreview.net/forum?id=CaVEpTW37H) | 持续学习与原型回放 | [PDF](https://openreview.net/pdf?id=CaVEpTW37H) · [决议](https://openreview.net/forum?id=CaVEpTW37H&noteId=TkuahyVcWs) |
| 14 | [Uncertainty Estimation in Pathology Foundation Models via Deep Mutual Learning](https://openreview.net/forum?id=43qWESc7mQ) | 用模型间分歧估计不确定性 | [PDF](https://openreview.net/pdf?id=43qWESc7mQ) · [决议](https://openreview.net/forum?id=43qWESc7mQ&noteId=jti0rPurPB) |
| 15 | [Beyond Appearance: Protein-Grounded Relational Reasoning for Structural Pathological Event Recognition](https://openreview.net/forum?id=qYb1QxxXMK) | 识别依赖组织结构的病理事件 · [答辩](https://openreview.net/forum?id=qYb1QxxXMK&noteId=91dtf5MHLH) | [PDF](https://openreview.net/pdf?id=qYb1QxxXMK) · [决议](https://openreview.net/forum?id=qYb1QxxXMK&noteId=HgvmGaycqJ) |
| 16 | [Cross-Scale Latent Predictive Pretraining for Whole-Slide Image](https://openreview.net/forum?id=ruXlRUW0iX) | 跨倍率潜在表示预测 | [PDF](https://openreview.net/pdf?id=ruXlRUW0iX) · [决议](https://openreview.net/forum?id=ruXlRUW0iX&noteId=gG5CZFMgkh) |
| 17 | [Density-Based Online Autocuration for Pathology Image Model Pre-Training](https://openreview.net/forum?id=wlkPAPOzCn) | 预训练时按形态密度筛选图块 | [PDF](https://openreview.net/pdf?id=wlkPAPOzCn) · [决议](https://openreview.net/forum?id=wlkPAPOzCn&noteId=GwXFqj6yGq) |
| 18 | [FACET: Rethinking Whole-Slide Foundation Models Through Task-Conditioned Views](https://openreview.net/forum?id=9iG2mbwDfh) | 按任务生成切片表示 | [PDF](https://openreview.net/pdf?id=9iG2mbwDfh) · [决议](https://openreview.net/forum?id=9iG2mbwDfh&noteId=u923W1fXu6) |
| 19 | [HiLO: Hierarchical Label-Aware Optimal Transport for Cross-Domain Alignment of Pathology Foundation Model Embeddings](https://openreview.net/forum?id=5zn6B7POtZ) | 跨域对齐病理特征 | [PDF](https://openreview.net/pdf?id=5zn6B7POtZ) · [决议](https://openreview.net/forum?id=5zn6B7POtZ&noteId=4ifyLGqTwu) |
| 20 | [Hyperbolic Vision-Language Model for Pathological Patch-Slide Representation](https://openreview.net/forum?id=HEMZmxpToi) | 在双曲空间对齐图块、切片与文本 | [PDF](https://openreview.net/pdf?id=HEMZmxpToi) · [决议](https://openreview.net/forum?id=HEMZmxpToi&noteId=D9O2l6BKZd) |
| 21 | [Post-Extraction Compression of Pathology Foundation-Model Embeddings: Storage, Fidelity, and Downstream Utility](https://openreview.net/forum?id=WyV00BlzED) | 评估图块特征压缩对下游任务的影响 | [PDF](https://openreview.net/pdf?id=WyV00BlzED) · [决议](https://openreview.net/forum?id=WyV00BlzED&noteId=tQigrw6m1b) |
| 22 | [Reassessing Spatial Context in Histopathology](https://openreview.net/forum?id=UztpX4EKqI) | 检查训练集与测试集之间的切片重叠 | [PDF](https://openreview.net/pdf?id=UztpX4EKqI) · [决议](https://openreview.net/forum?id=UztpX4EKqI&noteId=F3SDub4nQL) |
| 23 | [Representation Composition Matters: Analyzing and Fusing Pathology Foundation Models](https://openreview.net/forum?id=88gNXRMbfi) | 比较并融合多个病理基础模型 | [PDF](https://openreview.net/pdf?id=88gNXRMbfi) · [决议](https://openreview.net/forum?id=88gNXRMbfi&noteId=poSorIiiAG) |
| 24 | [WEAVE: Adaptive Patchification for Gigapixel Whole-Slide Images](https://openreview.net/forum?id=Vzm3Vb6hXm) | 自适应划分切片图块 | [PDF](https://openreview.net/pdf?id=Vzm3Vb6hXm) · [决议](https://openreview.net/forum?id=Vzm3Vb6hXm&noteId=tyr7JSNHrO) |
| 25 | [RePath: Zero-Shot Whole-Slide Tumor Segmentation via Intra-Slide Relational Affinity](https://openreview.net/forum?id=fsLNlky4pP) | 借助片内关系进行零样本肿瘤分割 | [PDF](https://openreview.net/pdf?id=fsLNlky4pP) · [决议](https://openreview.net/forum?id=fsLNlky4pP&noteId=Yi6jhX1kGp) |
| 26 | [A Pathology Generative Vision-Language Model with Native-Preserving Expert Injection](https://openreview.net/forum?id=8erCmxPJZj) | 病理视觉专家与切片问答 | [PDF](https://openreview.net/pdf?id=8erCmxPJZj) · [决议](https://openreview.net/forum?id=8erCmxPJZj&noteId=PsXfrG1cqQ) |
| 27 | [Look Beyond the Question: Preserve–Focus–Fuse for Whole-Slide Image Question Answering](https://openreview.net/forum?id=wpCptlcHSy) | 结合全片信息与问题相关区域 | [PDF](https://openreview.net/pdf?id=wpCptlcHSy) · [决议](https://openreview.net/forum?id=wpCptlcHSy&noteId=O6q7RuRoXh) |
| 28 | [PathMem: Toward Cognition-Aligned Memory Transformation for Pathology MLLMs](https://openreview.net/forum?id=XArkvfc1NN) | 用记忆模块辅助切片报告生成 | [PDF](https://openreview.net/pdf?id=XArkvfc1NN) · [决议](https://openreview.net/forum?id=XArkvfc1NN&noteId=8ofUlWziMb) |
| 29 | [M2U: MULTIMODAL-TO-UNIMODAL CROSS-MODAL GEOMETRY TRANSFER FOR CANCER PROGNOSIS](https://openreview.net/forum?id=w8tfP3wNRi) | 从多模态训练迁移到纯病理预测 | [PDF](https://openreview.net/pdf?id=w8tfP3wNRi) · [决议](https://openreview.net/forum?id=w8tfP3wNRi&noteId=pwffCtz8iK) |
| 30 | [Stacked Multimodal Fusion of Genetic and Histopathology Features for Survival Prediction in Breast Cancer](https://openreview.net/forum?id=pvVD1Poy0I) | 融合乳腺癌切片与基因表达风险评分 | [PDF](https://openreview.net/pdf?id=pvVD1Poy0I) · [决议](https://openreview.net/forum?id=pvVD1Poy0I&noteId=I7ZCUqrRVA) |
| 31 | [MoSPR: Histology-to-Gene Expression Prediction with Morpho-Spatial Macrostates and Low-Rank Expression Basis](https://openreview.net/forum?id=vQZnfvDjx3) | 用组织形态与空间模式预测表达 | [PDF](https://openreview.net/pdf?id=vQZnfvDjx3) · [决议](https://openreview.net/forum?id=vQZnfvDjx3&noteId=zl4pycwuVO) |
| 32 | [Structured Generative Modeling for Pixel-Level Multiplex Protein Prediction from H&E with ProDICE](https://openreview.net/forum?id=pnJ0zfsBFk) | 在结直肠癌切片上预测多重蛋白图 | [PDF](https://openreview.net/pdf?id=pnJ0zfsBFk) · [决议](https://openreview.net/forum?id=pnJ0zfsBFk&noteId=bNsHMxVFwm) |
| 33 | [Stack-JEPA: Molecular Graph Distillation for 3D Spatial Transcriptomics](https://openreview.net/forum?id=e0x5V8iofk) | 从整张 H&E 切片重建三维空间转录组 · [答辩](https://openreview.net/forum?id=e0x5V8iofk&noteId=oUtmNt8qDu) | [PDF](https://openreview.net/pdf?id=e0x5V8iofk) · [决议](https://openreview.net/forum?id=e0x5V8iofk&noteId=ipoDiwnXnh) |
| 34 | [StainFlash: Deep-Compression Linear-Attention Flow Matching with Pathological Representation Fusion for H&E-to-IHC Virtual Staining](https://openreview.net/forum?id=Ih5kfWjKYg) | 拼接高分辨率 HER2 虚拟染色切片 · [答辩](https://openreview.net/forum?id=Ih5kfWjKYg&noteId=sfu0IZh6De) | [PDF](https://openreview.net/pdf?id=Ih5kfWjKYg) · [决议](https://openreview.net/forum?id=Ih5kfWjKYg&noteId=RiIx4dACF5) |

## Withdrawn Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [BU-HIM: Bayesian Uncertainty-Guided Hard Instance Mining for Whole Slide Image Classification](https://openreview.net/forum?id=OAEfdo6EKr) | 贝叶斯难例挖掘 | [PDF](https://openreview.net/pdf?id=OAEfdo6EKr) |
| 2 | [CHARTER: Auditing Reference Substitution in Hierarchical Compact-Evidence Evaluation for Computational Pathology](https://openreview.net/forum?id=tU72mJUK9B) | 检查精简证据时预测基准是否改变 | [PDF](https://openreview.net/pdf?id=tU72mJUK9B) |
| 3 | [EnergyMIL: Multiple Instance Learning as Strongly Convex Energy Minimization for Whole-Slide Image Classification](https://openreview.net/forum?id=hDdfoTkyqC) | 将实例聚合表述为能量最小化 | [PDF](https://openreview.net/pdf?id=hDdfoTkyqC) |
| 4 | [Geometry-aware Multiple Instance Learning via a Shared Riemannian Metric for Few-Shot Whole-Slide Image Classification](https://openreview.net/forum?id=CttwZkmtKO) | 用共享黎曼度量做小样本分类 | [PDF](https://openreview.net/pdf?id=CttwZkmtKO) |
| 5 | [Learning Morphological Evidence Distributions for Whole-Slide Image Classification](https://openreview.net/forum?id=vv0YJ1dfLY) | 学习形态证据的分布 | [PDF](https://openreview.net/pdf?id=vv0YJ1dfLY) |
| 6 | [RLT: Learning from Relational Long Tails in Whole Slide Image Analysis](https://openreview.net/forum?id=fi3uuXMbqC) | 长尾类别与实例关系建模 | [PDF](https://openreview.net/pdf?id=fi3uuXMbqC) |
| 7 | [Statistical Testing for Multiple Instance Learning via Selective Inference with Applications to Computational Pathology](https://openreview.net/forum?id=RDABfhHRFa) | 对注意力选出的实例进行统计检验 | [PDF](https://openreview.net/pdf?id=RDABfhHRFa) |
| 8 | [Why Patch Selection Rarely Saves Compute, and How to Fix It](https://openreview.net/forum?id=iN20Jrwm4z) | 分析图块筛选的实际计算开销 | [PDF](https://openreview.net/pdf?id=iN20Jrwm4z) |
| 9 | [Can Protein-Derived Knowledge Improve Pathology Foundation Models?](https://openreview.net/forum?id=TYjix2jJUs) | 将蛋白质信息蒸馏到病理模型 | [PDF](https://openreview.net/pdf?id=TYjix2jJUs) |
| 10 | [Cell-level representations in pathology foundation models are a question of read-out](https://openreview.net/forum?id=TcBWsKcZeX) | 从切片特征读取单细胞表示 | [PDF](https://openreview.net/pdf?id=TcBWsKcZeX) |
| 11 | [Freeing Activation Memory for Task Adaptation of Pathology Foundation Models: Layer-Selective Freezing and Partial Low-Rank Adaptation](https://openreview.net/forum?id=MfU7S7JqQ6) | 减少病理基础模型微调显存 | [PDF](https://openreview.net/pdf?id=MfU7S7JqQ6) |
| 12 | [Label-Free Coreset Selection with Foundation Models for Efficient Annotationin Computational Pathology](https://openreview.net/forum?id=FY8uMFssZ9) | 无标签样本筛选与标注效率 | [PDF](https://openreview.net/pdf?id=FY8uMFssZ9) |
| 13 | [PathRet: Benchmarking Whole-Slide Image Retrieval Beyond Label Agreement](https://openreview.net/forum?id=8yGiMJsUCc) | 评价切片检索中的形态相关性 | [PDF](https://openreview.net/pdf?id=8yGiMJsUCc) |
| 14 | [One Agent, Many Stains: Agentic Ensemble Design for Multi-Stain Computational Pathology](https://openreview.net/forum?id=ktyEh7NgI2) | 整合同一病例的多种染色切片 | [PDF](https://openreview.net/pdf?id=ktyEh7NgI2) |
| 15 | [FOCAL: Agent-guided tissue masking by visual reconciliation of segmentation disagreements](https://openreview.net/forum?id=JXgGXRXCO0) | 自动核查组织区域掩膜 | [PDF](https://openreview.net/pdf?id=JXgGXRXCO0) |
| 16 | [HiNorm: Hierarchical Normality Learning for Whole-Slide Image Anomaly Detection](https://openreview.net/forum?id=p844Lb62By) | 切片异常检测与病灶定位 | [PDF](https://openreview.net/pdf?id=p844Lb62By) |
| 17 | [BioTrace: A Verifiable Pathology Agent for Tracing Molecular-to-Phenotype Evidence in Whole-Slide VQA](https://openreview.net/forum?id=Tw5cAKl9rl) | 从分子到表型的可追溯问答 | [PDF](https://openreview.net/pdf?id=Tw5cAKl9rl) |
| 18 | [Contamination, Prior, or Evidence? Decomposing and Training Evidence Use in Whole-Slide Vision–Language Models](https://openreview.net/forum?id=o3hO7x2lXq) | 区分视觉证据与模型先验 | [PDF](https://openreview.net/pdf?id=o3hO7x2lXq) |
| 19 | [Don't Trust, Verify: Multi-Agent Framework with Adversarial Evidence Cross-Examination for Whole Slide Image](https://openreview.net/forum?id=6E7fceXObY) | 多智能体交叉核查诊断证据 | [PDF](https://openreview.net/pdf?id=6E7fceXObY) |
| 20 | [PATHOARGUS: ADVANCING COMPREHENSIVE, EVIDENCE-GROUNDED VISUAL REASONING FROM GIGAPIXEL SLIDES TO MULTI-SLIDE CASES](https://openreview.net/forum?id=fEB0PMI7dD) | 从单张切片到多切片病例推理 | [PDF](https://openreview.net/pdf?id=fEB0PMI7dD) |
| 21 | [Pathology Harness: Evidence-Guided Diagnostic Finalization for Pathology Agents](https://openreview.net/forum?id=E2PGHZh4Hu) | 根据证据决定是否给出诊断 | [PDF](https://openreview.net/pdf?id=E2PGHZh4Hu) |
| 22 | [PlanPath: Exploration-Guided Orchestration for Patient-Level Pathology Reasoning](https://openreview.net/forum?id=7lYEQdIk9D) | 搜索多张切片并进行患者级推理 | [PDF](https://openreview.net/pdf?id=7lYEQdIk9D) |
| 23 | [WholeSight: Learning to Think with Whole Slide Images](https://openreview.net/forum?id=L5rjjJRN6a) | 在切片上学习主动探索 | [PDF](https://openreview.net/pdf?id=L5rjjJRN6a) |
| 24 | [XPathAgent: Concept-to-Evidence Reasoning via Reliability-Guided Routing on Heterogeneous Pathology tools](https://openreview.net/forum?id=O5T5zArbMJ) | 按问题和可靠性选择病理工具 | [PDF](https://openreview.net/pdf?id=O5T5zArbMJ) |
| 25 | [DualRE-Surv: Dual-Path Complementary Fusion of Representation and Evidence for Multimodal Cancer Survival Prediction](https://openreview.net/forum?id=9nLpY6c11X) | 融合表示与证据预测生存 | [PDF](https://openreview.net/pdf?id=9nLpY6c11X) |
| 26 | [ES4SURV: AN EVIDENCE-SEEKING MULTIMODAL LARGE LANGUAGE MODEL FOR WHOLE-SLIDE SURVIVAL PREDICTION](https://openreview.net/forum?id=Tj5JyQfsRL) | 从整张切片寻找生存预测证据 | [PDF](https://openreview.net/pdf?id=Tj5JyQfsRL) |
| 27 | [MM-HAGT: Hierarchical Graph Transformers Conditioned on Incomplete Clinical Data for Whole-Slide Images](https://openreview.net/forum?id=rRBgWMCrxD) | 临床记录不完整时的病理分期 | [PDF](https://openreview.net/pdf?id=rRBgWMCrxD) |
| 28 | [MSSF-Surv: Multimodal State-Space Fusion for Cancer Survival Prediction](https://openreview.net/forum?id=tCFKQ1Hl3c) | 用状态空间模型融合切片和组学 | [PDF](https://openreview.net/pdf?id=tCFKQ1Hl3c) |
| 29 | [Prototyping Progressive Survival-Risk into Cross-Modal Representation Learning for Multimodal Cancer Survival Prediction](https://openreview.net/forum?id=LLdQU1XxoF) | 用生存风险原型指导跨模态学习 | [PDF](https://openreview.net/pdf?id=LLdQU1XxoF) |
| 30 | [MIST: Multi-Scale Spatial Context for Gene Expression Prediction from Histology](https://openreview.net/forum?id=d6vQjACNGy) | 融合局部邻域与全片信息预测表达 | [PDF](https://openreview.net/pdf?id=d6vQjACNGy) |
| 31 | [Single-Cell Spatial Transcriptomics Prediction from Histology with Multi-Scale Experts](https://openreview.net/forum?id=cNAOHSY984) | 整合细胞、图块和全片信息 · [答辩](https://openreview.net/forum?id=cNAOHSY984&noteId=ll2gd0veBz) | [PDF](https://openreview.net/pdf?id=cNAOHSY984) |

## Desk Rejected Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [MeMAW: Learning How to Remember from Slide-Level Supervision for WSI Agents](https://openreview.net/forum?id=KpONV0dGFH) | 从切片级监督学习智能体记忆 | [PDF](https://openreview.net/pdf?id=KpONV0dGFH) |
| 2 | [One Slide Is Not One Patient: Patient-Grouped Benchmarking of Foundation Models for Microsatellite Instability Detection](https://openreview.net/forum?id=qaYNLCeuba) | 按患者划分数据评估微卫星不稳定性 | [PDF](https://openreview.net/pdf?id=qaYNLCeuba) |

## Scope and sources

**收录范围**　主表收录以整张病理切片、切片级表示或多切片病例为研究对象的主会投稿。切片级实验可见于摘要、关键词或作者回复。使用 WSI 作为多领域测试之一的论文，以及研究组织图块、单细胞、染色或空间组学的相关工作，另列于[附录](RELATED.md)。

**筛选方法**　检索 [ICLR 2027 主会](https://openreview.net/group?id=ICLR.cc/2027/Conference)投稿的标题、摘要、关键词和简述，结合公开讨论核对边界案例。检索词包括 `WSI`、`whole slide`、`gigapixel`、`slide-level`、`histopathology`、`multiple instance learning`、`CAMELYON` 和 `TCGA`。同一 OpenReview 论坛只收录一次。仅在正文中提及相关实验的工作可能遗漏。

**状态核对**　按论坛 ID 将 [2026-12-21 的公开投稿与决议快照](https://github.com/quanphamnus/iclr-review-crawler/tree/efda4b3eb13d7f3818747edb4706f6bb0222503e/data/iclr2027)中的 `papers_full.csv.gz` 和 `decisions.csv.gz` 对齐。录用与拒稿取自程序主席的 *Paper Decision*，撤稿与桌拒取自 OpenReview 的投稿状态。遇到后续变更，请以原论坛为准。

最后核对于 2026-12-28 · [ICLR 2027 日程](https://iclr.cc/Conferences/2027/Dates) · [补充或纠错](https://github.com/junjianli106/ICLR-2027-WSI-Papers/issues)
