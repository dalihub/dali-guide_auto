# Scroll Views Prose Review

Changed prose:
- Clarified that `Dali::Ui::PageScrollView` inherits `SetContent()` from `Dali::Ui::ScrollView`, and that `SetPageSize()` is optional because the page size defaults to the viewport size.
- Updated the page setup example so the pager receives a `Dali::Ui::View` content handle before page navigation is used.
- Clarified that dynamic page notification helpers assume the content view tree has already been changed.
- Adjusted dynamic page prose from broad "consistent" wording to the documented behavior: current page index, expected page count, and `PageChangedSignal()` state are updated.
- Clarified that ordinary `Dali::Ui::ScrollView` built-in scroll bars are controlled through `SetVerticalScrollBarVisibility()` and `SetHorizontalScrollBarVisibility()`, while `Dali::Ui::ScrollBar` is for concrete scroll-bar view use.
- Tightened `HideBar()` wording to say it affects `Dali::Ui::ScrollBarVisibility::Auto` bars.
- Reworked the edge effect guidance to prefer installing effects with `Dali::Ui::ScrollView::SetStartEdgeEffect()` and `SetEndEdgeEffect()`, and to reserve `Dali::Ui::EdgeEffect::SetSource()` for directly driven effects.
- Adjusted the edge effect example to attach `Dali::Ui::BounceEdgeEffect` instances to a `Dali::Ui::ScrollView`.
- Removed unused parameter names from the drag-signal callback example.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/scroll/scroll-view.h`: `ScrollView` is a `View`, exposes `SetContent()`, scroll-bar visibility setters, start/end edge effect setters, and drag signal callback types.
- `repos/dali-ui/dali-ui-foundation/public-api/views/scroll/page-scroll-view.h`: `PageScrollView` extends `ScrollView`, defaults page size to viewport size, exposes page APIs, and documents `NotifyPagesInserted()` / `NotifyPagesRemoved()` behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/views/scroll/i-page-scrollable.h`: confirms `GetCurrentPage()`, `GetPageCount()`, `ScrollToPage()`, `PageChangedSignal()`, and `DestroyingSignal()`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/scroll/i-scroll-bar.h` and `scroll-bar.h`: confirm `IScrollBar`, `ScrollBar`, typed style setters/getters, visibility APIs, `UpdateBarSize()`, `UpdateScrollPosition()`, and `HideBar()` semantics.
- `repos/dali-ui/dali-ui-foundation/public-api/views/scroll/edge-effect.h` and `bounce-edge-effect.h`: confirm edge effect control methods, signals, source handling, and bounce configuration APIs.
- `repos/dali-ui/dali-ui-foundation/integration-api/scroll-view-impl.cpp`: confirms `SetStartEdgeEffect()` and `SetEndEdgeEffect()` set the effect source from scroll content when available, and confirms drag signal emissions with deltas.
- `repos/dali-ui/samples/page-scroller/page-scroll-view-example.cpp`, `page-scroll-view-dynamic-example.cpp`, and `samples/scrollview/scrollview-example.cpp`: confirm page scrolling, dynamic page notifications, drag signals, scroll bars, and installed bounce edge effect usage in samples.

Remaining concerns:
- The standalone `Dali::Ui::ScrollBar` examples show styling and manual synchronization, but the public API does not expose a setter for binding a `ScrollBar` target directly. For ordinary app code, the guide now points first to the built-in `Dali::Ui::ScrollView` scroll-bar visibility setters.
