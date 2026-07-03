---
title: Text Font Variation
sidebar_label: Text Font Variation
category: text
---

# Text Font Variation

Text font variation configures variable font axes on dali-ui text controls. `Dali::Ui::Text::FontVariation::Axis` describes one axis, such as weight or width.

## Table of Contents

- [Model a Variable Font Axis](#model-a-variable-font-axis)
- [Build Reusable Axis Presets](#build-reusable-axis-presets)
- [Inspect Axis Settings](#inspect-axis-settings)
- [Copy Axis Values](#copy-axis-values)

## Model a Variable Font Axis

A `Dali::Ui::Text::FontVariation::Axis` stores one OpenType variation axis. Use a four-character OpenType tag with `SetTag`, and set the numeric axis value with `SetValue`.

```cpp
Dali::Ui::Text::FontVariation::Axis weightAxis;
weightAxis.SetTag("wght");
weightAxis.SetValue(700.0f);

Dali::Ui::Text::FontVariation::Axis widthAxis;
widthAxis.SetTag("wdth");
widthAxis.SetValue(90.0f);
```

Use common OpenType axis tags when the selected font supports them. Typical tags include `wght` for weight and `wdth` for width. Unsupported tags may not affect the rendered text, depending on the font.

## Build Reusable Axis Presets

For a dali-ui app, keep variation setup close to the view code that configures text controls such as `Dali::Ui::Label` or `Dali::Ui::InputField`. A small helper can create consistent `Dali::Ui::Text::FontVariation::Axis` values before they are passed to a text control with `SetFontVariation`.

```cpp
Dali::Ui::Text::FontVariation::Axis MakeFontAxis(const Dali::String& tag, float value)
{
  Dali::Ui::Text::FontVariation::Axis axis;
  axis.SetTag(tag);
  axis.SetValue(value);
  return axis;
}

Dali::Ui::Text::FontVariation::Axis MakeBoldWeightAxis()
{
  return MakeFontAxis("wght", 700.0f);
}

Dali::Ui::Text::FontVariation::Axis MakeCondensedWidthAxis()
{
  return MakeFontAxis("wdth", 75.0f);
}
```

Pass a `Dali::Vector` of axes to `SetFontVariation` when applying the preset to a text control. The vector overload replaces the previously set font variation axes.

```cpp
Dali::Vector<Dali::Ui::Text::FontVariation::Axis> axes;
axes.PushBack(MakeBoldWeightAxis());
axes.PushBack(MakeCondensedWidthAxis());

Dali::Ui::Label label = Dali::Ui::Label::New("Variable font text");
label.SetFontFamily("Noto Sans Mono");
label.SetFontVariation(axes);

Dali::Ui::InputField inputField = Dali::Ui::InputField::New();
inputField.SetFontFamily("Noto Sans Mono");
inputField.SetFontVariation(axes);
```

This pattern keeps axis construction typed and avoids raw property access. The same preset values can be reused for display text and editable text when both controls use a variable font family that supports those axes.

## Inspect Axis Settings

Use `GetTag` and `GetValue` when you need to examine an axis object before applying it, storing it, or comparing it with another preset.

```cpp
bool IsWeightAxis(const Dali::Ui::Text::FontVariation::Axis& axis)
{
  return axis.GetTag() == Dali::String("wght");
}

float ReadAxisValue(const Dali::Ui::Text::FontVariation::Axis& axis)
{
  return axis.GetValue();
}
```

`GetTag` returns the current tag as a `Dali::String`, and `GetValue` returns the current numeric axis value as `float`.

## Copy Axis Values

`Dali::Ui::Text::FontVariation::Axis` supports copy assignment with `operator=`, so preset values can be copied into local variables before changing them.

```cpp
Dali::Ui::Text::FontVariation::Axis regularWeight;
regularWeight.SetTag("wght");
regularWeight.SetValue(400.0f);

Dali::Ui::Text::FontVariation::Axis emphasizedWeight;
emphasizedWeight = regularWeight;
emphasizedWeight.SetValue(650.0f);
```

Copying is useful when a view starts from a shared preset and adjusts one axis value for a specific state, such as regular text, emphasized text, or compact text.
