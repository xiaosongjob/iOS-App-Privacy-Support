# 项目 01：偏头痛 / 头痛记录器（Migraine Tracker）深度立项调研报告

> **定位**：纯本地离线、防畏光、零订阅的极简偏头痛记录与医生报告工具  
> **目标市场**：美国及英语 T1 市场（美、英、加、澳）  
> **商业模式**：免费下载体验基础记录 + **$4.99 ~ $6.99 一次性永久买断**（解锁无限历史、医生 PDF 报告导出、iCloud 备份等）

---

## 一、我们的核心卖点可以是什么？（精准打穿竞品痛点）

不和老牌大厂拼“社区、AI 预测、天气订阅”，而是专打**患者发作时最痛苦的体验**：

1. **「真·防畏光护眼模式」（直击最大吐槽点）**
   * 偏头痛发作时患者极度畏光，但很多老牌 App 竟然是刺眼的白底。
   * 我们默认提供 **OLED 纯黑底 + 低亮度暗红/暖灰字**（不刺眼、不发散），同时提供“柔和暖纸色”切换（照顾少数有散光/视觉雪花不适应纯黑底的患者）。
2. **「3 秒极速记录（防脑雾设计）」**
   * 发作时患者头脑发昏（Brain Fog）或合并 ADHD，根本填不动十几个问卷页。
   * **两段式记录**：发作时只需点 1 下「开始痛了」+ 选疼痛等级（1~10），**3 秒锁屏躺下**；等不痛了，再悠闲补充诱因、吃药、部位等细节。
3. **「零鸡汤、零弹窗、零催促」**
   * 绝不发类似 *"你已经偏头痛 14 小时了"* 或 *"You're not alone"* 这种让患者崩溃的被动攻击型推送，也不弹 "Go Premium" 广告墙。
4. **「神经科医生最爱的极简黑白 PDF 报告」**
   * 欧美患者看神经科医生（Neurologist）或申请医保报销特效药时，必须出示过去 3 个月的发作频率与用药记录（排查药物过度使用性头痛 MOH）。
   * 一键本地生成**高对比度黑白打印版 PDF**（月历热力图 + 发作天数/时长统计 + 用药次数与效果汇总），直接打印或发邮件给医生。
5. **「100% 离线本地 + 免登录 + 一次性买断」**
   * 医疗健康数据极度敏感，不建账号、不上第三方服务器、仅靠苹果自带 iCloud 同步；对比竞品 $35~$90/年 的订阅费，**$4.99~$6.99 买断**极具杀伤力。

---

## 二、市面上有哪些竞品？核心功能与特色对比

| 竞品名称 | 市场定位 | 核心功能与特色 | 定价模式 | 核心弱点（我们的机会） |
| :--- | :--- | :--- | :--- | :--- |
| **Migraine Buddy** | 行业老大（临床级） | 16 分区头部痛点图、自动睡眠追踪、全球病友社区、医生报告（MIR）、7 天气压/天气预报 | 免费基础版；MBplus 约 **$89.99/年**（或 $24.99/2月） | **极其臃肿**，发作时问卷太长填不动；历史上长期缺乏完善暗黑模式；推送鸡汤招人烦；订阅太贵。 |
| **MiG (Migraine Tracker)** | 轻量视觉日记 | 界面清爽、视觉痛点图、直观日历视图、内置气压天气、MIDAS 残障评分、PDF 导出 | 核心功能免费 | 功能相对偏基础，在“防畏光极速两段式记录”和自定义用药统计上仍有打磨空间。 |
| **Migraine Insight** | 数据挖掘/找诱因 | 自动对比“发作日 vs 正常日”找隐藏诱因、快速初记后补细节、“相似病友”对比 | 免费基础版；高级版约 **$7.99/月**（年付） | 核心分析功能锁在昂贵订阅墙后面，界面偏传统数据风。 |
| **Bearable** | 全能慢病/情绪记录 | 高度自定义、记录情绪/睡眠/饮食/症状、深度接入 Apple Health、多变量相关性分析 | 免费基础版；高级版约 **$34.99/年** | **不是专做偏头痛的**，缺少专门的“单次发作起止计时”和神经科专用医生 PDF 报告。 |

---

## 三、受众画像、规模与真实使用场景

### 1. 受众规模与背景（权威数据：American Migraine Foundation）
* **庞大基数**：仅美国就有 **3,700 万 ~ 4,000 万** 偏头痛患者（占全美人口 **12% ~ 15%**），**每 4 个美国家庭中就有 1 个家庭有偏头痛患者**；全球排名第三大常见疾病。
* **核心人群画像**：
  * **性别**：女性占比极高（约 18%~19% 的美国女性患病，是男性的 **3 倍**，与激素波动高度相关）。
  * **年龄**：高发于 **18 ~ 44 岁** 职场与育龄主力人群（付费能力强、高度依赖手机）。
  * **重度付费核心**：全美约有 **320 万慢性偏头痛患者**（每月头痛 ≥ 15 天，持续 3 个月以上），他们是最高频、最刚需的记录者。

