# URT 科研闭环图

> 关联：[[产出/URT人员分工图]]、[[产出/URT全流程图提示词]]。  
> 读法：上半部分回答“12 周做什么”，下半部分回答“每周验收不过时怎么循环回去”。

```mermaid
flowchart TB
  classDef hw fill:#ecfeff,color:#164e63,stroke:#0891b2,stroke-width:1.5px
  classDef data fill:#f0fdf4,color:#14532d,stroke:#16a34a,stroke-width:1.5px
  classDef software fill:#eef2ff,color:#312e81,stroke:#4f46e5,stroke-width:1.5px
  classDef close fill:#fff7ed,color:#7c2d12,stroke:#ea580c,stroke-width:1.5px
  classDef decision fill:#fefce8,color:#713f12,stroke:#ca8a04,stroke-width:2px
  classDef loop fill:#f8fafc,color:#334155,stroke:#64748b,stroke-width:1.2px
  classDef lead fill:#0f766e,color:#ffffff,stroke:#0f766e,stroke-width:2px
  classDef repro fill:#fefce8,color:#713f12,stroke:#ca8a04,stroke-width:2px

  subgraph HW["硬件线 · 阶段一 · 第 1–3 周"]
    H1["M1 采购到货<br/>¥300 内 · 5 只传感器 · 发票齐"]:::hw
    H2["M2 单通道<br/>伸直/弯曲均值差 ÷ 标准差 > 3"]:::hw
    H3["M3 五通道<br/>只弯一指，其余 4 路 < 10% 满量程"]:::hw
    H4["M4 手套装配<br/>重戴 5 次，读数差 < 15%"]:::hw
  end

  H1 --> H2 --> H3 --> H4

  subgraph DT["数据与监督线 · 阶段二 · 第 4–7 周"]
    D1["M5 采集协议<br/>字段：t, ch1–ch5, label, subject, trial"]:::data
    D2["M6 数据集<br/>5 人 × 4 手势 × 20 次 = 400 段"]:::data
    D3["M7 数据账本<br/>缺失 / 异常可追溯到具体文件"]:::data
  end

  D1 --> D2 --> D3

  subgraph SW["软件线 · 阶段三、四 · 第 8–12 周"]
    S1["M8 baseline<br/>阈值法先跑通"]:::software
    S2["M9 分类<br/>留一人（subject-wise）> 80%"]:::software
    S3["M10 失败分析<br/>哪类错 · 为什么 · 一页"]:::software
    S4["M11 演示<br/>站演 10 次失败 ≤ 1 · 静止 30 秒不误触发"]:::close
    S5["M12 结题<br/>换电脑能复现 · 报告 + 数据 + 代码齐<br/>老师独立重跑 · 结果对得上"]:::close
  end

  S1 --> S2 --> S3 --> S4 --> S5

  H4 -->|手套可用后才正式采集| D2
  D2 -->|交满 400 段才做留一人评估| S2
  S4 -->|闭环成立才允许结题| S5
  D3 -->|账本支持复现| S5

  L["林岐瑞<br/>负责人 · 全程参与三条线<br/>主持验收与复现复核"]:::lead
  A{"本周重点组的验收数字达标？"}:::decision
  B["下周轮换<br/>硬件 → 软件 → 数据与监督"]:::loop
  C["下周不轮换<br/>继续同一重点组攻关"]:::loop
  WR["周报 30 分钟<br/>每周日各组：原始数据 + 实际使用的模型 / 代码 / 配置<br/>重点组：一件东西 + 一个数字<br/>维系组：一个数字<br/>经费：本周 / 累计 / 未报销笔数<br/>风险：一件 + 谁负责 + 何时见分晓<br/>下周：轮换，或“验收未过，不轮换”"]:::loop
  R["复现审核<br/>林岐瑞 + 赵文清 + 何静文老师（班主任）<br/>老师独立重跑并核对结果"]:::repro

  L -.->|全程参与| H1
  L -.->|全程参与| S1
  L -.->|全程参与| D1
  L -.->|共同负责| R
  L --> A

  A -->|是| B
  A -->|否| C

  subgraph MAINT["非重点组 · 每周一次 10 分钟冒烟测试"]
    MH["硬件线<br/>通电读一次 5 通道<br/>确认仍在量程"]:::loop
    MS["软件线<br/>跑一次假数据脚本<br/>确认还能出混淆矩阵"]:::loop
    MD["数据线<br/>文件数是否与台账一致"]:::loop
  end

  MH -->|交一个数字| WR
  MS -->|交一个数字| WR
  MD -->|交一个数字| WR
  B --> WR
  C --> WR
  WR --> R
  R -->|数据与结果对得上| A
  R -.->|对不上：退回数据形成并补齐复现包| D2

  %% 默认顺序：硬件 → 软件 → 数据与监督，三周一循环。
  %% 本周验收没过，下周不轮换；轮换由验收决定，不由日历决定。
  %% 非重点组只做维系：每周一次 10 分钟冒烟测试，交一个数字；不发展、不创新。
  %% 每周日各组提交原始数据和实际使用的模型/代码/配置；林岐瑞、赵文清、何静文老师负责复现审核。
```

## 两条时间线

- **阶段主线**：硬件 M1–M4 → 数据 M5–M7 → 模型 M8–M10 → 演示与结题 M11–M12。
- **周轮换线**：硬件 → 软件 → 数据与监督；验收数字不达标时停在原重点组，不按日历强行轮换。

## 六个不能省略的回环

1. 手套装配未过 M4，不进入正式数据采集。
2. 数据不足 400 段，不做留一人分类评估。
3. 失败分析没有写清“哪类错、为什么”，不进入站演。
4. 每周日没有交齐“原始数据 + 实际使用的模型 / 代码 / 配置”，不进入周验收。
5. 老师独立重跑时数据与结果对不上，退回数据形成并补齐复现包。
6. 新电脑无法复现，不把 M12 判为完成。

上一张图：[[产出/URT人员分工图]]
