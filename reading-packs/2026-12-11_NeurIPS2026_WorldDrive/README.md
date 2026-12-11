# WorldDrive | 2026-12-11

## 1. 论文原文 PDF
**Bridging Scene Generation and Planning: Driving with World Model via Unifying Vision and Motion Representation** — NeurIPS 2026。Xingtai Gui 等，澳门大学、Afari Intelligent Drive。arXiv:2603.14948，首次提交 2026-03-16；选读 arXiv v2（2026-11-17 的版本记录见 [alphaXiv](https://www.alphaxiv.org/sw/abs/2603.14948)）。
- [官方 PDF（v2）](https://arxiv.org/pdf/2603.14948v2) · [arXiv 原文入口](https://arxiv.org/abs/2603.14948) · [NeurIPS 官方会议列表](https://neurips.cc/Downloads/2026) · [会议 poster 页面](https://neurips.cc/virtual/2026/poster/151833)
- 会议官方列表包含完整标题；作者仓库记录 2026-09-25 接收。已读取 arXiv 网页论文文本；PDF 直链请求失败、容器下载 DNS 解析失败，未核实 PDF 可下载性，未上传 paper.pdf。

## 2. 推荐理由
WorldDrive 先利用轨迹条件视频生成训练视觉和运动表示，再将编码器迁移到下游规划器，最后用 Future-aware Rewarder (FAR) 蒸馏未来隐特征，对候选轨迹重新排序。与直接生成未来视频再规划不同，正常规划无需为每个候选执行完整视频扩散。适合结合 OD/OCC 共享特征、端到端规划和 VLA Agent 的候选动作评价，理解如何将生成任务的预测能力迁移给低延迟决策模块。

## 3. 官方代码
[TabGuigui/WorldDrive](https://github.com/TabGuigui/WorldDrive)，固定 commit [5885f8af5d0b4fe46c794953899257c9bf127d81](https://github.com/TabGuigui/WorldDrive/commit/5885f8af5d0b4fe46c794953899257c9bf127d81)。作者官方仓库，非第三方复现。

## 4. 关键代码解释
### ① 轨迹编码：anchor + residual
[ta_dwm/models/traj_enc_navsim.py · TrajEncoder.get_traj_indices_offset / forward](https://github.com/TabGuigui/WorldDrive/blob/5885f8af5d0b4fe46c794953899257c9bf127d81/ta_dwm/models/traj_enc_navsim.py#L85-L114)
世界模型侧输入轨迹 [B,F,3]（默认 F=15），与 N 个轨迹原型广播相减得到 [B,N,F,3]；代码按最后一个时间点的三维差值范数选 M 个最近原型（默认 M=5，三维含航向），再对归一化原型和原始残差分别用 MLP 编码，逐元素相加得到 [B,M,512]。它不是离散 token ID 查表，也不是对整条轨迹求平均距离。此表示作为视频生成的动作条件。

### ② 规划器：候选轨迹回归 + 评分
[navsim/agents/worlddrive/worlddrive_planner.py · TrajWorldPlanner.forward / weighted_reward_calculation](https://github.com/TabGuigui/WorldDrive/blob/5885f8af5d0b4fe46c794953899257c9bf127d81/navsim/agents/worlddrive/worlddrive_planner.py#L151-L251)
将最后时刻视觉 latent 投影为视觉 token，拼接 ego token 作为 cross-attention 的 K/V；轨迹原型特征作 Q。预测每个候选的 8×3 偏移、模仿分数与模拟器指标。最终排序综合模仿概率、无碰撞、可行驶区域、进度、TTC、舒适度（采用对数组合）。训练使用分类、轨迹回归和可选模拟评分监督。输入世界模型与规划器的轨迹采样长度配置不同，不应直接混用。

### ③ FAR：未来 latent 蒸馏和 Pairwise Ranking
[navsim/agents/worlddrive/worlddrive_refiner.py · TrajWorldRefiner.forward / PairwiseRankingLoss.forward](https://github.com/TabGuigui/WorldDrive/blob/5885f8af5d0b4fe46c794953899257c9bf127d81/navsim/agents/worlddrive/worlddrive_refiner.py#L91-L201)
对 K 条候选复制当前视觉 token，使用可学习的未来空间 query 对视觉与轨迹 token 做 cross-attention，得到 [B*K,H'*W',C] 未来场景表示，再用轨迹 token 查询该表示产生分数 [B,K,1]。真实奖励差大于默认 0.05 的候选对才参与 -logsigmoid(s_i-s_j) 损失；可按 pair_weights 加权，除以有效配对数而非权重和。
[训练蒸馏调用](https://github.com/TabGuigui/WorldDrive/blob/5885f8af5d0b4fe46c794953899257c9bf127d81/navsim/agents/worlddrive/worlddrive_agent.py#L329-L356)：冻结教师以 no_grad、timesteps=1 产生 latent，去除前两个时间位置并对时间取均值，以 MSE 对齐学生。 [推理调用](https://github.com/TabGuigui/WorldDrive/blob/5885f8af5d0b4fe46c794953899257c9bf127d81/navsim/agents/worlddrive/worlddrive_agent.py#L405-L444)：先选 Top-K 再重评分；完整 70 步生成位于可视化分支。
**静态检查发现接口不一致**：上述 agent 第 334 行训练调用解包 7 项，但 refiner 第 134 行训练返回 5 项；如走该路径可能触发解包错误，需在复现前核对。未运行训练或验证性能。

本期已检查 reading-packs 目录及 catalog.json，未发现相同标题、arXiv ID 或官方仓库记录；未修改历史成果。仅新建本 Markdown。
