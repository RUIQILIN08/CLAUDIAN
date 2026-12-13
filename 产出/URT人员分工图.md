# URT 人员分工图

> 关联：[[产出/URT六人长期分工]]、[[产出/URT第一周分工]]。  
> 读法：林岐瑞不是只做协调，而是同时承担三条线的负责、验收与复现复核；每一条线都要留下可交接的长期资产。

```mermaid
flowchart TB
  classDef lead fill:#0f766e,color:#ffffff,stroke:#0f766e,stroke-width:2px
  classDef line fill:#f8fafc,color:#0f172a,stroke:#0f766e,stroke-width:1.5px
  classDef asset fill:#f1f5f9,color:#334155,stroke:#94a3b8,stroke-width:1px
  classDef report fill:#fff7ed,color:#7c2d12,stroke:#ea580c,stroke-width:1.5px
  classDef repro fill:#fefce8,color:#713f12,stroke:#ca8a04,stroke-width:2px

  L["林岐瑞<br/>负责人 · 问题定义 / 验收 / 周报"]:::lead

  subgraph HW["硬件线"]
    HM["程天佑 · 范松哲<br/>手套装配与传感器固定"]:::line
    HA["长期资产<br/>手套工艺<br/>传感器固定<br/>重戴一致性"]:::asset
  end

  subgraph SW["软件线"]
    SM["田思远 · 陈一轩<br/>固件 · 采集程序 · 特征分类 · 闭环"]:::line
    SA["长期资产<br/>固件与采集程序<br/>特征与分类<br/>闭环演示"]:::asset
  end

  subgraph DT["数据与监督线"]
    DM["赵文清 · 何静文老师（班主任）<br/>数据记录 · 监督与签字"]:::line
    DA["长期资产<br/>采集协议<br/>原始数据归档<br/>复现记录 · 经费台账"]:::asset
  end

  L -->|负责并验收| HM
  L -->|负责并验收| SM
  L -->|负责并验收| DM

  HM --> HA
  SM --> SA
  DM --> DA

  HM -->|每周日提交| PKG["复现包<br/>原始数据 + 实际使用的模型 / 代码 / 配置"]:::report
  SM -->|每周日提交| PKG
  DM -->|每周日提交| PKG
  L -->|共同负责| R["复现审核<br/>林岐瑞 + 赵文清 + 何静文老师（班主任）"]:::repro
  DM -->|组织核对| R
  PKG --> R
  R -->|老师独立重跑，数据与结果对得上| W["周报 30 分钟<br/>重点组：一件东西 + 一个数字<br/>维系组：一个数字<br/>监督线：本周支出 / 累计 / 未报销笔数<br/>负责人：风险 + 下周轮换决定"]:::report
  R -.->|对不上：退回补齐并重跑| PKG
```

## 读图规则

- 三条线都有明确成员，但只有林岐瑞对“验收是否通过”统一负责。
- 程天佑、范松哲守住硬件工艺；田思远、陈一轩守住软件闭环。
- 赵文清守住数据与实验记录；何静文老师负责监督、签字和独立重跑复核。
- 每周日三条线都提交“原始数据 + 实际使用的模型 / 代码 / 配置”；复现包对不上，不能进入周验收。
- 周报不是进度汇报，而是“原始数据 + 模型 / 代码 / 配置 + 复现结果 + 数字 + 经费 + 风险 + 下周是否轮换”的统一入口。

下一张图：[[产出/URT科研闭环图]]
