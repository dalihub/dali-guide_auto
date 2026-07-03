---
title: Traits
sidebar_label: Traits
category: utilities
---

# Traits

Traits add interaction and selection behavior to `Dali::Ui::View` without switching your app code to a raw actor model. Obtain app-facing trait handles from `Dali::Ui::View` with `AsInteractive()`, `AsSelectable()`, or `AsGroupSelectable()`; repeated calls reuse the existing trait on that view.

## Table of Contents

- [Interaction As A View Facet](#interaction-as-a-view-facet)
- [Selection State](#selection-state)
- [Radio-Style Selection Groups](#radio-style-selection-groups)
- [Working Across Trait Facets](#working-across-trait-facets)
- [Stable IDs For Trait And Attachment Slots](#stable-ids-for-trait-and-attachment-slots)
- [TraitObject Lifecycle Hooks](#traitobject-lifecycle-hooks)

## Interaction As A View Facet

`Dali::Ui::InteractiveTrait` provides click, long-press, pressed-state, key-click, and pseudo-disabled behavior for a `Dali::Ui::View`. Call `AsInteractive()` on the view to attach or reuse the trait, configure it through typed APIs such as `SetClickable()`, `SetKeyClickPolicy()`, and `SetPseudoDisabled()`, and observe user input through the trait's signals.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

class ButtonController
{
public:
  void Bind(Dali::Ui::View view)
  {
    Dali::Ui::InteractiveTrait interactive = view.AsInteractive();

    interactive.SetClickable(true);
    interactive.SetKeyClickPolicy(Dali::Ui::KeyClickPolicy::ON_RELEASE);

    interactive.ConnectClickedSignal(this, &ButtonController::OnClicked);
    interactive.ConnectPressedChangedSignal(this, &ButtonController::OnPressedChanged);
    interactive.ConnectLongPressedSignal(this, &ButtonController::OnLongPressed);

    interactive.PseudoDisabledChangedSignal().Connect(
      this,
      &ButtonController::OnPseudoDisabledChanged);
  }

  void SetBlocked(Dali::Ui::View view, bool blocked)
  {
    Dali::Ui::InteractiveTrait interactive = view.AsInteractive();

    interactive.SetPseudoDisabled(blocked);
    mBlocked = interactive.IsPseudoDisabled();
  }

private:
  void OnClicked(Dali::Ui::View view, Dali::Ui::InputEvent event)
  {
    ++mClickCount;
  }

  void OnPressedChanged(Dali::Ui::View view, bool pressed, Dali::Ui::InputEvent event)
  {
    mPressed = pressed;
  }

  bool OnLongPressed(Dali::Ui::View view, Dali::Ui::InputEvent event)
  {
    ++mLongPressCount;
    return true;
  }

  void OnPseudoDisabledChanged(Dali::Ui::View view, bool pseudoDisabled)
  {
    mBlocked = pseudoDisabled;
  }

  int  mClickCount{0};
  int  mLongPressCount{0};
  bool mPressed{false};
  bool mBlocked{false};
};
```

A `LongPressedSignal()` handler returns `true` to consume the long-press event and suppress the following click, or `false` to allow the click. `PseudoDisabledChangedSignal()` is emitted when `SetPseudoDisabled()` changes the pseudo-disabled state; the view is presented as disabled but can still accept interaction for guidance or an alternate flow.

Use `IsClickable()`, `IsPressed()`, `IsPseudoDisabled()`, and `GetKeyClickPolicy()` when your app needs to reflect the current interaction state in a presenter or view-model layer.

```cpp
struct InteractionSnapshot
{
  bool                     clickable;
  bool                     pressed;
  bool                     pseudoDisabled;
  Dali::Ui::KeyClickPolicy keyClickPolicy;
};

InteractionSnapshot ReadInteraction(Dali::Ui::InteractiveTrait interactive)
{
  return {
    interactive.IsClickable(),
    interactive.IsPressed(),
    interactive.IsPseudoDisabled(),
    interactive.GetKeyClickPolicy()};
}
```

## Selection State

`Dali::Ui::SelectableTrait` adds a boolean selected state to a `Dali::Ui::View`. It also includes the interactive behavior of `Dali::Ui::InteractiveTrait`, so the same handle can be used for selection and click-related behavior.

Call `AsSelectable()` on the view, then use `SetSelected()` for programmatic state changes, `IsSelected()` for reads, and `SelectionChangedSignal()` to update application state when the selected value changes.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

class SelectionController
{
public:
  void Bind(Dali::Ui::View view)
  {
    Dali::Ui::SelectableTrait selectable = view.AsSelectable();

    selectable.SetToggleByClickEnabled(true);
    selectable.SelectionChangedSignal().Connect(
      this,
      &SelectionController::OnSelectionChanged);

    mSelected = selectable.IsSelected();
  }

  void Select(Dali::Ui::View view)
  {
    Dali::Ui::SelectableTrait selectable = view.AsSelectable();

    selectable.SetSelected(true);
    mSelected = selectable.IsSelected();
  }

  void DisableClickToggle(Dali::Ui::View view)
  {
    Dali::Ui::SelectableTrait selectable = view.AsSelectable();

    selectable.SetToggleByClickEnabled(false);
    mToggleByClick = selectable.IsToggleByClickEnabled();
  }

private:
  void OnSelectionChanged(Dali::Ui::View view, bool selected, Dali::Ui::InputEvent event)
  {
    mSelected = selected;
  }

  bool mSelected{false};
  bool mToggleByClick{true};
};
```

`SetToggleByClickEnabled()` controls only the automatic selected-state toggle on click. It does not remove the inherited interactive behavior from the owner `Dali::Ui::View`.

## Radio-Style Selection Groups

`Dali::Ui::GroupSelectableTrait` builds on `Dali::Ui::SelectableTrait` for single-selection behavior. Call `AsGroupSelectable()` on the view, then place the member in an explicit named group with `SetGroupName()`. Members with the same non-empty group name participate in the same selection group even when they live under different parents.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

class PaymentChoiceController
{
public:
  void ConfigureChoice(Dali::Ui::View choiceView)
  {
    Dali::Ui::GroupSelectableTrait choice = choiceView.AsGroupSelectable();

    choice.SetGroupName("payment-method");
    choice.SetToggleByClickEnabled(true);
    choice.SelectionChangedSignal().Connect(
      this,
      &PaymentChoiceController::OnChoiceSelectionChanged);
  }

  void SelectDefault(Dali::Ui::View choiceView)
  {
    Dali::Ui::GroupSelectableTrait choice = choiceView.AsGroupSelectable();

    choice.SetSelected(true);
  }

  void LeaveNamedGroup(Dali::Ui::View choiceView)
  {
    Dali::Ui::GroupSelectableTrait choice = choiceView.AsGroupSelectable();

    choice.SetGroupName("");
  }

private:
  void OnChoiceSelectionChanged(Dali::Ui::View view, bool selected, Dali::Ui::InputEvent event)
  {
    mLastSelectionState = selected;
  }

  bool mLastSelectionState{false};
};
```

`GetGroupName()` returns the explicit name assigned with `SetGroupName()`. `GetGroup()` returns the group currently bound to the member; with no named group, an on-scene group-selectable child under a `Dali::Ui::View` parent auto-joins that parent's group, otherwise it is unbound.

```cpp
bool UsesNamedGroup(Dali::Ui::GroupSelectableTrait choice)
{
  return choice.GetGroupName() == Dali::String("payment-method");
}

auto ReadCurrentGroup(Dali::Ui::GroupSelectableTrait choice)
{
  return choice.GetGroup();
}
```

In a group, selecting one member unselects the previously selected member. Clicking the already selected member is treated as a no-op for gesture-driven interaction, which gives radio-button style behavior. A gesture cannot empty the group; clearing the selection requires a non-gesture path such as `SetSelected(false)` on the selected member or `SelectionGroup::ClearSelection()`.

## Working Across Trait Facets

`Dali::Ui::InteractiveTrait`, `Dali::Ui::SelectableTrait`, and `Dali::Ui::GroupSelectableTrait` are facets of a shared interaction object on a `Dali::Ui::View`. `Dali::Ui::SelectableTrait` derives from `Dali::Ui::InteractiveTrait`, and `Dali::Ui::GroupSelectableTrait` derives from `Dali::Ui::SelectableTrait`.

Use `DownCast()` when code receives a broader handle and needs to use a more specific facet only if that facet is present.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

Dali::Ui::SelectableTrait ToSelectable(Dali::Ui::InteractiveTrait interactive)
{
  return Dali::Ui::SelectableTrait::DownCast(interactive);
}

Dali::Ui::GroupSelectableTrait ToGroupSelectable(Dali::Ui::SelectableTrait selectable)
{
  return Dali::Ui::GroupSelectableTrait::DownCast(selectable);
}

void ConfigureAsInteractiveSelection(Dali::Ui::SelectableTrait selectable)
{
  selectable.SetClickable(true);
  selectable.SetSelected(true);
}
```

`DownCast()` is presence-based: it succeeds when the requested trait facet exists on the underlying interaction object. This is useful for reusable code that can accept an interactive view but enables additional selection behavior when available.

## Stable IDs For Trait And Attachment Slots

`Dali::Ui::TraitId` and `Dali::Ui::AttachmentId` are lightweight identifiers for trait slots and attachment slots. Allocate each logical ID once with `Alloc()` and keep it in static storage. Reallocating an ID for every object instance makes it impossible to find the same logical slot again.

```cpp
#include <cstdint>
#include <dali-ui-foundation/dali-ui-foundation.h>

namespace
{
const Dali::Ui::TraitId      kBadgeTraitId      = Dali::Ui::TraitId::Alloc();
const Dali::Ui::AttachmentId kBadgeAttachmentId = Dali::Ui::AttachmentId::Alloc();
}

bool IsBadgeTrait(Dali::Ui::TraitId id)
{
  return id == kBadgeTraitId;
}

bool IsDifferentAttachment(Dali::Ui::AttachmentId id)
{
  return id != kBadgeAttachmentId;
}

std::uint32_t BadgeAttachmentValue()
{
  return kBadgeAttachmentId.value;
}
```

Use `operator==` and `operator!=` for normal comparisons. Use `Dali::Ui::AttachmentId` with `Dali::Ui::View::SetAttachment()`, `GetAttachment()`, and `DetachAttachment()` when storing application data on a view. The public `value` field is available when an extension layer needs a compact numeric value, for example for diagnostics or table keys.

## TraitObject Lifecycle Hooks

`Dali::Ui::TraitObject` is the base object for behavior stored in a trait slot. Most application code works with `Dali::Ui::InteractiveTrait`, `Dali::Ui::SelectableTrait`, `Dali::Ui::GroupSelectableTrait`, or view attachments; use `Dali::Ui::TraitObject` only when implementing lower-level view-owned extensions that are attached through trait-slot plumbing.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

namespace
{
const Dali::Ui::TraitId kToolbarStateTraitId = Dali::Ui::TraitId::Alloc();
}

class ToolbarStateTrait : public Dali::Ui::TraitObject
{
public:
  void OnAttached(Dali::Ui::TraitId id, Dali::Ui::View& view) override
  {
    if(id == kToolbarStateTraitId)
    {
      mAttached = true;
    }
  }

  void OnDetaching(Dali::Ui::TraitId id, Dali::Ui::View& view) override
  {
    if(id == kToolbarStateTraitId)
    {
      mAttached = false;
    }
  }

  void OnViewDestroying(Dali::Ui::ViewImpl* viewImpl) override
  {
    mViewDestroying = true;
  }

  bool IsAttached() const
  {
    return mAttached;
  }

private:
  bool mAttached{false};
  bool mViewDestroying{false};
};
```

`OnAttached()` runs after the trait object is attached to a `Dali::Ui::View`. `OnDetaching()` runs before detachment. `OnViewDestroying()` lets the trait object clear view-related state while the owning view is being destroyed.
