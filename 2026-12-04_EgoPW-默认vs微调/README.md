# EgoPW：默认模型 vs 微调模型（100 张跨序列对比）

在 EgoPW 数据集上，从 **86 个动作序列 / 13 位拍摄者**中随机抽取 **100 张第一人称（ego）图像**，分别用「默认模型」和「微调模型」推理，计算 **PA-MPJPE**，并把标注中的伪 2D 重投影点叠加到推理图上。随后挑选其中 **10 张**（提升最明显且拍摄者不重复）生成左右对比图，记录到本目录。

## 指标（100 张，PA-MPJPE / mm，越低越好）

| 模型 | 均值 | 中位数 | P90 |
|---|---|---|---|
| 默认模型（BodySMPLer-X init） | **67.40** | 60.74 | 101.11 |
| 微调模型（5 数据集微调 snapshot_best） | **48.51** | 45.21 | 69.43 |
| 平均提升 | **-18.90** | -15.53 | -31.68 |

## 两个模型

| 角色 | 权重路径（开发机） | 说明 |
|---|---|---|
| 默认模型 | `/project/fileset/xts0007/260802038/checkpoints/body_smpler_x_h_init.pth.tar` | BodySMPLer-X（SMPLer-X-H 仅身体裁剪版）初始切片权重，21 关节 legacy head，加载时去掉 Head 行（84:90）适配为 20 关节 |
| 微调模型 | `/project/fileset/xts0007/260802038/BodySMPLer-X/output/body_h_5datasets_8gpu_12ep_20261118_110241/model_dump/snapshot_best.pth.tar` | 在 5 个第一人称数据集（EgoPW、SceneEgo、EgoWholeBody、UnrealEgo-RW、EgoFishBody）上微调后的 body-only（20 关节）权重 |

> 备注：微调训练计划 12 epoch，但单 epoch 约 27 小时；`snapshot_best` 为已完成的约 1 个 epoch 后保存的最优快照。

## 运行环境与命令（开发机）

- 环境：`/personal_fast_storage/Program/EgoSmplxPipeline/envs/egosmplx/bin/python`
- 仓库：`/project/fileset/xts0007/260802038/BodySMPLer-X`
- 实验目录：`/project/fileset/xts0007/260802038/experiments/EgoPW_100img_default_vs_finetuned_20261204`

```bash
cd /project/fileset/xts0007/260802038/BodySMPLer-X/main
export PYTHONPATH=/project/fileset/xts0007/260802038/BodySMPLer-X/main:/project/fileset/xts0007/260802038/BodySMPLer-X/data:/project/fileset/xts0007/260802038/BodySMPLer-X/common
PY=/personal_fast_storage/Program/EgoSmplxPipeline/envs/egosmplx/bin/python
EXP=/project/fileset/xts0007/260802038/experiments/EgoPW_100img_default_vs_finetuned_20261204

# 默认模型
CUDA_VISIBLE_DEVICES=0 $PY $EXP/run_infer_eval.py \
  --checkpoint /project/fileset/xts0007/260802038/checkpoints/body_smpler_x_h_init.pth.tar \
  --name default --manifest $EXP/manifest_100.json --outdir $EXP/default

# 微调模型
CUDA_VISIBLE_DEVICES=0 $PY $EXP/run_infer_eval.py \
  --checkpoint /project/fileset/xts0007/260802038/BodySMPLer-X/output/body_h_5datasets_8gpu_12ep_20261118_110241/model_dump/snapshot_best.pth.tar \
  --name finetuned --manifest $EXP/manifest_100.json --outdir $EXP/finetuned

# 生成 10 张对比图
$PY $EXP/make_comparison.py --exp $EXP --n 10
```

## 评估方法

- **选图**：遍历 EgoPW 全部 86 个 `pseudo_gt.pkl`，每个序列先取 1 帧（覆盖全部 86 序列），再随机补 14 帧（每个序列至多 2 帧），共 100 帧。
- **真值**：`pseudo_gt.pkl` 中的 `optimized_local_pose`（15×3）。
- **关节映射**：BodySMPLer-X 输出 20 个身体关节点，按 `EGOPW_TO_BODY` 映射到 EgoPW 的 15 关节。
- **PA-MPJPE**：逐帧相似性 Procrustes 对齐（平移 + 旋转 + 尺度）后计算平均每关节误差，单位 mm。
- **叠加点**：红色 = `ego_reprojected_pose`（EgoPW 标注的伪 2D 重投影点，15×2）；青色 = 模型预测的 20 关节骨架 2D 投影。
- **输入框**：由 `ego_reprojected_pose` 计算人体边界框（extend_ratio=1.2，aspect 保持，ratio=1.25），两个模型使用同一输入框。

## 目录内容

- `images/`：10 张原始 EgoPW 图像
- `results/cmp_*.jpg`：10 张「默认 vs 微调」左右对比图（含 PA-MPJPE 与提升幅度）
- `results/selected_10.json`：10 张的逐图指标
- `results/results_summary.json`：100 张整体指标汇总
- `results/default_pa_mpjpe_per_frame.csv` / `finetuned_pa_mpjpe_per_frame.csv`：100 张逐帧指标
- `results/manifest_100.json`：100 张样本清单（含序列、图像路径与标注）
- `index.html`：可打开的对比画廊页
