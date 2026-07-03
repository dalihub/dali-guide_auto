# CanvasView Prose Review

Changed prose:
- Reworded the overview to say `Dali::Ui::CanvasView` is a `Dali::Ui::View`, instead of saying it displays drawables inside one.
- Clarified that `AddDrawable()` should receive initialized drawables and returns `true` when the drawable was added.
- Clarified `SetSynchronousLoading()` behavior: `true` uses synchronous main-thread rasterization, while `false` uses background-thread rasterization.
- Added that `RequestRasterization()` can force a pass on the next processor cycle, even outside manual mode.
- Tightened drop-shadow color wording to match RGBA channel ranges.
- Added the auto-padding side effect that scaled content can appear slightly smaller.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/canvas/canvas-view.h` documents `CanvasView` as a `View`, `AddDrawable()`, `SetSynchronousLoading()`, manual rasterization, drop shadow parameters, mutually exclusive effects, and auto-padding behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/views/canvas/canvas-view-properties.h` documents `synchronousLoading` default `true` and `rasterizationRequestManually` default `false`.
- `repos/dali-ui/dali-ui-foundation/internal/canvas-view/canvas-view-impl.cpp` shows synchronous default `true`, manual default `false`, automatic polling when manual mode is off, and `RequestRasterization()` forcing the next process cycle.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-CanvasView.cpp` verifies defaults, add/remove drawable behavior, downcast behavior, effect exclusivity, and auto-padding default.
- `repos/dali-ui/samples/canvas-view/canvas-view-example.cpp` and `repos/dali-ui/samples/canvas-view/tooltip-shadow-example.cpp` show app-facing usage of `CanvasView::New()`, layout integration, drawable addition, explicit rasterization requests, and effect APIs.

Remaining concerns:
- The `ConfigureLoadingMode()` example still includes a policy choice that disables manual rasterization when synchronous loading is enabled. The APIs allow these settings independently; it was preserved because the request favors localized edits and preserving code blocks.
