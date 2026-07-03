# DALi Overview

## What DALi Is

DALi is a layered UI framework used to build application screens from scene objects, UI views, layout, rendering resources, input events, and application lifecycle services. In this guide set, the main app-facing layer is `dali-ui`, while `dali-adaptor` and `dali-core` provide the application and foundation layers that `dali-ui` builds on.

A useful first mental model is:

- Application code creates the app shell, owns screen state, and builds a `Dali::Ui::View` tree.
- `dali-ui` provides app-facing views, controls, layouts, visuals, style values, traits, and UI configuration.
- `dali-adaptor` provides the application shell, window access, main loop, and lifecycle integration.
- `dali-core` provides the lower-level actor, animation, event, and rendering foundation.

![DALi layered architecture](assets/dali-app-model.svg)

The detailed guides generally describe DALi from the app layer downward: start with the public `dali-ui` object when one exists, and refer to adaptor or core concepts when they explain lifecycle, windowing, animation playback, events, or inherited behavior.

## How DALi Is Organized

The guide set is organized around documented DALi features, not around a single tutorial path. The main categories are views and components, animation and motion, layout and sizing, input and interaction, images and visuals, text, application framework, styling and configuration, and utilities.

Most pages focus on one app-facing API family. For example, [View (Base UI Object)](guide/view.md) explains the base `Dali::Ui::View` model, [Layouts](guide/layouts.md) explains how views are measured and arranged, and [Application Startup and Lifecycle](guide/application-startup-lifecycle.md) explains how a DALi application is initialized before the first view tree is built.

## The App-Facing Model

For application UI, the central object is usually `Dali::Ui::View`. A view can be placed in a hierarchy, styled, sized, focused, animated, and extended with interaction behavior. Component pages such as [ImageView](guide/image-view.md), [Text Controls](guide/text-controls.md), [WebView](guide/web-view.md), [CanvasView](guide/canvas-view.md), and [Dialog](guide/dialog.md) describe specific view-based objects.

Layout is handled by layout containers and child layout parameters. Visual presentation can come from view properties, attached [Visuals](guide/visuals.md), image resources, gradients, render effects, state effects, and text styling values. Global UI policy, theme colors, unit conversion, and default behavior are covered in [Configuration](guide/configuration.md) and [Styles](guide/styles.md).

## Interaction, Motion, and Presentation

Input and state changes are described through focused app-facing concepts. [Input](guide/input.md) covers the event object passed to interaction handlers. [Focus Manager](guide/focus-manager.md) covers keyboard focus ownership and movement. [Traits](guide/traits.md) covers interaction and selection behavior that can be attached to a view.

Motion is usually expressed from the view layer and played through DALi animation objects. [Animation](guide/animation.md) covers view-first animation APIs, timing, easing, and playback control. Presentation-oriented pages cover images, gradients, visual objects, text fitting, font variation, render effects, view state effects, and scrollable content.

## Where To Go Next

If you are starting from application structure, read [Application Startup and Lifecycle](guide/application-startup-lifecycle.md), then [Configuration](guide/configuration.md), [View (Base UI Object)](guide/view.md), and [Layouts](guide/layouts.md).

If you are building a screen, start from the component or content type you need: [ImageView](guide/image-view.md), [Text Controls](guide/text-controls.md), [Text Button](guide/text-button.md), [Scroll Views](guide/scroll-views.md), [Navigator](guide/navigator.md), or [Dialog](guide/dialog.md).

If you are refining behavior or presentation, use the interaction, animation, visual, text, style, and utility guides as navigation points rather than prerequisites.

## Guide Index

### Views & Components

- [CanvasView](guide/canvas-view.md)
- [ImageView](guide/image-view.md)
- [Text Controls](guide/text-controls.md)
- [View (Base UI Object)](guide/view.md)
- [WebView](guide/web-view.md)

### Animation & Motion

- [Animation](guide/animation.md)

### Layout & Sizing

- [Layouts](guide/layouts.md)

### Input & Interaction

- [Chart](guide/chart.md)
- [Focus Manager](guide/focus-manager.md)
- [Input](guide/input.md)
- [Scroll Views](guide/scroll-views.md)

### Images & Visuals

- [Gradient](guide/gradient.md)
- [Image Loader](guide/image-loader.md)
- [Render Effects](guide/render-effects.md)
- [View Effects](guide/view-effects.md)
- [Visuals](guide/visuals.md)

### Text

- [Text](guide/text.md)
- [Text Button](guide/text-button.md)
- [Text Fit](guide/text-fit.md)
- [Text Font Variation](guide/text-font-variation.md)

### Application Framework

- [Application Startup and Lifecycle](guide/application-startup-lifecycle.md)

### Styling, Theme & Configuration

- [Configuration](guide/configuration.md)
- [Styles](guide/styles.md)
- [Text Style](guide/text-style.md)

### Utilities

- [Traits](guide/traits.md)
- [Types](guide/types.md)

### Uncategorized

- [Dialog](guide/dialog.md)
- [Navigator](guide/navigator.md)
