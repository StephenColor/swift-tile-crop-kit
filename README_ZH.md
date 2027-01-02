![TileCropKit](assets/gumroad-cover-1280x720.png)

# TileCropKit

**大图分片，裁剪无损 —— 纯 UIKit。**

每张 8,000 px 扫描图一放大就分配 250 MB 位图，App 被系统杀掉；带 EXIF 方向 6 的 JPEG 只要有一层忘了套 `kCGImageSourceCreateThumbnailWithTransform` 就横着显示；在 50% 附近捏合缩放，分片在两档分辨率之间来回闪烁；上一档缩放迟到的解码结果落地，把旧画面闪回来；倾斜照片切到 16:9，裁剪框留下黑色三角；把裁剪框拖到旋转图像的边缘，导出把空画布也带出去；拉直滑杆拖三十下变成三十步撤销；12 MP 照片压到 40 KB 的 JPEG 要同时占三张整图缓冲。

`TileCropKit` 把这些一次做对：EXIF 感知金字塔与缩放滞回、旋转视口 → 分片选择（AABB + SAT 裁剪与预取环）、带字节上限精确 LRU、generation 令牌失效与在途去重的 actor 解码池、闭式无损旋转 / 拉直 / 翻转几何引擎（精确内接矩形与半平面约束求解）、拖动合并的撤销 / 重做、版本化 JSON recipe、分条带 PNG / JPEG / HEIC 导出与字节预算，以及上层可复用、可访问的纯 UIKit 裁剪界面。

纯 Swift · UIKit · iOS 15+ · 仅 Foundation + CoreGraphics + ImageIO + UniformTypeIdentifiers + UIKit · 零第三方依赖 · 零 SwiftUI · 严格并发 + 警告即错误全绿

**[English](README.md) · [中文](README_ZH.md)**

---

## 演示 —— 先跑一遍

购买后的压缩包带 **`Examples/TileCropDemo`**：完整的 UIKit 演示 App，自带 Xcode 工程（`TileCropDemo.xcodeproj`，9 个 Swift 源文件，无 storyboard），纯 UIKit、不联网、不内置图片、不申请相册权限——测试图在启动时程序化绘制：

- **分片浏览器** —— 程序化生成的 2400×1800 大图交给 `TileDecodePool`；双指缩放（0.05×–4×）、拖拽、双击复位。每次手势都重新计算带 20% 滞回的 LOD、可见分片集合（AABB + SAT 裁剪）与预取环，并递增 generation 令牌丢弃过期解码；状态栏实时显示层级、可见 / 预取 / 被裁掉的分片数与池命中率；
- **无损裁剪** —— `TileCropView` + `TileCropToolbarView`：旋转 90°、翻转、循环切换比例、拉直滑杆（−45°…+45°）、8 个拖动控制点与最小尺寸限制、拖动合并的撤销 / 重做、VoiceOver 标签与 7 个自定义动作；最粗一层金字塔分片作为实时预览；
- **内存看板** —— 以 8 MB 字节上限的解码池扫描 2048×1536 图片的多个视口，显示真实统计：缓存字节 / 预算、命中率、在途去重、过期请求、LRU 淘汰、generation 令牌与内存警告响应；
- **撤销与导出对比** —— 同一 coalesce key 下连续 5 次拉直只占 1 步撤销；导出 PNG 或带 40 KB 字节预算的 JPEG，并在解码结果旁显示像素尺寸、字节数、分条带数、缩放比例与耗时。

用 Xcode 打开 `Examples/TileCropDemo/TileCropDemo.xcodeproj`，选一台 iPhone 模拟器，点 Run。

> **诚实说明。** 演示工程随源码提供，**没有**在 CI 中编译——下面的 188 个测试与基准针对 Swift 包，在 iOS 模拟器上执行。`assets/04-ui-mockup.png` 是明确标注、用 Pillow 绘制的组件规范**示意图**，不是模拟器截图。

## 为什么它不是一个 `UIImageView` + `UIGraphicsImageRenderer`

