# CVPR_2024

## 项目范围

本仓库由**本次新上传的两份**代码清单重新创建：

- `开源代码清单(20261130-040824).md`：CVPR 2024 冠层图方向，30 条项目记录
- `开源代码清单(20261130-040827).md`：CVPR 2024 叶面斑块方向，39 条项目记录

按完整上游 `owner/repo` 地址去重，69 条记录合并后为 **63 个唯一项目**，其中 **6 个跨方向重复**：`FADC`、`UniRepLKNet`、`RISNet`、`RepViT`、`SHViT`、`FreeKD`。每个项目使用清单指定原名建立一个文件夹，不额外增加清单主表外的代码仓库。

核对各项目公开许可证后：**38 个项目**已按对应许可要求完成源码快照保存；**25 个项目**仅保存链接和来源说明（其中 EMCAD、SAS-Det 的许可明确限制再分发）。

> 本仓库将多个上游项目集中保存为**源码快照**，而不是 GitHub 原生 Fork。默认分支代码不一定等同于论文在 2024 年发表时的版本。版权所有者、许可和第三方组件均保持独立。

## 63 个去重后的项目

| 本仓库文件夹 | 论文名称 | 方向 | 上游地址 | 许可/限制 | 实际保存方式 |
| --- | --- | --- | --- | --- | --- |
| [PKINet](./PKINet/) | Poly Kernel Inception Network for Remote Sensing Detection | 冠层图 | [NUST-Machine-Intelligence-Laboratory/PKINet](https://github.com/NUST-Machine-Intelligence-Laboratory/PKINet) | Apache-2.0 | 已复制源码 |
| [FADC](./FADC/) | Frequency-Adaptive Dilated Convolution for Semantic Segmentation | 冠层图、叶面斑块 | [Linwei-Chen/FADC](https://github.com/Linwei-Chen/FADC) | Apache-2.0 | 已复制源码 |
| [YOLO-World](./YOLO-World/) | YOLO-World: Real-Time Open-Vocabulary Object Detection | 冠层图 | [AILab-CVC/YOLO-World](https://github.com/AILab-CVC/YOLO-World) | GPL-3.0 | 已复制源码 |
| [DivAlign](./DivAlign/) | Improving Single Domain-Generalized Object Detection: A Focus on Diversification and Alignment | 冠层图 | [msohaildanish/DivAlign](https://github.com/msohaildanish/DivAlign) | MIT | 已复制源码 |
| [UniRepLKNet](./UniRepLKNet/) | UniRepLKNet: A Universal Perception Large-Kernel ConvNet for Audio, Video, Point Cloud, Time-Series and Image Recognition | 冠层图、叶面斑块 | [AILab-CVC/UniRepLKNet](https://github.com/AILab-CVC/UniRepLKNet) | Apache-2.0 | 已复制源码 |
| [DAI-Net](./DAI-Net/) | Boosting Object Detection with Zero-Shot Day-Night Domain Adaptation | 冠层图 | [ZPDu/DAI-Net](https://github.com/ZPDu/DAI-Net) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [mavrec-code](./mavrec-code/) | Multiview Aerial Visual Recognition (MAVREC): Can Multi-view Improve Aerial Visual Perception? | 冠层图 | [MAVREC/mavrec-code](https://github.com/MAVREC/mavrec-code) | CC BY 4.0（上游 LICENSE.txt） | 已复制源码 |
| [InstaGen](./InstaGen/) | InstaGen: Enhancing Object Detection by Training on Synthetic Dataset | 冠层图 | [fcjian/InstaGen](https://github.com/fcjian/InstaGen) | MIT | 已复制源码 |
| [WildlifeMapper](./WildlifeMapper/) | WildlifeMapper: Aerial Image Analysis for Multi-Species Detection and Identification | 冠层图 | [UCSB-VRL/WildlifeMapper](https://github.com/UCSB-VRL/WildlifeMapper) | MIT | 已复制源码 |
| [SFS-Conv](./SFS-Conv/) | Unleashing Channel Potential: Space-Frequency Selection Convolution for SAR Object Detection | 冠层图 | [like413/SFS-Conv](https://github.com/like413/SFS-Conv) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MSHNet](./MSHNet/) | Infrared Small Target Detection with Scale and Location Sensitivity | 冠层图 | [ying-fu/MSHNet](https://github.com/ying-fu/MSHNet) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [PointOBB](./PointOBB/) | PointOBB: Learning Oriented Object Detection via Single Point Supervision | 冠层图 | [VisionXLab/PointOBB](https://github.com/VisionXLab/PointOBB) | MIT | 已复制源码 |
| [vkd](./vkd/) | VkD : Improving Knowledge Distillation using Orthogonal Projections | 冠层图 | [roymiles/vkd](https://github.com/roymiles/vkd) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [RADIO](./RADIO/) | AM-RADIO: Agglomerative Vision Foundation Model Reduce All Domains Into One | 冠层图 | [NVlabs/RADIO](https://github.com/NVlabs/RADIO) | NVIDIA Source Code License for RADIO（仅允许非商业使用） | 已复制源码 |
| [logit-standardization-KD](./logit-standardization-KD/) | Logit Standardization in Knowledge Distillation | 冠层图 | [sunshangquan/logit-standardization-KD](https://github.com/sunshangquan/logit-standardization-KD) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [retraining-free-quantization](./retraining-free-quantization/) | Retraining-free Model Quantization via One-Shot Weight-Coupling Learning | 冠层图 | [1hunters/retraining-free-quantization](https://github.com/1hunters/retraining-free-quantization) | MIT | 已复制源码 |
| [CrossKD](./CrossKD/) | CrossKD: Cross-Head Knowledge Distillation for Object Detection | 冠层图 | [jbwang1997/CrossKD](https://github.com/jbwang1997/CrossKD) | CC BY-NC 4.0（非商业） | 已复制源码 |
| [RISNet](./RISNet/) | Depth-Aware Concealed Crop Detection in Dense Agricultural Scenes | 冠层图、叶面斑块 | [Kki2Eve/RISNet](https://github.com/Kki2Eve/RISNet) | MIT | 已复制源码 |
| [KD-DETR](./KD-DETR/) | KD-DETR: Knowledge Distillation for Detection Transformer with Consistent Distillation Points Sampling | 冠层图 | [wennyuhey/KD-DETR](https://github.com/wennyuhey/KD-DETR) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [RepViT](./RepViT/) | RepViT: Revisiting Mobile CNN From ViT Perspective | 冠层图、叶面斑块 | [THU-MIG/RepViT](https://github.com/THU-MIG/RepViT) | Apache-2.0 | 已复制源码 |
| [AutoTrainOnce](./AutoTrainOnce/) | Auto-Train-Once: Controller Network Guided Automatic Network Pruning from Scratch | 冠层图 | [xidongwu/AutoTrainOnce](https://github.com/xidongwu/AutoTrainOnce) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MaxQ](./MaxQ/) | MaxQ: Multi-Axis Query for N:M Sparsity Network | 冠层图 | [JingyangXiang/MaxQ](https://github.com/JingyangXiang/MaxQ) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [KAD](./KAD/) | Active Object Detection with Knowledge Aggregation and Distillation from Large Models | 冠层图 | [idejie/KAD](https://github.com/idejie/KAD) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [PPAL](./PPAL/) | Plug and Play Active Learning for Object Detection | 冠层图 | [ChenhongyiYang/PPAL](https://github.com/ChenhongyiYang/PPAL) | Apache-2.0 | 已复制源码 |
| [point2rbox-mmrotate](./point2rbox-mmrotate/) | Point2RBox: Combine Knowledge from Synthetic Visual Patterns for End-to-end Oriented Object Detection with Single Point Supervision | 冠层图 | [VisionXLab/point2rbox-mmrotate](https://github.com/VisionXLab/point2rbox-mmrotate) | Apache-2.0 | 已复制源码 |
| [SHViT](./SHViT/) | SHViT: Single-Head Vision Transformer with Memory Efficient Macro Design | 冠层图、叶面斑块 | [ysj9909/SHViT](https://github.com/ysj9909/SHViT) | MIT | 已复制源码 |
| [FreeKD](./FreeKD/) | FreeKD: Knowledge Distillation via Semantic Frequency Prompt | 冠层图、叶面斑块 | [Gumpest/FreeKD](https://github.com/Gumpest/FreeKD) | Apache-2.0 | 已复制源码 |
| [RT-DETR](./RT-DETR/) | DETRs Beat YOLOs on Real-time Object Detection | 冠层图 | [lyuwenyu/RT-DETR](https://github.com/lyuwenyu/RT-DETR) | Apache-2.0 | 已复制源码 |
| [HPR](./HPR/) | Hybrid Proposal Refiner: Revisiting DETR Series from the Faster R-CNN Perspective | 冠层图 | [ZhaoJingjing713/HPR](https://github.com/ZhaoJingjing713/HPR) | MIT | 已复制源码 |
| [SAS-Det](./SAS-Det/) | Taming Self-Training for Open-Vocabulary Object Detection | 冠层图 | [xiaofeng94/SAS-Det](https://github.com/xiaofeng94/SAS-Det) | NEC Research Evaluation License（不允许再分发软件） | 仅保存链接 |
| [PEM](./PEM/) | PEM: Prototype-based Efficient MaskFormer for Image Segmentation | 叶面斑块 | [NiccoloCavagnero/PEM](https://github.com/NiccoloCavagnero/PEM) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [RobustSAM](./RobustSAM/) | RobustSAM: Segment Anything Robustly on Degraded Images | 叶面斑块 | [robustsam/RobustSAM](https://github.com/robustsam/RobustSAM) | MIT | 已复制源码 |
| [coconut_cvpr2024](./coconut_cvpr2024/) | COCONut: Modernizing COCO Segmentation | 叶面斑块 | [bytedance/coconut_cvpr2024](https://github.com/bytedance/coconut_cvpr2024) | Apache-2.0 | 已复制源码 |
| [DiverGen](./DiverGen/) | DiverGen: Improving Instance Segmentation by Learning Wider Data Distribution with More Diverse Generative Data | 叶面斑块 | [aim-uofa/DiverGen](https://github.com/aim-uofa/DiverGen) | BSD-2-Clause | 已复制源码 |
| [S4Former](./S4Former/) | Training Vision Transformers for Semi-Supervised Semantic Segmentation | 叶面斑块 | [JoyHuYY1412/S4Former](https://github.com/JoyHuYY1412/S4Former) | Apache-2.0 | 已复制源码 |
| [PH-Net](./PH-Net/) | PH-Net: Semi-Supervised Breast Lesion Segmentation via Patch-wise Hardness | 叶面斑块 | [jjjsyyy/PH-Net](https://github.com/jjjsyyy/PH-Net) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [S2C](./S2C/) | From SAM to CAMs: Exploring Segment Anything Model for Weakly Supervised Semantic Segmentation | 叶面斑块 | [sangrockEG/S2C](https://github.com/sangrockEG/S2C) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MFP](./MFP/) | MFP: Making Full Use of Probability Maps for Interactive Image Segmentation | 叶面斑块 | [cwlee00/MFP](https://github.com/cwlee00/MFP) | Apache-2.0 | 已复制源码 |
| [SegNext](./SegNext/) | Rethinking Interactive Image Segmentation with Low Latency, High Quality, and Diverse Prompts | 叶面斑块 | [uncbiag/SegNext](https://github.com/uncbiag/SegNext) | MIT | 已复制源码 |
| [VSCode](./VSCode/) | VSCode: General Visual Salient and Camouflaged Object Detection with 2D Prompt Learning | 叶面斑块 | [Sssssuperior/VSCode](https://github.com/Sssssuperior/VSCode) | MIT | 已复制源码 |
| [PTQ4SAM](./PTQ4SAM/) | PTQ4SAM: Post-Training Quantization for Segment Anything | 叶面斑块 | [chengtao-lv/PTQ4SAM](https://github.com/chengtao-lv/PTQ4SAM) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [RankMatch](./RankMatch/) | RankMatch: Exploring the Better Consistency Regularization for Semi-supervised Semantic Segmentation | 叶面斑块 | [mai556/RankMatch](https://github.com/mai556/RankMatch) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MADGNet](./MADGNet/) | Modality-agnostic Domain Generalizable Medical Image Segmentation by Multi-Frequency in Multi-Scale Attention | 叶面斑块 | [Inha-CVAI/MADGNet](https://github.com/Inha-CVAI/MADGNet) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [U2Seg](./U2Seg/) | Unsupervised Universal Image Segmentation | 叶面斑块 | [u2seg/U2Seg](https://github.com/u2seg/U2Seg) | Apache-2.0 | 已复制源码 |
| [algm-segmenter](./algm-segmenter/) | ALGM: Adaptive Local-then-Global Token Merging for Efficient Semantic Segmentation with Plain Vision Transformers | 叶面斑块 | [tue-mps/algm-segmenter](https://github.com/tue-mps/algm-segmenter) | MIT | 已复制源码 |
| [EMCAD](./EMCAD/) | EMCAD: Efficient Multi-scale Convolutional Attention Decoding for Medical Image Segmentation | 叶面斑块 | [SLDGroup/EMCAD](https://github.com/SLDGroup/EMCAD) | UT Austin Research License（公开再分发须另获授权） | 仅保存链接 |
| [DR-Adapter](./DR-Adapter/) | Domain-Rectifying Adapter for Cross-Domain Few-Shot Segmentation | 叶面斑块 | [Matt-Su/DR-Adapter](https://github.com/Matt-Su/DR-Adapter) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [CorrMatch](./CorrMatch/) | CorrMatch: Label Propagation via Correlation Matching for Semi-Supervised Semantic Segmentation | 叶面斑块 | [BBBBchan/CorrMatch](https://github.com/BBBBchan/CorrMatch) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MRFP](./MRFP/) | MRFP: Learning Generalizable Semantic Segmentation from Sim-2-Real with Multi-Resolution Feature Perturbation | 叶面斑块 | [airl-iisc/MRFP](https://github.com/airl-iisc/MRFP) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [AllSpark](./AllSpark/) | AllSpark: Reborn Labeled Features from Unlabeled in Transformer for Semi-Supervised Semantic Segmentation | 叶面斑块 | [xmed-lab/AllSpark](https://github.com/xmed-lab/AllSpark) | MIT | 已复制源码 |
| [InSeg](./InSeg/) | Incremental Nuclei Segmentation from Histopathological Images via Future-class Awareness and Compatibility-inspired Distillation | 叶面斑块 | [why19991/InSeg](https://github.com/why19991/InSeg) | MIT | 已复制源码 |
| [DDFP](./DDFP/) | Towards the Uncharted: Density-Descending Feature Perturbation for Semi-supervised Semantic Segmentation | 叶面斑块 | [Gavinwxy/DDFP](https://github.com/Gavinwxy/DDFP) | Apache-2.0 | 已复制源码 |
| [CutLER](./CutLER/) | VideoCutLER: Surprisingly Simple Unsupervised Video Instance Segmentation | 叶面斑块 | [facebookresearch/CutLER](https://github.com/facebookresearch/CutLER) | CC BY-NC-SA 4.0（非商业、相同方式共享） | 已复制源码 |
| [SAPNet](./SAPNet/) | Semantic-aware SAM for Point-Prompted Instance Segmentation | 叶面斑块 | [zhaoyangwei123/SAPNet](https://github.com/zhaoyangwei123/SAPNet) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [EfficientSAM](./EfficientSAM/) | EfficientSAM: Leveraged Masked Image Pretraining for Efficient Segment Anything | 叶面斑块 | [yformer/EfficientSAM](https://github.com/yformer/EfficientSAM) | Apache-2.0 | 已复制源码 |
| [CAM-Back-Again](./CAM-Back-Again/) | CAM Back Again: Large Kernel CNNs from a Weakly Supervised Object Localization Perspective | 叶面斑块 | [snskysk/CAM-Back-Again](https://github.com/snskysk/CAM-Back-Again) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [MVANet](./MVANet/) | Multi-view Aggregation Network for Dichotomous Image Segmentation | 叶面斑块 | [qianyu-dlut/MVANet](https://github.com/qianyu-dlut/MVANet) | MIT | 已复制源码 |
| [Dual_SAM](./Dual_SAM/) | Fantastic Animals and Where to Find Them: Segment Any Marine Animal with Dual SAM | 叶面斑块 | [Drchip61/Dual_SAM](https://github.com/Drchip61/Dual_SAM) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [WeCLIP](./WeCLIP/) | Frozen CLIP: A Strong Backbone for Weakly Supervised Semantic Segmentation | 叶面斑块 | [zbf1991/WeCLIP](https://github.com/zbf1991/WeCLIP) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [GoodSAM](./GoodSAM/) | GoodSAM: Bridging Domain and Capacity Gaps via Segment Anything Model | 叶面斑块 | [weimingz996/GoodSAM](https://github.com/weimingz996/GoodSAM) | 仓库级再分发许可尚未核实 | 仅保存链接 |
| [GraCo](./GraCo/) | GraCo: Granularity-Controllable Interactive Segmentation | 叶面斑块 | [zhao-yian/GraCo](https://github.com/zhao-yian/GraCo) | Apache-2.0 | 已复制源码 |
| [LAKE-RED](./LAKE-RED/) | LAKE-RED: Camouflaged Images Generation by Latent Background Knowledge Retrieval-Augmented Diffusion | 叶面斑块 | [PanchengZhao/LAKE-RED](https://github.com/PanchengZhao/LAKE-RED) | Apache-2.0 | 已复制源码 |
| [IFA](./IFA/) | Cross-Domain Few-Shot Segmentation via Iterative Support-Query Correspondence Mining | 叶面斑块 | [niejiahao1998/IFA](https://github.com/niejiahao1998/IFA) | MIT | 已复制源码 |

## 保存与许可证说明

- **只保存链接的 25 个项目**不会将原始 GitHub 源码镜像到此公开仓库，因为目前没有足够的再分发授权依据。每个目录仅创建 `SOURCE.md`。
- `EMCAD`：UT Austin Research License 对复制再分发存在授权限制；`SAS-Det`：NEC 条款明确不允许软件向第三方再分发。
- `RADIO`：NVIDIA 专有许可证仅允许非商业用途；`CrossKD`、`CutLER`：Creative Commons 许可证要求署名和非商业使用，其中 CutLER 还有相同方式共享条件。
- `mavrec-code` 原清单写作“许可待核实”，现已检查上游 `LICENSE.txt` 为 **CC BY 4.0**，可按署名要求复制。
- 原始代码、README、版权声明和许可证尽量按仓库当前默认分支保留。每个源码文件夹额外加入 `UPSTREAM_COMMIT.txt` 以记录复制时的上游提交 SHA。
- 大于设定体积的文件、模型权重、外部数据集、Git LFS 对象、submodule 以及 Git 提交历史可能未完整镜像；具体遗漏请看 [导入报告](./import-reports/fresh-cvpr2024-import.md)。
- 清单中的 `D:\mianyeman\paper\CVPR 2024\参考代码` 是本地路径，本任务只写入 GitHub，不修改本地电脑。

**执行结果：** 已完成 [GitHub Actions 批量导入](https://github.com/FCYCY444/CVPR_2024/actions/runs/46351645728)，38 个项目的源码均成功保存，25 个许可不明确或限制再分发的项目只保存来源链接。省略的超大文件及上游 SHA 详见 [导入报告](./import-reports/fresh-cvpr2024-import.md)。

## 项目目录及校验

- [projects.csv：完整去重索引](./projects.csv)
- [源码目标导入清单](./.github/fresh-cvpr2024-import.tsv)
- [源码导入报告](./import-reports/fresh-cvpr2024-import.md)
- [其他尚待核实的论文及链接](./unverified-sources.md)
