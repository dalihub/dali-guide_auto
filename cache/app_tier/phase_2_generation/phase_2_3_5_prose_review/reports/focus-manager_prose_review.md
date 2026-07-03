# Focus Manager Prose Review

Changed prose:
- Replaced "owns the app-facing focus operations" with "exposes the app-facing focus operations" because `Dali::Ui::FocusManager::Get()` returns a handle to a singleton, not ownership of focus state.
- Clarified `Dali::Ui::FocusManager::SetClearFocusOnWindowFocusLost()` default behavior and aligned `Dali::Ui::FocusManager::SetDefaultFocusIndicatorEnabled()` with the header statement that it does not change focus state or `FOCUS_INDICATED`.
- Refined `Dali::Ui::FocusManager::RequestFocus()` prose to describe child-first container delegation and fallback to the container itself, and clarified that `Dali::Ui::FocusManager::SetCurrentFocusView()` does not delegate to children.
- Expanded the `Dali::Ui::FocusDirection` list to include `PAGE_UP`, `PAGE_DOWN`, `CLOCKWISE`, and `COUNTER_CLOCKWISE`.
- Clarified focus group behavior: `Dali::Ui::FocusManager::MoveFocus()` traversal is scoped by the focus group, while a deliberate `Dali::Ui::FocusManager::RequestFocus()` outside the group remains a normal programmatic request.
- Changed focus indication prose from generic "hover interaction" to "hover outside the focused view".
- Expanded the last-focus device prose to include all public `Dali::Ui::FocusDevice` values: keyboard, mouse, touch, pen, pointer, wheel, gamepad, programmatic, and unknown.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/focus-manager/focus-manager.h` documents `Get()`, `SetCurrentFocusView()`, `RequestFocus()`, `ClearFocus()`, `ClearFocusIndication()`, focus groups, default focus indication, clear-on-window-focus-lost, and `FocusChangedSignal()`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view-focus-enums.h` defines all `Dali::Ui::FocusDirection` and `Dali::Ui::FocusDevice` enum values.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view-impl.cpp` shows `RequestFocus()` child-first behavior for layout-capable views and default focus eligibility checks.
- `repos/dali-ui/dali-ui-foundation/internal/focus-manager/focus-manager-impl.cpp` confirms direct focus setting, focus change signal emission, focus history behavior, focus group scoping for focus finding, focus indication clearing, and getter/setter storage for clear-on-touch and clear-on-hover.
- `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-FocusManager.cpp` verifies `RequestFocus()` success/failure, container delegation, fallback-to-self, direct `SetCurrentFocusView()` without delegation, and focus group containment for `MoveFocus()` while direct `RequestFocus()` outside the group succeeds.
- `repos/dali-ui/samples/scrollview/scrollview-example.cpp`, `repos/dali-ui/samples/scrollview/scrollview-nofocus-keyscroll.cpp`, and `repos/dali-ui/samples/text/text-input-method-context-example.cpp` show application-style use of `Dali::Ui::FocusManager::FocusChangedSignal()` and `Dali::Ui::FocusManager::SetCurrentFocusView()`.

Remaining concerns:
- The public header describes focus groups as containing "programmatic" focus movement, but the current implementation and UTCs show direct `RequestFocus()` outside a group can succeed. The guide follows implementation and test behavior for application-facing guidance.
