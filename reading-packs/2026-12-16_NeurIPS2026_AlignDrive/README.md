# AlignDrive — 2026-12-16

## 1. 论文原文 PDF
**AlignDrive: Aligned Lateral-Longitudinal Planning for End-to-End Autonomous Driving** — NeurIPS 2026。作者 Yanhao Wu 等；西安交通大学、地平线等。arXiv:2601.01762，首次提交 2026-01-05；选读 arXiv 当前正文（未确认 PDF 的具体修订号）。
- [官方 PDF](https://arxiv.org/pdf/2601.01762) · [arXiv 正文](https://arxiv.org/abs/2601.01762)
- [NeurIPS 2026 官方会议下载列表](https://neurips.cc/Downloads/2026)（含该标题） · [作者项目页](https://yanhaowu.github.io/AlignDrive/)

已读取 arXiv 正文和会议列表。PDF 直链请求失败，容器下载出现 DNS 解析错误，未能确认 PDF 当前可下载，也未上传 paper.pdf。

## 2. 推荐理由
并行预测横向路径和纵向速度容易出现几何与速度不一致。AlignDrive 先生成空间路径，再预测沿路径的逐时间步一维位移，减少重复学习静态几何的负担。训练中可插入虚拟交通参与者，并调整纵向监督。作者项目页报告 Bench2Drive 驾驶分数由其基线的 83.21 提升至 89.07，成功率由 63.18% 提升至 73.18%。这些是作者报告的闭环仿真结果，不是实际车辆安全保证。

对 OD/OCC 联合训练的启发：感知不仅要输出框或占据，还可为路径条件化的动态交互提供结构化信息。也可结合 Clip 级 Top-Loss 筛选，研究难例中的感知错误与规划失误是否相关；这是独立实验建议，不是论文已验证结论。

## 3. 官方代码
[作者仓库 YanhaoWu/AlignDrive](https://github.com/YanhaoWu/AlignDrive) · [固定 commit](https://github.com/YanhaoWu/AlignDrive/commit/52f3a30aa6abb105907f991f849841b69c82900e)
README 给出感知、空间路径、纵向规划三阶段训练及 Bench2Drive 评估步骤；NAVSIM 版本尚未发布。以下为固定 commit 静态阅读，未运行或复现。

## 4. 关键代码解释

### ① SpeedAwarePlanQueryDecoder.forward
[decoder.py L638–725](https://github.com/YanhaoWu/AlignDrive/blob/52f3a30aa6abb105907f991f849841b69c82900e/projects_sp/mmdet3d_plugin/models/longitudinal_planning/decoder.py#L638-L725)

在 distance + offset_learn 分支中，回归头输出每条候选的距离残差，将二维 anchor 的逐点范数加上残差得到距离预测，再投影至对应 drivepath，并输出二维逐步位置增量与候选评分，同时保留一维 predicted_distance 供训练。若 B 为 batch、M 为候选数、T 为未来时间步，则距离分支为 [B,M,T,1]，最终轨迹为 [B,M,2T]。不是独立回归任意二维轨迹。

### ② project_distance_to_drivepath
[utils.py L224–266](https://github.com/YanhaoWu/AlignDrive/blob/52f3a30aa6abb105907f991f849841b69c82900e/projects_sp/mmdet3d_plugin/models/utils.py#L224-L266)

输入路径步进向量 [K,P,2] 和距离增量 [K,T]（K 为展平后的候选数）。分别计算路径各段长度和距离累计值；找出累计距离所在的路径线段，以 (累计距离-线段起始弧长)/(线段长度+1e-6) 线性插值，最后对相邻位置作差，输出 [K,T,2]。超出路径长度的距离被截到末端。

静态检查注意：L257–261 的区间两端均为闭区间，距离恰好等于内部节点时，相邻线段可能同时命中，随后 sum 会重复累计同一节点位置。建议用路径增量 [(2,0),(0,3)]、距离增量 [2] 编写单测；预期位置 (2,0)。这是静态推断，未实际执行验证。

### ③ LongitudinalPlanningModule.loss_speed_aware_trajectory
[longitudinal_planning_module.py L573–659](https://github.com/YanhaoWu/AlignDrive/blob/52f3a30aa6abb105907f991f849841b69c82900e/projects_sp/mmdet3d_plugin/models/longitudinal_planning/longitudinal_planning_module.py#L573-L659)

首先根据 winner_modal 选择空间路径模态，再按 augment_bbox 标记在原始与增强轨迹标签之间切换。基于目标位移选取速度粒度 gt_scores，计算分类监督；distance 模式下，对增强后的逐步二维位移取 L2 范数作为一维 GT，用有效时间步 mask 加权回归。对应预测从 [B,N,G,T,1] 选取路径模态与速度粒度后成为 [B,T,1]。值得关注的是增强标签选择与目标表示解耦；这里仅核对损失消费增强标签的代码，未核对虚拟 agent 生成全流程。

去重：检查目标仓库 reading-packs 目录、catalog.json 及目录 README，未发现 AlignDrive / 2601.01762 的既有推荐；未修改历史记录。仅新增本笔记。
