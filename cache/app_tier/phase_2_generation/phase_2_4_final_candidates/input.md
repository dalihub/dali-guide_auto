---
title: Input
sidebar_label: Input
category: input-interaction
---

# Input

`Dali::Ui::InputEvent` carries the cause of a dali-ui view interaction signal.

## Table of Contents

- [InputEvent in View Handlers](#inputevent-in-view-handlers)
- [Programmatic and Cancellation Causes](#programmatic-and-cancellation-causes)
- [Routing by Input Event Type](#routing-by-input-event-type)
- [Wrapping a Wheel Origin Event](#wrapping-a-wheel-origin-event)

## InputEvent in View Handlers

In dali-ui application code, interaction handlers usually receive a `Dali::Ui::View` and a `Dali::Ui::InputEvent`. Treat the view as the target of the interaction and the event as the cause, so the handler can distinguish concrete user input from programmatic state changes and cancellation cleanup.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>
#include <dali-ui-foundation/public-api/views/view.h>

struct ViewInputState
{
  Dali::Ui::View           view;
  bool                     programmatic;
  bool                     cancellation;
  Dali::Ui::InputEventType inputType;
};

ViewInputState CaptureInputState(Dali::Ui::View view, const Dali::Ui::InputEvent& event)
{
  return ViewInputState{
    view,
    event.IsProgrammatic(),
    event.IsCancellation(),
    event.GetInputEventType()};
}
```

Use `Dali::Ui::InputEvent::IsProgrammatic()` when the same state-change handler can be reached from both user input and API-driven changes. Use `Dali::Ui::InputEvent::IsCancellation()` when a view state should be cleared without treating the transition as a normal completed interaction.

```cpp
bool ShouldCommitViewAction(const Dali::Ui::InputEvent& event)
{
  if(event.IsCancellation())
  {
    return false;
  }

  return !event.IsProgrammatic();
}
```

## Programmatic and Cancellation Causes

`Dali::Ui::InputEvent::Programmatic()` returns a shared event for changes that do not originate from a concrete input event. Its input type is `Dali::Ui::InputEventType::NONE`.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

Dali::Ui::InputEvent MakeProgrammaticCause()
{
  return Dali::Ui::InputEvent::Programmatic();
}

bool IsApiDrivenChange(const Dali::Ui::InputEvent& event)
{
  return event.IsProgrammatic() &&
         event.GetInputEventType() == Dali::Ui::InputEventType::NONE;
}
```

Use `Dali::Ui::InputEvent::WithCancellation()` when the cause should preserve its origin but mark the transition as cancelled. The returned value is a copy of the original `Dali::Ui::InputEvent` handle with the cancellation flag set.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

Dali::Ui::InputEvent MakeProgrammaticCancellationCause()
{
  return Dali::Ui::InputEvent::Programmatic().WithCancellation();
}

Dali::Ui::InputEvent CancelSameInputCause(const Dali::Ui::InputEvent& event)
{
  return event.WithCancellation();
}
```

A cancellation can also be programmatic, so do not treat `Dali::Ui::InputEvent::IsProgrammatic()` and `Dali::Ui::InputEvent::IsCancellation()` as mutually exclusive.

```cpp
struct CauseFlags
{
  bool programmatic;
  bool cancellation;
};

CauseFlags ReadCauseFlags(const Dali::Ui::InputEvent& event)
{
  return CauseFlags{
    event.IsProgrammatic(),
    event.IsCancellation()};
}
```

## Routing by Input Event Type

Call `Dali::Ui::InputEvent::GetInputEventType()` before reading a concrete payload. The typed payload getters are valid only for their matching event type.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

const Dali::TouchEvent* TryGetTouchEvent(const Dali::Ui::InputEvent& event)
{
  if(event.GetInputEventType() == Dali::Ui::InputEventType::TOUCH_EVENT)
  {
    return &event.GetTouchEvent();
  }

  return nullptr;
}

const Dali::KeyEvent* TryGetKeyEvent(const Dali::Ui::InputEvent& event)
{
  if(event.GetInputEventType() == Dali::Ui::InputEventType::KEY_EVENT)
  {
    return &event.GetKeyEvent();
  }

  return nullptr;
}

const Dali::TapGesture* TryGetTapGesture(const Dali::Ui::InputEvent& event)
{
  if(event.GetInputEventType() == Dali::Ui::InputEventType::TAP_GESTURE)
  {
    return &event.GetTapGesture();
  }

  return nullptr;
}
```

Long-press and wheel input follow the same pattern with their typed getters.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

const Dali::LongPressGesture* TryGetLongPressGesture(const Dali::Ui::InputEvent& event)
{
  if(event.GetInputEventType() == Dali::Ui::InputEventType::LONG_PRESS_GESTURE)
  {
    return &event.GetLongPressGesture();
  }

  return nullptr;
}

const Dali::WheelEvent* TryGetWheelEvent(const Dali::Ui::InputEvent& event)
{
  if(event.GetInputEventType() == Dali::Ui::InputEventType::WHEEL_EVENT)
  {
    return &event.GetWheelEvent();
  }

  return nullptr;
}
```

For generic routing, keep the route decision separate from payload access. This avoids calling a typed getter for `Dali::Ui::InputEventType::NONE` or `Dali::Ui::InputEventType::RESERVED`.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

enum class InputRoute
{
  NoPayload,
  Touch,
  Key,
  Tap,
  LongPress,
  Wheel,
  Reserved
};

InputRoute GetInputRoute(const Dali::Ui::InputEvent& event)
{
  switch(event.GetInputEventType())
  {
    case Dali::Ui::InputEventType::NONE:
    {
      return InputRoute::NoPayload;
    }
    case Dali::Ui::InputEventType::TOUCH_EVENT:
    {
      return InputRoute::Touch;
    }
    case Dali::Ui::InputEventType::KEY_EVENT:
    {
      return InputRoute::Key;
    }
    case Dali::Ui::InputEventType::TAP_GESTURE:
    {
      return InputRoute::Tap;
    }
    case Dali::Ui::InputEventType::LONG_PRESS_GESTURE:
    {
      return InputRoute::LongPress;
    }
    case Dali::Ui::InputEventType::WHEEL_EVENT:
    {
      return InputRoute::Wheel;
    }
    case Dali::Ui::InputEventType::RESERVED:
    {
      return InputRoute::Reserved;
    }
  }

  return InputRoute::Reserved;
}
```

## Wrapping a Wheel Origin Event

When application integration code already receives a `Dali::WheelEvent`, wrap it as a dali-ui `Dali::Ui::InputEvent` with `Dali::Ui::InputEvent::New()`. The public factory family also has overloads for touch, key, tap, and long-press origin events; this section shows the wheel overload. The resulting event can then be passed through the same helpers used by view interaction handlers.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

Dali::Ui::InputEvent MakeWheelInputEvent(const Dali::WheelEvent& wheelEvent)
{
  return Dali::Ui::InputEvent::New(wheelEvent);
}

bool IsConcreteWheelInput(const Dali::Ui::InputEvent& event)
{
  return !event.IsProgrammatic() &&
         event.GetInputEventType() == Dali::Ui::InputEventType::WHEEL_EVENT;
}
```

If application code needs to report a wheel interaction as interrupted, preserve the wheel payload and add the cancellation flag with `Dali::Ui::InputEvent::WithCancellation()`.

```cpp
#include <dali-ui-foundation/public-api/input/input-event.h>

Dali::Ui::InputEvent MakeCancelledWheelInputEvent(const Dali::WheelEvent& wheelEvent)
{
  Dali::Ui::InputEvent event = Dali::Ui::InputEvent::New(wheelEvent);
  return event.WithCancellation();
}
```
