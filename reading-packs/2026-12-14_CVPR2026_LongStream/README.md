# LongStream — 2026-12-14

## 1. 论文原文 PDF

**LongStream: Long-Sequence Streaming Autoregressive Visual Geometry** — CVPR 2026（作者官方项目页与官方代码仓库标注；本次 CVF 页面直连失败）。选读 arXiv:2602.13172v1，2026-02-13。

- [官方 PDF](https://arxiv.org/pdf/2602.13172v1)
- [arXiv 官方原文入口](https://arxiv.org/abs/2602.13172)
- [arXiv 官方 HTML 原文](https://arxiv.org/html/2602.13172v1)
- [作者项目页](https://3dagentworld.github.io/longstream/)

已读取官方 HTML 原文（CC BY 4.0），但 PDF 直连请求失败，下载环境 DNS 解析失败，未获得 PDF 二进制，未上传 paper.pdf，不能独立确认 PDF 当前可下载。

## 2. 推荐理由

长序列三维重建中，固定首帧参考导致位姿外推难度随时间增长；缓存中长期残留的信息也会干扰局部匹配。LongStream 改为关键帧相对位姿、独立米制尺度预测、缓存一致训练及周期刷新。作者报告 18 FPS；项目页 KITTI 11 序列平均 ATE 为 51.90，StreamVGGT 为 226.15（作者实验，非本次复现）。

适合结合 VGGT、Depth Pro 和之前的 STAC 阅读：STAC 侧重免训练的缓存压缩及三维空间记忆，LongStream 侧重局部坐标与尺度建模以及训练/推理缓存一致性。对自动驾驶长视频重建，可比较刷新间隔对位姿漂移、深度误差和显存的影响。注意局部位姿组合仍可能累积误差，并非保证无漂移。公开配置评估开启 align_scale，验证绝对米制尺度时应另行明确关闭尺度对齐。

## 3. 官方代码

[3DAgentWorld/LongStream](https://github.com/3DAgentWorld/LongStream)；固定 commit [72399adcc174c3b933607720aba5dfa111254189](https://github.com/3DAgentWorld/LongStream/commit/72399adcc174c3b933607720aba5dfa111254189)。

[官方 README](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/README.md#L20-L29) 确认权重、推理、评估和数据处理已公开，训练代码仍待批准。本期只检查公开推理实现，不声称验证训练过程。

## 4. 关键代码解释

### ① 关键帧选择与相对位姿组合
- [KeyframeSelector.select_keyframes, longstream/streaming/keyframe_selector.py L21–80](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/streaming/keyframe_selector.py#L21-L80)
- [compose_abs_from_rel, longstream/utils/camera.py L8–50](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/utils/camera.py#L8-L50)

关键帧索引 [B,S] 记录每一帧的参考帧。默认固定间隔 8 帧；新关键帧本身仍参考上一关键帧，后续帧才参考新关键帧。相对位姿编码 [B,S,9] 包含平移3、四元数4、FOV2。将相对旋转转成矩阵，按 w2c 约定递推绝对位姿：
R_i = R_(i←k) R_k；t_i = t_(i←k) + R_(i←k) t_k。
输出 [B,S,9]。这避免网络直接回归相对第一帧的长距离运动，但组合误差仍会累计。

### ② 独立尺度 Token
- [LongStream.forward, longstream/models/longstream.py L227–265](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/models/longstream.py#L227-L265)
- [相对位姿、点云和深度缩放 L283–359](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/models/longstream.py#L283-L359)

聚合器末层 [B,S,P,2C] 取 patch_start_idx-1 的尺度 Token [B,S,2C]，时间平均后进入 MLP (2C→256→128→1)，exp 得到正尺度 [B]。仅缩放平移、点云与深度，保留旋转和 FOV。流式逐帧调用时 S=1，所以尺度可随帧变化；不能将这理解为全视频固定单一尺度。论文的尺度解耦训练目标未在公开训练代码中核实。

### ③ 周期刷新 KV Cache
- [run_streaming_refresh, longstream/streaming/refresh.py L163–224](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/streaming/refresh.py#L163-L224)
- [StreamSession.clear_cache_only / forward_stream, longstream/streaming/stream_session.py L210–256](https://github.com/3DAgentWorld/LongStream/blob/72399adcc174c3b933607720aba5dfa111254189/longstream/streaming/stream_session.py#L210-L256)

逐帧输入 [B,1,3,H,W]，模型先以旧缓存处理边界关键帧并记录预测，再清除聚合器/位姿头缓存及参考 Token 状态，用同一帧重新初始化新缓存（record=False，避免重复输出）。refresh 参数计入两个关键帧端点，故每 refresh-1 个关键帧间隔刷新；stride=8、refresh=4 时每 24 帧间隔一次。当前实现对 is_keyframe_s 调用 item()，该刷新路径实际要求单序列 batch。缓存刷新不等于清空已累计的输出，输出转 CPU 保留，整段输出存储仍随序列增长。

状态：已检查历史 reading-packs 目录与 catalog（标题、arXiv ID、仓库均未命中），固定 commit 静态阅读；未运行或训练模型。未修改历史成果。
