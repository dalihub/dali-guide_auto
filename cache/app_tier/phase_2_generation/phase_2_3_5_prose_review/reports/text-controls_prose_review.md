# Text Controls Prose Review

Changed prose:
- Clarified the overview wording from "surface" to "controls" for application-facing text display and input.
- Tightened the control-choice sentence to say each control derives from `Dali::Ui::View`.
- Revised the markup note to avoid implying a strict ordering requirement beyond enabling `SetMarkupEnabled(true)` for markup interpretation.
- Expanded the `SetAutoGrowEnabled(true)` sentence to state that only `WRAP_CONTENT` dimensions respond to text changes, while fixed-size and `MATCH_PARENT` dimensions keep normal layout behavior.
- Replaced the broad "Input controls" wording with explicit `Dali::Ui::InputField` and `Dali::Ui::InputEditor`.
- Narrowed "getter APIs" to "Style getter APIs" in the toolbar/inspector paragraph.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h`: `Dali::Ui::Label` is a non-editable `View`, supports `New(const Dali::String&)`, typed text, font, line wrap, overflow, markup, and property APIs.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/input-field.h`: `Dali::Ui::InputField` is a single-line editable `View`, supports placeholder, cursor, selection, password, font, text scale, and property APIs.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/input-editor.h`: `Dali::Ui::InputEditor` is a multi-line editable `View`; `SetAutoGrowEnabled()` affects measured size only for `WRAP_CONTENT`; cursor positions are character indexes; line count, cursor, selection, and font APIs are public typed methods.
- `repos/dali-ui/dali-ui-foundation/public-api/text/text-enumerations.h`: confirms `Text::Alignment`, `Text::LineWrapMode`, `Text::LineHeightMode`, `Text::OverflowMode`, `Text::PasswordMode`, `Text::FontWeight`, `Text::FontWidth`, and `Text::FontSlant` values used in examples.
- `repos/dali-ui/dali-ui-foundation/public-api/types/ui-color.h`: confirms `Dali::Ui::UiColor(uint32_t rgb, float a = 1.0f)` used in examples.
- `repos/dali-ui/samples/text/text-example.cpp`, `text-input-field-example.cpp`, and `text-input-editor-example.cpp`: confirm sample usage of typed setters for text layout, cursor, selection, password mode, line wrap, and auto grow.

Remaining concerns:
- The snippets were reviewed against public headers and samples, but no standalone compile pass was run for the generated guide examples.
