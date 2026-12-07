# DVGT: Driving Visual Geometry Transformer

2026-12-07 | CVPR 2026 | 自动驾驶、稠密几何、时空注意力

## 1. 论文原文 PDF

- Sicheng Zuo 等，CVPR 2026，pp. 14658–14668：[会议正式记录](https://openaccess.thecvf.com/content/CVPR2026/html/Zuo_DVGT_Driving_Visual_Geometry_Transformer_CVPR_2026_paper.html)。
- 本期阅读版本：arXiv:2512.16919v2，2026-06-03 更新。[原文 PDF（已读取，文件标注 v2）](https://arxiv.org/pdf/2512.16919)（显式 v2 后缀链接请求未成功，使用已读取的官方 PDF 入口）；[arXiv 入口](https://arxiv.org/abs/2512.16919)；[作者主页](https://wzzheng.net/DVGT/)。
- 原始 PDF 未复制到本仓库：未确认允许在第三方公开仓库重新分发的授权（arXiv 记录为 nonexclusive-distrib，不能视为开放再分发许可）。保留官方原文链接。

## 2. 推荐理由

通用 VGGT 用全局注意力建立跨图像几何关系，而自动驾驶输入通常具有明确的时间和相机视角结构。DVGT 将注意力拆成图像内、同帧跨相机、同相机跨时间三组操作，并将各帧各相机的像素三维坐标直接预测到首帧自车坐标系，联合回归自车位姿。推理不需要显式相机内外参；米制尺度来自训练监督，不是从单目图像无条件恢复绝对尺度。论文的稠密伪标签由 MoGe-2 深度与稀疏 LiDAR 对齐并过滤低质量样本。参见论文第 3.1–3.3 节、图 3–4。

适合对照 VGGT、Depth Pro 与 OD/OCC 时序融合：可以学习如何保留时间和视角两个轴、如何构建几何辅助监督，以及如何将多视角几何统一到 ego 坐标系。DVGT-1 本身不是语义 OCC 网络，也不是流式轨迹规划模型；本期不混用仓库中 DVGT-2 的实现。

## 3. 官方代码链接

- [wzzheng/DVGT](https://github.com/wzzheng/DVGT)，论文作者官方仓库。
- [固定阅读 commit 51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236](https://github.com/wzzheng/DVGT/tree/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236)。
- 以下均为该 commit 中 DVGT-1 的静态源码分析，未运行模型或复现实验。

## 4. 关键代码解释

### ① DVGT1Aggregator.forward：三种注意力的张量组织

文件：[dvgt/models/backbones/dvgt1_aggregator.py，L131–217](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/backbones/dvgt1_aggregator.py#L131-L217)；[三种注意力实现，L219–292](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/backbones/dvgt1_aggregator.py#L219-L292)。

输入 [B,T,V,3,H,W]，DINOv3 先对 B*T*V 张图像独立编码。默认 patch=16、C=1024、4 个 register tokens 和 1 个 ego pose token。令 P 为加入特殊 token 后的总长度。代码先在 patch tokens 上添加可学习时间位置编码，再拼接特殊 token；首帧和后续帧使用两组不同的特殊 token 参数。

| 注意力 | 输入序列 | 交互范围 |
|---|---|---|
| Intra-view | [B*T*V,P,C] | 单张图像 |
| Cross-view | [B*T,V*P,C] | 同一时刻的不同相机 |
| Cross-frame | [B*V,T*P,C] | 同一相机的不同时间 |

三种 Block 依次执行，随后沿通道拼接各自的中间结果，输出 [B,T,V,P,3C]。默认共 24 组；每组包含 3 个 Block。cross-frame 使用 transpose(1,2) 后 contiguous().view()，保证不同相机不会被错误分组。训练时使用 gradient checkpointing。

仅计注意力矩阵元素，三个分支合计为 B*T*V*P²*(1+V+T)，而单次全局注意力为 B*(T*V*P)²；这是理论比较，不代表真实端到端耗时。DVGT-1 的跨帧注意力不是因果缓存机制。

### ② DVGT1EgoPoseHead.forward / trunk_fn：从多个相机得到一个自车位姿

文件：[dvgt/models/heads/dvgt1_ego_pose_head.py，L75–149](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/heads/dvgt1_ego_pose_head.py#L75-L149)。

最后一组融合特征 [B,T,V,P,3072]，提取索引 0 的 ego token 得到 [B,T,V,3072]。实际实现沿 V 做 mean，得到 [B,T,3072]；论文式 (7) 写的是求和，这是一处可核实的实现区别。

随后用前一次预测的 7 维位姿编码生成 AdaLN 调制参数（shift、scale、gate），经 Transformer 和 MLP 预测位姿增量，默认迭代 4 次。每次输出 [B,T,7]（3 维平移 + 4 维四元数），前一次位姿编码 detach，避免跨迭代的直接反传。

### ③ PointInEgoFirstLoss.forward：统一自车坐标系的几何监督

文件：[dvgt/models/losses/point_in_ego_first.py，L23–53](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/losses/point_in_ego_first.py#L23-L53)；[compute_point_loss，L517–553](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/losses/utils.py#L517-L553)。模型输出路径：[DVGT1.forward，L42–81](https://github.com/wzzheng/DVGT/blob/51cf3f6d11fdff8bc7e2bbe1a88f71665ccb2236/dvgt/models/architectures/dvgt1.py#L42-L81)。

DPT head 输出 points [B,T,V,H,W,3] 和 points_conf [B,T,V,H,W]。GT 为 points_in_ego_first，所有有效像素都在同一个首帧 ego 坐标系下比较，而非分别在各自相机坐标系中比较。

损失为 weight * (confidence point loss + regression point loss + gradient point loss)。默认 L2 回归，valid_range=0.98、alpha=0.2、normal 梯度损失；有效点少于 100 时返回与预测张量连接的零损失。该模块为共享几何编码器提供训练监督，并非推理期必需步骤。

建议先读第 ① 处，理解 reshape 对注意力范围的影响；再读第 ③ 处，考虑以米制几何辅助任务增强 OD/OCC 共享特征。可设计全局注意力与三轴注意力消融，对比峰值显存、跨视角几何误差和 OCC 指标；此为迁移建议，非论文实测。

去重：检查了本仓库 reading-packs 历史目录、catalog.json 及 2026-11-11 至 2026-12-04 的 11 份推荐 README，未发现 DVGT 标题、arXiv ID 或官方仓库的重复推荐。未修改历史成果。
