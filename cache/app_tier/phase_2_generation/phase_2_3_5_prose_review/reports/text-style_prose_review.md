# Text Style Prose Review

Changed prose:
- Clarified that configured style values are passed to text controls in a `Dali::Ui::View` tree, and named `Dali::Ui::Label` typed style methods, instead of implying that base `Dali::Ui::View` itself owns all text-style setters.
- Replaced “baseline decoration” with “underline decoration” to avoid specifying layout behavior not stated by the public API.
- Rephrased shadow prose from “displaced text shadow” to “text shadow” because zero-offset shadows are valid in samples.
- Rephrased outline prose to “configure a text outline” for closer alignment with public header wording.
- Rephrased bevel prose to “can create a raised or engraved-looking effect” to avoid overclaiming a guaranteed rendering result.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/text/style/underline.h`, `line-through.h`, `shadow.h`, `outline.h`, and `bevel.h` define the value-type style classes, typed setters/getters, comparison operators, and immutable `None()` values.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h` exposes `SetTextUnderline`, `SetTextShadow`, `SetTextOutline`, `SetTextLineThrough`, and `SetTextBevel`, with `None()` values documented as clear values.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/input-field.h` and `input-editor.h` expose typed underline, shadow, outline, and line-through setters/getters.
- `repos/dali-ui/samples/text/text-style-example.cpp`, `text-style-bevel-example.cpp`, and `text-style-clear-example.cpp` show app-facing usage with `Label`, `InputField`, `StackLayout`, typed style objects, and `None()` clearing.

Remaining concerns:
- The guide keeps helper-style code blocks rather than adding a full view-tree application example, because `preserve_code_blocks` and localized prose edits were requested.
- The guide mentions `Label` for the full style surface; other text controls support a subset, so examples for those controls should stay feature-specific if expanded later.
