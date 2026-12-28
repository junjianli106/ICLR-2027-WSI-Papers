# ICLR 2027 · Related Papers

[返回 WSI 主表](README.md)　/　[全部论文 CSV](papers.csv)

这里的 67 篇论文单独统计。标题链接到 OpenReview，部分条目附作者对切片实验的说明。

## Benchmarks

以下 7 篇研究在多个领域或任务上验证方法，其中一部分实验涉及 WSI 或来自 WSI 的证据。CSV 中对应 `Benchmark`。

| # | 状态 | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- | --- |
| 1 | 录用 | [UltraVR: A Diagnostic Ultra-Resolution Image–VQA Benchmark for Evidence-Grounded Reasoning](https://openreview.net/forum?id=npujifLssB) | 超高分辨率问答中的病理子任务 | [PDF](https://openreview.net/pdf?id=npujifLssB) · [决议](https://openreview.net/forum?id=npujifLssB&noteId=5Iy2t02Qex) |
| 2 | 录用 | [RIM-Hash: Retrievable Information Maximization Based Multiresolution Hash Encoding for Parameter-Efficient Signal Fitting](https://openreview.net/forum?id=AbstEvyxI3) | 在四张 WSI 上测试多分辨率哈希表示 · [答辩](https://openreview.net/forum?id=AbstEvyxI3&noteId=nQLGbbo5Au) | [PDF](https://openreview.net/pdf?id=AbstEvyxI3) · [决议](https://openreview.net/forum?id=AbstEvyxI3&noteId=60dX3nvTdB) |
| 3 | 拒稿 | [CodeLancet: Internalizing Physician Skills for Diagnosis via Agentic Coding](https://openreview.net/forum?id=JD3XLNNlwi) | 通过代码操作图像完成诊断，含病理任务 | [PDF](https://openreview.net/pdf?id=JD3XLNNlwi) · [决议](https://openreview.net/forum?id=JD3XLNNlwi&noteId=TBMM9thZwM) |
| 4 | 拒稿 | [Contextualize to Generate: Hierarchical Semantic Organization for Vision–Language Generation](https://openreview.net/forum?id=z50CbexNPw) | 在切片报告生成和通用图像描述上评估 | [PDF](https://openreview.net/pdf?id=z50CbexNPw) · [决议](https://openreview.net/forum?id=z50CbexNPw&noteId=loK8lN4qWd) |
| 5 | 拒稿 | [SEAM: Reproducibility, Auditability, and Stability for Agentic LLM Systems](https://openreview.net/forum?id=gyfgLrrZMc) | 用 CAMELYON17 切片热图验证执行一致性 | [PDF](https://openreview.net/pdf?id=gyfgLrrZMc) · [决议](https://openreview.net/forum?id=gyfgLrrZMc&noteId=PVT4Tp7Sp5) |
| 6 | 拒稿 | [DENO: Signed Determinantal Evidence Pooling for Correlated Multiple-Instance Learning](https://openreview.net/forum?id=cVzyEuOJ9y) | 在前列腺切片上加测多实例池化 · [答辩](https://openreview.net/forum?id=cVzyEuOJ9y&noteId=PZO2wyllQ5) | [PDF](https://openreview.net/pdf?id=cVzyEuOJ9y) · [决议](https://openreview.net/forum?id=cVzyEuOJ9y&noteId=WOMy1rSdPj) |
| 7 | 拒稿 | [When Should an AI Agent Change Its Mind? Counterfactual Evaluation of Multimodal Evidence Reasoning with Contrast-Persistence Tests](https://openreview.net/forum?id=JbASeXvCwZ) | 使用来自 H&E 切片的多模态证据 · [答辩](https://openreview.net/forum?id=JbASeXvCwZ&noteId=a1CsD9FD10) | [PDF](https://openreview.net/pdf?id=JbASeXvCwZ) · [决议](https://openreview.net/forum?id=JbASeXvCwZ&noteId=QTb90h3BPD) |

## Related Papers

以下 60 篇涉及组织图像、病理模型或空间组学。部分方法在图块或细胞尺度上运行，部分论文的公开描述不足以确认是否进行全片分析。CSV 中对应 `Related`。

[录用 11](#accepted-papers) · [拒稿 26](#rejected-papers) · [撤稿 21](#withdrawn-papers) · [桌拒 2](#desk-rejected-papers)

### Accepted Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [PHISA: Polarized Hypergraphs Induce Spectral Adaptation of Biomedical LLMs for Survival Prediction](https://openreview.net/forum?id=bVFnejIBJz) | 组织区域超图与分子特征融合 | [PDF](https://openreview.net/pdf?id=bVFnejIBJz) · [决议](https://openreview.net/forum?id=bVFnejIBJz&noteId=Guk4QlGBna) |
| 2 | [VAST: Verified Asymmetric Supervision Transfer for Histology-Based Spatial Transcriptomics](https://openreview.net/forum?id=nqNcrLiGRA) | 用辅助基因监督改进空间表达预测 | [PDF](https://openreview.net/pdf?id=nqNcrLiGRA) · [决议](https://openreview.net/forum?id=nqNcrLiGRA&noteId=SLDQ6f3syx) |
| 3 | [CellHIST: A Cell-Centric Dataset and Benchmark for Weakly-Supervised Virtual Spatial Transcriptomics from Histopathology](https://openreview.net/forum?id=mAdpRnGpPp) | 基于细胞的虚拟空间转录组基准 | [PDF](https://openreview.net/pdf?id=mAdpRnGpPp) · [决议](https://openreview.net/forum?id=mAdpRnGpPp&noteId=JZVDhDoqCq) |
| 4 | [Every Gene Count Has a Platform and a Slide: Measurement-Aware Observation Model for H&E-to-Spatial-Transcriptomics Prediction](https://openreview.net/forum?id=E6NwtxX4HC) | 建模平台与切片之间的测量差异 | [PDF](https://openreview.net/pdf?id=E6NwtxX4HC) · [决议](https://openreview.net/forum?id=E6NwtxX4HC&noteId=bxtpHlmJPX) |
| 5 | [GeneFlowV2: RNA-Controllable Histology Generation and Counterfactual Editing](https://openreview.net/forum?id=UjbhM3TSyJ) | RNA 引导的组织图像生成与编辑 | [PDF](https://openreview.net/pdf?id=UjbhM3TSyJ) · [决议](https://openreview.net/forum?id=UjbhM3TSyJ&noteId=C1wTlV5iHq) |
| 6 | [Fine-Grained and Reliable Cell Classification from Pathology Images](https://openreview.net/forum?id=V3eOjjQapB) | 基于病理图像的精细细胞分类 | [PDF](https://openreview.net/pdf?id=V3eOjjQapB) · [决议](https://openreview.net/forum?id=V3eOjjQapB&noteId=dTVv2CbhxT) |
| 7 | [LiNA: Rethinking Shape Capacity for Efficient Nuclei Analysis](https://openreview.net/forum?id=ms8Vo8fyAZ) | 细胞核形状解码与实例分析 | [PDF](https://openreview.net/pdf?id=ms8Vo8fyAZ) · [决议](https://openreview.net/forum?id=ms8Vo8fyAZ&noteId=3cU6BDZjig) |
| 8 | [ViO-Align: A Decoupled Vision-Omics Alignment Method for In Situ Cell Phenotyping](https://openreview.net/forum?id=vINo6SRiV2) | 用视觉和组学特征识别细胞表型 | [PDF](https://openreview.net/pdf?id=vINo6SRiV2) · [决议](https://openreview.net/forum?id=vINo6SRiV2&noteId=vkMFBBhCqu) |
| 9 | [Perturb-Path: Benchmarking H&E Pathology Foundation Models with in vivo Genetic Perturbations in a Lung Cancer Model](https://openreview.net/forum?id=knpNnJ4JPS) | 用小鼠肺癌遗传扰动评估病理模型 | [PDF](https://openreview.net/pdf?id=knpNnJ4JPS) · [决议](https://openreview.net/forum?id=knpNnJ4JPS&noteId=V9D4DMqJ71) |
| 10 | [Post-hoc Robustification of Pathology Foundation Models with a Vision-Language Judge](https://openreview.net/forum?id=TFsYuNqlg6) | 用视觉语言模型减弱采集偏差 | [PDF](https://openreview.net/pdf?id=TFsYuNqlg6) · [决议](https://openreview.net/forum?id=TFsYuNqlg6&noteId=S4riJEycUA) |
| 11 | [See, Measure, and Reason: Learning Visually Grounded Reasoning in Pathology](https://openreview.net/forum?id=n1xXjf8D7H) | 用可测量的形态特征支持病理推理 | [PDF](https://openreview.net/pdf?id=n1xXjf8D7H) · [决议](https://openreview.net/forum?id=n1xXjf8D7H&noteId=g953wJuG4I) |

### Rejected Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [Global-to-Instance Structural Alignment for Pathway-based Multi-view Learning in Multimodal Cancer Survival Prediction](https://openreview.net/forum?id=j5IK9kCF5j) | 融合组织图像与基因通路预测生存 | [PDF](https://openreview.net/pdf?id=j5IK9kCF5j) · [决议](https://openreview.net/forum?id=j5IK9kCF5j&noteId=PJnf7yGMUE) |
| 2 | [The loss or the architecture? What matters in survival analysis with competing risks](https://openreview.net/forum?id=eBYAPpLLAE) | 比较生存模型损失函数与网络结构 | [PDF](https://openreview.net/pdf?id=eBYAPpLLAE) · [决议](https://openreview.net/forum?id=eBYAPpLLAE&noteId=rm4IlybWZ3) |
| 3 | [In-Context Multiple Instance Learning](https://openreview.net/forum?id=58V0Nfj7uL) | 涵盖病理任务的上下文多实例学习 · [答辩](https://openreview.net/forum?id=58V0Nfj7uL&noteId=LZq3w3F3Kz) | [PDF](https://openreview.net/pdf?id=58V0Nfj7uL) · [决议](https://openreview.net/forum?id=58V0Nfj7uL&noteId=4gUbBjq0us) |
| 4 | [Forecasting When Test-Time Adaptation Will Fail](https://openreview.net/forum?id=coNon6NlKF) | 按切片顺序评估测试时适应 | [PDF](https://openreview.net/pdf?id=coNon6NlKF) · [决议](https://openreview.net/forum?id=coNon6NlKF&noteId=pvgGdal1cC) |
| 5 | [ABD-TDA:Attention-Based Deep and Topological Feature Fusion for Histopathological Cancer Classification](https://openreview.net/forum?id=qCIvBwfHqO) | 融合深度与拓扑特征进行癌症分类 | [PDF](https://openreview.net/pdf?id=qCIvBwfHqO) · [决议](https://openreview.net/forum?id=qCIvBwfHqO&noteId=JnNHduZ0vH) |
| 6 | [Selective prediction forgetting for adaptation of weakly supervised localization of histology images](https://openreview.net/forum?id=z4CecTYFBi) | 跨域组织图像的弱监督定位 | [PDF](https://openreview.net/pdf?id=z4CecTYFBi) · [决议](https://openreview.net/forum?id=z4CecTYFBi&noteId=8DXIwdVJfU) |
| 7 | [EM-OPD: Evidence-Conditioned Multi-Expert On-Policy Distillation for Pathology Report Generation](https://openreview.net/forum?id=xaEwkHcpqE) | 蒸馏多专家知识以生成病理报告 | [PDF](https://openreview.net/pdf?id=xaEwkHcpqE) · [决议](https://openreview.net/forum?id=xaEwkHcpqE&noteId=vOoW4rzc2I) |
| 8 | [PaRa-OPD: Pathology Reward-Aware On-Policy Distillation via Token-Level Supervision Reweighting](https://openreview.net/forum?id=FP81YwxyaC) | 病理推理中的词元级奖励加权 | [PDF](https://openreview.net/pdf?id=FP81YwxyaC) · [决议](https://openreview.net/forum?id=FP81YwxyaC&noteId=fZ7wyAvING) |
| 9 | [PathWeaver: Enhancing Diagnostic Reasoning in Pathology Vision-Language Models with Explicit Reasoning Graphs](https://openreview.net/forum?id=3l94wspX0F) | 用显式推理图追踪病理证据 | [PDF](https://openreview.net/pdf?id=3l94wspX0F) · [决议](https://openreview.net/forum?id=3l94wspX0F&noteId=szZXuzg6F6) |
| 10 | [When Can Expert Corrections Be Trusted? Evidence, Limits, and Risk-Controlled Decisions Across Environments](https://openreview.net/forum?id=1vxpG0KRbs) | 评估细胞分类中的专家修正 | [PDF](https://openreview.net/pdf?id=1vxpG0KRbs) · [决议](https://openreview.net/forum?id=1vxpG0KRbs&noteId=0Actg1dkGZ) |
| 11 | [Structured Semantic Consistency for Unsupervised Cross-Domain Nuclei Segmentation](https://openreview.net/forum?id=3EfjZx1d3F) | 细胞核分割的跨域语义一致性 | [PDF](https://openreview.net/pdf?id=3EfjZx1d3F) · [决议](https://openreview.net/forum?id=3EfjZx1d3F&noteId=zDxv6HMO6g) |
| 12 | [Type-Aware Representation Learning with Dual-Teacher Consistency for Label-Efficient Nuclei Segmentation](https://openreview.net/forum?id=NrBHkKfUFG) | 用双教师策略减少细胞核标注需求 | [PDF](https://openreview.net/pdf?id=NrBHkKfUFG) · [决议](https://openreview.net/forum?id=NrBHkKfUFG&noteId=UFo1yhaxjK) |
| 13 | [Beyond Spatial Correspondence: Optical-Density-Guided Marginal and Relational Learning for Weakly-Paired H&E-to-IHC Virtual Staining](https://openreview.net/forum?id=O8hDBz5nN0) | 弱配对 H&E 到 IHC 虚拟染色 | [PDF](https://openreview.net/pdf?id=O8hDBz5nN0) · [决议](https://openreview.net/forum?id=O8hDBz5nN0&noteId=NoExQSfl6X) |
| 14 | [PixStain: Pixel-Space Diffusion with Cross-View Representation Alignment for Virtual Staining](https://openreview.net/forum?id=C3O6t9AxWf) | 在像素空间进行虚拟染色 | [PDF](https://openreview.net/pdf?id=C3O6t9AxWf) · [决议](https://openreview.net/forum?id=C3O6t9AxWf&noteId=cNz3G8St8B) |
| 15 | [GLoDe: Global–Local Decomposition for Histology-based Spatial Gene Expression Prediction](https://openreview.net/forum?id=pb2bVsK00P) | 分离片间与片内表达差异 | [PDF](https://openreview.net/pdf?id=pb2bVsK00P) · [决议](https://openreview.net/forum?id=pb2bVsK00P&noteId=oTUKofzugn) |
| 16 | [RESOLVE: Residual Decomposition with Single-Cell Prototype Guidance for Spatial Gene Expression Prediction](https://openreview.net/forum?id=0glnKzXzRn) | 用单细胞原型预测表达残差 | [PDF](https://openreview.net/pdf?id=0glnKzXzRn) · [决议](https://openreview.net/forum?id=0glnKzXzRn&noteId=1GMI7Z3Hua) |
| 17 | [Sparse RNA Prompts Calibrate Spatial Gene Expression from Histology](https://openreview.net/forum?id=JPlwki2skA) | 用少量 RNA 观测校准空间表达 | [PDF](https://openreview.net/pdf?id=JPlwki2skA) · [决议](https://openreview.net/forum?id=JPlwki2skA&noteId=KwkaUlnFFu) |
| 18 | [CALIBRE: Fold-Calibrated Readouts for Frozen Pathology Encoders](https://openreview.net/forum?id=NACcK691ek) | 校准冻结编码器对空间表达的预测 | [PDF](https://openreview.net/pdf?id=NACcK691ek) · [决议](https://openreview.net/forum?id=NACcK691ek&noteId=VjpiL1KvRV) |
| 19 | [EPS quantifies the predictability of gene expression from histology images](https://openreview.net/forum?id=wbpMPbEkes) | 评估组织形态能预测哪些基因 | [PDF](https://openreview.net/pdf?id=wbpMPbEkes) · [决议](https://openreview.net/forum?id=wbpMPbEkes&noteId=gcL2J0C4j8) |
| 20 | [MANGO: Flow Matching on the Multiplicative Geometry of Gene Expression for Spatial Transcriptomics Prediction from Histology](https://openreview.net/forum?id=ZoLWFGhYdt) | 在基因表达空间进行流匹配 | [PDF](https://openreview.net/pdf?id=ZoLWFGhYdt) · [决议](https://openreview.net/forum?id=ZoLWFGhYdt&noteId=I80UZeWLM0) |
| 21 | [Molecularly Guided Tissue Segmentation and Recognition in Spatial Transcriptomics](https://openreview.net/forum?id=0BqlnFRcZS) | 用分子信息辅助组织分区 | [PDF](https://openreview.net/pdf?id=0BqlnFRcZS) · [决议](https://openreview.net/forum?id=0BqlnFRcZS&noteId=Noi3TWd6L6) |
| 22 | [NeighborMIF: Reference-Guided Cross-Section Molecular Transfer for Multiplex Immunofluorescence Recovery](https://openreview.net/forum?id=cLndIHFADa) | 跨组织切片恢复多重免疫荧光 | [PDF](https://openreview.net/pdf?id=cLndIHFADa) · [决议](https://openreview.net/forum?id=cLndIHFADa&noteId=SfZW9mKZwy) |
| 23 | [Per-spot semantic conditioning for H&E to spatial-transcriptomics generation](https://openreview.net/forum?id=ErE4Gqfek5) | 按空间位点进行条件生成 | [PDF](https://openreview.net/pdf?id=ErE4Gqfek5) · [决议](https://openreview.net/forum?id=ErE4Gqfek5&noteId=pf2YvfRO7v) |
| 24 | [Predicting Spatial Gene Expression from Histology with a Single-Cell Reference and Orthogonal Residuals](https://openreview.net/forum?id=bbugBNTSJb) | 用单细胞参照预测空间表达 | [PDF](https://openreview.net/pdf?id=bbugBNTSJb) · [决议](https://openreview.net/forum?id=bbugBNTSJb&noteId=izvHIwwFPa) |
| 25 | [SCOR: A Section-Centered Objective for Gene Expression Prediction from Histology](https://openreview.net/forum?id=P4VA7m8nL2) | 以组织切片为单位优化表达预测 | [PDF](https://openreview.net/pdf?id=P4VA7m8nL2) · [决议](https://openreview.net/forum?id=P4VA7m8nL2&noteId=tLPh7SPZtJ) |
| 26 | [Spatial Transcriptomics Super-Resolution via Dual-Adaptive Multimodal Learning](https://openreview.net/forum?id=8hdbsagylT) | 组织形态引导的转录组超分辨率 | [PDF](https://openreview.net/pdf?id=8hdbsagylT) · [决议](https://openreview.net/forum?id=8hdbsagylT&noteId=kZIiSbj0Oo) |

### Withdrawn Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [FROM HIERARCHICAL FUSION TO PROGNOSTIC STATE REFINEMENT: MULTIMODAL SURVIVAL ANALYSIS ALONG THE TRANSCRIPTOME–PROTEOME– HISTOLOGY HIERARCHY](https://openreview.net/forum?id=G76K2nShou) | 融合转录组、蛋白组与组织形态 | [PDF](https://openreview.net/pdf?id=G76K2nShou) |
| 2 | [MedCTA: A benchmark for Clinical Tool Agents](https://openreview.net/forum?id=4g1sCnxRlH) | 含病理切片的临床工具调用基准 | [PDF](https://openreview.net/pdf?id=4g1sCnxRlH) |
| 3 | [MultiMagNet: Multi-Magnification Fusion with Availability Masking, Magnitude Dropout, and Feature Alignment Regularisation for Robust Breast Cancer Histopathology Classification](https://openreview.net/forum?id=ogfxZ1EZdq) | 多倍率乳腺组织图像分类 | [PDF](https://openreview.net/pdf?id=ogfxZ1EZdq) |
| 4 | [FFM-CP: Few-Shot Fusion of Foundation Models for Computational Pathology](https://openreview.net/forum?id=8iHjdYdV9W) | 小样本融合病理基础模型 | [PDF](https://openreview.net/pdf?id=8iHjdYdV9W) |
| 5 | [FIRM: Morphology-Guided Residual Experts for Fine-Grained Pathology Image Synthesis](https://openreview.net/forum?id=V8sMwYnf4f) | 细粒度病理图像合成 | [PDF](https://openreview.net/pdf?id=V8sMwYnf4f) |
| 6 | [GeoGCD: Geometry-Aware Prototype Learning for Histopathology Generalized Cancer Category Discovery](https://openreview.net/forum?id=vvhyuAth53) | 病理图像中的新类别发现 | [PDF](https://openreview.net/pdf?id=vvhyuAth53) |
| 7 | [Cell2Case: A Unified Multi-Task Model from Cell-Level Perception to Patient-Level Diagnosis](https://openreview.net/forum?id=ZNvx8j0wpp) | 从细胞特征到患者级血液病诊断 | [PDF](https://openreview.net/pdf?id=ZNvx8j0wpp) |
| 8 | [CellDisc: Boosting Virtual Staining via Cell Segmentation-Guided Discrimination](https://openreview.net/forum?id=ed75QNMnHN) | 用细胞分割引导虚拟染色 | [PDF](https://openreview.net/pdf?id=ed75QNMnHN) |
| 9 | [MagicStain: High-Fidelity Pathology Image Virtual Staining via Guided Single-Step Diffusion](https://openreview.net/forum?id=Skns3xhSEe) | 用单步扩散进行虚拟染色 | [PDF](https://openreview.net/pdf?id=Skns3xhSEe) |
| 10 | [Is H&E Image-to-Spatial Transcriptomics Simpler Than It Looks?](https://openreview.net/forum?id=o3272szIhN) | 分解切片内外的基因表达预测误差 | [PDF](https://openreview.net/pdf?id=o3272szIhN) |
| 11 | [BRIDGE: Bridging Histology and Spatial Gene Expression with Latent Co-Expression Programs](https://openreview.net/forum?id=FaiVpJmrvO) | 用潜在共表达程序整合图像与基因 | [PDF](https://openreview.net/pdf?id=FaiVpJmrvO) |
| 12 | [Depth-Resolved Gene Expression Estimation from Tissue Morphology and Sparse Spatial Transcriptomics](https://openreview.net/forum?id=p6ES8KlbFG) | 从组织形态和稀疏观测预测深度方向的表达 | [PDF](https://openreview.net/pdf?id=p6ES8KlbFG) |
| 13 | [From Histology to Cell Sentences: Visual Soft-Prompts for Long-Horizon Ranked Gene Expression](https://openreview.net/forum?id=9a7FFZI6r7) | 从组织图像预测基因表达排序 | [PDF](https://openreview.net/pdf?id=9a7FFZI6r7) |
| 14 | [GASP: Gene-Aware Spatial Predictor for Histology-based Transcriptomics](https://openreview.net/forum?id=iKRFXlinpT) | 基因感知的表达预测 | [PDF](https://openreview.net/pdf?id=iKRFXlinpT) |
| 15 | [GeneRoute: From Gene Knowledge to Histological Evidence for Spatial Gene Expression Prediction](https://openreview.net/forum?id=e42HMMzlG1) | 用基因知识选择组织学证据 | [PDF](https://openreview.net/pdf?id=e42HMMzlG1) |
| 16 | [HyBoxST: Coupling Hyperbolic Spatial Representations with Molecular Program Boxes for Transcriptomics Prediction from Histology](https://openreview.net/forum?id=fplfjjm32y) | 用双曲空间表示基因调控程序 | [PDF](https://openreview.net/pdf?id=fplfjjm32y) |
| 17 | [Knowledge-Guided Semantic Confusion-Aware and Reliable Spatial Gradient Learning for Cell Abundance Prediction from H&E Images](https://openreview.net/forum?id=ewSGxWnGny) | 从 H&E 图像预测细胞丰度 | [PDF](https://openreview.net/pdf?id=ewSGxWnGny) |
| 18 | [Large Language Models as Empirical Bayes Priors for Spatial Gene Expression Prediction](https://openreview.net/forum?id=NwkGPrepgq) | 用语言模型提供空间表达先验 | [PDF](https://openreview.net/pdf?id=NwkGPrepgq) |
| 19 | [Octave: Scale-Resolved Evaluation of Spatial Gene Expression Prediction from Histology](https://openreview.net/forum?id=KhRBWBZrwR) | 按空间尺度评估表达预测 | [PDF](https://openreview.net/pdf?id=KhRBWBZrwR) |
| 20 | [Spatial Gene Expression Prediction as Field Reconstruction from Histology](https://openreview.net/forum?id=rzBEEo9yFI) | 通过空间场重建预测表达 | [PDF](https://openreview.net/pdf?id=rzBEEo9yFI) |
| 21 | [STTT: Test-Time Training for Cross-Domain Spatial Transcriptomics Prediction from Histology](https://openreview.net/forum?id=OsHG8W4nUo) | 跨域空间转录组测试时训练 | [PDF](https://openreview.net/pdf?id=OsHG8W4nUo) |

### Desk Rejected Papers

| # | Paper · OpenReview | 研究要点 | 链接 |
| ---: | --- | --- | --- |
| 1 | [Hierarchical Recurrent Segmentation with Residual Refinement for Histopathological Image Segmentation](https://openreview.net/forum?id=t67yhYQTld) | 分层迭代细化细胞分割 | [PDF](https://openreview.net/pdf?id=t67yhYQTld) |
| 2 | [PathoDC-VQA: Constructing Difficulty-Controlled Pathology VQA Data from Sparse Captions](https://openreview.net/forum?id=7nutOMfedf) | 从稀疏图注构建病理问答数据 | [PDF](https://openreview.net/pdf?id=7nutOMfedf) |

[筛选方法与数据来源](README.md#scope-and-sources) · 最后核对于 2026-12-28
