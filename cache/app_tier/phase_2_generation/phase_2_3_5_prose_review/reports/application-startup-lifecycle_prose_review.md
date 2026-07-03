# Application Startup and Lifecycle Prose Review

Changed prose:
- Replaced the claim that `Dali::Application::InitSignal()` ensures `Dali::Window` availability with the documented rule that DALi objects should be created from the init callback rather than from `main()`.
- Clarified `Dali::Application::ResetSignal()` as a reinitialization request from the system, matching the public header wording.
- Tightened the final `Quit()` / `Lower()` paragraph to match public API comments: `Quit()` quits the application, while `Lower()` lowers without quitting and is noted for Tizen restart performance.

Code example corrections:
- Made controllers that connect member functions to signals inherit `Dali::ConnectionTracker`, matching DALi signal guidance and repository samples.
- Added `window.Remove(mRoot)` before rebuilding the root view in `OnReset()` to avoid leaving the previous root attached to the window.

Source evidence:
- `repos/dali-adaptor/dali/public-api/adaptor-framework/application.h`: `Application::New()`, `MainLoop()`, `Lower()`, `Quit()`, `GetWindow()`, `InitSignal()`, `PauseSignal()`, `ResumeSignal()`, `TerminateSignal()`, and `ResetSignal()` declarations and API comments.
- `repos/dali-adaptor/dali/internal/system/common/command-line-options.h`: supported DALi command-line options are stripped from `argv`, and `argc` is updated.
- `repos/dali-core/dali/public-api/signals/dali-signal.h`: signal-connected classes should implement `Dali::ConnectionTrackerInterface` or inherit `Dali::ConnectionTracker`.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h`: `Dali::Ui::View::New()`, `SetRequestedWidth()`, `SetRequestedHeight()`, and `MATCH_PARENT` sizing behavior.
- `repos/dali-adaptor/dali/public-api/adaptor-framework/window.h`: `Dali::Window::Add()` and `Dali::Window::Remove()` child attachment APIs.
- `repos/dali-ui/samples/absolutelayout/absolutelayout-wrapcontent-position-proportional-label-example.cpp` and other dali-ui samples: `Application::New(&argc, &argv)`, `InitSignal().Connect(...)`, `GetWindow()`, `View::New()`, `MATCH_PARENT`, `window.Add(root)`, `Quit()`, and `MainLoop()` usage.

Remaining concerns:
- The examples are API-grounded snippets rather than standalone build targets; they assume the normal dali-ui include and link setup used by the repository samples.
