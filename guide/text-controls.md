---
title: Text Controls
sidebar_label: Text Controls
category: views-components
---

# Text Controls

`Dali::Ui::Label`, `Dali::Ui::InputField`, and `Dali::Ui::InputEditor` provide the dali-ui text display and text input controls for application views.

## Table of Contents

- [Choosing a Text Control](#choosing-a-text-control)
- [Displaying Read-Only Text with Label](#displaying-read-only-text-with-label)
- [Collecting Single-Line Input with InputField](#collecting-single-line-input-with-inputfield)
- [Editing Multi-Line Text with InputEditor](#editing-multi-line-text-with-inputeditor)
- [Cursor, Selection, and Handle Styling](#cursor-selection-and-handle-styling)
- [Font, Line Layout, and Text Scale](#font-line-layout-and-text-scale)
- [Property Names for Styling Systems](#property-names-for-styling-systems)

## Choosing a Text Control

Use `Dali::Ui::Label` for non-editable text, `Dali::Ui::InputField` for single-line editable text, and `Dali::Ui::InputEditor` for multi-line editable text. Each control derives from `Dali::Ui::View`, so application code can keep the view-tree model consistent.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

struct TextControls
{
  Dali::Ui::Label       title;
  Dali::Ui::InputField  search;
  Dali::Ui::InputEditor notes;
};

TextControls CreateTextControls()
{
  TextControls controls{
    Dali::Ui::Label::New("Profile"),
    Dali::Ui::InputField::New(),
    Dali::Ui::InputEditor::New()
  };

  controls.title.SetFontSize(24.0f);
  controls.title.SetTextColor(Dali::Ui::UiColor(0x202124));

  controls.search.SetPlaceholder("Search");
  controls.search.SetFontSize(18.0f);
  controls.search.SetMaximumLength(40);

  controls.notes.SetPlaceholder("Write notes");
  controls.notes.SetFontSize(18.0f);
  controls.notes.SetAutoGrowEnabled(true);

  return controls;
}
```

## Displaying Read-Only Text with Label

`Dali::Ui::Label` lays out and renders text without editing interaction. Use typed methods such as `SetText()`, `SetFontSize()`, `SetTextColor()`, `SetMultiLine()`, `SetLineWrapMode()`, and `SetTextOverflowMode()` for application code.

```cpp
Dali::Ui::Label CreateSummaryLabel(const Dali::String& summary)
{
  Dali::Ui::Label label = Dali::Ui::Label::New(summary);

  label.SetFontFamily("SamsungOne");
  label.SetFontSize(16.0f);
  label.SetTextColor(Dali::Ui::UiColor(0x333333));
  label.SetMultiLine(true);
  label.SetLineWrapMode(Dali::Ui::Text::LineWrapMode::WORD);
  label.SetTextOverflowMode(Dali::Ui::Text::OverflowMode::ELLIPSIS);
  label.SetHorizontalTextAlignment(Dali::Ui::Text::Alignment::START);
  label.SetVerticalTextAlignment(Dali::Ui::Text::Alignment::START);

  return label;
}
```

When text uses supported markup tags, call `SetMarkupEnabled(true)` so the control interprets markup instead of rendering it as plain text.

```cpp
Dali::Ui::Label CreateMarkupLabel()
{
  Dali::Ui::Label label = Dali::Ui::Label::New();

  label.SetMarkupEnabled(true);
  label.SetText("<b>Status</b>: Ready");
  label.SetFontSize(18.0f);
  label.SetTextColor(Dali::Ui::UiColor(0x111111));

  return label;
}
```

## Collecting Single-Line Input with InputField

`Dali::Ui::InputField` is the single-line editable text control. Use it for search fields, names, short forms, and password-style entry. `SetPlaceholder()`, `SetPlaceholderColor()`, `SetMaximumLength()`, `SetEditable()`, `SetCursorWidth()`, and `SetCursorColor()` cover common input setup.

```cpp
Dali::Ui::InputField CreateSearchField()
{
  Dali::Ui::InputField field = Dali::Ui::InputField::New();

  field.SetPlaceholder("Search");
  field.SetPlaceholderColor(Dali::Ui::UiColor(0x70757A));
  field.SetFontFamily("SamsungOne");
  field.SetFontSize(18.0f);
  field.SetTextColor(Dali::Ui::UiColor(0x202124));
  field.SetMaximumLength(80);
  field.SetEditable(true);
  field.SetCursorWidth(2);
  field.SetCursorColor(Dali::Ui::UiColor(0x1A73E8));
  field.SetSelectionEnabled(true);
  field.SetSelectionColor(Dali::Ui::UiColor(0xD2E3FC));

  return field;
}

Dali::String ReadSearchText(const Dali::Ui::InputField& field)
{
  return field.GetText();
}
```

For password-style input, use the password APIs on `Dali::Ui::InputField`.

```cpp
Dali::Ui::InputField CreatePasswordField()
{
  Dali::Ui::InputField field = Dali::Ui::InputField::New();

  field.SetPlaceholder("Password");
  field.SetFontSize(18.0f);
  field.SetMaximumLength(64);
  field.SetPasswordMode(Dali::Ui::Text::PasswordMode::REVEAL_LAST_CHARACTER);
  field.SetPasswordMaskCharacter('*');
  field.SetPasswordRevealDuration(600u);

  return field;
}
```

## Editing Multi-Line Text with InputEditor

`Dali::Ui::InputEditor` is the multi-line editable text view. Use it when the user can enter paragraphs or when wrapping and line metrics matter. `SetAutoGrowEnabled(true)` lets `WRAP_CONTENT` dimensions respond to text changes; fixed-size and `MATCH_PARENT` dimensions keep their normal layout behavior.

```cpp
Dali::Ui::InputEditor CreateNotesEditor()
{
  Dali::Ui::InputEditor editor = Dali::Ui::InputEditor::New();

  editor.SetPlaceholder("Write a note");
  editor.SetPlaceholderColor(Dali::Ui::UiColor(0x70757A));
  editor.SetShowPlaceholderOnFocus(true);
  editor.SetText("Initial note");
  editor.SetFontFamily("SamsungOne");
  editor.SetFontSize(18.0f);
  editor.SetTextColor(Dali::Ui::UiColor(0x202124));
  editor.SetLineWrapMode(Dali::Ui::Text::LineWrapMode::WORD);
  editor.SetLineHeightMode(Dali::Ui::Text::LineHeightMode::RELATIVE);
  editor.SetLineHeight(1.35f);
  editor.SetAutoGrowEnabled(true);
  editor.SetMaximumLength(1000);
  editor.SetEditable(true);

  return editor;
}

int GetCurrentEditorLineCount(Dali::Ui::InputEditor editor)
{
  return editor.GetLineCount();
}
```

Use `SetCursorPosition()` and `GetCursorPosition()` with character indexes in the current text.

```cpp
uint32_t MoveEditorCursorToStart(Dali::Ui::InputEditor editor)
{
  editor.SetCursorPosition(0u);
  return editor.GetCursorPosition();
}
```

## Cursor, Selection, and Handle Styling

`Dali::Ui::InputField` and `Dali::Ui::InputEditor` expose typed APIs for cursor blink, cursor width, cursor color, selection color, selection enablement, and handle images. Prefer these methods over direct property access in application code.

```cpp
void ConfigureEditorCursor(Dali::Ui::InputEditor editor,
                           const Dali::String& cursorHandleUrl,
                           const Dali::String& pressedCursorHandleUrl)
{
  editor.SetCursorBlinkEnabled(true);
  editor.SetCursorBlinkInterval(0.5f);
  editor.SetCursorWidth(2);
  editor.SetCursorColor(Dali::Ui::UiColor(0x1A73E8));
  editor.SetCursorHandleImage(cursorHandleUrl);
  editor.SetCursorHandlePressedImage(pressedCursorHandleUrl);
}

float ReadCursorBlinkInterval(Dali::Ui::InputEditor editor)
{
  return editor.GetCursorBlinkInterval();
}
```

Selection styling is separate from cursor styling.

```cpp
void ConfigureInputSelection(Dali::Ui::InputField field)
{
  field.SetSelectionEnabled(true);
  field.SetSelectionColor(Dali::Ui::UiColor(0xD2E3FC));
  field.SetTextHandleEnabled(true);
  field.SetTextHandleColor(Dali::Ui::UiColor(0x1A73E8));
}
```

## Font, Line Layout, and Text Scale

Use `SetFontFamily()`, `SetFontSize()`, `SetFontWeight()`, `SetFontWidth()`, and `SetFontSlant()` to keep font styling explicit. For multi-line text, pair `SetLineHeight()` with `SetLineHeightMode()` so line spacing is clear.

```cpp
float ConfigureReadableEditorText(Dali::Ui::InputEditor editor)
{
  editor.SetFontFamily("SamsungOne");
  editor.SetFontSize(18.0f);
  editor.SetFontWeight(Dali::Ui::Text::FontWeight::NORMAL);
  editor.SetFontWidth(Dali::Ui::Text::FontWidth::NORMAL);
  editor.SetFontSlant(Dali::Ui::Text::FontSlant::NORMAL);

  editor.SetLineHeightMode(Dali::Ui::Text::LineHeightMode::RELATIVE);
  editor.SetLineHeight(1.4f);

  editor.SetMinimumFontSizeScale(0.85f);
  editor.SetMaximumFontSizeScale(1.30f);
  editor.SetSystemFontSizeScaleEnabled(true);

  return editor.GetAdjustedFontSizeScale();
}
```

Style getter APIs return the currently configured values, which is useful when synchronizing a toolbar or inspector view.

```cpp
struct EditorTextStyle
{
  Dali::String                fontFamily;
  float                       fontSize;
  Dali::Ui::Text::FontWeight  fontWeight;
  Dali::Ui::Text::FontWidth   fontWidth;
  Dali::Ui::Text::FontSlant   fontSlant;
};

EditorTextStyle ReadEditorTextStyle(Dali::Ui::InputEditor editor)
{
  return EditorTextStyle{
    editor.GetFontFamily(),
    editor.GetFontSize(),
    editor.GetFontWeight(),
    editor.GetFontWidth(),
    editor.GetFontSlant()
  };
}
```

## Property Names for Styling Systems

Application code should prefer typed setters and getters, but property identifiers are still part of the public dali-ui surface for style systems, tools, and property-driven integration. Use the correct owner for each control: `Dali::Ui::Label::Property`, `Dali::Ui::InputField::Property`, or `Dali::Ui::InputEditor::Property`.

```cpp
struct TextPropertyIds
{
  int labelText;
  int inputFieldText;
  int inputEditorText;
  int inputEditorCursorColor;
  int inputFieldPasswordMode;
};

TextPropertyIds GetTextPropertyIds()
{
  return TextPropertyIds{
    Dali::Ui::Label::Property::TEXT,
    Dali::Ui::InputField::Property::TEXT,
    Dali::Ui::InputEditor::Property::TEXT,
    Dali::Ui::InputEditor::Property::CURSOR_COLOR,
    Dali::Ui::InputField::Property::PASSWORD_MODE
  };
}
```

For example, `Dali::Ui::Label::Property::MULTI_LINE` belongs to `Dali::Ui::Label`, while `Dali::Ui::InputEditor::Property::AUTO_GROW_ENABLED` belongs to `Dali::Ui::InputEditor`. Keep property owners aligned with the control being configured.
