---
title: Animation
sidebar_label: Animation
category: animation-motion
---

# Animation

Animate `Dali::Ui::View` objects with dali-ui typed animation APIs, then control playback through `Dali::Animation`.

## Table of Contents

- [View-First Animations](#view-first-animations)
- [Reusable Animation Specs](#reusable-animation-specs)
- [Timing, Delay, and Easing](#timing-delay-and-easing)
- [Playback Control](#playback-control)
- [Relative Motion and Visual Feedback](#relative-motion-and-visual-feedback)

## View-First Animations

For application code, start from a `Dali::Ui::View` and call `Dali::Ui::View::Animate`. This returns a `Dali::Ui::ViewAnimationBridge`, a typed bridge that adds animation entries to a `Dali::Animation`.

The bridge owns the app-facing animation vocabulary for `Dali::Ui::View` properties such as opacity, position, scale, size, shadow, and border values. Inherited transform properties are still DALi actor properties internally, so names such as `Dali::Actor::Property::OPACITY`, `Dali::Actor::Property::POSITION`, and `Dali::Actor::Property::SCALE` remain the property-owner names, but application code should prefer the typed bridge methods.

```cpp
void FadeOutAndMove(Dali::Ui::View panel)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);

  panel.Animate(animation)
    .Opacity(0.0f, Dali::Ui::Duration(0.20f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .PositionY(48.0f, Dali::Ui::Duration(0.30f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT));

  animation.Play();
}
```

Use `Dali::Animation::New(0.0f)` when the typed entries define the effective duration. The bridge extends the animation duration when a chained entry needs more time.

```cpp
void EmphasizeCard(Dali::Ui::View card)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);

  card.Animate(animation)
    .ScaleX(1.04f, Dali::Ui::Duration(0.12f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .ScaleY(1.04f, Dali::Ui::Duration(0.12f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .Opacity(0.92f, Dali::Ui::Duration(0.12f));

  animation.Play();
}
```

## Reusable Animation Specs

Use `Dali::Ui::ViewAnimationSpec` when several views should receive the same animation recipe. Create it with `Dali::Ui::View::NewAnimationSpec`, add typed entries, then apply it to a `Dali::Animation` and target `Dali::Ui::View` with `Dali::Ui::ViewAnimationSpec::ApplyTo`.

```cpp
Dali::Ui::ViewAnimationSpec CreateFadeInSpec()
{
  return Dali::Ui::View::NewAnimationSpec()
    .Opacity(1.0f, Dali::Ui::Duration(0.25f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT))
    .ScaleX(1.0f, Dali::Ui::Duration(0.25f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT))
    .ScaleY(1.0f, Dali::Ui::Duration(0.25f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT));
}

void PlayFadeIn(Dali::Ui::View view)
{
  Dali::Ui::ViewAnimationSpec spec = CreateFadeInSpec();
  Dali::Animation animation = Dali::Animation::New(0.0f);

  spec.ApplyTo(animation, view);
  animation.Play();
}
```

A spec is useful for state transitions because it separates "what should animate" from "which view is receiving it".

```cpp
void ApplyEnterTransition(Dali::Ui::View contentView)
{
  Dali::Ui::ViewAnimationSpec enterSpec = Dali::Ui::View::NewAnimationSpec()
    .PositionY(0.0f, Dali::Ui::Duration(0.32f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .Opacity(1.0f, Dali::Ui::Duration(0.18f));

  Dali::Animation animation = Dali::Animation::New(0.0f);
  enterSpec.ApplyTo(animation, contentView);
  animation.Play();
}
```

## Timing, Delay, and Easing

`Dali::Ui::Duration` is the dali-ui duration type used by `Dali::Ui::ViewAnimationBridge` and `Dali::Ui::ViewAnimationSpec`. Pass it as seconds with `Dali::Ui::Duration(seconds)`. The optional delay argument lets a single animation coordinate multiple entries without creating separate timelines.

```cpp
void StaggerViewEntrance(Dali::Ui::View first, Dali::Ui::View second)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);

  first.Animate(animation)
    .Opacity(1.0f, Dali::Ui::Duration(0.18f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT))
    .PositionY(0.0f, Dali::Ui::Duration(0.26f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT));

  second.Animate(animation)
    .Opacity(1.0f, Dali::Ui::Duration(0.18f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT), Dali::Ui::Duration(0.06f))
    .PositionY(0.0f, Dali::Ui::Duration(0.26f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT), Dali::Ui::Duration(0.06f));

  animation.Play();
}
```

For repeated timing behavior, set a default easing function on `Dali::Animation` with `Dali::Animation::SetDefaultAlphaFunction`. Individual typed entries can still pass their own `Dali::AlphaFunction`.

```cpp
void UseAnimationDefaultEasing(Dali::Ui::View view)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);
  animation.SetDefaultAlphaFunction(Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT));

  view.Animate(animation)
    .Opacity(1.0f, Dali::Ui::Duration(0.20f))
    .ScaleX(1.0f, Dali::Ui::Duration(0.24f))
    .ScaleY(1.0f, Dali::Ui::Duration(0.24f));

  animation.Play();
}
```

## Playback Control

`Dali::Animation` is the timeline handle. Keep it when a screen or component needs to pause, stop, restart, inspect state, change speed, or loop.

```cpp
class PanelMotion
{
public:
  void Build(Dali::Ui::View panel)
  {
    mAnimation = Dali::Animation::New(0.0f);
    mAnimation.SetEndAction(Dali::Animation::BAKE);
    mAnimation.SetDisconnectAction(Dali::Animation::BAKE_FINAL);

    panel.Animate(mAnimation)
      .Opacity(1.0f, Dali::Ui::Duration(0.25f))
      .PositionY(0.0f, Dali::Ui::Duration(0.25f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT));
  }

  void Play()
  {
    mAnimation.Play();
  }

  void Pause()
  {
    if(mAnimation.GetState() == Dali::Animation::PLAYING)
    {
      mAnimation.Pause();
    }
  }

  void Stop()
  {
    mAnimation.Stop();
  }

private:
  Dali::Animation mAnimation;
};
```

Looping and speed are also controlled by the `Dali::Animation` handle.

```cpp
void PlayBreathingMotion(Dali::Ui::View view)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);
  animation.SetLooping(true);
  animation.SetLoopingMode(Dali::Animation::AUTO_REVERSE);
  animation.SetSpeedFactor(0.75f);

  view.Animate(animation)
    .ScaleX(1.03f, Dali::Ui::Duration(0.9f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT))
    .ScaleY(1.03f, Dali::Ui::Duration(0.9f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT));

  animation.Play();
}
```

## Relative Motion and Visual Feedback

Use `By` methods such as `Dali::Ui::ViewAnimationBridge::PositionYBy`, `Dali::Ui::ViewAnimationBridge::OpacityBy`, `Dali::Ui::ViewAnimationBridge::ScaleXBy`, and `Dali::Ui::ViewAnimationBridge::ScaleYBy` for relative changes. Relative entries are useful for interaction feedback because the target can be expressed as a delta from the view's current animated value.

```cpp
void NudgeDown(Dali::Ui::View view)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);

  view.Animate(animation)
    .PositionYBy(10.0f, Dali::Ui::Duration(0.14f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .OpacityBy(-0.08f, Dali::Ui::Duration(0.14f));

  animation.Play();
}
```

The same pattern works with reusable specs.

```cpp
Dali::Ui::ViewAnimationSpec CreatePressedSpec()
{
  return Dali::Ui::View::NewAnimationSpec()
    .ScaleXBy(-0.02f, Dali::Ui::Duration(0.08f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .ScaleYBy(-0.02f, Dali::Ui::Duration(0.08f), Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT))
    .OpacityBy(-0.10f, Dali::Ui::Duration(0.08f));
}

void PlayPressedFeedback(Dali::Ui::View pressedView)
{
  Dali::Animation animation = Dali::Animation::New(0.0f);
  Dali::Ui::ViewAnimationSpec pressedSpec = CreatePressedSpec();

  pressedSpec.ApplyTo(animation, pressedView);
  animation.Play();
}
```