### 2. 四大高频使用场景
1. **场景 A：深夜/强光下突发剧痛（最痛点）**
   * 患者躲在暗室里，眼睛怕光、恶心、脑雾，只想花 3 秒把“几点开始痛、吃了什么药”记下来，立刻关屏。
2. **场景 B：去医院看神经科医生 / 医保审批前**
   * 美国看专科医生预约极难、看诊时间极短（往往只有 15 分钟），且保险公司审批昂贵的 CGRP 偏头痛特效药前，**强制要求提供过去 3~6 个月的发作天数与用药证明**。一键导出清晰 PDF 是刚需。
3. **场景 C：防止“药物过度使用性头痛（MOH）”**
   * 止痛药（如曲普坦类、布洛芬）一个月吃太多天反而会诱发更严重的反弹头痛，患者需要直观看到“本月已经吃了几天止痛药”的预警。
4. **场景 D：排查个人诱因（复盘）**
   * 发作结束后，对照过去记录排查是否和熬夜、生理期、红酒、咖啡因、压力有关。

---

## 四、网络上的真实吐槽、需求与搜索词矩阵

### 1. Reddit (`r/migraine`) 高频真实吐槽汇总
* **吐槽 1（最讽刺）**：*“一个给畏光偏头痛患者做的 App，界面竟然是刺眼大白底，打开就像被闪光弹炸了一样！”*
* **吐槽 2（最劝退）**：*“我痛得快吐了，App 还弹通知告诉我‘你已经痛了 12 小时’或者‘你已经 5 天没痛啦’，这种被动攻击式鸡汤让我直接卸载。”*
* **吐槽 3（脑雾/ADHD 摩擦）**：*“Migraine Buddy 的问卷太长了，发作时根本没精力点 15 个页面，最后干脆懒得记了。”*
* **吐槽 4（订阅疲劳）**：*“慢性病已经花了很多医药费，为什么连一个记日记的本地 App 都要收我 $90/年？”*
* **核心刚需反馈**：用户反复强调需要 **“能直接打印给神经科医生看的干净黑白 PDF 报告”**。

### 2. 美区 App Store 核心搜索词矩阵（覆盖流量）
做 ASO（标题、副标题、关键词栏）时，可以把以下已验证的词组叠在一起吃流量：
* **主词**：`migraine tracker`（流行度 31，结果数仅 100，竞价仅 5）
* **副词矩阵**：`headache tracker`（流行度 29，结果数仅 98）、`migraine diary`、`headache log`、`symptom tracker`（流行度 32）
* **长尾卖点词**：`offline migraine log`、`doctor report pdf`、`dark mode headache`

---

## 五、MVP 页面结构与商业化买断方案（终版 PRD 规范）

### 1. 整体架构（4 个底部 Tab + 独立全屏核心记录态）
* **全局视觉基调**：默认 **OLED 纯黑防畏光模式**（背景 `#000000`、卡片 `#121215`、低饱和暖红/琥珀主色、柔灰文字），设置页支持切换 **柔和暖纸色（Warm Paper `#F5F0E7`）**。
* **Tab 1：`Home`（极简首页与创建入口）**
  * 顶部左侧：正向鼓励胶囊 **`✨ Great! X days pain-free`**。
  * 顶部右侧：**分享入口**（生成并分享当前「无痛里程碑」本地卡片）。
  * 中央区域：按时段显示的温和问候语 + 极简安抚副文案，无冗余图表干扰。
  * 下方核心按钮：带柔和呼吸光晕的圆形 **「Log Attack」** 按钮；点击后平滑缩放动效直接过渡到全屏记录态。
* **核心记录态（全屏，点击即计时，零前置弹窗）**
  * **顶部**：左上角大号实时计时器（`● Recording · Started HH:mm` + `00:00:01` 持续走字），右上角 **`✕` 取消按钮**。
  * **中央核心交互（可见即可得，2 步完成）**：
    * **内圈 360° 可旋转 3D 头部**（iOS 端使用 SceneKit / RealityKit 仿真 3D 模型）：划分为 **7 个清晰区域**（前额、左太阳穴、右太阳穴、头顶、眼眶/鼻窦、后脑勺、后颈部），支持多选。
    * **外圈时钟式 1–10 Pain Level 刻度环**：1–10 全部等级环绕头部，直接点击即选（不需拖动），且所有文案明确标注 **Pain Level**。
    * **表情与颜色联动**：按临床权威区间（1–3 轻度琥珀 / 4–6 中度暗橙 / 7–10 重度~极度暗红），3D 头部实时呈现对应颜色光晕与表情变化。
  * **底部操作区**：
    * 「补充诱因/用药」入口：明确提示 **`Optional — you can always add or edit this later`**，抽屉内自带 **`＋ 管理自定义标签`** 入口（复用设置页同一编辑界面）。
    * 主保存按钮：未选齐部位和疼痛等级时保留**主题色置灰**并提示 `Select pain zone & pain level first`；选齐后高亮为 **「Save & End Attack」**。
  * **情感化二次确认弹窗**：
    * **保存确认弹窗**：放大版温和安抚弹窗（`🫂 Sending you a gentle hug.` + 安抚文案 + 时长/Pain Level/部位摘要 + `Not Yet` / `Save & Rest`）。
    * **取消确认弹窗**：温和安抚文案 + 极简单词按钮 **`Stay`** / **`Discard`**。
