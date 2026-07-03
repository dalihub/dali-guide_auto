# Animation Prose Review

Changed prose:
- Clarified `Dali::Ui::ViewAnimationBridge` coverage to match generated methods: background color, opacity, position, scale, size, shadow blur/opacity, corner, and border values.
- Replaced broad inherited-property wording with exact internal property owners used by the implementation, including `Dali::Actor::Property::POSITION_X`, `POSITION_Y`, `SCALE_X`, and `SCALE_Y`.
- Changed the duration guidance to mention both `Dali::Animation::New()` and `Dali::Animation::New(0.0f)`.
- Corrected the easing section: typed `Dali::Ui::View` animation methods take an alpha argument and default to `Dali::AlphaFunction()`, so `Dali::Animation::SetDefaultAlphaFunction` should not be presented as the way to affect omitted alpha arguments on typed view entries.
- Updated the related code block from `UseAnimationDefaultEasing` to `UseSharedEasing`, passing one shared `Dali::AlphaFunction` explicitly.
- Changed "restart" to "play again" in playback prose to avoid implying a dedicated `Restart` API.
- Changed relative motion wording from "current animated value" to "current property value".

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h` declares `Dali::Ui::View::Animate` and `Dali::Ui::View::NewAnimationSpec`.
- `repos/dali-ui/dali-ui-foundation/public-api/animation/view-animation-bridge.autogen.h` declares typed bridge methods and their `Duration`, `AlphaFunction`, and delay parameters.
- `repos/dali-ui/dali-ui-foundation/public-api/animation/view-animation-bridge.autogen.cpp` applies typed bridge entries and extends animation duration from `delay + duration`.
- `repos/dali-ui/dali-ui-foundation/public-api/animation/view-animation-spec.autogen.h` and `.cpp` define `Dali::Ui::ViewAnimationSpec` and `ApplyTo`.
- `repos/dali-ui/dali-ui-foundation/internal/animation/view-animation-spec-impl.cpp` stores spec entries, extends animation duration on apply, and maps position, size, scale, opacity, corner, and border entries to concrete properties.
- `repos/dali-ui/dali-ui-foundation/public-api/animation/duration.h` defines `Dali::Ui::Duration` as seconds and provides `_ms` / `_s` literals.
- `repos/dali-core/dali/public-api/animation/animation.h` and `.cpp` define `Dali::Animation::New`, `Play`, `Pause`, `Stop`, `GetState`, `SetLooping`, `SetLoopingMode`, `SetSpeedFactor`, `SetEndAction`, `SetDisconnectAction`, and `SetDefaultAlphaFunction`.
- `repos/dali-core/dali/internal/event/animation/animation-impl.cpp` shows default alpha is used by core overloads that omit alpha, while alpha-taking overloads use the supplied `AlphaFunction`.

Remaining concerns:
- The examples are API snippets rather than complete buildable files; they assume the usual DALi includes and namespace qualification already used by the guide.
- Position and size typed animations drive rendered actor properties, while requested layout setters remain the layout input API. The guide keeps this distinction brief to preserve localized edits.
