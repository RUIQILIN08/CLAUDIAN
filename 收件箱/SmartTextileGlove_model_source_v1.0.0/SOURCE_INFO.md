# SmartTextileGlove 模型源码来源说明

## 论文

- 题目：Capturing complex hand movements and object interactions using machine learning-powered stretchable smart textile gloves
- 期刊：Nature Machine Intelligence
- DOI：https://doi.org/10.1038/s42256-023-00780-9
- 在线发表：2024-01-12

## 官方代码

- GitHub：https://github.com/arvintashakori/SmartTextileGlove
- 代码版本：v1.0.0
- Commit：`cc7970103b907e0ef27b610f9ef78f141a10ed5f`
- Zenodo DOI：https://doi.org/10.5281/zenodo.10128938

论文 Code Availability 明确将上述 GitHub 仓库指定为支撑研究结论的代码来源。

## 本文件夹内容

- `Python/Script/main.py`：论文模型的主要训练、交叉验证、预训练和评估入口。
- `Python/Script/utils.py`：双向 LSTM、数据准备、传感器掩码/缩放/加噪增强、训练与评价函数。
- `Python/requirements.txt`：官方 Python 依赖版本。
- `Python/setup.py`、`Python/README.md`：安装和运行说明。
- `LegacyNeuralNetworkReference/`：官方仓库中的实时神经网络概念验证脚本，不属于论文主 LSTM 训练入口。
- `README_UPSTREAM.md`：官方仓库总说明。
- `LICENSE`：GNU General Public License v3.0。

## 模型说明

论文主模型是双向 LSTM，不是大语言模型。官方配置的主要结构包括：

- 输入：25 路传感器与 4 路 IMU，共 29 维；
- 输出：25 维关节/手腕姿态；
- 时间窗口：100；
- LSTM 隐藏维度：20；
- 双向 LSTM 后接两层线性层；
- SmoothL1Loss、Adam 优化器和 Early Stopping；
- 五折类内和类间被试交叉验证；
- 对传感器进行掩码、缩放和加噪，以增强鲁棒性。

官方仓库未包含已训练权重文件；`main.py` 从示例或完整数据集训练模型，并通过 `checkpoint.pt` 保存训练过程中的最佳状态。

## 数据位置

论文提供的完整数据入口：

- 项目页：https://feel.ece.ubc.ca/SmartTextileGlove/
- Google Drive：https://drive.google.com/drive/folders/1HWjG_6Y2G7XNEeI19Aids0g-dcufncGJ
- 官方示例数据目录：https://github.com/arvintashakori/SmartTextileGlove/tree/v1.0.0/Codes/Python/Datasets

为了让收件箱保持轻量，本文件夹只保存源码和说明，不包含约 29 MB 的官方示例 CSV，也不包含完整数据集。

## 未包含内容

- Unity 演示工程及其缓存；
- iOS 应用；
- 固件完整工程和编译产物；
- 完整数据集和 Google Drive 数据；
- 训练后权重。

这些内容不属于论文主模型源码的最小可读集合。

## 获取日期

2026-12-10，Asia/Shanghai。
