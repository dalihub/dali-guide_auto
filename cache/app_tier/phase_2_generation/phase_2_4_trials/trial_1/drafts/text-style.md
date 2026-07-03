---
title: Text Style
sidebar_label: Text Style
category: styling-theme-config
---

# Text Style

Text style in dali-ui is configured with typed value objects for underline, line-through, shadow, outline, and bevel effects.

## Table of Contents

- [Style Values in a dali-ui View Tree](#style-values-in-a-dali-ui-view-tree)
- [Underline and Line-Through Decoration](#underline-and-line-through-decoration)
- [Shadow and Outline Effects](#shadow-and-outline-effects)
- [Bevel Effects](#bevel-effects)
- [Reading, Comparing, and Clearing Styles](#reading-comparing-and-clearing-styles)

## Style Values in a dali-ui View Tree

Text styling is represented by value-type objects in `Dali::Ui::Text`. In a dali-ui app, configure these objects with typed setters, then pass the configured value to a text control in your `Dali::Ui::View` tree. For example, `Dali::Ui::Label` provides typed methods such as `SetTextUnderline`, `SetTextShadow`, `SetTextOutline`, `SetTextLineThrough`, and `SetTextBevel`.

Each style object has its own focused API:

- `Dali::Ui::Text::Underline` controls underline color, thickness, type, dash length, and dash gap.
- `Dali::Ui::Text::LineThrough` controls line-through color and thickness.
- `Dali::Ui::Text::Shadow` controls shadow color, offset, and blur radius.
- `Dali::Ui::Text::Outline` controls outline color, offset, width, and blur radius.
- `Dali::Ui::Text::Bevel` controls bevel direction, intensity, light color, and shadow color.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

using namespace Dali;
using namespace Dali::Ui;

Text::Shadow CreateSubtleTextShadow()
{
  Text::Shadow shadow;
  shadow.SetColor(UiColor(0.0f, 0.0f, 0.0f, 0.35f));
  shadow.SetOffset(Vector2(2.0f, 2.0f));
  shadow.SetBlurRadius(1.5f);
  return shadow;
}

Text::Underline CreateAccentUnderline()
{
  Text::Underline underline;
  underline.SetColor(UiColor(0.0f, 0.45f, 1.0f, 1.0f));
  underline.SetThickness(2.0f);
  underline.SetType(Text::Underline::Type::SOLID);
  return underline;
}
```

## Underline and Line-Through Decoration

Use `Dali::Ui::Text::Underline` when text needs underline decoration. `Dali::Ui::Text::Underline::SetType` accepts `Dali::Ui::Text::Underline::Type`; dash length and dash gap are used when the type is `Dali::Ui::Text::Underline::Type::DASHED`.

Use `Dali::Ui::Text::LineThrough` for strike-through text. It has a smaller surface: `Dali::Ui::Text::LineThrough::SetColor` and `Dali::Ui::Text::LineThrough::SetThickness`.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

using namespace Dali;
using namespace Dali::Ui;

Text::Underline CreateDashedUnderline()
{
  Text::Underline underline;
  underline.SetColor(UiColor(0.0f, 0.53f, 1.0f, 1.0f));
  underline.SetThickness(2.0f);
  underline.SetType(Text::Underline::Type::DASHED);
  underline.SetDashLength(4.0f);
  underline.SetDashGap(4.0f);
  return underline;
}

Text::Underline CreateDoubleUnderline()
{
  Text::Underline underline;
  underline.SetColor(UiColor(0.8f, 0.1f, 0.7f, 1.0f));
  underline.SetThickness(1.5f);
  underline.SetType(Text::Underline::Type::DOUBLE);
  return underline;
}

Text::LineThrough CreateWarningLineThrough()
{
  Text::LineThrough lineThrough;
  lineThrough.SetColor(UiColor(1.0f, 0.0f, 0.2f, 1.0f));
  lineThrough.SetThickness(3.0f);
  return lineThrough;
}
```

## Shadow and Outline Effects

Use `Dali::Ui::Text::Shadow` for a text shadow. `Dali::Ui::Text::Shadow::SetOffset` takes a `Vector2` offset in pixels, and `Dali::Ui::Text::Shadow::SetBlurRadius` controls the blur radius in pixels.

Use `Dali::Ui::Text::Outline` to configure a text outline. `Dali::Ui::Text::Outline::SetWidth` controls outline width in pixels, while `Dali::Ui::Text::Outline::SetBlurRadius` softens the outline.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

using namespace Dali;
using namespace Dali::Ui;

Text::Shadow CreateRaisedShadow()
{
  Text::Shadow shadow;
  shadow.SetColor(UiColor(0.0f, 0.0f, 0.0f, 0.45f));
  shadow.SetOffset(Vector2(3.0f, 3.0f));
  shadow.SetBlurRadius(2.0f);
  return shadow;
}

Text::Outline CreateReadableOutline()
{
  Text::Outline outline;
  outline.SetColor(UiColor(0.0f, 0.2f, 0.8f, 1.0f));
  outline.SetOffset(Vector2(1.0f, 1.0f));
  outline.SetWidth(2.0f);
  outline.SetBlurRadius(1.0f);
  return outline;
}

Text::Outline CreateCrispOutline()
{
  Text::Outline outline;
  outline.SetColor(UiColor(1.0f, 1.0f, 1.0f, 1.0f));
  outline.SetWidth(1.0f);
  outline.SetBlurRadius(0.0f);
  return outline;
}
```

## Bevel Effects

`Dali::Ui::Text::Bevel` can create a raised or engraved-looking effect by combining a direction, intensity, light color, and shadow color. `Dali::Ui::Text::Bevel::SetDirection` sets the light direction vector, and `Dali::Ui::Text::Bevel::SetIntensity` controls how strong the bevel appears.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

using namespace Dali;
using namespace Dali::Ui;

Text::Bevel CreateEmbossedBevel()
{
  Text::Bevel bevel;
  bevel.SetDirection(Vector2(-1.0f, -1.0f));
  bevel.SetIntensity(2.0f);
  bevel.SetLightColor(UiColor(0.75f, 0.75f, 0.75f, 1.0f));
  bevel.SetShadowColor(UiColor(0.05f, 0.05f, 0.05f, 1.0f));
  return bevel;
}

Text::Bevel CreateEngravedBevel()
{
  Text::Bevel bevel;
  bevel.SetDirection(Vector2(-1.0f, -1.0f));
  bevel.SetIntensity(2.0f);
  bevel.SetLightColor(UiColor(0.05f, 0.05f, 0.05f, 1.0f));
  bevel.SetShadowColor(UiColor(0.75f, 0.75f, 0.75f, 1.0f));
  return bevel;
}
```

## Reading, Comparing, and Clearing Styles

Use typed getters such as `Dali::Ui::Text::Shadow::GetOffset`, `Dali::Ui::Text::Outline::GetWidth`, `Dali::Ui::Text::Underline::GetType`, and `Dali::Ui::Text::Bevel::GetIntensity` when you need to inspect a configured style.

Each style also provides comparison operators and a `None` value. Use `Dali::Ui::Text::Shadow::None`, `Dali::Ui::Text::Outline::None`, `Dali::Ui::Text::Underline::None`, `Dali::Ui::Text::LineThrough::None`, or `Dali::Ui::Text::Bevel::None` as the clear value for the matching style. Treat the returned `None` object as immutable.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

using namespace Dali;
using namespace Dali::Ui;

bool NeedsShadowUpdate(const Text::Shadow& currentShadow, const Text::Shadow& nextShadow)
{
  return currentShadow != nextShadow;
}

bool IsDashedUnderline(const Text::Underline& underline)
{
  return underline.GetType() == Text::Underline::Type::DASHED;
}

float GetOutlineWidth(const Text::Outline& outline)
{
  return outline.GetWidth();
}

Text::Shadow ClearShadowStyle()
{
  return Text::Shadow::None();
}

Text::Outline ClearOutlineStyle()
{
  return Text::Outline::None();
}

Text::Underline ClearUnderlineStyle()
{
  return Text::Underline::None();
}

Text::LineThrough ClearLineThroughStyle()
{
  return Text::LineThrough::None();
}

Text::Bevel ClearBevelStyle()
{
  return Text::Bevel::None();
}
```
