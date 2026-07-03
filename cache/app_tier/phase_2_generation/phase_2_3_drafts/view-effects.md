---
title: View Effects
sidebar_label: View Effects
category: images-visuals
---

# View Effects

View effects add pressed, focus, disabled, corner, recoil, and shadow feedback to `Dali::Ui::View` based UI.

## Table of Contents

- [State Feedback with OverlayEffect](#state-feedback-with-overlayeffect)
- [Custom Overlay Shape and Color](#custom-overlay-shape-and-color)
- [Effect Targets and Recoil Scope](#effect-targets-and-recoil-scope)
- [Disabling and Inspecting StateEffect](#disabling-and-inspecting-stateeffect)
- [ShadowStack for Layered View Shadows](#shadowstack-for-layered-view-shadows)

## State Feedback with OverlayEffect

`Dali::Ui::OverlayEffect` is a `Dali::Ui::StateEffect` implementation that shows a dim overlay while a `Dali::Ui::View` is pressed or focus-indicated. In a dali-ui app, attach it directly to the `View` that owns the interaction state.

Use `Dali::Ui::OverlayEffect::Plain()` for a general rectangular or rounded card whose overlay should follow the target `View` corner radius. Use `Dali::Ui::OverlayEffect::Round()` when the effect itself should use a relative `0.5` corner radius. Use `Dali::Ui::OverlayEffect::ListItem()` when list-item style recoil should apply to the target view's direct children.

```cpp
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali-ui-foundation/public-api/views/view.h>

Dali::Ui::View CreatePlainEffectTile()
{
  Dali::Ui::View tile = Dali::Ui::View::New();
  tile.SetRequestedWidth(160.0f);
  tile.SetRequestedHeight(96.0f);
  tile.SetCornerRadius(14.0f);

  tile.AsInteractive();
  tile.SetStateEffect(Dali::Ui::OverlayEffect::Plain());

  return tile;
}

Dali::Ui::View CreateRoundEffectTile()
{
  Dali::Ui::View tile = Dali::Ui::View::New();
  tile.SetRequestedWidth(96.0f);
  tile.SetRequestedHeight(96.0f);

  tile.AsInteractive();
  tile.SetStateEffect(Dali::Ui::OverlayEffect::Round());

  return tile;
}
```

`Dali::Ui::OverlayEffect::Plain()` follows the target `View` corner radius at runtime. This keeps pressed and focus feedback aligned with the visual shape you set using typed `View` APIs such as `SetCornerRadius()` and `SetCornerRadiusPolicy()`.

## Custom Overlay Shape and Color

Create a custom `Dali::Ui::OverlayEffect` with `Dali::Ui::OverlayEffect::Builder`, or start from a preset by calling `Dali::Ui::OverlayEffect::Configure()`. Builder setters are typed: use `SetOverlayColor()`, `SetCornerRadius()`, `SetCornerRadiusPolicy()`, `SetCornerRadiusPolicyRelative()`, `SetUseTargetCornerRadius()`, and `SetRecoilScope()` instead of property index based access.

`Dali::Ui::OverlayEffect::Builder::Build()` consumes the builder. Call it on a temporary builder, or move an lvalue builder before building.

```cpp
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali-ui-foundation/public-api/views/view-types.h>
#include <utility>

Dali::Ui::OverlayEffect CreateStrongPressedOverlay()
{
  return Dali::Ui::OverlayEffect::Plain()
    .Configure()
    .SetOverlayColor(Dali::Ui::UiColor(0x000000, 0.28f))
    .SetCornerRadius(18.0f)
    .SetCornerRadiusPolicy(Dali::Ui::CornerRadiusPolicy::ABSOLUTE)
    .Build();
}

Dali::Ui::OverlayEffect CreateRelativePillOverlay()
{
  Dali::Ui::OverlayEffect::Builder builder;
  builder.SetOverlayColor(Dali::Ui::UiColor(0x000000, 0.16f));
  builder.SetCornerRadiusPolicyRelative();
  builder.SetCornerRadius(0.5f);

  return std::move(builder).Build();
}
```

Calling `SetCornerRadius()` or `SetCornerRadiusPolicy()` configures explicit overlay corner values and disables target-corner following. If you want to return to target-corner following after customizing explicit radius values, call `SetUseTargetCornerRadius(true)`.

```cpp
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>

Dali::Ui::OverlayEffect RestoreTargetCornerFollowing()
{
  Dali::Ui::OverlayEffect explicitCorner =
    Dali::Ui::OverlayEffect::Plain()
      .Configure()
      .SetCornerRadius(12.0f)
      .Build();

  return explicitCorner.Configure()
    .SetUseTargetCornerRadius(true)
    .Build();
}
```

Use the typed getters to inspect an effect configuration before assigning it.

```cpp
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali/public-api/math/vector4.h>

struct OverlayEffectSnapshot
{
  Dali::Ui::UiColor              color;
  Dali::Vector4                  cornerRadius;
  Dali::Ui::CornerRadiusPolicy   cornerRadiusPolicy;
  Dali::Ui::RecoilScope          recoilScope;
  bool                           usesTargetCornerRadius;
};

OverlayEffectSnapshot SnapshotOverlayEffect(const Dali::Ui::OverlayEffect& effect)
{
  return OverlayEffectSnapshot{
    effect.GetOverlayColor(),
    effect.GetCornerRadius(),
    effect.GetCornerRadiusPolicy(),
    effect.GetRecoilScope(),
    effect.IsUsingTargetCornerRadius()};
}
```

## Effect Targets and Recoil Scope

A `Dali::Ui::View` can own the interaction state while another descendant `View` receives the visual state effect. Set that target with `View::SetStateEffectTarget()`. If no target is set, `View::GetStateEffectTarget()` returns the owner view.

```cpp
#include <dali-ui-foundation/public-api/types/ui-color.h>
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali-ui-foundation/public-api/views/view.h>

Dali::Ui::View CreatePaddedPressTarget()
{
  Dali::Ui::View owner = Dali::Ui::View::New();
  owner.SetRequestedWidth(180.0f);
  owner.SetRequestedHeight(120.0f);
  owner.AsInteractive();

  Dali::Ui::View visualTarget = Dali::Ui::View::New();
  visualTarget.SetRequestedWidth(132.0f);
  visualTarget.SetRequestedHeight(72.0f);
  visualTarget.SetCornerRadius(16.0f);
  visualTarget.SetBackgroundColor(Dali::Ui::UiColor(0x2B6CB0));

  owner.Add(visualTarget);
  owner.SetStateEffectTarget(visualTarget);
  owner.SetStateEffect(
    Dali::Ui::OverlayEffect::Plain()
      .Configure()
      .SetOverlayColor(Dali::Ui::UiColor(0x000000, 0.24f))
      .Build());

  return owner;
}
```

`Dali::Ui::RecoilScope` controls where pressed-state recoil is applied. `Dali::Ui::RecoilScope::OVERLAY_TARGET` applies recoil to the resolved overlay target. `Dali::Ui::RecoilScope::OVERLAY_TARGET_CHILDREN` applies recoil to the target view's direct children when it has one to three direct children; otherwise child recoil is skipped.

```cpp
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali-ui-foundation/public-api/views/view.h>

void ApplyListItemFeedback(Dali::Ui::View row)
{
  row.AsInteractive();
  row.SetStateEffect(Dali::Ui::OverlayEffect::ListItem());
}

void ApplyChildRecoilWithCustomOverlay(Dali::Ui::View row)
{
  row.AsInteractive();
  row.SetStateEffect(
    Dali::Ui::OverlayEffect::Plain()
      .Configure()
      .SetRecoilScope(Dali::Ui::RecoilScope::OVERLAY_TARGET_CHILDREN)
      .Build());
}
```

## Disabling and Inspecting StateEffect

`Dali::Ui::StateEffect` is the base handle for view effects that react to `View` state changes. Use `Dali::Ui::StateEffect::None()` to explicitly disable state effects on a `View`. This is different from leaving the view unconfigured, because an explicitly assigned `None()` effect takes priority over the default effect applied to interactive views.

```cpp
#include <dali-ui-foundation/public-api/views/effects/state-effect.h>
#include <dali-ui-foundation/public-api/views/view.h>

void DisablePressedFeedback(Dali::Ui::View view)
{
  view.SetStateEffect(Dali::Ui::StateEffect::None());
  view.AsInteractive();
}

bool IsNoOpEffect(Dali::Ui::StateEffect effect)
{
  return effect.IsNone();
}
```

Use `Dali::Ui::StateEffect::DefaultForInteractive()` when app code needs to read the current default effect for views that become interactive. Use it after the dali-ui configuration has been applied.

```cpp
#include <dali-ui-foundation/public-api/views/effects/state-effect.h>

bool DefaultInteractiveEffectIsDisabled()
{
  Dali::Ui::StateEffect defaultEffect =
    Dali::Ui::StateEffect::DefaultForInteractive();

  return defaultEffect.IsNone();
}
```

`Dali::Ui::OverlayEffect::DownCast()` and `Dali::Ui::StateEffect::DownCast()` are available when code receives a general handle and needs a more specific effect handle.

```cpp
#include <dali-ui-foundation/public-api/views/effects/overlay-effect.h>
#include <dali-ui-foundation/public-api/views/effects/state-effect.h>

Dali::Ui::OverlayEffect AsOverlayEffect(Dali::Ui::StateEffect effect)
{
  return Dali::Ui::OverlayEffect::DownCast(effect);
}

Dali::Ui::StateEffect AsStateEffect(Dali::Ui::OverlayEffect effect)
{
  return Dali::Ui::StateEffect::DownCast(effect);
}
```

## ShadowStack for Layered View Shadows

`Dali::Ui::ShadowStack` describes an ordered stack of view shadows. Apply it through `View::SetShadow()` when one shadow is not enough for the visual design. A stack replaces the view's previous shadow set.

Use the initializer-list constructor when you already have shadow values, and use `Dali::Ui::ShadowStack::Add()` when building a stack incrementally. `Dali::Ui::ShadowStack::Clear()` removes all shadows from the stack before applying or rebuilding it.

```cpp
#include <dali-ui-foundation/public-api/types/shadow.h>
#include <dali-ui-foundation/public-api/views/effects/shadow-stack.h>
#include <dali-ui-foundation/public-api/views/view.h>

void ApplyLayeredShadow(
  Dali::Ui::View          card,
  const Dali::Ui::Shadow& ambientShadow,
  const Dali::Ui::Shadow& keyShadow)
{
  Dali::Ui::ShadowStack shadows{ambientShadow};
  shadows.Add(keyShadow);

  card.SetShadow(shadows);
}

void ClearLayeredShadow(Dali::Ui::View card)
{
  Dali::Ui::ShadowStack shadows;
  shadows.Clear();

  card.SetShadow(shadows);
}
```

A `Dali::Ui::ShadowStack` is ordered: each call to `Add()` appends to the end of the stack. This lets a `View` combine soft ambient depth and a stronger directional shadow while still using the `View` as the app-facing object.