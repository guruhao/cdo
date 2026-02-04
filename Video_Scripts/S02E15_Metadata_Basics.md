# 视频分镜脚本：S02E15 - 元数据：数据的数据

**原始文件**：S2_Data_Govorance_Basic.md
**时长估算**：3分钟
**对应章节**：第15集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 什么是元数据 (Metadata)？简单说，就是“数据的数据”。 | **[特效]** 文字 **Data** 后面出现了它的影子或镜像，写着 **Metadata**。 |
| **0:10** | **比喻** | 想象一下大通零售的数据仓库就是一个巨大的图书馆。如果没有索引卡片，你怎么找书？ | **[场景]** 一个巨大的、无限延伸的图书馆。所有的书都是白皮的，没有任何字。艾利克斯在里面迷路了。 |
| **0:25** | **定义** | 这些索引卡片，告诉我们书名、作者、位置，这就是书的元数据。 | **[动画]** 一张卡片飞到白皮书上，书顿时显现出封面和名字。 |
| **0:40** | **三种类型** | 元数据分三类：业务、技术、操作。 | **[图解]** 三个标签贴在一个数据包裹上。 |
| **0:50** | **案例详解** | 比如“销售额”这个数据：<br>1. **业务元数据**：定义它是“实收金额-退款”。<br>2. **技术元数据**：它存在 Oracle 数据库 Table_A 的第3列。<br>3. **操作元数据**：它每天凌晨 2 点更新。 | **[动画]**<br>标签1 (Business): 💰 公式<br>标签2 (Tech): 💻 数据库图标<br>标签3 (Ops): ⏰ 闹钟 |
| **1:15** | **价值一** | 为什么要管它？第一，**让数据可理解**。以前大家看到字段 `amt_01` 都不知是什么，有了元数据，鼠标一指就显示“销售额”。 | **[场景]** 鼠标悬停在晦涩的代码 `amt_01` 上，弹出一个清晰的 Tooltip：销售额 (Sales Amount)。 |
| **1:30** | **价值二** | 第二，**让数据可追溯**。老板问：“这个数据为什么跌了？” 艾利克斯通过血缘分析，发现是源头系统少传了一张表。 | **[动画]** **数据血缘 (Lineage)**。一条线从报表反向延伸，穿过各个系统，最终定位到一个红色的故障节点。 |
| **1:50** | **价值三** | 第三，**让数据可发现**。业务人员可以自己搜数据，不用天天问 IT。 | **[场景]** 业务员在搜索框输入“门店流量”，立刻跳出相关数据集。 |
| **2:10** | **金句** | 元数据是数据的“说明书”。没有它，数据就是一堆看不懂的代码。 | **[对比]** 左边：乱码天书；右边：配有说明书的精密仪器。 |
| **2:25** | **结尾** | 有了元数据，我们就可以建一个“数据商城”了。下一集：数据目录。 | **[片尾]** 预告：一个类似电商网站的界面，商品全是数据。 |

---

## 🎨 视觉素材设计

### 1. 图书馆隐喻 (Library Metaphor)
- **Library**: Data Warehouse.
- **Books**: Data Tables/Files.
- **Index Card**: Metadata.
- **Librarian**: Metadata Management Tool.

### 2. 数据血缘图 (Data Lineage)
- **Visual**: 类似地铁线路图。
- **Left**: Source Systems (POS, ERP).
- **Middle**: Transformations (ETL).
- **Right**: Reports (BI Dashboard).
- **Action**: Highlight the path from a Dashboard number back to the Source.

---

## 🤖 AI Prompt 参考
**场景：数据血缘可视化**
> **Prompt:** A holographic visualization of data lineage. Glowing lines connecting database icons to dashboard charts, flowing like a river. One stream turns red indicating an error. Dark background, UI design style. --ar 16:9
