# View Prose Review

Changed prose:
- Clarified `Dali::Ui::LayoutMode::STANDALONE`: it excludes the view from parent accumulation, spacing, and index calculations while using requested position APIs. This matches `layout-types.h` and standalone samples that use `SetRequestedPositionX()` / `SetRequestedPositionY()`.
- Changed "focus outlines" to "border-style outlines" because `SetBorderline*()` configures border visuals and does not by itself define focus behavior.
- Clarified `Dali::Ui::View::AsInteractive()` wording: it attaches or reuses `Dali::Ui::InteractiveTrait`, then signal connections are made on the trait.
- Clarified arrange-callback RTL behavior: callbacks arrange non-standalone children in a left-to-right frame and the framework mirrors direct non-standalone children for right-to-left layout.
- Clarified that `CornerRadius()` animation takes a `Dali::Vector4`.

Code-local accuracy edits:
- Made `PressFeedback` inherit `Dali::ConnectionTracker`, matching the interaction signal connection pattern used in samples and the `InteractiveTrait` helper documentation.
- Removed unused parameter names from small callback examples instead of adding no-op suppression lines.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `View::New()`, typed setters/getters, focus APIs, `AsInteractive()`, attachment APIs, layout callbacks, layout direction behavior, and animation entry points.
- `repos/dali-ui/dali-ui-foundation/public-api/layouts/layout-types.h`: `LayoutMode::STANDALONE`, `MeasureCallback`, `ArrangeCallback`, `LayoutRect`, and `MeasuredSize`.
- `repos/dali-ui/dali-ui-foundation/public-api/traits/interactive-trait.h`: `ConnectClickedSignal()` and `ConnectPressedChangedSignal()` signatures.
- `repos/dali-ui/dali-ui-foundation/public-api/animation/view-animation-bridge.autogen.h` and `view-animation-spec.autogen.h`: typed animation methods and `CornerRadius(const Vector4&, ...)`.
- `repos/dali-ui/samples/layoutmodestandalone/view-standalone-example.cpp`, `repos/dali-ui/samples/animation/animation-example.cpp`, and `repos/dali-ui/samples/attachment/attachment-example.cpp`: concrete usage patterns for standalone positioning, typed animation, and typed attachments.

Remaining concerns:
- The examples are guide snippets rather than complete applications; they assume the usual dali-ui includes and namespace availability.
- `Dali::Ui::View` inherits lower-level actor functionality, but the guide intentionally keeps examples on the dali-ui typed API surface.
