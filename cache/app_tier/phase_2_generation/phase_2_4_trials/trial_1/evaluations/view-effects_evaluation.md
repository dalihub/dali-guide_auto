# view-effects Evaluation - Trial 1

## Summary

- Status: needs_repair
- Publish ready: false
- Bugs: 3
- Warnings: 1
- Needs review: 0
- Repairable issues: 4

## Issue Counts

| Type | Count |
|---|---:|
| UNKNOWN_BACKTICK_API_TOKEN | 1 |
| UNKNOWN_RECEIVER_METHOD | 3 |

## Human Review

### 1. UNKNOWN_RECEIVER_METHOD (bug)

- Location: line 81
- Span: `builder.SetOverlayColor(`
- Reason: builder.SetOverlayColor() does not resolve on inferred type Dali::Ui::OverlayEffect::Builder.
- Suggested direction: Replace this call with an existing public method on the inferred receiver type.

### 2. UNKNOWN_RECEIVER_METHOD (bug)

- Location: line 82
- Span: `builder.SetCornerRadiusPolicyRelative(`
- Reason: builder.SetCornerRadiusPolicyRelative() does not resolve on inferred type Dali::Ui::OverlayEffect::Builder.
- Suggested direction: Replace this call with an existing public method on the inferred receiver type.

### 3. UNKNOWN_RECEIVER_METHOD (bug)

- Location: line 83
- Span: `builder.SetCornerRadius(`
- Reason: builder.SetCornerRadius() does not resolve on inferred type Dali::Ui::OverlayEffect::Builder.
- Suggested direction: Replace this call with an existing public method on the inferred receiver type.

### 4. UNKNOWN_BACKTICK_API_TOKEN (warning)

- Location: line 33
- Span: `Dali::Ui::OverlayEffect::Builder::Build`
- Reason: Backticked API-like token `Dali::Ui::OverlayEffect::Builder::Build` could not be resolved.
- Suggested direction: Use a resolvable public API symbol or remove backticks if this is prose.

## Machine Data

- Validation JSON: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/validation/view-effects.validation.json`
- Source draft: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/drafts/view-effects.md`
