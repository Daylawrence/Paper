# 2026-12-21 | RFWorld

## 1. 论文原文 PDF

**Trajectory Evaluation via Rollout-Free World Model for End-to-end Autonomous Driving**

Junzhe Wang, Jinqing Zhang, Qingjie Liu（北京航空航天大学、小米汽车）。NeurIPS 2026（作者正式论文首页及官方代码仓库均标注该会议）；选读 arXiv:2611.05072v1，2026-11-03，共17页。

- [官方 PDF](https://arxiv.org/pdf/2611.05072v1)（本次已读取正文及首页、架构图）
- [arXiv](https://arxiv.org/abs/2611.05072)
- [会议页面](https://neurips.cc/virtual/2026/poster/150030)（本次访问失败）
- [OpenReview](https://openreview.net/forum?id=lJ98i1kZy5)（本次遇到浏览器验证）

未确认原始 PDF 的再分发授权，不将其复制到公开仓库；代码的 Apache-2.0 不自动适用于论文。

## 2. 推荐理由

RFWorld 不为每条候选轨迹递归生成未来 BEV，而是只构建一次共享 BEV memory。训练使用当前和未来语义图监督，使 memory 具有未来预测信息；推理时各轨迹的 waypoint 直接在同一 memory 上进行可变形采样和评分。与此前 WorldDrive 的未来特征蒸馏不同，这里重点在统一空间坐标下的共享表征与稀疏读取。适合结合 OD/OCC 联合训练，研究未来 OCC 或 BEV 语义辅助监督能否改善共享特征以及规划评分，而不增加在线稠密未来预测。注意论文实际使用 BEV 语义图，不是三维体素 OCC。作者报告 NAVSIM-v1 PDMS 90.5（ResNet-34，1024 候选轨迹），不是本次复现结果。

## 3. 官方代码

[Rupertail/RFWorld](https://github.com/Rupertail/RFWorld)，[固定 commit e7435529742d6090676bc901363bdbc3207da9f2](https://github.com/Rupertail/RFWorld/commit/e7435529742d6090676bc901363bdbc3207da9f2)，Apache-2.0。公开训练、评估脚本与权重获取说明。以下为固定 commit 静态阅读，不代表运行验证。

## 4. 关键代码解释

### ① RFWorldModel.extract_trajectory_feature / forward_test

[共享记忆与辅助监督](https://github.com/Rupertail/RFWorld/blob/e7435529742d6090676bc901363bdbc3207da9f2/navsim/agents/RFWorld/RFWorld_model.py#L427-L511)；[推理](https://github.com/Rupertail/RFWorld/blob/e7435529742d6090676bc901363bdbc3207da9f2/navsim/agents/RFWorld/RFWorld_model.py#L626-L660)。

将历史 LiDAR 对齐当前自车坐标，与图像特征融合；BEV 下采样、flatten 后加空间位置编码，经过两层 Transformer Encoder 形成 [B,64,256] 的共享 memory。候选轨迹为 anchor 加 offset，默认 [B,1024,8,3]。推理显式设置 enable_aux_map_outputs=False，不解码未来语义图。评分后沿候选维度 argmax，输出 [B,8,3]。这里仍需逐候选稀疏评分，并非总推理复杂度与候选数无关。

### ② FutureBEVSEReadout.forward

[源码](https://github.com/Rupertail/RFWorld/blob/e7435529742d6090676bc901363bdbc3207da9f2/navsim/agents/RFWorld/RFWorld_model.py#L827-L874)。

输入 [B,64,256]，reshape 为 [B,256,8,8]，全局平均池化得到 context [B,256]。每个选中时间索引的可学习 embedding 与 context 相加，LayerNorm 后经过 MLP/Sigmoid，得到 gate = 2*sigmoid(MLP(...))，shape [B,256,1,1]。将相同 BEV memory 与各时间的 gate 相乘，stack 为 [B,S,256,8,8]，S 为选中时间数（含当前帧）。后续语义 Head 产生监督。不同未来时刻直接读取同一 memory，不将上一时刻输出作为下一时刻输入；门控在空间维共享，空间分辨能力由 memory 与解码器提供。

### ③ TrajectoryDeformableRewardEncoder.forward

[源码](https://github.com/Rupertail/RFWorld/blob/e7435529742d6090676bc901363bdbc3207da9f2/navsim/agents/RFWorld/RFWorld_model.py#L877-L981)；[评分调用](https://github.com/Rupertail/RFWorld/blob/e7435529742d6090676bc901363bdbc3207da9f2/navsim/agents/RFWorld/RFWorld_model.py#L540-L574)。

输入轨迹坐标 [B,N,T,2] 与共享 BEV [B,256,8,8]。每个 waypoint 经 MLP 编码并加 ego status context，预测每头4个偏移与权重（8 heads），采样坐标为归一化 reference point 加 offset。grid_sample 双线性读取同一 BEV，按采样点 softmax 权重求和。

维度：[B,N,T,8,4,2] 采样坐标 → [B*8,N*T,4,2] grid → [B*8,32,N*T,4] 采样特征 → [B,N,T,256] 加权融合 → 时间 max pooling → [B*N,256] 轨迹 embedding。随后 reshape 为 [B,N,256]，输出模仿分数及5个仿真指标。默认候选数1024、未来8步；偏移零初始化，初期从 waypoint 附近同一参考点读特征。源码的坐标归一化常数为 x/16-1、y/32；迁移到其他 BEV 范围时需要重新核对坐标映射。该实现没有显式为每个候选模拟不同未来交互，因此不能保证捕捉所有反事实行为。

建议优先阅读②③：对比当前语义监督、当前+未来语义监督及其对轨迹评分的影响；若替换为 OCC 监督，需单独验证。未运行模型或训练，未修改历史成果。去重：检查 reading-packs 目录、完整未截断仓库树（641项）与 catalog.json，未见 RFWorld/2611.05072；无法排除历史正文中的非标题提及。
