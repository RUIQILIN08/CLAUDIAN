# eGaIn 可拉伸手套（手部姿态重建）

> 来源：Park et al., "Stretchable glove for accurate and robust hand pose reconstruction based on comprehensive motion data", *Nature Communications* 15, 5821 (2024)。DOI: 10.1038/s41467-024-50101-w。
> 数据 + 代码：Figshare 10.6084/m9.figshare.2573463670。
> 正文：`收件箱/URT/Stretchable glove for accurate and robust hand pose reconstruction based on comprehensive motion data.pdf`

## 一句话

用 9 条液态金属（eGaIn）微流道 + 显式手模型 + 现场标定，把"这只手多长"和"现在弯多少"分两步估：线性状态空间 + Kalman 出关节角，FK 重建指尖。自校准 3.91°，非校准大手 7.14°。

## 核心

- **硬件**：9 条 eGaIn 微流道，Ecoflex 00-30 基底，GF 3.4；8 mA 恒流，60 Hz，BLE；只测拇指 / 食指 / 中指，10 DoF / 7 关节。
- **真值**：OptiTrack，每根骨 3 个 3 mm 标记定义刚体；外伸 >30 mm 防自遮挡；13 人（9 男 4 女，23–31）。
- **骨长**：10 参数（DP/MP/PP/MB × 3 指）。GP 回归给初值（13 人×5 次穿脱，留一法，误差 2.06 mm / 6.93%）；贝叶斯在线细化，400 s 后误差再降 12.9% / 16.3% / 8.3%。
- **关节角**：状态 x∈R^(10×6)（过去 0.1 s = 6 帧 @60 Hz），观测 y∈R^9；Kalman；A/Q/H/R 按小/大手两组分别最小二乘标定。
- **结果**：表 2 平均误差 3.91°（自校准小）/ 4.16°（自校准大）/ 4.69°（非校准小）/ 7.14°（非校准大）；指尖 3D 误差 3.24 / 4.02 mm（≈工作空间边长 16%）。
- **应用**：虚拟数字键盘、影子戏、Allegro 机械手遥操作；Blender 实时重建 30 Hz。

## 要打折的

- 摘要的 **4.16°** 是表 2 中"自校准 + 大手"单格；非校准大手 7.14°，单关节最高 15.08°（T CMC abd）。
- 只测拇指、食指、中指；无名指与小指按中指比例假设，仅用于可视化。
- 关节角测试只有 4 人（自校准 2 / 非校准 2），每人约 65 s。
- 线性模型只在关节活动范围内近似成立；大变形是超线性的，靠预拉伸分组补偿。

## 相关

[[智能纺织手套]] · [[手部动作捕捉]] · [[URT]]
