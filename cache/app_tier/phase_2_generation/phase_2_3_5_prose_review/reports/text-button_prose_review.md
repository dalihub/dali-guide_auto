# Text Button Prose Review

Changed prose:
- Revised the creation guidance from a single `Dali::Ui::TextButton::New` style-based path to “one of the `New` overloads.”
- Changed “pass an initialized `Dali::Ui::TextButtonStyle`” to apply only when the screen owns a style.
- Added a localized sentence noting that `Dali::Ui::TextButton::New` can take initial text directly.
- Preserved the existing section structure and code blocks.

Source evidence:
- `repos/dali-ui/dali-ui-components/public-api/text-button.h` declares `New()`, `New(TextButtonStyle)`, `New(const Dali::String&)`, and `New(const Dali::String&, TextButtonStyle)`.
- `repos/dali-ui/dali-ui-components/public-api/text-button.cpp` implements the text overloads by creating a button and calling `SetText`.
- `repos/dali-ui/automated-tests/src/dali-ui-components/utc-Dali-TextButton.cpp` verifies empty-handle construction, text creation, style creation, default centered alignment, downcast behavior, text color, font, and underline APIs.
- `repos/dali-ui/dali-ui-components/internal/text-button-impl.cpp` confirms text, color, font, alignment, and underline setters delegate to the internal label while remaining exposed through `Dali::Ui::TextButton`.

Remaining concerns:
- The guide keeps the existing `Dali::Ui::DummyComponent` host examples because they are public API and already in the draft, but app developers may usually host controls in their application’s own `Dali::Ui::View` hierarchy rather than using `DummyComponent`.