| 裸 `UIImageView` 做法 | TileCropKit |
|---|---|
| `UIImage` 一次性解码整张 8,000 px 大图 | `ImagePyramid`：原始像素逐级减半到单块分片；`TileDecodePool` 每层只解码一张层平面（`CGImageSourceCreateThumbnailAtIndex`，关闭 EXIF 变换），再把每块分片拷入紧凑 sRGB 位图，缓存分片不牵连整张平面 |
| 每个缩放档位都会闪一下错误分辨率 | `ImagePyramid.level(forZoomScale:currentLevel:hysteresis:)`：2× 降采样 + 20% 滞回带——低于 `2^-L·(1−h)` 才降级，高于 `2^-(L−1)·(1+h)` 才升级 |
| 默认视口是轴对齐的 | `TileViewportCalculator`：视口四角 → 正向空间 → EXIF 映射 → 原始像素四边形；按 LOD 取 AABB 候选；逐块用分离轴定理（SAT）与旋转视口求交，裁掉角块；`maxVisibleTiles` 上限按中心距离保留最近分片 |
| 预取靠猜 | 可见包围盒向外扩 `prefetchRing`，去掉可见块，按切比雪夫环层再按行列排序 |
| 迟到的解码把旧缩放档闪回来（ABA） | `TileDecodePool` actor：单调 `generation`；`invalidateGeneration()` 立刻用 `nil` 唤醒等待者并清空在途表，迟到的 leader 丢弃结果；同键并发请求共享一次解码（`inFlight` continuation） |
| 缓存按条数算而不是按内存算 | `TileLRUCache`：精确字节预算（每块 `bytesPerRow × height`）、O(1) 链表 LRU 淘汰、超大分片拒绝；`handleMemoryWarning()` 淘汰到 50% 并递增 generation |
| EXIF 方向各层各写一遍 | `EXIFOrientation` 以连续左上角坐标精确建模 8 个值并提供仿射形式；分片保持原始方向，视口与导出各自只应用一次 |
| 拉直后露黑角 | `CropGeometry`：闭式最大内接矩形 `h = min(W/(r·|cosθ|+|sinθ|), H/(r·|sinθ|+|cosθ|))`；任意裁剪框用旋转图像四边形的内半平面约束，已合法时逐位原样返回 |
| 拖动拉直滑杆污染撤销栈 | `CropHistory`：同 coalesce key 且 0.35 s 内的连续修改合并为一步撤销；换 key、nil、超时、撤销都会断开分组 |
| 导出同时持有原图 + 旋转副本 + 裁剪 | `TileCropExporter`：原图只解码一次，输出按水平条带经 `CropRenderPlan.stripTransform` 逐条光栅化，不分配整张旋转中间图；方向归一为 1；PNG / JPEG / HEIC 带回退链与字节预算重试 |
| 无障碍是事后补的 | `TileCropOverlayView` + `TileCropView`：VoiceOver 标签 `裁剪框 84% × 56%，比例 4:3，旋转 90°` 与 7 个自定义动作（旋转、水平 / 垂直翻转、重置、切换比例、撤销、重做）；Dynamic Type；浅色 / 深色动态色；Reduce Motion 下过渡时长为 0 |

## 里面有什么

## 里面有什么

**核心（纯值类型，`Sendable`，不耦合 UIKit）加一个解码 actor。**

