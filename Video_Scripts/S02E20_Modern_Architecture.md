# 视频分镜脚本：S02E20 - 现代数据架构全景

**原始文件**：S2_Data_Govorance_Basic.md
**时长估算**：4分钟
**对应章节**：第20集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 你的公司还在用十年前的架构吗？今天带大家看一眼**未来**。 | **[特效]** 穿越时空隧道，从复古机房穿越到科幻数据中心。 |
| **0:15** | **传统vs现代** | 传统架构：本地部署、批量处理、僵化。现代架构：云原生、实时、弹性。 | **[对比]**<br>传统：笨重的台式机，慢吞吞的进度条。<br>现代：轻盈的云朵，飞速流动的光线。 |
| **0:30** | **六层组件** | 大通零售现在的架构长什么样？艾利克斯展示了六层全景图。 | **[全景图]** 逐层点亮大楼的每一层。 |
| **0:40** | **层级详解** | 1. **源头**：POS、APP、IoT 设备。<br>2. **采集**：像水管一样把数据抽上来。<br>3. **存储**：核心层。<br>4. **处理**：清洗加工。<br>5. **服务**：API 接口。<br>6. **治理**：贯穿始终。 | **[动画]** 每一层出现对应的图标。<br>Layer 3 (Storage) 是最大的，闪着核心光芒。 |
| **1:10** | **主流模式** | 目前最火的模式有三种。 | **[分屏]** 三个卡片展示。 |
| **1:15** | **模式一** | 第一，**湖仓一体 (Lakehouse)**。大通就选了这个。它既有数据湖的灵活性（存视频、日志），又有仓库的规范性（存报表）。 | **[图解]** 左边是湖 (Lake)，右边是仓库 (Warehouse)。两者融合变成 Lakehouse。 |
| **1:35** | **模式二** | 第二，**数据网格 (Data Mesh)**。适合超大型企业。把数据权下放给业务域，去中心化。 | **[图解]** 蜂巢结构。每个格子里有自己的小生态，通过网格连接。 |
| **1:50** | **模式三** | 第三，**数据编织 (Data Fabric)**。用 AI 把分散的数据虚拟连接起来，像织布一样。 | **[图解]** 智能飞梭在数据节点间穿梭，织出一张发光的布。 |
| **2:10** | **选型建议** | 怎么选？不要盲目追新。大通选湖仓一体，是因为我们要同时处理 POS 交易（结构化）和 摄像头视频（非结构化）。 | **[场景]** 艾利克斯在做决策矩阵分析。Checklist: ✅ Structured + Unstructured = Lakehouse. |
| **2:30** | **金句** | 架构没有最好的，只有最适合的。能支撑业务快跑的架构，就是好架构。 | **[画面]** 大通零售的业绩曲线随着新架构的上线而飙升。 |
| **2:45** | **季终总结** | 第二季“数据治理基础篇”到此结束。我们讲了战略、治理、元数据、标准、架构。 | **[蒙太奇]** 快速回顾 S02E09 到 S02E20 的关键画面。 |
| **3:00** | **下季预告** | 基础打牢了，怎么实战？下一季“数据管理实战篇”，我们聊聊数据质量——为什么你的数据总是错的？ | **[片尾]** 预告：Season 3 - Data Management Practice. |

---

## 🎨 视觉素材设计

### 1. 现代架构楼层图 (Modern Data Stack)
- **Sources**: ERP, SaaS, Logs.
- **Ingestion**: Fivetran/Airbyte icons.
- **Storage**: Snowflake/Databricks icons.
- **Transformation**: dbt icon.
- **Consumption**: Tableau/Looker icons.

### 2. Lakehouse 视觉化
- **Lake**: Unstructured, wild water (Raw Data).
- **Warehouse**: Structured, bottled water (Clean Data).
- **Lakehouse**: A modern water processing plant built on the lake, outputting various products.

---

## 🤖 AI Prompt 参考
**场景：湖仓一体**
> **Prompt:** A futuristic architectural concept combining a natural blue lake with a high-tech structured glass warehouse building sitting on top of it. Data flows from the lake into the building and turns into organized energy beams. --ar 16:9
