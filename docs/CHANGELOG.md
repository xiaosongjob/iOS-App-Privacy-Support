# LogAche — 需求与版本迭代记录（知识库）

> 本文件用于持续记录 **LogAche（偏头痛记录器）** 的产品决策、功能改动、商业化策略与技术实现状态，便于随时回顾与跨对话衔接。

---

## 一、当前产品基线（LogAche）

- **产品名**：LogAche（Offline Migraine & Headache Diary）
- **核心定位**：100% 本地离线、免注册登录、真·防畏光 OLED 纯黑、零订阅的极简偏头痛记录与神经科医生黑白 PDF 报告工具
- **目标市场**：美国及英语 T1 市场（美 / 英 / 加 / 澳）
- **技术栈**：原生 Swift / SwiftUI、SwiftData、StoreKit 2、CoreHaptics、原生 `ImageRenderer` PDF 导出、Apple iCloud（CloudKit）
- **开发环境**：macOS（Xcode 真机编译调试），Git 已配置一键双推至 Gitee (`asonger/iOS-App`) 与 GitHub (`xiaosongjob/iOS-app`)

---

## 二、商业化与付费墙终版方案（已实装）

- **免费版规则**
  - 免费包含 **3 次完整发作记录**（`AppLimits.freeLogLimit = 3`）
  - **已记录的历史数据永久免费可看、可编辑**（绝不锁死）
  - **iCloud 私有同步永久免费**
- **三档一次性永久买断（零订阅、无广告，StoreKit 2 Non-Consumable）**
  1. **All-in-One Pro 全家桶（主推）**：`$4.99`（`com.xiaosongjob.stillhead.pro.lifetime`）— 解锁无限次记录 + 神经科黑白 PDF 报告 + 完整 6 个月趋势（较分开买省 `$1`）
  2. **Unlimited Logs 无限记录**：`$2.99`（`com.xiaosongjob.stillhead.logs.unlimited`）— 解除 3 次记录上限，含完整历史与趋势（不含医生 PDF）
  3. **Doctor PDF Reports 医生 PDF 报告**：`$2.99`（`com.xiaosongjob.stillhead.pdf.only`）— 解锁 1M / 3M / 6M 黑白医生 PDF 导出（可导出前 3 次已有记录，新增记录仍受 3 次上限控制）
  - 若用户先买其中一个 `$2.99`，付费墙自动标记 `OWNED` 并默认选中剩余待解锁项；两项均已购时自动视为完整 Pro。
- **自愿打赏（Tip Jar，StoreKit 2 Consumable）**
  - 设置页提供 3 档纯自愿苹果内购打赏：Warm Tea `$1.99` / Kind Boost `$4.99` / Big Support `$9.99`，明确标注不解锁任何额外功能，符合 App Store 审核规范。
- **触发时机**
  - `day0`（首次完成第 1 条记录后温和提示一次）、`hardwall`（用完 3 次免费额度后再次点击开始记录）、`manual`（首页/设置页/PDF 锁屏主动入口）。

---

## 三、版本迭代日志

### 2026-12-23（晚）— 新版 App Icon、桌面更名、分享海报与记录态打磨
- **新版 App Icon 全端同步**：去水印并导出 `1024×1024` 无透明通道 PNG 至 `AppIcon.appiconset/AppIcon.png`，同时新增 `AppIconImage.imageset` 供设置页与分享卡片的 `AppIconTile` 统一调用
- **桌面显示名修复**：`project.pbxproj` 中 Debug/Release 的 `INFOPLIST_KEY_CFBundleDisplayName` 由 `StillHead` 更新为 `LogAche`
- **全局品牌名单一事实源**：将全项目文案与导出 PDF 文件名（`LogAche-Clinical-Summary.pdf`）统一收口至 `AppInfo.name`，后续改名只需改一处代码 + `CFBundleDisplayName`
- **分享弹窗修复与氛围升级**（`ShareCards.swift`）：
  - 修复弹出时底层页面被拉宽压扁的布局 Bug（将固定宽度光晕移入 `.background`）
  - 升级顶部暖红 + 底部琥珀氛围光晕与图标同心细环，补齐「Unlimited Logs · Buy Once」卖点并放大三项核心卖点卡片与二维码