* **Tab 2：`Logs`（历史记录列表）**
  * 按**月份分组**排列（如 `December 2026 · 3 Attacks`），顶部附极简 **MOH 止痛药安全条**（`Med Days: 4/10 Safe`）。
  * 右上角放置 **`📄 PDF · PRO`** 导出按钮 + **`↗` 分享入口**。
  * 支持点击任意记录弹出**高屏占比丰富详情抽屉**（起止时间、持续时长、Pain Level 梯度徽章、疼痛部位、诱因与用药、缓解备注，支持编辑补全）；剧痛记录（Pain ≥ 7）详情页支持轻量分享「熬过剧痛报平安」卡片。
* **Tab 3：`Calendar`（热力图日历与趋势）**
  * 顶部右侧放置 **`📄 PDF · PRO`** 导出按钮 + **`↗` 分享入口**（分享当月「月度复盘卡片」）。
  * 上半屏：月历热力图（顶部标明本月发作次数与天数，同一天多次发作显示角标如 `×2`），月历底部附**疼痛等级梯度统计**（`Mild 1–3` / `Moderate 4–6` / `Severe 7–10`，**与 3D 头部表情及颜色联动标准完全统一**）。
  * 中间模块：**近 6 个月发作趋势曲线图**（月份/次数走势）+ **MOH 止痛药安全预警条**（`0–6 天 Safe` / `7–9 天 Watch` / `≥10 天 MOH Risk`）。
* **医生黑白 PDF 导出与毛玻璃付费门控**：
  * 未开通 Pro 时点击 PDF，仅露出首行频率摘要，**其余临床数据通过毛玻璃模糊锁住**，叠加锁图标与 **48 小时早鸟价 `$3.99` 开通 Pro 按钮**；
  * 开通 Pro 后，解锁完整清晰预览并支持一键 **`Download PDF`** 导出或打印。
* **Tab 4：`Settings`（设置与 Pro 转化中心）**
  * **动态 `PRO` 角标**：未开通 Pro 时，Tab 图标右上角显示小巧 **`PRO`** 徽章，进入页面顶部即露出 Pro 买断转化卡片；**开通 Pro 后角标自动隐藏**。
  * **核心设置项**：
    1. 护眼主题切换（OLED Pure Black / Warm Paper）
    2. 自定义诱因与药物管理（与记录抽屉复用同一编辑页）
    3. 分享卡片画廊（预览并分享无痛里程碑卡 / 月度复盘卡）
    4. iCloud 自动备份开关（Pro）
    5. 恢复购买（Restore Purchases）

### 2. 纯本地梯度分享卡片体系（零服务器，合规口碑传播）
* 使用 iOS 原生 `ImageRenderer` + 系统 `ShareLink` 纯本地生成高质感暗黑微光分享图（卡片底部统一携带**产品名称 `CalmHead · Migraine Log`、Slogan `Track in 3s. 100% Offline & Eye-Safe.`、App Store 短链及二维码**，绝不暴露隐私备注），**不做诱导分享或抽奖**：
  1. **无痛里程碑（首页右上角、记录页右上角 & 设置页）**：按连续无痛天数匹配梯度卡片——`7 Days Pain-Free`（柔绿微光）、`14 Days Pain-Free`（暖金微光）、`30+ Days Pain-Free`（暗金光晕）。
  2. **月度复盘卡（日历页右上角 & 设置页）**：当月极简点阵热力图 + 无痛天占比（如 `Dec 2026 · 84% Pain-Free`）。
  3. **熬过剧痛报平安（剧痛记录详情页）**：Pain ≥ 7 结束后的治愈感卡片（如 `Survived a 4h 20m storm. Resting now.`）。

### 3. 付费卡点与早鸟买断方案（48 小时早鸟 + 次数兜底）
* **定价策略（纯本地双 Non-Consumable 商品 ID，100% 合规）**：
  * **48 小时新用户早鸟买断价**：**`$3.99`**（首次安装后 48 小时内有效，兼顾发作当下与次日复盘转化）。
  * **标准永久买断价**：**`$4.99`**（无订阅、无广告）。
