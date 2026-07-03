---
title: CanvasView
sidebar_label: CanvasView
category: views-components
---

# CanvasView

`Dali::Ui::CanvasView` is a dali-ui `Dali::Ui::View` for displaying vector drawables and lets an app control the canvas view box, rasterization mode, and whole-canvas visual effects.

## Table of Contents

- [Create a CanvasView](#create-a-canvasview)
- [Manage Drawables](#manage-drawables)
- [Control Rasterization](#control-rasterization)
- [Apply Canvas Effects](#apply-canvas-effects)
- [Work with Existing Handles](#work-with-existing-handles)

## Create a CanvasView

Create a canvas with `Dali::Ui::CanvasView::New()`, then set its logical coordinate space with `Dali::Ui::CanvasView::SetViewBox()`. The view box is the canvas coordinate size used by the vector content; the actual on-screen size is still controlled by the dali-ui view hierarchy and layout.

```cpp
#include <dali-ui-foundation/public-api/views/canvas/canvas-view.h>

Dali::Ui::CanvasView CreateIconCanvas()
{
  Dali::Ui::CanvasView canvas = Dali::Ui::CanvasView::New();

  canvas.SetViewBox(Dali::Vector2(360.0f, 240.0f));
  canvas.SetSynchronousLoading(true);
  canvas.SetRasterizationRequestManually(false);

  return canvas;
}
```

Use `Dali::Ui::CanvasView::GetViewBox()` when app code needs to align drawable coordinates with the current canvas coordinate space.

```cpp
Dali::Vector2 UpdateCanvasViewBox(Dali::Ui::CanvasView canvas, float width, float height)
{
  canvas.SetViewBox(Dali::Vector2(width, height));
  return canvas.GetViewBox();
}
```

The typed APIs are the preferred app-facing surface. The matching property keys are `Dali::Ui::CanvasView::Property::VIEW_BOX`, `Dali::Ui::CanvasView::Property::SYNCHRONOUS_LOADING`, and `Dali::Ui::CanvasView::Property::RASTERIZATION_REQUEST_MANUALLY`, but normal dali-ui app code should use `Dali::Ui::CanvasView::SetViewBox()`, `Dali::Ui::CanvasView::SetSynchronousLoading()`, and `Dali::Ui::CanvasView::SetRasterizationRequestManually()`.

## Manage Drawables

A `Dali::Ui::CanvasView` renders `Dali::CanvasRenderer::Drawable` objects. Add initialized drawables with `Dali::Ui::CanvasView::AddDrawable()`. The method returns `true` when the drawable was added.

```cpp
bool AddSceneDrawables(Dali::Ui::CanvasView canvas,
                       Dali::CanvasRenderer::Drawable& background,
                       Dali::CanvasRenderer::Drawable& foreground)
{
  const bool backgroundAdded = canvas.AddDrawable(background);
  const bool foregroundAdded = canvas.AddDrawable(foreground);

  if(backgroundAdded && foregroundAdded && canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }

  return backgroundAdded && foregroundAdded;
}
```

Use `Dali::Ui::CanvasView::RemoveDrawable()` when replacing a known drawable, and `Dali::Ui::CanvasView::RemoveAllDrawables()` when rebuilding the full canvas content.

```cpp
bool ReplaceDrawable(Dali::Ui::CanvasView canvas,
                     Dali::CanvasRenderer::Drawable& oldDrawable,
                     Dali::CanvasRenderer::Drawable& newDrawable)
{
  const bool removed = canvas.RemoveDrawable(oldDrawable);
  const bool added   = canvas.AddDrawable(newDrawable);

  if((removed || added) && canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }

  return removed && added;
}

bool ClearCanvas(Dali::Ui::CanvasView canvas)
{
  const bool removed = canvas.RemoveAllDrawables();

  if(removed && canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }

  return removed;
}
```

## Control Rasterization

`Dali::Ui::CanvasView::SetSynchronousLoading()` sets whether rasterization runs synchronously on the main thread or on a background thread. `Dali::Ui::CanvasView::IsSynchronousLoading()` reports the current mode.

```cpp
void ConfigureLoadingMode(Dali::Ui::CanvasView canvas, bool useSynchronousLoading)
{
  canvas.SetSynchronousLoading(useSynchronousLoading);

  const bool synchronous = canvas.IsSynchronousLoading();
  if(synchronous)
  {
    canvas.SetRasterizationRequestManually(false);
  }
}
```

For frequently changing vector content, use manual rasterization with `Dali::Ui::CanvasView::SetRasterizationRequestManually(true)`, update all drawables, then call `Dali::Ui::CanvasView::RequestRasterization()` once. When manual mode is disabled, `Dali::Ui::CanvasView` requests rasterization automatically when the canvas changes. You can still call `Dali::Ui::CanvasView::RequestRasterization()` to force a pass on the next processor cycle.

```cpp
void BeginBatchedCanvasUpdate(Dali::Ui::CanvasView canvas)
{
  canvas.SetRasterizationRequestManually(true);
}

void FinishBatchedCanvasUpdate(Dali::Ui::CanvasView canvas)
{
  if(canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }
}
```

## Apply Canvas Effects

`Dali::Ui::CanvasView` can apply a whole-canvas drop shadow with `Dali::Ui::CanvasView::SetDropShadow()`. The color is RGBA with channels from 0.0 to 1.0, and the offsets and blur radius are in pixels.

```cpp
void ApplyTooltipShadow(Dali::Ui::CanvasView canvas)
{
  canvas.SetEffectAutoPaddingEnabled(true);
  canvas.SetDropShadow(Dali::Vector4(0.0f, 0.0f, 0.0f, 0.5f),
                       0.0f,
                       6.0f,
                       10.0f);

  if(canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }
}
```

Use `Dali::Ui::CanvasView::HasDropShadow()` and `Dali::Ui::CanvasView::ClearDropShadow()` to query and clear the shadow state.

```cpp
bool DisableTooltipShadow(Dali::Ui::CanvasView canvas)
{
  if(canvas.HasDropShadow())
  {
    canvas.ClearDropShadow();

    if(canvas.IsRasterizationRequestManually())
    {
      canvas.RequestRasterization();
    }
  }

  return canvas.HasDropShadow();
}
```

A Gaussian blur is applied with `Dali::Ui::CanvasView::SetGaussianBlur()`. Drop shadow and Gaussian blur are mutually exclusive scene effects: setting one replaces the other.

```cpp
enum class CanvasEffect
{
  Shadow,
  Blur,
  None
};

void ApplyCanvasEffect(Dali::Ui::CanvasView canvas, CanvasEffect effect)
{
  switch(effect)
  {
    case CanvasEffect::Shadow:
    {
      canvas.SetDropShadow(Dali::Vector4(0.0f, 0.0f, 0.0f, 0.45f),
                           0.0f,
                           5.0f,
                           8.0f);
      break;
    }

    case CanvasEffect::Blur:
    {
      canvas.SetGaussianBlur(8.0f);
      break;
    }

    case CanvasEffect::None:
    {
      canvas.ClearDropShadow();
      canvas.ClearGaussianBlur();
      break;
    }
  }

  if(canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }
}
```

`Dali::Ui::CanvasView::SetEffectAutoPaddingEnabled()` controls whether the canvas adds extra effect space automatically. It is enabled by default, which avoids clipping shadows and blur at the canvas edges by rendering into a larger buffer and scaling the result back into the view. This can make the content appear slightly smaller. Use `Dali::Ui::CanvasView::IsEffectAutoPaddingEnabled()` to read the current setting.

```cpp
bool ToggleEffectAutoPadding(Dali::Ui::CanvasView canvas)
{
  const bool nextValue = !canvas.IsEffectAutoPaddingEnabled();
  canvas.SetEffectAutoPaddingEnabled(nextValue);

  if(canvas.IsRasterizationRequestManually())
  {
    canvas.RequestRasterization();
  }

  return canvas.IsEffectAutoPaddingEnabled();
}
```

## Work with Existing Handles

When app infrastructure stores a generic handle, recover the canvas-specific API with `Dali::Ui::CanvasView::DownCast()`. If the handle does not contain a `Dali::Ui::CanvasView`, the returned `Dali::Ui::CanvasView` is uninitialized.

```cpp
Dali::Ui::CanvasView AsCanvasView(Dali::BaseHandle handle)
{
  return Dali::Ui::CanvasView::DownCast(handle);
}
```

Copying a `Dali::Ui::CanvasView` copies the handle to the same underlying view, which is useful when passing the canvas between app components.

```cpp
Dali::Ui::CanvasView ConfigureSharedCanvas(Dali::Ui::CanvasView source)
{
  Dali::Ui::CanvasView canvas;
  canvas = source;

  canvas.SetViewBox(Dali::Vector2(480.0f, 320.0f));
  return canvas;
}
```