- **PDF 报告底部署名与二维码**（`ReportSheet.swift`）：底部替换 `AppInfo.name` 并新增克制的黑白 App Store 链接与 `28×28` 实时生成二维码
- **记录态与结束弹窗打磨**（`RecordingView.swift`、`MatteHeadView.swift`）：
  - 记录中左上角计时器放大至 `30pt`，哑光头部交互视图放大至 `202×242`（1.15×）并微调下移
  - 结束弹窗总时长放大至 `34pt`；疼痛区域与等级移至第一行，改为无图标的左右等宽两栏 + 居中竖线对称卡片，区域数字颜色随疼痛等级同步；移除内部 `ScrollView` 限高实现展开折叠项时整体平滑自适应

### 2026-12-23 — 品牌正式定名 `LogAche` & 矩阵开发 Skill 沉淀
- **App 内品牌统一更名为 `LogAche`**：同步更新 `AppInfo`（名称、短链、支持邮箱、版本号）、付费墙文案、设置页 iCloud/打赏/医疗免责声明、分享卡片与 `StillHead.storekit` 商品展示名
- **首页核心启动按钮**：中心呼吸按钮文案由 `Record Headache` 改为更直观贴合的 **`LogAche`**
- **工作流沉淀**：目录重命名为 `01-LogAche/`，新增仓库级 Skill `.agents/skills/ios-indie-app-workflow/SKILL.md`，并更新 `AGENTS.md`

### 2026-12-22 — 真机可读性、交互修复、付费墙重构与触感打磨
- **防畏光高可读性 OLED 视觉升级**（`Palette.swift`、`Components.swift`、`RecordingView.swift`、`LogDetailView.swift`、`HomeView.swift`、`RootView.swift`、`SettingsView.swift`）：
  - 保留纯黑 `#000000` 防刺眼底色，抬升暗色面板层级：`card` `#1A1A20`、`cardElevated` `#25252E`、`btnSurface` `#30303C`
  - 提升暖白文字对比度：`textPrimary` `#F4EFE8`、`textSecondary` `#BEB8AF`、`textMuted` `#938D85`（满足 WCAG AA），底部 Tab 未选中项改用 `textSecondary`
  - 弱化全局描边（`border` 6%、`btnBorder` 9%），去除部位按钮、1–10 疼痛按钮与标签胶囊上的多余线框，消除视觉打扰
- **底部抽屉与 Tab 栏交互修复**：
  - `AppSettings.openDrawerCount` + `BottomDrawerOverlay` 联动自动隐藏 `RootView` 底部 Tab 栏，彻底解决设置页/日历页弹窗底部被遮挡问题
  - 修复日历「选择月份」弹窗穿模与动画不同步：将 `LazyVGrid` 替换为静态 `4×3` 网格，并为 `BottomDrawerOverlay` 添加 `.compositingGroup()` 保证整体同步滑出
- **启动记录触感反馈打磨**（`Components.swift`、`HomeView.swift`）：
  - 使用 `CoreHaptics` 实现约 `180ms` 的柔和扎实持续震动（主敲击 `0.72` + 柔和持续脉冲 `0.62` / `0.16s`），闭眼操作清晰可感且不惊吓头昏患者
- **高转化付费墙与 StoreKit 2 测试配置**（`PaywallView.swift`、`ReportSheet.swift`、`PurchaseManager.swift`、`StillHead.storekit`）：
  - 重构付费弹窗：顶部竞品年费锚定条（`Other apps $35–$90/yr → Pay once, own forever`）+ 暖金主推全家桶卡 + 双列 `$2.99` 单品卡 + 动态主按钮与底部信任背书
  - PDF 报告锁屏底部同步提供 `PDF Only · $2.99` 与 `All-in-One · $4.99` 双按钮
  - 同步更新 `StillHead.storekit` 本地 6 商品配置，支持 Xcode 直接模拟真实苹果支付弹窗