- **`GeometryTypes`** —— `PixelSize`、`PixelPoint`、`PixelRect`、`Point2D`、`Rect2D`、`UnitRect`（自动夹紧的归一化矩形）、`AffineTransform2D`（显式行向量仿射，含 `concatenating` / `inverted`）以及 `CropMath`（在 90° 倍数处把三角值吸附为精确的 0 / ±1）。
- **`EXIFOrientation`** —— 8 个 EXIF 值：`orientedSize(for:)`、`orientedPoint(fromRaw:)`、`rawPoint(fromOriented:)`、矩形映射与仿射形式；未知值回退 `.up`。
- **`ImageMetadata`** —— 从 ImageIO 读取原始尺寸、方向、alpha、位深、DPI、色彩模型。
- **`ImagePyramid` / `ImageLevel` / `TileKey`** —— 金字塔层级（2× 向下取整减半直到单块）、分片网格（`tilePixelRect`、原始坐标 `rawRect`）、`tileKeys(intersecting:level:)`、`idealLevel(forZoomScale:)` 与带滞回的 `level(forZoomScale:currentLevel:hysteresis:)`。
- **`TileViewportCalculator` / `TileViewportState` / `TileSelection`** —— 视口四边形经 EXIF 进入原始空间、AABB 候选、SAT 裁剪、按距离的分片上限、按切比雪夫层的预取环；`convexPolygonIntersectsAxisAlignedRect` 公开可复用。
- **`TileLRUCache` / `DecodedTile`** —— 字节上限 O(1) LRU，带命中 / 未命中 / 淘汰 / 超大统计与 `evict(toByteBudget:)` / `evict(toFraction:)`。
- **`TileImageDecoder` / `TileDecodePool`** —— 线程安全的层平面解码器（缩略图降采样 + `CGImage.cropping(to:)` + 紧凑分片拷贝）与解码 actor：在途去重、generation 失效、内存警告处理与 `TilePoolStatistics`。
- **`CropTransform` / `CropAspectRatio` / `CropState`** —— 90° 步进、±45° 拉直、水平 / 垂直翻转、自由 / 1:1 / 4:3 / 3:2 / 16:9 / 自定义比例。
- **`CropGeometry`** —— 画布尺寸、画布 ↔ 正向变换、图像四边形、闭式内接矩形、半平面 `constrain(_:aspect:transform:)`、`isInsideImage`、原始像素与归一化矩形映射、点坐标往返。
- **`CropHandleInteraction` / `CropHandle`** —— 8 个控制点 + 移动的纯拖动数学：最小尺寸、比例锁定下的边 / 角拖动、边界夹紧、控制点命中测试。
- **`CropHistory`** —— 有界撤销 / 重做与拖动合并（`coalesceKey`、`coalesceWindow`、`endCoalescing()`）。
- **`CropRecipe` / `ExportImageFormat` / `CropRecipeError`** —— 版本化确定性 JSON（sortedKeys + prettyPrinted），解码后严格校验。
- **`CropRenderPlan` / `TileCropExporter` / `ExportOptions` / `ExportResult`** —— 原始 → 正向 → 画布 → 输出仿射计划、分条带变换、条带渲染器、PNG / JPEG / HEIC 编码与回退链、输出尺寸上限、字节预算重试循环与进度回调。

**UIKit 层（全部 `@MainActor`，纯代码，零 SwiftUI）。**

- **`TileCropTheme` / `TileCropPalette` / `TileCropColor` / `TileCropMotionPolicy`** —— 语义化浅色 / 深色配色与 Reduce Motion 策略。
- **`TileCropStrings` / `TileCropAccessibilityAction`** —— 英文 + 简体中文字符串与 7 个 VoiceOver 自定义动作。
- **`TileCropOverlayView`** —— 遮罩、裁剪边框、九宫格三分线、角标、边条、活动控制点圆环、8 控制点 + 移动拖动、框外命中测试穿透、VoiceOver 标签与自定义动作。
- **`TileCanvasView`** —— 每个可见分片一个复用 `CALayer`（`contents = CGImage`）、视口定位（`viewportState`）、默认铺满视口、带翻转 / 旋转的预览图层、异步 `loadVisibleTiles(from:generation:)`。
- **`TileCropToolbarView`** —— 旋转 / 翻转 / 比例 / 撤销 / 重做 / 重置：44 pt 目标、标识符、Dynamic Type、本地化标题与标签。
- **`TileCropView`** —— `UIScrollView` 捏合 / 拖拽 / 双击缩放、画布自适应、遮罩同步、旋转 / 翻转 / 拉直 / 比例 / 重置、合并撤销 / 重做、代理回调、无障碍动作与 `makeRecipe`。

## 在真实 Apple 工具链上验证，而非口头声称

在 Codemagic `mac_mini_m2`（Apple M2）＋最新 Xcode 27.x ＋ iOS 模拟器上，以 `SWIFT_STRICT_CONCURRENCY=complete` 和 `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` 编译并测试：

- **Executed 188 tests, 0 failures** —— 0 个 Swift 警告，0 个错误（188 通过，0 跳过）。
- 构建 `6b34547448161ba205610ad6`（commit `69d0798`），运行于 2026-12-30，测试套件 97.8 s (188 passed)。
- 同一次运行中测得的 `XCTMetric` 基准（每项 5 轮，原始值见 `assets/03-benchmarks.png`）：

