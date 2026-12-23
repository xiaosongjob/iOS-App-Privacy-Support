# CalmHead — Native SwiftUI UI Kit & Developer Handoff

## 1. 快速集成步骤 (Xcode 15+ / iOS 16+)
1. 在 Xcode 中新建一个 iOS App 项目（Interface: **SwiftUI**, Language: **Swift**）。
2. 将本压缩包中的 `Theme/`、`Models/`、`Components/`、`Views/` 和 `CalmHeadApp.swift` 拖入 Xcode 工程（勾选 *Copy items if needed*），删除 Xcode 默认生成的 `ContentView.swift`。
3. 直接按 `Cmd + R` 在 iPhone 15/16 Pro 模拟器或真机运行，即可完整复现双主题、240° 弧形滑动选择、4 阶雕塑微表情与全部 4-Tab 页面及弹层。

---

## 2. 本次针对最新原型与讨论点的全部落地升级
| 需求 / 修复项 | SwiftUI 实现位置 | 技术细节 |
| :--- | :--- | :--- |
| **外圈 1–10 放大热区 + 沿弧滑动** | `Components/ArcPainScaleView.swift` | 240° 底部开口弧线；每个节点配置 **52×52pt** 隐形热区，同时覆盖圆点与外侧数字；支持 `DragGesture` 沿弧盲滑 + `UISelectionFeedbackGenerator` 逐级震动。 |
| **2D 头像方案 B（后脑勺背光 Halo）** | `Components/SculpturalHead2DView.swift` | 选中 `Back of Head` 时，光晕渲染在头部剪影**最底层（Layer 1）**，形成向外溢出的轮廓背光，绝不遮挡面部表情。 |
| **3 级痛感三色全局联动** | `Theme/CalmHeadTheme.swift` + `ActiveRecordingView.swift` | 轻度 1–3（琥珀金 `#C99B58` / `#C49343`）、中度 4–6（陶土橘 `#C87143` / `#C46838`）、重度 7–10（砖红 `#B54347` / `#B24448`），同步驱动弧线节点、头像热区、已选部位大胶囊、等级读数与主按钮。 |
| **4 阶面部微表情联动** | `Components/SculpturalHead2DView.swift` | 根据 `ExpressionStage`（0 平静 / 1 轻度 / 2 中度 / 3 重度）动态演变眉心、眼睑与嘴部形态，并预留了 `useImageAssets` 开关。 |
| **部位按钮增高加大** | `Views/ActiveRecordingView.swift` | 7 个部位按钮统一设为 **40pt 高度**、13.5pt 字号、居中流式布局（`CenteredFlowLayout`），发作期盲点不易误触。 |
| **Warm Paper 双主题头像适配** | `Theme/CalmHeadTheme.swift` | OLED 模式使用暗瓷渐变（`#36353D → #0A0A0D`），Warm Paper 模式自动切换为暖白雪花石膏渐变（`#F8F2E7 → #BEB29E`）。 |

---

## 3. 替换为高清 2D 雕塑贴图（可选）
当前 `SculpturalHead2DView` 默认使用原生矢量雕塑渲染（零外部图片依赖，开箱即用）。
如果你希望直接使用更细腻的 3D 渲染质感 2D 表情图，只需：
1. 将 4 张 OLED 透明底 PNG 命名为 `head_oled_stage_0` ~ `head_oled_stage_3`，4 张 Warm Paper 透明底 PNG 命名为 `head_paper_stage_0` ~ `head_paper_stage_3`，拖入 `Assets.xcassets`。
2. 在 `ActiveRecordingView.swift` 中将 `useImageAssets: false` 改为 `useImageAssets: true`，热区弥散光晕与后脑勺背光会自动叠加在图片上。
