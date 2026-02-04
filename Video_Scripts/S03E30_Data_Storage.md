# 视频分镜脚本：S03E30 - 数据存储：选对数据的家

**原始文件**：S3_Data_Management_Practice.md
**时长估算**：3分钟
**对应章节**：第30集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 数据也要有个家。是住大别墅（高性能存储），还是住胶囊房（廉价存储）？ | **[比喻]** 豪宅 vs 仓库。数据宝宝在选择住所。 |
| **0:15** | **选型** | 没有最好的，只有最适合的。关系型数据库、NoSQL、数仓、数据湖、对象存储... | **[货架]** 展示不同类型的存储产品 Logo (MySQL, Redis, S3, Hadoop)。 |
| **0:30** | **考量因素** | 怎么选？看五点：类型、数据量、访问模式、实时性、**成本**。 | **[五维图]** 像选车的参数配置表。 |
| **0:45** | **案例** | 大通的交易数据（热数据）存在 SSD 硬盘上，贵但快；历史日志（冷数据）存在磁带库里，便宜但慢。 | **[对比]**<br>热数据：赛车 (Fast, Expensive)<br>冷数据：货车 (Slow, Cheap) |
| **1:05** | **分层策略** | 这叫**数据分层存储**。热、温、冷、归档。 | **[温度计]**<br>🔥 Hot: SSD/Memory<br>🌡️ Warm: HDD<br>❄️ Cold: Cloud Archive |
| **1:25** | **销毁** | 数据也有寿命。过期的促销数据，该销毁就销毁，别占地方。 | **[场景]** 碎纸机（数字版）。过期数据被粉碎，释放出空间。 |
| **1:40** | **云存储** | 趋势是上云。弹性扩展，按需付费。 | **[动画]** 弹簧。数据量大时，存储空间自动变大；量小时自动缩小。 |
| **2:00** | **金句** | 选对存储，就是给数据找对家。既要住得舒服（性能），又要付得起房租（成本）。 | **[画面]** 艾利克斯看着账单，满意地点头。 |
| **2:15** | **结尾** | 做了这么多，怎么知道自己水平如何？下一集：成熟度评估。 | **[片尾]** 预告：一张体检报告单。 |

---

## 🎨 视觉素材设计

### 1. 存储温度计 (Storage Thermometer)
- **Hot (Red)**: In-Memory / Flash (Top).
- **Warm (Orange)**: SAS / SATA HDD.
- **Cold (Blue)**: Tape / Glacier.
- **Visual**: Data moving down as it gets older.

### 2. 弹性的云 (Elastic Cloud)
- **Scenario**: Black Friday traffic spike.
- **Visual**: The cloud storage container expanding like a balloon to hold more data, then shrinking back.

---

## 🤖 AI Prompt 参考
**场景：冷热数据分层**
> **Prompt:** A sci-fi data vault with different sectors. One sector is glowing red and spinning fast (hot data), another is blue and frozen in ice (cold data). High contrast, futuristic interior. --ar 16:9
