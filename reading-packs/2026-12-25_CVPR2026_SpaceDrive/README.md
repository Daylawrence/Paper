# 2026-12-25 | SpaceDrive

## 1. 论文原文 PDF

**SpaceDrive: Infusing Spatial Awareness into VLM-based Autonomous Driving**，CVPR 2026，Peizheng Li、Zhenghao Zhang 等，Mercedes-Benz AG、University of Tübingen 等。选读 arXiv:2512.10719v3（2026-07-12，18 页）。
- [arXiv PDF（本次读取版本为 v3）](https://arxiv.org/pdf/2512.10719)
- [作者提供的主文 PDF](https://zhenghao2519.github.io/SpaceDrive_Page/static/pdfs/SpaceDrive_Infusing_Spatial_Awareness_into_VLM.pdf)
- [作者项目主页与会议书目](https://zhenghao2519.github.io/SpaceDrive_Page/)
- [DBLP 会议记录](https://dblp.dagstuhl.de/rec/conf/cvpr/LiZHYYLSGZ26.html)

两份 PDF 均已读取，arXiv Figure 2 已查看。CVF 会议详情页直连失败，作者主页与 DBLP 确认 CVPR 2026。未确认 PDF 的公开再分发授权，故不向公有仓库复制 paper.pdf。

## 2. 推荐理由

VLM 的数字文本 token 不直接表达连续坐标的距离关系。SpaceDrive 用统一 3D 正余弦编码将米制深度反投影得到的三维坐标和视觉 patch 特征绑定，并让坐标成为 VLM 的专用接口，通过回归头输出轨迹，而不是逐字符预测数字。

流程：多相机 RGB → 冻结的深度估计器 → 相机标定反投影 → 3D PE + 视觉特征 → VLM → 坐标回归头。论文报告 Bench2Drive Driving Score 78.02（论文实验，不是本次复现）。

与 Depth Pro/VGGT 的几何估计工作互补：重点学习如何将米制深度转为 VLM 可读取的空间条件，而非仅输出距离图。可以比较原始视觉特征、加入真实深度 PE、加入预测深度 PE 对轨迹误差的影响。该实验属于迁移建议。

## 3. 官方代码

[作者 GitHub](https://github.com/zhenghao2519/SpaceDrive)；固定 commit `6377cf7eb083c0ab131b65e198aed384e71cfb5c`。
[Qwen 配置](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/configs/spacedrive/spacedrive_qwen.py)、[训练和测试说明](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/docs/train_test.md)、[Qwen 权重](https://huggingface.co/zhenghao2519/spacedrive-qwen2.5vl-7b-unidepth)。官方 README 提供 LLaVA 与 Qwen2.5-VL 权重及训练说明，代码 MIT 许可（不等于论文再分发授权）。本期以 Qwen2.5-VL-7B planning-only 配置为分析对象。

## 4. 关键代码解释

### ① SpaceDrive.position_embeding：深度反投影

[spacedrive.py L342–409](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm/spacedrive.py#L342-L409)

输入 depth [B,V,H,W]、归一化 patch 中心及 lidar2img [B,V,4,4]。先以 min pooling 将深度缩小到视觉 token 网格，优先保留近处物体；然后构造 [u*d,v*d,d,1]（代码对前两项的乘数做 epsilon 下限），乘 lidar2img 的逆矩阵，取前三维，得到 [B,N,3]，N=V*h*w。再调用共享的位置编码器得到 [B,N,C]。这是几何反投影，不是 learned depth-to-feature MLP。深度及标定误差会传播到坐标编码；min pooling 也可能放大离群近深度。

### ② PositionalEncoding3D.forward 与视觉融合

[positional_encoding.py L18–138](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm_utils/positional_encoding.py#L18-L138)；
[custom_qwen.py L720–755](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm_utils/custom_qwen.py#L720-L755)

对 x、y、z 分别用 einsum 乘频率向量，计算 sin/cos，再按轴拼接、裁剪至语言模型隐藏维度 C、乘缩放系数。Qwen 配置的频率基数为 20000，初始 PE 缩放为 0.1，且配置为可学习。图像 token 与同位置 PE 逐元素相加，不增加视觉 token 数量。形状：[B,N,3] → [B,N,C]；视觉嵌入同形状。这里是绝对位置编码，并非对 Q/K 执行 RoPE。

注意：公开 planning-only Qwen 配置为 enable_pe_input=False，虽然开启 io_3d_pos，但不启用通用坐标输入的 masked_scatter 替换分支。不可把论文通用空间问答流程直接等同于该配置的训练路径。

### ③ 坐标输出与回归监督

[custom_qwen.py L247–306](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm_utils/custom_qwen.py#L247-L306)；
[spacedrive.py L206–236](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm/spacedrive.py#L206-L236)；
[spacedrive.py L685–725](https://github.com/zhenghao2519/SpaceDrive/blob/6377cf7eb083c0ab131b65e198aed384e71cfb5c/projects/mmdet3d_plugin/models/vlm/spacedrive.py#L685-L725)

Qwen 使用特殊位置 token mask 与 answer label mask，向左移动一位以选取预测下一个坐标 token 的 hidden state；将位置 token 的普通 LM 标签设为 IGNORE_INDEX。planning_only 选择前六个坐标。两层 MLP（C→C→3，ReLU）解码，取 xy，用 HuberLoss 与真实轨迹坐标计算损失；同时保留普通语言 token 的语言模型损失。有效规划样本数记作 Bv：hidden states [Bv,6,C] → MLP [Bv,6,3] → xy [Bv,6,2]。配置 loss_pos_lambda=1。方法不需要把连续坐标逐位分类。无有效规划标签时，代码通过零值损失保持回归分支计算图。

核验：本次检查历史阅读目录、catalog.json 和仓库关键词搜索，未发现 SpaceDrive 重复记录；固定 commit 源码静态阅读，未运行训练或推理。未修改历史成果。
