---
title: ImageView
sidebar_label: ImageView
category: views-components
---

# ImageView

`Dali::Ui::ImageView` displays an image resource as a static image in a dali-ui view tree. It supports common static formats such as PNG, JPEG, BMP, and SVG; if an animated image URL is used, `ImageView` stays on the static image path and decodes the first frame.

## Table of Contents

- [Creating an ImageView](#creating-an-imageview)
- [Fitting, Sampling, and Decode Size](#fitting-sampling-and-decode-size)
- [Placeholders, Loading, and Reloading](#placeholders-loading-and-reloading)
- [Alpha Masks](#alpha-masks)
- [Pixel Area, Tint, and Alpha](#pixel-area-tint-and-alpha)
- [Load and Release Policy](#load-and-release-policy)
- [N-Patch Borders](#n-patch-borders)

## Creating an ImageView

Create `Dali::Ui::ImageView` with `Dali::Ui::ImageView::New()`, then set the image source with `SetResourceUrl()`. In application code, you can return it as `Dali::Ui::View` so the rest of the UI can treat it as a normal dali-ui view.

```cpp
#include <dali-ui-foundation/public-api/views/image/image-view.h>

Dali::Ui::View CreateProductImageView()
{
  Dali::Ui::ImageView image = Dali::Ui::ImageView::New();

  image.SetResourceUrl("images/product-main.png");
  image.SetPlaceholderUrl("images/product-placeholder.png");
  image.SetFittingMode(Dali::Ui::Image::FittingMode::FIT_KEEP_ASPECT_RATIO);

  return image;
}
```

Use `GetResourceUrl()` when you need to read back the current image source.

```cpp
Dali::String CurrentImageUrl(const Dali::Ui::ImageView& image)
{
  return image.GetResourceUrl();
}
```

## Fitting, Sampling, and Decode Size

`SetFittingMode()` controls how the image fits inside the view bounds. Use `FIT_KEEP_ASPECT_RATIO` for uncropped proportional fitting, `OVER_FIT_KEEP_ASPECT_RATIO` for proportional cover-style cropping, `FILL` for stretching, and `CENTER` for original-size placement.

`SetSamplingMode()` selects the scaling filter. `SetDesiredWidth()` and `SetDesiredHeight()` provide rasterization size hints to the image loader.

```cpp
void ConfigureGalleryTile(Dali::Ui::ImageView image)
{
  image.SetFittingMode(Dali::Ui::Image::FittingMode::OVER_FIT_KEEP_ASPECT_RATIO);
  image.SetSamplingMode(Dali::Ui::Image::SamplingMode::BOX_THEN_LINEAR);
  image.SetDesiredWidth(512);
  image.SetDesiredHeight(512);
}

bool UsesRequestedDecodeSize(const Dali::Ui::ImageView& image)
{
  return image.GetDesiredWidth() > 0 || image.GetDesiredHeight() > 0;
}
```

For responsive images, `SetImageLoadWithViewSize(true)` uses the resolved view size as the image load size and reloads when that size changes. Do not combine it with layout that depends on the true natural image size for aspect-ratio calculation.

```cpp
void ConfigureResponsivePhoto(Dali::Ui::ImageView image)
{
  image.SetImageLoadWithViewSize(true);
  image.SetFittingMode(Dali::Ui::Image::FittingMode::FIT_KEEP_ASPECT_RATIO);
}

bool LoadsWithViewSize(const Dali::Ui::ImageView& image)
{
  return image.IsImageLoadWithViewSizeEnabled();
}
```

## Placeholders, Loading, and Reloading

Image loading is asynchronous by default. With the default `Dali::Ui::Image::LoadPolicy::ATTACHED` policy, the image is normally loaded after the view is attached to the scene. Set a temporary image with `SetPlaceholderUrl()`, connect to `ResourceReadySignal()` for application follow-up, and use `DownCast()` when the signal gives you a ready `Dali::Ui::View` and you need `ImageView` APIs.

```cpp
class PhotoLoader
{
public:
  void Configure(Dali::Ui::ImageView image)
  {
    image.SetPlaceholderUrl("images/placeholder.png");
    image.ResourceReadySignal().Connect(this, &PhotoLoader::OnImageReady);
    image.SetResourceUrl("images/large-photo.jpg");
  }

  void Reload(Dali::Ui::ImageView image)
  {
    image.Reload();
  }

private:
  void OnImageReady(Dali::Ui::View view)
  {
    Dali::Ui::ImageView image = Dali::Ui::ImageView::DownCast(view);
    image.SetPlaceholderUrl("");
  }
};
```

`GetLoadingStatus()` returns the current `Dali::Ui::Visual::ResourceStatus` for the image visual. If the image resource may already be cached, check `IsResourceReady()` before relying only on a new `ResourceReadySignal()` connection.

```cpp
Dali::Ui::Visual::ResourceStatus ReadLoadingStatus(const Dali::Ui::ImageView& image)
{
  return image.GetLoadingStatus();
}
```

## Alpha Masks

Use `SetAlphaMaskUrl()` to apply the alpha channel of another image as a mask. `SetCropToMask(true)` crops the image to the mask bounds, while `SetMaskingMode()` selects whether masking is applied during rendering or loading.

```cpp
void ConfigureMaskedAvatar(Dali::Ui::ImageView image)
{
  image.SetResourceUrl("images/profile.png");
  image.SetAlphaMaskUrl("images/avatar-mask.png");
  image.SetCropToMask(true);
  image.SetMaskingMode(Dali::Ui::Image::MaskingType::MASKING_ON_RENDERING);
}

bool CropsToMaskBounds(const Dali::Ui::ImageView& image)
{
  return image.IsCropToMask();
}
```

Use the typed getters when restoring or inspecting mask configuration.

```cpp
Dali::String CurrentMaskUrl(const Dali::Ui::ImageView& image)
{
  return image.GetAlphaMaskUrl();
}

Dali::Ui::Image::MaskingType CurrentMaskingMode(const Dali::Ui::ImageView& image)
{
  return image.GetMaskingMode();
}
```

## Pixel Area, Tint, and Alpha

`SetPixelArea()` displays a normalized sub-region of the image as `(x, y, width, height)`. `SetImageColor()` applies a color multiplier, and `SetPreMultipliedAlpha()` configures alpha handling for the image visual.

```cpp
void ConfigureSpriteCell(Dali::Ui::ImageView image)
{
  image.SetPixelArea(Dali::Vector4(0.25f, 0.0f, 0.25f, 0.5f));
  image.SetImageColor(Dali::Ui::UiColor(1.0f, 1.0f, 1.0f, 0.85f));
  image.SetPreMultipliedAlpha(true);
}

Dali::Vector4 CurrentPixelArea(const Dali::Ui::ImageView& image)
{
  return image.GetPixelArea();
}

bool UsesPreMultipliedAlpha(const Dali::Ui::ImageView& image)
{
  return image.IsPreMultipliedAlpha();
}
```

## Load and Release Policy

`SetLoadPolicy()` controls when the image begins loading. `Dali::Ui::Image::LoadPolicy::ATTACHED` defers loading until the view is attached to the scene, while `Dali::Ui::Image::LoadPolicy::IMMEDIATE` starts loading as soon as a URL is available.

`SetReleasePolicy()` controls when cached image resources are released. Use `SetSynchronousLoading()` only when a blocking main-thread load is acceptable, and use `SetFastTrackUpload()` to enable the fast-track GPU upload path.

```cpp
void ConfigureFeedImage(Dali::Ui::ImageView image)
{
  image.SetLoadPolicy(Dali::Ui::Image::LoadPolicy::ATTACHED);
  image.SetReleasePolicy(Dali::Ui::Image::ReleasePolicy::DETACHED);
  image.SetSynchronousLoading(false);
  image.SetFastTrackUpload(true);
  image.SetOrientationCorrection(true);
}

bool LoadsSynchronously(const Dali::Ui::ImageView& image)
{
  return image.IsSynchronousLoading();
}
```

Typed getters let you preserve policy choices across rebuilt views.

```cpp
Dali::Ui::Image::LoadPolicy CurrentLoadPolicy(const Dali::Ui::ImageView& image)
{
  return image.GetLoadPolicy();
}

Dali::Ui::Image::ReleasePolicy CurrentReleasePolicy(const Dali::Ui::ImageView& image)
{
  return image.GetReleasePolicy();
}

bool UsesOrientationCorrection(const Dali::Ui::ImageView& image)
{
  return image.IsOrientationCorrectionEnabled();
}
```

## N-Patch Borders

Use `SetNPatchBorder()` for resizable image assets where edge regions should remain stable while the center stretches. The border values use the same order as `Dali::Extents`: `(left, right, top, bottom)`. `SetNPatchBorderOnly(true)` renders only the border regions and omits the center.

```cpp
Dali::Ui::ImageView CreateResizablePanelImage()
{
  Dali::Ui::ImageView image = Dali::Ui::ImageView::New();

  image.SetResourceUrl("images/panel.9.png");
  image.SetNPatchBorder(Dali::Vector4(12.0f, 12.0f, 12.0f, 12.0f));
  image.SetNPatchBorderOnly(false);

  return image;
}
```

Read back the border configuration with the typed getters.

```cpp
Dali::Vector4 CurrentNPatchBorder(const Dali::Ui::ImageView& image)
{
  return image.GetNPatchBorder();
}

bool RendersOnlyNPatchBorder(const Dali::Ui::ImageView& image)
{
  return image.IsNPatchBorderOnly();
}
```
