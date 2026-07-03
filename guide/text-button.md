---
title: Text Button
sidebar_label: Text Button
category: text
---

# Text Button

`Dali::Ui::TextButton` is a label-only interactive button for dali-ui application screens. It is configured through typed text, color, font, alignment, and underline APIs while fitting into a `Dali::Ui::View`-based UI tree.

## Table of Contents

- [Create a Text Button](#create-a-text-button)
- [Configure the Button Text](#configure-the-button-text)
- [Align Text Inside the Button](#align-text-inside-the-button)
- [Apply Underline Styling](#apply-underline-styling)
- [Work with Handles and View Hosts](#work-with-handles-and-view-hosts)

## Create a Text Button

Create `Dali::Ui::TextButton` with one of the `Dali::Ui::TextButton::New` overloads. When your screen owns a `Dali::Ui::TextButtonStyle`, pass the initialized style from your style setup, then use typed setters such as `Dali::Ui::TextButton::SetText`, `Dali::Ui::TextButton::SetTextColor`, and `Dali::Ui::TextButton::SetFontSize`.

```cpp
#include <dali-ui-components/public-api/text-button.h>
#include <dali-ui-components/public-api/styles/text-button-style.h>

Dali::Ui::TextButton CreatePrimaryActionButton(Dali::Ui::TextButtonStyle style)
{
  Dali::Ui::TextButton button = Dali::Ui::TextButton::New(style);

  button.SetText("Continue");
  button.SetTextColor(Dali::Ui::UiColor(1.0f, 1.0f, 1.0f, 1.0f));
  button.SetFontFamily("Sans");
  button.SetFontSize(18.0f);
  button.SetHorizontalAlignment(Dali::Ui::LayoutAlignment::CENTER);
  button.SetVerticalAlignment(Dali::Ui::LayoutAlignment::CENTER);

  return button;
}
```

For a simple labeled button, `Dali::Ui::TextButton::New` can also take the initial text directly. A default-constructed `Dali::Ui::TextButton` is only an empty handle. Use `Dali::Ui::TextButton::New` before calling member setters or getters.

```cpp
Dali::Ui::TextButton CreateEmptyHandle()
{
  Dali::Ui::TextButton button;
  return button;
}
```

## Configure the Button Text

Use `Dali::Ui::TextButton::SetText` to replace the displayed label and `Dali::Ui::TextButton::GetText` when the current value needs to be reused by your application logic.

```cpp
Dali::String RenameAction(Dali::Ui::TextButton button, const Dali::String& text)
{
  button.SetText(text);
  return button.GetText();
}
```

Text appearance is also exposed through typed APIs. `Dali::Ui::TextButton::SetTextColor` accepts `Dali::Ui::UiColor`, and the matching `Dali::Ui::TextButton::GetTextColor` returns the current color value.

```cpp
Dali::Ui::UiColor ApplyWarningTextTone(Dali::Ui::TextButton button)
{
  button.SetTextColor(Dali::Ui::UiColor(0.90f, 0.20f, 0.16f, 1.0f));
  return button.GetTextColor();
}
```

Use `Dali::Ui::TextButton::SetFontFamily` and `Dali::Ui::TextButton::SetFontSize` when a button needs to match a screen-specific typographic role.

```cpp
float ApplyCompactButtonFont(Dali::Ui::TextButton button)
{
  button.SetFontFamily("Sans");
  button.SetFontSize(14.0f);
  return button.GetFontSize();
}
```

## Align Text Inside the Button

`Dali::Ui::TextButton` keeps horizontal and vertical label alignment as button state. Use `Dali::Ui::TextButton::SetHorizontalAlignment` and `Dali::Ui::TextButton::SetVerticalAlignment` for layout-specific placement, then read the values back with `Dali::Ui::TextButton::GetHorizontalAlignment` and `Dali::Ui::TextButton::GetVerticalAlignment`.

```cpp
Dali::Ui::LayoutAlignment AlignActionText(Dali::Ui::TextButton button)
{
  button.SetHorizontalAlignment(Dali::Ui::LayoutAlignment::END);
  button.SetVerticalAlignment(Dali::Ui::LayoutAlignment::CENTER);

  return button.GetHorizontalAlignment();
}
```

Newly created text buttons use centered horizontal and vertical alignment by default, so explicitly set alignment only when the screen design needs a different placement.

```cpp
Dali::Ui::LayoutAlignment RestoreCenteredText(Dali::Ui::TextButton button)
{
  button.SetHorizontalAlignment(Dali::Ui::LayoutAlignment::CENTER);
  button.SetVerticalAlignment(Dali::Ui::LayoutAlignment::CENTER);

  return button.GetVerticalAlignment();
}
```

## Apply Underline Styling

`Dali::Ui::TextButton::SetTextUnderline` applies a `Dali::Ui::Text::Underline` value to the button label. This keeps underline styling on the button API, so application code does not need to reach into the internal label.

```cpp
#include <dali-ui-foundation/public-api/text/style/underline.h>

Dali::Ui::Text::Underline ApplyActionUnderline(
  Dali::Ui::TextButton button,
  const Dali::Ui::Text::Underline& underline)
{
  button.SetTextUnderline(underline);
  return button.GetTextUnderline();
}
```

If your design system creates underline values elsewhere, pass the prepared `Dali::Ui::Text::Underline` into the button configuration function.

```cpp
Dali::Ui::TextButton CreateUnderlinedAction(
  Dali::Ui::TextButtonStyle style,
  const Dali::Ui::Text::Underline& underline)
{
  Dali::Ui::TextButton button = Dali::Ui::TextButton::New(style);

  button.SetText("Open");
  button.SetTextUnderline(underline);

  return button;
}
```

## Work with Handles and View Hosts

Use `Dali::Ui::TextButton::DownCast` when code receives a generic `Dali::BaseHandle` and needs to recover a `Dali::Ui::TextButton` handle.

```cpp
Dali::Ui::TextButton FindTextButton(Dali::BaseHandle handle)
{
  return Dali::Ui::TextButton::DownCast(handle);
}
```

`Dali::Ui::DummyComponent` is a simple `Dali::Ui::View`-derived component in the dali-ui component set. It is useful as a minimal host in component-level examples or tests where you need a view-like object around controls such as `Dali::Ui::TextButton`.

```cpp
#include <dali-ui-components/public-api/dummy-component.h>

Dali::Ui::DummyComponent CreateButtonHost()
{
  return Dali::Ui::DummyComponent::New();
}
```

`Dali::Ui::DummyComponent::DownCast` follows the same handle pattern as `Dali::Ui::TextButton::DownCast`.

```cpp
Dali::Ui::DummyComponent FindButtonHost(Dali::BaseHandle handle)
{
  return Dali::Ui::DummyComponent::DownCast(handle);
}
```

For screens that use absolute positioning, `Dali::Ui::AbsoluteLayout::New` creates the layout object used by that part of the view tree. Keep the button itself configured through `Dali::Ui::TextButton` typed APIs.

```cpp
#include <dali-ui-foundation/public-api/layouts/absolute-layout.h>

Dali::Ui::AbsoluteLayout CreateButtonOverlayLayout()
{
  return Dali::Ui::AbsoluteLayout::New();
}
```
