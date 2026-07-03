---
title: Types
sidebar_label: Types
category: utilities
---

# Types

`Dali::Ui` utility types help dali-ui apps pass colors, shadows, callbacks, state values, and app-owned payloads without dropping down to raw actor property idioms.

## Table of Contents

- [View-Oriented Utility Values](#view-oriented-utility-values)
- [Configuring Shadows](#configuring-shadows)
- [Move-Only Callbacks](#move-only-callbacks)
- [State and Payload Types](#state-and-payload-types)

## View-Oriented Utility Values

Use these types as small, typed values around your `Dali::Ui::View` code. `Dali::Ui::UiColor` represents a color value, while `Dali::Ui::Shadow` groups the visual shadow parameters that a View-facing API can consume.

```cpp
#include <dali-ui-foundation/public-api/types/shadow.h>
#include <dali-ui-foundation/public-api/types/ui-color.h>

Dali::Ui::Shadow MakeCardShadow()
{
  Dali::Ui::Shadow shadow;

  shadow.SetBlurRadius(18.0f)
        .SetOffset(Dali::Vector2(0.0f, 4.0f))
        .SetExtents(Dali::Vector2(8.0f, 8.0f))
        .SetColor(Dali::Ui::UiColor(0x000000, 0.28f));

  return shadow;
}
```

The `Dali::Ui::Shadow` setters return `Dali::Ui::Shadow&`, so a dali-ui app can configure the value fluently before assigning it to the View API that owns the final presentation.

## Configuring Shadows

`Dali::Ui::Shadow` stores a blur radius, offset, color, extents, and cutout policy. The shadow follows the View bounds and corner properties, so the cutout policy is the important part when the View has rounded corners or when the center area should be removed from the shadow visual.

```cpp
#include <dali-ui-foundation/public-api/types/shadow.h>

Dali::Ui::Shadow MakeRoundedCardShadow()
{
  Dali::Ui::Shadow shadow;

  shadow.SetBlurRadius(24.0f)
        .SetOffset(Dali::Vector2(0.0f, 10.0f))
        .SetExtents(Dali::Vector2(12.0f, 12.0f))
        .SetColor(Dali::Ui::UiColor(0x000000, 0.20f))
        .SetCutoutPolicy(Dali::Ui::CutoutPolicy::CUTOUT_VIEW_WITH_CORNER_RADIUS);

  return shadow;
}
```

Use typed getters when you need to inspect or copy a configured `Dali::Ui::Shadow`.

```cpp
#include <dali-ui-foundation/public-api/types/shadow.h>

bool HasVisibleBlur(const Dali::Ui::Shadow& shadow)
{
  return shadow.GetBlurRadius() > 0.0f;
}

Dali::Ui::Shadow MakeLiftedShadow(const Dali::Ui::Shadow& baseShadow)
{
  Dali::Ui::Shadow lifted;

  lifted.SetColor(baseShadow.GetColor())
        .SetCutoutPolicy(baseShadow.GetCutoutPolicy())
        .SetExtents(baseShadow.GetExtents())
        .SetOffset(Dali::Vector2(baseShadow.GetOffset().x, baseShadow.GetOffset().y + 4.0f))
        .SetBlurRadius(baseShadow.GetBlurRadius() + 6.0f);

  return lifted;
}
```

Use `Dali::Ui::Shadow::None()` when the app needs a value that explicitly represents no shadow. Do not read or modify properties on that returned no-op value.

```cpp
#include <dali-ui-foundation/public-api/types/shadow.h>

Dali::Ui::Shadow MakeDisabledShadow()
{
  return Dali::Ui::Shadow::None();
}
```

## Move-Only Callbacks

`Dali::Ui::Callback` is a typed, move-only wrapper for free functions or member functions. Choose the template signature to match the callback you need, create it with `Dali::Ui::Callback<...>::New`, check it with `operator bool`, and call it with `Invoke`.

```cpp
#include <dali-ui-foundation/public-api/types/callback.h>

namespace
{
void ApplySelection(int index)
{
  // Update app selection state here.
}
}

void RunSelectionCallback()
{
  auto callback = Dali::Ui::Callback<void(int)>::New(&ApplySelection);

  if(callback)
  {
    callback.Invoke(3);
  }
}
```

For member functions, pass the object pointer and member function pointer to `New`.

```cpp
#include <dali-ui-foundation/public-api/types/callback.h>

class PanelController
{
public:
  void Refresh()
  {
    // Rebuild visible panel state here.
  }

  Dali::Ui::Callback<void()> MakeRefreshCallback()
  {
    return Dali::Ui::Callback<void()>::New(this, &PanelController::Refresh);
  }
};

void RunRefresh(PanelController& controller)
{
  auto callback = controller.MakeRefreshCallback();

  if(callback)
  {
    callback.Invoke();
  }
}
```

Callbacks can also return values. Use a non-void signature such as `Dali::Ui::Callback<bool(int)>` and store the return value from `Invoke`.

```cpp
#include <dali-ui-foundation/public-api/types/callback.h>

namespace
{
bool IsValidPage(int page)
{
  return page >= 0;
}
}

bool CheckPage()
{
  auto callback = Dali::Ui::Callback<bool(int)>::New(&IsValidPage);

  return callback ? callback.Invoke(2) : false;
}
```

## State and Payload Types

`Dali::Ui::ViewState` is the dali-ui value type for View state information, and `Dali::Ui::UniqueAny` is a move-only holder for app-owned typed payloads. They are useful at View boundaries where application code needs to carry state or extra data without using raw actor property access.

```cpp
#include <dali-ui-foundation/public-api/types/unique-any.h>
#include <dali-ui-foundation/public-api/types/view-state.h>

struct SelectionPayload
{
  int selectedIndex;
};

struct ViewRecord
{
  Dali::Ui::ViewState currentState;
  Dali::Ui::UniqueAny attachment;
};

ViewRecord MakeInitialRecord()
{
  ViewRecord record;
  record.attachment = Dali::Ui::UniqueAny(SelectionPayload{0});
  return record;
}
```

Keep payload types stable and app-owned. A namespace-scope payload type is a better fit for `Dali::Ui::UniqueAny` than a local type when the value may cross translation-unit boundaries.