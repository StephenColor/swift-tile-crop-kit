# Changelog — TileCropKit

All notable changes to this kit are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and the project uses
semantic versioning.

## [1.0.0] — 2026-12-30

First release. Verified on Codemagic `mac_mini_m2` (Apple M2) / latest Xcode 27.x /
iOS Simulator with `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`: **188 tests, 0 failures, 0 Swift
warnings, 0 errors** (build `6b34547448161ba205610ad6`, commit `69d0798`).

### Added

#### Core (pure value types, `Sendable`, no UIKit coupling) plus one decode actor

- `GeometryTypes` — `PixelSize`, `PixelPoint`, `PixelRect`, `Point2D`, `Rect2D`,
  `UnitRect`, `AffineTransform2D`, `CropMath` (snapped trig, conservative pixel rounding).
- `EXIFOrientation` — all 8 EXIF values as continuous coordinate maps (`orientedPoint`,
  `rawPoint`, `orientedRect`, `rawRect`, `orientedToRawTransform`,
  `orientedFromRawTransform`, `orientedUnitPoint`).
- `ImageMetadata` — raw size, orientation, alpha, depth, DPI, colour model from ImageIO.
- `ImagePyramid`, `ImageLevel`, `TileKey` — mip levels (2× floor halving until one tile),
  tile pixel rects, raw rects, `tileKeys(intersecting:level:)`, `idealLevel(forZoomScale:)`,
  hysteresis-aware `level(forZoomScale:currentLevel:hysteresis:)`.
- `TileViewportCalculator`, `TileViewportState`, `TileSelection` — rotated viewport quad
  through EXIF into raw space, AABB candidates, SAT pruning, tile cap by centre distance,
  prefetch ring ordered by Chebyshev layer.
- `TileLRUCache`, `DecodedTile` — byte-budgeted O(1) LRU with hit / miss / eviction /
  oversize statistics, `evict(toByteBudget:)`, `evict(toFraction:)`.
- `TileImageDecoder`, `TileDecodePool`, `TileImageSource`, `TileDecodeError`,
  `TilePoolStatistics` — level-plane decoder (thumbnail downsample + cropping + compact
  tile copy) and the decode actor with in-flight deduplication, generation invalidation,
  memory-warning eviction and statistics.
- `CropTransform`, `CropAspectRatio`, `CropState` — quarter turns, ±45° straighten, flips,
  free / 1:1 / 4:3 / 3:2 / 16:9 / custom aspect.
- `CropGeometry` — canvas size, canvas ↔ oriented transforms, image quad, closed-form
  inscribed rectangle, half-plane `constrain`, `isInsideImage`, source pixel / normalized
  mapping, point round trips.
- `CropHandleInteraction`, `CropHandle` — pure drag math for eight handles + move.
- `CropHistory` — bounded undo / redo with drag coalescing.
- `CropRecipe`, `ExportImageFormat`, `CropRecipeError` — versioned deterministic JSON
  with validation.
- `CropRenderPlan`, `TileCropExporter`, `ExportOptions`, `ExportResult`, `CropExportError` —
  affine export plan, strip transforms, strip renderer, PNG / JPEG / HEIC encoder with
  fallback, size caps, byte-budget retries, progress callbacks.

#### UIKit layer (all `@MainActor`, programmatic, no SwiftUI)

- `TileCropTheme`, `TileCropPalette`, `TileCropColor`, `TileCropMotionPolicy`.
- `TileCropStrings`, `TileCropAccessibilityAction`.
- `TileCropOverlayView` — dim mask, border, thirds grid, brackets, edge bars, eight-handle
  and move drags, hit-test pass-through, VoiceOver label + seven custom actions.
- `TileCanvasView` — recycled tile layers (`contents = CGImage`), viewport placement,
  stretch-to-view placement, preview layer with flip / rotation, async tile loading.
- `TileCropToolbarView`, `TileCropToolbarButton` — 44 pt targets, identifiers, Dynamic Type.
- `TileCropView` — `UIScrollView` pinch / pan / double-tap zoom, canvas fitting, overlay
  sync, rotate / flip / straighten / aspect / reset, coalescing undo / redo, delegate,
  accessibility actions, `makeRecipe`.

#### Demo

- `Examples/TileCropDemo` — 9 Swift sources, generated `TileCropDemo.xcodeproj`, no
  storyboard: tile browser, lossless crop, memory dashboard, undo & export screens with a
  procedural synthetic image generator.

#### Tests

- 188 XCTest cases in 12 test files (plus `TestSupport.swift`, including four `XCTMetric` benchmarks): EXIF orientation,
  pyramid & LOD, viewport & SAT, crop geometry, history coalescing, handle interactions,
  recipe JSON, LRU cache, decode pool (PNG/JPEG, dedup, generation races, memory warnings),
  exporter (pixel-exact crops, rotation, flips, EXIF normalisation, formats, budgets,
  progress, strips), UIKit layer and async canvas loading.
