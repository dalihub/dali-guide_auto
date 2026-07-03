# Traits Prose Review

Changed prose:
- Clarified that app code obtains traits through `Dali::Ui::View::AsInteractive()`, `AsSelectable()`, and `AsGroupSelectable()`, not through internal `New()` factories.
- Adjusted examples to start from `Dali::Ui::View` and call the appropriate `As...()` accessor.
- Added source-grounded details for `LongPressedSignal()` consumption and `PseudoDisabledChangedSignal()` behavior.
- Tightened selection and group prose around inherited interactive behavior, parent auto-grouping, named groups, gesture no-op behavior, and non-gesture group clearing.
- Clarified `AttachmentId` usage with `View::SetAttachment()`, `GetAttachment()`, and `DetachAttachment()`.
- Narrowed the `TraitObject` section so it does not imply normal application code can attach arbitrary trait objects through the regular public `View` API.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `AsInteractive()`, `AsSelectable()`, `AsGroupSelectable()`, and typed attachment APIs.
- `repos/dali-ui/dali-ui-foundation/public-api/traits/interactive-trait.h`: interaction state APIs, signal signatures, long-press consume semantics, pseudo-disabled semantics, and internal `New()` note.
- `repos/dali-ui/dali-ui-foundation/public-api/traits/selectable-trait.h`: selectable derives from interactive, emits `SelectionChangedSignal()` only on state changes, and `SetToggleByClickEnabled()` preserves interactive behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/traits/group-selectable-trait.h` and `public-api/views/selection-group.h`: named grouping, parent auto-grouping, single-selection behavior, and gesture no-op semantics.
- `repos/dali-ui/dali-ui-foundation/public-api/traits/trait-id.h` and `attachment-id.h`: one-time static allocation guidance and public comparison/value APIs.
- `repos/dali-ui/samples/group-selectable-trait/group-selectable-trait-group-name-example.cpp`: named groups spanning different parents and selection through member traits.
- `repos/dali-ui/samples/attachment/my-button-example.cpp`: static `AttachmentId` and typed view attachment usage.
- UTCs for interactive, selectable, and group-selectable traits confirmed idempotent `As...()` accessors, `DownCast()` behavior, selection signal behavior, toggle-by-click behavior, and group no-op behavior.

Remaining concerns:
- `Dali::Ui::TraitObject` exposes lifecycle hooks publicly, but the ordinary application-facing `View` API does not expose a general public `SetTrait()`/`GetTrait()` path. The guide now scopes this section to lower-level view-owned extensions instead of presenting it as a routine app pattern.
