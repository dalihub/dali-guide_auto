# Text Fit Prose Review

Changed prose:
- Replaced generic “dali-ui text view” / “view” wording with `Dali::Ui::Label` / “label” where the public API surface is specifically `Dali::Ui::Label::SetTextFit()` and `Dali::Ui::Label::GetTextFit()`.
- Added a localized note that `Dali::Ui::Label::SetTextFit()` applies the constructed fit configuration.
- Tightened bounded-size guidance to “bounded label size” and clarified that range-based fitting follows the current line-height mode and value.
- Updated the readback section to start from `Dali::Ui::Label::GetTextFit()`.
- Revised the candidate branch in `GetMinimumConfiguredFontSize()` so it actually returns the minimum configured candidate font size instead of assuming the first candidate is the minimum.
- Changed “you can move a `Dali::Ui::Text::Fit`” to “you can copy or move” because the public type supports both copy and move operations.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/text/fit/text-fit.h`: defines `Dali::Ui::Text::Fit`, `Range`, `Candidate`, `Type`, `None()`, `FromRange()`, `FromCandidates()`, `GetType()`, `GetRange()`, and `GetCandidates()`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/text-controls/label.h`: documents `Dali::Ui::Label::SetTextFit()` overloads, `Dali::Ui::Label::GetTextFit()`, bounded layout-size recommendation, empty candidate vector clearing behavior, and WRAP_CONTENT notes.
- `repos/dali-ui/dali-ui-foundation/integration-api/label-impl.cpp`: confirms `SetTextFit(Text::Fit::None())` clears text fit, range and candidate modes are mutually applied, empty candidate vectors clear text fit, and `GetTextFit()` returns the current mode.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-TextValueTypes.cpp`: confirms value-object copy/move behavior, `FromCandidates()` with an empty vector returns `NONE`, and wrong getters assert.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-Label.cpp`: confirms `Label::SetTextFit()` and `Label::GetTextFit()` behavior for range, candidates, `None()`, and empty candidates.
- `repos/dali-ui/samples/text/text-fit-example.cpp` and `repos/dali-ui/samples/text/text-fit-candidate-example.cpp`: show app-facing usage with `Dali::Ui::Label`, `SetTextFit()`, `GetTextFit()`, bounded sizes, range values, candidate vectors, and clearing with `Text::Fit::None()`.

Remaining concerns:
- The guide remains focused on `Dali::Ui::Text::Fit` value construction and readback. It now names `Dali::Ui::Label::SetTextFit()`, but it does not add a full label setup example because the review rules prefer localized edits and code-block preservation.
