# application-startup-lifecycle Evaluation - Trial 1

## Summary

- Status: needs_review
- Publish ready: true
- Bugs: 0
- Warnings: 0
- Needs review: 5
- Repairable issues: 0

## Issue Counts

| Type | Count |
|---|---:|
| UNKNOWN_SCOPED_SYMBOL | 5 |

## Human Review

### 1. UNKNOWN_SCOPED_SYMBOL (needs_review)

- Location: line 117
- Span: `LifecycleController::OnInit`
- Reason: LifecycleController::OnInit could not be resolved confidently from api_index/context pack.
- Suggested direction: Inspect whether this is a local helper, an omitted include, or a hallucinated API.

### 2. UNKNOWN_SCOPED_SYMBOL (needs_review)

- Location: line 118
- Span: `LifecycleController::OnPause`
- Reason: LifecycleController::OnPause could not be resolved confidently from api_index/context pack.
- Suggested direction: Inspect whether this is a local helper, an omitted include, or a hallucinated API.

### 3. UNKNOWN_SCOPED_SYMBOL (needs_review)

- Location: line 119
- Span: `LifecycleController::OnResume`
- Reason: LifecycleController::OnResume could not be resolved confidently from api_index/context pack.
- Suggested direction: Inspect whether this is a local helper, an omitted include, or a hallucinated API.

### 4. UNKNOWN_SCOPED_SYMBOL (needs_review)

- Location: line 120
- Span: `LifecycleController::OnTerminate`
- Reason: LifecycleController::OnTerminate could not be resolved confidently from api_index/context pack.
- Suggested direction: Inspect whether this is a local helper, an omitted include, or a hallucinated API.

### 5. UNKNOWN_SCOPED_SYMBOL (needs_review)

- Location: line 121
- Span: `LifecycleController::OnReset`
- Reason: LifecycleController::OnReset could not be resolved confidently from api_index/context pack.
- Suggested direction: Inspect whether this is a local helper, an omitted include, or a hallucinated API.

## Machine Data

- Validation JSON: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/validation/application-startup-lifecycle.validation.json`
- Source draft: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/drafts/application-startup-lifecycle.md`
