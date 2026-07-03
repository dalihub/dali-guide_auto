---
title: Render Effects
sidebar_label: Render Effects
category: images-visuals
---

# Render Effects

Render effects let a `Dali::Ui::View` blur, mask, refresh, and animate off-screen visual output in a dali-ui application.

## Table of Contents

- [Attach and Control a Render Effect](#attach-and-control-a-render-effect)
- [Blur a View with GaussianBlurEffect](#blur-a-view-with-gaussianblureffect)
- [Blur the Background Behind a View](#blur-the-background-behind-a-view)
- [Mask a View with MaskEffect](#mask-a-view-with-maskeffect)
- [Refresh Cached Effects and Handle Completion](#refresh-cached-effects-and-handle-completion)
- [Animate Blur Strength and Opacity](#animate-blur-strength-and-opacity)

## Attach and Control a Render Effect

`Dali::Ui::RenderEffect` is the base handle for visual effects that are owned by a single `Dali::Ui::View`. Application code normally creates a concrete effect such as `Dali::Ui::GaussianBlurEffect`, `Dali::Ui::BackgroundBlurEffect`, or `Dali::Ui::MaskEffect`, then applies it to a view with the view render-effect API.

A view can have one render effect at a time. Setting a new effect clears the previous one, then initializes and activates the new effect; clearing the render effect deactivates it.

```cpp
class EffectPanel
{
public:
  void Apply(Dali::Ui::View panelView)
  {
    mBlur = Dali::Ui::GaussianBlurEffect::New(24u);
    mBlur.SetBlurDownscaleFactor(0.5f);
    mBlur.SetDitherNoiseStrength(0.08f);
    mBlur.SetBlurOnce(false);

    panelView.SetRenderEffect(mBlur);
  }

  void Suspend()
  {
    if(mBlur.IsActivated())
    {
      mBlur.Deactivate();
    }
  }

  void Resume()
  {
    if(!mBlur.IsActivated())
    {
      mBlur.Activate();
    }

    mBlur.Refresh();
  }

  void Clear(Dali::Ui::View panelView)
  {
    panelView.ClearRenderEffect();
  }

private:
  Dali::Ui::GaussianBlurEffect mBlur;
};
```

Use `Dali::Ui::RenderEffect::Activate()` when an already attached effect should render again, `Dali::Ui::RenderEffect::Deactivate()` when it should stop, `Dali::Ui::RenderEffect::Refresh()` when its cached output should be regenerated, and `Dali::Ui::RenderEffect::IsActivated()` to query the current activation state.

## Blur a View with GaussianBlurEffect

`Dali::Ui::GaussianBlurEffect` blurs the owner view and its children. It is useful for disabled panels, modal content transitions, or image previews where the view itself is the source image.

Create the effect with `Dali::Ui::GaussianBlurEffect::New(uint32_t blurRadius)`, then tune it with typed setters. The downscale factor is clamped to the supported range of `0.25f` to `1.0f`. Dither noise strength is clamped to `0.0f` to `1.0f`, where `0.0f` disables dithering noise.

```cpp
class ContentBlur
{
public:
  void Enable(Dali::Ui::View contentView)
  {
    constexpr uint32_t blurRadius = 32u;

    mEffect = Dali::Ui::GaussianBlurEffect::New(blurRadius);
    mEffect.SetBlurDownscaleFactor(0.25f);
    mEffect.SetDitherNoiseStrength(0.1f);
    mEffect.SetBlurOnce(false);

    contentView.SetRenderEffect(mEffect);
  }

  void SetExpandedBlur(bool expanded)
  {
    mEffect.SetBlurRadius(expanded ? 48u : 16u);
    mEffect.Refresh();
  }

  bool UsesSingleRender() const
  {
    return mEffect.GetBlurOnce();
  }

  uint32_t CurrentRadius() const
  {
    return mEffect.GetBlurRadius();
  }

private:
  Dali::Ui::GaussianBlurEffect mEffect;
};
```

The blur radius is the Gaussian kernel radius. Because the effect uses downscaling and kernel optimizations, visual changes occur in fixed increments. With a downscale factor of `0.25f`, the effective blur radius changes in steps of 8 pixels.

## Blur the Background Behind a View

`Dali::Ui::BackgroundBlurEffect` blurs the content behind the owner view instead of blurring the owner view's own children. This makes it suitable for translucent panels, sheets, and floating controls that should preserve readable foreground content while softening what is behind them.

Tree placement matters: the owner `Dali::Ui::View` defines where the background blur is sampled and displayed. If the default tree scope is not enough, use `Dali::Ui::BackgroundBlurEffect::SetSourceActor()` with a parent of the owner view and `Dali::Ui::BackgroundBlurEffect::SetStopperActor()` to limit where background rendering stops; keep those actor handles alive because the effect does not retain them.

```cpp
class FrostedPanel
{
public:
  void Apply(Dali::Ui::View panelView)
  {
    constexpr uint32_t blurRadius = 40u;

    mBackgroundBlur = Dali::Ui::BackgroundBlurEffect::New(blurRadius);
    mBackgroundBlur.SetBlurDownscaleFactor(0.25f);
    mBackgroundBlur.SetDitherNoiseStrength(0.12f);
    mBackgroundBlur.SetBlurOnce(false);

    panelView.SetRenderEffect(mBackgroundBlur);
  }

  void UseStaticBackdrop(bool staticBackdrop)
  {
    mBackgroundBlur.SetBlurOnce(staticBackdrop);
    mBackgroundBlur.Refresh();
  }

  void SetNoise(float strength)
  {
    mBackgroundBlur.SetDitherNoiseStrength(strength);
  }

  float Noise() const
  {
    return mBackgroundBlur.GetDitherNoiseStrength();
  }

private:
  Dali::Ui::BackgroundBlurEffect mBackgroundBlur;
};
```

Use `Dali::Ui::BackgroundBlurEffect::SetBlurOnce(true)` when the blurred background can be captured once. Use `Dali::Ui::BackgroundBlurEffect::SetBlurOnce(false)` when content behind the view changes continuously.

## Mask a View with MaskEffect

`Dali::Ui::MaskEffect` masks the owner `Dali::Ui::View` using another `Dali::Ui::View` as the mask source. The mask source can be interpreted through alpha or luminance by selecting a `Dali::Ui::MaskEffect::MaskMode`.

`Dali::Ui::MaskEffect::ALPHA` uses the mask source alpha channel. `Dali::Ui::MaskEffect::LUMINANCE` converts RGB to grayscale and uses that luminance as the mask value.

```cpp
class MaskedContent
{
public:
  void ApplyAlphaMask(Dali::Ui::View targetView, Dali::Ui::View maskView)
  {
    const Dali::Vector2 maskPosition(0.0f, 0.0f);
    const Dali::Vector2 maskScale(1.0f, 1.0f);

    mMask = Dali::Ui::MaskEffect::New(
      maskView,
      Dali::Ui::MaskEffect::ALPHA,
      maskPosition,
      maskScale);

    mMask.SetTargetMaskOnce(true);
    mMask.SetSourceMaskOnce(true);

    targetView.Add(maskView);
    targetView.SetRenderEffect(mMask);
  }

  void ApplyLuminanceMask(Dali::Ui::View targetView, Dali::Ui::View maskView)
  {
    mMask = Dali::Ui::MaskEffect::New(
      maskView,
      Dali::Ui::MaskEffect::LUMINANCE,
      Dali::Vector2(0.0f, 0.0f),
      Dali::Vector2(1.0f, 1.0f));

    mMask.SetTargetMaskOnce(false);
    mMask.SetSourceMaskOnce(false);

    targetView.Add(maskView);
    targetView.SetRenderEffect(mMask);
  }

  bool IsSourceCached() const
  {
    return mMask.GetSourceMaskOnce();
  }

private:
  Dali::Ui::MaskEffect mMask;
};
```

Use `Dali::Ui::MaskEffect::SetTargetMaskOnce(true)` when the masked target is static. Use `Dali::Ui::MaskEffect::SetSourceMaskOnce(true)` when the mask source is static. Keep either value `false` when that side changes every frame.

## Refresh Cached Effects and Handle Completion

When a blur effect is configured with `SetBlurOnce(true)`, it renders once and can notify the application when rendering has finished. Connect to `Dali::Ui::GaussianBlurEffect::FinishedSignal()` or `Dali::Ui::BackgroundBlurEffect::FinishedSignal()` before applying the effect, or before calling `Dali::Ui::RenderEffect::Refresh()` to rebuild a cached blur.

```cpp
class StaticBlurPanel
{
public:
  void Apply(Dali::Ui::View panelView)
  {
    mBlur = Dali::Ui::GaussianBlurEffect::New(20u);
    mBlur.SetBlurOnce(true);
    mBlur.FinishedSignal().Connect(this, &StaticBlurPanel::OnBlurFinished);

    panelView.SetRenderEffect(mBlur);
  }

  void RebuildCachedBlur()
  {
    mBlur.Refresh();
  }

private:
  void OnBlurFinished()
  {
    mBlurReady = true;
  }

private:
  Dali::Ui::GaussianBlurEffect mBlur;
  bool                         mBlurReady{false};
};
```

The same pattern works for `Dali::Ui::BackgroundBlurEffect::FinishedSignal()`:

```cpp
class StaticBackdrop
{
public:
  void Apply(Dali::Ui::View backdropView)
  {
    mEffect = Dali::Ui::BackgroundBlurEffect::New(36u);
    mEffect.SetBlurOnce(true);
    mEffect.FinishedSignal().Connect(this, &StaticBackdrop::OnBackdropReady);

    backdropView.SetRenderEffect(mEffect);
  }

  void RefreshBackdrop()
  {
    mEffect.Refresh();
  }

private:
  void OnBackdropReady()
  {
    mReady = true;
  }

private:
  Dali::Ui::BackgroundBlurEffect mEffect;
  bool                           mReady{false};
};
```

## Animate Blur Strength and Opacity

`Dali::Ui::GaussianBlurEffect` and `Dali::Ui::BackgroundBlurEffect` can add blur-specific animations to an existing `Dali::Animation`. Use `AddBlurStrengthAnimation()` to transition between clear and blurred sampling, and `AddBlurOpacityAnimation()` to transition the opacity of the blurred output.

Both methods take an animation, a `Dali::AlphaFunction`, a `Dali::TimePeriod`, and normalized start and end values in the range `0.0f` to `1.0f`. The effect must render every frame for these animations, so call `SetBlurOnce(false)` before adding blur strength or opacity animations.

```cpp
void AddGaussianBlurFadeIn(
  Dali::Ui::GaussianBlurEffect effect,
  Dali::Animation&             animation)
{
  effect.AddBlurStrengthAnimation(
    animation,
    Dali::AlphaFunction(Dali::AlphaFunction::EASE_IN_OUT),
    Dali::TimePeriod(0.0f, 0.25f),
    0.0f,
    1.0f);

  effect.AddBlurOpacityAnimation(
    animation,
    Dali::AlphaFunction(Dali::AlphaFunction::LINEAR),
    Dali::TimePeriod(0.0f, 0.25f),
    0.0f,
    1.0f);
}
```

For a background blur panel, use the matching `Dali::Ui::BackgroundBlurEffect` animation methods:

```cpp
void AddBackgroundBlurFadeOut(
  Dali::Ui::BackgroundBlurEffect effect,
  Dali::Animation&               animation)
{
  effect.AddBlurStrengthAnimation(
    animation,
    Dali::AlphaFunction(Dali::AlphaFunction::EASE_OUT),
    Dali::TimePeriod(0.0f, 0.2f),
    1.0f,
    0.0f);

  effect.AddBlurOpacityAnimation(
    animation,
    Dali::AlphaFunction(Dali::AlphaFunction::LINEAR),
    Dali::TimePeriod(0.0f, 0.2f),
    1.0f,
    0.0f);
}
```

If `toValue` is smaller than `fromValue`, the blur animation runs in the reverse direction, moving from blurred toward clear.
