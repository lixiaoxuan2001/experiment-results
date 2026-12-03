# 实验记录 / Experiment Results

记录复现实验的结果。每个实验目录包含原图（`images/`）、结果（`results/`）和可直接打开的网页（`index.html`），以及完整的实验说明（`README.md`）。

## 目录命名规范

新增实验统一按 **`YYYY-MM-DD_简单总结`** 命名目录，目录内包含：

- `index.html` —— 可打开的对比画廊页（含图例与逐图解读）
- `README.md` —— 权重路径、环境、运行命令等实验记录
- `images/` —— 原图
- `results/` —— 结果图 + 结构化 JSON（可选 masks）

## 实验索引

| 日期 | 实验 | 网页 | 说明 |
|---|---|---|---|
| 2026-12-02 | Hands23（官方示例） | [打开](https://lixiaoxuan2001.github.io/experiment-results/2026-12-02_手物交互检测-hands23/) | Towards A Richer 2D Understanding of Hands at Scale（NeurIPS 2023） |
| 2026-12-02 | HOI-DETR（官方示例） | [打开](https://lixiaoxuan2001.github.io/experiment-results/2026-12-02_手物交互检测-hoidetr/) | Improving and Evaluating Hand-Object Interaction Detection（arXiv:2606.17384） |
| 2026-12-02 | Hands23（自定义图片） | [打开](https://lixiaoxuan2001.github.io/experiment-results/2026-12-02_手物交互检测-自定义图/) | 用 Hands23 推理自定义图片 |
| 2026-12-04 | EgoPW 默认 vs 微调 | [打开](https://lixiaoxuan2001.github.io/experiment-results/2026-12-04_EgoPW-默认vs微调/) | BodySMPLer-X 默认模型与 5 数据集微调模型在 EgoPW 100 张跨序列图像上的 PA-MPJPE 对比（67.40→48.51 mm） |

> 推理权重文件体积较大，不上传；各自 README 中记录了开发机上的绝对路径。
