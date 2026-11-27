# OccAny: Generalized Unconstrained Urban 3D Occupancy

## 1. 原文 PDF

- CVPR 2026 正式接收版，Anh-Quan Cao、Tuan-Hung Vu，Valeo.ai，会议论文页码 28599–28609。
- [CVF 官方 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.pdf)
- [CVF 会议记录](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.html)；[arXiv:2603.23502](https://arxiv.org/abs/2603.23502)。
- 官方 PDF 已确认可读取；本次二进制下载失败，未上传 paper.pdf 或占位文件。

## 2. 推荐理由

常规相机 OCC 往往依赖特定相机布局与内外参，跨车型、跨域部署受限。OccAny 基于 MUSt3R 将多视图重建改造成带真实尺度的点图预测，并用冻结 SAM2 的特征蒸馏约束几何，在测试时预测额外视角的几何来补全遮挡区域。可处理单目、时序和环视输入；无需将已知相机位姿或内参作为重建网络输入，但训练使用真实尺度点云监督，并非完全无监督。作者在 SemanticKITTI 和 Occ3D-nuScenes 上验证跨域能力。

与 VGGT、Depth Pro 和 OD/OCC 联合训练的关联：VGGDrive 将几何特征用于 VLM，OccAny 则把几何模型的点图转换为占据体素。尤其值得学习的是利用分割特征约束共享几何表征，以及如何用新视角补全，而非简单融合多模型输出。可尝试在现有 OCC head 的共享特征上加冻结分割教师辅助损失，固定采样与其他训练配置，对比 OCC IoU/mIoU、OD mAP、遮挡与长尾场景表现；这只是实验建议，不是论文已验证的 OD/OCC 结果。

## 3. 官方代码

- [valeoai/OccAny](https://github.com/valeoai/OccAny)
- 固定阅读 commit：`13d79e51dd42111171c10fd8d9bc4b9de296d06b`（[源码树](https://github.com/valeoai/OccAny/tree/13d79e51dd42111171c10fd8d9bc4b9de296d06b)）。
- 仓库包含原论文 MUSt3R + SAM2 实现，以及后续 DA3 + SAM3 的 OccAny+ 变体。以下聚焦原论文路线。

## 4. 关键代码解释

### 4.1 Segmentation Forcing：置信度加权的特征蒸馏

[DistillLoss.forward / losses.py L11–73](https://github.com/valeoai/OccAny/blob/13d79e51dd42111171c10fd8d9bc4b9de296d06b/occany/loss/losses.py#L11-L73)；[训练调用 / must3r_inference.py L1362–1410](https://github.com/valeoai/OccAny/blob/13d79e51dd42111171c10fd8d9bc4b9de296d06b/occany/must3r_inference.py#L1362-L1410)。

每层学生/教师特征按 [B,V,C,Hf,Wf] 组织，教师在 no_grad 下提取后 detach；如空间大小不一致，双线性插值对齐。use_conf=True 时先沿 C 平均逐元素 MSE 或 L1 得到 [B,V,1,Hf,Wf]，再乘重采样后的几何置信度并取均值，各层相加。训练调用对置信度 detach，因此该损失不能直接通过降低置信度逃避蒸馏。实现计算 mean(error * conf)，不是除以 conf.sum() 的归一化加权平均。几何与蒸馏损失共同优化；SAM 不是直接生成 OCC 标签。

### 4.2 Novel View Rendering：点图重投影和遮挡处理

[create_gen_conditioning / must3r_inference.py L1017–1137](https://github.com/valeoai/OccAny/blob/13d79e51dd42111171c10fd8d9bc4b9de296d06b/occany/must3r_inference.py#L1017-L1137)；[inference_occany L828–1015](https://github.com/valeoai/OccAny/blob/13d79e51dd42111171c10fd8d9bc4b9de296d06b/occany/must3r_inference.py#L828-L1015)。

输入全局点图 [B,V,H,W,3]、逐点特征 [B,V,H,W,F] 和目标相机位姿 [B,R,4,4]。将点变换到目标相机坐标，利用估计焦距投影到像素，滤除越界及负深度点，用 scatter_min 按像素选择最近深度点（类似 z-buffer），构建 [B,R,H,W,3+F] 的条件图（配置可加入 6 维 ray map）。再由 raymap encoder 和共享 decoder 利用重建得到的 scene memory 预测新视角点图。投影中没有观测到的区域由网络推断，而不是直接插值填充；该步骤生成的是几何，不是 RGB 视频。

### 4.3 OCC 输出：体素化与重建优先的融合

[inference.py L1110–1196](https://github.com/valeoai/OccAny/blob/13d79e51dd42111171c10fd8d9bc4b9de296d06b/inference.py#L1110-L1196)。

原视角点和新视角点分别按置信度筛选，变换到体素坐标系，调用 create_voxel_prediction 生成相同 grid_size 的占据网格。融合以新视角网格为底，但原重建网格中的非空体素覆盖相同位置；空的新视角点集合也有显式处理。可选 pooling 后保存。这里是基于点图的体素化/补全流程，不等价于一个直接预测 dense voxel logits 的 OCC head。

说明：2026-11-27 读取历史目录、catalog、repair-queue 与索引，未发现重复论文；旧包未修改。代码为静态阅读，未训练、运行或复现实验。
