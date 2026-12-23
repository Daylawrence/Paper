# 2026-12-23 | GenieDrive (CVPR 2026)

## 1. 论文原文 PDF

**GenieDrive: Towards Physics-Aware Driving World Model with 4D Occupancy Guided Video Generation** — CVPR 2026 会议版（CVF Open Access）。
作者：Zhenya Yang, Zhe Liu, Yuxiang Lu, Liping Hou, Chenxuan Miao, Siyi Peng, Bailan Feng, Xiang Bai, Hengshuang Zhao。
arXiv: 2512.12751（2025-12-14 首次提交）。

- [CVF 官方 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_GenieDrive_Towards_Physics-Aware_Driving_World_Model_with_4D_Occupancy_Guided_CVPR_2026_paper.pdf#page=1)
- [arXiv 原文](https://arxiv.org/abs/2512.12751)
- [作者项目主页](https://huster-yzy.github.io/geniedrive_project_page/)
- [香港大学会议书目](https://hub.hku.hk/handle/10722/375948)

已读取 CVF 论文文本并确认会议版；页面截图与 arXiv PDF 直接读取失败。未确认 PDF 再分发授权，不上传 paper.pdf。

## 2. 推荐理由

与直接从驾驶动作生成 RGB 视频不同，GenieDrive 先在可编辑的 4D occupancy 空间中预测未来几何，再将其投影为各相机的语义条件，交给视频生成模型。三平面 VAE 压缩体素特征，双向控制注意力使自车控制和场景特征交互，联合微调使压缩表征适合预测任务。论文报告 occupancy 模块 3.47M 参数、41 FPS（不是整个视频生成链路的速度）。

与你的 OD/OCC 联合训练直接相关：可以探索用现有 OCC 预测结果作为未来几何预测的输入，以及在 OCC 空间插入/删除对象后渲染多视角难例视频。后者可作为 Clip 级难例数据增强的研究方向，仍须验证生成质量及标签一致性，不是论文已验证的 OD/OCC 收益。

## 3. 官方代码链接

[作者仓库 Huster-YZY/GenieDrive](https://github.com/Huster-YZY/GenieDrive)；[固定 commit da48a529ffbe14136688e9b7a56f5d1061c366c5](https://github.com/Huster-YZY/GenieDrive/tree/da48a529ffbe14136688e9b7a56f5d1061c366c5)。
[OCC 训练说明](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/README.md)；[模型权重入口](https://huggingface.co/ANIYA673/GenieDrive)。
代码结构：occ_gen（预测）→ occ_rasterizer（语义投影）→ occ_render（视频生成）。官方说明第一阶段探索过多种配置，没有单一完整可复现的流程，提供第一阶段权重用于第二阶段训练；本次未下载或运行权重。

## 4. 关键代码解释

### ① TriplaneVAE：体素压缩与恢复
[forward_encoder / forward_decoder / forward_plane / latent_sample](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/mmdet3d/models/ee_world/scene_tokenizer/triplane.py#L189-L239)
位于 `occ_gen/mmdet3d/models/ee_world/scene_tokenizer/triplane.py`。

按默认配置推导形状（B=batch，C=64）：
- 类别体素 [B,200,200,16] → embedding、两次 stride=2 的 3D Conv → [B,64,50,50,4]。
- 沿三个轴分别重排并做 Transformer 投影，得到 XY [B,64,50,50]、XZ/YZ 各 [B,64,50,4]；预测各平面均值及 log-variance，训练采样、推理取均值，拼接 [B,64,50,58]。
- 解码将三个平面广播至同一 3D 网格，逐元素相乘并加入位置嵌入，经转置卷积与分类头得到 [B,18,200,200,16]。仅比较同通道的下采样体积与三平面元素数：2900/10000=29%，不同于论文与其他方法比较的 58%。

静态差异：forward_plane 第 228 行将可学习 token 拼在序列末尾，而第 230 行取第 0 个位置；论文描述取可学习 token。不能直接断言代码按 CLS 实现，复现前应核对，未运行确认。该文件独立 forward_train/forward_test 入口存在 exit(-1)，世界模型调用的是 encoder/decoder 接口。

### ② Mutual Control Attention：规划与场景双向交互
[SelfAttention.forward](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/mmdet3d/models/ee_world/world_model/ee_former/self_attention.py#L128-L220)；
[CrossPlanAttention.forward](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/mmdet3d/models/ee_world/world_model/ee_former/cross_plan_attention.py#L105-L170)。

输入场景 query [B,N,C]、规划 token [B,K,C]，先用场景作 Q、规划作 K/V，通过残差注入控制信息，然后执行可变形空间注意力。反向使用规划作 Q、场景作 K/V，输出 [B,K,C] 的更新规划特征，同时返回原场景 query。这样不仅让场景预测感知驾驶控制，也让控制特征吸收场景信息。当前 CrossPlanAttention 的核心使用常规多头注意力，而非其旧注释所称的可变形注意力。

### ③ EE_World：自回归预测与端到端训练
[e2e_forward_sample](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/mmdet3d/models/ee_world/world_model/ee_world.py#L699-L762)；
[e2e_forward_train / e2e_reconstruct_loss](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/mmdet3d/models/ee_world/world_model/ee_world.py#L633-L696)；
[默认配置](https://github.com/Huster-YZY/GenieDrive/blob/da48a529ffbe14136688e9b7a56f5d1061c366c5/occ_gen/configs/world_model/vae_e2e.py)。

默认历史 3 帧 + 当前帧，预测未来 6 帧（0.5 s/帧，即 3 s）。将时序体素编码为 [B,T,64,50,58]，逐步通过 pose_encoder、transformer 和历史状态更新预测下一帧，堆叠得到 [B,6,64,50,58]。训练通过 sample_rate 决定是否使用 GT 更新（具体调度未运行）。将预测 latent 解码成 [B,6,18,200,200,16]，对有效帧计算 CE + Lovasz-Softmax，并监督平移与旋转。无有效帧时返回与计算图相连的零损失。此路径中 latent feature loss 代码被注释，配置中的 recon_loss（CustomFocalLoss）亦不是实际调用的重建损失，不能仅凭配置判断训练目标。

本次为静态源码阅读，未训练或复现实验；不涉及历史文件修改。去重核对 catalog、近期推荐提交及仓库关键词/ID 搜索，未发现 GenieDrive 重复；完整目录网页无法访问，不能保证未索引文件均已覆盖。
