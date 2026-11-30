# OpenVO — 2026-11-30

## 1. 原文 PDF
**OpenVO: Open-World Visual Odometry with Temporal Dynamics Awareness** — Phuc D. A. Nguyen, Anh N. Nhu, Ming C. Lin. CVPR 2026, pp. 14208–14218；本笔记以 2026-02-22 的 arXiv:2602.19035 版本为阅读依据。

- [arXiv 原文 PDF](https://arxiv.org/pdf/2602.19035)
- [arXiv 原文及可读取正文](https://arxiv.org/abs/2602.19035)
- [CVPR 正式出版记录](https://openaccess.thecvf.com/content/CVPR2026/html/Nguyen_OpenVO_Open-World_Visual_Odometry_with_Temporal_Dynamics_Awareness_CVPR_2026_paper.html)
- [CVPR 官方 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nguyen_OpenVO_Open-World_Visual_Odometry_with_Temporal_Dynamics_Awareness_CVPR_2026_paper.pdf)

PDF 二进制获取未成功：arXiv PDF 约 29 MB 超出读取限制，CVF 请求返回 403，下载环境 DNS 失败。仅提供原文链接，不上传替代 PDF。会议已由 CVF 出版索引核实；原文内容依据可读取的 arXiv 正文。

## 2. 推荐理由
普通两帧视觉里程计可能对训练时的帧率过拟合，也可能需要已知相机内参。OpenVO 用帧间时间编码调制光流特征，并引入 Metric3Dv2 的度量深度、WildCamera 推断的内参与几何上下文，预测相邻帧的相对位姿。训练通过跳帧覆盖不同采样频率；原文报告在变化帧率的评估中，相对采用相同几何先验的 ZeroVO，各项误差降低 46%–92%（表 4）。不等于所有指标都优于所有 VO 方法。

和 Depth Pro/VGGT 的关联：前者提供尺度深度，后者可提供多帧几何与相机位姿；OpenVO 展示另一条专门面向两帧自车运动的路线。对于 OD/OCC 时序特征融合或行车视频轨迹伪标签，可尝试比较显式 delta-t 条件与固定帧间隔训练；这是建议实验而非论文已验证的结果。

## 3. 官方代码
[PhucNDA/OpenVO](https://github.com/PhucNDA/OpenVO)；[项目主页](https://openvo.github.io/)。
固定 commit: [3e66e6156a007148faf94d4a4dd7f166af4b8cb3](https://github.com/PhucNDA/OpenVO/commit/3e66e6156a007148faf94d4a4dd7f166af4b8cb3)，2026-05-23。
仓库有训练、推理、评估与预训练权重说明；README 仍将分布式训练及部分预处理数据列为待办。仅进行静态源码阅读，未实际运行训练。

## 4. 关键代码解释

### 4.1 时间条件：Time Embedding + FiLM
[time_embed_sin](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/vomodelpp.py#L52-L67)，[FiLM2d](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/vomodelpp.py#L160-L177)，[调用位置](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/vomodelpp.py#L250-L267)，[默认配置](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/configs/openvo.py#L98-L119)。

每对图像附带频率 f (Hz)，转成 dt=1/f；K=8 时将 dt 映射到 [B,17]。两个线性层生成 gamma、beta，广播到 102 通道光流特征：

```python
# 等价简化，便于阅读
t = time_embed_sin(1 / time_freqs, K=8)
g = gamma(t).view(B, 102, 1, 1)
b = beta(t).view(B, 102, 1, 1)
x = x * (1 + g) + b
```

输入/输出 x: [B,102,96,160]（默认尺寸），不改变空间维度。gamma/beta 零初始化，使新增条件层初始为恒等变换。FiLM 是实际启用路径，TimeCrossAttn2d 在 OpenVO 初始化中是注释的消融分支。默认训练采样频率为 nuScenes 12/6/4 Hz，默认 velocity_target=False。

### 4.2 2D 光流与度量深度构造 3D Flow
[project_depth_map_batch](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/vomodelpp.py#L20-L49)。
输入两帧深度 [B,H,W]、二维光流 [B,2,H,W]、内参 [B,4] = fx,fy,cx,cy；第一帧像素反投影成 (X,Y,Z)=((u-cx)D/fx,(v-cy)D/fy,D)。通过光流寻找第二帧采样坐标，用 grid_sample 获取对应深度，深度为 0 的位置回退至第一帧深度；输出两组坐标差 [B,3,H,W]。再用 ViT 编码 3D Flow，与 2D Flow Token 相加。

**论文与当前实现的差异：** 论文第 3.1 节描述完全可微的亚像素采样及对第二帧对应像素反投影（表 1 同时报告可微和不可微变体）。当前 OpenVO.forward 实际调用的 project_depth_map_batch 将采样坐标 detach 后转为整数，且第二次反投影仍使用原始 u,v；因此该路径不能对光流坐标端到端求导，亦不能直接等同于论文的完整可微版本。可在独立实验中使用连续 u+flow_x、v+flow_y 与有效深度 mask，对比几何准确性与梯度；未运行验证。

### 4.3 几何上下文融合与位姿监督
[数据几何构造](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/dataset.py#L373-L413)，[OpenVO.forward / get_loss](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/vomodelpp.py#L254-L311)，[LSTM.forward](https://github.com/PhucNDA/OpenVO/blob/3e66e6156a007148faf94d4a4dd7f166af4b8cb3/src/model/lstm.py#L57-L70)。

数据加载在裁剪、缩放后同步更新相机内参，将深度、内参特征、度量 XY 拼接为 depth_3d。模型分别编码 2D/3D Flow（默认均 [B,15,768]）并逐元素相加；depth_3d 经 128×128 patch embedding 与 8 个注意力块（384×640 时 15 个 patch，每个 768 维）。两路展平拼接成 [B,23040]，送入解码器。LSTM 分支输出 6 个位姿回归值，另一个 MLP 输出 9 个 Fisher 矩阵参数；训练使用 pose MSE 加旋转 Fisher NLL。默认配置回归位移而非速度。

阅读重点：4.1 对不同帧率的条件化与 4.2 的坐标梯度问题。对照源码时应区分论文提出的可微变体和当前公开 forward 路径。

去重：已检查个人仓库 main 的 reading-packs 目录、catalog.json 及根 README，未发现 OpenVO、2602.19035 或对应仓库的既有记录。仅新增本 Markdown，不修改历史成果。
