# STAC: Plug-and-Play Spatio-Temporal Aware Cache Compression for Streaming 3D Reconstruction

2026-12-02 | CVPR 2026 | 流式三维重建 / KV Cache / VGGT

## 1. 原文 PDF
- 作者：Runze Wang, Yuxuan Song, Youcheng Cai, Ligang Liu。
- CVPR 2026 正式会议论文，pp. 7567–7576：[CVF 会议页面](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_STAC_Plug-and-Play_Spatio-Temporal_Aware_Cache_Compression_for_Streaming_3D_Reconstruction_CVPR_2026_paper.html)。
- [CVF 原文 PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_STAC_Plug-and-Play_Spatio-Temporal_Aware_Cache_Compression_for_Streaming_3D_Reconstruction_CVPR_2026_paper.pdf)；[arXiv v2 PDF](https://arxiv.org/pdf/2603.20284v2)；[arXiv 页面/HTML](https://arxiv.org/abs/2603.20284)。
- arXiv v2 于 2026-04-08 更新，包含补充材料。会议记录和 arXiv 文本已核查；本次 PDF 直链请求受限，未取得二进制，未上传 paper.pdf，也未验证 PDF 下载成功。

## 2. 推荐理由
普通 VGGT 采用全局注意力，流式变体通过因果注意力复用历史 KV，但缓存随帧数线性增加。STAC 不额外训练主干，将缓存拆为工作时序缓存与长期空间缓存：保留首帧参考、最近帧和重要历史 token；对移出的 KV 按预测的三维位置分体素聚合，并在重访区域时检索。多个已经到达的帧组成 chunk 共同处理。论文报告特定实验条件下内存消耗接近原来的 1/10、推理约快 4 倍，并非所有输入的保证。对 VGGT/Depth Pro 长视频重建与自动驾驶时序感知有参考价值，尤其值得对比普通 LLM KV 缓存与几何感知缓存。论文也指出室外无界场景的活跃体素数量可能继续增加，快速运动物体会干扰空间缓存。

## 3. 官方代码
[Rainzor/STAC](https://github.com/Rainzor/STAC)，固定阅读 commit：`fd7e718597cf9963de85c8fffae32a698e8619f5`（2026-06-15）。作者项目页：[STAC](https://stac-3r.github.io/)。官方仓库支持 STream3R 和 StreamVGGT，提供推理与评估入口；方法本身无需新增训练。

## 4. 关键代码解释

### 4.1 时序缓存：按层、按注意力头选择重要 KV
- [HeavyHittersKV._update_scores](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/h2o.py#L177-L213)
- [HeavyHittersKV._parallel_prune_kv](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/h2o.py#L245-L355)

输入 attention column sum [B,H,1,T]（H 为头数，T 为当前有效缓存 token 数）。沿 batch 与单例维求和得到 [H,T]；实现还乘 T/Tq（Tq 为当前 query 数）。新 token 直接写分数，旧 token 更新为 s_old * temperature + s_new。剪枝先保留固定 pinned 和最近 token，再从剩余候选按每层每头 top-k 选 heavy hitters，输出保留索引 [L,H,T_keep]。L 为缓存管理层数。注意 top-k 不对所有头取同一组索引；分数归一化是代码相对论文简式的实现细节。

### 4.2 空间缓存：被移出的 KV 并非直接删除
- [STACVoxelKV._apply_keep_and_compact / _pool_drops_vectorized_parallel](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/stac_voxel.py#L389-L460)
- [STACVoxelKV._pool_drops_vectorized](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/stac_voxel.py#L591-L657)
- [VoxelKVMerger.insert_and_merge](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/merger.py#L1158-L1235)
- [STACVoxelKV.decode_sparse_attn](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/stac_voxel.py#L209-L268)

由保留索引 scatter 生成布尔 mask，取反得到 drop mask。单层 K/V [H,T,D] -> [H,T_drop,D]，同时取出分数、原始 token 索引和 voxel ID，送入 voxel store。merger 按 head 与 voxel 组合索引分组，对无效 voxel ID 过滤；Python fusion 路径通过相似度判断合并已有代表 token 或进入缓冲区，必要时重新合并以释放容量（[融合逻辑](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/merger.py#L766-L830)）。检索后的 K/V 与 hot cache 沿 token 维拼接，再进行 attention；Q [1,Tq,H,D]，K/V [1,T_hot+T_ret,H,D]，输出 [1,Tq,H,D]。该公开路径要求 B=1 且 CUDA。这不是把所有旧 KV 无条件保留下来，而是有损的空间压缩。

### 4.3 Chunk 推理：先预测几何，再更新缓存位置
- [StreamSession.pipeline](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stream_session.py#L440-L493)
- [STACVoxelKV.retrieve_kv_parallel](https://github.com/Rainzor/STAC/blob/fd7e718597cf9963de85c8fffae32a698e8619f5/stac/stac_voxel.py#L665-L738)

输入 [S,3,H_img,W_img]，分块送入模型，每个 chunk 先前向，随后 get_pointmap 获取 3D 点与有效性 mask；update_kv_mgr_pos 更新位置，再在满足检索条件时读取空间缓存，最后 prune_kv_mgr 执行移出和合并。检索所得 token 用于后续推理；不能把这里的检索说成当前 chunk 的二次前向。多个到达帧一起处理能提高 GPU 利用率，但 chunk 越大也可能增加等待延迟。建议固定主干及输入分辨率，对比 full causal、window、STAC，在 50/200/500 帧记录峰值显存、每帧耗时、深度误差及位姿漂移；单独评估动态物体区域和重访场景。

以上为固定 commit 的源码静态阅读，未执行模型或复现实验。去重已检查用户仓库 reading-packs 目录及 catalog.json（未发现 STAC、2603.20284 或 Rainzor/STAC）。本期仅新增此笔记；无翻译、HTML、ZIP、旧包修复。
