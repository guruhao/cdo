# 视频分镜脚本：S03E21 - 数据质量：垃圾进，垃圾出

**原始文件**：S3_Data_Management_Practice.md
**时长估算**：4分钟
**对应章节**：第21集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | IT 界有句老话：**Garbage In, Garbage Out**——垃圾进，垃圾出。 | **[场景]** 生产线。入口倒入一堆垃圾，机器轰鸣，出口出来的还是打包好的垃圾。 |
| **0:15** | **案例引入** | 大通零售曾经搞过一次失败的促销。他们给 10 万会员寄了优惠券，结果 3 万封被退回。 | **[场景]** 邮局退信堆积如山。艾利克斯拿起一封信，上面写着“查无此人”。 |
| **0:30** | **损失** | 邮费、印刷费、潜在销售损失... 这就是**低质量数据**的代价。 | **[特效]** 计算器快速跳动，数字飙升变成红色负数。 |
| **0:45** | **定义** | 什么是高质量数据？简单说：**对的数据，在对的时间，给对的人用**。 | **[动画]** 拼图正确拼合。✅ Right Data + ⏰ Right Time + 👤 Right Person. |
| **1:00** | **六大维度** | 怎么评估质量？看六个维度。 | **[图表]** 六边形能力图。 |
| **1:10** | **维度详解** | 1. **准确性**：地址是不是真的？<br>2. **完整性**：手机号填了吗？<br>3. **一致性**：两个系统里的名字一样吗？ | **[示例]**<br>❌ 地址：火星路1号<br>❌ 手机：(空)<br>❌ 名字：张三 vs ZhangSan |
| **1:30** | **续维度** | 4. **及时性**：库存是实时的吗？<br>5. **有效性**：格式对吗？<br>6. **唯一性**：有重复吗？ | **[示例]**<br>❌ 库存：昨日数据<br>❌ 格式：abc@com (无效邮箱)<br>❌ 重复：张三 (ID:1) / 张三 (ID:2) |
| **1:50** | **六大原则** | 怎么管？原则一：**源头治理**。别等到污染了河流再去治，要在排污口就拦住。 | **[隐喻]** 河流治理。在上游（数据录入端）安装过滤器，下游水变清了。 |
| **2:10** | **PDCA** | 质量管理不是一锤子买卖，是 **PDCA** 循环：计划、执行、检查、行动。 | **[动画]** 滚动的轮子，四个扇区分别写着 P-D-C-A，推动企业向上走。 |
| **2:30** | **根因分析** | 出了问题别只顾着修数据，要找**根因**。是大通的 App 设计缺陷，允许用户跳过填地址？ | **[场景]** 侦探艾利克斯拿着放大镜，顺着脚印找到 App 的注册页面 BUG。 |
| **2:50** | **金句** | 低质量的数据不是资产，是负债。CDO 的首要任务，就是确保数据质量。 | **[画面]** 资产负债表。Bad Data 被移到了“Liability”那一栏。 |
| **3:00** | **结尾** | 知道了原则，具体怎么动手做？下一集：实战篇。 | **[片尾]** 预告：艾利克斯戴上白手套，拿起手术刀（准备清洗数据）。 |

---

## 🎨 视觉素材设计

### 1. 垃圾进垃圾出 (GIGO)
- **Visual**: A futuristic conveyor belt.
- **Input**: Trash bags labeled "Bad Data".
- **Processing**: A glowing machine labeled "Analytics".
- **Output**: Beautifully packaged trash boxes labeled "Bad Decisions".

### 2. 质量六维度 (Six Dimensions)
- **Visual**: A Hexagon Radar Chart.
- **Labels**: Accuracy, Completeness, Consistency, Timeliness, Validity, Uniqueness.
- **Action**: The chart area expands as data quality improves.

---

## 🤖 AI Prompt 参考
**场景：数据污染源头治理**
> **Prompt:** Environmental concept art showing a clean futuristic water filtration system installed at the source of a digital river (stream of binary codes). The river turns from muddy red to crystal clear blue after passing through the filter. --ar 16:9
