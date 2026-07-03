---
title: Image Loader
sidebar_label: Image Loader
category: images-visuals
---

# Image Loader

`Dali::Ui::AsyncImageLoader` loads image pixel data asynchronously for `Dali::Ui::View`-based dali-ui applications, while `Dali::Ui::ImageUrl` wraps image data that is already held in an encoded buffer.

## Table of Contents

- [Loading Images Asynchronously](#loading-images-asynchronously)
- [Connecting Completion Handling Before Loading](#connecting-completion-handling-before-loading)
- [Tracking Requests for View State](#tracking-requests-for-view-state)
- [Cancelling Obsolete Loads](#cancelling-obsolete-loads)
- [Loading from Encoded Image Buffers](#loading-from-encoded-image-buffers)
- [Moving and Downcasting Handles](#moving-and-downcasting-handles)

## Loading Images Asynchronously

Create one `Dali::Ui::AsyncImageLoader` for the part of your dali-ui app that owns image requests. `Dali::Ui::AsyncImageLoader::Load` starts an asynchronous load and returns a task id. Use the overload with `Dali::ImageDimensions` when the loaded pixel data should be fitted to a target size.

```cpp
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>
#include <dali-ui-foundation/public-api/views/view.h>

class ThumbnailLoader
{
public:
  ThumbnailLoader()
  : mLoader(Dali::Ui::AsyncImageLoader::New())
  {
  }

  uint32_t LoadThumbnail(const Dali::String& imageUrl)
  {
    const Dali::ImageDimensions thumbnailSize(128, 128);
    return mLoader.Load(imageUrl, thumbnailSize);
  }

private:
  Dali::Ui::AsyncImageLoader mLoader;
};
```

`Dali::Ui::AsyncImageLoader::Load(const Dali::String&, Dali::ImageDimensions)` uses the loader's documented defaults for sampling and orientation correction. Keep the returned task id when you need to match a later completion callback to the view state that requested it.

## Connecting Completion Handling Before Loading

Connect `Dali::Ui::AsyncImageLoader::ImageLoadedSignal` before calling `Dali::Ui::AsyncImageLoader::Load`. The completion signal uses the task id and loaded `Dali::PixelData`; an invalid `Dali::PixelData` indicates that loading did not produce usable pixel data.

```cpp
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>

class ImageLoadController
{
public:
  ImageLoadController()
  : mLoader(Dali::Ui::AsyncImageLoader::New())
  {
    mLoader.ImageLoadedSignal().Connect(this, &ImageLoadController::OnImageLoaded);
  }

  void RequestImage(const Dali::String& imageUrl)
  {
    mCurrentTaskId = mLoader.Load(imageUrl, Dali::ImageDimensions(320, 180));
  }

private:
  void OnImageLoaded(uint32_t loadedTaskId, Dali::PixelData pixelData)
  {
    if(loadedTaskId == mCurrentTaskId && pixelData)
    {
      mLastCompletedTaskId = loadedTaskId;
    }
  }

  Dali::Ui::AsyncImageLoader mLoader;
  uint32_t                   mCurrentTaskId{0u};
  uint32_t                   mLastCompletedTaskId{0u};
};
```

Use the task id rather than only the URL when a `Dali::Ui::View` can be rebound to a different image while an older request is still in flight.

## Tracking Requests for View State

In a dali-ui app, keep the image request state beside the `Dali::Ui::View` that will consume the result. This avoids applying stale image data to a view that has been reused for another item.

```cpp
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>
#include <dali-ui-foundation/public-api/views/view.h>

class ViewImageState
{
public:
  explicit ViewImageState(Dali::Ui::View view)
  : mView(view),
    mLoader(Dali::Ui::AsyncImageLoader::New())
  {
    mLoader.ImageLoadedSignal().Connect(this, &ViewImageState::OnImageLoaded);
  }

  void LoadForView(const Dali::String& imageUrl)
  {
    mPendingTaskId = mLoader.Load(imageUrl, Dali::ImageDimensions(240, 240));
    mImageReady    = false;
  }

private:
  void OnImageLoaded(uint32_t loadedTaskId, Dali::PixelData pixelData)
  {
    if(loadedTaskId == mPendingTaskId && pixelData)
    {
      mImageReady = true;
    }
  }

  Dali::Ui::View             mView;
  Dali::Ui::AsyncImageLoader mLoader;
  uint32_t                   mPendingTaskId{0u};
  bool                       mImageReady{false};
};
```

`Dali::Ui::AsyncImageLoader` only performs the load. The view-specific decision about how to use successful `Dali::PixelData` should stay in your view or view-model layer.

## Cancelling Obsolete Loads

Use `Dali::Ui::AsyncImageLoader::Cancel` when a known task is no longer needed. Use `Dali::Ui::AsyncImageLoader::CancelAll` when the owner is being cleared and every queued request from that loader is obsolete.

```cpp
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>

class ReusableImageSlot
{
public:
  ReusableImageSlot()
  : mLoader(Dali::Ui::AsyncImageLoader::New())
  {
    mLoader.ImageLoadedSignal().Connect(this, &ReusableImageSlot::OnImageLoaded);
  }

  void SetImageUrl(const Dali::String& imageUrl)
  {
    if(mTaskId != 0u)
    {
      const bool removedFromQueue = mLoader.Cancel(mTaskId);
      if(removedFromQueue)
      {
        mTaskId = 0u;
      }
    }

    mTaskId = mLoader.Load(imageUrl, Dali::ImageDimensions(320, 180));
  }

  void Clear()
  {
    mLoader.CancelAll();
    mTaskId = 0u;
  }

private:
  void OnImageLoaded(uint32_t loadedTaskId, Dali::PixelData pixelData)
  {
    if(loadedTaskId == mTaskId && pixelData)
    {
      mCompletedTaskId = loadedTaskId;
    }
  }

  Dali::Ui::AsyncImageLoader mLoader;
  uint32_t                   mTaskId{0u};
  uint32_t                   mCompletedTaskId{0u};
};
```

`Dali::Ui::AsyncImageLoader::Cancel` returns whether the queued task was removed. A task that could not be cancelled may still emit `Dali::Ui::AsyncImageLoader::ImageLoadedSignal`, so keep the task-id check in the callback.

## Loading from Encoded Image Buffers

Use `Dali::Ui::ImageUrl::New` when your app already has a `Dali::EncodedImageBuffer`. `Dali::Ui::ImageUrl::GetUrl` returns the URL string that dali-ui image loading APIs can consume.

Keep the `Dali::Ui::ImageUrl` handle alive while the external buffer-backed URL is still needed.

```cpp
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>
#include <dali-ui-foundation/public-api/image-loader/image-url.h>

class EncodedImageLoader
{
public:
  EncodedImageLoader()
  : mLoader(Dali::Ui::AsyncImageLoader::New())
  {
    mLoader.ImageLoadedSignal().Connect(this, &EncodedImageLoader::OnImageLoaded);
  }

  void LoadEncodedImage(const Dali::EncodedImageBuffer& encodedImageBuffer)
  {
    mImageUrl = Dali::Ui::ImageUrl::New(encodedImageBuffer);
    mTaskId   = mLoader.Load(mImageUrl.GetUrl(), Dali::ImageDimensions(256, 256));
  }

private:
  void OnImageLoaded(uint32_t loadedTaskId, Dali::PixelData pixelData)
  {
    if(loadedTaskId == mTaskId && pixelData)
    {
      mReadyTaskId = loadedTaskId;
    }
  }

  Dali::Ui::AsyncImageLoader mLoader;
  Dali::Ui::ImageUrl         mImageUrl;
  uint32_t                   mTaskId{0u};
  uint32_t                   mReadyTaskId{0u};
};
```

`Dali::Ui::ImageUrl` is an owning dali-ui handle for an external image resource URL. When the handle and any visual references are no longer used, the underlying buffer can be released by the texture manager.

## Moving and Downcasting Handles

`Dali::Ui::AsyncImageLoader` and `Dali::Ui::ImageUrl` are handle types. You can move them when transferring ownership between small helper objects, and you can use `Dali::Ui::AsyncImageLoader::DownCast` or `Dali::Ui::ImageUrl::DownCast` when a generic `Dali::BaseHandle` is expected to refer to one of these resources.

```cpp
#include <utility>
#include <dali-ui-foundation/public-api/image-loader/async-image-loader.h>
#include <dali-ui-foundation/public-api/image-loader/image-url.h>

Dali::Ui::AsyncImageLoader AdoptLoader(Dali::Ui::AsyncImageLoader loader)
{
  Dali::Ui::AsyncImageLoader adopted = std::move(loader);
  return adopted;
}

Dali::Ui::AsyncImageLoader AsAsyncImageLoader(Dali::BaseHandle handle)
{
  return Dali::Ui::AsyncImageLoader::DownCast(handle);
}

Dali::Ui::ImageUrl AsImageUrl(Dali::BaseHandle handle)
{
  return Dali::Ui::ImageUrl::DownCast(handle);
}
```

A failed downcast returns an uninitialized handle. Check the returned handle before calling member functions such as `Dali::Ui::ImageUrl::GetUrl` or `Dali::Ui::AsyncImageLoader::Load`.