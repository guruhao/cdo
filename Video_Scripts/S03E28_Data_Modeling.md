# 视频分镜脚本：S03E28 - 数据建模：画好数据蓝图

**原始文件**：S3_Data_Management_Practice.md
**时长估算**：3分钟
**对应章节**：第28集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 建房子要先画图纸，建数据系统要先**建模**。 | **[对比]** 左边：建筑师画蓝图；右边：数据架构师画 ER 图。 |
| **0:15** | **定义** | 数据建模就是用模型来描述数据的结构和关系。它是数据管理的蓝图。 | **[动画]** 线条连接各个圆点（实体），构建出一个复杂的网络结构。 |
| **0:30** | **三个层次** | 建模分三层：概念、逻辑、物理。 | **[图解]** 剥洋葱/透视图。<br>1. 概念层：客户、订单（业务语言）<br>2. 逻辑层：属性、主键（设计语言）<br>3. 物理层：Table_A, Varchar (数据库语言) |
| **0:50** | **价值** | 为什么要建模？为了**统一语言、减少冗余、提高性能**。 | **[场景]** 一个乱七八糟的仓库（无模型）vs 一个货架整齐的智能仓库（有模型）。 |
| **1:10** | **方法** | 常用方法：ER 建模（适合业务系统）、维度建模（适合分析）。 | **[对比]**<br>ER: 复杂的网状结构 (3NF)。<br>维度: 星型结构 (Star Schema)，中间一个大表，周围一圈小表。 |
| **1:30** | **案例** | 大通要做“新会员系统”，艾利克斯先拉着业务画了三天图。 | **[场景]** 白板前。艾利克斯和业务方热烈讨论：“一个会员能不能有多个等级？” 然后在白板上修改连线。 |
| **1:50** | **原则** | 建模建议：业务参与、适度抽象、面向未来。 | **[动画]** 望远镜看向未来。模型随着时间推移，依然稳固，没有崩塌。 |
| **2:10** | **金句** | 模型是数据的骨架。骨架搭好了，肉（数据）才能长得结实。 | **[隐喻]** 恐龙化石骨架。每一块骨头都严丝合缝，支撑起庞大的身躯。 |
| **2:25** | **结尾** | 图纸画好了，怎么把散落在各处的数据搬进来？下一集：数据集成。 | **[片尾]** 预告：无数条管道连接到一个巨大的水库。 |

---

## 🎨 视觉素材设计

### 1. 三层建模视图 (The 3-Layer View)
- **Conceptual**: Simple bubbles (User -Buy-> Product).
- **Logical**: Rectangles with attributes (User [ID, Name] -> Order [Date, Amt]).
- **Physical**: SQL Code (CREATE TABLE...).

### 2. 星型模型 (Star Schema)
- **Visual**: A bright star in space.
- **Center**: Fact Table (Transaction).
- **Points**: Dimension Tables (Time, Location, Product, Customer).

---

## 🤖 AI Prompt 参考
**场景：数据蓝图构建**
> **Prompt:** A holographic architect working on a glowing blue blueprint of a data city. The structures are tables and relationships floating in mid-air. High tech, precise, complex but organized. --ar 16:9
