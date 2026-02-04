# 视频分镜脚本：S02E17 - 主动型元数据管理

**原始文件**：S2_Data_Govorance_Basic.md
**时长估算**：3分钟
**对应章节**：第17集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 传统的元数据管理是“被动”的。在大通零售，以前只有出事了，大家才想起来去查元数据。 | **[场景]** 艾利克斯的办公室电话响了。电话那头喊：“报表挂了！” 艾利克斯才开始翻箱倒柜查文档。 |
| **0:15** | **被动vs主动** | 这叫“亡羊补牢”。现在有一种新理念叫**主动型元数据**，也就是“未雨绸缪”。 | **[对比]**<br>被动：拿着灭火器救火。<br>主动：烟雾报警器提前响了，洒水系统自动开启。 |
| **0:30** | **案例演示** | 看看大通的新系统是怎么工作的。当“销售表”结构发生变化时... | **[演示]** 数据库管理员在后台修改了一个字段名。 |
| **0:40** | **主动推送** | 系统立刻给下游的报表负责人发了一条 Slack/钉钉消息：“注意！上游表结构已变更，请检查您的报表。” | **[界面]** 手机屏幕弹窗。消息气泡：⚠️ **Metadata Alert**: Table schema changed. |
| **0:55** | **核心能力** | 这就是主动型的核心：**自动采集、智能推荐、异常预警**。 | **[图标]**<br>🤖 机器人 (自动)<br>💡 灯泡 (推荐)<br>🚨 警报 (预警) |
| **1:10** | **智能推荐** | 再比如，当市场部小李在写 SQL 查询“客户表”时，系统自动提示：“90%的同事还会关联‘订单表’，你要不要试试？” | **[界面]** SQL 编辑器界面。Copilot 弹窗提示：Suggest joining with `Orders` table. |
| **1:25** | **为何要做** | 为什么要做主动型？因为数据量太大了，人根本管不过来。必须靠 AI。 | **[场景]** 艾利克斯站在海量的数据流面前，显得很渺小。一个巨大的 AI 机器人走过来帮他挡住洪流。 |
| **1:40** | **实现路径** | 怎么实现？第一，打通所有数据源；第二，引入 AI 引擎。 | **[动画]** 各种管道（ERP/CRM/POS）接入一个发光的大脑（AI Engine）。 |
| **1:55** | **未来趋势** | 元数据不再是静止的文档，而是流动的神经系统。 | **[特效]** 静态的图书馆变成了脉动的神经网络，光信号在节点间飞速传递。 |
| **2:10** | **金句** | 让元数据从“被动响应”走向“主动服务”。让它像一个智能助手，时刻守护你的数据资产。 | **[画面]** 艾利克斯和 AI 助手击掌。 |
| **2:25** | **结尾** | 元数据搞定了，但如果数据本身长得不一样怎么办？下一集：数据标准。 | **[片尾]** 预告：三个长得完全不一样的“苹果”放在桌上。 |

---

## 🎨 视觉素材设计

### 1. 神经系统隐喻 (Nervous System)
- **Passive Metadata**: Encyclopedia on a shelf (Static).
- **Active Metadata**: Human Nervous System (Dynamic, Reactive).
- **Visual**: Data flow triggering synapses (alerts/actions) automatically.

### 2. AI Copilot for Data
- **Scenario**: 编写 SQL 或查找数据。
- **UI**: 类似于 GitHub Copilot 的自动补全和建议。

---

## 🤖 AI Prompt 参考
**场景：元数据神经网**
> **Prompt:** A visualization of a digital neural network. Glowing nodes representing data tables connected by active firing synapses representing metadata events. Blue and purple neon colors, dark background. --ar 16:9
