---
title: Application Startup and Lifecycle
sidebar_label: Application Startup and Lifecycle
category: application-framework
---

# Application Startup and Lifecycle

Create the DALi application shell, initialize the first `Dali::Ui::View` tree, respond to lifecycle changes, and leave the application through public `Dali::Application` APIs.

## Table of Contents

- [Create the Application Shell](#create-the-application-shell)
- [Initialize the Window and Root View](#initialize-the-window-and-root-view)
- [Handle Core Lifecycle Signals](#handle-core-lifecycle-signals)
- [Leave or Lower the Application](#leave-or-lower-the-application)

## Create the Application Shell

A DALi application starts by creating `Dali::Application` with `Dali::Application::New()`, connecting startup callbacks, and then calling `Dali::Application::MainLoop()`.

Pass `argc` and `argv` by address so DALi can inspect application startup arguments and update them when DALi-specific options are consumed.

```cpp
#include <dali-ui-foundation/dali-ui-foundation.h>

class StartupController : public Dali::ConnectionTracker
{
public:
  explicit StartupController(Dali::Application& application)
  : mApplication(application)
  {
    mApplication.InitSignal().Connect(this, &StartupController::OnInit);
  }

  void OnInit(Dali::Application application)
  {
    Dali::Window window = application.GetWindow();

    mRoot = Dali::Ui::View::New();
    mRoot.SetRequestedWidth(Dali::Ui::MATCH_PARENT);
    mRoot.SetRequestedHeight(Dali::Ui::MATCH_PARENT);

    window.Add(mRoot);
  }

private:
  Dali::Application& mApplication;
  Dali::Ui::View     mRoot;
};

int main(int argc, char** argv)
{
  Dali::Application application = Dali::Application::New(&argc, &argv);

  StartupController controller(application);

  application.MainLoop();

  return 0;
}
```

Create application UI from `Dali::Application::InitSignal()`. This keeps `main()` focused on startup wiring and follows the public `Dali::Application` pattern of creating DALi objects from the init callback rather than from `main()`.

## Initialize the Window and Root View

Use `Dali::Application::GetWindow()` inside the init callback to obtain the application window. For a full-window root, create a `Dali::Ui::View`, set its requested width and height to `Dali::Ui::MATCH_PARENT`, and add child views to that root.

```cpp
class MainViewController : public Dali::ConnectionTracker
{
public:
  explicit MainViewController(Dali::Application& application)
  : mApplication(application)
  {
    mApplication.InitSignal().Connect(this, &MainViewController::Create);
  }

  void Create(Dali::Application application)
  {
    Dali::Window window = application.GetWindow();

    mRoot = Dali::Ui::View::New();
    mRoot.SetRequestedWidth(Dali::Ui::MATCH_PARENT);
    mRoot.SetRequestedHeight(Dali::Ui::MATCH_PARENT);

    mContent = Dali::Ui::View::New();
    mContent.SetRequestedWidth(Dali::Ui::MATCH_PARENT);
    mContent.SetRequestedHeight(Dali::Ui::MATCH_PARENT);

    mRoot.Add(mContent);
    window.Add(mRoot);
  }

private:
  Dali::Application& mApplication;
  Dali::Ui::View     mRoot;
  Dali::Ui::View     mContent;
};
```

`Dali::Ui::View` is the app-facing object model for dali-ui applications. Build your UI as a tree of views, keep important view handles as members, and attach the root view to `Dali::Window` after it has been configured.

## Handle Core Lifecycle Signals

Connect lifecycle callbacks on `Dali::Application` when the controller is constructed. The normal app lifecycle signals use the `Dali::Application` callback argument type, so member callbacks should accept `Dali::Application`.

Use `Dali::Application::PauseSignal()` for pause work, `Dali::Application::ResumeSignal()` for resume work, `Dali::Application::TerminateSignal()` for shutdown work, and `Dali::Application::ResetSignal()` when the system requires the application to reinitialize itself.

```cpp
class LifecycleController : public Dali::ConnectionTracker
{
public:
  explicit LifecycleController(Dali::Application& application)
  : mApplication(application)
  {
    mApplication.InitSignal().Connect(this, &LifecycleController::OnInit);
    mApplication.PauseSignal().Connect(this, &LifecycleController::OnPause);
    mApplication.ResumeSignal().Connect(this, &LifecycleController::OnResume);
    mApplication.TerminateSignal().Connect(this, &LifecycleController::OnTerminate);
    mApplication.ResetSignal().Connect(this, &LifecycleController::OnReset);
  }

  void OnInit(Dali::Application application)
  {
    Dali::Window window = application.GetWindow();

    mRoot = Dali::Ui::View::New();
    mRoot.SetRequestedWidth(Dali::Ui::MATCH_PARENT);
    mRoot.SetRequestedHeight(Dali::Ui::MATCH_PARENT);

    window.Add(mRoot);
    mPaused = false;
  }

  void OnPause(Dali::Application)
  {
    mPaused = true;
  }

  void OnResume(Dali::Application)
  {
    mPaused = false;
  }

  void OnTerminate(Dali::Application)
  {
    mRoot = Dali::Ui::View();
  }

  void OnReset(Dali::Application application)
  {
    Dali::Window window = application.GetWindow();

    if(mRoot)
    {
      window.Remove(mRoot);
    }

    mRoot = Dali::Ui::View::New();
    mRoot.SetRequestedWidth(Dali::Ui::MATCH_PARENT);
    mRoot.SetRequestedHeight(Dali::Ui::MATCH_PARENT);

    window.Add(mRoot);
    mPaused = false;
  }

private:
  Dali::Application& mApplication;
  Dali::Ui::View     mRoot;
  bool               mPaused{false};
};
```

Keep lifecycle state in your controller rather than in local variables inside `main()`. This makes signal callbacks simple and keeps `Dali::Ui::View` handles alive for as long as the application needs them.

## Leave or Lower the Application

Use `Dali::Application::Quit()` when the application should exit. Use `Dali::Application::Lower()` when the application should move behind other applications without quitting.

```cpp
class LeaveController
{
public:
  explicit LeaveController(Dali::Application& application)
  : mApplication(application)
  {
  }

  void ExitApplication()
  {
    mApplication.Quit();
  }

  void MoveApplicationToBackground()
  {
    mApplication.Lower();
  }

private:
  Dali::Application& mApplication;
};
```

`Dali::Application::Quit()` quits the application. `Dali::Application::Lower()` keeps the application alive while lowering it, and the public header notes that this can improve restart performance on Tizen when a complete exit is not needed.
