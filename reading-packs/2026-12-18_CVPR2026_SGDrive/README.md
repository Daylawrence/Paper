# 2026-12-18 | SGDrive (CVPR 2026)

## 1. 论文原文 PDF
**SGDrive: Scene-to-Goal Hierarchical World Cognition for Autonomous Driving** — Jingyu Li 等，CVPR 2026 Poster，4032–4042；arXiv:2601.05640（2026-01-09 首次提交）。选读 CVPR 会议版。
- [CVF 官方 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_SGDrive_Scene-to-Goal_Hierarchical_World_Cognition_for_Autonomous_Driving_CVPR_2026_paper.pdf)
- [arXiv PDF v2](https://arxiv.org/pdf/2601.05640v2) · [摘要](https://arxiv.org/abs/2601.05640)
- [CVF 官方补充材料](https://openaccess.thecvf.com/content/CVPR2026/supplemental/Li_SGDrive_Scene-to-Goal_Hierarchical_CVPR_2026_supplemental.pdf)
- [会议书目](https://dblp1.uni-trier.de/rec/conf/cvpr/LiWHHSHLZZ26.html)

作者仓库及 CVF 补充材料确认会议归属。主文 PDF 直连请求失败，容器下载遇到 DNS 解析失败；未独立验证 PDF 当前可下载、未上传 paper.pdf。依据官方摘要、补充材料文本及实际源码阅读；补充材料页面截图请求也失败。

## 2. 推荐理由
通用 VLM 的语义理解不等于驾驶几何、动态目标和短期目标理解。SGDrive 将世界知识拆成场景（OCC）、交通参与者（Agent）及目标点（Goal），通过当前与未来监督训练特殊 Token，再将隐藏状态作为扩散轨迹规划条件。与 OD/OCC 合训直接相关：可以研究结构化任务监督如何影响共享特征和下游规划，而不必让 VLM 逐数字生成轨迹。官方补充材料指出当前方案仅使用前视输入；Table 5 报告 EPDMS 86.2，ReCogDrive-8B 为 83.6（作者结果，未复现）。

## 3. 官方代码
[LogosIntelligenceLab/SGDrive](https://github.com/LogosIntelligenceLab/SGDrive) · [固定 commit](https://github.com/LogosIntelligenceLab/SGDrive/commit/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8)：`d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8`。
[训练说明](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/docs/Train_Eval.md)：VLM 驾驶预训练、扩散模仿学习、RL 微调；公开代码存在，README 的模型下载仍标注 coming soon，不保证完整复现。训练说明提供隐藏特征缓存选项，注明约需 1–2 TB 磁盘。

## 4. 关键代码解释
### ① InternVLChatModel_WM.forward：结构化多任务监督
[源码 L448–538](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/internvl_chat/internvl/model/internvl_chat/modeling_internvl_chat_wm.py#L448-L538)
从语言模型末层 [B,N,C] 按特殊 token ID 选取 world/dream 表征，拆分 OCC、Agent、Goal，当前 OCC logits reshape 为 [B,2,100,100,16]，未来 OCC 使用 lidar_gt_dream，Agent 分支使用当前/未来目标标签。启用全部分支且存在语言标签时，源码总损失为 L_LM + L_occ + 0.1 L_agent + L_goal + L_occ_future + 0.1 L_agent_future。这里不是仅对文本做 SFT，而是直接监督隐空间的驾驶知识。
### ② SGDriveBackbone.forward：提取规划条件
[数量配置 L125–135](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/navsim/agents/sgdrive/sgdrive_backbone.py#L125-L135) · [构造输入及提取 L315–438](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/navsim/agents/sgdrive/sgdrive_backbone.py#L315-L438)
默认配置下 world 625+50+1=676，dream 625+50=675。当前/未来分支按 ID 从末层抽取，输出 occ_out [B,625,C]、agent_out [B,50,C]、gp_out [B,1,C]、dream_occ_out [B,625,C]、dream_agent_out [B,50,C]；这些是特征，不是已解码 OCC 或检测结果。当前 world-model 路径使用 questions[0] 构建 prompt，不能直接假设支持任意 batch 的独立问题。
### ③ SGDriveDiffusionPlanner.forward：条件扩散轨迹训练
[默认配置 L93–119](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/navsim/agents/sgdrive/sgdrive_diffusion_planner.py#L93-L119) · [实际训练路径 L731–840](https://github.com/LogosIntelligenceLab/SGDrive/blob/d25cdce3f12e2dc8828d5db6a6add2f5dcad87f8/navsim/agents/sgdrive/sgdrive_diffusion_planner.py#L731-L840)
将输入的多组 VLM 特征沿 token 维拼接，再经 feature_encoder；用 GT 归一化轨迹 [B,8,3]（默认配置）和随机噪声构造 x_t = sqrt(alpha_bar_t)*x_0 + sqrt(1-alpha_bar_t)*epsilon。融合历史轨迹、平均视觉条件和带噪动作特征，DiT 同时接收完整视觉条件及 ego 状态，action_decoder 预测噪声，MSE(epsilon_hat,epsilon) 训练。此处是监督扩散训练，不是 GRPO。默认 sampler 为 DDIM；当前 use_ori=False 的 flow 分支大量逻辑被注释且未赋值 loss，切换 flow 可能触发未定义变量错误（静态分析，未运行）。

建议优先读①②，考虑在 OD/OCC 共享特征上增加未来 OCC/Agent 辅助监督并与原配置消融对比；这是迁移设想而非论文已验证结论。

去重：读取历史 catalog、索引及最近 45 条提交，并搜索标题简称、arXiv ID 和官方仓库名，未发现重复；目录网页未能打开，无法保证未索引的全部历史文件无重复。源码为固定 commit 静态阅读，未训练或运行。不修改历史成果，不生成翻译、HTML、ZIP。
