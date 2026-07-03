---
title: Navigator
sidebar_label: Navigator
category: uncategorized
---

# Navigator

`Dali::Ui::Navigator` manages page navigation and modal presentation in a dali-ui application using `Dali::Ui::View` objects.

## Table of Contents

- [Create a Navigator](#create-a-navigator)
- [Push and Pop Pages](#push-and-pop-pages)
- [Handle Back Navigation](#handle-back-navigation)
- [Present Modal Views](#present-modal-views)
- [Inspect and Reorder the Stacks](#inspect-and-reorder-the-stacks)
- [Observe Page Lifecycle Signals](#observe-page-lifecycle-signals)
- [Remove or Clear Navigation State](#remove-or-clear-navigation-state)

## Create a Navigator

Create the navigation container with `Dali::Ui::Navigator::New`. A `Dali::Ui::Navigator` is a dali-ui `Dali::Ui::View`, so application pages should also be modeled as `Dali::Ui::View` objects.

```cpp
#include <dali-ui-components/public-api/navigator/navigator.h>

class MainNavigation
{
public:
  MainNavigation()
  : mNavigator(Dali::Ui::Navigator::New())
  {
  }

  Dali::Ui::Navigator GetNavigator() const
  {
    return mNavigator;
  }

private:
  Dali::Ui::Navigator mNavigator;
};
```

A default-constructed `Dali::Ui::Navigator` is an empty handle. Use `Dali::Ui::Navigator::New` before calling navigation methods.

```cpp
Dali::Ui::Navigator navigator = Dali::Ui::Navigator::New();

Dali::Ui::Navigator copiedNavigator(navigator);

Dali::Ui::Navigator assignedNavigator;
assignedNavigator = navigator;
```

## Push and Pop Pages

Use `Dali::Ui::Navigator::Push` to show a page and add it to the navigation stack. Use `Dali::Ui::Navigator::Pop` to remove the top page. Both methods accept an optional `animated` argument; when omitted, the default is animated.

```cpp
class PageFlow
{
public:
  explicit PageFlow(Dali::Ui::Navigator navigator)
  : mNavigator(navigator)
  {
  }

  void ShowHome(Dali::Ui::View homePage)
  {
    mNavigator.Push(homePage, false);
  }

  void ShowDetails(Dali::Ui::View detailsPage)
  {
    mNavigator.Push(detailsPage);
  }

  Dali::Ui::View CloseDetails()
  {
    return mNavigator.Pop();
  }

private:
  Dali::Ui::Navigator mNavigator;
};
```

`Dali::Ui::Navigator::GetCurrentView` returns the top-most visible view. When only the navigation stack is active, that is the top navigation page.

```cpp
Dali::Ui::View ReplaceCurrentPage(Dali::Ui::Navigator navigator, Dali::Ui::View nextPage)
{
  Dali::Ui::View previousPage = navigator.Pop(false);
  navigator.Push(nextPage, false);

  return previousPage;
}
```

`Dali::Ui::Navigator::Pop` may remove the last page and leave the navigation stack empty. If the stack is already empty, it returns an empty `Dali::Ui::View` handle.

## Handle Back Navigation

Use `Dali::Ui::Navigator::NavigateBack` for system Back, Escape, or app-level back commands. When a modal is present, `Dali::Ui::Navigator` checks the top modal's registered back handler and then dismisses that modal if the handler does not consume Back. Otherwise, it checks the top navigation page's registered back handler and pops the navigation stack only when there is more than one page.

```cpp
class BackController
{
public:
  explicit BackController(Dali::Ui::Navigator navigator)
  : mNavigator(navigator)
  {
  }

  bool OnBackRequested()
  {
    return mNavigator.NavigateBack();
  }

private:
  Dali::Ui::Navigator mNavigator;
};
```

Register a view-specific handler with `Dali::Ui::Navigator::SetBackHandler`. Return `true` to consume Back and keep the view on its stack. Return `false` to let `Dali::Ui::Navigator` perform its normal back behavior.

```cpp
class EditPageBackPolicy
{
public:
  EditPageBackPolicy(Dali::Ui::Navigator navigator, Dali::Ui::View editPage)
  : mNavigator(navigator),
    mEditPage(editPage)
  {
    mNavigator.SetBackHandler(mEditPage, [this]() {
      return OnEditPageBack();
    });
  }

  void SetHasUnsavedChanges(bool value)
  {
    mHasUnsavedChanges = value;
  }

private:
  bool OnEditPageBack()
  {
    if(mHasUnsavedChanges)
    {
      mPromptShouldBeShown = true;
      return true;
    }

    return false;
  }

  Dali::Ui::Navigator mNavigator;
  Dali::Ui::View      mEditPage;
  bool                mHasUnsavedChanges{false};
  bool                mPromptShouldBeShown{false};
};
```

## Present Modal Views

Use `Dali::Ui::Navigator::PushModal` for modal content that should appear above the navigation stack. Use `Dali::Ui::Navigator::PopModal` to dismiss the top modal.

```cpp
class ModalFlow
{
public:
  explicit ModalFlow(Dali::Ui::Navigator navigator)
  : mNavigator(navigator)
  {
  }

  void ShowModal(Dali::Ui::View modalView)
  {
    mNavigator.PushModal(modalView);
  }

  Dali::Ui::View DismissModal()
  {
    return mNavigator.PopModal();
  }

private:
  Dali::Ui::Navigator mNavigator;
};
```

When a modal is present, `Dali::Ui::Navigator::GetCurrentView` returns the top modal. After the modal stack becomes empty, `Dali::Ui::Navigator::GetCurrentView` returns the top navigation page.

```cpp
Dali::Ui::View ShowTemporaryModal(
  Dali::Ui::Navigator navigator,
  Dali::Ui::View page,
  Dali::Ui::View modal)
{
  navigator.Push(page, false);
  navigator.PushModal(modal, false);

  Dali::Ui::View currentModal = navigator.GetCurrentView();

  navigator.PopModal(false);

  return currentModal;
}
```

`Dali::Ui::Navigator::NavigateBack` also dismisses the top modal before it attempts page-stack back navigation, unless the top modal's registered back handler consumes Back.

## Inspect and Reorder the Stacks

Use `Dali::Ui::Navigator::GetNavigationStackCount` and `Dali::Ui::Navigator::GetModalStackCount` when application logic needs to reflect navigation depth.

```cpp
class NavigationStatus
{
public:
  void Update(Dali::Ui::Navigator navigator)
  {
    mPageCount  = navigator.GetNavigationStackCount();
    mModalCount = navigator.GetModalStackCount();
    mCurrent    = navigator.GetCurrentView();
  }

private:
  uint32_t       mPageCount{0u};
  uint32_t       mModalCount{0u};
  Dali::Ui::View mCurrent;
};
```

Stack item lookup is bottom-indexed. `Dali::Ui::Navigator::GetNavigationStackItem(0)` returns the bottom page, and `Dali::Ui::Navigator::GetModalStackItem(0)` returns the bottom modal. Out-of-range lookup returns an empty `Dali::Ui::View` handle.

```cpp
class StackSnapshot
{
public:
  void Capture(Dali::Ui::Navigator navigator)
  {
    mRootPage = navigator.GetNavigationStackItem(0u);

    uint32_t pageCount = navigator.GetNavigationStackCount();
    if(pageCount > 1u)
    {
      mSecondPage = navigator.GetNavigationStackItem(1u);
    }

    mFirstModal = navigator.GetModalStackItem(0u);
  }

private:
  Dali::Ui::View mRootPage;
  Dali::Ui::View mSecondPage;
  Dali::Ui::View mFirstModal;
};
```

Use `Dali::Ui::Navigator::InsertBefore` to insert a page before an existing page in the navigation stack. This is useful when you need to prepare a page below the current top page without presenting it immediately.

```cpp
void InsertReviewBeforeCheckout(
  Dali::Ui::Navigator navigator,
  Dali::Ui::View cartPage,
  Dali::Ui::View reviewPage,
  Dali::Ui::View checkoutPage)
{
  navigator.Push(cartPage, false);
  navigator.Push(checkoutPage, false);

  navigator.InsertBefore(reviewPage, checkoutPage);
}
```

## Observe Page Lifecycle Signals

`Dali::Ui::Navigator` emits page lifecycle signals around push, pop, and modal transitions. The page event signals use the callback shape `void(Dali::Ui::Navigator, Dali::Ui::View, bool)`, where the `bool` value is `true` when the transition is caused by pop-style navigation.

```cpp
class PageLifecycleObserver
{
public:
  void Connect(Dali::Ui::Navigator navigator)
  {
    navigator.PageWillAppearSignal().Connect(this, &PageLifecycleObserver::OnPageWillAppear);
    navigator.PageDidAppearSignal().Connect(this, &PageLifecycleObserver::OnPageDidAppear);
    navigator.PageWillDisappearSignal().Connect(this, &PageLifecycleObserver::OnPageWillDisappear);
    navigator.PageDidDisappearSignal().Connect(this, &PageLifecycleObserver::OnPageDidDisappear);
  }

private:
  void OnPageWillAppear(Dali::Ui::Navigator, Dali::Ui::View page, bool byPop)
  {
    mNextVisiblePage = page;
    mAppearingByPop  = byPop;
  }

  void OnPageDidAppear(Dali::Ui::Navigator, Dali::Ui::View page, bool byPop)
  {
    mVisiblePage = page;
    mAppearedByPop = byPop;
  }

  void OnPageWillDisappear(Dali::Ui::Navigator, Dali::Ui::View page, bool byPop)
  {
    mLeavingPage = page;
    mLeavingByPop = byPop;
  }

  void OnPageDidDisappear(Dali::Ui::Navigator, Dali::Ui::View page, bool byPop)
  {
    mHiddenPage = page;
    mHiddenByPop = byPop;
  }

  Dali::Ui::View mNextVisiblePage;
  Dali::Ui::View mVisiblePage;
  Dali::Ui::View mLeavingPage;
  Dali::Ui::View mHiddenPage;
  bool           mAppearingByPop{false};
  bool           mAppearedByPop{false};
  bool           mLeavingByPop{false};
  bool           mHiddenByPop{false};
};
```

Use `Dali::Ui::Navigator::TransitionFinishedSignal` when work should happen after the navigation transition completes.

```cpp
class TransitionObserver
{
public:
  void Connect(Dali::Ui::Navigator navigator)
  {
    navigator.TransitionFinishedSignal().Connect(this, &TransitionObserver::OnTransitionFinished);
  }

private:
  void OnTransitionFinished(Dali::Ui::Navigator navigator)
  {
    mCurrentAfterTransition = navigator.GetCurrentView();
    mNavigationDepth        = navigator.GetNavigationStackCount();
    mModalDepth             = navigator.GetModalStackCount();
  }

  Dali::Ui::View mCurrentAfterTransition;
  uint32_t       mNavigationDepth{0u};
  uint32_t       mModalDepth{0u};
};
```

## Remove or Clear Navigation State

Use `Dali::Ui::Navigator::Remove` to remove a specific `Dali::Ui::View` from either the navigation stack or the modal stack.

```cpp
class NavigationCleanup
{
public:
  explicit NavigationCleanup(Dali::Ui::Navigator navigator)
  : mNavigator(navigator)
  {
  }

  void RemoveCachedPage(Dali::Ui::View cachedPage)
  {
    mNavigator.Remove(cachedPage);
  }

  void RemoveCachedModal(Dali::Ui::View cachedModal)
  {
    mNavigator.Remove(cachedModal);
  }

private:
  Dali::Ui::Navigator mNavigator;
};
```

Use `Dali::Ui::Navigator::Clear` to remove all pages and modals from the navigator.

```cpp
void ResetNavigation(Dali::Ui::Navigator navigator, Dali::Ui::View startPage)
{
  navigator.Clear();
  navigator.Push(startPage, false);
}
```

After `Dali::Ui::Navigator::Clear`, `Dali::Ui::Navigator::GetNavigationStackCount` and `Dali::Ui::Navigator::GetModalStackCount` return `0`, and `Dali::Ui::Navigator::GetCurrentView` returns an empty `Dali::Ui::View` handle.
