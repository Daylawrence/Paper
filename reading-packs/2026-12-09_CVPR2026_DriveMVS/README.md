# 2026-12-09｜DriveMVS（CVPR 2026）

## 1. 论文原文 PDF
**LiDAR Prompted Spatio-Temporal Multi-View Stereo for Autonomous Driving** — Qihao Sun, Jiarun Liu, Ziqian Ni et al. CVPR 2026, pp. 14567–14577.
- [CVPR 官方会议记录](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_LiDAR_Prompted_Spatio-Temporal_Multi-View_Stereo_for_Autonomous_Driving_CVPR_2026_paper.html)
- [CVPR 原文 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_LiDAR_Prompted_Spatio-Temporal_Multi-View_Stereo_for_Autonomous_Driving_CVPR_2026_paper.pdf)
- [arXiv v1 PDF](https://arxiv.org/pdf/2603.03765v1)；[版本记录](https://arxiv.org/abs/2603.03765)，2026-03-04，CC BY 4.0。
选定阅读版本：CVPR 2026 正式会议版本。已核实会议记录及 arXiv 摘要，但本次 PDF 请求失败、容器 DNS 无法解析 arxiv.org，未取得 PDF 字节，未上传 paper.pdf；PDF 直链当前能否下载未独立确认。

## 2. 推荐理由
将稀疏 LiDAR 深度用于多视角立体匹配，提供绝对尺度先验；融合单目图像特征、MVS cost volume 和稀疏深度，并通过时序解码稳定深度。与 Depth Pro 不同，这里依赖已知相机位姿及内参，利用多帧几何和可选 LiDAR 提示。适合学习如何把稀疏深度用于 OD/OCC 的共享几何特征，尤其在缺失 LiDAR、低纹理和时序变化下。潜在迁移实验：对比无提示、当前帧提示、邻帧提示和两者都有，评估分距离深度误差及 OCC IoU；不是论文已验证的 OD/OCC 结果。

## 3. 官方代码
[Akina2001/DriveMVS](https://github.com/Akina2001/DriveMVS)，固定 commit [08b9f4eed776e8b9e4bb0555d264fe41e1bce030](https://github.com/Akina2001/DriveMVS/tree/08b9f4eed776e8b9e4bb0555d264fe41e1bce030)。[README](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/README.md) 明确说明公开代码为作者整理后的重实现：原 arXiv v1 权重不再可用，部分组件重新设计，指标不同。代码标注非商业许可，使用时需核查 LICENSE。

## 4. 关键代码解释（静态阅读）
### ① ViewAgnosticFeatureVolumeManager.build_cost_volume
[src/mvsanywhere/modules/view_agnostic_feature_volume.py L92–122](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/src/mvsanywhere/modules/view_agnostic_feature_volume.py#L92-L122)，[L410–446](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/src/mvsanywhere/modules/view_agnostic_feature_volume.py#L410-L446)。
每个候选深度平面计算匹配特征 [B,K,h,w,2]（分数和视角权重 logit），再拼接当前及源视角的 log-depth 距离和 mask，形成 [B,K,h,w,6]。hint_mlp 预测两维残差，其末层零初始化。沿 K 个源视角做 softmax 加权聚合，沿 D 个平面拼接得到 [B,D,h,w]。距离为 |log(z_prompt)-log(z_plane)|；无提示时用 -1 并保留 mask。注意这不是强制把最终像素深度替换成 LiDAR，而是学习调整匹配评分。上游 gather_prompts 将源帧稀疏深度变换到参考相机，通过 z-buffer 保留最近投影点；动态物体可能造成错位。[transfer_sparse_depth L581–648](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/src/mvsanywhere/utils/prompt_utils.py#L581-L648)。

### ② ViTCVEncoder.forward
[src/mvsanywhere/modules/vit_modules.py L270–331](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/src/mvsanywhere/modules/vit_modules.py#L270-L331)。
输入 cost volume [B,D,H/4,W/4]、单目 encoder 中间特征、稀疏提示 [B,4,H,W]（当前与迁移提示各自的编码深度和有效性），以及 [B,1,H,W] mask。提示编码成 patch tokens，在指定 ViT 层先融合单目特征，再将 zero-init MLP(prompt_tokens) 乘有效 patch mask，残差加到 patch tokens；CLS 不接收该提示残差。输出多层特征给 DPT。这样新增提示分支初始化时不改变原有特征，适合已有 backbone 的渐进式改造。

### ③ DPTHeadTemporal._temporal / forward
[src/mvsanywhere/modules/depth_anything_blocks.py L341–451](https://github.com/Akina2001/DriveMVS/blob/08b9f4eed776e8b9e4bb0555d264fe41e1bce030/src/mvsanywhere/modules/depth_anything_blocks.py#L341-L451)。
将 [B*T,C,h,w] reshape 为 [B,C,T,h,w]，在固定空间位置沿时间轴做 self-attention，再恢复 [B*T,C,h,w]。四个时序模块分别位于两个最粗尺度及两个粗尺度融合阶段，输出多尺度 log-depth、sky prediction 和 decoder features。默认最多 32 帧；时序模块零初始化输出投影，初始接近逐帧 DPT。该路径不是显式三维运动补偿，固定像素位置可能跨帧对应不同物体。

去重：检查 reading-packs 目录与 catalog.json，未发现相同标题、arXiv ID 或仓库。源码仅静态阅读，未运行或复现实验。未修改历史文件。
