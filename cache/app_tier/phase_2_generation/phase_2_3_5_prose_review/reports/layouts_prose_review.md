# Layouts Prose Review

Changed prose:
- Replaced `parentView` wording and examples with `childView`, because `View::SetLayoutParams()` attaches params to the view being arranged by its parent.
- Clarified that `SetLayoutMode()` is not a params setter and that `SetLayoutParameters()` is not a public `View` API alias.
- Refined `AbsoluteLayout` guidance to describe attached bounds rather than implying every child always has fixed pixel coordinates.
- Clarified proportional position behavior: position flags resolve within the remaining parent content space after child extent is known.
- Changed the `AbsoluteLayoutFlags::ALL` description to say it sets all proportional axes for the current flag set.
- Updated the flex copy example so the copied `FlexLayoutParams` handle is actually changed with `SetAlignSelf()` before attachment.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/layout.h`: `Dali::Ui::Layout` derives from `View` and owns a layout algorithm.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `SetLayoutParams()` stores params on this `View`; `GetLayoutParams<T>()` returns the stored typed handle.
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/absolute-layout-params.h`: `AbsoluteLayoutParams` exposes `New()`, `New(other)`, `SetBounds()`, typed setters/getters, and `SetFlags()`.
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/layout-types.h`: `AbsoluteLayoutFlags` defines per-axis proportional flags, `POSITION_PROPORTIONAL`, `SIZE_PROPORTIONAL`, and `ALL`.
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/absolute-layout-manager.cpp`: proportional positions are arranged as `(available - childExtent) * proportion`.
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/flex-layout.h` and `flex-layout-params.h`: typed flex container setters/getters and child params APIs exist.
- `repos/dali-ui/samples/absolutelayout/*.cpp` and `repos/dali-ui/samples/flexlayout/*.cpp`: samples attach params to child views and use the same typed setters.

Remaining concerns:
- Examples were source-checked against public headers and samples, but not compiled as standalone snippets in this review pass.
