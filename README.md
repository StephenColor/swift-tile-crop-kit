![TileCropKit](assets/gumroad-cover-1280x720.png)

# TileCropKit

**Big images, tiled. Cuts, lossless. — in pure UIKit.**

Every photo editor starts the same way: `UIImage(named:)` on the main thread, a `UIGraphicsImageRenderer` that rotates the whole 12 MP bitmap, and a crop box that lets you drag the frame across the empty corners that a straighten left behind. Then reality arrives. Zooming into a 8,000 px scan allocates a 250 MB bitmap and the app is killed. A JPEG with EXIF orientation 6 renders sideways unless every layer remembers to apply `kCGImageSourceCreateThumbnailWithTransform`. Pinch-zooming around 50 % makes tiles flicker between two resolution levels. A late decode from the previous zoom level lands after the new one and flashes the old image back. Toggling 16:9 on a tilted photo leaves black triangles in the crop. A crop dragged to the edge of a rotated image exports the empty canvas. Thirty slider ticks during a straighten turn into thirty undo steps. Exporting a 12 MP photo to a 40 KB JPEG takes three full-size buffers to do it.

`TileCropKit` is the layer that gets those right, once: an EXIF-aware image pyramid with LOD hysteresis, a rotated-viewport → tile selection calculator with AABB + SAT pruning and prefetch rings, a byte-bounded actor decode pool with exact LRU eviction, generation-token invalidation and in-flight deduplication, a closed-form lossless crop / straighten / flip geometry engine with exact inscribed rectangles and half-plane constraint solving, a coalescing undo/redo history, a versioned JSON recipe, a strip-sampled exporter with PNG / JPEG / HEIC fallback and byte budgets, and a reusable, accessible pure-UIKit crop surface on top.

Pure Swift · UIKit · iOS 15+ · Foundation + CoreGraphics + ImageIO + UniformTypeIdentifiers + UIKit only · no third-party dependencies · no SwiftUI · Swift strict-concurrency clean, warnings as errors

**[English](README.md) · [中文](README_ZH.md)**

---

## Demo — see it run first

The download ships **`Examples/TileCropDemo`**, a complete UIKit demo app with its own Xcode
project (`TileCropDemo.xcodeproj`, 9 Swift sources, no storyboard), pure UIKit and no network,
no image assets and no photo-library permission — the test images are drawn procedurally at
launch:

- **Tile browser** — a synthetic 2400×1800 image opened through `TileDecodePool`; pinch to zoom
  (0.05×–4×), pan, double-tap to fit. Every gesture recomputes LOD with 20 % hysteresis, the
  visible tile set (AABB + SAT pruning), the prefetch ring and bumps the generation token so
  stale decodes are dropped; the status line shows the live level, visible / prefetch / pruned
  counts and pool hit rate;
- **Lossless crop** — `TileCropView` + `TileCropToolbarView`: rotate 90°, flip, aspect cycle,
  fine straighten slider (−45°…+45°), eight drag handles with minimum size, coalesced undo /
  redo, VoiceOver label and seven custom actions; the coarsest pyramid tile is the live preview;
- **Memory dashboard** — scans several viewports of a 2048×1536 image through a pool capped at
  8 MB and shows real statistics: cache bytes vs budget, hit rate, in-flight deduplication,
  stale requests, LRU evictions, generation token and memory-warning responses;
- **Undo & export** — five straighten steps reported under one coalesce key become one undo
  step; export PNG or JPEG with a 40 KB byte budget, showing pixel size, bytes, strip count,
  scale and elapsed milliseconds next to the decoded result.

Open `Examples/TileCropDemo/TileCropDemo.xcodeproj` in Xcode, pick an iPhone simulator, press Run.

> **Honest note.** The demo project ships as source; it is **not** compiled by the CI run — the
> tests and benchmarks cover the Swift package, executed on the iOS Simulator.
> `assets/04-ui-mockup.png` is a labelled component-spec **illustration** drawn with Pillow,
> not a simulator screenshot.

