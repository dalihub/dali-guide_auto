---
title: Gradient
sidebar_label: Gradient
category: images-visuals
---

# Gradient

Use `Dali::Ui::Gradient` types to author color ramps for dali-ui text and gradient visuals. Create a linear, radial, or conic gradient, add `StopNode` color stops, and provide the authored data to the dali-ui API that consumes it, such as `Dali::Ui::Label::SetTextGradient()` or the typed setters on `Dali::Ui::GradientVisual`.

## Table of Contents

- [Author a Linear Gradient](#author-a-linear-gradient)
- [Author Radial and Conic Gradients](#author-radial-and-conic-gradients)
- [Build and Inspect Stop Nodes](#build-and-inspect-stop-nodes)
- [Control Units, Spread, and Start Offset](#control-units-spread-and-start-offset)
- [Read a Gradient Through `Base`](#read-a-gradient-through-base)
- [Represent No Gradient](#represent-no-gradient)

## Author a Linear Gradient

`Dali::Ui::Gradient::Linear` is the usual choice for left-to-right, top-to-bottom, or diagonal color transitions. In a dali-ui app, keep this as an authored value near the `Dali::Ui::View` or control configuration code, then provide it to the consuming API.

Use `SetStartAndEndPosition()` for the direction, and `SetStopNodes()` for the color ramp.

```cpp
#include <dali-ui-foundation/public-api/gradient/linear-gradient.h>
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali/public-api/math/vector2.h>

Dali::Ui::Gradient::Linear CreateHeaderGradient()
{
  Dali::Ui::Gradient::Linear gradient;

  gradient.SetStartAndEndPosition(
    Dali::Vector2(-0.5f, 0.0f),
    Dali::Vector2(0.5f, 0.0f));

  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0x2563EB)),
    Dali::Ui::Gradient::StopNode(0.45f, Dali::Ui::UiColor(0x14B8A6)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0xF97316)),
  });

  return gradient;
}
```

With `Dali::Ui::Gradient::Units::OBJECT_BOUNDING_BOX`, normalized coordinates use the selected target bounds: `Dali::Vector2(-0.5f, -0.5f)` is the top-left, and `Dali::Vector2(0.5f, 0.5f)` is the bottom-right.

## Author Radial and Conic Gradients

Use `Dali::Ui::Gradient::Radial` when colors should expand from a center point. Use `Dali::Ui::Gradient::Conic` when colors should rotate around a center point.

`Radial::SetCenterAndRadius()` stores the center and radius. `Conic::SetCenterAndStartAngle()` stores the center and starting angle.

```cpp
#include <dali-ui-foundation/public-api/gradient/radial-gradient.h>
#include <dali-ui-foundation/public-api/gradient/conic-gradient.h>
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali/public-api/math/radian.h>
#include <dali/public-api/math/vector2.h>

Dali::Ui::Gradient::Radial CreateBadgeGradient()
{
  Dali::Ui::Gradient::Radial gradient;

  gradient.SetCenterAndRadius(Dali::Vector2(0.0f, 0.0f), 0.5f);
  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0xFFFFFF)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0x2563EB)),
  });

  return gradient;
}

Dali::Ui::Gradient::Conic CreateProgressGradient()
{
  Dali::Ui::Gradient::Conic gradient;

  gradient.SetCenterAndStartAngle(Dali::Vector2(0.0f, 0.0f), Dali::Radian(0.0f));
  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0x22C55E)),
    Dali::Ui::Gradient::StopNode(0.5f, Dali::Ui::UiColor(0xEAB308)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0xEF4444)),
  });

  return gradient;
}
```

## Build and Inspect Stop Nodes

`Dali::Ui::Gradient::StopNode` stores one color at one offset. Construct it directly with an offset and `Dali::Ui::UiColor`, or adjust it later with `SetOffset()` and `SetColor()`.

Offsets are authored as `float` values. `Dali::Ui::Gradient::Base` stores the stops you provide; use `GetStopNodes()` when application code needs to inspect or reuse them.

```cpp
#include <dali-ui-foundation/public-api/gradient/linear-gradient.h>
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali/public-api/common/dali-vector.h>
#include <dali/public-api/math/vector2.h>

Dali::Ui::Gradient::Linear CreateAdjustedGradient()
{
  Dali::Ui::Gradient::StopNode highlight(
    0.5f,
    Dali::Ui::UiColor(0x14B8A6));

  highlight.SetOffset(0.48f)
           .SetColor(Dali::Ui::UiColor(0x06B6D4));

  Dali::Ui::Gradient::Linear gradient;
  gradient.SetStartAndEndPosition(
    Dali::Vector2(-0.5f, 0.0f),
    Dali::Vector2(0.5f, 0.0f));

  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0x1D4ED8)),
    highlight,
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0xF97316)),
  });

  return gradient;
}

float ReadFirstStopOffset(const Dali::Ui::Gradient::Base& gradient)
{
  Dali::Vector<Dali::Ui::Gradient::StopNode> stops = gradient.GetStopNodes();

  if(stops.Count() == 0u)
  {
    return 0.0f;
  }

  return stops[0].GetOffset();
}
```

## Control Units, Spread, and Start Offset

`Dali::Ui::Gradient::Base` stores the common authored properties shared by `Linear`, `Radial`, and `Conic`.

Use `SetUnits()` to select the coordinate system. Use `SetSpreadMethod()` to describe how the gradient fills outside its authored range. Use `SetStartOffset()` to store an offset into the gradient ramp.

```cpp
#include <dali-ui-foundation/public-api/gradient/linear-gradient.h>
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali/public-api/math/vector2.h>

Dali::Ui::Gradient::Linear CreateRepeatingStripeGradient()
{
  Dali::Ui::Gradient::Linear gradient;

  gradient.SetStartAndEndPosition(
    Dali::Vector2(-0.35f, 0.0f),
    Dali::Vector2(0.35f, 0.0f));

  gradient.SetUnits(Dali::Ui::Gradient::Units::OBJECT_BOUNDING_BOX);
  gradient.SetSpreadMethod(Dali::Ui::Gradient::SpreadMethod::REPEAT);
  gradient.SetStartOffset(0.25f);

  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0x0F172A)),
    Dali::Ui::Gradient::StopNode(0.5f, Dali::Ui::UiColor(0x38BDF8)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0x0F172A)),
  });

  return gradient;
}

void CopyGradientPolicy(
  Dali::Ui::Gradient::Base& target,
  const Dali::Ui::Gradient::Base& source)
{
  target.SetUnits(source.GetUnits());
  target.SetSpreadMethod(source.GetSpreadMethod());
  target.SetStartOffset(source.GetStartOffset());
}
```

`Dali::Ui::Gradient::SpreadMethod::PAD` extends terminal colors, `Dali::Ui::Gradient::SpreadMethod::REFLECT` mirrors the ramp, and `Dali::Ui::Gradient::SpreadMethod::REPEAT` repeats it.

## Read a Gradient Through `Base`

`Dali::Ui::Gradient::Base` is the common value type for authored gradients. It can hold a linear, radial, conic, or none gradient. Use `GetType()` before reading type-specific data, then use `Linear::DownCast()`, `Radial::DownCast()`, or `Conic::DownCast()`.

```cpp
#include <dali-ui-foundation/public-api/gradient/linear-gradient.h>
#include <dali-ui-foundation/public-api/gradient/radial-gradient.h>
#include <dali/public-api/math/vector2.h>

Dali::Vector2 ReadLinearEndPosition(const Dali::Ui::Gradient::Base& authoredGradient)
{
  if(authoredGradient.GetType() != Dali::Ui::Gradient::Type::LINEAR)
  {
    return Dali::Vector2::ZERO;
  }

  Dali::Ui::Gradient::Linear linear =
    Dali::Ui::Gradient::Linear::DownCast(authoredGradient);

  return linear.GetEndPosition();
}

float ReadRadialRadius(const Dali::Ui::Gradient::Base& authoredGradient)
{
  if(authoredGradient.GetType() != Dali::Ui::Gradient::Type::RADIAL)
  {
    return 0.0f;
  }

  Dali::Ui::Gradient::Radial radial =
    Dali::Ui::Gradient::Radial::DownCast(authoredGradient);

  return radial.GetRadius();
}
```

`DownCast()` returns a deep-copied typed value when the source type matches. If the source type does not match, the returned value has `Dali::Ui::Gradient::Type::NONE`.

## Represent No Gradient

Use `Dali::Ui::Gradient::Base::None()` when your app needs to represent the absence of an authored gradient. For example, `Dali::Ui::Label::SetTextGradient()` accepts this value to remove an authored gradient and restore normal single-color text rendering.

```cpp
#include <dali-ui-foundation/public-api/gradient/gradient-base.h>

const Dali::Ui::Gradient::Base& GetNoGradientValue()
{
  return Dali::Ui::Gradient::Base::None();
}

bool HasAuthoredGradient(const Dali::Ui::Gradient::Base& gradient)
{
  return gradient.GetType() != Dali::Ui::Gradient::Type::NONE;
}
```
