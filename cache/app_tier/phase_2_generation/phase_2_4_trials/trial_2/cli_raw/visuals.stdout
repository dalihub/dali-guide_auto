---
title: Visuals
sidebar_label: Visuals
category: images-visuals
---

# Visuals

Visuals are `dali-ui` renderable objects that you attach to a `Dali::Ui::View` for image resources, color fills, gradients, text, borders, animated images, and Lottie content.

## Table of Contents

- [Attach Visuals to a View](#attach-visuals-to-a-view)
- [Place and Order Visuals](#place-and-order-visuals)
- [Color and Border Visuals](#color-and-border-visuals)
- [Image Visuals](#image-visuals)
- [Animated Image Visuals](#animated-image-visuals)
- [Gradient Visuals](#gradient-visuals)
- [Text and Lottie Visuals](#text-and-lottie-visuals)
- [Property Ownership Reference](#property-ownership-reference)

## Attach Visuals to a View

Create visuals with their typed `New()` factory, configure them with typed setters, then attach them to a `Dali::Ui::View` with `Dali::Ui::View::AddVisual`. A `Dali::Ui::VisualBase` can belong to one view and one `Dali::Ui::Visual::ContainerRangeType` at a time. Adding the same visual to another `Dali::Ui::View` or container range detaches it from the previous owner.

```cpp
bool AddCardBackground(Dali::Ui::View card)
{
  Dali::Ui::ColorVisual background = Dali::Ui::ColorVisual::New();
  background.SetName("CardBackground");
  background.SetColor(Dali::Ui::UiColor(0xF4F6FA));
  background.SetCornerRadius(18.0f);

  return card.AddVisual(
    background,
    Dali::Ui::Visual::ContainerRangeType::BETWEEN_BACKGROUND_EFFECT_AND_BACKGROUND);
}
```

Use `Dali::Ui::View::AddVisuals` when you want declarative insertion and are comfortable with assertion-based failure handling. Use `Dali::Ui::View::AddVisual` when application code needs the returned `bool`.

```cpp
void AddLayeredDecoration(Dali::Ui::View view)
{
  Dali::Ui::ColorVisual fill = Dali::Ui::ColorVisual::New();
  fill.SetName("Fill");
  fill.SetColor(Dali::Ui::UiColor(0xFFFFFF));

  Dali::Ui::BorderVisual outline = Dali::Ui::BorderVisual::New();
  outline.SetName("Outline");
  outline.SetBorderSize(2.0f);
  outline.SetAntiAliasingEnabled(true);

  view.AddVisuals(
    Dali::Ui::Visual::ContainerRangeType::BETWEEN_BACKGROUND_AND_CONTENT,
    {fill, outline});
}
```

Avoid creating or changing `Dali::Ui::VisualBase` properties during layout calculation. Configure visuals before layout work or in normal application event handling.

## Place and Order Visuals

`Dali::Ui::VisualBase` provides transform-style placement APIs for visuals attached to a view. `SetOrigin` chooses the reference point in the view, `SetPivot` chooses the reference point in the visual, and `SetWidth`, `SetHeight`, `SetOffsetX`, and `SetOffsetY` set the size and offset from those points. Use `SetProportionFlags` to choose which offset or size axes are proportional to the attached view size.

```cpp
Dali::Ui::ColorVisual CreateBadgePlate()
{
  Dali::Ui::ColorVisual badge = Dali::Ui::ColorVisual::New();
  badge.SetName("BadgePlate");
  badge.SetColor(Dali::Ui::UiColor(0x1B1F24));
  badge.SetOrigin(Dali::Ui::Align::TOP_END);
  badge.SetPivot(Dali::Ui::Align::TOP_END);
  badge.SetProportionFlags(Dali::Ui::Visual::Transform::ProportionFlags::NONE);
  badge.SetWidth(96.0f);
  badge.SetHeight(32.0f);
  badge.SetOffsetX(-12.0f);
  badge.SetOffsetY(12.0f);
  badge.SetCornerRadius(16.0f);
  return badge;
}
```

Sibling order is local to the selected `Dali::Ui::Visual::ContainerRangeType`. Use `RaiseToTop`, `LowerToBottom`, `RaiseAbove`, `LowerBelow`, or `SetSiblingOrder` to adjust visuals in the same container.

```cpp
void PutOutlineAboveFill(Dali::Ui::View view)
{
  Dali::Ui::VisualBase fill = view.GetVisualAt(
    Dali::Ui::Visual::ContainerRangeType::BETWEEN_BACKGROUND_AND_CONTENT,
    0u);

  Dali::Ui::VisualBase outline = view.GetVisualAt(
    Dali::Ui::Visual::ContainerRangeType::BETWEEN_BACKGROUND_AND_CONTENT,
    1u);

  if(fill && outline)
  {
    outline.RaiseAbove(fill);
  }
}
```

Call `Dali::Ui::VisualBase::Detach` or `Dali::Ui::View::RemoveVisual` when a decoration is no longer needed.

```cpp
void RemoveFirstContentVisual(Dali::Ui::View view)
{
  Dali::Ui::VisualBase visual = view.GetVisualAt(
    Dali::Ui::Visual::ContainerRangeType::BETWEEN_BACKGROUND_AND_CONTENT,
    0u);

  if(visual)
  {
    visual.Detach();
  }
}
```

## Color and Border Visuals

Use `Dali::Ui::ColorVisual` for solid fills, shadows, overlays, and cutout effects. It supports the shared `Dali::Ui::VisualBase` decoration APIs such as `SetCornerRadius`, `SetCornerSquareness`, and `SetBorderlineWidth`.

```cpp
Dali::Ui::ColorVisual CreateSoftShadow()
{
  using Dali::Ui::CutoutPolicy;

  Dali::Ui::ColorVisual shadow = Dali::Ui::ColorVisual::New();
  shadow.SetName("SoftShadow");
  shadow.SetColor(Dali::Ui::UiColor(0x000000));
  shadow.SetBlurRadius(18.0f);
  shadow.SetCutoutPolicy(CutoutPolicy::CUTOUT_VIEW_WITH_CORNER_RADIUS);
  shadow.SetOrigin(Dali::Ui::Align::CENTER);
  shadow.SetPivot(Dali::Ui::Align::CENTER);
  shadow.SetWidth(1.0f);
  shadow.SetHeight(1.0f);
  shadow.SetProportionFlags(Dali::Ui::Visual::Transform::ProportionFlags::SIZE_PROPORTIONAL);
  shadow.SetExtraWidth(24.0f);
  shadow.SetExtraHeight(24.0f);
  return shadow;
}
```

Use `Dali::Ui::BorderVisual` when the visual itself is the border rectangle. Configure color with `SetColor`, thickness with `SetBorderSize`, and edge smoothing with `SetAntiAliasingEnabled`.

```cpp
Dali::Ui::BorderVisual CreateFocusRing()
{
  Dali::Ui::BorderVisual ring = Dali::Ui::BorderVisual::New();
  ring.SetName("FocusRing");
  ring.SetColor(Dali::Ui::UiColor(0x2B74FF));
  ring.SetBorderSize(3.0f);
  ring.SetAntiAliasingEnabled(true);
  return ring;
}
```

## Image Visuals

Use `Dali::Ui::ImageVisual` for a static image resource. Set the resource with `SetResourceUrl`, then choose fitting, loading, release, sizing, and fallback behavior with typed image APIs.

```cpp
Dali::Ui::ImageVisual CreateThumbnail(const Dali::String& url)
{
  Dali::Ui::ImageVisual image = Dali::Ui::ImageVisual::New();
  image.SetName("Thumbnail");
  image.SetResourceUrl(url);
  image.SetFittingMode(Dali::Ui::Image::FittingMode::FIT_KEEP_ASPECT_RATIO);
  image.SetDesiredWidth(240);
  image.SetDesiredHeight(160);
  image.SetLoadPolicy(Dali::Ui::Image::LoadPolicy::ATTACHED);
  image.SetReleasePolicy(Dali::Ui::Image::ReleasePolicy::DETACHED);
  image.SetBrokenImageEnabled(true);
  image.SetOrientationCorrection(true);
  return image;
}
```

For masked images, use `SetAlphaMaskUrl`, `SetMaskContentScale`, `SetCropToMask`, and `SetMaskingType`. The same masking concepts are also available on `Dali::Ui::AnimatedImageVisual`.

```cpp
Dali::Ui::ImageVisual CreateMaskedAvatar(const Dali::String& photoUrl, const Dali::String& maskUrl)
{
  Dali::Ui::ImageVisual avatar = Dali::Ui::ImageVisual::New();
  avatar.SetResourceUrl(photoUrl);
  avatar.SetAlphaMaskUrl(maskUrl);
  avatar.SetMaskContentScale(1.0f);
  avatar.SetCropToMask(true);
  avatar.SetMaskingType(Dali::Ui::Image::MaskingType::MASKING_ON_RENDERING);
  avatar.SetFittingMode(Dali::Ui::Image::FittingMode::OVER_FIT_KEEP_ASPECT_RATIO);
  avatar.SetDesiredWidth(128);
  avatar.SetDesiredHeight(128);
  return avatar;
}
```

For N-patch resources, use `SetNPatchBorder`, `SetNPatchBorderOnly`, `SetNPatchAuxiliaryImage`, and `SetNPatchAuxiliaryImageAlpha`.

```cpp
Dali::Ui::ImageVisual CreateNinePatchPanel(const Dali::String& url)
{
  Dali::Ui::ImageVisual panel = Dali::Ui::ImageVisual::New();
  panel.SetResourceUrl(url);
  panel.SetNPatchBorder(Dali::Extents(18u, 18u, 18u, 18u));
  panel.SetNPatchBorderOnly(false);
  return panel;
}
```

## Animated Image Visuals

Use `Dali::Ui::AnimatedImageVisual` for animated image resources or image sequences. For a sequence, pass multiple frame URLs with `SetResourceUrlList`. Use `SetFrameDelay`, `SetBatchSize`, and `SetCacheSize` to tune sequence playback and buffering.

```cpp
Dali::Ui::AnimatedImageVisual CreateFrameSequence()
{
  Dali::Ui::AnimatedImageVisual visual = Dali::Ui::AnimatedImageVisual::New();
  visual.SetName("LoadingSequence");
  visual.SetResourceUrlList({
    Dali::String("images/loading-001.png"),
    Dali::String("images/loading-002.png"),
    Dali::String("images/loading-003.png")
  });
  visual.SetDesiredWidth(96);
  visual.SetDesiredHeight(96);
  visual.SetFrameDelay(80);
  visual.SetBatchSize(4);
  visual.SetCacheSize(12);
  visual.SetLoopCount(3);
  visual.SetStopBehavior(Dali::Ui::AnimatedImage::StopBehavior::FIRST_FRAME);
  return visual;
}
```

Control playback with `Play`, `Pause`, `Stop`, and `JumpTo`. `GetTotalFrameNumber` returns `-1` until image decoding is complete.

```cpp
void RestartIfReady(Dali::Ui::AnimatedImageVisual visual)
{
  if(visual.GetTotalFrameNumber() > 0)
  {
    visual.JumpTo(0);
    visual.Play();
  }
}

void PauseOnCurrentFrame(Dali::Ui::AnimatedImageVisual visual)
{
  if(visual.GetPlayState() == Dali::Ui::AnimatedImage::PlayState::PLAYING)
  {
    visual.Pause();
  }
}
```

Use `SetFrameSpeedFactor` to scale playback speed and `SetPlayRange` when an app should play only a subset of frames.

```cpp
void ConfigurePlaybackRange(Dali::Ui::AnimatedImageVisual visual)
{
  Dali::Property::Array range;
  range.PushBack(4);
  range.PushBack(20);

  visual.SetPlayRange(range);
  visual.SetFrameSpeedFactor(1.5f);
  visual.Play();
}
```

## Gradient Visuals

Use `Dali::Ui::GradientVisual` for linear, radial, or conic color transitions. A gradient needs at least two `Dali::Ui::Gradient::StopNode` values.

```cpp
Dali::Ui::GradientVisual CreateLinearHeaderGradient()
{
  Dali::Ui::GradientVisual gradient = Dali::Ui::GradientVisual::New();
  gradient.SetName("HeaderGradient");
  gradient.SetLinearGradient(Dali::Vector2(-0.5f, 0.0f), Dali::Vector2(0.5f, 0.0f));
  gradient.SetUnits(Dali::Ui::Gradient::Units::OBJECT_BOUNDING_BOX);
  gradient.SetSpreadMethod(Dali::Ui::Gradient::SpreadMethod::PAD);
  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0x1E5EFF)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0x00BFA5))
  });
  return gradient;
}
```

Switch the gradient geometry with typed methods rather than editing generic properties.

```cpp
void MakeRadialHighlight(Dali::Ui::GradientVisual gradient)
{
  gradient.SetRadialGradient(Dali::Vector2(0.0f, 0.0f), 0.55f);
  gradient.SetStopNodes({
    Dali::Ui::Gradient::StopNode(0.0f, Dali::Ui::UiColor(0xFFFFFF)),
    Dali::Ui::Gradient::StopNode(1.0f, Dali::Ui::UiColor(0x3467FF))
  });
}

void MakeConicAccent(Dali::Ui::GradientVisual gradient)
{
  gradient.SetConicGradient(Dali::Vector2(0.0f, 0.0f), Dali::Radian(0.0f));
}
```

## Text and Lottie Visuals

Use `Dali::Ui::TextVisual` when text is part of a custom visual layer rather than a text control. Configure text content, font, alignment, wrapping, overflow, and color with typed APIs.

```cpp
Dali::Ui::TextVisual CreateBadgeText()
{
  Dali::Ui::TextVisual text = Dali::Ui::TextVisual::New();
  text.SetName("BadgeText");
  text.SetText("NEW");
  text.SetFontFamily("Sans");
  text.SetFontSize(18.0f);
  text.SetFontWeight(Dali::Ui::Text::FontWeight::BOLD);
  text.SetMultiLine(false);
  text.SetHorizontalAlignment(Dali::Ui::Text::Alignment::CENTER);
  text.SetVerticalAlignment(Dali::Ui::Text::Alignment::CENTER);
  text.SetTextOverflowMode(Dali::Ui::Text::OverflowMode::ELLIPSIS);
  text.SetTextColor(Dali::Ui::UiColor(0xFFFFFF));
  return text;
}
```

Use `Dali::Ui::LottieAnimationVisual` for animated vector resources. It shares image-style sizing and playback APIs with animated images, and adds Lottie-specific options such as `SetLoopingMode`, `SetRenderScale`, `SetFrameCacheEnabled`, and `SetAspectFitEnabled`.

```cpp
Dali::Ui::LottieAnimationVisual CreateSuccessAnimation(const Dali::String& url)
{
  Dali::Ui::LottieAnimationVisual lottie = Dali::Ui::LottieAnimationVisual::New();
  lottie.SetName("SuccessAnimation");
  lottie.SetResourceUrl(url);
  lottie.SetDesiredWidth(220);
  lottie.SetDesiredHeight(220);
  lottie.SetLoopCount(2);
  lottie.SetLoopingMode(Dali::Ui::LottieAnimation::LoopingMode::RESTART);
  lottie.SetFrameSpeedFactor(1.0f);
  lottie.SetAspectFitEnabled(true);
  lottie.SetFrameCacheEnabled(true);
  lottie.SetRenderScale(1.0f);
  return lottie;
}
```

## Property Ownership Reference

Prefer typed setters and getters in application code. Property constants are still useful when mapping style data, inspecting metadata, or sharing configuration tables.

| Visual owner | Owned property constants |
| --- | --- |
| `Dali::Ui::VisualBase` | `Dali::Ui::VisualBasePropertyIndex::TRANSFORM`, `Dali::Ui::VisualBasePropertyIndex::SHADER`, `Dali::Ui::VisualBasePropertyIndex::MIX_COLOR`, `Dali::Ui::VisualBasePropertyIndex::OPACITY`, `Dali::Ui::VisualBasePropertyIndex::TYPE` |
| `Dali::Ui::ColorVisual::Property` | `BLUR_RADIUS`, `CUTOUT_POLICY` |
| `Dali::Ui::BorderVisual::Property` | `BORDER_SIZE`, `ANTI_ALIASING` |
| `Dali::Ui::GradientVisual::Property` | `START_OFFSET`, `STOP_OFFSET`, `STOP_COLOR`, `UNITS`, `SPREAD_METHOD`, `START_POSITION`, `END_POSITION`, `CENTER`, `RADIUS`, `START_ANGLE` |
| `Dali::Ui::ImageVisual::Property` | `URL`, `SYNCHRONOUS_LOADING`, `DESIRED_WIDTH`, `DESIRED_HEIGHT`, `SAMPLING_MODE`, `PIXEL_AREA`, `WRAP_MODE_U`, `WRAP_MODE_V`, `ENABLE_BROKEN_IMAGE`, `LOAD_POLICY`, `RELEASE_POLICY`, `FITTING_MODE`, `ORIENTATION_CORRECTION`, `SYNCHRONOUS_SIZING`, `FAST_TRACK_UPLOADING`, `BORDER`, `BORDER_ONLY`, `AUXILIARY_IMAGE`, `AUXILIARY_IMAGE_ALPHA`, `PRE_MULTIPLIED_ALPHA`, `ALPHA_MASK_URL`, `MASK_CONTENT_SCALE`, `CROP_TO_MASK`, `MASKING_TYPE` |
| `Dali::Ui::AnimatedImageVisual::Property` | `URL`, `SYNCHRONOUS_LOADING`, `DESIRED_WIDTH`, `DESIRED_HEIGHT`, `SAMPLING_MODE`, `PIXEL_AREA`, `WRAP_MODE_U`, `WRAP_MODE_V`, `ENABLE_BROKEN_IMAGE`, `LOAD_POLICY`, `RELEASE_POLICY`, `FITTING_MODE`, `ORIENTATION_CORRECTION`, `SYNCHRONOUS_SIZING`, `PRE_MULTIPLIED_ALPHA`, `ALPHA_MASK_URL`, `MASK_CONTENT_SCALE`, `CROP_TO_MASK`, `MASKING_TYPE`, `LOOP_COUNT`, `PLAY_RANGE`, `STOP_BEHAVIOR`, `FRAME_SPEED_FACTOR`, `BATCH_SIZE`, `CACHE_SIZE`, `FRAME_DELAY`, `PLAY_STATE`, `CURRENT_FRAME_NUMBER`, `TOTAL_FRAME_NUMBER` |
| `Dali::Ui::LottieAnimationVisual::Property` | `URL`, `SYNCHRONOUS_LOADING`, `DESIRED_WIDTH`, `DESIRED_HEIGHT`, `SAMPLING_MODE`, `PIXEL_AREA`, `WRAP_MODE_U`, `WRAP_MODE_V`, `ENABLE_BROKEN_IMAGE`, `LOAD_POLICY`, `RELEASE_POLICY`, `ORIENTATION_CORRECTION`, `SYNCHRONOUS_SIZING`, `LOOP_COUNT`, `PLAY_RANGE`, `STOP_BEHAVIOR`, `FRAME_SPEED_FACTOR`, `LOOPING_MODE`, `REDRAW_IN_SCALING_DOWN`, `REDRAW_IN_SCALING_UP`, `ENABLE_FRAME_CACHE`, `NOTIFY_AFTER_RASTERIZATION`, `RENDER_SCALE`, `ENABLE_ASPECT_FIT`, `PLAY_STATE`, `CURRENT_FRAME_NUMBER`, `TOTAL_FRAME_NUMBER`, `CONTENT_INFO`, `MARKER_INFO` |
| `Dali::Ui::TextVisual::Property` | `TEXT`, `FONT_FAMILY`, `FONT_SIZE`, `FONT_WEIGHT`, `FONT_WIDTH`, `FONT_SLANT`, `MULTI_LINE`, `LINE_WRAP_MODE`, `HORIZONTAL_ALIGNMENT`, `VERTICAL_ALIGNMENT`, `OVERFLOW_MODE`, `LINE_HEIGHT`, `LINE_HEIGHT_MODE`, `TEXT_COLOR`, `MARKUP_ENABLED` |
