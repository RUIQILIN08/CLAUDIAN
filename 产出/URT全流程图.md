# URT 全流程图

> 只画阶段、职能、门禁和轮换。人员关系见：[[产出/URT人员分工图]]。

```mermaid
flowchart LR
  classDef stage fill:#f8fafc,color:#0f172a,stroke:#334155,stroke-width:1.5px
  classDef gate fill:#fefce8,color:#713f12,stroke:#ca8a04,stroke-width:2px
  classDef lead fill:#0f766e,color:#ffffff,stroke:#0f766e,stroke-width:2px
  classDef hardware fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7,stroke-width:1.5px
  classDef software fill:#ede9fe,color:#4c1d95,stroke:#7c3aed,stroke-width:1.5px
  classDef data fill:#dcfce7,color:#14532d,stroke:#16a34a,stroke-width:1.5px
  classDef report fill:#fff7ed,color:#7c2d12,stroke:#ea580c,stroke-width:1.5px
  classDef repro fill:#fefce8,color:#713f12,stroke:#ca8a04,stroke-width:2px

  P1["① 立题与约束<br/>🔷 硬件 ○ ｜ 🟪 软件 ○ ｜ 🟩 数据 ○"]:::stage
  G1{"G1 能用一句话说清<br/>什么变化算成功"}:::gate
  P2["② 方案与选型<br/>🔷 硬件 ● ｜ 🟪 软件 ○ ｜ 🟩 数据 ○"]:::stage
  G2{"G2 关键器件真实存在<br/>可购、可替代"}:::gate
  P3["③ 单点验证<br/>🔷 硬件 ● ｜ 🟪 软件 ○ ｜ 🟩 数据 –"]:::stage
  G3{"G3 信号明显<br/>大于波动"}:::gate
  P4["④ 数据形成<br/>🔷 硬件 ○ ｜ 🟪 软件 ○ ｜ 🟩 数据 ●"]:::stage
  G4{"G4 数据可重开<br/>可追溯"}:::gate
  P5["⑤ 建模与评估<br/>🔷 硬件 – ｜ 🟪 软件 ● ｜ 🟩 数据 ○"]:::stage
  G5{"G5 换人仍成立"}:::gate
  P6["⑥ 闭环与结题<br/>🔷 硬件 ○ ｜ 🟪 软件 ● ｜ 🟩 数据 ●"]:::stage
  G6{"G6 外人在场能跑通<br/>老师独立重跑<br/>数据与结果对得上"}:::gate

  P1 --> G1 --> P2 --> G2 --> P3 --> G3 --> P4 --> G4 --> P5 --> G5 --> P6 --> G6
  G6 -.->|门禁未过：回上一层，不推进| P4

  L["负责人<br/>贯穿全程"]:::lead
  L -.-> P1
  L -.-> P2
  L -.-> P3
  L -.-> P4
  L -.-> P5
  L -.-> P6

  LH["🔷 硬件线"]:::hardware
  LS["🟪 软件线"]:::software
  LD["🟩 数据与监督线"]:::data

  W["每周日各组提交复现包<br/>原始数据 + 实际使用的模型 / 代码 / 配置"]:::report
  R["复现审核<br/>负责人 · 赵文清 · 何静文老师（班主任）<br/>老师独立重跑"]:::repro
  LH -.->|交复现包| W
  LS -.->|交复现包| W
  LD -.->|组织核对| W
  L -.->|共同负责| R
  W --> R
  R -.->|数据或结果对不上：回数据形成| P4
  R -.->|能重开且结果对得上：作为 G6 证据| G6

  %% 图例：● 主导　○ 支撑　– 不参与
  %% 阶段推进时轮换，门禁没过不轮换。
  %% 复现审核：林岐瑞、赵文清、何静文老师共同负责；老师独立重跑并核对结果。
```

## 图例

| 标记 | 含义 | 颜色 |
| --- | --- | --- |
| ● | 主导 | 对应职能线色 |
| ○ | 支撑 | 对应职能线色 |
| – | 不参与 | 无 |

