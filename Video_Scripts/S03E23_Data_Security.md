# 视频分镜脚本：S03E23 - 数据安全：守护数据的生命线

**原始文件**：S3_Data_Management_Practice.md
**时长估算**：4分钟
**对应章节**：第23集

---

## 📅 脚本正文

| 时间 | 模块 | 口播文案 (Audio) | 画面指令 (Visual / B-Roll) |
| :--- | :--- | :--- | :--- |
| **0:00** | **开场** | 数据安全 ≠ 网络安全。网络安全是修围墙，数据安全是守金库。 | **[对比]**<br>网络安全：城墙和护城河。<br>数据安全：城堡内部的保险箱和守卫。 |
| **0:15** | **惊人数据** | 你知道吗？**94%** 的数据泄露是“内鬼”造成的。 | **[图表]** 饼图。巨大的红色区域写着 "Internal Threats"，微小的蓝色区域写着 "Hackers"。 |
| **0:30** | **案例** | 大通零售就差点出大事。一个离职的运营总监，试图把 VIP 客户名单拷贝带走。 | **[场景]** 昏暗的办公室。一个人影把 U 盘插进电脑，进度条在走：Copying Customer_VIP.xlsx... |
| **0:45** | **拦截** | 幸好艾利克斯部署了 **DLP (防泄露系统)**，系统立刻切断传输并报警。 | **[特效]** 屏幕突然变红，弹出 "ACCESS DENIED"。警报声响起。 |
| **1:00** | **核心内容** | 做好数据安全，要抓五件事：分级、权限、加密、脱敏、审计。 | **[动画]** 五个盾牌依次排列。 |
| **1:15** | **分类分级** | 1. **分类分级**：公开、内部、机密、绝密。大通的 VIP 名单属于“绝密”。 | **[图解]** 给文件夹贴标签。<br>📂 公告 (Public)<br>📂 薪资 (Secret)<br>📂 VIP名单 (Top Secret) |
| **1:30** | **权限管控** | 2. **权限**：最小授权原则。店长只能看自己店的数据，不能看全公司的。 | **[场景]** 店长试图点开“全公司报表”，系统提示：无权访问。 |
| **1:45** | **加密脱敏** | 3. **加密** & 4. **脱敏**。存的时候加密，看的时候脱敏（手机号中间打星号）。 | **[演示]**<br>存储态：`x8f9a2...` (乱码)<br>展示态：`139****8888` |
| **2:00** | **审计** | 5. **审计**。谁在什么时候看了什么，都要留痕。 | **[界面]** 滚动显示的 Log 日志：User Alex accessed table A at 10:00 AM. |
| **2:20** | **安全框架** | 管理、技术、运营，三位一体。 | **[三角模型]** Management, Tech, Ops 构成稳固的三角形。 |
| **2:40** | **金句** | 数据安全做好了往往“无功”——因为没出事。但它是 CDO 的红线，不可逾越。 | **[画面]** 艾利克斯站在红线前，身后是安然无恙的数据金库。 |
| **2:50** | **结尾** | 除了防内鬼，还要防法律风险。下一集：隐私保护。 | **[片尾]** 预告：GDPR 的法典重重落在桌上。 |

---

## 🎨 视觉素材设计

### 1. 冰山模型 (Insider Threat)
- **Above Water**: Hackers (Visible but small).
- **Below Water**: Insider Leaks / Mistakes (Huge and hidden).

### 2. 脱敏效果 (Data Masking)
- **Before**: Name: John Doe, ID: 123456789.
- **After**: Name: J*** D**, ID: 12*****89.
- **Visual**: A digital filter passing over the text.

---

## 🤖 AI Prompt 参考
**场景：DLP拦截**
> **Prompt:** Cyber security concept. A glowing red digital barrier blocking a stream of data packets trying to leave a secure server environment. "DATA LEAK BLOCKED" text in futuristic font. Dark background with neon lights. --ar 16:9
