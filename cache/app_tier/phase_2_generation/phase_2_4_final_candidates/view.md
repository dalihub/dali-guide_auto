---
title: View (Base UI Object)
sidebar_label: View (Base UI Object)
category: views-components
---

# View (Base UI Object)

`Dali::Ui::View` is the base app-facing UI object for building, styling, sizing, focusing, and animating dali-ui application content.

## Table of Contents

- [Create and Style a View](#create-and-style-a-view)
- [Size and Position a View](#size-and-position-a-view)
- [Work with Existing Child Views](#work-with-existing-child-views)
- [Shape, Corners, and Borders](#shape-corners-and-borders)
- [Focus and Navigation](#focus-and-navigation)
- [Interaction Through the Interactive Trait](#interaction-through-the-interactive-trait)
- [Custom Measure and Arrange Callbacks](#custom-measure-and-arrange-callbacks)
- [Attach App Data and Animate Changes](#attach-app-data-and-animate-changes)

## Create and Style a View

Create an initialized `Dali::Ui::View` with `Dali::Ui::View::New()`. For application code, prefer typed setters and getters such as `Dali::Ui::View::SetBackgroundColor()`, `Dali::Ui::View::SetColor()`, `Dali::Ui::View::SetOpacity()`, and `Dali::Ui::View::SetVisibility()`.

```cpp
Dali::Ui::View CreateCardView()
{
  Dali::Ui::View card = Dali::Ui::View::New();

  card.SetName("profile-card");
  card.SetBackgroundColor(Dali::Ui::UiColor(0xF7F9FC));
  card.SetColor(Dali::Ui::UiColor(1.0f, 1.0f, 1.0f, 1.0f));
  card.SetOpacity(0.92f);
  card.SetVisibility(true);
  card.SetEnabled(true);

  return card;
}

bool UsesDifferentBackgroundAndContentColor(Dali::Ui::View view)
{
  return view.GetBackgroundColor() != view.GetColor();
}
```

`Dali::Ui::View::GetCurrentColor()` and `Dali::Ui::View::GetCurrentSize()` read current rendered values, which is useful after animation or layout has affected the view. `Dali::Ui::View::GetBackgroundColor()` and `Dali::Ui::View::GetColor()` read the configured view colors.

## Size and Position a View

Use requested size and position APIs as layout inputs. `Dali::Ui::View::SetRequestedWidth()` and `Dali::Ui::View::SetRequestedHeight()` set the size requested by the view, while `Dali::Ui::View::SetRequestedPositionX()` and `Dali::Ui::View::SetRequestedPositionY()` set the requested position used by layout.

```cpp
void ConfigurePanelLayout(Dali::Ui::View panel)
{
  panel.SetRequestedWidth(360.0f);
  panel.SetRequestedHeight(240.0f);
  panel.SetRequestedPositionX(24.0f);
  panel.SetRequestedPositionY(32.0f);

  panel.SetMinimumWidth(240.0f);
  panel.SetMinimumHeight(160.0f);
  panel.SetMaximumWidth(720.0f);
  panel.SetMaximumHeight(480.0f);

  panel.SetMargin(Dali::Extents(16, 16, 12, 12));
  panel.SetPadding(Dali::Extents(20, 20, 16, 16));

  panel.SetParentOrigin(Dali::Vector3(0.0f, 0.0f, 0.5f));
  panel.SetPivot(Dali::Vector3(0.0f, 0.0f, 0.5f));
}
```

`Dali::Ui::View::SetLayoutMode()` controls whether the parent layout manages the view normally or excludes it from the parent's accumulation, spacing, and index calculations. `Dali::Ui::LayoutMode::STANDALONE` keeps the view measured by layout while using the view's requested position, which is useful for overlays, floating controls, and absolute-positioned content inside a layout.

```cpp
void ConfigureFloatingOverlay(Dali::Ui::View overlay)
{
  overlay.SetLayoutMode(Dali::Ui::LayoutMode::STANDALONE);
  overlay.SetRequestedWidth(280.0f);
  overlay.SetRequestedHeight(96.0f);
  overlay.SetRequestedPositionX(32.0f);
  overlay.SetRequestedPositionY(32.0f);
}
```

For layout direction, call `Dali::Ui::View::SetLayoutDirection()` with a `Dali::LayoutDirection::Type`. `Dali::Ui::View::GetEffectiveLayoutDirection()` returns the resolved direction after inheritance.

```cpp
void UseRightToLeftLayout(Dali::Ui::View view)
{
  view.SetLayoutDirection(Dali::LayoutDirection::RIGHT_TO_LEFT);

  if(view.GetEffectiveLayoutDirection() == Dali::LayoutDirection::RIGHT_TO_LEFT)
  {
    view.SetRequestedPositionX(40.0f);
  }
}
```

## Work with Existing Child Views

When a view is already acting as a container, use `Dali::Ui::View::GetChildCount()` and `Dali::Ui::View::GetChildAt()` to inspect its child views without switching to the raw actor object model.

```cpp
void DimExistingChildren(Dali::Ui::View container)
{
  const uint32_t childCount = container.GetChildCount();

  for(uint32_t index = 0u; index < childCount; ++index)
  {
    Dali::Ui::View child = container.GetChildAt(index);
    child.SetOpacity(0.72f);
  }
}
```

This keeps child traversal in the `Dali::Ui::View` model and lets each child continue using typed APIs such as `Dali::Ui::View::SetOpacity()`, `Dali::Ui::View::SetScale()`, and `Dali::Ui::View::SetVisibility()`.

## Shape, Corners, and Borders

`Dali::Ui::View` owns the common visual shape APIs for base UI objects. Use `Dali::Ui::View::SetCornerRadius()`, `Dali::Ui::View::SetCornerRadiusPolicyRelative()`, `Dali::Ui::View::SetCornerSquareness()`, `Dali::Ui::View::SetBorderlineWidth()`, `Dali::Ui::View::SetBorderlineColor()`, and `Dali::Ui::View::SetBorderlineOffset()` to create card-like surfaces and border-style outlines.

```cpp
void ApplyRoundedCardStyle(Dali::Ui::View card)
{
  card.SetBackgroundColor(Dali::Ui::UiColor::SURFACE);

  card.SetCornerRadiusPolicyRelative();
  card.SetCornerRadius(0.08f);
  card.SetCornerSquareness(0.0f, 0.08f, 0.08f, 0.0f);

  card.SetBorderlineWidth(2.0f);
  card.SetBorderlineColor(Dali::Ui::UiColor::OUTLINE);
  card.SetBorderlineOffset(0.0f);
}

bool UsesRelativeCornerRadius(Dali::Ui::View card)
{
  return card.GetCornerRadiusPolicy() == Dali::Ui::CornerRadiusPolicy::RELATIVE;
}
```

Use `Dali::Ui::View::GetCornerRadius()`, `Dali::Ui::View::GetCornerSquareness()`, `Dali::Ui::View::GetBorderlineWidth()`, `Dali::Ui::View::GetBorderlineColor()`, and `Dali::Ui::View::GetBorderlineOffset()` when you need to copy or inspect the current shape configuration.

## Focus and Navigation

Make a view keyboard-focusable with `Dali::Ui::View::SetFocusable()`. Use `Dali::Ui::View::SetTouchFocusable()` when touch should also move focus. Directional APIs such as `Dali::Ui::View::SetLeftFocusableView()`, `Dali::Ui::View::SetRightFocusableView()`, `Dali::Ui::View::SetUpFocusableView()`, and `Dali::Ui::View::SetDownFocusableView()` define explicit navigation targets.

```cpp
void ConfigureFocusRow(Dali::Ui::View left, Dali::Ui::View middle, Dali::Ui::View right)
{
  left.SetFocusable(true);
  middle.SetFocusable(true);
  right.SetFocusable(true);

  left.SetTouchFocusable(true);
  middle.SetTouchFocusable(true);
  right.SetTouchFocusable(true);

  left.SetRightFocusableView(middle);

  middle.SetLeftFocusableView(left);
  middle.SetRightFocusableView(right);

  right.SetLeftFocusableView(middle);
}
```

For custom focus resolution inside a container, install a `Dali::Ui::FocusNavigationCallback` with `Dali::Ui::View::SetFocusNavigationCallback()`.

```cpp
Dali::Ui::View KeepHorizontalFocus(Dali::Ui::View currentFocusedView, Dali::Ui::FocusDirection direction)
{
  if(direction == Dali::Ui::LEFT || direction == Dali::Ui::RIGHT)
  {
    return currentFocusedView;
  }

  return Dali::Ui::View();
}

void ConfigureFocusContainer(Dali::Ui::View container)
{
  container.SetDescendantFocusBlocked(false);
  container.SetFocusNavigationCallback(Dali::Ui::FocusNavigationCallback::New(&KeepHorizontalFocus));
}
```

Use `Dali::Ui::View::SetDescendantFocusBlocked()` on a parent view when an overlay or disabled section should prevent its descendants from receiving keyboard focus.

## Interaction Through the Interactive Trait

A plain `Dali::Ui::View` can become interactive through `Dali::Ui::View::AsInteractive()`. The call attaches or reuses a `Dali::Ui::InteractiveTrait`; connect interaction handlers on that trait with APIs such as `Dali::Ui::InteractiveTrait::ConnectClickedSignal()` and `Dali::Ui::InteractiveTrait::ConnectPressedChangedSignal()`.

```cpp
class PressFeedback : public Dali::ConnectionTracker
{
public:
  void Attach(Dali::Ui::View view)
  {
    view.SetFocusable(true);
    view.SetTouchFocusable(true);

    Dali::Ui::InteractiveTrait interactive = view.AsInteractive();
    interactive.ConnectClickedSignal(this, &PressFeedback::OnClicked);
    interactive.ConnectPressedChangedSignal(this, &PressFeedback::OnPressedChanged);
  }

  void OnClicked(Dali::Ui::View view, Dali::Ui::InputEvent)
  {
    view.SetOpacity(1.0f);
  }

  void OnPressedChanged(Dali::Ui::View view, bool pressed, Dali::Ui::InputEvent)
  {
    const float scale = pressed ? 0.96f : 1.0f;
    view.SetScale(scale, scale);
  }
};
```

Use `Dali::Ui::View::SetEnabled(false)` to disable a view so it no longer receives user interaction. Re-enable it with `Dali::Ui::View::SetEnabled(true)`.

## Custom Measure and Arrange Callbacks

`Dali::Ui::View::SetMeasureCallback()` replaces the default measure behavior for a view during layout. `Dali::Ui::View::SetArrangeCallback()` replaces the default arrange behavior. The measure callback returns a `Dali::Ui::MeasuredSize`; the arrange callback also returns the arranged size.

```cpp
Dali::Ui::MeasuredSize MeasureBadge(Dali::Ui::View, float widthConstraint, float heightConstraint)
{
  const float width  = widthConstraint < 120.0f ? widthConstraint : 120.0f;
  const float height = heightConstraint < 48.0f ? heightConstraint : 48.0f;

  return Dali::Ui::MeasuredSize(width, height);
}

Dali::Ui::MeasuredSize ArrangeBadge(Dali::Ui::View, const Dali::Ui::LayoutRect& bounds)
{
  return Dali::Ui::MeasuredSize(bounds.width, bounds.height);
}

void UseBadgeLayoutCallbacks(Dali::Ui::View badge)
{
  badge.SetMeasureCallback(Dali::Ui::MeasureCallback::New(&MeasureBadge));
  badge.SetArrangeCallback(Dali::Ui::ArrangeCallback::New(&ArrangeBadge));
}
```

When an arrange callback is used on a container, arrange non-standalone children in a left-to-right frame. The view layout system mirrors direct non-standalone children when the effective layout direction resolves to right-to-left, so application callbacks should not mirror right-to-left positions themselves.

## Attach App Data and Animate Changes

Use `Dali::Ui::View::SetAttachment()` to store uniquely owned app data on a view, and `Dali::Ui::View::GetAttachment()` to retrieve it by type and attachment id. The returned pointer is owned by the view.

```cpp
#include <utility>

struct ActivationState
{
  uint32_t activationCount{0u};
};

void StoreActivationState(
  Dali::Ui::View view,
  Dali::Ui::AttachmentId id,
  Dali::UniquePtr<ActivationState> state)
{
  view.SetAttachment(id, std::move(state));
}

void RecordActivation(Dali::Ui::View view, Dali::Ui::AttachmentId id)
{
  ActivationState* state = view.GetAttachment<ActivationState>(id);

  if(state)
  {
    ++state->activationCount;
    view.SetOpacity((state->activationCount % 2u) == 0u ? 0.72f : 1.0f);
  }
}
```

For animation, keep the target as a `Dali::Ui::View`. `Dali::Ui::View::Animate()` creates a typed bridge for a specific animation, and `Dali::Ui::View::NewAnimationSpec()` creates a reusable typed animation spec.

```cpp
void FadeAndMove(Dali::Ui::View view)
{
  Dali::Animation animation = Dali::Animation::New();

  view.Animate(animation)
    .Opacity(0.40f, Dali::Ui::Duration(0.20f))
    .PositionY(32.0f, Dali::Ui::Duration(0.30f), Dali::AlphaFunction::EASE_OUT);

  animation.Play();
}

Dali::Ui::ViewAnimationSpec CreateRevealSpec()
{
  return Dali::Ui::View::NewAnimationSpec()
    .Opacity(1.0f, Dali::Ui::Duration(0.25f), Dali::AlphaFunction::EASE_IN_OUT)
    .ScaleX(1.0f, Dali::Ui::Duration(0.25f))
    .ScaleY(1.0f, Dali::Ui::Duration(0.25f));
}

void ApplyReveal(Dali::Ui::View view, Dali::Ui::ViewAnimationSpec spec)
{
  Dali::Animation animation = Dali::Animation::New();

  spec.ApplyTo(animation, view);
  animation.Play();
}
```

Use typed view animation methods such as `Opacity()`, `PositionY()`, `ScaleX()`, `ScaleY()`, `BackgroundColor()`, `BorderlineWidth()`, and `CornerRadius()` with a `Dali::Vector4` instead of raw property get/set code when the typed dali-ui API covers the behavior.