### 2026-12-22（早期）— StillHead V7.7 原生 SwiftUI 完整实现
- 4-Tab 架构（`Record` / `Logs` / `Calendar` / `Settings`）+ 全屏零滚动单屏记录态 `RecordingView`
- 正反面哑光 3D 头部痛点图（`MatteHeadView`）+ 8 分区 3-3-2 空间按钮 + 疼痛等级动态色同步
- 医生黑白 A4 PDF 报告预览与原生导出（`ReportSheet`，支持 1M / 3M / 6M）
- 历史记录时间轴、日历热力图、3M/6M 趋势曲线、自定义药物/诱因草稿安全管理

---

## 四、上线前待办清单（Pre-Release Checklist）

> 以下为 v1.0 提审 App Store 前的完整待办，后续恢复研发时按顺序逐项打勾即可：

- [ ] **1. 接入真实苹果付费（StoreKit 2）**
  - 开通 Apple Developer（`$99/年`）后，在 App Store Connect 按 `StillHead.storekit` 中的 6 个 Product ID（3 个 Non-Consumable 买断 + 3 个 Consumable 打赏）逐一建档、填写价格与本地化文案并提交审核。
  - 提审前在 Xcode Scheme 取消勾选本地 `StillHead.storekit`，用 Sandbox 账号真机验证购买与 Restore Purchases。
- [ ] **2. 真实打通 iCloud 私有同步（CloudKit）**
  - 在 Xcode `Signing & Capabilities` 开启 `iCloud`（勾选 `CloudKit`）与 `Background Modes`（勾选 `Remote notifications`）。
  - 在 `Migraine_TrackerApp.swift` 的 `ModelConfiguration` 中接入 `cloudKitDatabase: .automatic`，并将 `AppSettings` 关键偏好接入 `NSUbiquitousKeyValueStore`，用两台真机验证跨设备同步。
- [ ] **3. 接入真实 App Store 下载链接与二维码（含分享卡片 + PDF 报告）**
  - 在 App Store Connect 新建 App 记录后，立即复制系统分配的 10 位数字 **Apple ID**（无需等上架，建档即有）。
  - 更新 `AppSettings.swift` 中的 `AppInfo.storeURL`（`https://apps.apple.com/app/id<你的AppleID>`）与 `AppInfo.storeShortLabel`，分享卡片与 PDF 页脚二维码会自动实时更新，v1.0 上架即生效。
- [ ] **4. 确认支持邮箱与隐私政策页（App Store Connect 必填）**
  - 核实 `AppInfo.supportEmail`（当前为占位 `hello@logache.app`）是否真实可用，否则替换为真实联系邮箱。
  - 准备一个公开可访问的英文 **Privacy Policy URL** 与 **Support URL**（可用 GitHub Pages 或 Notion 单页托管，强调 100% 本地离线、零数据收集）。
- [ ] **5. 补充隐私清单文件（`PrivacyInfo.xcprivacy`）**
  - 工程中新增 `PrivacyInfo.xcprivacy`，声明 `NSPrivacyAccessedAPICategoryUserDefaults`（原因码 `CA92.1`），避免提审时收到 Apple 隐私 API 合规警告。
- [ ] **6. Bundle ID、设备支持与上架物料最终检查**
  - 如需将 Bundle ID 从 `com.xiaosongjob.Migraine-Tracker` 改为 `com.xiaosongjob.logache`，务必在 App Store Connect 建档**之前**修改。
  - 建议在 Xcode Target `Supported Destinations` 仅保留 **iPhone**（移除 iPad），减少一半商城截图工作量。
  - 准备 6.9"/6.7" 英文商城宣传图、对照 `01-LogAche/logache_aso.md` 填写标题/副标题/关键词/描述，并在审核备注中说明「100% 本地离线、无需账号登录」。
