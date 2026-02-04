# 视频分镜脚本：S05E48 - 隐私计算：让数据可用不可见

**原始文件**：S5_Advanced_Technology.md
**时长估算**：4分钟
**对应章节**：第48集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 两个百万富翁想比谁更有钱，但都不想透露自己有多少钱。怎么办？ | **[场景]** 两个富翁面对面坐着，捂着自己的钱包，互相猜疑。 |
| **0:15** | **解法** | 这就是**隐私计算**要解决的问题：**数据可用不可见**。 | **[动画]** 两个富翁把钱包放进一个黑盒子里。黑盒子吐出一张纸条：“左边赢了”。富翁们拿回钱包，谁也没看到对方的钱。 |
| **0:30** | **技术原理** | 三大黑科技：多方安全计算 (MPC)、联邦学习、可信执行环境 (TEE)。 | **[图标]**<br>MPC: 多把钥匙开一把锁。<br>Federated: 模型在跑，数据不动。<br>TEE: 芯片里的保险箱。 |
| **0:50** | **联邦学习** | **联邦学习**最火。数据不出本地，模型上门服务。就像不把病人送到医院，而是医生去家里看病。 | **[场景]** 医生（模型）提着药箱，依次去不同的人家（数据源）看病。看完后医生变聪明了（模型迭代），但没带走病人。 |
| **1:15** | **场景** | 1. **金融风控**。几家银行联合查黑名单，但不泄露客户。 | **[场景]** 银行A、银行B、银行C 连接到一个中心节点。欺诈分子被标红，但客户资料是加密的。 |
| **1:35** | **场景2** | 2. **医疗研究**。多家医院联合训练 AI 读片子。 | **[场景]** 医院 CT 影像在本地训练。AI 模型精度越来越高，能识别罕见病。 |
| **1:55** | **价值** | 打破孤岛，满足合规，释放价值。 | **[特效]** 数据孤岛之间的墙被打通了，但是有一层磨砂玻璃（隐私保护）。 |
| **2:15** | **挑战** | 代价是**慢**。加密计算比明文计算慢几十倍。 | **[对比]** 赛车（明文计算）vs 乌龟（加密计算）。乌龟虽然慢，但背着厚厚的壳（安全）。 |
| **2:30** | **金句** | 隐私计算是数据流通的“安全盾”。它让数据协作不再有后顾之忧。 | **[画面]** 艾利克斯拿着盾牌，在数据战场上冲锋。 |
| **2:45** | **结尾** | 解决了隐私，AI 就能更强大了。下一集：ChatGPT 与大模型。 | **[片尾]** 预告：一个巨大的 AI 大脑在呼吸。 |

---

## 🎨 视觉素材设计

### 1. 百万富翁问题 (Yao's Millionaires' Problem)
- **Visual**: Two cartoon millionaires. A magical black box calculates the winner without revealing the numbers.

### 2. 联邦学习医生 (Federated Doctor)
- **Scenario**: Doctor (Model) travels to House A, learns symptom X, travels to House B, learns symptom Y.
- **Result**: Doctor knows X+Y, but House A doesn't know about House B.

---

## 🤖 AI Prompt 参考
**场景：联邦学习**
> **Prompt:** A network of glowing nodes (local servers). A small robot (the model) travels along the lines between nodes, collecting glowing particles (knowledge) but leaving the core data structures intact. --ar 16:9
