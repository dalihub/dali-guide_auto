# Gradient Prose Review

Changed prose:
- Narrowed the overview from a generic “pass the value to the dali-ui API” claim to distinguish `Dali::Ui::Label::SetTextGradient()` from `Dali::Ui::GradientVisual` typed setters.
- Clarified `OBJECT_BOUNDING_BOX` wording to match the enum contract: top-left is `(-0.5, -0.5)` and bottom-right is `(0.5, 0.5)` in the selected target bounds.
- Replaced “owns” with “stores” for `Dali::Ui::Gradient::Base`, matching the public header and implementation description that it stores authored data rather than a renderer object.
- Tightened the no-gradient paragraph to cite the concrete `Dali::Ui::Label::SetTextGradient()` behavior instead of a vague `Dali::Ui::View` or control state.

Source evidence:
- `gradient-base.h` defines `Dali::Ui::Gradient::Base`, `Base::None()`, `SetStopNodes()`, `SetUnits()`, `SetSpreadMethod()`, `SetStartOffset()`, and the matching getters.
- `linear-gradient.h`, `radial-gradient.h`, and `conic-gradient.h` define the typed gradient setters/getters and document `DownCast()` returning a deep-copied typed value or `Type::NONE` on mismatch.
- `gradient-enumerations.h` defines `OBJECT_BOUNDING_BOX`, `USER_SPACE`, and spread methods with the normalized coordinate and spread behavior used in the guide.
- `gradient-base.cpp` confirms default values, stop storage/copying, and `DownCast()` mismatch behavior.
- `label.h` confirms `Label::SetTextGradient()` consumes `Gradient::Base`, removes gradients for `Type::NONE` or fewer than two stops, and restores normal single-color text rendering.
- `gradient-visual.h` confirms `GradientVisual` uses typed setters such as `SetLinearGradient()`, `SetRadialGradient()`, `SetConicGradient()`, `SetStopNodes()`, and `SetSpreadMethod()`.

Remaining concerns:
- Code snippets were preserved as requested and were reviewed against public headers, but they were not compiled in this read-only review pass.
