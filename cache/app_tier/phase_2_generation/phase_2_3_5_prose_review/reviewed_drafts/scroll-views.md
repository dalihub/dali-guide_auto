---
title: Scroll Views
sidebar_label: Scroll Views
category: input-interaction
---

# Scroll Views

Scroll views let a dali-ui application present content that is larger than the visible area, observe drag interaction, show scroll bars, and build page-based navigation.

## Table of Contents

- [Choosing the Scroll View Surface](#choosing-the-scroll-view-surface)
- [Page-Based Scrolling](#page-based-scrolling)
- [Dynamic Page Changes](#dynamic-page-changes)
- [Scroll Bars](#scroll-bars)
- [Edge Effects](#edge-effects)
- [Drag Signals](#drag-signals)

## Choosing the Scroll View Surface

Use `Dali::Ui::ScrollView` as the general scrollable view type. Use `Dali::Ui::PageScrollView` when content should snap to discrete pages. Both are dali-ui view objects, so app code should pass around `Dali::Ui::View` handles for content and app-facing view ownership.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/page-scroll-view.h>
#include <dali-ui-foundation/public-api/views/scroll/scroll-bar.h>
#include <dali-ui-foundation/public-api/views/scroll/scroll-view.h>

Dali::Ui::ScrollView AsScrollView(Dali::BaseHandle handle)
{
  return Dali::Ui::ScrollView::DownCast(handle);
}

Dali::Ui::PageScrollView AsPageScrollView(Dali::BaseHandle handle)
{
  return Dali::Ui::PageScrollView::DownCast(handle);
}

Dali::Ui::ScrollBar AsScrollBar(Dali::BaseHandle handle)
{
  return Dali::Ui::ScrollBar::DownCast(handle);
}
```

## Page-Based Scrolling

`Dali::Ui::PageScrollView` is the page-oriented scroll view. Create it with `Dali::Ui::PageScrollView::New()`, set content with the inherited `Dali::Ui::ScrollView::SetContent()`, optionally override the snap size with `Dali::Ui::PageScrollView::SetPageSize()`, and navigate with `Dali::Ui::PageScrollView::ScrollToPage()`. If no explicit page size is set, the page size defaults to the viewport size.

`Dali::Ui::IPageScrollable` is the page navigation contract exposed by `Dali::Ui::PageScrollView`. It provides `GetCurrentPage()`, `GetPageCount()`, `ScrollToPage()`, `PageChangedSignal()`, and `DestroyingSignal()` for code that only needs page behavior.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/page-scroll-view.h>
#include <dali/public-api/math/vector2.h>

class PagerController
{
public:
  Dali::Ui::PageScrollView CreatePager(Dali::Ui::View content)
  {
    Dali::Ui::PageScrollView pager = Dali::Ui::PageScrollView::New();

    pager.SetContent(content);
    pager.SetPageSize(Dali::Vector2(600.0f, 990.0f));
    pager.PageChangedSignal().Connect(this, &PagerController::OnPageChanged);
    pager.ScrollToPage(0, false);

    return pager;
  }

  void GoToLastPage(Dali::Ui::IPageScrollable& pager)
  {
    const int pageCount = pager.GetPageCount();
    if(pageCount > 0)
    {
      pager.ScrollToPage(pageCount - 1, true);
    }
  }

private:
  void OnPageChanged(int currentPage, int pageCount)
  {
    mCurrentPage = currentPage;
    mPageCount   = pageCount;
  }

  int mCurrentPage{-1};
  int mPageCount{0};
};
```

Use `Dali::Ui::PageScrollView::GetPageSize()` when your layout logic needs to confirm whether an explicit page size was configured.

```cpp
Dali::Vector2 ReadConfiguredPageSize(const Dali::Ui::PageScrollView& pager)
{
  return pager.GetPageSize();
}
```

## Dynamic Page Changes

When the page list changes after the pager is already in use, notify the pager after updating the underlying content view tree. `Dali::Ui::PageScrollView::NotifyPagesInserted()` and `Dali::Ui::PageScrollView::NotifyPagesRemoved()` update the current page index, expected page count, and `Dali::Ui::PageScrollView::PageChangedSignal()` state.

The helper examples below assume the page views have already been added to, or removed from, the content view tree.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/page-scroll-view.h>

void InsertPageAt(Dali::Ui::PageScrollView pager, int pageIndex)
{
  pager.NotifyPagesInserted(pageIndex, 1);
  pager.ScrollToPage(pageIndex, true);
}

void RemoveCurrentPage(Dali::Ui::PageScrollView pager)
{
  const int currentPage = pager.GetCurrentPage();
  if(currentPage >= 0)
  {
    pager.NotifyPagesRemoved(currentPage, 1);
  }
}

void RemovePageRange(Dali::Ui::PageScrollView pager, int firstPage, int removedCount)
{
  pager.NotifyPagesRemoved(firstPage, removedCount);
}
```

For non-owning page observers, connect to `Dali::Ui::IPageScrollable::DestroyingSignal()` so stored references can be cleared before the page source is destroyed.

```cpp
class PageObserver
{
public:
  void Watch(Dali::Ui::IPageScrollable& pager)
  {
    pager.PageChangedSignal().Connect(this, &PageObserver::OnPageChanged);
    pager.DestroyingSignal().Connect(this, &PageObserver::OnPagerDestroying);
  }

private:
  void OnPageChanged(int currentPage, int pageCount)
  {
    mCurrentPage = currentPage;
    mPageCount   = pageCount;
  }

  void OnPagerDestroying()
  {
    mCurrentPage = -1;
    mPageCount   = 0;
  }

  int mCurrentPage{-1};
  int mPageCount{0};
};
```

## Scroll Bars

For the built-in bars on `Dali::Ui::ScrollView`, set visibility with `SetVerticalScrollBarVisibility()` and `SetHorizontalScrollBarVisibility()`. Use `Dali::Ui::ScrollBar` when code needs a concrete scroll-bar view that can be styled or updated through the scroll-bar interface. Configure it with typed setters such as `SetBarThickness()`, `SetBarColor()`, `SetBarMinSize()`, `SetBarOffset()`, `SetBarCornerRadius()`, `SetVerticalScrollBarVisibility()`, and `SetHorizontalScrollBarVisibility()`.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/scroll-bar.h>
#include <dali-ui-foundation/public-api/views/scroll/scrollable-enum.h>
#include <dali/public-api/math/vector4.h>

Dali::Ui::ScrollBar CreateVerticalBar()
{
  Dali::Ui::ScrollBar bar = Dali::Ui::ScrollBar::New();

  bar.SetBarThickness(8.0f);
  bar.SetBarMinSize(64.0f);
  bar.SetBarOffset(4.0f);
  bar.SetBarCornerRadius(4.0f);
  bar.SetBarColor(Dali::Vector4(0.12f, 0.16f, 0.22f, 0.85f));

  bar.SetVerticalScrollBarVisibility(Dali::Ui::ScrollBarVisibility::Auto);
  bar.SetHorizontalScrollBarVisibility(Dali::Ui::ScrollBarVisibility::Never);

  return bar;
}
```

Use `Dali::Ui::IScrollBar` when code only needs the scroll-bar contract. `UpdateBarSize()` receives the full scrollable area and the viewport size. `UpdateScrollPosition()` receives the current scroll offset. `HideBar()` hides bars with `Dali::Ui::ScrollBarVisibility::Auto` after scrolling has ended.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/i-scroll-bar.h>
#include <dali/public-api/math/vector2.h>

void SyncScrollBar(Dali::Ui::IScrollBar& bar,
                   float scrollWidth,
                   float scrollHeight,
                   float viewportWidth,
                   float viewportHeight,
                   const Dali::Vector2& scrollPosition)
{
  bar.UpdateBarSize(scrollWidth, scrollHeight, viewportWidth, viewportHeight);
  bar.UpdateScrollPosition(scrollPosition);
}

void HideTransientBar(Dali::Ui::IScrollBar& bar)
{
  if(bar.GetVerticalScrollBarVisibility() == Dali::Ui::ScrollBarVisibility::Auto ||
     bar.GetHorizontalScrollBarVisibility() == Dali::Ui::ScrollBarVisibility::Auto)
  {
    bar.HideBar();
  }
}
```

Typed getters make it straightforward to preserve or adapt an existing style.

```cpp
void EnsureReadableBar(Dali::Ui::ScrollBar bar)
{
  if(bar.GetBarThickness() < 6.0f)
  {
    bar.SetBarThickness(6.0f);
  }

  if(bar.GetBarMinSize() < 48.0f)
  {
    bar.SetBarMinSize(48.0f);
  }
}
```

## Edge Effects

`Dali::Ui::EdgeEffect` represents behavior at a scroll boundary. Attach effects to a `Dali::Ui::ScrollView` with `SetStartEdgeEffect()` and `SetEndEdgeEffect()`; when content is already set, the scroll view sets each effect source to that content. `Dali::Ui::BounceEdgeEffect` is a concrete edge effect that can be configured with `SetPullResistance()` and `SetBounceDuration()`.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/bounce-edge-effect.h>
#include <dali-ui-foundation/public-api/views/scroll/scroll-view.h>
#include <dali-ui-foundation/public-api/views/scroll/scrollable-enum.h>

void InstallVerticalBounce(Dali::Ui::ScrollView scrollView)
{
  Dali::Ui::BounceEdgeEffect startEffect =
    Dali::Ui::BounceEdgeEffect::New(Dali::Ui::ScrollDirection::Vertical);
  startEffect.SetPullResistance(0.35f);
  startEffect.SetBounceDuration(0.40f);

  Dali::Ui::BounceEdgeEffect endEffect =
    Dali::Ui::BounceEdgeEffect::New(Dali::Ui::ScrollDirection::Vertical);
  endEffect.SetPullResistance(0.35f);
  endEffect.SetBounceDuration(0.40f);

  scrollView.SetStartEdgeEffect(startEffect);
  scrollView.SetEndEdgeEffect(endEffect);
}

void TuneBounce(Dali::Ui::BounceEdgeEffect effect)
{
  if(effect.GetPullResistance() > 0.6f)
  {
    effect.SetPullResistance(0.6f);
  }

  if(effect.GetBounceDuration() < 0.2f)
  {
    effect.SetBounceDuration(0.2f);
  }
}
```

Use `Dali::Ui::EdgeEffect::SetSource()` when code drives an effect directly instead of installing it on a `Dali::Ui::ScrollView`. `Dali::Ui::EdgeEffect` exposes `OnPull()`, `OnRelease()`, `OnAbsorb()`, and `Finish()` for code that drives the effect directly. The matching signals are `PullSignal()`, `ReleaseSignal()`, `AbsorbSignal()`, and `FinishedSignal()`.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/edge-effect.h>

class EdgeEffectObserver
{
public:
  void Watch(Dali::Ui::EdgeEffect effect)
  {
    effect.PullSignal().Connect(this, &EdgeEffectObserver::OnPull);
    effect.ReleaseSignal().Connect(this, &EdgeEffectObserver::OnRelease);
    effect.AbsorbSignal().Connect(this, &EdgeEffectObserver::OnAbsorb);
    effect.FinishedSignal().Connect(this, &EdgeEffectObserver::OnFinished);
  }

  void PreviewPull(Dali::Ui::EdgeEffect effect, float deltaDistance, float displacement)
  {
    effect.OnPull(deltaDistance, displacement);
  }

  void Release(Dali::Ui::EdgeEffect effect)
  {
    effect.OnRelease();
  }

  void AbsorbFling(Dali::Ui::EdgeEffect effect, float velocity)
  {
    effect.OnAbsorb(velocity);
  }

  void StopEffect(Dali::Ui::EdgeEffect effect)
  {
    effect.Finish();
  }

private:
  void OnPull(float deltaDistance, float displacement)
  {
    mLastDelta        = deltaDistance;
    mLastDisplacement = displacement;
  }

  void OnRelease()
  {
    mReleased = true;
  }

  void OnAbsorb(float velocity)
  {
    mLastVelocity = velocity;
  }

  void OnFinished()
  {
    mFinished = true;
  }

  float mLastDelta{0.0f};
  float mLastDisplacement{0.0f};
  float mLastVelocity{0.0f};
  bool  mReleased{false};
  bool  mFinished{false};
};
```

Use `Dali::Ui::BounceEdgeEffect::DownCast()` when code receives a generic `Dali::Ui::EdgeEffect` but needs bounce-specific getters.

```cpp
Dali::Ui::BounceEdgeEffect AsBounceEffect(Dali::Ui::EdgeEffect effect)
{
  return Dali::Ui::BounceEdgeEffect::DownCast(effect);
}
```

## Drag Signals

`Dali::Ui::ScrollView` provides drag interaction signals for application code that wants to react while the user drags scrollable content. `DragStartedSignal()` and `DragFinishedSignal()` use the callback shape `void(Dali::Ui::ScrollView)`. `DraggingSignal()` uses `void(Dali::Ui::ScrollView, float, float)` where the float values are the drag deltas.

```cpp
#include <dali-ui-foundation/public-api/views/scroll/scroll-view.h>

class ScrollDragTracker
{
public:
  void Watch(Dali::Ui::ScrollView scrollView)
  {
    scrollView.DragStartedSignal().Connect(this, &ScrollDragTracker::OnDragStarted);
    scrollView.DraggingSignal().Connect(this, &ScrollDragTracker::OnDragging);
    scrollView.DragFinishedSignal().Connect(this, &ScrollDragTracker::OnDragFinished);
  }

private:
  void OnDragStarted(Dali::Ui::ScrollView /*scrollView*/)
  {
    mDragging = true;
  }

  void OnDragging(Dali::Ui::ScrollView /*scrollView*/, float deltaX, float deltaY)
  {
    mTotalDragX += deltaX;
    mTotalDragY += deltaY;
  }

  void OnDragFinished(Dali::Ui::ScrollView /*scrollView*/)
  {
    mDragging = false;
  }

  bool  mDragging{false};
  float mTotalDragX{0.0f};
  float mTotalDragY{0.0f};
};
```
