---
title: Focus Manager
sidebar_label: Focus Manager
category: input-interaction
---

# Focus Manager

`Dali::Ui::FocusManager` controls which `Dali::Ui::View` has keyboard focus, how focus moves, and how focus changes are observed in a dali-ui application.

## Table of Contents

- [Getting the Focus Manager](#getting-the-focus-manager)
- [Requesting and Clearing Focus](#requesting-and-clearing-focus)
- [Moving Focus Through a View Tree](#moving-focus-through-a-view-tree)
- [Containing Focus with Focus Groups](#containing-focus-with-focus-groups)
- [Managing Focus Indication](#managing-focus-indication)
- [Reacting to Focus Changes](#reacting-to-focus-changes)

## Getting the Focus Manager

Use the singleton returned by `Dali::Ui::FocusManager::Get()` whenever application code needs to read or change focus state. The returned `Dali::Ui::FocusManager` handle exposes the app-facing focus operations; keep focus targets as `Dali::Ui::View` objects.

The target views used below are assumed to be initialized, focusable, enabled, visible, and already added to the scene.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

bool ConfigureApplicationFocus()
{
  Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();

  focusManager.SetDefaultFocusIndicatorEnabled(true);
  focusManager.SetClearFocusOnWindowFocusLost(true);
  focusManager.SetClearFocusIndicationOnTouch(true);
  focusManager.SetClearFocusIndicationOnHover(true);

  return focusManager.IsDefaultFocusIndicatorEnabled() &&
         focusManager.GetClearFocusOnWindowFocusLost() &&
         focusManager.IsClearFocusIndicationOnTouchEnabled() &&
         focusManager.IsClearFocusIndicationOnHoverEnabled();
}
```

`Dali::Ui::FocusManager::SetClearFocusOnWindowFocusLost()` controls whether focus is cleared when the window loses focus, and this behavior is enabled by default. `Dali::Ui::FocusManager::SetDefaultFocusIndicatorEnabled()` controls only the default focus indicator managed by `Dali::Ui::FocusManager`; it does not change focus state or the `FOCUS_INDICATED` state.

## Requesting and Clearing Focus

Use `Dali::Ui::FocusManager::RequestFocus()` for normal application focus requests. For container views such as a `Dali::Ui::Layout`, it tries eligible descendants first and falls back to the container itself if the container can receive focus. Use `Dali::Ui::FocusManager::SetCurrentFocusView()` when the exact `Dali::Ui::View` must receive focus directly without child delegation.

```cpp
bool FocusPreferredView(Dali::Ui::View preferredView, Dali::Ui::View fallbackView)
{
  Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();

  if(focusManager.RequestFocus(preferredView))
  {
    return true;
  }

  return focusManager.SetCurrentFocusView(fallbackView);
}

Dali::Ui::View GetFocusedView()
{
  return Dali::Ui::FocusManager::Get().GetCurrentFocusView();
}

void ClearApplicationFocus()
{
  Dali::Ui::FocusManager::Get().ClearFocus();
}
```

`Dali::Ui::FocusManager::GetCurrentFocusView()` returns the currently focused `Dali::Ui::View`, or an empty handle when no view is focused. `Dali::Ui::FocusManager::ClearFocus()` removes focus from the current view and emits the focus changed signal with no new focused view.

## Moving Focus Through a View Tree

`Dali::Ui::FocusManager::MoveFocus()` asks the focus system to move from the current view in the given traversal direction. `Dali::Ui::FocusManager::MoveFocusBackward()` returns to the previous focus entry tracked by the focus manager.

```cpp
bool MoveFocusDown()
{
  return Dali::Ui::FocusManager::Get().MoveFocus(Dali::Ui::FocusDirection::DOWN);
}

bool MoveFocusInDirection(Dali::Ui::FocusDirection direction)
{
  return Dali::Ui::FocusManager::Get().MoveFocus(direction);
}

void RestorePreviousFocus()
{
  Dali::Ui::FocusManager::Get().MoveFocusBackward();
}
```

`Dali::Ui::FocusDirection` values include `Dali::Ui::FocusDirection::LEFT`, `Dali::Ui::FocusDirection::RIGHT`, `Dali::Ui::FocusDirection::UP`, `Dali::Ui::FocusDirection::DOWN`, `Dali::Ui::FocusDirection::PAGE_UP`, `Dali::Ui::FocusDirection::PAGE_DOWN`, `Dali::Ui::FocusDirection::FORWARD`, `Dali::Ui::FocusDirection::BACKWARD`, `Dali::Ui::FocusDirection::CLOCKWISE`, and `Dali::Ui::FocusDirection::COUNTER_CLOCKWISE`.

## Containing Focus with Focus Groups

A focus group marks a `Dali::Ui::View` subtree as a boundary for focus navigation. Use `Dali::Ui::FocusManager::SetAsFocusGroup()` for panels, dialogs, or composite widgets where arrow-key or forward/backward navigation should stay inside the group.

```cpp
bool EnablePanelFocusGroup(Dali::Ui::View panel, Dali::Ui::View firstItem)
{
  Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();

  focusManager.SetAsFocusGroup(panel, true);

  if(!focusManager.IsFocusGroup(panel))
  {
    return false;
  }

  return focusManager.RequestFocus(firstItem);
}

Dali::Ui::View FindOwningFocusGroup(Dali::Ui::View view)
{
  return Dali::Ui::FocusManager::Get().GetFocusGroup(view);
}

void DisablePanelFocusGroup(Dali::Ui::View panel)
{
  Dali::Ui::FocusManager::Get().SetAsFocusGroup(panel, false);
}
```

`Dali::Ui::FocusManager::GetFocusGroup()` returns the closest ancestor focus group for a view, or an empty handle when the view is not inside one. Focus group containment applies to `Dali::Ui::FocusManager::MoveFocus()` traversal; when an application intentionally calls `Dali::Ui::FocusManager::RequestFocus()` on another eligible view, the request is still handled as a normal programmatic focus request.

## Managing Focus Indication

Focus state and focus indication are related but separate. `Dali::Ui::FocusManager::ClearFocusIndication()` clears indication from the current focus without clearing the actual focused `Dali::Ui::View`.

```cpp
bool UsePointerFriendlyFocusIndication()
{
  Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();

  focusManager.SetClearFocusIndicationOnTouch(true);
  focusManager.SetClearFocusIndicationOnHover(true);
  focusManager.ClearFocusIndication();

  return focusManager.IsClearFocusIndicationOnTouchEnabled() &&
         focusManager.IsClearFocusIndicationOnHoverEnabled();
}

bool DisableDefaultFocusIndicator()
{
  Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();

  focusManager.SetDefaultFocusIndicatorEnabled(false);
  return !focusManager.IsDefaultFocusIndicatorEnabled();
}
```

Use these APIs when the application wants keyboard focus to remain active while changing whether the visual focus cue is shown after touch interaction or hover outside the focused view.

## Reacting to Focus Changes

`Dali::Ui::FocusManager::FocusChangedSignal()` is emitted after the current focused view changes. The callback receives the previous focused `Dali::Ui::View` and the new focused `Dali::Ui::View`.

```cpp
class FocusObserver : public Dali::ConnectionTracker
{
public:
  void Connect()
  {
    Dali::Ui::FocusManager::Get().FocusChangedSignal().Connect(
      this,
      &FocusObserver::OnFocusChanged);
  }

private:
  void OnFocusChanged(Dali::Ui::View previousFocus, Dali::Ui::View currentFocus)
  {
    mPreviousFocus = previousFocus;
    mCurrentFocus = currentFocus;

    Dali::Ui::FocusManager focusManager = Dali::Ui::FocusManager::Get();
    mLastDevice = focusManager.GetLastFocusChangeDevice();
    mLastDeviceName = focusManager.GetLastFocusChangeDeviceName();
  }

  Dali::Ui::View mPreviousFocus;
  Dali::Ui::View mCurrentFocus;
  Dali::Ui::FocusDevice mLastDevice;
  Dali::String mLastDeviceName;
};
```

Use `Dali::Ui::FocusManager::GetLastFocusChangeDevice()` and `Dali::Ui::FocusManager::GetLastFocusChangeDeviceName()` inside focus-change handling when application behavior depends on whether focus was changed by keyboard, mouse, touch, pen, pointer, wheel, gamepad, programmatic code, or an unknown source.
