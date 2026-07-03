# Render Effects Prose Review

Changed prose:
- Clarified that `Dali::Ui::View::SetRenderEffect()` clears an existing effect before assigning the new effect, and that the new effect is initialized and activated.
- Added a short `Dali::Ui::BackgroundBlurEffect::SetSourceActor()` / `SetStopperActor()` scoping note, including the parent requirement and non-retained actor handles.
- Tightened the cached blur completion paragraph to distinguish initial application from `Dali::Ui::RenderEffect::Refresh()` rebuilds.
- Corrected “an `Dali::AlphaFunction`” to “a `Dali::AlphaFunction`”.
- Added the animation constraint that blur strength and opacity animations require `SetBlurOnce(false)`.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/render-effects/render-effect.h`: `RenderEffect` owner-view model and `Activate()`, `Deactivate()`, `Refresh()`, `IsActivated()`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h` and `repos/dali-ui/dali-ui-foundation/public-api/views/view-impl.cpp`: public render-effect APIs and replacement behavior through `ClearRenderEffect()` before setting the new effect.
- `repos/dali-ui/dali-ui-foundation/public-api/render-effects/gaussian-blur-effect.h` and `background-blur-effect.h`: blur radius, downscale clamp, dither clamp, `FinishedSignal()`, and animation method contracts.
- `repos/dali-ui/dali-ui-foundation/internal/render-effects/gaussian-blur-effect-impl.cpp` and `background-blur-effect-impl.cpp`: animation methods clamp values but return early when `mBlurOnce` is true.
- `repos/dali-ui/dali-ui-foundation/public-api/render-effects/mask-effect.h` and `mask-effect-impl.cpp`: mask modes, mask source view, and target/source once behavior.
- Samples checked: `samples/background-blur-dither/background-blur-dither-example.cpp`, `samples/ui-scale/ui-scale-example.cpp`, and `samples/text/text-cutout-mask-example.cpp`.

Remaining concerns:
- The code snippets remain illustrative and assume the target view is already in a scene and has a valid size before activation; this matches sample usage but is not restated in the guide.
- `SetSourceActor()` and `SetStopperActor()` expose `Dali::Actor` handles by signature, so the guide mentions actor handles only where required by the public API.