| 基准 | 负载 | 均值（RSD） | 5 轮原始值 | 峰值内存 |
|---|---|---|---|---|
| Visible tiles + LOD · 10,000 frames | 12,000×9,000 pyramid (tile 512) · 10,000 rotated viewports · zoom 0.125–16× · AABB+SAT | **984.0 ms** (43.0%) | 1.707 / 1.164 / 0.872 / 0.677 / 0.499 s | 30.1 MB |
| Crop geometry · 100,000 round trips | 4,000×3,000 oriented · inscribed rect + constrain + coordinate round trip · 100,000× | **4.85 s** (29.4%) | 7.073 / 3.463 / 5.422 / 5.134 / 3.144 s | 30.0 MB |
| Tile decode + LRU · 4096×4096 | 4096×4096 PNG · 10 tiles × 2 fresh decoders/iter · byte-bounded LRU (3.5 tiles) | **1.23 s** (50.1%) | 2.143 / 1.221 / 1.608 / 0.764 / 0.398 s | 290.3 MB |
| Recipe JSON + sub-region export | 1,000 CropRecipe JSON round trips + 16 JPEG exports ≤128 px · 1024×768 source | **466.0 ms** (55.2%) | 0.975 / 0.323 / 0.298 / 0.408 / 0.324 s | 36.3 MB |

Debug（`-Onone`）模拟器构建，数字偏保守。峰值内存列是 XCTest 运行进程的基线占用；4096×4096 基准每轮都会重新解码一张合成原图平面，确实触发按字节的 LRU 淘汰。轮间波动主要来自模拟器预热，所以原始 5 轮数据与均值并列展示。

![实测，不是估算](assets/03-benchmarks.png)

## 诚实边界

- **演示工程不在 CI 中编译。** `Examples/TileCropDemo` 自带生成的 `.xcodeproj` 供你在本地运行；Codemagic 只编译并执行了 Swift 包、其测试与基准套件。
- **分片解码使用层平面，而非逐块区域流式解码。** ImageIO 没有公开的子区域解码 API；`TileImageDecoder` 每层用 `CGImageSourceCreateThumbnailAtIndex` 解码一张平面（最多缓存两张），再用 `CGImage.cropping(to:)` 裁出分片并拷入紧凑 sRGB 位图，因此缓存分片不会拽住整张平面。但深度放大 8,000 px 大图时仍会一次性解码该层平面。
- **分片保持原始存储方向。** `TileViewportCalculator` 在选分片时把视口经 EXIF 方向映射；`TileCanvasView` 在正向坐标系放置分片图层，但分片图层定位忽略 `rotationDegrees`（分片浏览请用 0）。预览图层的旋转 / 翻转是支持的。
- **`TileCropView` 缩放的是整个画布**（`UIScrollView` 1×–6×）用于检查细节；它本身不接入 `TileDecodePool`。分片浏览请使用 `TileCanvasView.viewportState` + `loadVisibleTiles`（演示第一屏就是这么接的）。
- **导出只解码一次原图、只分配一次输出位图。** 条带避免整张旋转中间图，但编码期间解码后的原图与输出位图会同时存在。除方向外不复制其它 EXIF 元数据；输出方向恒为 1。
- **HEIC 编码取决于系统编码器。** 导出按 HEIC → JPEG → PNG（以及 JPEG → PNG、PNG → JPEG）回退，并在 `ExportResult.actualFormat` 报告实际格式。
- **字节预算最多重试 8 次。** 质量按 1.0 → 0.72 → 0.518 → 0.373 → 0.3 递减，再做最多 4 次尺寸缩小（0.35–0.9 系数）。极端预算下可能返回最接近的一次并标记 `appliedByteBudget == true`。
- **基准是 CI 机器上的 Debug 模拟器数字**，不是真机数字。
- **`TileCropKit` 1.0.0** 是 Swift/UIKit 系列第 9 款；本文档对应当前已验证构建（`6b34547448161ba205610ad6`，commit `69d0798`）。

## 已验证测试与已修 Bug 日志

- **测试套件 —— 188 项测试：通过 188、跳过 0、失败 0。** Codemagic `mac_mini_m2`、Xcode 27.x、iOS 模拟器、build `6b34547448161ba205610ad6`（commit `69d0798`）、严格并发 + 警告即错误 —— 0 条 Swift 警告。
- **测试全绿之后才抓出并修掉的真 Bug：2 个** —— 图像几何 · 内存。
- **Bug 日志摘录（据审计记录译出）：**

