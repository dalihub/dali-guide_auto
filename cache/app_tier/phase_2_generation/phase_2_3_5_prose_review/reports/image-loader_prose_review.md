# Image Loader Prose Review

Changed prose:
- Broadened the overview description of `Dali::Ui::ImageUrl` from encoded-buffer-only to externally supplied image resources, including encoded buffers.
- Replaced "documented defaults" with the explicit public defaults for `Dali::Ui::AsyncImageLoader::Load`: `Dali::SamplingMode::BOX_THEN_LINEAR` and orientation correction enabled.
- Clarified that `Dali::Ui::AsyncImageLoader` produces pixel data and does not attach results to a view.
- Corrected the encoded-buffer section so `Dali::Ui::ImageUrl::GetUrl` is described as a URL for `Dali::Ui::ImageView` and visual APIs, not as a public encoded-buffer load path for `Dali::Ui::AsyncImageLoader`.
- Replaced the encoded-buffer code example with a smaller `Dali::Ui::ImageView::SetResourceUrl` example using a retained `Dali::Ui::ImageUrl`.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/image-loader/async-image-loader.h` documents worker-thread loading, task ids, signal-before-load guidance, invalid `Dali::PixelData` failure detection, `Load` defaults, `Cancel`, `CancelAll`, `ImageLoadedSignal`, and downcast behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/image-loader/async-image-loader.cpp` confirms the public `Load` overloads use `Dali::SamplingMode::BOX_THEN_LINEAR`, orientation correction `true`, and pre-multiply off.
- `repos/dali-ui/dali-ui-foundation/internal/image-loader/async-image-loader-impl.cpp` confirms task tracking, signal emission with `Dali::PixelData`, and cancellation behavior.
- `repos/dali-ui/dali-ui-foundation/public-api/image-loader/image-url.h` and `image-url.cpp` confirm `Dali::Ui::ImageUrl::New`, `GetUrl`, and `DownCast`.
- `repos/dali-ui/dali-ui-foundation/internal/image-loader/image-url-impl.cpp` confirms encoded buffers are registered with the texture manager and removed when the handle/resource is no longer used.
- `repos/dali-ui/dali-ui-foundation/public-api/views/image/image-view.h` confirms `Dali::Ui::ImageView::SetResourceUrl` is a typed app-facing API for image resource URLs.

Remaining concerns:
- The guide intentionally leaves pixel-data-to-view application abstract because the reviewed `Dali::Ui::AsyncImageLoader` public API returns `Dali::PixelData`, while view attachment is handled by other dali-ui image/view APIs.
