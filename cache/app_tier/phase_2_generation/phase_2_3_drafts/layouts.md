---
title: Layouts
sidebar_label: Layouts
category: layout-sizing
---

# Layouts

Layouts arrange `Dali::Ui::View` hierarchies by combining a layout container with per-child layout parameters.

## Table of Contents

- [Layout Containers and Child Parameters](#layout-containers-and-child-parameters)
- [Absolute Placement with `AbsoluteLayout`](#absolute-placement-with-absolutelayout)
- [Proportional Bounds in `AbsoluteLayoutParams`](#proportional-bounds-in-absolutelayoutparams)
- [Flexible Rows and Columns with `FlexLayout`](#flexible-rows-and-columns-with-flexlayout)
- [Copying Parameter Handles](#copying-parameter-handles)

## Layout Containers and Child Parameters

`Dali::Ui::Layout` is a `Dali::Ui::View` that arranges child views using a layout algorithm. Application code usually creates a concrete layout such as `Dali::Ui::AbsoluteLayout`, `Dali::Ui::FlexLayout`, `Dali::Ui::GridLayout`, or `Dali::Ui::StackLayout`.

Per-child sizing and placement are attached to the child view with `View::SetLayoutParams()`. Use `View::SetLayoutParams()`, not `SetLayout()`, `SetLayoutMode()`, or `SetLayoutParameters()`, when assigning `Dali::Ui::LayoutParams` to a view.

```cpp
Dali::Ui::AbsoluteLayout CreateAbsoluteContainer()
{
  return Dali::Ui::AbsoluteLayout::New();
}

void AttachDefaultAbsoluteParams(Dali::Ui::View parentView)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New();
  parentView.SetLayoutParams(params);
}
```

## Absolute Placement with `AbsoluteLayout`

Use `Dali::Ui::AbsoluteLayout` when a child needs explicit `x`, `y`, `width`, and `height` values. The child receives a `Dali::Ui::AbsoluteLayoutParams` handle, and its `Dali::Ui::LayoutRect` supplies the placement rectangle.

```cpp
void PlacePanel(Dali::Ui::View parentView)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New();
  params.SetBounds(Dali::Ui::LayoutRect(24.0f, 16.0f, 320.0f, 120.0f));
  params.SetFlags(Dali::Ui::AbsoluteLayoutFlags::NONE);

  parentView.SetLayoutParams(params);
}
```

Use typed setters when only one axis or dimension changes.

```cpp
void MoveAndResizePanel(Dali::Ui::View parentView)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New();
  params.SetX(40.0f);
  params.SetY(32.0f);
  params.SetWidth(280.0f);
  params.SetHeight(96.0f);

  parentView.SetLayoutParams(params);
}
```

Typed getters are available for reading the configured bounds.

```cpp
bool HasExplicitPixelSize(const Dali::Ui::AbsoluteLayoutParams& params)
{
  return params.GetFlags() == Dali::Ui::AbsoluteLayoutFlags::NONE &&
         params.GetWidth() > 0.0f &&
         params.GetHeight() > 0.0f;
}
```

## Proportional Bounds in `AbsoluteLayoutParams`

`Dali::Ui::AbsoluteLayoutFlags` controls whether `Dali::Ui::AbsoluteLayoutParams` interprets `x`, `y`, `width`, and `height` as absolute values or proportions of the parent layout area.

Use `Dali::Ui::AbsoluteLayoutFlags::POSITION_PROPORTIONAL` when only the position is proportional.

```cpp
void CenterBadgeByProportion(Dali::Ui::View parentView)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New();
  params.SetBounds(Dali::Ui::LayoutRect(0.5f, 0.5f, 64.0f, 64.0f));
  params.SetFlags(Dali::Ui::AbsoluteLayoutFlags::POSITION_PROPORTIONAL);

  parentView.SetLayoutParams(params);
}
```

Use `Dali::Ui::AbsoluteLayoutFlags::ALL` when both position and size should be proportional.

```cpp
void PlaceResponsivePanel(Dali::Ui::View parentView)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New();
  params.SetBounds(Dali::Ui::LayoutRect(0.10f, 0.15f, 0.80f, 0.30f));
  params.SetFlags(Dali::Ui::AbsoluteLayoutFlags::ALL);

  parentView.SetLayoutParams(params);
}
```

`Dali::Ui::LayoutRect` also has typed getters and setters when a rectangle is built incrementally.

```cpp
Dali::Ui::LayoutRect MakeHeaderBounds(float width)
{
  Dali::Ui::LayoutRect bounds;
  bounds.SetX(0.0f);
  bounds.SetY(0.0f);
  bounds.SetWidth(width);
  bounds.SetHeight(72.0f);
  return bounds;
}
```

## Flexible Rows and Columns with `FlexLayout`

Use `Dali::Ui::FlexLayout` for row or column layouts that need direction, wrapping, and alignment controls. Configure the container with typed setters such as `SetDirection()`, `SetWrap()`, `SetJustifyContent()`, `SetAlignItems()`, and `SetAlignContent()`.

```cpp
Dali::Ui::FlexLayout CreateToolbarLayout()
{
  Dali::Ui::FlexLayout toolbar = Dali::Ui::FlexLayout::New();
  toolbar.SetDirection(Dali::Ui::FlexDirection::ROW);
  toolbar.SetWrap(Dali::Ui::FlexWrap::NO_WRAP);
  toolbar.SetJustifyContent(Dali::Ui::FlexJustify::SPACE_BETWEEN);
  toolbar.SetAlignItems(Dali::Ui::FlexAlign::CENTER);
  return toolbar;
}
```

For wrapped content, `SetAlignContent()` controls how multiple flex lines are aligned.

```cpp
Dali::Ui::FlexLayout CreateWrappedChipLayout()
{
  Dali::Ui::FlexLayout chips = Dali::Ui::FlexLayout::New();
  chips.SetDirection(Dali::Ui::FlexDirection::ROW);
  chips.SetWrap(Dali::Ui::FlexWrap::WRAP);
  chips.SetJustifyContent(Dali::Ui::FlexJustify::FLEX_START);
  chips.SetAlignItems(Dali::Ui::FlexAlign::CENTER);
  chips.SetAlignContent(Dali::Ui::FlexAlign::FLEX_START);
  return chips;
}
```

Use typed getters when layout state affects application logic.

```cpp
bool IsWrappedRow(const Dali::Ui::FlexLayout& layout)
{
  return layout.GetDirection() == Dali::Ui::FlexDirection::ROW &&
         layout.GetWrap() == Dali::Ui::FlexWrap::WRAP;
}
```

## Copying Parameter Handles

`View::SetLayoutParams()` stores the `Dali::Ui::LayoutParams` handle. When multiple views need similar parameters, create a fresh handle with `New(other)` before changing per-view values.

```cpp
void ApplyCopiedAbsoluteParams(Dali::Ui::View parentView,
                               const Dali::Ui::AbsoluteLayoutParams& baseParams)
{
  Dali::Ui::AbsoluteLayoutParams params = Dali::Ui::AbsoluteLayoutParams::New(baseParams);
  params.SetX(48.0f);
  params.SetY(24.0f);

  parentView.SetLayoutParams(params);
}
```

The same pattern works for `Dali::Ui::FlexLayoutParams` when a child needs a flex-specific parameter handle.

```cpp
void ApplyCopiedFlexParams(Dali::Ui::View parentView,
                           const Dali::Ui::FlexLayoutParams& baseParams)
{
  Dali::Ui::FlexLayoutParams params = Dali::Ui::FlexLayoutParams::New(baseParams);
  parentView.SetLayoutParams(params);
}
```