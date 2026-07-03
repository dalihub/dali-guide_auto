---
title: Text
sidebar_label: Text
category: text
---

# Text

Text in dali-ui is configured with typed value objects for fitting, styling, and font variation, then applied to text views in your `Dali::Ui::View` tree.

## Table of Contents

- [Fit Text into Bounded Views](#fit-text-into-bounded-views)
- [Use Candidate-Based Text Fit](#use-candidate-based-text-fit)
- [Inspect and Clear Text Fit](#inspect-and-clear-text-fit)
- [Add Bevel Styling](#add-bevel-styling)
- [Configure Font Variation Axes](#configure-font-variation-axes)

## Fit Text into Bounded Views

Use `Dali::Ui::Text::Fit::Range` when a text view has a known layout area and the font size should be selected from a minimum-to-maximum range. The range stores a minimum font size, maximum font size, and search step in pixels.

`Dali::Ui::Text::Fit::FromRange` wraps the range in a complete `Dali::Ui::Text::Fit` value.

```cpp
Dali::Ui::Text::Fit CreateRangeFit()
{
  Dali::Ui::Text::Fit::Range range;
  range.SetMinimumFontSize(16.0f);
  range.SetMaximumFontSize(32.0f);
  range.SetFontSizeStep(4.0f);

  return Dali::Ui::Text::Fit::FromRange(range);
}
```

Use typed getters when you need to preserve or display the active range settings.

```cpp
float GetRangeStep(const Dali::Ui::Text::Fit& fit)
{
  if(fit.GetType() == Dali::Ui::Text::Fit::Type::RANGE)
  {
    const Dali::Ui::Text::Fit::Range& range = fit.GetRange();
    return range.GetFontSizeStep();
  }

  return 0.0f;
}
```

## Use Candidate-Based Text Fit

Use `Dali::Ui::Text::Fit::Candidate` when you want explicit font-size and line-height pairs. Candidate-based fitting is useful when line height must change together with font size.

Each `Dali::Ui::Text::Fit::Candidate` stores one font size and one absolute line height.

```cpp
Dali::Ui::Text::Fit::Candidate CreateBodyCandidate()
{
  Dali::Ui::Text::Fit::Candidate candidate;
  candidate.SetFontSize(20.0f);
  candidate.SetLineHeight(40.0f);

  return candidate;
}
```

Build a candidate list and convert it with `Dali::Ui::Text::Fit::FromCandidates`.

```cpp
Dali::Ui::Text::Fit CreateCandidateFit()
{
  Dali::Vector<Dali::Ui::Text::Fit::Candidate> candidates;

  Dali::Ui::Text::Fit::Candidate small;
  small.SetFontSize(16.0f);
  small.SetLineHeight(32.0f);
  candidates.PushBack(small);

  Dali::Ui::Text::Fit::Candidate medium;
  medium.SetFontSize(24.0f);
  medium.SetLineHeight(48.0f);
  candidates.PushBack(medium);

  Dali::Ui::Text::Fit::Candidate large;
  large.SetFontSize(32.0f);
  large.SetLineHeight(64.0f);
  candidates.PushBack(large);

  return Dali::Ui::Text::Fit::FromCandidates(candidates);
}
```

## Inspect and Clear Text Fit

`Dali::Ui::Text::Fit` can represent one of three states: `Dali::Ui::Text::Fit::Type::NONE`, `Dali::Ui::Text::Fit::Type::RANGE`, or `Dali::Ui::Text::Fit::Type::CANDIDATES`.

Call `Dali::Ui::Text::Fit::GetType` before reading range or candidate data.

```cpp
float GetLargestConfiguredFontSize(const Dali::Ui::Text::Fit& fit)
{
  if(fit.GetType() == Dali::Ui::Text::Fit::Type::RANGE)
  {
    return fit.GetRange().GetMaximumFontSize();
  }

  if(fit.GetType() == Dali::Ui::Text::Fit::Type::CANDIDATES)
  {
    const Dali::Vector<Dali::Ui::Text::Fit::Candidate>& candidates = fit.GetCandidates();

    if(candidates.Count() > 0u)
    {
      return candidates[candidates.Count() - 1u].GetFontSize();
    }
  }

  return 0.0f;
}
```

Use `Dali::Ui::Text::Fit::None` to represent disabled text fitting.

```cpp
Dali::Ui::Text::Fit CreateDisabledFit()
{
  return Dali::Ui::Text::Fit::None();
}
```

## Add Bevel Styling

`Dali::Ui::Text::Bevel` describes a bevel effect using direction, intensity, light color, and shadow color. Use it when text needs an embossed or engraved appearance.

```cpp
Dali::Ui::Text::Bevel CreateEmbossedBevel()
{
  Dali::Ui::Text::Bevel bevel;
  bevel.SetDirection(Dali::Vector2(-1.0f, -1.0f));
  bevel.SetIntensity(2.0f);
  bevel.SetLightColor(Dali::Ui::UiColor(0x808080));
  bevel.SetShadowColor(Dali::Ui::UiColor(0x0D0D0D));

  return bevel;
}
```

Use the typed getters to copy or compare bevel configuration.

```cpp
Dali::Ui::Text::Bevel CopyWithStrongerIntensity(const Dali::Ui::Text::Bevel& source)
{
  Dali::Ui::Text::Bevel bevel;
  bevel.SetDirection(source.GetDirection());
  bevel.SetLightColor(source.GetLightColor());
  bevel.SetShadowColor(source.GetShadowColor());
  bevel.SetIntensity(source.GetIntensity() + 1.0f);

  return bevel;
}
```

Use `Dali::Ui::Text::Bevel::None` when a view should have no bevel style.

```cpp
bool HasBevel(const Dali::Ui::Text::Bevel& bevel)
{
  return bevel != Dali::Ui::Text::Bevel::None();
}
```

## Configure Font Variation Axes

`Dali::Ui::Text::FontVariation::Axis` stores one OpenType variable-font axis. The tag identifies the axis, and the value selects the variation position.

Use `Dali::Ui::Text::FontVariation::Axis::SetTag` and `Dali::Ui::Text::FontVariation::Axis::SetValue` to build axis values in application code.

```cpp
Dali::Ui::Text::FontVariation::Axis CreateVariationAxis(const Dali::String& tag, float value)
{
  Dali::Ui::Text::FontVariation::Axis axis;
  axis.SetTag(tag);
  axis.SetValue(value);

  return axis;
}
```

Use typed getters when copying or inspecting axis settings.

```cpp
float GetVariationAxisValue(const Dali::Ui::Text::FontVariation::Axis& axis)
{
  return axis.GetValue();
}

const Dali::String& GetVariationAxisTag(const Dali::Ui::Text::FontVariation::Axis& axis)
{
  return axis.GetTag();
}
```