---
title: Dialog
sidebar_label: Dialog
category: uncategorized
---

# Dialog

`Dali::Ui::Dialog` provides structured dialog content for dali-ui apps, and `Dali::Ui::AlertDialog` adds a ready-made title, message, and action button model. Use `Dali::Ui::DialogContainer` when the dialog should appear as modal content over a scrim.

## Table of Contents

- [Choose the Dialog Object](#choose-the-dialog-object)
- [Create an Alert Dialog](#create-an-alert-dialog)
- [Compose a Custom Dialog](#compose-a-custom-dialog)
- [Adjust Dialog Layout](#adjust-dialog-layout)
- [Present Modal Content with a DialogContainer](#present-modal-content-with-a-dialogcontainer)
- [Handle Scrim Interaction](#handle-scrim-interaction)

## Choose the Dialog Object

Use `Dali::Ui::AlertDialog` when the app needs a conventional alert with a title, message, and action buttons. Use `Dali::Ui::Dialog` when the app owns the header, body, and footer views directly. Both handle types are dali-ui views, so application code should treat them as `Dali::Ui::View` objects when placing them in a view tree.

```cpp
Dali::Ui::AlertDialog CreateSimpleAlert()
{
  Dali::Ui::AlertDialog alert = Dali::Ui::AlertDialog::New();
  alert.SetTitle("Delete item?");
  alert.SetMessage("This action cannot be undone.");
  return alert;
}

Dali::Ui::Dialog CreateEmptyStructuredDialog()
{
  Dali::Ui::Dialog dialog = Dali::Ui::Dialog::New();
  dialog.SetSpacing(12.0f);
  return dialog;
}
```

`Dali::Ui::AlertDialog` derives from `Dali::Ui::Dialog`, so inherited dialog layout APIs such as `Dali::Ui::Dialog::SetSpacing` can be used on an alert dialog.

```cpp
Dali::Ui::AlertDialog alert = Dali::Ui::AlertDialog::New();
alert.SetTitle("Network unavailable");
alert.SetMessage("Check your connection and try again.");
alert.SetSpacing(8.0f);
```

## Create an Alert Dialog

`Dali::Ui::AlertDialog::SetTitle` configures the header text, `Dali::Ui::AlertDialog::SetMessage` configures the body text, and `Dali::Ui::AlertDialog::SetActionButtons` builds the footer actions from label and callback pairs.

```cpp
Dali::Ui::AlertDialog CreateDeleteAlert(bool& confirmed)
{
  Dali::Ui::AlertDialog alert = Dali::Ui::AlertDialog::New();

  alert.SetTitle("Delete item?");
  alert.SetMessage("This action cannot be undone.");
  alert.SetActionButtons({
    {"Cancel", [&confirmed]() {
       confirmed = false;
     }},
    {"Delete", [&confirmed]() {
       confirmed = true;
     }}
  });

  return alert;
}
```

Use the typed getters `Dali::Ui::AlertDialog::GetTitle` and `Dali::Ui::AlertDialog::GetMessage` when application state needs to inspect the current alert content.

```cpp
bool HasAlertMessage(const Dali::Ui::AlertDialog& alert)
{
  return !alert.GetMessage().Empty();
}

void ReplaceAlertMessage(Dali::Ui::AlertDialog alert)
{
  if(alert.GetTitle() == "Network unavailable")
  {
    alert.SetMessage("Try again after reconnecting.");
  }
}
```

Passing an empty title or message clears the corresponding section. Passing an empty action button list clears the footer section.

```cpp
void HideOptionalMessage(Dali::Ui::AlertDialog alert)
{
  alert.SetMessage("");
}
```

## Compose a Custom Dialog

`Dali::Ui::Dialog` exposes three section slots: header, body, and footer. Set each section with a `Dali::Ui::View`, and read it back with the matching typed getter.

```cpp
Dali::Ui::Dialog CreateFormDialog(Dali::Ui::View headerView,
                                  Dali::Ui::View bodyView,
                                  Dali::Ui::View footerView)
{
  Dali::Ui::Dialog dialog = Dali::Ui::Dialog::New();

  dialog.SetHeaderView(headerView);
  dialog.SetBodyView(bodyView);
  dialog.SetFooterView(footerView);

  return dialog;
}
```

The sections are kept as child views in header, body, and footer order. Replacing a section is done by calling the same setter with another `Dali::Ui::View`.

```cpp
void ReplaceDialogBody(Dali::Ui::Dialog dialog, Dali::Ui::View replacementBody)
{
  dialog.SetBodyView(replacementBody);

  Dali::Ui::View currentBody = dialog.GetBodyView();
}
```

To remove a section, pass an empty `Dali::Ui::View` handle to the section setter.

```cpp
void ClearDialogFooter(Dali::Ui::Dialog dialog)
{
  dialog.SetFooterView(Dali::Ui::View());
}
```

## Adjust Dialog Layout

`Dali::Ui::Dialog::SetSpacing` controls the spacing between the header, body, and footer sections. Use `Dali::Ui::Dialog::GetSpacing` when applying incremental changes from app controls.

```cpp
void IncreaseDialogSpacing(Dali::Ui::Dialog dialog)
{
  float spacing = dialog.GetSpacing();
  dialog.SetSpacing(spacing + 4.0f);
}
```

`Dali::Ui::Dialog::SetLayoutAlignment` sets the cross-axis alignment used by the dialog sections. The default alignment is `Dali::Ui::LayoutAlignment::FILL`; use `Dali::Ui::Dialog::GetLayoutAlignment` to preserve or restore the current alignment value.

```cpp
void CopyDialogLayout(Dali::Ui::Dialog source, Dali::Ui::Dialog target)
{
  target.SetSpacing(source.GetSpacing());
  target.SetLayoutAlignment(source.GetLayoutAlignment());
}
```

The same layout APIs can be used on `Dali::Ui::AlertDialog` because it is a dialog.

```cpp
void MatchAlertLayout(Dali::Ui::AlertDialog source, Dali::Ui::AlertDialog target)
{
  target.SetSpacing(source.GetSpacing());
  target.SetLayoutAlignment(source.GetLayoutAlignment());
}
```

## Present Modal Content with a DialogContainer

`Dali::Ui::DialogContainer` is the modal presentation wrapper for dialog content. It keeps a scrim below the modal content and stores the modal view with `Dali::Ui::DialogContainer::SetModalContent`. The modal view keeps its own layout parameters, so set them on the content when the app needs a specific position or size.

```cpp
Dali::Ui::DialogContainer CreateModalAlert(Dali::Ui::AlertDialog alert)
{
  Dali::Ui::DialogContainer container = Dali::Ui::DialogContainer::New();
  container.SetModalContent(alert);
  return container;
}
```

You can retrieve the current modal content with `Dali::Ui::DialogContainer::GetModalContent`.

```cpp
Dali::Ui::View GetCurrentModalContent(Dali::Ui::DialogContainer container)
{
  return container.GetModalContent();
}
```

Use `Dali::Ui::DialogContainer::SetScrim` to replace the default scrim with an app-provided `Dali::Ui::View`. The scrim remains separate from the modal content. If the replacement scrim should emit `Dali::Ui::DialogContainer::ScrimClickedSignal`, provide a click-capable scrim view.

```cpp
Dali::Ui::DialogContainer CreateModalWithScrim(Dali::Ui::View modalContent,
                                               Dali::Ui::View scrimView)
{
  Dali::Ui::DialogContainer container = Dali::Ui::DialogContainer::New();

  container.SetScrim(scrimView);
  container.SetModalContent(modalContent);

  return container;
}
```

`Dali::Ui::DialogContainer::GetScrim` returns the active scrim view.

```cpp
Dali::Ui::View GetDialogScrim(Dali::Ui::DialogContainer container)
{
  return container.GetScrim();
}
```

## Handle Scrim Interaction

`Dali::Ui::DialogContainer::ScrimClickedSignal` is emitted when the built-in scrim, or a click-capable custom scrim, is tapped. The signal callback receives the `Dali::Ui::DialogContainer`, so app code can inspect or clear its modal content, or route dismissal through a navigation or state owner.

```cpp
void OnDialogScrimClicked(Dali::Ui::DialogContainer container)
{
  if(container.GetModalContent())
  {
    container.SetModalContent(Dali::Ui::View());
  }
}
```

Access the signal from the container that owns the scrim.

```cpp
void PrepareScrimHandling(Dali::Ui::DialogContainer container)
{
  container.ScrimClickedSignal().Connect(&OnDialogScrimClicked);
}
```

A common modal setup is to create an alert, place it in a `Dali::Ui::DialogContainer`, and attach app-specific dismissal behavior to the scrim signal through the app's signal connection code.

```cpp
Dali::Ui::DialogContainer CreateDismissibleDeleteDialog(bool& confirmed)
{
  Dali::Ui::AlertDialog alert = Dali::Ui::AlertDialog::New();

  alert.SetTitle("Delete item?");
  alert.SetMessage("This action cannot be undone.");
  alert.SetActionButtons({
    {"Cancel", [&confirmed]() {
       confirmed = false;
     }},
    {"Delete", [&confirmed]() {
       confirmed = true;
     }}
  });

  Dali::Ui::DialogContainer container = Dali::Ui::DialogContainer::New();
  container.SetModalContent(alert);
  container.ScrimClickedSignal().Connect(&OnDialogScrimClicked);

  return container;
}
```
