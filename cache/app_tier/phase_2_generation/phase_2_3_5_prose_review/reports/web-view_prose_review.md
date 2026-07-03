# WebView Prose Review

Changed prose:
- Tightened setup wording: `WebView` is laid out as a `Dali::Ui::View`, and a working view requires a target-platform web engine plugin.
- Corrected `ReloadWithoutCache` wording from “reports whether the operation started” to “returns whether the call succeeded,” matching the public header return description.
- Added that the callback overload of `EvaluateJavaScript` is used when the app needs a script result.
- Reworded screenshot guidance to distinguish synchronous `GetScreenshot` from callback-based `GetScreenshotAsynchronously`.
- Clarified input forwarding: `SetMouseEventsEnabled(false)` affects touch forwarding as documented by `FeedTouchEvent`, while `SetKeyEventsEnabled(false)` affects key forwarding.
- Reworded `ScrollEdgeBy` return behavior as a success result.
- Clarified cache/cookie sharing and resource-control wording.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/views/web/web-view.h` defines `Dali::Ui::WebView` as `public View`, documents the web engine plugin requirement, and declares all referenced typed setters, getters, actions, callbacks, and signals.
- `repos/dali-ui/dali-ui-foundation/public-api/views/web/web-view-types.h` defines `WebViewFindOption`, `WebViewScrollEdge`, `WebViewOverScrolled`, and `WebViewPageLoadError`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/web/web-view.cpp` forwards the public APIs used in the guide to `WebViewImpl`.
- `repos/dali-ui/dali-ui-foundation/integration-api/web-view-impl.cpp` confirms signal emission wiring, JavaScript callback/message forwarding, geolocation return behavior, manual key/touch forwarding, and cache/cookie clearing behavior.
- `repos/dali-ui/samples/web-view/web-view-example.cpp`, `repos/dali-ui/samples/web-view/web-browser-example.cpp`, and `repos/dali-ui/automated-tests/src/dali-ui-foundation/utc-Dali-WebView.cpp` confirm app-facing usage patterns for creation, loading, navigation, signals, JavaScript, screenshots, text search, cache, and cookies.

Remaining concerns:
- The guide examples are source-grounded snippets, not a complete compilable application. They assume normal DALi application setup and object lifetimes for signal/callback receivers.
- `LoadContents`, `StopLoading`, `Suspend`, `SuspendNetworkLoading`, and `CheckVideoPlayingAsynchronously` are public APIs but remain outside the main examples to preserve the draft structure and avoid mechanical API listing.
