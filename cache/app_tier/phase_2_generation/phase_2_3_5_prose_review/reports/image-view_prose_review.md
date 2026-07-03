# ImageView Prose Review

Changed prose:
- Replaced “ONLY static image formats” with a more precise static-image description. `ImageView` uses the static image visual path even for animated URLs and decodes the first frame.
- Clarified `SetImageLoadWithViewSize(true)` as using the resolved view size as the load size and reloading when the view size changes. Added the source-documented caution about layouts that depend on the true natural image size.
- Clarified default loading flow: asynchronous by default and normally deferred by `LoadPolicy::ATTACHED`.
- Adjusted placeholder/signal prose to say `ResourceReadySignal()` is for application follow-up and that `IsResourceReady()` should be checked when cached resources may already be ready.
- Tightened load-policy wording for `IMMEDIATE`, synchronous loading, and fast-track upload.
- Corrected N-patch border order from `(left, top, right, bottom)` to the implementation order matching `Dali::Extents`: `(left, right, top, bottom)`.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/image/image-view.h`: public typed API for `SetResourceUrl()`, `SetFittingMode()`, `SetImageLoadWithViewSize()`, masking, loading policies, N-patch border, and `ResourceReadySignal()`.
- `repos/dali-ui/dali-ui-foundation/integration-api/image-view-impl.cpp`: defaults include `LoadPolicy::ATTACHED`, asynchronous loading, static image visual creation with `IMAGE_VISUAL_LOAD_STATIC_IMAGES_ONLY`, placeholder removal on resource ready, view-size loading behavior, and N-patch property forwarding.
- `repos/dali-ui/dali-ui-foundation/public-api/image/image-enumerations.h`: enum meanings for fitting, masking, sampling, load, and release policies.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `ResourceReadySignal()` behavior and the cached-resource caveat with `IsResourceReady()`.
- `repos/dali-core/dali/public-api/object/property-value.cpp` and `repos/dali-ui/dali-ui-foundation/public-api/visuals/image-visual-properties.h`: `Vector4` border conversion follows `Extents` order: start/end/top/bottom.

Remaining concerns:
- Code blocks were preserved. The placeholder example still clears the placeholder manually after readiness, although the implementation also unregisters the placeholder automatically when the main image visual becomes ready.
