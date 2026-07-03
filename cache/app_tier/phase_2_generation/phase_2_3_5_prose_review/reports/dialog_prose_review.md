# Dialog Prose Review

Changed prose:
- Clarified that `Dali::Ui::AlertDialog` and `Dali::Ui::Dialog` are handle types that can be placed as `Dali::Ui::View` objects.
- Added that an empty action button list clears the alert footer.
- Changed “owned as dialog content” to “kept as child views” to match the implementation’s add/remove child behavior without overstating ownership semantics.
- Added the default `Dali::Ui::LayoutAlignment::FILL` value.
- Added that `Dali::Ui::DialogContainer` does not impose modal content positioning; the modal view keeps its own layout parameters.
- Tightened scrim signal wording: the built-in scrim emits on tap, and a replacement scrim must be click-capable for `Dali::Ui::DialogContainer::ScrimClickedSignal` to fire.
- Updated scrim signal examples to connect `Dali::Ui::DialogContainer::ScrimClickedSignal` to a callback and to use the container parameter.
- Restored the missing closing code fence at the end of the draft.

Source evidence:
- `repos/dali-ui/dali-ui-components/public-api/dialog/dialog.h`: `Dali::Ui::Dialog` derives from `Dali::Ui::View`, exposes section setters/getters, spacing, and layout alignment.
- `repos/dali-ui/dali-ui-components/public-api/dialog/alert-dialog.h`: `Dali::Ui::AlertDialog` derives from `Dali::Ui::Dialog` and exposes title, message, and action button APIs.
- `repos/dali-ui/dali-ui-components/public-api/dialog/dialog-container.h`: `Dali::Ui::DialogContainer` owns scrim/modal slots and exposes `ScrimClickedSignalType = Signal<void(DialogContainer)>`.
- `repos/dali-ui/dali-ui-components/integration-api/dialog/dialog-impl.cpp`: sections are detached and re-added in header/body/footer order; empty handles clear sections; default spacing is `0.0f`; alignment is applied through stack layout params.
- `repos/dali-ui/dali-ui-components/integration-api/dialog/alert-dialog-impl.cpp`: empty title/message clear header/body, and empty action button list clears footer.
- `repos/dali-ui/dali-ui-components/integration-api/dialog/dialog-container-impl.cpp`: default scrim is an interactive dim view; modal content is raised above the scrim; custom scrims are connected to click handling only when downcastable to an interactive view.
- `repos/dali-ui/automated-tests/src/dali-ui-components/utc-Dali-Dialog.cpp`, `utc-Dali-AlertDialog.cpp`, and `utc-Dali-DialogContainer.cpp`: confirm getters, clearing, replacement, section order, default scrim, and signal availability.
- `repos/dali-ui/samples/dialog/dialog-example.cpp` and `repos/dali-ui/samples/navigator/navigator-example.cpp`: confirm app-facing use of `AlertDialog`, inherited dialog layout APIs, empty message toggling, and modal presentation through `DialogContainer`.

Remaining concerns:
- No build or doc generator run was performed; this review is source-grounded from headers, implementation, samples, and UTCs only.
