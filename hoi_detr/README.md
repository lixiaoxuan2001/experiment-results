# HOI-DETR 复现结果

- 论文：Improving and Evaluating Hand-Object Interaction Detection（arXiv:2606.17384）
- 代码仓库：https://github.com/AhmadDarKhalil/HOI-DETR
- 复现日期：2026-12-02

## 推理权重路径（开发机）

```
/project/fileset/xts0007/260802038/HOI-DETR/checkpoints/epoch_5.pth
```

大小约 5.45 GB（5,855,053,598 字节）。

## 环境

- conda 环境：`/project/fileset/xts0007/260802038/.conda/hoi_detr`（Python 3.10）
- 关键版本：
  - torch 2.7.0+cu128
  - torchvision 0.22.0+cu128
  - mmcv 1.7.2（源码编译，MMCV_WITH_OPS=1）
  - mmdet 2.25.3（仓库自带）
  - timm 0.9.16
  - numpy 1.26.4

## 运行命令

```
export PYTHONPATH=".:$PYTHONPATH"
python demo/demo.py
```

## 硬件与适配说明

- GPU：NVIDIA RPBZZZ6（compute capability sm_120 / Blackwell），CUDA 12.8
- 官方 README 的 torch 1.11（x86）/ 2.4.1（Hopper）不支持 sm_120，改用 torch 2.7.0+cu128
- mmcv 1.7.2 以 `MMCV_WITH_OPS=1`、`TORCH_CUDA_ARCH_LIST="9.0+PTX"` 从源码编译

## 输入 / 输出

- 输入：`images/`（11 张原图）
- 输出：`results/`（11 张可视化 JPG + `predictions.json`）
