# Types Prose Review

Changed prose:
- Tightened the overview to say these types support typed APIs instead of raw actor property access.
- Clarified that `Dali::Ui::UiColor` can hold direct RGBA values or a theme color ID.
- Clarified that `Dali::Ui::Shadow` is consumed by `Dali::Ui::View::SetShadow`.
- Reworded the cutout policy paragraph to match the header: it controls whether the View bounds and corner area is removed from the shadow.
- Changed the `Shadow::None()` guidance to say it is passed to `Dali::Ui::View::SetShadow` to clear shadows, and retained the warning not to inspect or mutate it.
- Made `Dali::Ui::ViewState` description more precise as a bitmask value.
- Strengthened the `Dali::Ui::UniqueAny` payload-type warning to match the header note about cross-translation-unit type identity.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/types/shadow.h`: `Shadow` constructors, fluent setters/getters, `None()`, and the View-bounds/corner-property cutout description.
- `repos/dali-ui/dali-ui-foundation/public-api/types/shadow.cpp`: `Shadow::None()` asserts on property access and mutation, while equality comparison supports no-shadow values.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `View::SetShadow(const Shadow&)` accepts `Shadow::None()` to clear all View shadows.
- `repos/dali-ui/dali-ui-foundation/public-api/types/ui-color.h`: `UiColor` supports direct RGBA, hex RGB, `Vector4`, and string color IDs resolved from the current theme.
- `repos/dali-ui/dali-ui-foundation/public-api/types/callback.h`: `Callback` is move-only, supports free and member function `New` overloads, `operator bool`, and `Invoke`.
- `repos/dali-ui/dali-ui-foundation/public-api/types/view-state.h`: `ViewState` is a bitmask value with predefined states and query/operators.
- `repos/dali-ui/dali-ui-foundation/public-api/types/unique-any.h`: `UniqueAny` is move-only, owns a stored value, supports `Get`, `Detach`, and warns against local or anonymous-namespace value types across translation units.

Remaining concerns:
- No code blocks were rewritten; examples were checked against public signatures but not compiled in this read-only review session.
