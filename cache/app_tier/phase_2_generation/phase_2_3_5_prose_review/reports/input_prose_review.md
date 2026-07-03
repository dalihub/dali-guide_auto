# Input Prose Review

Changed prose:
- Reworded the overview and first handler paragraph to say `Dali::Ui::InputEvent` is passed with dali-ui view interaction signals, matching `InteractiveTrait` signal signatures.
- Narrowed “same handler” to “same state-change handler” for `IsProgrammatic()` guidance.
- Changed the `Programmatic()` description from “concrete input payload” to “concrete input event,” matching the public header wording.
- Changed the `WithCancellation()` paragraph to describe the result as a copy with the cancellation flag set.
- Added a localized note that `Dali::Ui::InputEvent::New()` has touch, key, tap, long-press, and wheel overloads, while preserving the wheel-focused section and example.
- Reworded the wheel cancellation paragraph so it does not imply that wheel interruption is automatic.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/traits/interactive-trait.h:104`, `:127`, and `:140` define interaction signals that pass `View` and `InputEvent`.
- `repos/dali-ui/dali-ui-foundation/public-api/input/input-event.h:90-98` documents `Programmatic()` as a shared event with `InputEventType::NONE`.
- `repos/dali-ui/dali-ui-foundation/public-api/input/input-event.h:100-138` lists `New()` overloads for touch, key, tap, long-press, and wheel events.
- `repos/dali-ui/dali-ui-foundation/public-api/input/input-event.h:168-175` documents `WithCancellation()` as a copy that preserves payload and origin flags.
- `repos/dali-ui/dali-ui-foundation/internal/input-event-impl.cpp:145-172` asserts that typed payload getters match their corresponding `InputEventType`.

Remaining concerns:
- No code blocks were changed. They remain source-consistent, but they were not compiled as standalone snippets in this read-only review environment.
