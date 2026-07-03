---
title: WebView
sidebar_label: WebView
category: views-components
---

# WebView

`Dali::Ui::WebView` embeds web content in a dali-ui application as a `Dali::Ui::View`.

## Table of Contents

- [Create and Configure a WebView](#create-and-configure-a-webview)
- [Load Content and Navigate](#load-content-and-navigate)
- [Track Page Loading and Page State](#track-page-loading-and-page-state)
- [Integrate JavaScript](#integrate-javascript)
- [Search, Capture, and Read Page Content](#search-capture-and-read-page-content)
- [Handle Input, Scrolling, Fullscreen, and Resources](#handle-input-scrolling-fullscreen-and-resources)

## Create and Configure a WebView

Create the control with `Dali::Ui::WebView::New`, then configure it with typed setters before loading content. `Dali::Ui::WebView` is a `Dali::Ui::View`, so keep it in your app's view tree and lay it out the same way as other dali-ui views.

A working `Dali::Ui::WebView` requires a web engine plugin on the target platform.

```cpp
Dali::Ui::WebView CreateWebView()
{
  Dali::Ui::WebView webView = Dali::Ui::WebView::New();

  webView.SetUserAgent(Dali::String("DaliUiApp/1.0"));
  webView.SetDocumentBackgroundColor(Dali::Vector4(1.0f, 1.0f, 1.0f, 1.0f));

  webView.SetMouseEventsEnabled(true);
  webView.SetKeyEventsEnabled(true);
  webView.SetVideoHoleEnabled(true);
  webView.SetCursorEnabledByClient(true);

  webView.SetPageZoomFactor(1.0f);
  webView.SetTextZoomFactor(1.0f);
  webView.SetScaleFactor(1.0f, Dali::Vector2(0.0f, 0.0f));

  webView.SetTilesClearedWhenHidden(true);
  webView.SetTileCoverAreaMultiplier(2.0f);

  return webView;
}
```

Use typed getters such as `Dali::Ui::WebView::GetUserAgent`, `Dali::Ui::WebView::IsMouseEventsEnabled`, `Dali::Ui::WebView::IsKeyEventsEnabled`, `Dali::Ui::WebView::IsVideoHoleEnabled`, `Dali::Ui::WebView::GetPageZoomFactor`, `Dali::Ui::WebView::GetTextZoomFactor`, and `Dali::Ui::WebView::GetScaleFactor` when you need to mirror current settings in your UI.

```cpp
struct WebViewDisplaySettings
{
  Dali::String userAgent;
  bool         mouseEventsEnabled;
  bool         keyEventsEnabled;
  bool         videoHoleEnabled;
  float        pageZoomFactor;
  float        textZoomFactor;
  float        scaleFactor;
};

WebViewDisplaySettings ReadDisplaySettings(const Dali::Ui::WebView& webView)
{
  WebViewDisplaySettings settings;
  settings.userAgent          = webView.GetUserAgent();
  settings.mouseEventsEnabled = webView.IsMouseEventsEnabled();
  settings.keyEventsEnabled   = webView.IsKeyEventsEnabled();
  settings.videoHoleEnabled   = webView.IsVideoHoleEnabled();
  settings.pageZoomFactor     = webView.GetPageZoomFactor();
  settings.textZoomFactor     = webView.GetTextZoomFactor();
  settings.scaleFactor        = webView.GetScaleFactor();
  return settings;
}
```

## Load Content and Navigate

Use `Dali::Ui::WebView::LoadUrl` for normal navigation and `Dali::Ui::WebView::LoadHtmlString` for app-provided HTML. Query history with `Dali::Ui::WebView::CanGoBack` and `Dali::Ui::WebView::CanGoForward` before calling `Dali::Ui::WebView::GoBack` or `Dali::Ui::WebView::GoForward`.

```cpp
void OpenHomePage(Dali::Ui::WebView webView)
{
  webView.LoadUrl(Dali::String("https://www.example.com"));
}

void LoadInlinePage(Dali::Ui::WebView webView)
{
  webView.LoadHtmlString(Dali::String(
    "<html>"
    "<head><title>dali-ui WebView</title></head>"
    "<body><h1>Embedded content</h1></body>"
    "</html>"));
}

void NavigateBackOrReload(Dali::Ui::WebView webView)
{
  if(webView.CanGoBack())
  {
    webView.GoBack();
    return;
  }

  webView.Reload();
}
```

`Dali::Ui::WebView::AddCustomHeader` and `Dali::Ui::WebView::RemoveCustomHeader` let an app manage request headers around navigation. `Dali::Ui::WebView::ReloadWithoutCache` performs a cache-bypassing reload and returns whether the call succeeded.

```cpp
bool OpenAuthenticatedPage(Dali::Ui::WebView webView, const Dali::String& token)
{
  const bool headerAdded = webView.AddCustomHeader(Dali::String("Authorization"), token);
  if(!headerAdded)
  {
    return false;
  }

  webView.LoadUrl(Dali::String("https://www.example.com/account"));
  return true;
}

void ClearAuthenticatedHeader(Dali::Ui::WebView webView)
{
  webView.RemoveCustomHeader(Dali::String("Authorization"));
}

bool RefreshFromNetwork(Dali::Ui::WebView webView)
{
  return webView.ReloadWithoutCache();
}
```

For generated content with an explicit base URI, use `Dali::Ui::WebView::LoadHtmlStringOverrideCurrentEntry`. For byte content, use `Dali::Ui::WebView::LoadContents` with a MIME type, encoding, and base URI.

```cpp
bool ReplaceCurrentEntryWithHtml(Dali::Ui::WebView webView)
{
  return webView.LoadHtmlStringOverrideCurrentEntry(
    Dali::String("<html><body><p>Updated local document</p></body></html>"),
    Dali::String("https://app.local/"),
    Dali::String(""));
}
```

## Track Page Loading and Page State

Use `Dali::Ui::WebView::PageLoadStartedSignal`, `Dali::Ui::WebView::PageLoadInProgressSignal`, `Dali::Ui::WebView::PageLoadFinishedSignal`, `Dali::Ui::WebView::PageLoadErrorSignal`, and `Dali::Ui::WebView::UrlChangedSignal` to keep browser chrome, progress UI, and error UI synchronized with the page.

```cpp
class PageStatusController
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;

    mWebView.PageLoadStartedSignal().Connect(this, &PageStatusController::OnPageLoadStarted);
    mWebView.PageLoadInProgressSignal().Connect(this, &PageStatusController::OnPageLoadInProgress);
    mWebView.PageLoadFinishedSignal().Connect(this, &PageStatusController::OnPageLoadFinished);
    mWebView.PageLoadErrorSignal().Connect(this, &PageStatusController::OnPageLoadError);
    mWebView.UrlChangedSignal().Connect(this, &PageStatusController::OnUrlChanged);
    mWebView.FrameRenderedSignal().Connect(this, &PageStatusController::OnFrameRendered);
    mWebView.WebProcessCrashedSignal().Connect(this, &PageStatusController::OnWebProcessCrashed);
  }

private:
  void OnPageLoadStarted(Dali::Ui::WebView view, const Dali::String& url)
  {
    mCurrentUrl = url;
    mLoading    = true;
    mProgress   = view.GetLoadProgressPercentage();
  }

  void OnPageLoadInProgress(Dali::Ui::WebView view, const Dali::String& url)
  {
    mCurrentUrl = url;
    mProgress   = view.GetLoadProgressPercentage();
  }

  void OnPageLoadFinished(Dali::Ui::WebView view, const Dali::String& url)
  {
    mCurrentUrl = url;
    mTitle      = view.GetTitle();
    mLoading    = false;
    mProgress   = view.GetLoadProgressPercentage();
  }

  void OnPageLoadError(Dali::Ui::WebView, const Dali::Ui::WebViewPageLoadError& error)
  {
    mLastFailedUrl      = error.url;
    mLastErrorMessage   = error.description;
    mLoading            = false;
  }

  void OnUrlChanged(Dali::Ui::WebView, const Dali::String& url)
  {
    mCurrentUrl = url;
  }

  void OnFrameRendered(Dali::Ui::WebView view)
  {
    mLastContentSize = view.GetContentSize();
  }

  void OnWebProcessCrashed(Dali::Ui::WebView)
  {
    mLoading = false;
  }

  Dali::Ui::WebView mWebView;
  Dali::String      mCurrentUrl;
  Dali::String      mLastFailedUrl;
  Dali::String      mLastErrorMessage;
  Dali::String      mTitle;
  Dali::Vector2     mLastContentSize;
  float             mProgress{0.0f};
  bool              mLoading{false};
};
```

`Dali::Ui::WebView::GetUrl`, `Dali::Ui::WebView::GetTitle`, `Dali::Ui::WebView::GetLoadProgressPercentage`, `Dali::Ui::WebView::GetScrollPosition`, `Dali::Ui::WebView::GetScrollSize`, and `Dali::Ui::WebView::GetContentSize` are useful when updating browser controls after a signal.

```cpp
struct PageSnapshot
{
  Dali::String  url;
  Dali::String  title;
  float         loadProgress;
  Dali::Vector2 scrollPosition;
  Dali::Vector2 scrollSize;
  Dali::Vector2 contentSize;
};

PageSnapshot CapturePageSnapshot(const Dali::Ui::WebView& webView)
{
  PageSnapshot snapshot;
  snapshot.url            = webView.GetUrl();
  snapshot.title          = webView.GetTitle();
  snapshot.loadProgress   = webView.GetLoadProgressPercentage();
  snapshot.scrollPosition = webView.GetScrollPosition();
  snapshot.scrollSize     = webView.GetScrollSize();
  snapshot.contentSize    = webView.GetContentSize();
  return snapshot;
}
```

## Integrate JavaScript

Use `Dali::Ui::WebView::EvaluateJavaScript` for app-to-page script execution, with a callback overload when the app needs the script result. Use `Dali::Ui::WebView::AddJavaScriptMessageHandler` when the page needs to send string messages back to the app.

```cpp
class JavaScriptBridge
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;

    mWebView.AddJavaScriptMessageHandler(
      Dali::String("nativeBridge"),
      Dali::Ui::WebView::JavaScriptCallback::New(this, &JavaScriptBridge::OnMessageFromPage));
  }

  void UpdatePageTheme()
  {
    mWebView.EvaluateJavaScript(Dali::String(
      "document.documentElement.style.colorScheme = 'dark';"));
  }

private:
  void OnMessageFromPage(const Dali::String& message)
  {
    mLastMessage = message;
  }

  Dali::Ui::WebView mWebView;
  Dali::String      mLastMessage;
};
```

Register JavaScript dialog callbacks with `Dali::Ui::WebView::RegisterJavaScriptAlertCallback`, `Dali::Ui::WebView::RegisterJavaScriptConfirmCallback`, and `Dali::Ui::WebView::RegisterJavaScriptPromptCallback`. Reply with the matching `Dali::Ui::WebView::JavaScriptAlertReply`, `Dali::Ui::WebView::JavaScriptConfirmReply`, or `Dali::Ui::WebView::JavaScriptPromptReply`.

```cpp
class JavaScriptDialogController
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;

    mWebView.RegisterJavaScriptAlertCallback(
      Dali::Ui::WebView::JavaScriptAlertCallback::New(this, &JavaScriptDialogController::OnAlert));

    mWebView.RegisterJavaScriptConfirmCallback(
      Dali::Ui::WebView::JavaScriptConfirmCallback::New(this, &JavaScriptDialogController::OnConfirm));

    mWebView.RegisterJavaScriptPromptCallback(
      Dali::Ui::WebView::JavaScriptPromptCallback::New(this, &JavaScriptDialogController::OnPrompt));
  }

private:
  bool OnAlert(const Dali::String& message)
  {
    mLastDialogText = message;
    mWebView.JavaScriptAlertReply();
    return true;
  }

  bool OnConfirm(const Dali::String& message)
  {
    mLastDialogText = message;
    mWebView.JavaScriptConfirmReply(true);
    return true;
  }

  bool OnPrompt(const Dali::String& message, const Dali::String& defaultValue)
  {
    mLastDialogText    = message;
    mLastPromptDefault = defaultValue;
    mWebView.JavaScriptPromptReply(Dali::String("accepted"));
    return true;
  }

  Dali::Ui::WebView mWebView;
  Dali::String      mLastDialogText;
  Dali::String      mLastPromptDefault;
};
```

## Search, Capture, and Read Page Content

Use `Dali::Ui::WebView::FindText` to start a page text search. Match counts arrive through `Dali::Ui::WebView::TextFoundSignal`.

```cpp
class WebTextSearch
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;
    mWebView.TextFoundSignal().Connect(this, &WebTextSearch::OnTextFound);
  }

  bool Find(const Dali::String& text)
  {
    return mWebView.FindText(
      text,
      Dali::Ui::WebViewFindOption::CASE_INSENSITIVE |
        Dali::Ui::WebViewFindOption::SHOW_HIGHLIGHT |
        Dali::Ui::WebViewFindOption::WRAP_AROUND,
      100u);
  }

private:
  void OnTextFound(Dali::Ui::WebView, uint32_t matchCount)
  {
    mMatchCount = matchCount;
  }

  Dali::Ui::WebView mWebView;
  uint32_t          mMatchCount{0u};
};
```

Use `Dali::Ui::WebView::GetScreenshot` for a synchronous `Dali::Ui::ImageView`, or `Dali::Ui::WebView::GetScreenshotAsynchronously` when capture completion should be delivered through a callback. Use `Dali::Ui::WebView::GetFavicon`, `Dali::Ui::WebView::GetSelectedText`, and `Dali::Ui::WebView::GetPlainTextAsynchronously` to populate surrounding UI.

```cpp
class WebPageCapture
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;
  }

  Dali::Ui::ImageView CapturePreview()
  {
    Dali::BoundsInteger area(0, 0, 320, 180);
    return mWebView.GetScreenshot(area, 1.0f);
  }

  bool CaptureFullPreviewAsync()
  {
    Dali::BoundsInteger area(0, 0, 1280, 720);
    return mWebView.GetScreenshotAsynchronously(
      area,
      1.0f,
      Dali::Ui::WebView::ScreenshotCapturedCallback::New(this, &WebPageCapture::OnScreenshotCaptured));
  }

  void ReadPlainText()
  {
    mWebView.GetPlainTextAsynchronously(
      Dali::Ui::WebView::PlainTextCallback::New(this, &WebPageCapture::OnPlainText));
  }

  void RefreshPageAssets()
  {
    mFavicon      = mWebView.GetFavicon();
    mSelectedText = mWebView.GetSelectedText();
  }

private:
  void OnScreenshotCaptured(Dali::Ui::ImageView screenshot)
  {
    mLastScreenshot = screenshot;
  }

  void OnPlainText(const Dali::String& text)
  {
    mPlainText = text;
  }

  Dali::Ui::WebView  mWebView;
  Dali::Ui::ImageView mFavicon;
  Dali::Ui::ImageView mLastScreenshot;
  Dali::String        mSelectedText;
  Dali::String        mPlainText;
};
```

## Handle Input, Scrolling, Fullscreen, and Resources

`Dali::Ui::WebView::SetMouseEventsEnabled` and `Dali::Ui::WebView::SetKeyEventsEnabled` control automatic mouse, touch, and key forwarding. If your app disables automatic forwarding, use `Dali::Ui::WebView::FeedKeyEvent`, `Dali::Ui::WebView::FeedTouchEvent`, or `Dali::Ui::WebView::FeedMouseWheel` to pass selected events to the web engine.

```cpp
bool ForwardKeyWhenManual(Dali::Ui::WebView webView, const Dali::KeyEvent& keyEvent)
{
  if(webView.IsKeyEventsEnabled())
  {
    return false;
  }

  return webView.FeedKeyEvent(keyEvent);
}

bool ForwardTouchWhenManual(Dali::Ui::WebView webView, const Dali::TouchEvent& touchEvent)
{
  if(webView.IsMouseEventsEnabled())
  {
    return false;
  }

  return webView.FeedTouchEvent(touchEvent);
}

void ForwardWheel(Dali::Ui::WebView webView, int x, int y)
{
  webView.FeedMouseWheel(true, 1, x, y);
}
```

For page movement, call `Dali::Ui::WebView::ScrollBy` for normal deltas and `Dali::Ui::WebView::ScrollEdgeBy` when you need a success result. `Dali::Ui::WebView::ScrollEdgeReachedSignal` and `Dali::Ui::WebView::OverScrolledSignal` report edge conditions.

```cpp
class WebScrollController
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;

    mWebView.ScrollEdgeReachedSignal().Connect(this, &WebScrollController::OnScrollEdgeReached);
    mWebView.OverScrolledSignal().Connect(this, &WebScrollController::OnOverScrolled);
  }

  void PageDown()
  {
    mWebView.ScrollBy(0, 480);
  }

  bool NudgeAtEdge()
  {
    return mWebView.ScrollEdgeBy(0, 64);
  }

private:
  void OnScrollEdgeReached(Dali::Ui::WebView, Dali::Ui::WebViewScrollEdge edge)
  {
    mLastScrollEdge = edge;
  }

  void OnOverScrolled(Dali::Ui::WebView, Dali::Ui::WebViewOverScrolled direction)
  {
    mLastOverScroll = direction;
  }

  Dali::Ui::WebView          mWebView;
  Dali::Ui::WebViewScrollEdge mLastScrollEdge{Dali::Ui::WebViewScrollEdge::TOP};
  Dali::Ui::WebViewOverScrolled mLastOverScroll{Dali::Ui::WebViewOverScrolled::TOP};
};
```

Use `Dali::Ui::WebView::FullscreenEnteredSignal`, `Dali::Ui::WebView::FullscreenExitedSignal`, and `Dali::Ui::WebView::ExitFullscreen` to coordinate web fullscreen state with your app UI. Use `Dali::Ui::WebView::GeolocationPermissionSignal` to approve or reject geolocation requests.

```cpp
class WebPermissionAndFullscreenController
{
public:
  void Attach(Dali::Ui::WebView webView)
  {
    mWebView = webView;

    mWebView.FullscreenEnteredSignal().Connect(this, &WebPermissionAndFullscreenController::OnFullscreenEntered);
    mWebView.FullscreenExitedSignal().Connect(this, &WebPermissionAndFullscreenController::OnFullscreenExited);
    mWebView.GeolocationPermissionSignal().Connect(this, &WebPermissionAndFullscreenController::OnGeolocationPermission);
  }

  void LeaveFullscreen()
  {
    if(mFullscreen)
    {
      mWebView.ExitFullscreen();
    }
  }

private:
  void OnFullscreenEntered(Dali::Ui::WebView)
  {
    mFullscreen = true;
  }

  void OnFullscreenExited(Dali::Ui::WebView)
  {
    mFullscreen = false;
  }

  bool OnGeolocationPermission(Dali::Ui::WebView, const Dali::String& host, const Dali::String& protocol)
  {
    return host == mTrustedHost && protocol == mTrustedProtocol;
  }

  Dali::Ui::WebView mWebView;
  Dali::String      mTrustedHost{Dali::String("www.example.com")};
  Dali::String      mTrustedProtocol{Dali::String("https")};
  bool              mFullscreen{false};
};
```

For resource policy, `Dali::Ui::WebView::ClearCache` clears the web engine resource cache, and `Dali::Ui::WebView::ClearCookies` clears stored cookies. The cache and cookie store are shared by web views that use the same browsing context. `Dali::Ui::WebView::ClearHistory`, `Dali::Ui::WebView::ClearAllTilesResources`, `Dali::Ui::WebView::Resume`, and `Dali::Ui::WebView::ResumeNetworkLoading` are direct control actions for history, tile resources, and resumed web-view or network activity.

```cpp
void ResetBrowsingData(Dali::Ui::WebView webView)
{
  webView.ClearHistory();
  webView.ClearCache();
  webView.ClearCookies();
}

void ResumeWebContent(Dali::Ui::WebView webView)
{
  webView.Resume();
  webView.ResumeNetworkLoading();
}

void ReleaseHiddenPageTiles(Dali::Ui::WebView webView)
{
  webView.ClearAllTilesResources();
}
```