> CropGeometry.quadHalfPlanes 的法线指向了内侧（541 次断言失败）；CGImage.cropping(to:) 通过 data provider 让整个层级平面一直存活，LRU 记账的字节数因此漏算了整张图。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Swift/UIKit 套件合计 2,133 项测试、45 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本套件自身的技术边界已在上文「诚实边界」一节列出**（演示工程不在 CI 编译；按层平面解码而非子区域流式解码；分片保持原始朝向；`TileCropView` 缩放整张画布；导出只解码一次源图、只分配一次输出位图（编码期间源图与输出并存）；HEIC 依赖系统编码器；字节预算最多重试 8 次；Debug 模拟器基准）。
- **本仓库是展示页，不是商品本身。** 这里只有 README、授权、架构图与截图；完整 Swift 包源码、188 项 XCTest 套件与 `Examples/TileCropDemo` 都在付费压缩包里。本仓没有任何 `.swift` 文件。
- **技术栈：** 纯 Swift / UIKit，iOS 15+，Swift 5.9+；仅 Foundation + CoreGraphics + ImageIO + UniformTypeIdentifiers + UIKit —— 零 SwiftUI、零第三方依赖。
- **范围仅限分片浏览与无损裁剪** —— 不含滤镜、调整图层、云端上传或素材库。
- **只有模拟器数字：** 所有测试与 `XCTMetric` 数据都产自 iOS 模拟器（CI 机器的 Debug `-Onone` 构建），不是真机数据。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整 Swift 包源码、188 项 XCTest 套件、`Examples/TileCropDemo`（9 个 Swift 源文件，自带 Xcode 工程）、中英文 README、`CHANGELOG.md` 与商业授权。本仓库展示的是架构、截图与基准表 —— 没有源码。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自营 App 或为客户构建的 App，可修改并以编译后的闭源 App 发布；不得转售或再分发源码。完整条款见 `LICENSE.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Swift/UIKit 10-in-1 全家桶](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit-bundle)：十款一起 **$19.90**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试：2,130 通过、3 跳过、0 失败、0 警告 · 30 天退款）。

## 获取

完整源码、测试套件、演示 App 与中英文文档都在 Gumroad —— 一次买断、商业授权、30 天退款：

**[TileCropKit for iOS — Image Tile Pyramid + Lossless Rotate/Straighten Crop Engine + Byte-Bounded Decode Pool](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit)** —— **$2.90**

## 系列

十款 UIKit 套件，同一套规矩——纯 Swift、零 SwiftUI、零第三方依赖，每个数字都由 `XCTMetric` 在真实 Apple 工具链上实测；Gumroad 每款 `$2.90`，前 3 款同时在 Codester 以 `$15` 出售：

| 套件 | 是什么 | 购买 |
|---|---|---|
| AsyncFeedKit | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，专为不能卡顿的信息流设计。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/78752/) |
| TokenFlightKit | 一个 actor 独占令牌、刷新飞行与钥匙串，一百个并发 `401` 也只触发一次刷新。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/78753/) |
| StreamTextKit | 面向逐 token AI 文本的增量 TextKit 2 排版：只重解析一个块、只写一次文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/79097/) |
| SyncQueueKit | 离线优先的 iOS REST 写队列：WAL 持久化、幂等重放、合并、退避与 409 冲突。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| VoiceSessionKit | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| ResumableUploadKit | 扛得住断网与 App 被杀的后台上传：带过期结果拒绝的 actor 协调器、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽崩溃安全清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| SheetPhysicsKit | 物理阻尼多档底部弹窗：闭式弹簧、精确可逆橡皮筋、UIScrollView 风格投影与 `snapBias`、generation 令牌状态机、嵌套滚动仲裁、键盘与固有停靠点、Reduce Motion / VoiceOver 与纯 UIKit 展示层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| AgendaGridKit | 扛得住夏令时、重叠排期与真实拖拽的日历时间轴：显式 Calendar 时间轴（23h/25h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交与撤销/重做、可复用可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| **TileCropKit** *（本套）* | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| BiometricLockKit | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。

## 授权

商业授权，一次买断。见 [`LICENSE.md`](LICENSE.md)。
非开源；不允许再分发源码。