## Why it is not `UIImageView` + `UIGraphicsImageRenderer`

| Naive viewer | TileCropKit |
|---|---|
| `UIImage` decodes the whole 8,000 px image at once | `ImagePyramid`: raw pixel levels halve by 2 until one tile remains; `TileDecodePool` decodes one level plane per level (`CGImageSourceCreateThumbnailAtIndex`, EXIF transform off) and copies each tile into a compact sRGB bitmap, so cached tiles are self-contained |
| Every zoom level briefly shows the wrong resolution | `ImagePyramid.level(forZoomScale:currentLevel:hysteresis:)`: 2× LOD with a 20 % hysteresis band — promote below `2^-L·(1−h)`, demote above `2^-(L−1)·(1+h)` |
| The view rectangle is assumed axis-aligned | `TileViewportCalculator`: view corners → oriented space → EXIF map → raw quad; AABB candidates at the LOD level; each candidate tile tested against the rotated quad with the separating-axis theorem, corner tiles pruned; `maxVisibleTiles` cap keeps tiles nearest the centre |
| Prefetch is guesswork | Visible bounding box expanded by `prefetchRing`, excluding visible, ordered by Chebyshev ring layer then row/col |
| Late tile decodes flash old zoom levels back (ABA) | `TileDecodePool` actor: monotonic `generation`; `invalidateGeneration()` resumes waiters with `nil` and clears in-flight state; a late leader drops its result. Concurrent requests for one key share a single decode (`inFlight` continuations) |
| A tile cache counts entries, not memory | `TileLRUCache`: exact byte budget (`bytesPerRow × height` per tile), O(1) linked-list LRU eviction, oversize rejection; `handleMemoryWarning()` evicts to 50 % and bumps the generation |
| EXIF orientation is applied inconsistently | `EXIFOrientation` models all 8 values as exact continuous top-left maps with affine companions; tiles stay raw, viewport + export apply the orientation once |
| Straighten leaves black corners | `CropGeometry`: closed-form largest centered rectangle `h = min(W/(r·|cosθ|+|sinθ|), H/(r·|sinθ|+|cosθ|))`; arbitrary frames constrained by the rotated quad's inward half-planes, exact no-op when valid |
| Dragging a straighten slider pollutes undo | `CropHistory`: consecutive edits with the same coalesce key inside 0.35 s merge into one undo step; new key / nil / gap / undo breaks the group |
| Export allocates source + rotated source + crop | `TileCropExporter`: source decoded once, output rasterised strip by strip through `CropRenderPlan.stripTransform` — no rotated full-size intermediate; orientation normalised to 1; PNG / JPEG / HEIC with fallback chain and byte-budget retries |
| Accessibility is an afterthought | `TileCropOverlayView` + `TileCropView`: VoiceOver label `Crop frame 84% × 56%, aspect 4:3, rotation 90°` and seven custom actions (rotate, flip horizontal / vertical, reset, switch aspect ratio, undo, redo); Dynamic Type; light/dark dynamic colours; Reduce Motion makes transitions instant |

## What is inside

## What is inside

**Core (pure value types, `Sendable`, no UIKit coupling) plus one decode actor.**

- **`GeometryTypes`** — `PixelSize`, `PixelPoint`, `PixelRect`, `Point2D`, `Rect2D`, `UnitRect`
  (clamped normalized rectangle), `AffineTransform2D` (explicit row-vector affine with
  `concatenating` / `inverted`), and `CropMath` (trig snapped to exact 0 / ±1 at multiples of 90°).
- **`EXIFOrientation`** — all 8 EXIF values with `orientedSize(for:)`, `orientedPoint(fromRaw:)`,
  `rawPoint(fromOriented:)`, rect mapping and affine forms; unknown values fall back to `.up`.
- **`ImageMetadata`** — raw size, orientation, alpha, depth, DPI, colour model read from ImageIO.
- **`ImagePyramid` / `ImageLevel` / `TileKey`** — mip levels (2× floor halving until one tile),
  tile grid rects (`tilePixelRect`, raw-space `rawRect`), `tileKeys(intersecting:level:)`,
  `idealLevel(forZoomScale:)` and hysteresis-aware `level(forZoomScale:currentLevel:hysteresis:)`.
