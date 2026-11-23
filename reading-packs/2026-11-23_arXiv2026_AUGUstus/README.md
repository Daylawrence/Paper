# AUGUstus：自动驾驶 VLA 中统一动作生成与语言理解

- **推荐日期**：2026-11-23
- **论文全名**：AUGUstus: Autonomous Driving VLA Model with Unified Generation and Understanding
- **论文版本**：arXiv:2610.16985（2026-10-12 首次提交）；截至本次查验按 **2026 年 arXiv 预印本** 标注，**不冒称已被某顶会录用**。
- **研究方向**：自动驾驶 VLA、Flow Matching、CoT、GRPO

## 1. 原文 PDF

- [arXiv 官方原文 PDF](https://arxiv.org/pdf/2610.16985)
- [arXiv 摘要及论文版本](https://arxiv.org/abs/2610.16985)
- **仓库 PDF 状态**：本次无法取得原文 PDF 二进制文件，因此未将 paper.pdf 上传至此目录；请使用上面的官方 PDF 直达链接。没有用占位文件替代原件。

## 2. 推荐理由

自动驾驶 VLA 面临一个冲突：先自回归生成 CoT 再产生动作，容易引入额外延迟；直接输出连续轨迹又可能无法充分利用 VLM 的空间理解能力。**AUGUstus 的核心做法是“训练时动作在前、CoT 在后，推理时可以只生成动作”。** 它在同一 Qwen3.5-2B 基础模型上结合连续动作去噪和文本监督，利用注意力结构让 CoT 学习影响共享模型参数，却不让动作预测依赖未来生成的 CoT。随后通过联合动作与文本的 GRPO 后训练改善规划。

与此前阅读的 AutoVLA、MindDrive 不同，最值得研究的是 **连续动作的 Flow Matching 与离散 CoT 的 GRPO 如何在一个主干中协同优化**。作者报告 NAVSIM v1 **94.6 PDMS**、NAVSIM v2 **90.7 EPDMS**；这些为论文报告结果，**不是本次复现结果**。尤其适合已有 Qwen、SFT/GRPO 和自动驾驶规划基础的研究者。

## 3. 官方代码链接

- [作者官方 GitHub：haha-yuki-haha/AUGUstus](https://github.com/haha-yuki-haha/AUGUstus)
- **固定阅读 commit**：[`edf3422304e4b2987e839a9212cf1176782e7380`](https://github.com/haha-yuki-haha/AUGUstus/tree/edf3422304e4b2987e839a9212cf1176782e7380)
- 作者项目页：[augustus-ad.github.io](https://augustus-ad.github.io/)

仓库提供 SFT、GRPO、NAVSIM 评测相关代码及模型资源说明；完整训练还需要按作者说明准备 Qwen3.5-2B、NAVSIM 数据和相应标注。

## 4. 关键代码解释（实际静态阅读，3 处）

**① Action-first 的注意力掩码——`TransfusionQwen3p5._build_transfusion_attn_mask`**

- 代码：[SFT/model/model_qwen3p5.py L1063–1135](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_SFT/model/model_qwen3p5.py#L1063-L1135)；[前向拼接 L1278–1312](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_SFT/model/model_qwen3p5.py#L1278-L1312)。
- 输入为上下文长度 `ctx_len`、batch 大小 `B`、上下文 padding mask 及 CoT 长度。开启 `action_first` 后，序列排列为 `[ctx | actions(T) | <BOT> | CoT | <EOT>]`；上下文因果注意力，动作 Token 彼此双向可见并可看上下文，CoT 可看动作，动作**不能反向看 CoT**。
- **作用**：训练时 CoT 监督通过共享主干改善动作表征；推理时不必先生成 CoT。默认训练配置明确设置 `use_action_first: true`（[配置 L4–13](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_SFT/configs/navsim_qwen3p5.yaml#L4-L13)）。

**② 连续轨迹的 Flow Matching——`FlowMatching.q_sample` / `training_losses`**

- 代码：[SFT/model/diffusion.py L97–155](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_SFT/model/diffusion.py#L97-L155)；[实际前向动作损失 L1443–1490](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_SFT/model/model_qwen3p5.py#L1443-L1490)。
- 输入轨迹 `x0: [B,T,3]`（位置 x/y、航向），随机采样 `t: [B]` 和同形噪声，构造 `x_t=(1-t)x0+tε`。动作 Token 编码后经主干及 Decoder **直接预测干净轨迹 `x0`**，再由去噪更新求出生成轨迹，而不是自回归逐点生成。
- **实现细节**：`diffusion.py` 中 `training_losses` 使用 MSE；模型实际 `forward` 的基础轨迹损失也以平方误差计算，并额外加入动作空间 L1 辅助项。核对论文目标时应区分二者，不能概括为“代码只使用 L1”。

**③ 联合动作与 CoT 的 GRPO——`hybrid_grpo_loss_from_rollout`**

- 代码：[GRPO/recipe/transfusion/loss.py L173–232](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_GRPO/recipe/transfusion/loss.py#L173-L232)、[L399–448](https://github.com/haha-yuki-haha/AUGUstus/blob/edf3422304e4b2987e839a9212cf1176782e7380/AUGUstus_GRPO/recipe/transfusion/loss.py#L399-L448)。
- 输入 rollout 连续轨迹的 SDE 记录（如 `x_in: [S,B,T,D]`）、归一化优势 `advantages: [B]` 及 CoT Token 的旧策略 `logp: [B,R]`。动作分支根据每步连续扩散转移的闭式 log-ratio 算 clipped GRPO；文本分支根据 CoT 的逐 Token 概率比计算 clipped GRPO，可分别加入到参考策略的 KL 正则。
- 损失组合为 `action_coef * action_loss + cot_coef * cot_loss`；两分支可共享组相对优势，也支持分别提供优势。这样连续轨迹与离散文字无需强行变成同一种动作表示。

**验证范围**：已读取上述固定 commit 的实际源码及训练配置，仅进行静态分析；没有运行训练、推理、奖励评测或验证作者报告的指标。本期不提供翻译、HTML 或 ZIP，也不修改历史论文资料。
