# Text Prose Review

Changed prose:
- Clarified that text fit and bevel are applied through typed text-control APIs, especially `Dali::Ui::Label`, rather than implying a generic `Dali::Ui::View` text API.
- Refined range-based text fit wording to match public API behavior: it selects the largest fitting font size in the configured range, uses a font size step in pixels, and leaves line height to current text style configuration.
- Added that `Dali::Ui::Label::SetTextFit` accepts `Dali::Ui::Text::Fit::Range` directly, while `Dali::Ui::Text::Fit::FromRange` is useful when a complete `Dali::Ui::Text::Fit` value is needed.
- Added that `Dali::Ui::Text::Fit::FromCandidates` returns `Dali::Ui::Text::Fit::None` for an empty candidate list.
- Reworked the `GetLargestConfiguredFontSize` candidate branch to scan all candidates instead of assuming the last vector entry is the largest font size.
- Clarified that `Dali::Ui::Text::Fit::None` is passed to `Dali::Ui::Label::SetTextFit` to clear text fit.
- Clarified that `Dali::Ui::Text::Bevel` is applied with `Dali::Ui::Label::SetTextBevel`, and that `Dali::Ui::Text::Bevel::None` clears bevel style on a label.
- Added supported text-control context for font variation axes: `Dali::Ui::Label`, `Dali::Ui::InputField`, and `Dali::Ui::InputEditor`.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/text/fit/text-fit.h` documents `Dali::Ui::Text::Fit`, `Range`, `Candidate`, `Type`, `None`, `FromRange`, `FromCandidates`, `GetRange`, and `GetCandidates`.
- `repos/dali-ui/dali-ui-foundation/public-api/text/fit/text-fit.cpp` shows candidate vectors are stored as provided and that `FromCandidates` returns `None` when the vector is empty.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h` documents `SetTextFit`, `GetTextFit`, `SetTextBevel`, `GetTextBevel`, direct `Range` and candidate overloads, bounded-layout recommendations, and clear values.
- `repos/dali-ui/dali-ui-foundation/public-api/text/style/bevel.h` documents bevel direction, intensity, light color, shadow color, comparison, and `None`.
- `repos/dali-ui/dali-ui-foundation/public-api/text/font-variation/font-variation-axis.h` documents `Axis`, `SetTag`, `GetTag`, `SetValue`, and `GetValue`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h`, `input-field.h`, and `input-editor.h` document `SetFontVariation` and `GetFontVariation`.
- Samples under `repos/dali-ui/samples/text/` confirm use of `Label::SetTextFit`, `Label::GetTextFit`, `Label::SetTextBevel`, and `SetFontVariation` with axis vectors.

Remaining concerns:
- The guide still focuses on typed value-object construction and inspection. It mentions how to apply those values, but it does not add full view setup examples because the review requested localized edits and code block preservation.
