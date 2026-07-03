---
title: Configuration
sidebar_label: Configuration
category: styling-theme-config
---

# Configuration

`Dali::Ui::UiConfig` defines global dali-ui policy during application startup, before the main loop starts. It also makes dali-ui unit conversions such as `spx`, `dp`, and `sdp` available after configuration is applied.

## Table of Contents

- [Apply the App Configuration](#apply-the-app-configuration)
- [Configure Display and Text Defaults](#configure-display-and-text-defaults)
- [Configure Input and Focus Policy](#configure-input-and-focus-policy)
- [Configure Fallback Images and Marquee Text](#configure-fallback-images-and-marquee-text)
- [Read the Active Configuration](#read-the-active-configuration)
- [Manage Theme Colors and View Bindings](#manage-theme-colors-and-view-bindings)

## Apply the App Configuration

Create one `Dali::Ui::UiConfig` with `Dali::Ui::UiConfig::New()`, set all startup options, and call `Dali::Ui::UiConfig::Apply()` once before the application main loop. After `Apply()`, the config is frozen: setter calls are no longer valid and can assert. Query APIs such as `Dali::Ui::UiConfig::GetCurrent()` require an applied config.

```cpp
void ConfigureDaliUi()
{
  Dali::Ui::UiConfig config = Dali::Ui::UiConfig::New();

  config.SetDpi(320);
  config.SetBaselineDpi(160);
  config.SetDefaultFontSize(18.0f);
  config.SetDefaultTextColor(Dali::Vector4(0.06f, 0.06f, 0.06f, 1.0f));
  config.SetDefaultPlaceholderTextColor(Dali::Vector4(0.45f, 0.45f, 0.45f, 0.8f));

  config.Apply();
}
```

Use `Dali::Ui::UiConfig::HasCurrent()` when code can run before or after startup configuration. Use `Dali::Ui::UiConfig::GetCurrent()` only when a current config exists.

```cpp
bool IsDaliUiConfigured()
{
  return Dali::Ui::UiConfig::HasCurrent();
}
```

## Configure Display and Text Defaults

`Dali::Ui::UiConfig` stores display DPI values and scaling defaults used by dali-ui unit calculations. `Dali::Ui::UiConfig::SetDpi()` sets the target display DPI, `Dali::Ui::UiConfig::SetBaselineDpi()` sets the reference DPI used by the framework, and `Dali::Ui::UiConfig::SetScalingFactor()` controls `spx` and `sdp` scaling. The DPI defaults created by `Dali::Ui::UiConfig::New()` are `160` DPI and `160` baseline DPI.

Text defaults are also configured before `Dali::Ui::UiConfig::Apply()`. Use `Dali::Ui::UiConfig::SetDefaultFontSize()` for the default point size, `Dali::Ui::UiConfig::SetDefaultTextColor()` for default text, and `Dali::Ui::UiConfig::SetDefaultPlaceholderTextColor()` for placeholder text. System font size scaling is controlled with `Dali::Ui::UiConfig::SetDefaultSystemFontSizeScaleEnabled()`, the minimum and maximum scale setters, and `Dali::Ui::UiConfig::SetScaleForSystemFontSize()`.

```cpp
void ConfigureTextDefaults(Dali::Ui::UiConfig config)
{
  config.SetDefaultFontSize(16.0f);
  config.SetDefaultTextColor(Dali::Vector4(0.0f, 0.0f, 0.0f, 1.0f));
  config.SetDefaultPlaceholderTextColor(Dali::Vector4(0.7f, 0.7f, 0.7f, 0.8f));

  config.SetDefaultSystemFontSizeScaleEnabled(true);
  config.SetDefaultMinimumFontSizeScale(0.85f);
  config.SetDefaultMaximumFontSizeScale(1.40f);

  config.SetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::SMALL, 0.90f);
  config.SetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::NORMAL, 1.00f);
  config.SetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::LARGE, 1.15f);
  config.SetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::EXTRA_LARGE, 1.30f);
  config.SetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::GIANT, 1.45f);
}
```

The matching getters make startup policy easy to inspect or pass into app diagnostics.

```cpp
float GetConfiguredNormalFontScale(const Dali::Ui::UiConfig& config)
{
  return config.GetScaleForSystemFontSize(Dali::Ui::UiConfig::SystemFontSize::NORMAL);
}
```

## Configure Input and Focus Policy

Input policy belongs in the same startup configuration. `Dali::Ui::UiConfig::SetClearFocusOnEscapeEnabled()` controls whether Escape clears focus. `Dali::Ui::UiConfig::SetClearFocusIndicationOnTouch()` and `Dali::Ui::UiConfig::SetClearFocusIndicationOnHover()` control how focus indication is cleared by touch or hover. `Dali::Ui::UiConfig::SetDefaultFocusIndicatorEnabled()` controls whether the default focus indicator is enabled. `Dali::Ui::UiConfig::SetAmbiguousPressDelay()` and `Dali::Ui::UiConfig::SetAmbiguousPressDuration()` use milliseconds, while `Dali::Ui::UiConfig::SetKeyLongPressThreshold()` counts consecutive key press events.

```cpp
void ConfigureFocusPolicy(Dali::Ui::UiConfig config)
{
  config.SetClearFocusOnEscapeEnabled(true);
  config.SetClearFocusIndicationOnTouch(true);
  config.SetClearFocusIndicationOnHover(false);
  config.SetDefaultFocusIndicatorEnabled(true);

  config.SetAmbiguousPressDelay(100u);
  config.SetAmbiguousPressDuration(64u);
  config.SetKeyLongPressThreshold(3u);
}
```

For keyboard, remote, or D-Pad activation, `Dali::Ui::UiConfig::SetExecutionKeyPredicate()` accepts a plain function pointer. A capturing lambda or member function is not a valid replacement for this API.

```cpp
bool IsPrimaryExecutionKey(const Dali::String& keyName)
{
  return keyName == "Return" || keyName == "KP_Enter";
}

void ConfigureExecutionKeys(Dali::Ui::UiConfig config)
{
  config.SetExecutionKeyPredicate(IsPrimaryExecutionKey);
}
```

Use the corresponding getters after `Dali::Ui::UiConfig::Apply()` when app code needs to mirror the active policy.

```cpp
bool IsEscapeFocusClearEnabled()
{
  return Dali::Ui::UiConfig::GetCurrent().IsClearFocusOnEscapeEnabled();
}
```

## Configure Fallback Images and Marquee Text

Use `Dali::Ui::UiConfig::SetBrokenImageUrl()` to provide image URLs for failed image loading. The type is selected with `Dali::Ui::UiConfig::BrokenImageType`.

```cpp
void ConfigureBrokenImages(Dali::Ui::UiConfig config)
{
  config.SetBrokenImageUrl(Dali::Ui::UiConfig::BrokenImageType::SMALL, "/opt/app/res/image-missing-small.png");
  config.SetBrokenImageUrl(Dali::Ui::UiConfig::BrokenImageType::NORMAL, "/opt/app/res/image-missing.png");
  config.SetBrokenImageUrl(Dali::Ui::UiConfig::BrokenImageType::LARGE, "/opt/app/res/image-missing-large.png");
}
```

Text marquee defaults are also part of `Dali::Ui::UiConfig`. Use typed setters such as `Dali::Ui::UiConfig::SetMarqueeSpeed()`, `Dali::Ui::UiConfig::SetMarqueeLoopCount()`, `Dali::Ui::UiConfig::SetMarqueeLoopDelay()`, `Dali::Ui::UiConfig::SetMarqueeGap()`, `Dali::Ui::UiConfig::SetMarqueeOrientation()`, and `Dali::Ui::UiConfig::SetMarqueeStopMode()`. `Dali::Ui::UiConfig::SetLabelAsyncRendering()` controls whether `Dali::Ui::Label` uses asynchronous text rendering by default.

```cpp
void ConfigureMarqueeDefaults(Dali::Ui::UiConfig config)
{
  config.SetMarqueeSpeed(90);
  config.SetMarqueeLoopCount(2);
  config.SetMarqueeLoopDelay(0.5f);
  config.SetMarqueeGap(48.0f);
  config.SetMarqueeOrientation(Dali::Ui::Text::MarqueeOrientation::HORIZONTAL);
  config.SetMarqueeStopMode(Dali::Ui::Text::MarqueeStopMode::FINISH_LOOP);

  config.SetLabelAsyncRendering(true);
}
```

## Read the Active Configuration

After `Dali::Ui::UiConfig::Apply()`, the active config is available through `Dali::Ui::UiConfig::GetCurrent()`. Use typed getters rather than raw property access. `Dali::Ui::UiConfig::GetDpiFactor()` returns `dpi / baselineDpi`, and `Dali::Ui::UiConfig::GetScaledDpiFactor()` returns that DPI factor multiplied by the scaling factor.

```cpp
float GetCurrentScaledDpiFactor()
{
  if(!Dali::Ui::UiConfig::HasCurrent())
  {
    return 1.0f;
  }

  return Dali::Ui::UiConfig::GetCurrent().GetScaledDpiFactor();
}
```

You can also read text and interaction defaults from the same active object.

```cpp
Dali::Vector4 GetCurrentDefaultTextColor()
{
  return Dali::Ui::UiConfig::GetCurrent().GetDefaultTextColor();
}

uint32_t GetCurrentAmbiguousPressDelay()
{
  return Dali::Ui::UiConfig::GetCurrent().GetAmbiguousPressDelay();
}
```

For app code that receives a `Dali::Ui::View`, keep the object model at the view level. `Dali::Ui::UiConfig::DefaultViewInitializer()` is the built-in initializer behavior for a `Dali::Ui::View`.

```cpp
void InitializeViewWithDaliUiDefaults(Dali::Ui::View view)
{
  Dali::Ui::UiConfig::DefaultViewInitializer(view);
}
```

## Manage Theme Colors and View Bindings

`Dali::Ui::UiColorManager` owns color lookup and color binding management for dali-ui. Use `Dali::Ui::UiColorManager::Get()` to access the singleton and `Dali::Ui::UiColorManager::GetColor()` to resolve a color ID to a `Dali::Vector4`. The single-argument `GetColor()` overload returns `Dali::Vector4::ZERO` when the color ID is not found.

```cpp
Dali::Vector4 ResolvePrimaryColor()
{
  return Dali::Ui::UiColorManager::Get().GetColor("Primary");
}
```

Use `Dali::Ui::UiThemeManager::ThemeChangedSignal()` when app-owned state needs to react to a theme change directly. For view colors, prefer color bindings so managed views refresh when the theme or color override changes.

For application-level color policy, `Dali::Ui::UiColorManager::SetColorOverride()` installs a plain function pointer. If it returns `true`, the override color is used. If it returns `false`, normal theme lookup continues. Use `Dali::Ui::UiColorManager::ClearColorOverride()` to return to theme-provided values.

```cpp
bool HighContrastColorOverride(Dali::StringView colorId, Dali::Vector4& outColor)
{
  if(colorId == "Primary")
  {
    outColor = Dali::Vector4(1.0f, 1.0f, 1.0f, 1.0f);
    return true;
  }

  if(colorId == "OnPrimary")
  {
    outColor = Dali::Vector4(0.0f, 0.0f, 0.0f, 1.0f);
    return true;
  }

  return false;
}

void EnableHighContrastColors()
{
  Dali::Ui::UiColorManager::Get().SetColorOverride(HighContrastColorOverride);
}

void DisableHighContrastColors()
{
  Dali::Ui::UiColorManager::Get().ClearColorOverride();
}
```

Color bindings are attached to app-facing objects such as `Dali::Ui::View`. After a binding has been registered, use `Dali::Ui::UiColorManager::HasBinding()` to test for it and `Dali::Ui::UiColorManager::ClearBinding()` or `Dali::Ui::UiColorManager::ClearBindings()` when a view no longer needs managed color updates.

```cpp
bool HasBackgroundColorBinding(Dali::Ui::View view)
{
  return Dali::Ui::UiColorManager::Get().HasBinding(view, "BackgroundColor");
}

void ClearBackgroundColorBinding(Dali::Ui::View view)
{
  Dali::Ui::UiColorManager::Get().ClearBinding(view, "BackgroundColor");
}

void ClearAllColorBindings(Dali::Ui::View view)
{
  Dali::Ui::UiColorManager::Get().ClearBindings(view);
}
```

For an existing binding, `Dali::Ui::UiColorManager::GetBindingColor()` reads the stored `Dali::Ui::UiColor`, and `Dali::Ui::UiColorManager::SetBindingColor()` replaces it. If no binding with that ID exists, `SetBindingColor()` is a no-op. Use `Dali::Ui::UiColorManager::InvalidateCache()` when a color override changes internal state and token-based `Dali::Ui::UiColor` values must be resolved again.