- **`TileViewportCalculator` / `TileViewportState` / `TileSelection`** — viewport quad through
  EXIF into raw space, AABB candidates, SAT pruning, tile cap by distance, prefetch ring by
  Chebyshev layer; `convexPolygonIntersectsAxisAlignedRect` is public for reuse.
- **`TileLRUCache` / `DecodedTile`** — byte-budgeted O(1) LRU with hit / miss / eviction /
  oversize statistics and `evict(toByteBudget:)` / `evict(toFraction:)`.
- **`TileImageDecoder` / `TileDecodePool`** — thread-safe level-plane decoder (thumbnail
  downsample + `CGImage.cropping(to:)` + compact tile copy) and the decode actor with in-flight
  deduplication, generation invalidation, memory-warning handling and `TilePoolStatistics`.
- **`CropTransform` / `CropAspectRatio` / `CropState`** — quarter turns, ±45° straighten,
  horizontal / vertical flips, free / 1:1 / 4:3 / 3:2 / 16:9 / custom aspect.
- **`CropGeometry`** — canvas size, canvas ↔ oriented transforms, image quad, closed-form
  inscribed rectangle, half-plane `constrain(_:aspect:transform:)`, `isInsideImage`, source pixel
  and normalized rect mapping, point round trips.
- **`CropHandleInteraction` / `CropHandle`** — pure drag math for eight handles + move, minimum
  size, aspect-locked edges and corners, bounds clamping, handle hit testing.
- **`CropHistory`** — bounded undo / redo with drag coalescing (`coalesceKey`, `coalesceWindow`,
  `endCoalescing()`).
- **`CropRecipe` / `ExportImageFormat` / `CropRecipeError`** — versioned deterministic JSON
  (sortedKeys + prettyPrinted) with strict validation of decoded payloads.
- **`CropRenderPlan` / `TileCropExporter` / `ExportOptions` / `ExportResult`** — raw → oriented
  → canvas → output affine plan, per-strip transforms, strip renderer, PNG / JPEG / HEIC encoder
  with fallback chain, output-size cap, byte-budget retry loop and progress callbacks.

**UIKit layer (all `@MainActor`, programmatic, no SwiftUI).**

- **`TileCropTheme` / `TileCropPalette` / `TileCropColor` / `TileCropMotionPolicy`** — semantic
  light / dark palettes and Reduce Motion policy.
- **`TileCropStrings` / `TileCropAccessibilityAction`** — English + Simplified Chinese strings
  and the seven VoiceOver custom actions.
- **`TileCropOverlayView`** — dim mask, crop border, rule-of-thirds grid, corner brackets, edge
  bars, active-handle ring, eight-handle + move drag handling, hit-test pass-through outside the
  frame, VoiceOver label + custom actions.
- **`TileCanvasView`** — one recycled `CALayer` per visible tile (`contents = CGImage`), viewport
  placement (`viewportState`), stretch-to-view placement by default, preview image layer with
  flip / rotation, async `loadVisibleTiles(from:generation:)`.
- **`TileCropToolbarView`** — Rotate / Flip / Aspect / Undo / Redo / Reset with 44 pt targets,
  identifiers, Dynamic Type and localised titles / labels.
- **`TileCropView`** — `UIScrollView` pinch / pan / double-tap zoom, canvas fitting, overlay
  sync, rotate / flip / straighten / aspect / reset, coalescing undo / redo, delegate callbacks,
  accessibility actions and `makeRecipe`.

## Verified on real Apple tooling, not claimed

Compiled and tested on Codemagic `mac_mini_m2` (Apple M2) with the latest Xcode 27.x on the iOS
Simulator, under `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`:

