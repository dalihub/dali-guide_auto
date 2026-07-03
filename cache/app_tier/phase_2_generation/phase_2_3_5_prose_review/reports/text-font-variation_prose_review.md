# Text Font Variation Prose Review

Changed prose:
- Revised the opening paragraph to say font variation configures axes on dali-ui text controls, while `Dali::Ui::Text::FontVariation::Axis` describes one axis.
- Tightened the axis setup paragraph from “the axis has” to “use a four-character OpenType tag” and kept `SetTag` / `SetValue` as the typed API path.
- Clarified that reusable presets are passed to text controls with `SetFontVariation`.
- Added a localized `SetFontVariation` example using `Dali::Ui::Label`, `Dali::Ui::InputField`, `Dali::Vector`, and typed setters.
- Clarified that the vector overload replaces previously set font variation axes.
- Qualified preset reuse with “when both controls use a variable font family that supports those axes.”

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/text/font-variation/font-variation-axis.h` documents `Axis`, `SetTag`, `GetTag`, `SetValue`, `GetValue`, and copy assignment.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h` and `input-field.h` document `SetFontVariation(const Dali::Vector<Text::FontVariation::Axis>&)`, string overloads, and `GetFontVariation`.
- `repos/dali-ui/samples/text/text-font-variation-example.cpp` applies axis vectors to `Label` and `InputField` with `SetFontVariation`.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-TextValueTypes.cpp` verifies tag/value setters, getters, copy construction, and copy assignment.

Remaining concerns:
- No repository evidence in the reviewed public headers guarantees a visible rendering change for unsupported tags or fonts, so the guide keeps that behavior conditional.
