# VGGDrive — CVPR 2026

推荐日期：2026-11-25。方向：自动驾驶 VLA、多视角几何、VGGT 与 Qwen2.5-VL 融合。

## 1. 原文 PDF

**VGGDrive: Empowering Vision-Language Models with Cross-View Geometric Grounding for Autonomous Driving** — Jie Wang, Guang Li, Zhijian Huang, Chenxu Dang, Hangjun Ye, Yahong Han, Long Chen. CVPR 2026, pp. 10954–10964（[CVF 官方论文索引](https://openaccess.thecvf.com/CVPR2026?day=2026-06-05)）。

- [原文 PDF（作者 arXiv 版本，2602.20794）](https://arxiv.org/pdf/2602.20794)
- [arXiv 论文页面](https://arxiv.org/abs/2602.20794)，2026-02-24 首次提交。
- 本次 PDF 采用 arXiv 版本链接，并非声称为会议最终 PDF。下载原文件时遇到网络访问限制，未上传 paper.pdf，也未生成占位文件。

## 2. 推荐理由

现有 VLM 的图像语义特征不必然具备跨摄像头的几何一致性。VGGDrive 使用冻结的 VGGT 提取多视角几何特征，通过 Cross-View 3D Geometric Enabler（CVGE）逐层增强 Qwen2.5-VL 的图像 token。它不是先输出点云或深度图再拼接文本，也不是只在输入处加一次特征；几何信息参与语言模型多个 decoder 层的计算。论文在五个自动驾驶基准上考察感知、预测和规划任务。

这与既有 VGGT、Depth Pro、OD/OCC 工作直接相关：重点学习如何复用预训练几何 backbone，而非重复训练重建网络；如何使相机标定和跨视角特征影响下游任务。注意这篇论文并未直接验证 OD/OCC 联合训练收益。

## 3. 官方代码

- [WJ-CV/VGGDrive](https://github.com/WJ-CV/VGGDrive)
- [固定源码版本](https://github.com/WJ-CV/VGGDrive/tree/abd12c4909955fa4a5018f215c24b5c04126539f)：`abd12c4909955fa4a5018f215c24b5c04126539f`（2026-08-17）。
- 官方 README 明确公开 NAVSIM 权重及推理入口；本笔记聚焦该推理链，未声称完整训练流程已复现。
- [NAVSIM 启动脚本](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/run_scripts/inference_navsim.sh)，实际使用相机融合版模型，脚本设置 3 个视角、batch size 1，并调用 inference_rank_save_cam_fusion.py。

## 4. 关键代码解释

### 4.1 冻结 VGGT，只提取几何 token

[VGGTWrapper.get_instance / run_vggt_inference](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/vggt_utils.py#L9-L32)；[Aggregator.forward](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/vggt/models/aggregator.py#L184-L258)。

输入多视角图像 `[B,S,3,H,W]`。VGGT 的参数冻结、eval、no_grad，并采用 BF16 autocast。Aggregator 先拼接 camera token、register token 与 patch token，再交替执行单帧和全局注意力，拼接两者的输出。最后一层输出 `[B,S,P,2048]`（默认通道配置，P 含特殊 token）。wrapper 直接取最后一层并 detach，没有调用 depth、point-map 或 camera prediction heads。这样几何提取与 VLM 训练解耦，但推理仍有 VGGT 计算成本。

### 4.2 CrossAttentionFusion：语义 token 主动查询几何特征

[CrossAttentionFusion.forward](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/Qwen2_5_vggt_fusion_inject_cam.py#L55-L93)，[每层投影模块](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/Qwen2_5_vggt_fusion_inject_cam.py#L95-L129)。

对 7B 默认配置，VLM 图像 hidden state 由 `[B,N,3584]` 投影到 `[B,N,512]`；VGGT token 由 `[B,S*P,2048]` 投影到 `[B,S*P,512]`。8 个 attention heads、每头 64 维。Q 来自 VLM，K/V 来自几何特征，注意力矩阵为 `[B,8,N,S*P]`，不要求 N 等于 S*P。输出经投影、残差及 LayerNorm 保持 `[B,N,512]`。其意义是视觉语义 token 根据任务上下文选择所需几何信息，而不是要求 VGGT 与 Qwen 的 patch 一一对齐。

### 4.3 CVGE 逐层注入、相机参数与 KV cache

[CustomQwen2_5_VLModel.forward](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/Qwen2_5_vggt_fusion_inject_cam.py#L195-L249)；[上层输入适配](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/Qwen2_5_vggt_fusion_inject_cam.py#L316-L348)。

每层 Qwen decoder 之后，通过 img_mask 提取图像 token。代码将 cam2lidar 输入的每视角 4×4 矩阵（内部变量 img2lidar）展平为 16 维并映射到 512 维，加到该视角的首个 VGGT token；随后 cross-attention，再将结果投影回 hidden size，残差相加并写回原图像 token 的位置，文本位置不被此操作直接覆盖。每个 decoder 层有自己的投影和融合参数。训练时执行注入；使用 KV cache 的生成路径只在 cache 为空时注入，后续逐 token decoding 不再执行该融合。上层 forward 的 labels 分支采用 shifted token cross-entropy（[源码](https://github.com/WJ-CV/VGGDrive/blob/abd12c4909955fa4a5018f215c24b5c04126539f/inject_utils/Qwen2_5_vggt_fusion_inject_cam.py#L401-L418)）。

**阅读重点：** 比较仅用 VGGT 最终深度/点云与直接使用其 latent token 的差别；若将此模块迁移到 OD/OCC，建议先用相同数据与训练配置对比 baseline、简单拼接、cross-attention 三组，并单独评估显存、延迟、遮挡目标召回和远距离误差。此为迁移实验建议，并非论文已报告结果。

来源为官方 arXiv、CVF 索引、作者仓库以及上述固定 commit 源码。仅完成静态源码阅读，未运行模型、训练或复现实验。已检查目标仓库现有目录及 catalog，未发现 VGGDrive 重复条目。
