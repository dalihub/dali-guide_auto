---
title: Styles
sidebar_label: Styles
category: styling-theme-config
---

# Styles

Styles let a dali-ui application define reusable, typed appearance presets for `Dali::Ui::View`-based components.

## Table of Contents

- [Style Objects and Style Sheets](#style-objects-and-style-sheets)
- [Build a Text Button Style](#build-a-text-button-style)
- [Override a Default Style](#override-a-default-style)
- [Derive a Style Variant](#derive-a-style-variant)
- [Resolve and Inspect Styles](#resolve-and-inspect-styles)
- [Keys, Caching, and Mutability](#keys-caching-and-mutability)

## Style Objects and Style Sheets

`Dali::Ui::UiStyle` is the base handle for immutable style objects. A concrete style such as `Dali::Ui::TextButtonStyle` stores the values used to initialize a `Dali::Ui::View`-based component's appearance and layout.

`Dali::Ui::UiStyleSheet` stores creator functions indexed by `Dali::Ui::UiStyleKey`. Application code should work through the public `Dali::Ui::UiStyleSheet` handle; `Dali::Ui::Internal::UiStyleSheetImpl` is the implementation detail that stores entries.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>
#include <dali-ui-foundation/public-api/styles/ui-style-sheet.h>

Dali::Ui::UiStyleSheet CreateApplicationStyleSheet()
{
  Dali::Ui::UiStyleSheet styleSheet = Dali::Ui::UiStyleSheet::New();

  styleSheet.SetStyle(Dali::Ui::TextButtonStyle::DefaultKey(), []() -> Dali::Ui::UiStyle
  {
    return Dali::Ui::TextButtonStyle::Builder()
      .SetMinimumSize(Dali::Vector2(96.0f, 40.0f))
      .SetCornerRadius(8.0f)
      .SetCornerRadiusPolicy(Dali::Ui::CornerRadiusPolicy::ABSOLUTE)
      .SetPadding(Dali::Extents(18u, 18u, 10u, 10u))
      .SetFontSize(16.0f)
      .SetFontFamily("SamsungOneUI600")
      .Build();
  });

  return styleSheet;
}
```

Register style creators before `Dali::Ui::UiConfig::Apply()`. After `Apply()` freezes the style sheet, `Dali::Ui::UiStyleSheet::SetStyle` triggers an assertion failure.

## Build a Text Button Style

Use `Dali::Ui::TextButtonStyle::Builder` to create a `Dali::Ui::TextButtonStyle`. The builder has typed setters such as `SetMinimumWidth`, `SetPadding`, `SetTextColor`, and `SetHorizontalAlignment`; use these instead of raw property access.

`Dali::Ui::TextButtonStyle::Build` is an rvalue-qualified method, so it is naturally used at the end of a temporary builder chain.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>

Dali::Ui::TextButtonStyle CreatePrimaryActionStyle()
{
  return Dali::Ui::TextButtonStyle::Builder()
    .SetMinimumWidth(120.0f)
    .SetMinimumHeight(44.0f)
    .SetMaximumWidth(320.0f)
    .SetMaximumHeight(56.0f)
    .SetCornerRadius(10.0f)
    .SetCornerRadiusPolicy(Dali::Ui::CornerRadiusPolicy::ABSOLUTE)
    .SetPadding(Dali::Extents(20u, 20u, 12u, 12u))
    .SetBackgroundColor(Dali::Ui::UiColor(0x1F6FEBu))
    .SetTextColor(Dali::Ui::UiColor(0xFFFFFFu))
    .SetFontSize(17.0f)
    .SetFontFamily("SamsungOneUI600")
    .SetHorizontalAlignment(Dali::Ui::LayoutAlignment::CENTER)
    .SetVerticalAlignment(Dali::Ui::LayoutAlignment::CENTER)
    .Build();
}
```

For a named builder variable, move it when calling `Dali::Ui::TextButtonStyle::Build`.

```cpp
#include <utility>
#include <dali-ui-components/public-api/styles/text-button-style.h>

Dali::Ui::TextButtonStyle CreateCompactStyle()
{
  Dali::Ui::TextButtonStyle::Builder builder =
    Dali::Ui::TextButtonStyle::Builder()
      .SetMinimumSize(Dali::Vector2(72.0f, 32.0f));

  builder.SetFontSize(14.0f);
  builder.SetPadding(Dali::Extents(12u, 12u, 8u, 8u));

  return std::move(builder).Build();
}
```

## Override a Default Style

`Dali::Ui::TextButtonStyle::DefaultKey` is the key used for the default text button style. Register a creator for that key in a `Dali::Ui::UiStyleSheet` to replace the style returned by `Dali::Ui::TextButtonStyle::Default`.

A `Dali::Ui::UiStyleCreator` is a function pointer returning `Dali::Ui::UiStyle`, so use a capture-less lambda or a compatible free function.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>
#include <dali-ui-foundation/public-api/styles/ui-style-sheet.h>

Dali::Ui::UiStyle CreateDefaultTextButtonStyle()
{
  return Dali::Ui::TextButtonStyle::Builder()
    .SetMinimumSize(Dali::Vector2(104.0f, 42.0f))
    .SetMaximumSize(Dali::Vector2(360.0f, 60.0f))
    .SetCornerRadius(0.5f)
    .SetCornerRadiusPolicy(Dali::Ui::CornerRadiusPolicy::RELATIVE)
    .SetBackgroundColor(Dali::Ui::UiColor(0x246BFEu))
    .SetTextColor(Dali::Ui::UiColor(0xFFFFFFu))
    .SetFontSize(16.0f)
    .SetHorizontalAlignment(Dali::Ui::LayoutAlignment::CENTER)
    .SetVerticalAlignment(Dali::Ui::LayoutAlignment::CENTER)
    .Build();
}

Dali::Ui::UiStyleSheet CreateStyleSheetWithDefaultOverride()
{
  Dali::Ui::UiStyleSheet styleSheet = Dali::Ui::UiStyleSheet::New();

  styleSheet.SetStyle(
    Dali::Ui::TextButtonStyle::DefaultKey(),
    CreateDefaultTextButtonStyle);

  return styleSheet;
}
```

Do not call `Dali::Ui::TextButtonStyle::Default` from inside the creator registered for `Dali::Ui::TextButtonStyle::DefaultKey`. The style sheet resolves creators lazily, and recursive resolution is treated as an error.

## Derive a Style Variant

Use `Dali::Ui::TextButtonStyle::Configure` when you want to start from an existing immutable style and change only a few values. `Configure` returns a new `Dali::Ui::TextButtonStyle::Builder` initialized from the existing style.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>

Dali::Ui::TextButtonStyle CreateSecondaryActionStyle()
{
  Dali::Ui::TextButtonStyle baseStyle = Dali::Ui::TextButtonStyle::DefaultPreset();

  return baseStyle.Configure()
    .SetBackgroundColor(Dali::Ui::UiColor(0xE8EAEDu))
    .SetTextColor(Dali::Ui::UiColor(0x202124u))
    .SetMinimumHeight(40.0f)
    .SetFontSize(15.0f)
    .Build();
}
```

This keeps the original `Dali::Ui::TextButtonStyle` unchanged. The returned style is a separate immutable handle built from the configured copy. Call `Dali::Ui::TextButtonStyle::DefaultPreset` only after `Dali::Ui::UiConfig::Apply()`.

## Resolve and Inspect Styles

`Dali::Ui::UiStyleSheet::GetStyle` returns the typed style associated with a typed `Dali::Ui::UiStyleKey`. For text button defaults, pass `Dali::Ui::TextButtonStyle::DefaultKey`.

If no entry is registered for a key, `GetStyle` returns an uninitialized style handle. `Dali::Ui::TextButtonStyle::Default` performs the default text button fallback to `Dali::Ui::TextButtonStyle::DefaultPreset`; manual lookup code can use the same fallback when it resolves a style sheet directly.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>
#include <dali-ui-foundation/public-api/styles/ui-style-sheet.h>

Dali::Ui::TextButtonStyle ResolveTextButtonStyle(Dali::Ui::UiStyleSheet styleSheet)
{
  Dali::Ui::TextButtonStyle style =
    styleSheet.GetStyle(Dali::Ui::TextButtonStyle::DefaultKey());

  if(!style)
  {
    style = Dali::Ui::TextButtonStyle::DefaultPreset();
  }

  float minimumWidth = style.GetMinimumWidth();
  float minimumHeight = style.GetMinimumHeight();
  float fontSize = style.GetFontSize();
  Dali::Vector4 cornerRadius = style.GetCornerRadius();
  Dali::Extents padding = style.GetPadding();
  Dali::Ui::LayoutAlignment horizontalAlignment = style.GetHorizontalAlignment();
  Dali::Ui::LayoutAlignment verticalAlignment = style.GetVerticalAlignment();

  return style;
}
```

`Dali::Ui::TextButtonStyle` provides typed getters for every value set by the builder, including `GetBackgroundColor`, `GetTextColor`, `GetFontFamily`, `GetMaximumWidth`, `GetMaximumHeight`, `GetCornerRadiusPolicy`, `GetStateEffect`, and `GetTextUnderline`.

## Keys, Caching, and Mutability

Use `Dali::Ui::UiStyleKey::Alloc` only when you need an additional logical style slot. For built-in component defaults, prefer the component's key, such as `Dali::Ui::TextButtonStyle::DefaultKey`.

```cpp
#include <dali-ui-components/public-api/styles/text-button-style.h>
#include <dali-ui-foundation/public-api/styles/ui-style-sheet.h>

Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle> PrimaryButtonStyleKey()
{
  static Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle> key =
    Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle>::Alloc();

  return key;
}

Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle> DangerButtonStyleKey()
{
  static Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle> key =
    Dali::Ui::UiStyleKey<Dali::Ui::TextButtonStyle>::Alloc();

  return key;
}

Dali::Ui::UiStyleSheet CreateKeyedButtonStyles()
{
  Dali::Ui::UiStyleSheet styleSheet = Dali::Ui::UiStyleSheet::New();

  if(!styleSheet.IsFrozen())
  {
    styleSheet
      .SetStyle(PrimaryButtonStyleKey(), []() -> Dali::Ui::UiStyle
      {
        return Dali::Ui::TextButtonStyle::Builder()
          .SetBackgroundColor(Dali::Ui::UiColor(0x246BFEu))
          .SetTextColor(Dali::Ui::UiColor(0xFFFFFFu))
          .SetMinimumHeight(44.0f)
          .Build();
      })
      .SetStyle(DangerButtonStyleKey(), []() -> Dali::Ui::UiStyle
      {
        return Dali::Ui::TextButtonStyle::Builder()
          .SetBackgroundColor(Dali::Ui::UiColor(0xD93025u))
          .SetTextColor(Dali::Ui::UiColor(0xFFFFFFu))
          .SetMinimumHeight(44.0f)
          .Build();
      });
  }

  return styleSheet;
}
```

A style creator is called only on the first lookup for its key. The lookup result is cached; later calls to `Dali::Ui::UiStyleSheet::GetStyle` return the cached style, or an uninitialized handle if the creator returned an empty or type-mismatched style. The typed lookup uses `Dali::Ui::TextButtonStyle::DownCast` for the first validation and `Dali::Ui::TextButtonStyle::StaticDownCast` for the verified cached style.
