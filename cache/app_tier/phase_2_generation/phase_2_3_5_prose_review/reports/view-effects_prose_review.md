# View Effects Prose Review

Changed prose:
- Tightened the overview to describe state overlays, disabled-state opacity, recoil, rounded overlay handling, and layered shadows without implying that corner radius itself is feedback.
- Clarified that `Dali::Ui::OverlayEffect` also handles disabled-state opacity and suppresses the default focus indicator while attached.
- Changed the `Plain()` explanation to say it follows the resolved target `View`, matching `SetStateEffectTarget()` behavior.
- Added the `Dali::Ui::View::SetStateEffectTarget()` constraint that the target must be the owner view or a descendant.
- Clarified `Dali::Ui::StateEffect::None()` precedence only for views with no explicit `StateEffect`.
- Added the `Dali::Ui::StateEffect::DefaultForInteractive()` precondition that `Dali::Ui::UiConfig::Apply()` must have been called.
- Updated the downcast example to take `Dali::BaseHandle`, matching the stated use case.
- Clarified that applying an empty `Dali::Ui::ShadowStack` clears shadows because `SetShadow(const ShadowStack&)` replaces the current stack.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/effects/overlay-effect.h`: `OverlayEffect` pressed/focus behavior, presets, target handling, focus indicator suppression, builder behavior, and `RecoilScope`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/effects/overlay-effect.cpp`: preset construction, builder consumption, explicit corner-radius setters disabling target-corner following.
- `repos/dali-ui/dali-ui-foundation/internal/state-effects/overlay-effect-impl.cpp`: disabled opacity handling, target resolution, overlay corner application, recoil child limits.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h` and `view-impl.cpp`: `SetStateEffect()`, `SetStateEffectTarget()`, target fallback, target descendant assertion, `SetShadow()` replacement behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/views/effects/state-effect.h`: `None()`, `DefaultForInteractive()`, and `DownCast()` contracts.
- `repos/dali-ui/dali-ui-foundation/public-api/views/effects/shadow-stack.h` and `utc-Dali-View.cpp`: ordered stack, `Add()`, `Clear()`, copy behavior, and replacement/clear behavior.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-InteractiveView.cpp` and `utc-Dali-StateEffect.cpp`: runtime validation for overlay target behavior, corner following, recoil scope, `None()`, default focus indicator suppression, and default state effects.

Remaining concerns:
- The guide does not include a disabled-state code sample; this keeps the review localized and avoids expanding into broader view state management.
- Exact internal animation constants and disabled opacity factors were not documented because they are implementation details rather than stable app-facing API contracts.