- **Executed 188 tests, 0 failures** — 0 Swift warnings, 0 errors (188 passed, 0 skipped).
- Build `6b34547448161ba205610ad6` (commit `69d0798`), run 2026-12-30, test suite 97.8 s (188 passed).
- `XCTMetric` benchmarks measured in that same run (5 iterations each, raw values in
  `assets/03-benchmarks.png`):

| Benchmark | Workload | Mean (RSD) | 5 raw iterations | Peak memory |
|---|---|---|---|---|
| Visible tiles + LOD · 10,000 frames | 12,000×9,000 pyramid (tile 512) · 10,000 rotated viewports · zoom 0.125–16× · AABB+SAT | **984.0 ms** (43.0%) | 1.707 / 1.164 / 0.872 / 0.677 / 0.499 s | 30.1 MB |
| Crop geometry · 100,000 round trips | 4,000×3,000 oriented · inscribed rect + constrain + coordinate round trip · 100,000× | **4.85 s** (29.4%) | 7.073 / 3.463 / 5.422 / 5.134 / 3.144 s | 30.0 MB |
| Tile decode + LRU · 4096×4096 | 4096×4096 PNG · 10 tiles × 2 fresh decoders/iter · byte-bounded LRU (3.5 tiles) | **1.23 s** (50.1%) | 2.143 / 1.221 / 1.608 / 0.764 / 0.398 s | 290.3 MB |
| Recipe JSON + sub-region export | 1,000 CropRecipe JSON round trips + 16 JPEG exports ≤128 px · 1024×768 source | **466.0 ms** (55.2%) | 0.975 / 0.323 / 0.298 / 0.408 / 0.324 s | 36.3 MB |

Measured on a Debug (`-Onone`) simulator build, so these are conservative. The process-peak
memory column is the XCTest runner's baseline footprint; the 4096×4096 benchmark decodes a fresh
synthetic source plane per iteration and exercises real byte-bounded LRU eviction. Run-to-run
variance is dominated by simulator warm-up, which is why the raw iterations are listed next to
the mean.

![Measured, not estimated](assets/03-benchmarks.png)

## Honest boundaries

- **The demo project is not compiled in CI.** `Examples/TileCropDemo` has its own generated
  `.xcodeproj` for you to run locally; only the Swift package, its tests and the benchmark suite
  were compiled and executed on Codemagic.
- **Tile decoding uses level planes, not per-tile region streaming.** ImageIO has no public
  sub-region decode API; `TileImageDecoder` decodes one plane per level via
  `CGImageSourceCreateThumbnailAtIndex` (at most two planes cached), crops a tile with
  `CGImage.cropping(to:)` and copies it into a compact sRGB bitmap so cached tiles never retain
  the whole plane. Deep zoom into an 8,000 px image still decodes that level's plane once.
- **Tiles stay in raw stored orientation.** `TileViewportCalculator` maps the viewport through
  the EXIF orientation for tile selection; `TileCanvasView` places tile layers in oriented
  coordinates, but its tile-frame placement ignores `rotationDegrees` (use 0 for tiled
  browsing). Rotation of the preview image layer is supported.
