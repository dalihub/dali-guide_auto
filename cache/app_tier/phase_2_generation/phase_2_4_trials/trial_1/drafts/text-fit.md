---
title: Text Fit
sidebar_label: Text Fit
category: text
---

# Text Fit

Text Fit configures a `Dali::Ui::Label` to choose a font size, or a font-size and line-height pair, that fits within the available layout space.

## Table of Contents

- [Choose a Fitting Strategy](#choose-a-fitting-strategy)
- [Range-Based Text Fit](#range-based-text-fit)
- [Candidate-Based Text Fit](#candidate-based-text-fit)
- [Reading the Current Fit Configuration](#reading-the-current-fit-configuration)
- [Clearing Text Fit](#clearing-text-fit)

## Choose a Fitting Strategy

`Dali::Ui::Text::Fit` represents one complete text-fit configuration. It has three states, reported by `Dali::Ui::Text::Fit::GetType()`:

- `Dali::Ui::Text::Fit::Type::NONE`: text fit is disabled.
- `Dali::Ui::Text::Fit::Type::RANGE`: text fit uses `Dali::Ui::Text::Fit::Range`.
- `Dali::Ui::Text::Fit::Type::CANDIDATES`: text fit uses a list of `Dali::Ui::Text::Fit::Candidate` values.

Use `Dali::Ui::Text::Fit::Range` when the label can choose any size between a minimum and maximum. Use `Dali::Ui::Text::Fit::Candidate` when your design system has approved text sizes and line heights. Apply the resulting configuration with `Dali::Ui::Label::SetTextFit()`.

```cpp
Dali::Ui::Text::Fit BuildCompactTextFit()
{
  Dali::Ui::Text::Fit::Range range;
  range.SetMinimumFontSize(14.0f);
  range.SetMaximumFontSize(24.0f);
  range.SetFontSizeStep(2.0f);

  return Dali::Ui::Text::Fit::FromRange(range);
}
```

## Range-Based Text Fit

`Dali::Ui::Text::Fit::Range` stores the minimum font size, maximum font size, and search step in pixels. The text system searches the configured range and selects the largest font size that fits the available layout space.

For predictable results, use a bounded label size. Range-based fitting does not set a line height itself; the current text style supplies the line-height mode and value.

```cpp
Dali::Ui::Text::Fit::Range BuildBodyRange()
{
  Dali::Ui::Text::Fit::Range range;
  range.SetMinimumFontSize(16.0f);
  range.SetMaximumFontSize(32.0f);
  range.SetFontSizeStep(4.0f);

  return range;
}

Dali::Ui::Text::Fit BuildBodyTextFit()
{
  const Dali::Ui::Text::Fit::Range range = BuildBodyRange();
  return Dali::Ui::Text::Fit::FromRange(range);
}

float GetConfiguredMaximumFontSize(const Dali::Ui::Text::Fit::Range& range)
{
  return range.GetMaximumFontSize();
}
```

Use a smaller `Dali::Ui::Text::Fit::Range::SetFontSizeStep()` value when visual precision matters. Use a larger step when only a few size levels are acceptable.

```cpp
Dali::Ui::Text::Fit BuildPreciseTitleFit()
{
  Dali::Ui::Text::Fit::Range range;
  range.SetMinimumFontSize(18.0f);
  range.SetMaximumFontSize(36.0f);
  range.SetFontSizeStep(1.0f);

  return Dali::Ui::Text::Fit::FromRange(range);
}
```

## Candidate-Based Text Fit

`Dali::Ui::Text::Fit::Candidate` stores one approved font-size and line-height pair. Candidate-based fitting selects the largest candidate that fits. The candidate line height is an absolute pixel value.

```cpp
Dali::Ui::Text::Fit::Candidate MakeTextFitCandidate(float fontSize, float lineHeight)
{
  Dali::Ui::Text::Fit::Candidate candidate;
  candidate.SetFontSize(fontSize);
  candidate.SetLineHeight(lineHeight);

  return candidate;
}
```

You can build candidates from smallest to largest when you want the list to mirror your typography scale. The fit configuration is created with `Dali::Ui::Text::Fit::FromCandidates()`.

```cpp
Dali::Ui::Text::Fit BuildCandidateTextFit(
  const Dali::Vector<Dali::Ui::Text::Fit::Candidate>& candidates)
{
  return Dali::Ui::Text::Fit::FromCandidates(candidates);
}
```

You can also inspect a candidate before adding it to your application’s candidate list.

```cpp
bool UsesLargeLineHeight(const Dali::Ui::Text::Fit::Candidate& candidate)
{
  return candidate.GetLineHeight() >= 40.0f;
}

float GetCandidateFontSize(const Dali::Ui::Text::Fit::Candidate& candidate)
{
  return candidate.GetFontSize();
}
```

If the candidate list passed to `Dali::Ui::Text::Fit::FromCandidates()` is empty, the returned configuration is `Dali::Ui::Text::Fit::None()`.

## Reading the Current Fit Configuration

Use `Dali::Ui::Label::GetTextFit()` to read the label configuration, then use `Dali::Ui::Text::Fit::GetType()` before calling `Dali::Ui::Text::Fit::GetRange()` or `Dali::Ui::Text::Fit::GetCandidates()`. `Dali::Ui::Text::Fit::GetRange()` is valid only for `Dali::Ui::Text::Fit::Type::RANGE`, and `Dali::Ui::Text::Fit::GetCandidates()` is valid only for `Dali::Ui::Text::Fit::Type::CANDIDATES`.

```cpp
float GetMinimumConfiguredFontSize(const Dali::Ui::Text::Fit& fit)
{
  switch(fit.GetType())
  {
    case Dali::Ui::Text::Fit::Type::RANGE:
    {
      const Dali::Ui::Text::Fit::Range& range = fit.GetRange();
      return range.GetMinimumFontSize();
    }

    case Dali::Ui::Text::Fit::Type::CANDIDATES:
    {
      const Dali::Vector<Dali::Ui::Text::Fit::Candidate>& candidates = fit.GetCandidates();
      float minimumFontSize = candidates[0].GetFontSize();

      for(uint32_t index = 1u; index < candidates.Count(); ++index)
      {
        const float fontSize = candidates[index].GetFontSize();
        if(fontSize < minimumFontSize)
        {
          minimumFontSize = fontSize;
        }
      }

      return minimumFontSize;
    }

    case Dali::Ui::Text::Fit::Type::NONE:
    default:
    {
      return 0.0f;
    }
  }
}
```

For diagnostic UI, keep the readback logic narrow: check the type, read only the matching data, and format the values your app needs.

```cpp
bool IsRangeFit(const Dali::Ui::Text::Fit& fit)
{
  return fit.GetType() == Dali::Ui::Text::Fit::Type::RANGE;
}

bool IsCandidateFit(const Dali::Ui::Text::Fit& fit)
{
  return fit.GetType() == Dali::Ui::Text::Fit::Type::CANDIDATES;
}
```

## Clearing Text Fit

`Dali::Ui::Text::Fit::None()` returns the disabled text-fit configuration. Use it when the label should return to its normal font-size behavior.

```cpp
const Dali::Ui::Text::Fit& DisabledTextFit()
{
  return Dali::Ui::Text::Fit::None();
}

bool IsTextFitDisabled(const Dali::Ui::Text::Fit& fit)
{
  return fit.GetType() == Dali::Ui::Text::Fit::Type::NONE;
}
```

`Dali::Ui::Text::Fit`, `Dali::Ui::Text::Fit::Range`, and `Dali::Ui::Text::Fit::Candidate` are regular C++ value objects. You can copy range and candidate objects when reusing a configuration, and you can copy or move a `Dali::Ui::Text::Fit` when returning or storing a newly built configuration.

```cpp
Dali::Ui::Text::Fit::Range CopyRange(const Dali::Ui::Text::Fit::Range& source)
{
  Dali::Ui::Text::Fit::Range copy(source);
  return copy;
}

Dali::Ui::Text::Fit::Candidate CopyCandidate(const Dali::Ui::Text::Fit::Candidate& source)
{
  Dali::Ui::Text::Fit::Candidate copy(source);
  return copy;
}
```
