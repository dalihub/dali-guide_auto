# Configuration Prose Review

Changed prose:
- Reframed the overview around startup and `Apply()` instead of saying configuration must happen before any `Dali::Ui::View` creation.
- Clarified that `Apply()` freezes the config, `GetCurrent()` requires an applied config, and unit conversions become available after configuration is applied.
- Added `Dali::Ui::UiConfig::SetScalingFactor()` to the display/scaling discussion and clarified `GetDpiFactor()` / `GetScaledDpiFactor()` meanings.
- Clarified text font scale controls, ambiguous press units, key long-press threshold semantics, and `Dali::Ui::UiConfig::SetLabelAsyncRendering()`.
- Added a short theme-change note using `Dali::Ui::UiThemeManager::ThemeChangedSignal()`.
- Tightened color lookup and binding prose: `GetColor()` not-found behavior, binding registration precondition, `SetBindingColor()` no-op behavior, and `InvalidateCache()` use.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/configuration/ui-config.h` documents `UiConfig::New()`, `Apply()`, freeze behavior, default DPI values, typed setters/getters, system font size scales, marquee defaults, ambiguous press settings, and `GetCurrent()` preconditions.
- `repos/dali-ui/dali-ui-foundation/public-api/configuration/ui-config.cpp` enforces one-time `Apply()`, `HasCurrent()`, `GetCurrent()`, and built-in `DefaultViewInitializer()` behavior.
- `repos/dali-ui/dali-ui-foundation/provider-api/ui-config-impl.cpp` confirms defaults such as DPI `160`, baseline DPI `160`, scaling factor `1.0f`, system font scale defaults, marquee defaults, key long-press threshold, and freeze assertions.
- `repos/dali-ui/dali-ui-foundation/public-api/configuration/ui-color-manager.h` documents color lookup, override callbacks, binding APIs, no-op behavior for missing bindings, and cache invalidation.
- `repos/dali-ui/dali-ui-foundation/public-api/configuration/ui-theme-manager.h` documents `Dali::Ui::UiThemeManager::ThemeChangedSignal()` and theme loader creation after `UiConfig::Apply()`.
- `repos/dali-ui/dali-ui-foundation/public-api/types/ui-color.h` confirms `Dali::Ui::UiColor` can hold direct RGBA or theme color IDs resolved at runtime.

Remaining concerns:
- Code examples were reviewed against public headers and implementation signatures, but were not compiled as standalone snippets in this read-only prose review.