- **`TileCropView` zooms the whole canvas** (`UIScrollView` 1×–6×) for inspection; it does not
  itself feed `TileDecodePool`. Wire `TileCanvasView.viewportState` + `loadVisibleTiles` for a
  tiled browser (the demo's first screen does).
- **Export decodes the source once and allocates the output bitmap once.** Strips avoid a
  rotated source-sized intermediate, but decoded source + output coexist during encoding.
  EXIF metadata other than orientation is not copied; output is always orientation 1.
- **HEIC encoding depends on the OS encoder.** The exporter tries HEIC → JPEG → PNG (and JPEG →
  PNG, PNG → JPEG) and reports the resolved format in `ExportResult.actualFormat`.
- **Byte budget retries stop after 8 attempts.** Quality steps 1.0 → 0.72 → 0.518 → 0.373 →
  0.3, then up to four dimension shrinks (0.35–0.9 factor). An extremely small budget may return
  the best attempt still flagged `appliedByteBudget == true`.
- **Benchmarks are Debug simulator numbers** from the CI machine, not device numbers.
- **`TileCropKit` 1.0.0** is the ninth kit of the Swift/UIKit series; its documentation describes
  this exact verified build (`6b34547448161ba205610ad6`, commit `69d0798`).

## Verified Tests & Fixed-Bug Log

- **Test suite — 188 XCTest cases: 188 passed, 0 skipped, 0 failing.** Codemagic `mac_mini_m2`, Xcode 27.x, iOS Simulator, build `6b34547448161ba205610ad6` (commit `69d0798`), strict concurrency + warnings as errors — 0 Swift warnings.
- **Real bugs found after the suite was green: 2** — image geometry · memory.
- **From the bug log (quoted from the audit record):**

> CropGeometry.quadHalfPlanes normals pointed inward (541 assertion failures); CGImage.cropping(to:) kept the whole level plane alive through its data provider, so the LRU byte charge under-reported real memory by the entire image.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 2,133 tests and 45 real bugs across the ten Swift/UIKit kits (December 2026 audit).

## Known Limitations / Out of Scope

- **Kit-specific technical boundaries are listed under Honest boundaries above** (demo not compiled in CI, level-plane decoding rather than sub-region streaming, raw-orientation tile placement, `TileCropView` zooming the whole canvas, export decodes the source once and allocates the output bitmap once (source and output coexist during encoding), HEIC depends on the OS encoder, byte-budget retries stop after 8 attempts, Debug simulator benchmarks).
- **This repository is the showcase, not the product.** It contains README, licence, diagrams and screenshots; the full Swift package source, the 188-test XCTest suite and `Examples/TileCropDemo` ship in the paid ZIP. No `.swift` files live here.
- **Stack:** pure Swift / UIKit, iOS 15+, Swift 5.9+; Foundation + CoreGraphics + ImageIO + UniformTypeIdentifiers + UIKit only — no SwiftUI, no third-party dependencies.
- **Scope is tiling and lossless cropping only** — no filters, adjustment layers, cloud upload or asset library.
- **Simulator numbers only:** every test and `XCTMetric` figure was produced on the iOS Simulator (Debug `-Onone` build on the CI machine), not on a physical device.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full Swift package source, the 188-test XCTest suite, `Examples/TileCropDemo` (9 Swift sources, its own Xcode project), the English + Chinese README, `CHANGELOG.md` and the commercial licence. This repository shows the architecture, screenshots and benchmark tables — there is no source code here.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the source in an unlimited number of apps you build or build for clients, modify it and ship compiled apps closed source. Reselling or redistributing the source is not allowed. Full terms: `LICENSE.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Swift/UIKit kits for **$19.90** in the [Swift/UIKit 10-in-1 Bundle](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit-bundle) (vs $29.00 individually · save $9.10 / 31% · 2,133 tests: 2,130 passed, 3 skipped, 0 failures, 0 warnings · 30-day refund).

## Get it

Full source, the test suite, the demo app and the English + Chinese documentation are on Gumroad —
one-time purchase, commercial licence, 30-day refund:

**[TileCropKit for iOS — Image Tile Pyramid + Lossless Rotate/Straighten Crop Engine + Byte-Bounded Decode Pool](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit)** — **$2.90**

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every number measured by `XCTMetric` on real Apple tooling; `$2.90` each on Gumroad, the first three also on Codester at `$15`:

| Kit | What it is | Buy |
|---|---|---|
| AsyncFeedKit | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/78752/) |
| TokenFlightKit | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/78753/) |
| StreamTextKit | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) · [Codester](https://www.codester.com/items/79097/) |
| SyncQueueKit | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| VoiceSessionKit | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| ResumableUploadKit | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| SheetPhysicsKit | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| AgendaGridKit | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| **TileCropKit** *(this kit)* | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |
| BiometricLockKit | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-tile-crop-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).

## Licence

Commercial licence, one-time purchase. See [`LICENSE.md`](LICENSE.md).
Not open source; redistribution of the source is not permitted.
