# Styles Prose Review

Changed prose:
- Clarified that application code should use the public `Dali::Ui::UiStyleSheet` handle and that `Dali::Ui::Internal::UiStyleSheetImpl` is an implementation detail.
- Replaced vague configuration timing with `Dali::Ui::UiConfig::Apply()` and assertion behavior after freeze.
- Adjusted default override wording: overriding `Dali::Ui::TextButtonStyle::DefaultKey` changes the style returned by `Dali::Ui::TextButtonStyle::Default`.
- Added the `Dali::Ui::UiConfig::Apply()` requirement for `Dali::Ui::TextButtonStyle::DefaultPreset`.
- Corrected fallback prose: `Dali::Ui::TextButtonStyle::Default` performs fallback to `DefaultPreset`; direct `UiStyleSheet::GetStyle` callers receive an uninitialized handle and may choose that fallback manually.
- Corrected caching prose from "first successful lookup" to "first lookup" and noted that empty or type-mismatched results are cached as uninitialized results.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/styles/ui-style-sheet.h` documents `UiStyleSheet` as a collection of creators keyed by `UiStyleKey`, mutable until frozen by `UiConfig::Apply()`, with `SetStyle()` assertion after freeze.
- `repos/dali-ui/dali-ui-foundation/public-api/styles/ui-style-sheet.cpp` implements lazy creator invocation, recursive-resolution assertion, cached valid results, and cached empty/invalid results.
- `repos/dali-ui/dali-ui-foundation/public-api/styles/ui-style.h` defines `UiStyleCreator` as `UiStyle (*)()` and states capture-less lambdas are supported while stateful callables are not.
- `repos/dali-ui/dali-ui-components/public-api/styles/text-button-style.h` and `.cpp` define `DefaultKey`, `DefaultPreset`, `Default`, `Configure`, typed getters, and rvalue-qualified `Builder::Build()`.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-UiStyle.cpp` verifies freeze behavior, creator caching, missing-key results, empty-result caching, wrong-type caching, and recursive resolution assertions.
- `repos/dali-ui/automated-tests/src/dali-ui-components/utc-Dali-TextButton.cpp` verifies text button style builder values, `Configure`, default key behavior, and default preset values.

Remaining concerns:
- Code examples were preserved as requested and not compiled in this review pass.
- The guide uses small standalone helper functions, so examples that call `DefaultPreset()` or resolve style sheets assume they run after `Dali::Ui::UiConfig::Apply()`.
