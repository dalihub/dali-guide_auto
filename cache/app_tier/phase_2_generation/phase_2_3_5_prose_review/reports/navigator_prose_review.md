# Navigator Prose Review

Changed prose:
- Reworded the default-constructor note to say a default-constructed `Dali::Ui::Navigator` is an empty handle.
- Clarified `Dali::Ui::Navigator::NavigateBack` flow: it checks the registered handler for the current top modal or page before dismissing a modal or popping a page, and it only pops navigation pages when more than one page exists.
- Reworded `Dali::Ui::Navigator::SetBackHandler` guidance from page-specific to view-specific so it matches the `Dali::Ui::View` parameter and observed modal behavior.
- Clarified the modal `NavigateBack` sentence to account for a modal back handler consuming Back.

Source evidence:
- `repos/dali-ui/dali-ui-components/public-api/navigator/navigator.h` defines `Dali::Ui::Navigator` as a `Dali::Ui::View`, exposes `New`, stack APIs, modal APIs, `NavigateBack`, `SetBackHandler`, and the page/transition signal callback types.
- `repos/dali-ui/dali-ui-components/integration-api/navigator/navigator-impl.cpp` shows `NavigateBack` checks the top modal handler before `PopModal(true)`, then checks the top navigation page handler before `Pop(true)` when the navigation stack has more than one page.
- `repos/dali-ui/automated-tests/src/dali-ui-components/utc-Dali-Navigator.cpp` confirms empty default construction, `Pop` of the last page, empty-handle returns, bottom-indexed stack lookup, modal priority in `GetCurrentView`, `NavigateBack` single-page behavior, back-handler consumption, and `Clear` results.
- `repos/dali-ui/samples/navigator/navigator-example.cpp` shows app-facing usage with `Navigator::New`, `Push`, `Pop`, `PushModal`, `PopModal`, `NavigateBack`, and `TransitionFinishedSignal`.

Remaining concerns:
- No code blocks were changed. The review focused on source-grounded prose corrections.
- The guide still omits some lower-level edge behavior, such as duplicate or cross-stack push rejection, to keep the edits localized and preserve the existing guide flow.
