# 2026-12-04 | Driving on Registers (DrivoR)

## 1. 论文原文 PDF

- Ellington Kirby et al., **Driving on Registers**, CVPR 2026 主会正式发表，pp. 32058–32069；选定 CVF Open Access 会议版。
- [CVF 官方会议记录](https://openaccess.thecvf.com/content/CVPR2026/html/Kirby_Driving_on_Registers_CVPR_2026_paper.html)
- [CVF 官方 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kirby_Driving_on_Registers_CVPR_2026_paper.pdf) · [arXiv PDF](https://arxiv.org/pdf/2601.05083) · [arXiv 记录](https://arxiv.org/abs/2601.05083)（2026-01-08 首次提交）
- [作者项目主页](https://valeoai.github.io/driving-on-registers/)
- 会议记录与作者主页已核对；本次 PDF 直链读取失败，下载环境亦无法解析 arxiv.org，故未能独立核验 PDF 可下载性，未上传 paper.pdf。可从会议记录或作者主页进入原文。论文方法依据官方摘要、项目主页及源码分析，未声称读完全文。

## 2. 推荐理由

DrivoR 针对多摄像头视觉 Token 传入规划网络后计算开销过大的问题，在预训练 DINOv2 中增加每个相机独立的可学习场景 Register，仅保留这些 Token 给两个轻量解码器：一个生成候选轨迹，另一个预测安全、通行、进度、舒适性等分数。作者项目主页报告四相机场景压缩为 64 个 Token，超过 250 倍压缩；这是下游表示压缩，并非 ViT 全流程 FLOPs 降低 250 倍。

与 VGGT Register Token 学习相关：本方法将额外 Token 直接当作规划下游接口，而非仅作为注意力内部辅助 Token。对 OD/OCC 共享特征的启发是可考虑并行添加紧凑规划分支，不应直接用 64 个 Token 替换需要精细空间信息的检测或 OCC 特征（迁移假设，未验证）。

## 3. 官方代码

[作者仓库 valeoai/DrivoR](https://github.com/valeoai/DrivoR) · [固定 commit fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a](https://github.com/valeoai/DrivoR/tree/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a)

[默认配置](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/planning/script/config/common/agent/drivoR.yaml#L7-L55)：四相机、16 scene tokens/相机、64 候选轨迹、8 个位姿、d_model=256、LoRA rank=32。仓库提供训练、权重和评估说明；README 指出 NAVSIM-v2 评估需要独立 NAVSIM-v2 仓库适配。

## 4. 关键代码解释

### ① ImgEncoder.forward：相机感知 Register
- [DrivoRModel.__init__，L48–55](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/drivor_model.py#L48-L55)
- [timm_ViT._pos_embed，L40–64](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/layers/image_encoder/dinov2_lora.py#L40-L64)
- [ImgEncoder.forward，L359–409](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/layers/image_encoder/dinov2_lora.py#L359-L409)

默认输入图像 [B,4,3,672,1148]，额外可学习 scene_embeds [1,4,16,D_vit]（不同相机参数独立），按 batch 展开。将相机维并入 batch，把 scene tokens 插在 DINOv2 原有 CLS、register 与 patch token 之前；ViT self-attention 完整编码后，仅取前 16 个 scene token，再经过线性 neck 和相机拼接，输出 [B,64,256]。原 DINOv2 的 4 个 register 与新增的 16 个场景 token 并非同一组。Patch 数为 48×82=3936/相机，四相机共 15744 个 patch；64 个 scene token 是下游输入，不代表 backbone 跳过 patch attention。

### ② DrivoRModel.forward：生成和评分解耦
- [候选轨迹生成 L109–172](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/drivor_model.py#L109-L172)
- [评分与 argmax L174–205](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/drivor_model.py#L174-L205)

自车状态经 Linear 变为 [B,1,256]，加到 64 个 learnable trajectory query 上得到 [B,64,256]。轨迹 decoder 读取场景 Token，初始 MLP 和四轮 refinement head 产生 [B,64,8,3]（x,y,heading）。评分分支不是复用轨迹 decoder 的隐藏状态，而是把轨迹坐标展平为 [B,64,24]，detach 后投影成 [B,64,256]，再读取共享场景 Token。该 detach 阻止评分损失通过坐标回传到轨迹生成分支，但共享视觉编码器仍可接收两任务梯度。

每个候选预测六个分项 logits。以 p 表示 sigmoid 后的分数，排序公式：
s = w_nc log(p_nc) + w_da log(p_da) + w_dd log(p_dd) + log(w_ttc p_ttc + w_ep p_ep + w_c p_c)。
argmax 在 64 个候选中选出 [B,8,3]，默认权重 (1,1,0,5,5,2)。调权影响排序，但不等于安全保证。

### ③ DrivoRLoss.forward / score_loss：训练生成器与评分器
- [forward L242–290](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/layers/losses/drivor_loss.py#L242-L290)
- [score_loss L187–231](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/layers/losses/drivor_loss.py#L187-L231)
- [总损失 L307–318](https://github.com/valeoai/DrivoR/blob/fc6e5aa144bbcb5a046e22c18f1bd5cf3af8634a/navsim/agents/drivoR/layers/losses/drivor_loss.py#L307-L318)

生成器对候选轨迹计算每点三维状态 L1 距离、时间维均值，再对候选取最小值，形成 best-of-N 模仿损失；同时有可配置多样性损失与中间阶段权重（默认 prev_weight=0, inter_weight=0，主要优化最后一轮）。scoring_function 生成候选的 oracle 分项标签，评分器使用 BCEWithLogits，TTC 标签为 2 的无效项被 mask，六个 BCE 组合为 final_score_loss。这里的评分监督不是 PPO/GRPO。默认配置关闭额外 agent/area/BEV 分支。

核验：检查 Daylawrence/Paper 默认分支 reading-packs 目录、catalog.json 和历史索引，未发现 DrivoR、Driving on Registers 或 arXiv 2601.05083；未修改历史文件。本次固定 commit 静态源码阅读，无训练、推理或复现实验；PDF 未成功下载。
