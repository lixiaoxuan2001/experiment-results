# 手物交互检测 · Hands23（自定义图片）复现结果

- 论文：Towards A Richer 2D Understanding of Hands at Scale（NeurIPS 2023）
- 代码仓库：https://github.com/EvaCheng-cty/hands23_detector
- 复现日期：2026-12-02

## 推理权重路径（开发机）

```
/project/fileset/xts0007/260802038/hands23_detector/model_weights/model_hands23.pth
```

大小约 446 MB（467,798,701 字节）。

## 环境

- conda 环境：`/project/fileset/xts0007/260802038/.conda/hands23`（Python 3.10）
- 关键版本：torch 2.7.0+cu128 / torchvision 0.22.0+cu128 / detectron2 0.6（源码编译）/ opencv-python 5.1.0.95 / pillow 9.5.0

## 运行命令

```
python demo.py --data_dir <输入图目录>/ --save_dir <输出目录>
```

## 硬件与适配说明

- GPU：NVIDIA RPBZZZ6（compute capability sm_120 / Blackwell），CUDA 12.8
- 官方 README 指定的 torch 2.0.0+cu118 不支持 sm_120，改用 torch 2.7.0+cu128
- detectron2 以 `TORCH_CUDA_ARCH_LIST="9.0+PTX"` 从源码编译

## 输入 / 输出

- 输入：`images/`（3 张自定义图片）
- 输出：`results/`（3 张可视化 PNG + `result.json`）
- 掩码：`results/masks/`（每实例分割掩码，前缀 2=hand、3=first object、5=second object）