* **免费体验额度（次数兜底）**：免费版可完整体验 **10 次发作记录** + 3D 头部记录 + OLED 纯黑模式 + 基础月历；超过 10 次后提示买断（**红线：已有历史数据永久免费可看，绝不锁死**）。
* **买断 Pro 解锁权益**：
  1. 无限次发作、3D 痛点与用药记录
  2. 一键导出神经科医生专用高对比度黑白 PDF 报告（含 MOH 排查）
  3. 90 天 / 6 个月 / 全年趋势曲线与完整 MOH 止痛药预警
  4. 柔和暖纸色主题 + 自定义无限药物/诱因标签 + iCloud 自动备份

---

## 六、4 个核心页面的 UI 生图提示词（可直接复制到 UI 窗口）

> **使用说明**：把下面每段英文 Prompt 依次发给 UI 生图窗口，生成的图片统一保存到项目的 `design/screens/` 文件夹中，再交给开发窗口按图用 SwiftUI 还原。

### 1. 首页极速记录（`design/screens/01_log_home.png`）
```text
iOS 18 mobile app UI design screenshot, minimalist migraine tracker app, true OLED pure black background (#000000) designed for light-sensitive photophobic users, ultra-calm low-contrast dark aesthetic. Top minimal header with muted gray text "This Month: 3 Attacks · 2 Med Days" and a small subtle gear icon on top right. In the center, a large soft-glowing dark crimson/muted coral circular button (#8B3A3A) with gentle rounded typography "Log Attack" and subtitle "Tap to start in 3 seconds". Below it, a subtle dark gray card (#141416) showing a small pill badge "Free Trial: 7/10 logs left". Bottom minimalist iOS tab bar with 3 icons: Log (active, muted amber), Calendar, Report. Clean SF Pro typography, generous negative space, no bright white elements, Apple Design Award style, flat 2D UI mockup, straight-on view.
```

### 2. 历史月历热力图（`design/screens/02_calendar.png`）
```text
iOS 18 mobile app UI design screenshot, minimalist migraine tracker calendar screen, true OLED pure black background (#000000) for photophobic eye comfort, matching dark aesthetic. Top month selector "< December 2026 >" in soft warm gray. Upper half shows a clean monthly calendar grid inside a dark card (#141416) with soft muted heatmap dots/circles on specific days: pale amber for mild pain, muted orange for moderate, deep muted crimson for severe. Lower half shows 2 clean rounded dark cards (#141416) listing selected day's migraine attack details: "Dec 6 · 4h 20m · Level 7/10" with small muted tags "Left Side", "Light Sensitivity", "Sumatriptan". Bottom minimalist iOS tab bar with 3 icons: Log, Calendar (active, muted amber), Report. Clean SF Pro typography, Apple Design Award style, flat 2D UI mockup, straight-on view.
```

### 3. 统计与医生 PDF 导出（`design/screens/03_report.png`）
```text
iOS 18 mobile app UI design screenshot, minimalist migraine tracker analytics and doctor report screen, true OLED pure black background (#000000) for eye comfort. Top segmented control pill showing "30D | 90D | 6M" in dark charcoal (#1C1C1E). Below it, a clean 2x2 grid of rounded dark cards (#141416) with soft warm gray labels and muted amber/crimson numbers: "Attack Days: 6", "Avg Duration: 5.2h", "Med Days: 4 (Safe)", "Top Trigger: Poor Sleep". Below the grid, a sleek full-width primary button in muted warm coral (#9E4747) with a document icon reading "Export Doctor PDF Report" and subtle caption "Clean black-and-white print layout for neurologists". Bottom minimalist iOS tab bar with 3 icons: Log, Calendar, Report (active, muted amber). Clean SF Pro typography, Apple Design Award style, flat 2D UI mockup, straight-on view.
```

### 4. 一次性买断弹窗（`design/screens/04_paywall.png`）
```text
iOS 18 mobile app UI design screenshot, minimalist one-time purchase paywall screen for a migraine tracker app, true OLED pure black background (#000000) with gentle dark ambient glow, subtle "Skip" button in top right. Clean warm typography headline: "No Subscriptions. Own It Forever." and calm subtitle "100% offline & private. Your health data never leaves your iPhone." Center dark card (#141416) with 4 clean minimalist feature rows with muted amber checkmarks: "Unlimited Attack & Med Logs", "Doctor-Ready Black & White PDF Reports", "90-Day & Yearly Trends + Med Overuse Alert", "Warm Paper Theme & iCloud Backup". Bottom prominent rounded button in muted warm coral (#9E4747) reading "Unlock Forever · $4.99" with tiny muted gray footer links "One-time payment · Restore Purchase". Clean SF Pro typography, Apple Design Award style, flat 2D UI mockup, straight-on view.
```

